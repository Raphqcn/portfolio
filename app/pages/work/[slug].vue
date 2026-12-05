<!-- work > [slug].vue : project case study -->
<script setup lang="ts">
import type { Project } from "~/types/content";

const route = useRoute();
const { data: site } = await useSite();
const { data: project, error } = await useFetch<Project>(
  `/api/projects/${route.params.slug}`,
);

if (error.value || !project.value) {
  throw createError({ statusCode: 404, statusMessage: "Project not found", fatal: true });
}

useSeoMeta({
  title: () => `${project.value?.title} — ${site.value?.name}`,
  description: () => project.value?.summary,
});

const isExternal = (url?: string) => !!url?.startsWith("http");

const meta = computed(() =>
  [
    { label: "Role", value: project.value?.role },
    { label: "Year", value: project.value?.year },
    { label: "Type", value: project.value?.category },
    { label: "Stack", value: project.value?.stack?.join(", ") },
  ].filter((m) => m.value),
);
</script>

<template>
  <main v-if="project" class="pt-32 pb-12 md:pt-44">
    <!-- Intro -->
    <header class="site-container text-center">
      <p class="text-small text-muted">{{ project.category }} · {{ project.year }}</p>
      <h1 class="mt-4 text-hero text-ink">{{ project.title }}</h1>
      <p class="mx-auto mt-6 max-w-2xl text-subhead text-copy">{{ project.summary }}</p>

      <div class="mt-10 flex flex-wrap items-center justify-center gap-x-8 gap-y-4">
        <NuxtLink
          v-if="project.link"
          :to="project.link"
          :target="isExternal(project.link) ? '_blank' : undefined"
          class="btn-primary"
        >
          Visit the project
        </NuxtLink>
        <NuxtLink v-if="project.source" :to="project.source" target="_blank" class="link-chevron">
          View the source
          <Icon name="lucide:chevron-right" :size="18" />
        </NuxtLink>
      </div>
    </header>

    <!-- Cover -->
    <div v-if="project.thumbnail" class="site-container mt-20">
      <NuxtImg
        :src="`/images/thumbnails/${project.thumbnail}`"
        :alt="project.title"
        class="w-full rounded-[2rem]"
        format="webp"
      />
    </div>

    <!-- Facts -->
    <dl
      class="site-container mt-20 grid grid-cols-2 gap-y-10 text-center md:grid-cols-4"
    >
      <div v-for="item in meta" :key="item.label" class="px-4">
        <dt class="text-small text-muted">{{ item.label }}</dt>
        <dd class="mt-2 text-body font-medium text-ink">{{ item.value }}</dd>
      </div>
    </dl>

    <!-- Case study -->
    <div class="mx-auto mt-20 max-w-prose px-6 sm:px-8">
      <div class="article-content" v-html="project.html" />
    </div>

    <!-- Next project -->
    <div v-if="project.next" class="site-container mt-32">
      <NuxtLink
        :to="`/work/${project.next.slug}`"
        class="group block rounded-[2rem] bg-tile px-6 py-16 text-center transition-colors hover:bg-tile-strong md:py-20"
      >
        <p class="text-small text-muted">Next project</p>
        <p class="mt-3 text-headline text-ink">{{ project.next.title }}</p>
        <span class="link-chevron mt-6">
          Learn more
          <Icon name="lucide:chevron-right" :size="18" />
        </span>
      </NuxtLink>
    </div>
  </main>
</template>
