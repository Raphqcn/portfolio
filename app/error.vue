<template>
  <div class="flex min-h-svh items-center justify-center bg-canvas px-6 text-center font-sans antialiased">
    <div class="max-w-xl">
      <p class="text-small text-muted">Error {{ error?.statusCode || 404 }}</p>
      <h1 class="mt-4 text-headline text-ink">This page doesn't exist yet.</h1>
      <p class="mt-5 text-subhead text-copy">
        The site is still growing. In the meantime, my work is on GitHub.
      </p>

      <div class="mt-10 flex flex-wrap items-center justify-center gap-x-8 gap-y-4">
        <NuxtLink to="https://github.com/Raphqcn" target="_blank" class="btn-primary">
          Explore my GitHub
        </NuxtLink>
        <button class="link-chevron" @click="handleError">
          Back to home
          <Icon name="lucide:chevron-right" :size="18" />
        </button>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
// Nuxt injects the 'error' prop into this root file
defineProps({
  error: Object,
});

// Clear the error state and go back home
const handleError = () => clearError({ redirect: "/" });
</script>
