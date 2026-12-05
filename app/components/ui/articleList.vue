<!-- ui > articleList.vue : one quiet row per article -->
<script setup lang="ts">
import type { ArticleMeta } from "~/types/content";

defineProps<{
  articles: ArticleMeta[];
}>();
</script>

<template>
  <ul class="divide-y divide-hairline border-y border-hairline">
    <li v-for="article in articles" :key="article.slug">
      <NuxtLink :to="`/articles/${article.slug}`" class="group block py-8">
        <p class="text-small text-muted">
          <time :datetime="article.date">{{ formatDate(article.date) }}</time>
          · {{ article.readingTime }} min read
        </p>
        <h3 class="mt-2 text-subhead font-semibold text-ink transition-colors group-hover:text-link">
          {{ article.title }}
        </h3>
        <p v-if="article.description" class="mt-2 text-body text-copy">
          {{ article.description }}
        </p>
      </NuxtLink>
    </li>
  </ul>
</template>
