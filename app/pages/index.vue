<script setup lang="ts">
/**
 * Sea Breeze Roofing - Professional Roofing Landing Page
 * Built with Nuxt 4, Nuxt UI, and Tailwind CSS v4.
 */

definePageMeta({
  colorMode: 'light'
})

// --- Data Fetching ---
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Single data source with deep null safety
const b = computed(() => live.value || null)

// --- Helper Functions ---
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') return ''
  return result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? value as T[] : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const num = Number(value)
  return Number.isFinite(num) ? num : null
}

// --- Business Derived State ---
const businessName = computed(() => cleanString(b.value?.title) || 'Sea Breeze Roofing')
const category = computed(() => cleanString(b.value?.category) || 'Roofing Contractor')
const phone = computed(() => cleanString(b.value?.phone))
const email = computed(() => cleanString(b.value?.emails?.[0]))
const rating = computed(() => safeNumber(b.value?.review_rating))
const reviewCount = computed(() => safeNumber(b.value?.review_count))

// Location / Address
const address = computed(() => {
  const addr = b.value?.complete_address
  if (!addr) return cleanString(b.value?.address)
  const parts = [addr.street, addr.city, addr.state, addr.postal_code].filter(Boolean)
  return parts.length > 0 ? parts.join(', ') : cleanString(b.value?.address)
})

const city = computed(() => cleanString(b.value?.complete_address?.city))

// Coordinates
const lat = computed(() => safeNumber(b.value?.latitude))
const lng = computed(() => safeNumber(b.value?.longitude) ?? safeNumber(b.value?.longtitude))

// --- Reviews Handling ---
const allReviews = computed(() => {
  const basic = safeArray(b.value?.user_reviews)
  const extended = safeArray(b.value?.user_reviews_extended)
  const combined = [...basic, ...extended]
  
  // Deduplicate and filter reviews with text
  const unique = new Map()
  for (const r of combined) {
    const id = r.review_id || r.author_url || Math.random().toString()
    if (!unique.has(id)) unique.set(id, r)
  }
  
  return Array.from(unique.values())
    .filter(r => cleanString(r.text_original || r.text_translated || r.Description))
    .slice(0, 6)
})

// --- SEO & Metadata ---
const seoTitle = computed(() => {
  const base = businessName.value
  const cat = category.value
  const loc = city.value
  return loc ? `${base} | ${cat} in ${loc}` : `${base} | ${cat}`
})

const seoDescription = computed(() => {
  const desc = cleanString(b.value?.description)
  if (desc) return desc.slice(0, 160)
  return `Professional ${category.value.toLowerCase()} services by ${businessName.value}. Trusted roofing solutions, repairs, and installations. Contact us today for a reliable estimate.`
})

useSeoMeta({
  title: seoTitle,
  description: seoDescription,
  ogTitle: seoTitle,
  ogDescription: seoDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: seoTitle,
  twitterDescription: seoDescription,
})

// Mandatory OG Images
defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)

// Schema.org
useSchemaOrg([
  defineLocalBusiness({
    name: businessName.value,
    address: {
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      addressRegion: b.value?.complete_address?.state,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country
    },
    geo: (lat.value && lng.value) ? {
      latitude: lat.value,
      longitude: lng.value
    } : undefined,
    telephone: phone.value,
    image: b.value?.thumbnail,
    aggregateRating: rating.value ? {
      ratingValue: rating.value,
      reviewCount: reviewCount.value || undefined
    } : undefined
  })
])

// --- UI State ---
const isMobileMenuOpen = ref(false)
const isMounted = ref(false)
const todayDay = ref('')

onMounted(() => {
  isMounted.ref = true
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
  
  // Close menu on escape
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMobileMenuOpen.value = false
  })
})

const navLinks = [
  { label: 'About', href: '#about' },
  { label: 'Services', href: '#services' },
  { label: 'Reviews', href: '#reviews' },
  { label: 'Contact', href: '#contact' }
]

// --- Contact Form Logic ---
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formData = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const handleContactSubmit = () => {
  if (formData.website) {
    // Honeypot triggered
    formStatus.value = 'success'
    return
  }

  formStatus.value = 'sending'
  
  const recipient = email.value || 'info@seabreezeroofing.com'
  const subject = encodeURIComponent(`Enquiry from ${formData.name} via website`)
  const body = encodeURIComponent(
    `Name: ${formData.name}\n` +
    `Email: ${formData.email}\n` +
    `Phone: ${formData.phone || 'Not provided'}\n\n` +
    `Message:\n${formData.message}`
  )
  
  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  
  // Small delay to simulate transition
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

// --- Visual Config ---
const accentColor = '#0369a1' // Deep Sea Blue
</script>

<template>
  <div 
    class="min-h-dvh bg-white font-sans text-neutral-900 selection:bg-neutral-900 selection:text-white"
    :style="{
      '--brand': accentColor,
      '--brand-dark': '#075985',
      '--brand-soft': '#f0f9ff',
      '--brand-ink': '#0c4a6e'
    }"
  >
    <!-- Skip Link -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:rounded-md focus:bg-white focus:px-4 focus:py-2 focus:shadow-md">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 border-b border-neutral-100 bg-white/90 backdrop-blur-md">
      <div class="mx-auto flex h-16 max-w-7xl items-center justify-between px-4 sm:px-6 lg:px-8">
        <div class="flex items-center gap-2">
          <span class="text-xl font-bold tracking-tight text-neutral-900">{{ businessName }}</span>
        </div>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex md:items-center md:gap-8">
          <a 
            v-for="link in navLinks" 
            :key="link.href" 
            :href="link.href"
            class="text-sm font-medium text-neutral-600 transition-colors hover:text-(--brand-ink)"
          >
            {{ link.label }}
          </a>
          <UButton 
            v-if="phone"
            :to="`tel:${phone}`"
            color="neutral"
            variant="solid"
            class="bg-(--brand) hover:bg-(--brand-dark)"
          >
            Call Now
          </UButton>
        </nav>

        <!-- Mobile Menu Toggle -->
        <button 
          class="inline-flex items-center justify-center rounded-md p-2 text-neutral-600 md:hidden"
          @click="isMobileMenuOpen = !isMobileMenuOpen"
          aria-label="Toggle menu"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-menu"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Nav -->
      <div 
        v-if="isMobileMenuOpen" 
        id="mobile-menu"
        class="border-t border-neutral-100 bg-white p-4 md:hidden"
      >
        <nav class="flex flex-col gap-4">
          <a 
            v-for="link in navLinks" 
            :key="link.href" 
            :href="link.href"
            class="text-base font-medium text-neutral-900"
            @click="isMobileMenuOpen = false"
          >
            {{ link.label }}
          </a>
          <UButton 
            v-if="phone"
            :to="`tel:${phone}`"
            block
            class="bg-(--brand) hover:bg-(--brand-dark)"
          >
            Call Now
          </UButton>
        </nav>
      </div>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-neutral-50 py-16 sm:py-24 lg:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid items-center gap-12 lg:grid-cols-2">
            <div class="max-w-2xl">
              <UBadge variant="soft" class="mb-4 bg-(--brand-soft) text-(--brand-ink)">
                {{ category }}
              </UBadge>
              <h1 class="text-4xl font-extrabold tracking-tight text-neutral-900 sm:text-6xl text-pretty">
                {{ businessName }}
              </h1>
              <p class="mt-6 text-xl text-neutral-600 text-pretty">
                Reliable roofing solutions built to last. From emergency repairs to complete installations, we provide the protection your home deserves.
              </p>
              <div class="mt-10 flex flex-wrap gap-4">
                <UButton 
                  href="#contact"
                  size="xl"
                  class="bg-(--brand) hover:bg-(--brand-dark)"
                >
                  Get a Free Quote
                </UButton>
                <UButton 
                  v-if="phone"
                  :to="`tel:${phone}`"
                  variant="outline"
                  size="xl"
                  color="neutral"
                  icon="i-lucide-phone"
                >
                  {{ phone }}
                </UButton>
              </div>
              
              <div v-if="rating" class="mt-8 flex items-center gap-4 border-t border-neutral-200 pt-8">
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" :name="i <= Math.round(rating) ? 'i-lucide-star' : 'i-lucide-star'" :class="i <= Math.round(rating) ? 'fill-current' : 'opacity-20'" />
                </div>
                <span class="text-sm font-medium text-neutral-600">
                  {{ rating }}/5 from {{ reviewCount }} reviews
                </span>
              </div>
            </div>

            <div class="relative aspect-4/3 overflow-hidden rounded-2xl bg-neutral-200 shadow-xl sm:aspect-16/9 lg:aspect-square">
              <img 
                v-if="b?.thumbnail"
                :src="b.thumbnail"
                :alt="businessName"
                class="size-full object-cover"
                fetchpriority="high"
                loading="eager"
                referrerpolicy="no-referrer"
              />
              <div v-else class="flex size-full items-center justify-center bg-linear-to-br from-(--brand) to-(--brand-dark)">
                <UIcon name="i-lucide-home" class="size-24 text-white opacity-20" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section class="border-y border-neutral-100 py-12 bg-white">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 gap-8 md:grid-cols-4">
            <div class="text-center">
              <div class="mx-auto flex size-12 items-center justify-center rounded-full bg-(--brand-soft) text-(--brand-ink)">
                <UIcon name="i-lucide-shield-check" class="size-6" />
              </div>
              <h3 class="mt-4 text-sm font-bold uppercase tracking-wider text-neutral-500">Professional</h3>
              <p class="mt-1 text-lg font-semibold">Fully Licensed</p>
            </div>
            <div class="text-center">
              <div class="mx-auto flex size-12 items-center justify-center rounded-full bg-(--brand-soft) text-(--brand-ink)">
                <UIcon name="i-lucide-clock" class="size-6" />
              </div>
              <h3 class="mt-4 text-sm font-bold uppercase tracking-wider text-neutral-500">Dependable</h3>
              <p class="mt-1 text-lg font-semibold">Fast Turnaround</p>
            </div>
            <div class="text-center">
              <div class="mx-auto flex size-12 items-center justify-center rounded-full bg-(--brand-soft) text-(--brand-ink)">
                <UIcon name="i-lucide-award" class="size-6" />
              </div>
              <h3 class="mt-4 text-sm font-bold uppercase tracking-wider text-neutral-500">Quality</h3>
              <p class="mt-1 text-lg font-semibold">Premium Materials</p>
            </div>
            <div class="text-center">
              <div class="mx-auto flex size-12 items-center justify-center rounded-full bg-(--brand-soft) text-(--brand-ink)">
                <UIcon name="i-lucide-heart" class="size-6" />
              </div>
              <h3 class="mt-4 text-sm font-bold uppercase tracking-wider text-neutral-500">Local</h3>
              <p class="mt-1 text-lg font-semibold">Community Focused</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="scroll-mt-24 py-16 sm:py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid gap-12 lg:grid-cols-2">
            <div>
              <h2 class="text-3xl font-bold tracking-tight text-neutral-900">Your Trusted Partner in Roofing</h2>
              <div class="mt-6 space-y-4 text-lg text-neutral-600">
                <p v-if="cleanString(b?.description)">
                  {{ cleanString(b?.description) }}
                </p>
                <p v-else>
                  At {{ businessName }}, we understand that your roof is the most critical part of your home's exterior. Our mission is to provide high-quality roofing services that combine durability with aesthetic appeal. With a focus on professional workmanship and customer satisfaction, we handle every project with meticulous care.
                </p>
                <p>
                  Whether you're dealing with a minor leak or need a full roof replacement, our experienced team uses industry-leading techniques and premium materials to ensure your home stays protected from the elements for years to come.
                </p>
              </div>
              
              <ul class="mt-8 space-y-3">
                <li v-for="item in ['Residential Roofing', 'Roof Repairs & Maintenance', 'Leak Detection', 'Shingle & Tile Specialists']" :key="item" class="flex items-center gap-3">
                  <UIcon name="i-lucide-check-circle" class="size-5 text-(--brand-ink)" />
                  <span class="text-neutral-700 font-medium">{{ item }}</span>
                </li>
              </ul>
            </div>
            
            <div class="grid grid-cols-2 gap-4">
              <div class="space-y-4">
                <div class="aspect-square overflow-hidden rounded-xl bg-neutral-100 shadow-sm">
                  <img src="https://images.unsplash.com/photo-1632759162352-f117a873292b?q=80&w=600&auto=format&fit=crop" alt="Roof construction illustration" class="size-full object-cover grayscale opacity-80" loading="lazy">
                </div>
                <div class="bg-(--brand) p-6 rounded-xl text-white shadow-md">
                  <p class="text-3xl font-bold">100%</p>
                  <p class="text-sm font-medium opacity-90">Commitment to Quality</p>
                </div>
              </div>
              <div class="space-y-4 pt-12">
                <div class="bg-neutral-900 p-6 rounded-xl text-white shadow-md">
                  <p class="text-3xl font-bold">{{ reviewCount || 0 }}+</p>
                  <p class="text-sm font-medium opacity-90">Happy Customers</p>
                </div>
                <div class="aspect-square overflow-hidden rounded-xl bg-neutral-100 shadow-sm">
                  <img src="https://images.unsplash.com/photo-1449156001934-0721785cb73f?q=80&w=600&auto=format&fit=crop" alt="Finished roof illustration" class="size-full object-cover" loading="lazy">
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="scroll-mt-24 bg-neutral-50 py-16 sm:py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="text-center">
            <h2 class="text-3xl font-bold tracking-tight text-neutral-900">Our Roofing Services</h2>
            <p class="mx-auto mt-4 max-w-2xl text-lg text-neutral-600">
              We offer comprehensive roofing solutions tailored to the specific needs of local homeowners.
            </p>
          </div>

          <div class="mt-12 grid gap-6 sm:grid-cols-2 lg:grid-cols-3">
            <div 
              v-for="service in [
                { title: 'Roof Installation', icon: 'i-lucide-hammer', desc: 'Complete roof replacements using the highest quality shingles, metal, or tile materials.' },
                { title: 'Emergency Repairs', icon: 'i-lucide-zap', desc: 'Fast response for leak repairs and storm damage to prevent further home deterioration.' },
                { title: 'Roof Inspection', icon: 'i-lucide-search', desc: 'Detailed assessments of your roof\'s current condition to identify potential future issues.' },
                { title: 'Maintenance', icon: 'i-lucide-wrench', desc: 'Scheduled cleaning and minor repairs to extend the lifespan of your existing roofing system.' },
                { title: 'Gutter Systems', icon: 'i-lucide-droplets', desc: 'Professional installation and repair of gutters to ensure proper water drainage.' },
                { title: 'Consultation', icon: 'i-lucide-clipboard-list', desc: 'Expert advice on material selection and long-term roofing strategies for your property.' }
              ]" 
              :key="service.title"
              class="rounded-2xl bg-white p-8 shadow-sm transition-transform hover:-translate-y-1"
            >
              <div class="flex size-12 items-center justify-center rounded-xl bg-(--brand-soft) text-(--brand-ink)">
                <UIcon :name="service.icon" class="size-6" />
              </div>
              <h3 class="mt-6 text-xl font-bold text-neutral-900">{{ service.title }}</h3>
              <p class="mt-2 text-neutral-600">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" v-if="allReviews.length > 0" class="scroll-mt-24 py-16 sm:py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col items-end justify-between gap-4 md:flex-row">
            <div class="max-w-2xl">
              <h2 class="text-3xl font-bold tracking-tight text-neutral-900">What Our Customers Say</h2>
              <p class="mt-4 text-lg text-neutral-600">
                We take pride in our work, and our customers' feedback reflects our dedication to excellence.
              </p>
            </div>
            <div v-if="rating" class="flex flex-col items-center rounded-2xl bg-neutral-50 p-6 md:items-end">
              <div class="flex items-baseline gap-1">
                <span class="text-4xl font-bold text-neutral-900">{{ rating }}</span>
                <span class="text-lg text-neutral-500">/ 5</span>
              </div>
              <div class="mt-2 flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" :name="i <= Math.round(rating) ? 'i-lucide-star' : 'i-lucide-star'" :class="i <= Math.round(rating) ? 'fill-current' : 'opacity-20'" />
              </div>
              <p class="mt-1 text-sm text-neutral-500">Based on {{ reviewCount }} reviews</p>
            </div>
          </div>

          <div class="mt-12 grid gap-6 md:grid-cols-2 lg:grid-cols-3">
            <div 
              v-for="review in allReviews" 
              :key="review.review_id"
              class="flex flex-col rounded-2xl border border-neutral-100 bg-white p-6 shadow-sm"
            >
              <div class="flex items-center gap-4">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
                <div>
                  <h4 class="font-bold text-neutral-900">{{ review.Name || 'Anonymous' }}</h4>
                  <p class="text-xs text-neutral-500">{{ review.When }}</p>
                </div>
              </div>
              <div class="mt-4 flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" :name="i <= (review.rating_float || review.Rating) ? 'i-lucide-star' : 'i-lucide-star'" :class="i <= (review.rating_float || review.Rating) ? 'fill-current' : 'opacity-20'" class="size-4" />
              </div>
              <p class="mt-4 grow text-neutral-600 line-clamp-4">
                "{{ review.text_original || review.text_translated || review.Description }}"
              </p>
              <div v-if="review.reply_text_original" class="mt-4 rounded-lg bg-neutral-50 p-4 text-sm text-neutral-600">
                <p class="font-bold text-neutral-900">Response from owner:</p>
                <p class="mt-1 italic">"{{ review.reply_text_original }}"</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- CTA Band -->
      <section class="bg-neutral-900 py-16 text-white sm:py-24">
        <div class="mx-auto max-w-7xl px-4 text-center sm:px-6 lg:px-8">
          <h2 class="text-3xl font-bold tracking-tight sm:text-4xl">Ready to protect your home?</h2>
          <p class="mx-auto mt-6 max-w-2xl text-lg opacity-80">
            Contact {{ businessName }} today for a professional inspection and a transparent, no-obligation quote.
          </p>
          <div class="mt-10 flex flex-wrap justify-center gap-4">
            <UButton 
              href="#contact"
              size="xl"
              class="bg-(--brand) hover:bg-(--brand-dark) text-white"
            >
              Get My Free Estimate
            </UButton>
            <UButton 
              v-if="phone"
              :to="`tel:${phone}`"
              variant="outline"
              size="xl"
              class="border-white/20 text-white hover:bg-white/10"
              icon="i-lucide-phone"
            >
              Call Us Now
            </UButton>
          </div>
        </div>
      </section>

      <!-- Contact & Location -->
      <section id="contact" class="scroll-mt-24 py-16 sm:py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid gap-16 lg:grid-cols-2">
            <!-- Contact Info -->
            <div>
              <h2 class="text-3xl font-bold tracking-tight text-neutral-900">Get in Touch</h2>
              <p class="mt-4 text-lg text-neutral-600">
                Have questions about your roof? Our team is here to help. Reach out via phone, email, or the form.
              </p>
              
              <div class="mt-10 space-y-6">
                <div v-if="phone" class="flex gap-4">
                  <div class="flex size-10 shrink-0 items-center justify-center rounded-lg bg-(--brand-soft) text-(--brand-ink)">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <h4 class="font-bold text-neutral-900">Phone</h4>
                    <p class="mt-1"><a :href="`tel:${phone}`" class="text-neutral-600 hover:text-(--brand-ink)">{{ phone }}</a></p>
                  </div>
                </div>
                
                <div v-if="email" class="flex gap-4">
                  <div class="flex size-10 shrink-0 items-center justify-center rounded-lg bg-(--brand-soft) text-(--brand-ink)">
                    <UIcon name="i-lucide-mail" class="size-5" />
                  </div>
                  <div>
                    <h4 class="font-bold text-neutral-900">Email</h4>
                    <p class="mt-1"><a :href="`mailto:${email}`" class="text-neutral-600 hover:text-(--brand-ink)">{{ email }}</a></p>
                  </div>
                </div>
                
                <div v-if="address" class="flex gap-4">
                  <div class="flex size-10 shrink-0 items-center justify-center rounded-lg bg-(--brand-soft) text-(--brand-ink)">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <h4 class="font-bold text-neutral-900">Location</h4>
                    <p class="mt-1 text-neutral-600">{{ address }}</p>
                    <a 
                      v-if="lat && lng"
                      :href="`https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}`"
                      target="_blank"
                      rel="noopener noreferrer"
                      class="mt-2 inline-block text-sm font-bold text-(--brand-ink) hover:underline"
                    >
                      Get Directions
                    </a>
                  </div>
                </div>
              </div>

              <!-- Map iframe fallback -->
              <div v-if="lat && lng" class="mt-10 overflow-hidden rounded-2xl border border-neutral-100 shadow-sm grayscale opacity-90">
                <iframe
                  width="100%"
                  height="300"
                  frameborder="0"
                  style="border:0"
                  :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_WITH_API_KEY_OR_USE_STATIC&q=${lat},${lng}`"
                  allowfullscreen
                  loading="lazy"
                  v-if="false"
                ></iframe>
                <!-- Placeholder for map since we can't use real API Keys reliably -->
                <div class="flex h-[300px] items-center justify-center bg-neutral-100 p-8 text-center">
                  <div class="max-w-xs">
                    <UIcon name="i-lucide-map" class="mx-auto size-12 text-neutral-300" />
                    <p class="mt-4 text-sm font-medium text-neutral-500">
                      Located in the Pacific region. Contact us for our specific service areas.
                    </p>
                    <UButton 
                      :href="`https://www.google.com/maps/search/?api=1&query=${lat},${lng}`"
                      target="_blank"
                      variant="ghost"
                      size="sm"
                      class="mt-2"
                    >
                      View on Google Maps
                    </UButton>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="rounded-2xl border border-neutral-100 bg-white p-8 shadow-sm">
              <h3 class="text-2xl font-bold text-neutral-900">Send a Message</h3>
              <p class="mt-2 text-neutral-600">Tell us about your roofing project.</p>
              
              <form v-if="formStatus !== 'success'" @submit.prevent="handleContactSubmit" class="mt-8 space-y-4">
                <!-- Honeypot -->
                <div class="sr-only">
                  <input v-model="formData.website" type="text" tabindex="-1" autocomplete="off" aria-hidden="true" />
                </div>
                
                <div class="grid gap-4 sm:grid-cols-2">
                  <div>
                    <label for="name" class="block text-sm font-medium text-neutral-700">Full Name</label>
                    <input 
                      id="name" 
                      v-model="formData.name" 
                      type="text" 
                      required 
                      maxlength="100"
                      class="mt-1 block w-full rounded-lg border border-neutral-200 px-4 py-2 text-neutral-900 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) focus:outline-hidden"
                      placeholder="Jane Doe"
                    />
                  </div>
                  <div>
                    <label for="email" class="block text-sm font-medium text-neutral-700">Email Address</label>
                    <input 
                      id="email" 
                      v-model="formData.email" 
                      type="email" 
                      required 
                      maxlength="254"
                      class="mt-1 block w-full rounded-lg border border-neutral-200 px-4 py-2 text-neutral-900 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) focus:outline-hidden"
                      placeholder="jane@example.com"
                    />
                  </div>
                </div>
                
                <div>
                  <label for="phone" class="block text-sm font-medium text-neutral-700">Phone Number (Optional)</label>
                  <input 
                    id="phone" 
                    v-model="formData.phone" 
                    type="tel" 
                    maxlength="30"
                    class="mt-1 block w-full rounded-lg border border-neutral-200 px-4 py-2 text-neutral-900 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) focus:outline-hidden"
                    placeholder="(555) 000-0000"
                  />
                </div>
                
                <div>
                  <label for="message" class="block text-sm font-medium text-neutral-700">How can we help?</label>
                  <textarea 
                    id="message" 
                    v-model="formData.message" 
                    required 
                    rows="4" 
                    maxlength="2000"
                    class="mt-1 block w-full rounded-lg border border-neutral-200 px-4 py-2 text-neutral-900 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) focus:outline-hidden"
                    placeholder="Tell us about your roof issues..."
                  ></textarea>
                </div>
                
                <p class="text-xs text-neutral-500">
                  This form opens your email app with your message ready to send.
                </p>
                
                <UButton 
                  type="submit" 
                  size="xl" 
                  block
                  :loading="formStatus === 'sending'"
                  class="bg-(--brand) hover:bg-(--brand-dark) text-white"
                >
                  Prepare Email
                </UButton>
              </form>
              
              <!-- Success Message -->
              <div v-else class="py-12 text-center" aria-live="polite">
                <div class="mx-auto flex size-16 items-center justify-center rounded-full bg-green-100 text-green-600">
                  <UIcon name="i-lucide-check" class="size-8" />
                </div>
                <h3 class="mt-4 text-xl font-bold text-neutral-900">Email App Opened</h3>
                <p class="mt-2 text-neutral-600">
                  Your message is ready. Please click "Send" in your email application.
                </p>
                <p v-if="email" class="mt-4 text-sm text-neutral-500">
                  If your app did not open, contact us directly at <br>
                  <a :href="`mailto:${email}`" class="font-bold text-(--brand-ink)">{{ email }}</a>
                </p>
                <UButton 
                  variant="ghost" 
                  class="mt-6" 
                  @click="formStatus = 'idle'"
                >
                  Start Over
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>
      
      <!-- FAQ Section -->
      <section class="bg-neutral-50 py-16 sm:py-24">
        <div class="mx-auto max-w-3xl px-4 sm:px-6 lg:px-8">
          <div class="text-center">
            <h2 class="text-3xl font-bold tracking-tight text-neutral-900">Frequently Asked Questions</h2>
          </div>
          <div class="mt-12 space-y-4">
            <UAccordion
              variant="ghost"
              color="neutral"
              :items="[
                { label: 'Do you offer free estimates?', content: 'Yes, we provide free, no-obligation inspections and quotes for all residential roofing projects.' },
                { label: 'How long does a typical roof replacement take?', content: 'Most residential roof replacements are completed within 1 to 3 days, depending on the size and complexity of the job.' },
                { label: 'Are you licensed and insured?', content: `Yes, ${businessName} is fully licensed and carries comprehensive liability and workers compensation insurance for your peace of mind.` },
                { label: 'What types of roofing materials do you work with?', content: 'We specialize in architectural shingles, clay tiles, and metal roofing systems. We can advise on the best material for your specific home.' },
                { label: 'Do you handle emergency leak repairs?', content: 'Yes, we prioritize emergency repair calls to prevent water damage to your home interiors.' }
              ]"
              class="w-full"
            />
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-neutral-900 py-12 text-white">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="grid gap-12 lg:grid-cols-3">
          <div>
            <h3 class="text-xl font-bold">{{ businessName }}</h3>
            <p class="mt-4 text-neutral-400">
              Reliable roofing experts dedicated to quality and customer service. Protecting local homes since 2017.
            </p>
            <div v-if="rating" class="mt-4 flex items-center gap-2">
              <span class="text-amber-400 font-bold">{{ rating }}</span>
              <div class="flex text-amber-400">
                <UIcon name="i-lucide-star" class="size-4 fill-current" />
              </div>
              <span class="text-neutral-500 text-sm">({{ reviewCount }} reviews)</span>
            </div>
          </div>
          
          <div>
            <h4 class="font-bold uppercase tracking-wider text-neutral-400">Quick Links</h4>
            <ul class="mt-4 space-y-2">
              <li v-for="link in navLinks" :key="link.href">
                <a :href="link.href" class="text-neutral-300 transition-colors hover:text-white">{{ link.label }}</a>
              </li>
            </ul>
          </div>
          
          <div>
            <h4 class="font-bold uppercase tracking-wider text-neutral-400">Contact Info</h4>
            <ul class="mt-4 space-y-4">
              <li v-if="address" class="flex gap-3 text-neutral-300">
                <UIcon name="i-lucide-map-pin" class="size-5 shrink-0 text-neutral-500" />
                <span>{{ address }}</span>
              </li>
              <li v-if="phone" class="flex gap-3 text-neutral-300">
                <UIcon name="i-lucide-phone" class="size-5 shrink-0 text-neutral-500" />
                <a :href="`tel:${phone}`">{{ phone }}</a>
              </li>
              <li v-if="email" class="flex gap-3 text-neutral-300">
                <UIcon name="i-lucide-mail" class="size-5 shrink-0 text-neutral-500" />
                <a :href="`mailto:${email}`">{{ email }}</a>
              </li>
            </ul>
          </div>
        </div>
        
        <div class="mt-12 border-t border-white/10 pt-8 text-center text-sm text-neutral-500">
          <p>&copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div 
      v-if="phone || (lat && lng)"
      class="fixed bottom-0 left-0 z-50 flex w-full border-t border-neutral-100 bg-white p-4 shadow-[0_-4px_10px_rgba(0,0,0,0.05)] md:hidden pb-[env(safe-area-inset-bottom,16px)]"
    >
      <div class="flex w-full gap-4">
        <UButton 
          v-if="phone"
          :to="`tel:${phone}`"
          block
          size="xl"
          icon="i-lucide-phone"
          class="grow bg-(--brand) hover:bg-(--brand-dark)"
        >
          Call
        </UButton>
        <UButton 
          v-if="lat && lng"
          :href="`https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}`"
          target="_blank"
          block
          size="xl"
          color="neutral"
          variant="outline"
          icon="i-lucide-map-pin"
          class="grow"
        >
          Map
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
/* Custom scroll offset for anchor links */
html {
  scroll-behavior: smooth;
}

/* Ensure branding variables are available to Tailwind utilities */
@theme {
  --color-brand: var(--brand);
  --color-brand-dark: var(--brand-dark);
  --color-brand-soft: var(--brand-soft);
  --color-brand-ink: var(--brand-ink);
}
</style>
</template>
