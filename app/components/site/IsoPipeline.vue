<script setup lang="ts">
/**
 * The pipeline as an exploded isometric drawing: four plates, one per stage, from the flat file at
 * the top to the finished icon at the bottom. Fine grey linework; the stage that is on lights up in ink.
 * The drawing is still; pointing at a step in the list lights its plate.
 */

const STEPS = [
  { title: 'Drop in a logo', text: 'SVG, PNG, JPG or WebP. Its colours are kept.' },
  { title: 'Vitrum traces it', text: 'It finds every shape and every hole, so you redraw nothing.' },
  { title: 'Set the depth', text: 'Extrude, stack, inflate or relief, in real millimetres.' },
  { title: 'Pick a finish and export', text: 'Glass, metal or colour, as a PNG, a GLB or an STL.' },
] as const

/**
 * The plate that is lit. At rest it is the last one, so the whole stack reads as done and the
 * finished icon stands out. Pointing at a step (or focusing it) lights that step's plate; nothing
 * moves on its own.
 */
const REST = STEPS.length - 1
const active = ref(REST)
function pick(i: number) {
  active.value = i
}

/* Isometric projection. World units: a plate is 32 × 32, one unit is S px on screen. */
const S = 4
const C = Math.sqrt(3) / 2
// Centres the whole drawing, markers on the left and export tiles on the right, in the 400-wide viewBox.
const OX = 196
const GAP = 35 // world units between plates: more than a plate is tall on screen, so none overlap
const OY = 3 * GAP * S + 22
const PLATE = 32
const T = 1 // plate thickness
const H = 5 // extrusion depth
type P3 = readonly [number, number, number]
const xy = ([x, y, z]: P3) => [OX + (x - y) * C * S, OY + ((x + y) * S) / 2 - z * S] as const
const pts = (list: readonly P3[]) => list.map(p => xy(p).map(n => n.toFixed(1)).join(',')).join(' ')
const line = (list: readonly P3[], close = false) => `M${pts(list).replaceAll(' ', 'L')}${close ? 'Z' : ''}`

/* The Framer mark (see LOGOS), as polygons (it is all straight edges), centred on the plate. */
const MARK: readonly (readonly [number, number])[][] = [
  [[4, 0], [20, 0], [20, 8], [12, 8]],
  [[4, 8], [12, 8], [20, 16], [4, 16]],
  [[4, 16], [12, 16], [4, 24]],
].map(poly => poly.map(([x, y]) => [x! + 8, y! + 4] as const))
const at = (poly: readonly (readonly [number, number])[], z: number): P3[] => poly.map(([x, y]) => [x, y, z])

const zOf = (i: number) => (STEPS.length - 1 - i) * GAP

function plate(z: number) {
  return {
    top: pts([[0, 0, z], [PLATE, 0, z], [PLATE, PLATE, z], [0, PLATE, z]]),
    right: pts([[PLATE, 0, z], [PLATE, PLATE, z], [PLATE, PLATE, z - T], [PLATE, 0, z - T]]),
    front: pts([[0, PLATE, z], [PLATE, PLATE, z], [PLATE, PLATE, z - T], [0, PLATE, z - T]]),
    edges: line([[PLATE, 0, z - T], [PLATE, PLATE, z - T], [0, PLATE, z - T]]) + line([[PLATE, PLATE, z], [PLATE, PLATE, z - T]]),
  }
}

/** The solid: side faces that face the viewer, back to front, then the top faces. */
function solid(z0: number, z1: number) {
  const sides: { points: string; shade: number; depth: number }[] = []
  for (const poly of MARK) {
    const cx = poly.reduce((s, p) => s + p[0], 0) / poly.length
    const cy = poly.reduce((s, p) => s + p[1], 0) / poly.length
    poly.forEach((p, k) => {
      const q = poly[(k + 1) % poly.length]!
      let nx = q[1] - p[1]
      let ny = p[0] - q[0]
      const mx = (p[0] + q[0]) / 2
      const my = (p[1] + q[1]) / 2
      if (nx * (mx - cx) + ny * (my - cy) < 0) [nx, ny] = [-nx, -ny]
      if (nx + ny <= 0) return
      const len = Math.hypot(nx, ny)
      sides.push({
        points: pts([[p[0], p[1], z0], [q[0], q[1], z0], [q[0], q[1], z1], [p[0], p[1], z1]]),
        // Light from the left: faces turned towards +y are the lit ones.
        shade: (ny / len) * 0.5 + 0.5,
        depth: mx + my,
      })
    })
  }
  sides.sort((a, b) => a.depth - b.depth)
  return { sides, tops: MARK.map(poly => pts(at(poly, z1))), edge: MARK.map(poly => line(at(poly, z1), true)).join('') }
}

const LAYERS = STEPS.map((_, i) => ({ z: zOf(i), plate: plate(zOf(i)) }))
const FINISH = solid(zOf(3), zOf(3) + H)
const WIRE = {
  base: MARK.map(poly => line(at(poly, zOf(2)), true)).join(''),
  top: MARK.map(poly => line(at(poly, zOf(2) + H), true)).join(''),
  posts: MARK.flat().map(([x, y]) => line([[x, y, zOf(2)], [x, y, zOf(2) + H]])).join(''),
}
const TRACE = {
  outline: MARK.map(poly => line(at(poly, zOf(1)), true)).join(''),
}
const FLAT = MARK.map(poly => pts(at(poly, zOf(0))))

/* Dashed guides down the two outer corners; the front corner would cross the plate below. */
const CORNERS = [[0, PLATE], [PLATE, 0]] as const
const GUIDES = LAYERS.slice(0, -1).map((layer, i) =>
  CORNERS.map(([x, y]) => line([[x, y, layer.z - T], [x, y, zOf(i + 1)]])).join(''),
)

const state = (i: number) => (i < active.value ? 'done' : i === active.value ? 'on' : 'off')
const uid = useId()
const glass = `iso-glass-${uid}`
/*
 * Linework reads `--line`, which each layer sets from its state (off, done, on); colour changes
 * ease with `FADE`. The `group/layer` variants light the parts of the plate that is on.
 */
const FADE = 'duration-360 ease-[ease]'
const ROUND = '[stroke-linejoin:round] [stroke-linecap:round]'
const LAYER = 'group/layer [--line:var(--graphite-300)] transition-transform duration-520 ease-spring data-[state=done]:[--line:var(--graphite-500)] data-[state=on]:[--line:var(--lamp)] data-[state=on]:-translate-y-[5px] motion-reduce:transition-none'
const PLATE_TOP = `fill-white/62 transition-[fill] ${FADE} group-data-[state=on]/layer:fill-[color-mix(in_srgb,var(--lamp)_7%,rgba(255,255,255,.8))]`
const PLATE_SIDE = 'fill-(--graphite-200)/70'
const LINE = `fill-none stroke-(--line) stroke-[0.9] ${ROUND} transition-[stroke] ${FADE}`
const FACE = 'stroke-(--graphite-700)/32 stroke-[0.7] [stroke-linejoin:round]'
</script>

<template>
  <div
    class="grid grid-cols-2 items-center gap-x-16 gap-y-6 max-desk:gap-x-8 max-tab:grid-cols-1"
  >
    <!-- The drawing stands on a pane of fluted glass (the page passes it in), not in a box. -->
    <div class="lightbox relative grid place-items-center px-8 py-10 max-tab:px-3 max-tab:py-6">
      <slot name="backdrop" />
      <svg
        class="relative block h-auto max-h-[max(420px,calc(100svh-300px))] w-full max-w-[340px] max-tab:max-h-none"
        :viewBox="`40 0 312 ${OY + PLATE * S + 14}`"
        aria-hidden="true"
      >
        <defs>
          <linearGradient
            :id="glass"
            x1="0"
            y1="0"
            x2="1"
            y2="1"
          >
            <stop
              offset="0"
              stop-color="var(--graphite-25)"
            />
            <stop
              offset="1"
              stop-color="var(--graphite-200)"
            />
          </linearGradient>
        </defs>

        <!-- Guides join the plates' corners; they darken as the work passes them. -->
        <path
          v-for="(d, i) in GUIDES"
          :key="`guide-${i}`"
          class="fill-none stroke-(--graphite-300) stroke-[0.8] [stroke-dasharray:1.5_3] transition-[stroke] data-lit:stroke-lamp/70"
          :class="FADE"
          :d="d"
          :data-lit="active > i || undefined"
        />

        <!-- Painted bottom up, so each plate frosts the ones below it. -->
        <g
          v-for="i in [3, 2, 1, 0]"
          :key="i"
          :class="LAYER"
          :data-state="state(i)"
          @pointerenter="pick(i)"
        >
          <polygon
            :class="PLATE_SIDE"
            :points="LAYERS[i]!.plate.right"
          />
          <polygon
            :class="PLATE_SIDE"
            :points="LAYERS[i]!.plate.front"
          />
          <polygon
            :class="PLATE_TOP"
            :points="LAYERS[i]!.plate.top"
          />

          <g :class="LINE">
            <polygon :points="LAYERS[i]!.plate.top" />
            <path :d="LAYERS[i]!.plate.edges" />
            <path
              v-if="i === 1"
              :d="TRACE.outline"
            />
            <template v-if="i === 2">
              <path :d="WIRE.base" />
              <path
                :d="WIRE.posts"
                class="opacity-50"
              />
              <path :d="WIRE.top" />
            </template>
          </g>

          <polygon
            v-for="(p, k) in i === 0 ? FLAT : []"
            :key="`flat-${k}`"
            class="fill-ink opacity-80"
            :points="p"
          />

          <template v-if="i === 3">
            <polygon
              v-for="(f, k) in FINISH.sides"
              :key="`side-${k}`"
              :class="FACE"
              :points="f.points"
              :style="{ fill: `color-mix(in srgb, var(--graphite-150) ${Math.round(30 + f.shade * 65)}%, var(--graphite-400))` }"
            />
            <polygon
              v-for="(p, k) in FINISH.tops"
              :key="`top-${k}`"
              :class="FACE"
              :points="p"
              :fill="`url(#${glass})`"
            />
          </template>

        </g>
      </svg>
    </div>

    <!-- Four steps, all said in full, kept apart by space alone. The list is the drawing's legend:
         pointing at a step lights its plate. -->
    <ol
      class="flex flex-col gap-9 max-tab:gap-7"
      @pointerleave="pick(REST)"
    >
      <li
        v-for="(step, i) in STEPS"
        :key="step.title"
      >
        <button
          type="button"
          class="flex w-full text-left focus-ring [--ring-offset:6px] focus-visible:rounded-[6px]"
          @click="pick(i)"
          @focus="pick(i)"
          @blur="pick(REST)"
          @pointerenter="pick(i)"
        >
          <span class="flex min-w-0 flex-col gap-1.5">
            <span class="font-(family-name:--font-display) text-[20px] leading-[1.25] font-medium tracking-[-0.022em] text-ink">{{ step.title }}</span>
            <span class="max-w-[38ch] text-[16px] leading-[1.55] text-pretty text-ink-2">{{ step.text }}</span>
          </span>
        </button>
      </li>
    </ol>
  </div>
</template>
