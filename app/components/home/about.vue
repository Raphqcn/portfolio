<!-- home > about.vue : one statement, then the stack -->
<script setup lang="ts">
const { data: site } = await useSite();
</script>

<template>
  <section id="about" class="scroll-mt-12 py-24 md:py-32">
    <div class="site-container">
      <div class="mx-auto max-w-4xl rounded-[2rem] bg-tile px-6 py-16 text-center md:px-16 md:py-24">
        <h2 class="text-headline text-ink">About.</h2>
        <p class="mx-auto mt-8 max-w-3xl text-subhead text-copy">{{ site?.about }}</p>

        <ul class="mt-14 flex flex-wrap items-center justify-center gap-x-10 gap-y-6">
          <li
            v-for="tech in site?.stack"
            :key="tech.name"
            class="flex flex-col items-center gap-3 text-small text-copy"
          >
            <Icon :name="tech.icon" :size="28" class="text-ink" />
            {{ tech.name }}
          </li>
        </ul>
      </div>
    </div>
  </section>
</template>
