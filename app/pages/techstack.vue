<script setup>
import { computed, ref } from 'vue'

const techCategories = ref([
  {
    category: 'Databases & Architecture',
    desc: 'Relational schema design, normalization, and SQL query tuning.',
    items: [
      { name: 'PostgreSQL', icon: 'postgre.png' },
      { name: 'MySQL', icon: 'MySQL.png' }
    ]
  },
  {
    category: 'Languages & Frameworks',
    desc: 'Building responsive web frontends, desktop utilities, and mobile applications.',
    items: [
      { name: 'Java', icon: 'java.png' },
      { name: 'JavaScript', icon: 'javascript.png' },
      { name: 'Tailwind CSS', icon: 'Tailwind.png' },
      { name: 'HTML5', icon: 'html.png' }
    ]
  },
  {
    category: 'Tools & Development Workflow',
    desc: 'IDEs, version control platforms, and database management systems.',
    items: [
      { name: 'VS Code', icon: 'VsCode.png' },
      { name: 'Android Studio', icon: 'andstud.png' },
      { name: 'GitHub', icon: 'github.png' },
      { name: 'Git', icon: 'Git.png' }
    ]
  }
])

const chartData = computed(() =>
  techCategories.value.map(category => ({
    category: category.category,
    count: category.items.length
  }))
)

const pageTitle = 'Tech Stack | Juliane Cyruz Diaz'
const pageDescription = 'Explore the programming languages, frameworks, database technologies, and development tools used by Juliane Cyruz Diaz.'

useHead({
  title: pageTitle
})

useSeoMeta({
  description: pageDescription,
  ogTitle: 'Tech Stack | Juliane Cyruz Diaz',
  ogDescription: pageDescription,
  ogType: 'website',
  twitterCard: 'summary'
})
</script>

<template>
  <PortfolioLayout>
    <div class="mx-auto w-full max-w-[1200px] space-y-8">
      <PageHeader eyebrow="Portfolio // Tools & Environment" title="Tech Stack">
        <template #meta>
          <span class="flex w-fit items-center gap-2 rounded-lg border border-[#2a2a2a] bg-[#141416] px-3 py-2 font-mono text-xs text-[#888888]">
            <span class="h-2 w-2 animate-pulse rounded-full bg-[#ff3b3b]" aria-hidden="true"></span>
            Development Ecosystem
          </span>
        </template>
      </PageHeader>

      <TechStackChart :data="chartData" />

      <div class="space-y-6">
        <TechCategoryCard
          v-for="(category, index) in techCategories"
          :key="category.category"
          :category="category"
          :index="index"
        />
      </div>
    </div>
  </PortfolioLayout>
</template>
