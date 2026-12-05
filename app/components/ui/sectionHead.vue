<!-- ui > sectionHead.vue : centered headline + optional subhead -->
<script setup lang="ts">
defineProps<{
  title: string;
  subtitle?: string;
}>();
</script>

<template>
  <div class="mx-auto max-w-3xl pb-16 text-center md:pb-20">
    <h2 class="text-headline text-ink">{{ title }}</h2>
    <p v-if="subtitle" class="mt-5 text-subhead text-copy">{{ subtitle }}</p>
    <slot />
  </div>
</template>
