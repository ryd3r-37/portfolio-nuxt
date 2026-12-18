<script setup>
defineProps({
  category: { type: Object, required: true },
  index: { type: Number, required: true }
})
</script>

<template>
  <ContentCard class="space-y-6 p-8">
    <div class="flex items-center gap-3">
      <span class="rounded-md border border-[#ff3b3b]/20 bg-[#ff3b3b]/10 px-2.5 py-1 text-xs font-mono font-bold text-[#ff7777]">
        {{ String(index + 1).padStart(2, '0') }}
      </span>
      <div>
        <h2 class="text-xl font-bold text-white">{{ category.category }}</h2>
        <p class="text-xs text-[#888888]">{{ category.desc }}</p>
      </div>
    </div>

    <ul class="flex flex-wrap gap-3" :aria-label="`${category.category} technologies`">
      <li
        v-for="item in category.items"
        :key="item.name"
        class="flex cursor-default items-center gap-3 rounded-xl border border-[#2a2a2a] bg-[#1a1a1c] px-4 py-2.5 text-xs text-[#dddddd] transition hover:border-[#ff3b3b]/50 hover:text-white"
      >
        <span class="flex h-5 w-5 shrink-0 items-center justify-center">
          <img
            :src="`/images/tech-stack/${item.icon}`"
            :alt="''"
            class="h-full w-full object-contain"
            loading="lazy"
            @error="$event.target.style.display = 'none'"
          />
        </span>
        <span class="font-medium">{{ item.name }}</span>
      </li>
    </ul>
  </ContentCard>
</template>
