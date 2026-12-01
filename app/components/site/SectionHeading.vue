<script setup lang="ts">
/** A landing section's heading: title, then a short note, centred the way the hero is set. */
defineProps<{ id: string; title: string; text: string }>()
</script>

<template>
  <div class="mb-14 flex flex-col items-center gap-5 text-center max-tab:mb-10">
    <h2
      :id="id"
      class="heading-section max-w-[18ch]"
    >
      {{ title }}
    </h2>
    <p class="max-w-[46ch] text-lead text-balance">
      {{ text }}
    </p>
  </div>
</template>
