<script setup lang="ts">
import { useDebounceFn, useResizeObserver } from '@vueuse/core'

/**
 * The landing page's backdrop motif: a pane of fluted glass standing on the table. Soft cool light sits behind
 * it; each flute is a small lens that shows its own squeezed slice of that light, so the forms
 * break into vertical steps the way reeded glass breaks whatever is behind it. Drawn once on a 2D
 * canvas (and again on resize); nothing animates. The pane fades into the flat table at its edges
 * (`mask`), so it never ends in a box. Used behind the hero and behind the pipeline drawing.
 */
const { mask = 'radial-gradient(ellipse 62% 78% at 50% 26%, #000 22%, transparent 100%)' } = defineProps<{
  /** CSS mask that fades the pane out; the default suits the hero (clear toward the bottom). */
  mask?: string
}>()
const canvas = useTemplateRef('canvas')
const shown = ref(false)
/** Flute width in css px; narrower on phones so the pane still reads as many reeds. */
const fluteWidth = (w: number) => (w < 640 ? 18 : 26)
/** How much of the scene behind one flute it gathers: above 1, each reed is a lens. */
const LENS = 3.4

function blob(ctx: CanvasRenderingContext2D, x: number, y: number, r: number, colour: string) {
  const g = ctx.createRadialGradient(x, y, 0, x, y, r)
  g.addColorStop(0, colour)
  g.addColorStop(1, colour.replace(/[\d.]+\)$/, '0)'))
  ctx.fillStyle = g
  ctx.fillRect(x - r, y - r, r * 2, r * 2)
}

function draw() {
  const el = canvas.value
  if (!el) return
  const w = el.clientWidth, h = el.clientHeight
  if (!w || !h) return
  const dpr = Math.min(window.devicePixelRatio || 1, 2)
  el.width = Math.round(w * dpr)
  el.height = Math.round(h * dpr)
  const ctx = el.getContext('2d')
  if (!ctx) return

  // The light behind the glass, at css size: the table, one cool shade, one bright pool and two
  // faint spectral notes where the glass would split the light.
  const src = document.createElement('canvas')
  src.width = w
  src.height = h
  const s = src.getContext('2d')!
  s.fillStyle = '#eceef2'
  s.fillRect(0, 0, w, h)
  const m = Math.max(w, h)
  blob(s, w * 0.34, h * 0.3, m * 0.42, 'rgba(112, 124, 156, 0.3)')
  blob(s, w * 0.68, h * 0.24, m * 0.36, 'rgba(255, 255, 255, 0.95)')
  blob(s, w * 0.6, h * 0.62, m * 0.2, 'rgba(150, 190, 235, 0.16)')
  blob(s, w * 0.47, h * 0.7, m * 0.14, 'rgba(255, 206, 178, 0.16)')

  ctx.setTransform(dpr, 0, 0, dpr, 0, 0)
  ctx.clearRect(0, 0, w, h)
  const fw = fluteWidth(w)
  const count = Math.ceil(w / fw)
  // Centre the reeds so the pane is symmetric about the headline.
  const start = (w - count * fw) / 2
  for (let i = 0; i < count; i++) {
    const x = start + i * fw
    const span = fw * LENS
    const sx = Math.min(Math.max(0, x + fw / 2 - span / 2), w - span)
    ctx.drawImage(src, sx, 0, span, h, x, 0, fw + 0.5, h)
    // The reed's own shading: a lit shoulder, a clear middle, a thin shade at the far edge.
    const g = ctx.createLinearGradient(x, 0, x + fw, 0)
    g.addColorStop(0, 'rgba(255, 255, 255, 0.5)')
    g.addColorStop(0.22, 'rgba(255, 255, 255, 0.08)')
    g.addColorStop(0.8, 'rgba(38, 40, 46, 0)')
    g.addColorStop(1, 'rgba(38, 40, 46, 0.07)')
    ctx.fillStyle = g
    ctx.fillRect(x, 0, fw, h)
  }
  shown.value = true
}

onMounted(draw)
useResizeObserver(canvas, useDebounceFn(draw, 120))
</script>

<template>
  <canvas
    ref="canvas"
    class="pointer-events-none absolute inset-0 size-full opacity-0 transition-opacity duration-[900ms] ease-out motion-reduce:transition-none"
    :class="{ 'opacity-100': shown }"
    :style="{ maskImage: mask, WebkitMaskImage: mask }"
    aria-hidden="true"
  />
</template>
