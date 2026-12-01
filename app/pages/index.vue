<script setup lang="ts">
import { useEventListener, useResizeObserver } from '@vueuse/core'
import { LANDING_EXAMPLES, LANDING_FAQS, landingLooks } from '~/data/landing'
import { HERO_FINISH } from '~/utils/samples'
import { MATERIAL_PRESETS } from '~/utils/presets'

const route = useRoute()
const siteUrl = useRuntimeConfig().public.siteUrl
const socialImage = siteUrl ? new URL('/images/vitrum-social.png', siteUrl).href : '/images/vitrum-social.png'
const looks = landingLooks()
// A gallery caption's finish dot: the studio swatch's lighting, without the large sphere's shading.
function exampleSwatch(id: string) {
  const p = MATERIAL_PRESETS.find(m => m.id === id)
  return p ? { background: presetSphere(p).background, boxShadow: 'inset 0 0 0 1px rgba(38,40,46,.16), 0 1px 1px rgba(38,40,46,.08)' } : undefined
}
const preset = ref<string>(HERO_FINISH)
const live = ref(false)
// Where the hero copy ends, so the 3D marks on narrow screens settle in the room beneath it.
// Measured on resize only: both boxes scroll together, so tracking scroll would only re-render
// the page (and every motion component in it) on each scroll event for the same number.
const hero = useTemplateRef('hero')
const heroActions = useTemplateRef('heroActions')
const heroTitle = useTemplateRef('heroTitle')
const heroClear = ref(0)
/** The mark's centre, in px from the hero's top: halfway between the copy and the finish bar. */
const markY = ref(0)
/** The copy block (headline to actions) in the hero: the 3D marks grow out of its edges. */
const heroCopy = shallowRef<{ left: number; top: number; right: number; bottom: number }>()
function measureHeroClear() {
  if (!hero.value || !heroActions.value) return
  const box = hero.value.getBoundingClientRect()
  const clear = Math.round(Math.max(0, heroActions.value.getBoundingClientRect().bottom - box.top))
  if (clear !== heroClear.value) heroClear.value = clear
  // Mirrors `layoutHero` in showcase.ts.
  markY.value = Math.round((clear + 16 + box.height - 92) / 2)
  const title = heroTitle.value
  if (title) {
    const parts = [title, title.nextElementSibling, heroActions.value].filter(Boolean).map(el => el!.getBoundingClientRect())
    const copy = {
      left: Math.round(Math.min(...parts.map(r => r.left)) - box.left),
      top: Math.round(Math.min(...parts.map(r => r.top)) - box.top),
      right: Math.round(Math.max(...parts.map(r => r.right)) - box.left),
      bottom: clear,
    }
    const c = heroCopy.value
    if (!c || c.left !== copy.left || c.top !== copy.top || c.right !== copy.right || c.bottom !== copy.bottom) heroCopy.value = copy
  }
}
useResizeObserver([hero, heroActions], measureHeroClear)
// The actions rise in on a transform; measure again once they have landed.
useEventListener(heroActions, 'animationend', measureHeroClear)
const paused = ref(false)
const { status: shareStatus, fallbackUrl: shareUrl, sharing, share } = useShare()

const title = 'Vitrum — Custom 3D icons from any logo'
useSeoMeta({
  title,
  description: 'Turn an SVG or PNG logo into a 3D icon in glass, metal or colour. Export a PNG, a GLB for three.js or an STL for print. Free, in your browser, no sign-up.',
  ogTitle: title,
  ogDescription: 'Drop in an SVG, pick a finish, export PNG, GLB or STL. No Blender required.',
  ogType: 'website',
  ogImage: socialImage,
  ogImageWidth: 1200,
  ogImageHeight: 630,
  ogImageAlt: 'Glass and metal 3D icons made with Vitrum.',
  twitterCard: 'summary_large_image',
  twitterTitle: title,
  twitterDescription: 'SVG in, glass and metal 3D icons out. PNG, GLB and STL export, right in your browser.',
  twitterImage: socialImage,
})

function restoreFinish(value: unknown) {
  preset.value = typeof value === 'string' && looks.some(look => look.id === value) ? value : HERO_FINISH
}

// Nuxt restores a prerendered page's query after suspense resolves, later than mounted.
// Read the final URL once that restoration has completed; keep later navigations reactive.
onNuxtReady(() => restoreFinish(new URLSearchParams(window.location.search).get('finish')))
watch(() => route.query.finish, restoreFinish)
// Keep the address shareable: the current finish rides along in `?finish=` without a navigation.
watch(preset, (value) => {
  if (!import.meta.client) return
  const url = new URL(window.location.href)
  if (value === HERO_FINISH) url.searchParams.delete('finish')
  else url.searchParams.set('finish', value)
  history.replaceState(history.state, '', url)
})

// R toggles auto-rotate, same as in the studio.
useEventListener('keydown', (e: KeyboardEvent) => {
  if (isEditableTarget(e.target)) return
  if (e.metaKey || e.ctrlKey || e.altKey || e.key.toLowerCase() !== 'r' || !live.value) return
  paused.value = !paused.value
})

function shareLook() {
  const url = new URL('/', window.location.origin)
  url.searchParams.set('finish', preset.value)
  void share({ title: 'Vitrum', text: 'Custom 3D icons from any logo, made in the browser.', url: url.href })
}

// The hero's file field: the tool's front door. A file dropped anywhere on the page, or chosen
// here, is handed to the studio, which opens with it. `markRaw` keeps the File out of Nuxt's
// reactive state proxy, which the decoders would reject.
const handoff = useState<File | null>('studio-handoff', () => null)
const dropping = ref(false)
function openInStudio(file?: File | null) {
  if (!file) return
  handoff.value = markRaw(file)
  void navigateTo('/studio')
}
const carriesFiles = (event: DragEvent) => !!event.dataTransfer?.types.includes('Files')
useEventListener('dragover', (event: DragEvent) => {
  if (!carriesFiles(event)) return
  event.preventDefault()
  dropping.value = true
})
useEventListener('dragleave', (event: DragEvent) => {
  if (!event.relatedTarget) dropping.value = false
})
useEventListener('drop', (event: DragEvent) => {
  if (!carriesFiles(event)) return
  event.preventDefault()
  dropping.value = false
  openInStudio(event.dataTransfer?.files[0])
})

/* A hero headline line: solid ink, risen into place. */
const heroLine = 'block animate-rise'
/* The print's "Remix" chip rises on hover or keyboard focus; under reduced motion it only fades. */
const remixChip = 'origin-bottom translate-y-1 scale-[.96] opacity-0 blur-[3px] transition-[opacity,filter,translate,scale] duration-[220ms,220ms,320ms,320ms] ease-out group-hover:translate-y-0 group-hover:scale-100 group-hover:opacity-100 group-hover:blur-[0px] group-focus-visible:translate-y-0 group-focus-visible:scale-100 group-focus-visible:opacity-100 group-focus-visible:blur-[0px] motion-reduce:translate-y-0 motion-reduce:scale-100 motion-reduce:blur-[0px] motion-reduce:transition-opacity'
</script>

<template>
  <!--
    Spacing: one section rhythm (--section), one card inset (8px, so inner radii are the outer
    radius minus 8), one heading-to-content gap. Each section has its own form so the page doesn't
    repeat itself: a stage, one drawing, a gallery, one panel, a plain list.
  -->
  <main
    id="main-content"
    class="relative overflow-clip bg-shell text-ink [--section:clamp(128px,13vw,200px)]"
  >
    <!-- One centred column on every screen: headline, one sentence, the file field, then the
         mark standing under them with its finish bar. A screen tall on desktop; on phones only as
         tall as its content, so the next section shows. Behind it, a pane of fluted glass. -->
    <section
      ref="hero"
      class="relative h-svh max-h-[940px] min-h-[640px] bg-shell max-tab:h-auto max-tab:max-h-none max-tab:min-h-0"
      aria-labelledby="hero-title"
    >
      <FlutedGlass />
      <!-- The canvas paints the flat table; its edges fade out so the mark's pool of table melts
           into the glass instead of ending in a box. -->
      <HeroStudio
        class="z-0 [mask-image:radial-gradient(circle_at_50%_var(--mark-y,72%),#000_150px,transparent_300px)]"
        :style="markY ? { '--mark-y': `${markY}px` } : undefined"
        :preset="preset"
        :paused="paused"
        :clear="heroClear"
        :copy="heroCopy"
        @ready="live = true"
        @unavailable="live = false"
      />

      <div class="frame pointer-events-none relative z-[2] flex h-full flex-col items-center pt-[clamp(112px,17svh,184px)] text-center max-tab:pt-[100px] max-tab:pb-[252px]">
        <h1
          id="hero-title"
          ref="heroTitle"
          class="heading-hero flex flex-col pb-[0.08em] max-2xs:text-[38px]"
        >
          <span :class="heroLine">Custom 3D icons</span>
          <span :class="[heroLine, 'animation-delay-60']">from any logo.</span>
        </h1>
        <p class="mt-6 max-w-[40ch] animate-rise text-lead text-balance animation-delay-120 max-2xs:text-[17px]">
          Turn any SVG or PNG into a 3D icon in glass, metal or colour. Export a PNG, a GLB or an STL.
        </p>
        <div
          ref="heroActions"
          class="pointer-events-auto mt-9 flex w-full animate-rise justify-center animation-delay-180"
        >
          <FileField
            :dropping="dropping"
            @pick="openInStudio"
          />
        </div>
      </div>

      <!-- Docked on the screen's lower edge once the scene is live: before that there is nothing to re-finish. -->
      <div class="absolute inset-x-0 bottom-[max(28px,env(safe-area-inset-bottom))] z-[2] flex h-12 justify-center max-phone:bottom-[max(20px,env(safe-area-inset-bottom))]">
        <Transition
          enter-active-class="transition-[opacity,translate] duration-[420ms] ease-out"
          enter-from-class="translate-y-2 opacity-0 motion-reduce:translate-y-0"
        >
          <HeroFinishBar
            v-if="live"
            v-model="preset"
            :looks="looks"
          />
        </Transition>
      </div>
    </section>

    <section
      id="features"
      class="frame scroll-mt-24 pt-(--section)"
      aria-labelledby="features-title"
    >
      <SectionHeading
        id="features-title"
        title="From flat SVG to finished 3D asset"
        text="Everything you need to ship custom 3D icons for a site, an app or a deck, without opening a 3D tool."
      />

      <!-- Below the fold: server-rendered as usual, hydrated (and its JS fetched) once scrolled to.
           The glass is passed in as a slot so the lazy chunk imports nothing from this page's. -->
      <LazyIsoPipeline hydrate-on-visible>
        <template #backdrop>
          <FlutedGlass mask="radial-gradient(ellipse 50% 50% at 50% 50%, #000 14%, transparent 100%)" />
        </template>
      </LazyIsoPipeline>
    </section>

    <section
      id="examples"
      class="frame scroll-mt-24 pt-(--section)"
      aria-labelledby="examples-title"
    >
      <SectionHeading
        id="examples-title"
        title="Made from logos you know"
        text="Each render came straight out of the studio at its default settings. Open one to remix it, or drop in your own mark."
      />
      <!-- A shelf, not a grid of cards: six marks standing straight on the table, each captioned
           with its name and a swatch of its finish. It wraps to three, then two, on narrower screens. -->
      <ul class="grid grid-cols-6 gap-x-4 gap-y-8 max-desk:grid-cols-3 max-desk:gap-x-5 max-desk:gap-y-10 max-fold:grid-cols-2 max-fold:gap-x-4">
        <li
          v-for="example in LANDING_EXAMPLES"
          :key="example.id"
        >
          <NuxtLink
            :to="{ path: '/studio', query: { sample: example.id, finish: example.preset } }"
            class="group flex flex-col items-center gap-1 rounded-[20px] text-center press focus-ring [--press:.98] [--ring-offset:6px]"
            :aria-label="`Open the ${example.name} example in ${example.finish.toLowerCase()} in the studio`"
          >
            <span class="relative block aspect-square w-full">
              <img
                :src="`/images/${example.image}.webp`"
                :alt="`${example.name} logo rendered in 3D, ${example.finish.toLowerCase()}`"
                width="1024"
                height="1024"
                loading="lazy"
                decoding="async"
                class="absolute inset-0 block size-full object-cover [mask-image:radial-gradient(closest-side,#000_62%,transparent)] transition-[scale] duration-[1100ms] ease-out group-hover:scale-[1.04] motion-reduce:transition-none"
              >
              <!-- Rises on hover or keyboard focus: what the click does. -->
              <span
                class="absolute right-1/2 bottom-1 flex h-7 translate-x-1/2 items-center gap-1.5 rounded-full bg-surface/90 pr-[3px] pl-2.5 text-[12.5px] font-medium tracking-[-0.005em] text-ink shadow-[0_0_0_1px_rgba(38,40,46,.05),0_6px_16px_-6px_rgba(38,40,46,.22)] backdrop-blur-md"
                :class="remixChip"
                aria-hidden="true"
              >
                Remix
                <span class="grid size-[22px] shrink-0 place-items-center rounded-full bg-primary text-primary-foreground">
                  <Icon
                    name="arrow-up-right"
                    :size="12"
                  />
                </span>
              </span>
            </span>
            <span class="flex min-w-0 flex-col items-center gap-1">
              <strong class="truncate text-[15px] font-medium tracking-[-0.012em] text-ink">{{ example.name }}</strong>
              <small class="flex min-w-0 items-center gap-1.5 text-[13.5px] text-ink-3">
                <span
                  class="size-[11px] shrink-0 rounded-full"
                  :style="exampleSwatch(example.preset)"
                />
                <span class="truncate">{{ example.finish }}</span>
              </small>
            </span>
          </NuxtLink>
        </li>
      </ul>
      <p class="mx-auto mt-12 max-w-[60ch] text-center text-[14px] leading-[1.55] text-balance text-ink-3">
        Logos belong to their owners and appear only to show what Vitrum can do. Vitrum isn’t affiliated with these brands.
      </p>
    </section>

    <section
      id="export"
      class="frame scroll-mt-24 pt-(--section)"
      aria-labelledby="export-title"
    >
      <SectionHeading
        id="export-title"
        title="One icon, three files"
        text="Each export is made for where it goes next: a flat image for your designs, a model for the web, a mesh for the printer."
      />
      <LazyExportFormats hydrate-on-visible />
    </section>

    <!-- The close: the hero's own move again. The same glass, the same file field. -->
    <section
      class="frame pt-(--section)"
      aria-labelledby="closing-title"
    >
      <div class="relative flex flex-col items-center py-20 text-center max-tab:py-14">
        <FlutedGlass mask="radial-gradient(ellipse 50% 50% at 50% 50%, #000 10%, transparent 100%)" />
        <h2
          id="closing-title"
          class="relative heading-section max-w-[14ch]"
        >
          Your next icon set is a minute away.
        </h2>
        <p class="relative mt-5 text-lead">
          Drop in your SVG, pick a finish, export.
        </p>
        <FileField
          class="relative mt-9"
          :dropping="dropping"
          @pick="openInStudio"
        />
        <button
          type="button"
          class="relative mt-5 inline-flex min-h-11 items-center gap-2 rounded-full px-3 text-[15px] text-ink-2 press focus-ring [--ring-offset:2px] hover:text-ink disabled:opacity-60"
          :disabled="sharing"
          @click="shareLook"
        >
          <Icon
            name="share"
            :size="15"
          /> Share Vitrum
        </button>
        <p
          v-if="shareStatus"
          class="relative mt-1 text-[15px] text-ink-2"
          role="status"
        >
          {{ shareStatus }}
        </p>
        <label
          v-if="shareUrl"
          class="relative mt-3 block w-[min(440px,100%)] text-left text-[15px]"
        >Share this link<input
          :value="shareUrl"
          readonly
          class="mt-1.5 block w-full rounded-[12px] bg-surface p-2.5 shadow-raise focus-ring [--ring-offset:3px]"
          @focus="($event.target as HTMLInputElement).select()"
        ></label>
      </div>
    </section>

    <!-- A plain list on the table, divided by hairlines. -->
    <section
      id="questions"
      class="frame scroll-mt-24 pt-(--section) pb-[calc(var(--section)*.75)]"
      aria-labelledby="faq-title"
    >
      <SectionHeading
        id="faq-title"
        title="Questions"
        text="The short answers. The studio explains the rest as you go."
      />
      <div class="mx-auto max-w-[760px] border-t border-hairline-strong">
        <details
          v-for="faq in LANDING_FAQS"
          :key="faq.question"
          class="faq group border-b border-hairline-strong"
        >
          <summary class="flex min-h-[80px] cursor-pointer list-none items-center justify-between gap-6 py-5 text-[18px] font-medium tracking-[-0.018em] text-ink focus-ring [--ring-offset:-2px] focus-visible:rounded-[6px] [&::-webkit-details-marker]:hidden">
            {{ faq.question }}
            <span class="grid size-8 shrink-0 place-items-center rounded-full text-ink-3 shadow-[inset_0_0_0_1px_var(--hairline-strong)] transition-[rotate,background-color,color,box-shadow] duration-[380ms,200ms,200ms,200ms] ease-[var(--ease-spring),ease,ease,ease] group-open:rotate-45 group-open:bg-ink group-open:text-shell group-open:shadow-none group-hover:text-ink motion-reduce:transition-none">
              <Icon
                name="plus"
                :size="15"
              />
            </span>
          </summary>
          <p class="max-w-[60ch] pr-14 pb-8 text-[17px] leading-[1.65] text-ink-2 max-tab:pr-0">
            {{ faq.answer }}
          </p>
        </details>
      </div>
    </section>
  </main>
</template>

