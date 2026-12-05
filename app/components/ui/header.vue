<!-- ui > header.vue : thin translucent bar, name left, links right -->
<script setup lang="ts">
const { data: site } = await useSite();

const isMenuOpen = ref(false);

const links = [
  { name: "Work", to: "/#work" },
  { name: "Writing", to: "/writing" },
  { name: "About", to: "/#about" },
  { name: "Contact", to: "#contact" },
];

// Close the mobile menu on navigation
const route = useRoute();
watch(() => route.fullPath, () => (isMenuOpen.value = false));

// Lock page scroll while the mobile sheet is open
watch(isMenuOpen, (open) => {
  if (import.meta.client) document.body.style.overflow = open ? "hidden" : "";
});
</script>

<template>
  <header class="fixed inset-x-0 top-0 z-50 bg-canvas/70 backdrop-blur-xl backdrop-saturate-150">
    <div class="site-container flex h-12 items-center justify-between">
      <NuxtLink to="/" class="text-small font-semibold tracking-tight text-ink">
        {{ site?.name }}
      </NuxtLink>

      <nav class="hidden md:flex items-center gap-8">
        <NuxtLink
          v-for="link in links"
          :key="link.to"
          :to="link.to"
          class="text-micro text-copy transition-colors hover:text-ink"
        >
          {{ link.name }}
        </NuxtLink>
      </nav>

      <button
        class="md:hidden -mr-2 flex size-10 items-center justify-center text-ink"
        :aria-label="isMenuOpen ? 'Close menu' : 'Open menu'"
        :aria-expanded="isMenuOpen"
        @click="isMenuOpen = !isMenuOpen"
      >
        <Icon :name="isMenuOpen ? 'lucide:x' : 'lucide:menu'" :size="20" />
      </button>
    </div>

    <!-- Mobile sheet -->
    <nav
      v-if="isMenuOpen"
      class="md:hidden fixed inset-x-0 top-12 bottom-0 bg-canvas px-6 pt-8 flex flex-col gap-2"
    >
      <NuxtLink
        v-for="link in links"
        :key="link.to"
        :to="link.to"
        class="py-2 text-title text-ink"
        @click="isMenuOpen = false"
      >
        {{ link.name }}
      </NuxtLink>
    </nav>
  </header>
</template>
