<script setup>
import { ref } from 'vue'

const selectedCertification = ref(null)

const certifications = ref([
  {
    title: 'Microsoft Word Associate',
    issuer: 'Microsoft 365 Apps',
    date: 'May 2026',
    code: 'CREDENTIAL VERIFICATION CODE',
    desc: 'mBPe - uTFJ',
    badge: '/images/personal/CertWord_page-0001.jpg',
    verifyUrl: 'https://www.certiport.com/portal/pages/credentialverification.aspx'
  },
  {
    title: 'Specialist in Java',
    issuer: 'Certiport | Pearson VUE',
    date: 'May 2026',
    code: 'CREDENTIAL VERIFICATION CODE',
    desc: 'waFQx - FaSp',
    badge: '/images/personal/CertJava_page-0001.jpg',
    verifyUrl: 'https://www.certiport.com/portal/pages/credentialverification.aspx'
  },
  {
    title: 'IT Specialist - Databases',
    issuer: 'Certiport | Pearson VUE',
    date: 'June 2026',
    code: 'CERT-DATABASE-2026',
    desc: 'wYPQX - 2FvB',
    badge: '/images/personal/CertDatabase_page-0001.jpg',
    verifyUrl: 'https://www.certiport.com/portal/pages/credentialverification.aspx'
  }
])

const pageTitle = 'Certifications | Juliane Cyruz Diaz'
const pageDescription = 'View the professional technology certifications earned by Juliane Cyruz Diaz, including Microsoft Word, Java, and database credentials.'

useHead({
  title: pageTitle
})

useSeoMeta({
  description: pageDescription,
  ogTitle: 'Certifications | Juliane Cyruz Diaz',
  ogDescription: pageDescription,
  ogType: 'website',
  twitterCard: 'summary'
})
</script>

<template>
  <PortfolioLayout main-class="flex flex-1 flex-col p-5 md:p-10">
    <div class="mx-auto w-full max-w-[1100px] space-y-6" @keydown.esc.window="selectedCertification = null">
      <PageHeader eyebrow="Portfolio // Verified Credentials" title="Certifications">
        <template #meta>
          <span class="hidden items-center gap-2 font-mono text-xs text-[#888888] sm:flex">
            <span class="h-2.5 w-2.5 animate-pulse rounded-full bg-[#ff3b3b]" aria-hidden="true"></span>
            {{ certifications.length }} Records
          </span>
        </template>
      </PageHeader>

      <div class="grid grid-cols-1 gap-6 lg:grid-cols-2">
        <CertificationCard
          v-for="certification in certifications"
          :key="certification.title"
          :certification="certification"
          @preview="selectedCertification = $event"
        />
      </div>

      <CertificatePreview
        :certification="selectedCertification"
        @close="selectedCertification = null"
      />
    </div>
  </PortfolioLayout>
</template>
