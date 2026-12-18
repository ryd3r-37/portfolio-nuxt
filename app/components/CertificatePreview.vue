<script setup>
import { X } from 'lucide-vue-next'

defineProps({
  certification: { type: Object, default: null }
})

defineEmits(['close'])
</script>

<template>
  <Teleport to="body">
    <div
      v-if="certification"
      class="fixed inset-0 z-[100] flex items-center justify-center bg-black/90 p-4 backdrop-blur-sm"
      role="dialog"
      aria-modal="true"
      :aria-label="`${certification.title} certificate preview`"
      @click.self="$emit('close')"
      @keydown.esc="$emit('close')"
    >
      <button
        type="button"
        class="btn btn-circle btn-ghost absolute right-4 top-4 text-white hover:bg-[#ff3b3b]/20"
        aria-label="Close certificate preview"
        @click="$emit('close')"
      >
        <X :size="22" aria-hidden="true" />
      </button>
      <img
        :src="certification.badge"
        :alt="`${certification.title} certificate`"
        class="max-h-[85vh] max-w-[95vw] rounded-lg object-contain shadow-2xl"
        @click.stop
      />
    </div>
  </Teleport>
</template>
