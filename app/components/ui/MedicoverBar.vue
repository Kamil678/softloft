<template>
  <div
    v-if="compact"
    class="flex flex-col items-center gap-3 rounded-xl border border-border bg-surface px-4 py-3 text-center sm:flex-row sm:gap-5 sm:px-6 sm:text-left"
  >
    <span class="shrink-0 rounded-md bg-white px-2.5 py-1.5 ring-1 ring-border">
      <NuxtImg :src="logo" height="56" format="webp" alt="Medicover Sport" class="h-6 w-auto sm:h-7" loading="lazy" />
    </span>
    <p class="text-sm leading-relaxed text-text">
      <span class="font-semibold">{{ $t("medicover.compactTitle") }}</span>&#32;<span class="text-text-muted">{{
        $t("medicover.compactText")
      }}</span>
    </p>
  </div>

  <div
    v-else
    class="flex flex-col items-center gap-6 rounded-2xl border border-accent/30 bg-surface p-6 text-center shadow-sm md:flex-row md:gap-10 md:p-8 md:text-left"
  >
    <span class="shrink-0 rounded-xl bg-white px-5 py-4 ring-1 ring-border">
      <NuxtImg :src="logo" height="96" format="webp" alt="Medicover Sport" class="h-10 w-auto md:h-12" loading="lazy" />
    </span>
    <div class="flex-1">
      <p class="text-xs font-semibold tracking-[0.15em] text-accent-strong uppercase">{{ $t("medicover.eyebrow") }}</p>
      <h2 class="mt-2 font-heading text-xl font-medium text-text md:text-2xl">{{ $t("medicover.title") }}</h2>
      <p class="mt-2 text-sm leading-relaxed text-text-muted md:text-base">{{ $t("medicover.text") }}</p>
    </div>
    <AppButton to="/zapisy" class="shrink-0">{{ $t("medicover.cta") }}</AppButton>
  </div>
</template>

<script setup lang="ts">
import AppButton from "~/components/ui/AppButton.vue";

withDefaults(defineProps<{ compact?: boolean }>(), { compact: false });

const logo = "/images/partners/logo-medicover-sport.png";
</script>
