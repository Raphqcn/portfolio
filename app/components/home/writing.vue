<!-- home > writing.vue : latest articles -->
<script setup lang="ts">
import type { ArticleMeta } from "~/types/content";

const LATEST = 3;

const { data: articles } = await useFetch<ArticleMeta[]>("/api/articles");
const latest = computed(() => (articles.value ?? []).slice(0, LATEST));
</script>

<template>
  <section v-if="latest.length" id="writing" class="scroll-mt-12 py-24 md:py-32">
    <div class="site-container">
      <UiSectionHead title="Writing." subtitle="Notes from building for the web." />

      <div class="mx-auto max-w-prose">
        <UiArticleList :articles="latest" />

        <div class="mt-10 text-center">
          <NuxtLink to="/writing" class="link-chevron">
            All articles
            <Icon name="lucide:chevron-right" :size="18" />
          </NuxtLink>
        </div>
      </div>
    </div>
  </section>
</template>
