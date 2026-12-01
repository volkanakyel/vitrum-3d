<script setup lang="ts">
/**
 * The landing page's file field: the tool's front door, in the hero and again at the close. One
 * control: drop a file on it (the page listens for drops anywhere and passes `dropping`), or
 * choose one. It only reports the file; the page hands it to the studio.
 */
defineProps<{ dropping?: boolean }>()
const emit = defineEmits<{ pick: [file: File] }>()
const input = useTemplateRef<HTMLInputElement>('input')
function onChange(event: Event) {
  const el = event.target as HTMLInputElement
  const file = el.files?.[0]
  if (file) emit('pick', file)
  el.value = ''
}
</script>

<template>
  <div
    class="flex h-14 w-[min(440px,100%)] items-center gap-3 rounded-full bg-surface pr-[7px] pl-5 shadow-raise outline-2 outline-offset-2 transition-[outline-color] duration-200"
    :class="dropping ? 'outline-ink' : 'outline-transparent'"
  >
    <Icon
      name="upload"
      :size="16"
      class="shrink-0 text-ink-3"
    />
    <span
      class="min-w-0 flex-1 truncate text-left text-[15px] text-ink-3"
      aria-live="polite"
    >
      <template v-if="dropping">Drop to open it in the studio</template>
      <template v-else>
        <span class="hover-none:hidden">Drop an SVG or PNG here</span>
        <span class="hidden hover-none:inline">SVG, PNG, JPG or WebP</span>
      </template>
    </span>
    <SiteButton
      size="md"
      class="pr-4"
      @click="input?.click()"
    >
      Choose image
    </SiteButton>
    <input
      ref="input"
      type="file"
      accept="image/svg+xml,image/png,image/jpeg,image/webp,.svg"
      class="sr-only"
      tabindex="-1"
      aria-hidden="true"
      @change="onChange"
    >
  </div>
</template>
