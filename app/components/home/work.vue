<!-- home > work.vue : one large product-style tile per project -->
<script setup lang="ts">
import type { ProjectMeta } from "~/types/content";

const { data: projects } = await useFetch<ProjectMeta[]>("/api/projects");

const isExternal = (url?: string) => !!url?.startsWith("http");
</script>

<template>
  <section id="work" class="scroll-mt-12 py-24 md:py-32">
    <div class="site-container">
      <UiSectionHead title="Selected work." subtitle="Things I designed, built and shipped." />

      <div class="space-y-6">
        <article
          v-for="project in projects"
          :key="project.slug"
          class="overflow-hidden rounded-[2rem] bg-tile pt-14 text-center md:pt-20"
        >
          <div class="px-6">
            <p class="text-small text-muted">{{ project.category }} · {{ project.year }}</p>
            <h3 class="mt-3 text-headline text-ink">{{ project.title }}</h3>
            <p class="mx-auto mt-4 max-w-2xl text-subhead text-copy">{{ project.summary }}</p>

            <div class="mt-8 flex flex-wrap items-center justify-center gap-x-8 gap-y-3">
              <NuxtLink :to="`/work/${project.slug}`" class="link-chevron">
                Learn more
                <Icon name="lucide:chevron-right" :size="18" />
              </NuxtLink>
              <NuxtLink
                v-if="project.link && isExternal(project.link)"
                :to="project.link"
                target="_blank"
                class="link-chevron"
              >
                Visit
                <Icon name="lucide:arrow-up-right" :size="16" />
              </NuxtLink>
            </div>
          </div>

          <!-- Visual -->
          <NuxtLink
            :to="`/work/${project.slug}`"
            class="mx-auto mt-14 block max-w-5xl px-6 md:mt-16 md:px-12"
            :aria-label="project.title"
          >
            <div class="aspect-[16/9] overflow-hidden rounded-t-2xl bg-tile-strong">
              <NuxtImg
                v-if="project.thumbnail"
                :src="`/images/thumbnails/${project.thumbnail}`"
                :alt="project.title"
                class="size-full object-cover object-top"
                format="webp"
              />
              <div
                v-else
                class="flex size-full items-center justify-center bg-[radial-gradient(ellipse_at_50%_0%,rgba(61,110,245,0.35),transparent_70%)]"
              >
                <span class="text-hero text-ink/10">{{ project.title }}</span>
              </div>
            </div>
          </NuxtLink>
        </article>
      </div>
    </div>
  </section>
</template>
