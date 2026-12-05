<!-- ui > footer.vue : centered contact call, then a quiet footer line -->
<script setup lang="ts">
const { data: site } = await useSite();

// Mail if provided, otherwise the first social link
const contactLink = computed(() =>
  site.value?.contact.email
    ? `mailto:${site.value.contact.email}`
    : site.value?.socials[0]?.url,
);
const contactLabel = computed(() =>
  site.value?.contact.email ? "Send an email" : `Reach me on ${site.value?.socials[0]?.name}`,
);
</script>

<template>
  <!-- Contact -->
  <section id="contact" class="scroll-mt-12 py-32 md:py-44">
    <div class="site-container text-center">
      <h2 class="text-headline text-ink">{{ site?.contact.title }}</h2>
      <p v-if="site?.availability" class="mt-5 text-subhead text-copy">
        {{ site.availability }}.
      </p>
      <div class="mt-10 flex flex-wrap items-center justify-center gap-x-8 gap-y-4">
        <NuxtLink
          v-if="contactLink"
          :to="contactLink"
          :target="site?.contact.email ? undefined : '_blank'"
          class="btn-primary"
        >
          {{ contactLabel }}
        </NuxtLink>
      </div>
    </div>
  </section>

  <!-- Footer -->
  <footer class="border-t border-hairline">
    <div
      class="site-container flex flex-col gap-4 py-8 text-micro text-muted sm:flex-row sm:items-center sm:justify-between"
    >
      <p>© {{ new Date().getFullYear() }} {{ site?.name }}. {{ site?.role }}, {{ site?.location }}.</p>
      <div class="flex items-center gap-6">
        <NuxtLink
          v-for="social in site?.socials"
          :key="social.name"
          :to="social.url"
          target="_blank"
          class="transition-colors hover:text-ink"
        >
          {{ social.name }}
        </NuxtLink>
      </div>
    </div>
  </footer>
</template>
