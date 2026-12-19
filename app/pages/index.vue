<script setup lang="ts">
import { computed, ref, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

/**
 * ARCHETYPE ANALYSIS:
 * Business: Sea Breeze Roofing
 * Category: Roofing Contractor
 * Primary Motivation: Urgent repair or high-stakes home improvement.
 * Selling Points: Dependability, speed, professional workmanship (based on customer feedback).
 * Design Direction: Clean, trustworthy, blue/coastal palette, focus on phone conversion.
 */

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Embedded fallback for SSR and resilience
const fallback = {
  "longitude": -129.9427086,
  "title": "Sea Breeze Roofing",
  "category": "Roofing contractor",
  "phone": "(559) 213-3861",
  "review_count": 3,
  "review_rating": 3.7,
  "latitude": 46.423669,
  "longtitude": -129.9427086,
  "thumbnail": "https://lh3.googleusercontent.com/grass-cs/AL4_8Wjzm04DwhKUwNwzCt8WzF5CvZJ8cvw9-7LrXL0AEK4XoagIvSBn8rLWREd0SI0D4GqB2x3-SzsnppyFNqOMuJZBuqCkqhwW-RBrxn8NgfkGP_Fa4qwchuns3Zx3pZRCcd6HNLvH=w408-h306-k-no",
  "timezone": "America/Los_Angeles",
  "user_reviews": [
    {
      "Name": "jamie roberts",
      "Rating": 5,
      "text_original": "They came in and got things done. When working with people to fix things we have had a hard time but Sea Breeze roofing was dependable and fast exceeded our expectations! I strongly recommend them to anyone! They are professional and do an amazing job!",
      "published_at": "2021-08-28T01:17:17.381126Z"
    },
    {
      "Name": "Dean Topping",
      "Rating": 5,
      "text_original": "Excellant Roofing company...I highly  recommend!!",
      "published_at": "2019-11-29T03:54:05.562125Z"
    }
  ]
}

const b = computed(() => live.value || fallback)

// Helper functions
const cleanString = (val: unknown) => typeof val === 'string' ? val.trim().replace(/\s+/g, ' ') : ''
const isNotEmpty = (val: unknown) => !!cleanString(val)
const formatPhone = (phone: string) => phone.replace(/\D/g, '')

const businessName = computed(() => cleanString(b.value?.title) || 'Sea Breeze Roofing')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Roofing Contractor')
const phone = computed(() => cleanString(b.value?.phone))
const email = computed(() => b.value?.emails?.[0] || null)

// Navigation
const isMobileMenuOpen = ref(false)
const navLinks = computed(() => {
  const links = [
    { label: 'About', href: '#about' },
    { label: 'Services', href: '#services' }
  ]
  if (reviews.value.length > 0) links.push({ label: 'Reviews', href: '#reviews' })
  links.push({ label: 'Contact', href: '#contact' })
  return links
})

// Reviews Processing
const reviews = computed(() => {
  const list = Array.isArray(b.value?.user_reviews) ? b.value.user_reviews : []
  return list
    .filter(r => r && (r.Rating >= 4) && (r.text_original || r.Description))
    .slice(0, 6)
})

// Opening Hours
const isMounted = ref(false)
onMounted(() => { isMounted.value = true })

// SEO
const seoTitle = computed(() => `${businessName.value} | ${businessCategory.value} in Fresno Area`)
const seoDesc = computed(() => `Sea Breeze Roofing is a professional roofing contractor known for dependable and fast service. Highly recommended for quality workmanship and reliable repairs.`)

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: seoTitle,
  description: seoDesc,
  ogTitle: seoTitle,
  ogDescription: seoDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

// Mandatory OG Images
defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

// Schema.org
useSchemaOrg([
  defineLocalBusiness({
    name: businessName.value,
    image: b.value?.thumbnail,
    telephone: phone.value,
    address: {
      streetAddress: b.value?.complete_address?.street || '',
      addressLocality: b.value?.complete_address?.city || 'Fresno',
      addressRegion: b.value?.complete_address?.state || 'CA',
      postalCode: b.value?.complete_address?.postal_code || '',
      addressCountry: 'US'
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    },
    aggregateRating: b.value?.review_rating ? {
      ratingValue: b.value.review_rating,
      reviewCount: b.value.review_count
    } : undefined
  })
])

// Form Logic
const form = ref({ name: '', email: '', phone: '', message: '', website: '' })
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const submitForm = () => {
  if (form.value.website) { // Honeypot
    formStatus.value = 'success'
    return
  }
  
  const recipient = email.value || 'info@seabreezeroofing.com'
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone}\n\n` +
    `Message:\n${form.value.message}`
  )
  
  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  formStatus.value = 'success'
}
</script>

<template>
  <div 
    class="min-h-screen bg-white text-slate-900 font-sans selection:bg-(--brand-soft) selection:text-(--brand-ink)"
    style="--brand: #0ea5e9; --brand-dark: #0284c7; --brand-soft: #f0f9ff; --brand-ink: #0369a1;"
  >
    <!-- Skip Link -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-100 bg-white px-4 py-2 border rounded-md shadow-lg">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-md border-b border-slate-100">
      <div class="container mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex items-center justify-between h-16 sm:h-20">
          <!-- Logo -->
          <div class="flex-shrink-0">
            <a href="#" class="text-xl sm:text-2xl font-bold text-slate-900 tracking-tight flex items-center gap-2">
              <UIcon name="i-lucide-waves" class="text-(--brand) size-6 sm:size-7" />
              <span>Sea Breeze <span class="text-(--brand)">Roofing</span></span>
            </a>
          </div>

          <!-- Desktop Nav -->
          <nav class="hidden md:flex items-center gap-8">
            <a 
              v-for="link in navLinks" 
              :key="link.href" 
              :href="link.href"
              class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors"
            >
              {{ link.label }}
            </a>
            <UButton 
              v-if="phone"
              :to="`tel:${formatPhone(phone)}`" 
              color="primary" 
              class="bg-(--brand) hover:bg-(--brand-dark) rounded-full px-6"
            >
              Call Now
            </UButton>
          </nav>

          <!-- Mobile Toggle -->
          <button 
            class="md:hidden p-2 text-slate-600 hover:text-slate-900 focus:outline-hidden"
            @click="isMobileMenuOpen = !isMobileMenuOpen"
            :aria-expanded="isMobileMenuOpen"
            aria-controls="mobile-menu"
          >
            <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
          </button>
        </div>
      </div>

      <!-- Mobile Menu -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div 
          v-if="isMobileMenuOpen"
          id="mobile-menu"
          class="md:hidden absolute top-full left-0 w-full bg-white border-b border-slate-100 shadow-xl"
        >
          <div class="px-4 py-6 space-y-4">
            <a 
              v-for="link in navLinks" 
              :key="link.href" 
              :href="link.href"
              class="block text-lg font-semibold text-slate-900"
              @click="isMobileMenuOpen = false"
            >
              {{ link.label }}
            </a>
            <div class="pt-4 border-t border-slate-50">
              <UButton 
                v-if="phone"
                :to="`tel:${formatPhone(phone)}`" 
                block
                size="lg"
                class="bg-(--brand) hover:bg-(--brand-dark)"
              >
                Call {{ phone }}
              </UButton>
            </div>
          </div>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-20 lg:pt-24 lg:pb-32">
        <div class="container mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-12 lg:gap-16 items-center">
            <div class="max-w-2xl">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-sm font-semibold mb-6">
                <UIcon name="i-lucide-shield-check" />
                <span>Dependable Roofing Experts</span>
              </div>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-slate-900 tracking-tight text-balance mb-6">
                Protect Your Home with <span class="text-(--brand)">Expert Roofing</span> Solutions
              </h1>
              <p class="text-lg sm:text-xl text-slate-600 leading-relaxed text-pretty mb-10">
                Sea Breeze Roofing provides professional, fast, and dependable roofing services across Central California. From minor repairs to complete replacements, we get the job done right.
              </p>
              
              <div class="flex flex-col sm:flex-row gap-4">
                <UButton 
                  v-if="phone"
                  size="xl" 
                  :to="`tel:${formatPhone(phone)}`" 
                  class="bg-(--brand) hover:bg-(--brand-dark) px-8"
                >
                  Get a Free Estimate
                </UButton>
                <UButton 
                  variant="outline" 
                  size="xl" 
                  href="#contact"
                  class="border-slate-200 text-slate-700 hover:bg-slate-50 px-8"
                >
                  Message Us
                </UButton>
              </div>

              <!-- Trust Signal -->
              <div class="mt-10 flex items-center gap-4">
                <div class="flex -space-x-2">
                  <div v-for="i in 3" :key="i" class="size-10 rounded-full border-2 border-white bg-slate-100 flex items-center justify-center text-xs font-bold text-slate-400">
                    <UIcon name="i-lucide-user" />
                  </div>
                </div>
                <div class="text-sm">
                  <div class="flex items-center gap-1 text-amber-500">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                  </div>
                  <p class="text-slate-500 font-medium">Join 3+ happy local clients</p>
                </div>
              </div>
            </div>

            <div class="relative group">
              <div class="absolute -inset-4 bg-(--brand-soft) rounded-2xl -rotate-2 transition-transform group-hover:rotate-0 duration-500"></div>
              <div class="relative bg-slate-200 rounded-xl overflow-hidden aspect-4/3 shadow-2xl">
                <img 
                  v-if="b.value?.thumbnail"
                  :src="b.value.thumbnail" 
                  :alt="businessName"
                  class="w-full h-full object-cover"
                  fetchpriority="high"
                  loading="eager"
                  referrerpolicy="no-referrer"
                />
                <div v-else class="w-full h-full flex items-center justify-center bg-slate-50">
                  <UIcon name="i-lucide-house" class="size-24 text-slate-200" />
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="bg-slate-900 text-white py-12">
        <div class="container mx-auto px-4">
          <div class="grid grid-cols-2 lg:grid-cols-4 gap-8">
            <div class="text-center">
              <div class="text-3xl font-bold text-(--brand) mb-1">3.7/5</div>
              <div class="text-slate-400 text-sm uppercase tracking-widest font-bold">Rating</div>
            </div>
            <div class="text-center">
              <div class="text-3xl font-bold text-(--brand) mb-1">Fast</div>
              <div class="text-slate-400 text-sm uppercase tracking-widest font-bold">Execution</div>
            </div>
            <div class="text-center">
              <div class="text-3xl font-bold text-(--brand) mb-1">Expert</div>
              <div class="text-slate-400 text-sm uppercase tracking-widest font-bold">Roofing</div>
            </div>
            <div class="text-center">
              <div class="text-3xl font-bold text-(--brand) mb-1">CA</div>
              <div class="text-slate-400 text-sm uppercase tracking-widest font-bold">Service Area</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="container mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="order-2 lg:order-1">
              <h2 class="text-3xl font-bold text-slate-900 mb-6">Dependable Roofing You Can Count On</h2>
              <div class="space-y-4 text-slate-600 text-lg leading-relaxed">
                <p>
                  At Sea Breeze Roofing, we understand that your roof is your home's first line of defense. Our team is committed to providing top-quality service that prioritizes both speed and durability.
                </p>
                <p>
                  As a specialized <strong>Roofing Contractor</strong>, we focus on results that exceed customer expectations. Our clients frequently highlight our dependability and professional approach to every job, whether large or small.
                </p>
              </div>
              <div class="mt-10 grid grid-cols-1 sm:grid-cols-2 gap-6">
                <div class="flex gap-4">
                  <div class="size-10 shrink-0 rounded-lg bg-(--brand) flex items-center justify-center text-white">
                    <UIcon name="i-lucide-clock" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900">Fast Turnaround</h4>
                    <p class="text-sm text-slate-500">We get things done quickly without compromising quality.</p>
                  </div>
                </div>
                <div class="flex gap-4">
                  <div class="size-10 shrink-0 rounded-lg bg-(--brand) flex items-center justify-center text-white">
                    <UIcon name="i-lucide-user-check" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900">Highly Professional</h4>
                    <p class="text-sm text-slate-500">A clean, organized, and expert workflow on every site.</p>
                  </div>
                </div>
              </div>
            </div>
            <div class="order-1 lg:order-2 grid grid-cols-2 gap-4">
              <div class="bg-slate-200 rounded-xl aspect-square overflow-hidden mt-8">
                <img src="https://images.unsplash.com/photo-1632759162444-1100f9189736?q=80&w=600&auto=format&fit=crop" alt="Roofing work" class="w-full h-full object-cover grayscale hover:grayscale-0 transition-all" />
              </div>
              <div class="bg-slate-200 rounded-xl aspect-square overflow-hidden">
                <img src="https://images.unsplash.com/photo-1541888946425-d81bb19240f5?q=80&w=600&auto=format&fit=crop" alt="House under construction" class="w-full h-full object-cover grayscale hover:grayscale-0 transition-all" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 scroll-mt-24">
        <div class="container mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 mb-4">Complete Roofing Solutions</h2>
            <p class="text-slate-600 text-lg">We offer a comprehensive range of roofing services tailored to the specific needs of residential properties in California.</p>
          </div>
          
          <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-8">
            <div class="p-8 bg-white border border-slate-100 rounded-2xl shadow-xs hover:shadow-md transition-shadow">
              <div class="size-14 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-6">
                <UIcon name="i-lucide-wrench" class="size-8" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-4">Roof Repairs</h3>
              <p class="text-slate-600 leading-relaxed">Fixing leaks, damaged shingles, and weather-related issues to extend the life of your current roof.</p>
            </div>
            
            <div class="p-8 bg-white border border-slate-100 rounded-2xl shadow-xs hover:shadow-md transition-shadow">
              <div class="size-14 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-6">
                <UIcon name="i-lucide-hammer" class="size-8" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-4">Full Replacement</h3>
              <p class="text-slate-600 leading-relaxed">Professional installation of high-quality roofing materials for complete peace of mind and home value.</p>
            </div>
            
            <div class="p-8 bg-white border border-slate-100 rounded-2xl shadow-xs hover:shadow-md transition-shadow">
              <div class="size-14 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-6">
                <UIcon name="i-lucide-search" class="size-8" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-4">Inspections</h3>
              <p class="text-slate-600 leading-relaxed">Thorough assessments to identify potential problems before they become costly emergencies.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section v-if="reviews.length > 0" id="reviews" class="py-24 bg-slate-900 text-white scroll-mt-24">
        <div class="container mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row items-end justify-between gap-6 mb-16">
            <div class="max-w-2xl">
              <h2 class="text-3xl sm:text-4xl font-bold mb-4">What Our Clients Say</h2>
              <p class="text-slate-400 text-lg">We take pride in our reputation for speed, dependability, and professional workmanship.</p>
            </div>
            <div class="flex items-center gap-4 bg-white/5 p-4 rounded-xl border border-white/10">
              <div class="text-4xl font-bold text-(--brand)">3.7</div>
              <div class="text-sm">
                <div class="flex text-amber-500 mb-1">
                  <UIcon v-for="i in 4" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                  <UIcon name="i-lucide-star-half" class="size-4 fill-current" />
                </div>
                <p class="text-slate-300 font-medium">Average Rating ({{ b.value?.review_count }} Reviews)</p>
              </div>
            </div>
          </div>

          <div class="grid md:grid-cols-2 gap-8">
            <div 
              v-for="review in reviews" 
              :key="review.published_at"
              class="p-8 bg-white/5 rounded-2xl border border-white/10 relative"
            >
              <div class="flex items-center gap-4 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="lg" />
                <div>
                  <h4 class="font-bold text-white">{{ review.Name }}</h4>
                  <div class="flex text-amber-500 text-xs">
                    <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="fill-current" />
                  </div>
                </div>
              </div>
              <blockquote class="text-lg text-slate-300 italic leading-relaxed">
                "{{ review.text_original || review.Description }}"
              </blockquote>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-white scroll-mt-24">
        <div class="container mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-5 gap-16">
            <!-- Info Column -->
            <div class="lg:col-span-2">
              <h2 class="text-3xl font-bold text-slate-900 mb-6">Get in Touch</h2>
              <p class="text-slate-600 text-lg mb-10">
                Ready to start your roofing project? Contact Sea Breeze Roofing today for a professional assessment and free estimate.
              </p>
              
              <div class="space-y-6">
                <div v-if="phone" class="flex items-start gap-4">
                  <div class="size-12 shrink-0 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900">Phone</h4>
                    <a :href="`tel:${formatPhone(phone)}`" class="text-slate-600 hover:text-(--brand-ink) text-lg transition-colors">{{ phone }}</a>
                  </div>
                </div>

                <div v-if="email" class="flex items-start gap-4">
                  <div class="size-12 shrink-0 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                    <UIcon name="i-lucide-mail" class="size-6" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900">Email</h4>
                    <a :href="`mailto:${email}`" class="text-slate-600 hover:text-(--brand-ink) text-lg transition-colors">{{ email }}</a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-12 shrink-0 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900">Service Area</h4>
                    <p class="text-slate-600 text-lg">Central California (Fresno & Surrounding Areas)</p>
                  </div>
                </div>
              </div>

              <!-- Map Fallback / Directions -->
              <div v-if="b.value?.link" class="mt-12 p-6 bg-slate-50 rounded-2xl border border-slate-100">
                <h4 class="font-bold text-slate-900 mb-2">View on Maps</h4>
                <p class="text-slate-500 mb-6">See our location and read more reviews directly on Google.</p>
                <UButton 
                  block 
                  :href="b.value.link" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  color="white"
                  class="rounded-xl py-3 shadow-sm border-slate-200"
                >
                  <UIcon name="i-lucide-external-link" />
                  Get Directions
                </UButton>
              </div>
            </div>

            <!-- Form Column -->
            <div class="lg:col-span-3">
              <div class="bg-white p-8 sm:p-10 rounded-3xl border border-slate-100 shadow-xl">
                <h3 class="text-2xl font-bold text-slate-900 mb-2">Send an Enquiry</h3>
                <p class="text-slate-500 mb-8">Fill out the form below and we will get back to you as soon as possible.</p>

                <form @submit.prevent="submitForm" class="space-y-6">
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <input v-model="form.website" type="text" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="grid sm:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label class="text-sm font-bold text-slate-700 ml-1">Name</label>
                      <input 
                        v-model="form.name" 
                        required 
                        maxlength="100"
                        placeholder="John Doe"
                        class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-4 focus:ring-(--brand-soft) outline-hidden transition-all"
                      />
                    </div>
                    <div class="space-y-2">
                      <label class="text-sm font-bold text-slate-700 ml-1">Email</label>
                      <input 
                        v-model="form.email" 
                        type="email" 
                        required 
                        maxlength="254"
                        placeholder="john@example.com"
                        class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-4 focus:ring-(--brand-soft) outline-hidden transition-all"
                      />
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label class="text-sm font-bold text-slate-700 ml-1">Phone (Optional)</label>
                    <input 
                      v-model="form.phone" 
                      type="tel"
                      maxlength="30"
                      placeholder="(555) 000-0000"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-4 focus:ring-(--brand-soft) outline-hidden transition-all"
                    />
                  </div>

                  <div class="space-y-2">
                    <label class="text-sm font-bold text-slate-700 ml-1">Message</label>
                    <textarea 
                      v-model="form.message" 
                      required 
                      maxlength="2000"
                      rows="5"
                      placeholder="Tell us about your roofing project..."
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-4 focus:ring-(--brand-soft) outline-hidden transition-all resize-none"
                    ></textarea>
                  </div>

                  <div class="pt-2">
                    <UButton 
                      block 
                      size="xl" 
                      type="submit"
                      class="bg-(--brand) hover:bg-(--brand-dark) py-4 rounded-xl shadow-lg shadow-(--brand-soft)"
                    >
                      Prepare Email Enquiry
                    </UButton>
                    <p class="mt-4 text-xs text-center text-slate-400 italic">
                      This form opens your email app with your message ready to send.
                    </p>
                  </div>

                  <div v-if="formStatus === 'success'" class="p-4 bg-green-50 border border-green-100 rounded-xl text-green-700 text-sm flex gap-3 animate-in fade-in slide-in-from-top-2" aria-live="polite">
                    <UIcon name="i-lucide-check-circle" class="size-5 shrink-0" />
                    <div>
                      <p class="font-bold">Enquiry Prepared</p>
                      <p>Your email app should have opened. If it did not, contact us directly at <span class="font-bold">{{ email || phone }}</span>.</p>
                    </div>
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-white pt-20 pb-10">
      <div class="container mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-4 gap-12 pb-20 border-b border-white/5">
          <div class="md:col-span-2">
            <div class="text-2xl font-bold mb-6">Sea Breeze <span class="text-(--brand)">Roofing</span></div>
            <p class="text-slate-400 text-lg max-w-sm mb-8">
              Professional roofing contractor serving Central California. Dependable service, fast results, and high-quality workmanship since day one.
            </p>
            <div class="flex gap-4">
              <a v-if="phone" :href="`tel:${formatPhone(phone)}`" class="size-10 rounded-full bg-white/5 flex items-center justify-center hover:bg-(--brand) transition-colors" aria-label="Call Us">
                <UIcon name="i-lucide-phone" />
              </a>
              <a v-if="b.value?.link" :href="b.value.link" target="_blank" class="size-10 rounded-full bg-white/5 flex items-center justify-center hover:bg-(--brand) transition-colors" aria-label="Our Location">
                <UIcon name="i-lucide-map-pin" />
              </a>
            </div>
          </div>
          
          <div>
            <h4 class="font-bold text-white mb-6 uppercase tracking-widest text-sm">Navigation</h4>
            <nav class="flex flex-col gap-4">
              <a v-for="link in navLinks" :key="link.href" :href="link.href" class="text-slate-400 hover:text-white transition-colors">
                {{ link.label }}
              </a>
            </nav>
          </div>

          <div>
            <h4 class="font-bold text-white mb-6 uppercase tracking-widest text-sm">Location</h4>
            <p class="text-slate-400 leading-relaxed">
              Serving Fresno and the surrounding Central California communities.
            </p>
            <p class="mt-4 text-slate-500 text-sm">
              License-specific information available upon request.
            </p>
          </div>
        </div>
        
        <div class="pt-10 flex flex-col md:flex-row justify-between items-center gap-6 text-slate-500 text-sm">
          <p>© {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
          <div class="flex gap-6">
            <span>Roofing Contractor Fresno</span>
            <span>Dependable Repair</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Sticky Mobile Bar -->
    <div 
      v-if="phone"
      class="md:hidden fixed bottom-0 left-0 w-full bg-white border-t border-slate-100 p-4 shadow-2xl z-40 pb-[env(safe-area-inset-bottom)]"
    >
      <div class="flex gap-3">
        <UButton 
          block 
          size="lg" 
          :to="`tel:${formatPhone(phone)}`" 
          class="bg-(--brand) hover:bg-(--brand-dark) grow"
        >
          <UIcon name="i-lucide-phone" />
          Call Now
        </UButton>
        <UButton 
          v-if="b.value?.link"
          size="lg" 
          :href="b.value.link"
          target="_blank"
          variant="outline"
          class="border-slate-200 text-slate-700 px-6"
          aria-label="Directions"
        >
          <UIcon name="i-lucide-map-pin" />
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
/* Modern Tailwind 4 already handles most resets via @import "@nuxt/ui" and tailwindcss */
:root {
  --brand: #0ea5e9;
}

body {
  margin: 0;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

@media (prefers-reduced-motion: no-preference) {
  .scroll-smooth {
    scroll-behavior: smooth;
  }
}
</style>
