<script setup lang="ts">
const links = [
  { href: '#features', label: 'Features' },
  { href: '#examples', label: 'Examples' },
  { href: '#export', label: 'Exports' },
  { href: '#questions', label: 'Questions' },
]
const link = 'inline-flex min-h-9 items-center gap-[7px] rounded-full text-ink-2 press focus-ring [--ring-offset:4px] hover:text-ink pointer-coarse:min-h-11'
</script>

<template>
  <!-- The nav again, at rest: the mark, the same links, the way back up. Then one line of credit. -->
  <footer class="border-t border-hairline bg-shell pb-[env(safe-area-inset-bottom)]">
    <div class="frame">
      <div class="grid grid-cols-[1fr_auto_1fr] items-center gap-6 pt-12 pb-10 text-[15px] max-tab:grid-cols-1 max-tab:justify-items-center max-tab:gap-5 max-tab:pt-10 max-tab:pb-8">
        <NuxtLink
          to="/"
          class="flex items-center gap-[9px] justify-self-start rounded-full text-ink press focus-ring [--ring-offset:4px] max-tab:justify-self-center"
          aria-label="Vitrum home"
        >
          <BrandMark :size="26" />
          <span class="text-[16px] font-semibold tracking-[-.03em]">Vitrum</span>
        </NuxtLink>
        <nav
          class="flex flex-wrap items-center justify-center gap-x-8 gap-y-1 max-tab:gap-x-6"
          aria-label="Footer"
        >
          <a
            v-for="item in links"
            :key="item.href"
            :href="item.href"
            :class="link"
          >{{ item.label }}</a>
          <NuxtLink
            to="/studio"
            :class="link"
          >
            Studio
          </NuxtLink>
        </nav>
        <a
          href="#main-content"
          class="justify-self-end max-tab:justify-self-center"
          :class="link"
        >
          Back to top
          <Icon
            name="arrow-up"
            :size="14"
          />
        </a>
      </div>
      <div class="flex items-center justify-between gap-5 pb-8 text-[14px] text-ink-3 max-tab:flex-col max-tab:gap-1.5 max-tab:text-center">
        <span>Custom 3D icons, made in your browser.</span>
        <span>Made by <a
          href="https://volkanakielle.com"
          target="_blank"
          rel="noopener"
          class="font-medium text-ink-2 transition-colors focus-ring [--ring-offset:3px] hover:text-ink focus-visible:rounded-[3px]"
        >Volkan</a></span>
      </div>
    </div>
  </footer>
</template>
