<script setup>
defineProps({
  mainClass: {
    type: String,
    default: 'flex-1 min-w-0 p-6 md:p-12 overflow-y-auto'
  }
})
</script>

<template>
  <div class="relative flex min-h-screen flex-col overflow-hidden bg-[#0f0f10] font-sans text-[#dddddd] transition-colors duration-300 md:flex-row">
    <PortfolioBackground />
    <PortfolioSidebar />

    <main :class="['relative z-10 min-w-0 flex-1', mainClass]">
      <slot />
      <PortfolioFooter />
    </main>
  </div>
</template>
