<template>
  <div class="flex flex-wrap items-center justify-center gap-x-4 gap-y-2">
    <span class="text-4xl font-medium text-text sm:text-5xl">{{ average }}</span>
    <div class="text-left">
      <span class="flex items-center gap-0.5 text-accent" role="img" :aria-label="`Średnia ocena ${average} na 5`">
        <component
          :is="i <= filledStars ? IconStarFilled : IconStar"
          v-for="i in 5"
          :key="i"
          :size="18"
          stroke-width="1.6"
          aria-hidden="true"
        />
      </span>
      <p class="mt-1 text-xs text-text-muted sm:text-sm">na podstawie {{ count }} opinii w Google</p>
    </div>
  </div>
</template>

<script setup lang="ts">
import { IconStar, IconStarFilled } from "@tabler/icons-vue";

const props = defineProps<{ rating: number; count: number }>();

const average = computed(() => props.rating.toFixed(1).replace(".", ","));
const filledStars = computed(() => Math.round(props.rating));
</script>
