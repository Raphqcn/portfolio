<!-- home > hero.vue : full-height centered statement -->
<script setup lang="ts">
const { data: site } = await useSite();
</script>

<template>
  <section class="relative flex min-h-svh items-center overflow-hidden pt-12">
    <!-- Soft light under the headline -->
    <div
      class="pointer-events-none absolute left-1/2 top-[60%] h-[28rem] w-[56rem] max-w-[140vw] -translate-x-1/2 -translate-y-1/2 rounded-full bg-primary/15 blur-[140px]"
    ></div>

    <div class="site-container relative text-center">
      <p v-if="site?.availability" class="inline-flex items-center gap-2 text-small text-copy">
        <span class="size-1.5 rounded-full bg-success"></span>
        {{ site.availability }}
      </p>

      <h1 class="mt-6 text-hero text-ink">{{ site?.name }}</h1>

      <p class="mx-auto mt-6 max-w-2xl text-subhead text-copy">
        {{ site?.intro }}
      </p>

      <div class="mt-10 flex flex-wrap items-center justify-center gap-x-8 gap-y-4">
        <NuxtLink to="/#work" class="btn-primary">View my work</NuxtLink>
        <NuxtLink to="#contact" class="link-chevron">
          Get in touch
          <Icon name="lucide:chevron-right" :size="18" />
        </NuxtLink>
      </div>
    </div>
  </section>
</template>
