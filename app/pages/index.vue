<script setup>
const pageTitle = 'Home | Juliane Cyruz Diaz'
const pageDescription = 'Juliane Cyruz Diaz is an Information Technology student and developer focused on database management, web applications, and modern user interface design.'

useHead({
  title: pageTitle
})

useSeoMeta({
  description: pageDescription,
  ogTitle: 'Juliane Cyruz Diaz | IT Student Portfolio',
  ogDescription: pageDescription,
  ogType: 'website',
  twitterCard: 'summary'
})
</script>

<template>
  <PortfolioLayout main-class="flex flex-1 flex-col items-center justify-center p-5 md:p-10">
    <div class="mx-auto w-full max-w-[1000px]">
      <PortfolioHero />
    </div>
  </PortfolioLayout>
</template>
