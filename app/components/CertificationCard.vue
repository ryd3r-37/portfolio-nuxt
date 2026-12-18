<script setup>
import { ArrowUpRight, BadgeCheck, CalendarDays, ZoomIn } from 'lucide-vue-next'

defineProps({
  certification: { type: Object, required: true }
})

defineEmits(['preview'])
</script>

<template>
  <ContentCard class="group flex flex-col justify-between p-6 transition duration-300 hover:border-[#ff3b3b]/50 md:p-8">
    <div>
      <div class="mb-5 flex items-center justify-between gap-3">
        <span class="badge badge-outline border-[#ff3b3b]/30 bg-[#ff3b3b]/10 px-3 py-3 text-[10px] font-mono text-[#ff7777]">
          {{ certification.issuer }}
        </span>
        <span class="flex shrink-0 items-center gap-1.5 text-xs font-mono text-[#888888]">
          <CalendarDays :size="13" aria-hidden="true" /> {{ certification.date }}
        </span>
      </div>

      <button
        type="button"
        class="group/image relative mb-6 flex aspect-[16/10] w-full cursor-zoom-in items-center justify-center overflow-hidden rounded-xl border border-[#2a2a2a] bg-[#1a1a1c] p-3 transition hover:border-[#ff3b3b]/50"
        :aria-label="`Open ${certification.title} certificate preview`"
        @click="$emit('preview', certification)"
      >
        <img
          :src="certification.badge"
          :alt="`${certification.title} certificate`"
          class="h-full w-full rounded object-contain transition duration-500 group-hover/image:scale-[1.03]"
          loading="lazy"
          @error="$event.target.src = '/images/background/logo.png'"
        />
        <span class="sr-only">Preview certificate</span>
        <ZoomIn :size="19" class="absolute right-4 top-[4.5rem] text-white opacity-0 transition group-hover/image:opacity-100" aria-hidden="true" />
      </button>

      <h2 class="mb-1 text-xl font-bold leading-snug text-white transition group-hover:text-[#ff7777]">
        {{ certification.title }}
      </h2>
      <span class="mb-4 block text-[11px] font-mono text-[#888888]">{{ certification.code }}</span>
      <p class="mb-6 text-xs leading-relaxed text-[#bbbbbb]">{{ certification.desc }}</p>
    </div>

    <div class="flex items-center justify-between gap-3 border-t border-[#2a2a2a] pt-4">
      <span class="flex items-center gap-1.5 text-[11px] font-mono text-[#888888]">
        <BadgeCheck :size="15" class="text-[#ff3b3b]" aria-hidden="true" /> Verified Status
      </span>
      <a
        :href="certification.verifyUrl"
        target="_blank"
        rel="noopener noreferrer"
        class="flex items-center gap-1 text-xs font-semibold font-mono text-[#ff7777] transition hover:translate-x-1 hover:text-white"
      >
        Verify Credential <ArrowUpRight :size="14" aria-hidden="true" />
      </a>
    </div>
  </ContentCard>
</template>
