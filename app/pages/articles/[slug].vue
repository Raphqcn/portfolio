<!-- articles > [slug].vue -->
<script setup lang="ts">
import type { Article } from "~/types/content";

const route = useRoute();
const { data: site } = await useSite();
const { data: post, error } = await useFetch<Article>(
  `/api/articles/${route.params.slug}`,
);

if (error.value || !post.value) {
  throw createError({ statusCode: 404, statusMessage: "Article not found", fatal: true });
}

useSeoMeta({
  title: () => `${post.value?.title} — ${site.value?.name}`,
  description: () => post.value?.description,
  ogTitle: () => post.value?.title,
  ogDescription: () => post.value?.description,
});
</script>

<template>
  <main v-if="post" class="pt-32 pb-12 md:pt-44">
    <article>
      <header class="site-container text-center">
        <p class="text-small text-muted">
          <time :datetime="post.date">{{ formatDate(post.date) }}</time>
          · {{ post.readingTime }} min read
          <template v-if="post.tags?.length"> · {{ post.tags.join(", ") }}</template>
        </p>
        <h1 class="mx-auto mt-5 max-w-4xl text-headline text-ink">{{ post.title }}</h1>
        <p v-if="post.description" class="mx-auto mt-6 max-w-2xl text-subhead text-copy">
          {{ post.description }}
        </p>
      </header>

      <div v-if="post.thumbnail" class="site-container mt-16">
        <NuxtImg
          :src="`/images/thumbnails/${post.thumbnail}`"
          :alt="post.title"
          class="mx-auto w-full max-w-5xl rounded-[2rem]"
          format="webp"
        />
      </div>

      <div class="mx-auto mt-16 max-w-prose px-6 sm:px-8">
        <div class="article-content" v-html="post.html" />

        <NuxtLink to="/writing" class="link-chevron mt-16">
          <Icon name="lucide:chevron-left" :size="18" />
          All articles
        </NuxtLink>
      </div>
    </article>
  </main>
</template>
