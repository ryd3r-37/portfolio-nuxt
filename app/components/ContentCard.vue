<script setup>
defineOptions({ inheritAttrs: false })
</script>

<template>
  <div
    class="rounded-2xl border border-[#2a2a2a] bg-[#141416]/90 backdrop-blur-sm shadow-xl"
    v-bind="$attrs"
  >
    <slot />
  </div>
</template>
