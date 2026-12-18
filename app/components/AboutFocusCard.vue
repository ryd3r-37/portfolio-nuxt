<script setup>
const focusAreas = [
  'Database Management Systems',
  'Relational Schema Optimization',
  'SQL Query Development',
  'Entity-Relationship Diagram Design',
  'Web & Mobile Application Development'
]
</script>

<template>
  <ContentCard class="space-y-6 p-8">
    <div>
      <span class="badge badge-outline border-[#ff3b3b]/30 bg-[#ff3b3b]/10 px-3 py-3 font-mono text-[10px] uppercase tracking-wider text-[#ff7777]">
        Interests
      </span>
      <h2 class="mb-2 mt-4 text-xl font-bold text-white">IT Field Focus</h2>
      <p class="mb-6 text-xs leading-relaxed text-[#bbbbbb]">
        Core academic interests and technical domains I actively explore and specialize in:
      </p>
      <ul class="space-y-3">
        <li
          v-for="area in focusAreas"
          :key="area"
          class="flex items-center gap-3 rounded-xl border border-[#2a2a2a] bg-[#1a1a1c] p-3 text-xs font-medium text-white"
        >
          <span class="h-2 w-2 shrink-0 rounded-full bg-[#ff3b3b]" aria-hidden="true"></span>
          {{ area }}
        </li>
      </ul>
    </div>
  </ContentCard>
</template>
