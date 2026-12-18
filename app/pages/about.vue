<script setup>
const pageTitle = 'About Me | Juliane Cyruz Diaz'
const pageDescription = 'Learn about Juliane Cyruz Diaz, a third-year Information Technology student interested in relational database architecture, SQL, and full-stack development.'

useHead({
  title: pageTitle
})

useSeoMeta({
  description: pageDescription,
  ogTitle: 'About Juliane Cyruz Diaz',
  ogDescription: pageDescription,
  ogType: 'website',
  twitterCard: 'summary'
})
</script>

<template>
  <PortfolioLayout>
    <div class="mx-auto w-full max-w-[1200px] space-y-8">
      <PageHeader eyebrow="Portfolio // Profile" title="About Me">
        <template #meta>
          <span class="badge badge-outline border-[#2a2a2a] bg-[#141416] px-3 py-3 font-mono text-xs text-[#888888]">
            BSIT / SDCA
          </span>
        </template>
      </PageHeader>

      <AboutSections />
    </div>
  </PortfolioLayout>
</template>
