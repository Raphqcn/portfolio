<!-- writing.vue page : every article -->
<script setup lang="ts">
import type { ArticleMeta } from "~/types/content";

const { data: site } = await useSite();
const { data: articles } = await useFetch<ArticleMeta[]>("/api/articles");

useSeoMeta({
  title: () => `Writing — ${site.value?.name}`,
  description: "Articles about building for the web.",
});
</script>

<template>
  <main class="pt-40 pb-12 md:pt-52">
    <div class="site-container">
      <div class="mx-auto max-w-3xl text-center">
        <h1 class="text-hero text-ink">Writing.</h1>
        <p class="mt-6 text-subhead text-copy">
          Notes and lessons learned while building things for the web.
        </p>
      </div>

      <div class="mx-auto mt-20 max-w-prose md:mt-28">
        <UiArticleList :articles="articles ?? []" />
        <p v-if="!articles?.length" class="py-12 text-center text-copy">
          The first article is on its way.
        </p>
      </div>
    </div>
  </main>
</template>
