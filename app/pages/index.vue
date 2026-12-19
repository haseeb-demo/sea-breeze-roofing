<script setup lang="ts">
/**
 * Sea Breeze Roofing - Professional Landing Page
 * Built with Nuxt 4, Tailwind CSS v4, and Nuxt UI.
 */

// 1. Data Fetching & Normalization
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value)

// 2. Helpers & Utilities
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  return (!result || result.toLowerCase() === 'n/a') ? '' : result
}

const phone = computed(() => cleanString(b.value?.phone))
const rating = computed(() => b.value?.review_rating || 0)
const reviewCount = computed(() => b.value?.review_count || 0)
const businessName = computed(() => cleanString(b.value?.title) || 'Sea Breeze Roofing')

// Deduplicate and filter reviews
const reviews = computed(() => {
  const all = [...(b.value?.user_reviews || []), ...(b.value?.user_reviews_extended || [])]
  const unique = Array.from(new Map(all.map(r => [r.review_id, r])).values())
  return unique.filter(r => r.Rating >= 4 && (r.Description || r.text_original)).slice(0, 6)
})

// 3. SEO & Meta
const description = "Sea Breeze Roofing: Dependable, fast, and professional roofing services. Highly recommended for quality workmanship and reliable home protection."

useSeoMeta({
  title: `${businessName.value} | Roofing Contractor in California`,
  description,
  ogTitle: `${businessName.value} | Professional Roofing Services`,
  ogDescription: description,
  ogType: 'website',
  twitterCard: 'summary_large_image',
})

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

useSchemaOrg([
  defineLocalBusiness({
    name: businessName.value,
    image: b.value?.thumbnail,
    telephone: phone.value,
    address: {
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      addressRegion: b.value?.complete_address?.state,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    },
    aggregateRating: {
      ratingValue: rating.value,
      reviewCount: reviewCount.value
    }
  })
])

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

definePageMeta({
  colorMode: 'light'
})

// 4. Client-side Logic (Form & Navigation)
const isMenuOpen = ref(false)
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const currentYear = new Date().getFullYear()
const isMounted = ref(false)
onMounted(() => {
  isMounted.value = true
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMenuOpen.value = false
  })
})

const handleContact = () => {
  if (form.website) {
    formStatus.value = 'success'
    return
  }
  
  if (!form.name || !form.email || !form.message) return

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${form.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )
  
  const mailtoUrl = `mailto:${b.value?.emails?.[0] || 'seabreezeroofing@gmail.com'}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Services', href: '#services' },
  { name: 'Gallery', href: '#gallery' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Contact', href: '#contact' }
]
</script>

<template>
  <div class="min-h-screen bg-white text-neutral-900 font-sans selection:bg-(--brand-soft) selection:text-(--brand-ink)"
       style="--brand: #0369a1; --brand-dark: #075985; --brand-soft: #f0f9ff; --brand-ink: #0c4a6e;">
    
    <!-- Accessibility: Skip to Content -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-100 bg-white px-4 py-2 shadow-md rounded-md border border-neutral-200">
      Skip to content
    </a>

    <!-- Navigation Header -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-md border-b border-neutral-100 shadow-xs">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <div class="size-10 bg-(--brand) rounded-lg flex items-center justify-center text-white shrink-0">
            <UIcon name="i-lucide-waves" class="size-6" />
          </div>
          <span class="text-xl font-bold tracking-tight text-neutral-900">{{ businessName }}</span>
        </div>

        <!-- Desktop Menu -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" 
             class="text-sm font-medium text-neutral-600 hover:text-(--brand-ink) transition-colors">
            {{ link.name }}
          </a>
          <UButton v-if="phone" :to="`tel:${phone}`" size="lg" color="blue" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold rounded-full shadow-md transition-transform hover:scale-105">
            <template #leading>
              <UIcon name="i-lucide-phone" class="size-4" />
            </template>
            Call Now
          </UButton>
        </div>

        <!-- Mobile Toggle -->
        <button @click="isMenuOpen = !isMenuOpen" 
                class="md:hidden p-2 text-neutral-600 hover:bg-neutral-50 rounded-lg transition-colors"
                :aria-expanded="isMenuOpen" aria-controls="mobile-menu">
          <span class="sr-only">Toggle menu</span>
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu Overlay -->
      <Transition 
        enter-active-class="transition duration-200 ease-out" 
        enter-from-class="opacity-0 -translate-y-4" 
        enter-to-class="opacity-100 translate-y-0" 
        leave-active-class="transition duration-150 ease-in" 
        leave-from-class="opacity-100 translate-y-0" 
        leave-to-class="opacity-0 -translate-y-4">
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden absolute top-full left-0 w-full bg-white border-b border-neutral-100 shadow-xl px-4 py-6 space-y-4 flex flex-col">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" @click="isMenuOpen = false"
             class="text-lg font-medium text-neutral-900 p-2 hover:bg-neutral-50 rounded-lg">
            {{ link.name }}
          </a>
          <div class="pt-4 border-t border-neutral-100">
            <UButton v-if="phone" :to="`tel:${phone}`" block size="xl" color="blue" class="bg-(--brand) hover:bg-(--brand-dark) text-white rounded-xl">
              <template #leading>
                <UIcon name="i-lucide-phone" class="size-5" />
              </template>
              Call for Estimate
            </UButton>
          </div>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-neutral-50 pt-16 pb-24 lg:pt-32 lg:pb-40">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid lg:grid-cols-2 gap-12 items-center">
          <div class="relative z-10 space-y-8 text-center lg:text-left">
            <div v-if="rating" class="inline-flex items-center gap-2 px-3 py-1 bg-white rounded-full border border-neutral-200 shadow-xs">
              <div class="flex items-center text-amber-400">
                <UIcon name="i-lucide-star" class="size-4 fill-current" />
              </div>
              <span class="text-sm font-semibold text-neutral-700">{{ rating }} Rating</span>
              <span class="text-neutral-300">|</span>
              <span class="text-sm text-neutral-500">{{ reviewCount }} Reviews</span>
            </div>
            
            <h1 class="text-4xl sm:text-5xl lg:text-7xl font-extrabold tracking-tight text-neutral-900 text-balance leading-[1.1]">
              Professional Roofing <br class="hidden lg:block"> <span class="text-(--brand-ink)">You Can Depend On.</span>
            </h1>
            
            <p class="text-lg sm:text-xl text-neutral-600 max-w-xl mx-auto lg:mx-0 text-pretty">
              Sea Breeze Roofing delivers fast, professional, and high-quality roofing solutions. From emergency repairs to complete installations, we protect what matters most.
            </p>

            <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4">
              <UButton href="#contact" size="xl" color="blue" class="w-full sm:w-auto px-8 py-4 bg-(--brand) hover:bg-(--brand-dark) text-white text-lg font-bold rounded-2xl shadow-lg transition-transform active:scale-95">
                Get a Free Estimate
              </UButton>
              <UButton v-if="phone" :to="`tel:${phone}`" variant="ghost" size="xl" color="neutral" class="w-full sm:w-auto px-8 py-4 border-2 border-neutral-200 hover:bg-white text-neutral-700 font-semibold rounded-2xl">
                <template #leading>
                  <UIcon name="i-lucide-phone" class="size-5" />
                </template>
                {{ phone }}
              </UButton>
            </div>
          </div>

          <!-- Hero Image Composition -->
          <div class="relative flex justify-center">
            <div class="relative w-full aspect-[4/3] rounded-3xl overflow-hidden shadow-2xl border-4 border-white">
              <img v-if="b?.thumbnail" :src="b.thumbnail" :alt="businessName" class="w-full h-full object-cover" loading="eager" fetchpriority="high" referrerpolicy="no-referrer" />
              <!-- Illustrative Fallback if thumbnail is small or missing -->
              <img v-else src="https://images.unsplash.com/photo-1635424710928-0544e851294a?auto=format&fit=crop&q=80&w=1200" alt="New roof construction" class="w-full h-full object-cover" loading="eager" fetchpriority="high" />
              <div class="absolute inset-0 bg-linear-to-t from-black/60 via-transparent to-transparent flex items-end p-8">
                <p class="text-white text-sm font-medium italic opacity-90 italic">Illustrative example of professional roofing installation</p>
              </div>
            </div>
            <!-- Floating Decorative Card -->
            <div class="absolute -bottom-6 -left-6 hidden xl:flex bg-white p-4 rounded-2xl shadow-xl border border-neutral-100 items-center gap-4 animate-bounce-subtle">
              <div class="size-12 bg-green-100 rounded-full flex items-center justify-center text-green-600">
                <UIcon name="i-lucide-check-circle" class="size-6" />
              </div>
              <div>
                <p class="text-sm font-bold text-neutral-900">Highly Recommended</p>
                <p class="text-xs text-neutral-500">Exceeding expectations</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Stats / Highlights -->
      <section class="py-12 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 lg:grid-cols-4 gap-8">
            <div class="text-center p-6 bg-(--brand-soft) rounded-2xl border border-neutral-100">
              <p class="text-3xl font-extrabold text-(--brand-ink)">{{ rating || '5.0' }}</p>
              <p class="text-sm font-medium text-neutral-600 mt-1 uppercase tracking-wider">Average Rating</p>
            </div>
            <div class="text-center p-6 bg-(--brand-soft) rounded-2xl border border-neutral-100">
              <p class="text-3xl font-extrabold text-(--brand-ink)">Fast</p>
              <p class="text-sm font-medium text-neutral-600 mt-1 uppercase tracking-wider">Project Speed</p>
            </div>
            <div class="text-center p-6 bg-(--brand-soft) rounded-2xl border border-neutral-100">
              <p class="text-3xl font-extrabold text-(--brand-ink)">100%</p>
              <p class="text-sm font-medium text-neutral-600 mt-1 uppercase tracking-wider">Professional</p>
            </div>
            <div class="text-center p-6 bg-(--brand-soft) rounded-2xl border border-neutral-100">
              <p class="text-3xl font-extrabold text-(--brand-ink)">Local</p>
              <p class="text-sm font-medium text-neutral-600 mt-1 uppercase tracking-wider">Expertise</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-2 lg:gap-16 items-center">
            <div class="space-y-6">
              <h2 class="text-sm font-bold tracking-widest text-(--brand-ink) uppercase">Our Story</h2>
              <h3 class="text-3xl sm:text-4xl font-bold text-neutral-900 leading-tight">
                Built on dependability and exceptional workmanship.
              </h3>
              <div class="prose prose-lg text-neutral-600 max-w-none">
                <p>
                  {{ b?.description || "Sea Breeze Roofing is a dedicated roofing contractor focused on delivering high-quality solutions with a focus on dependability and speed. We understand that your roof is your home's first line of defense, which is why we approach every project with professional expertise." }}
                </p>
                <p>
                  Our customers frequently highlight our ability to "get things done" and exceed expectations. Whether it's a minor repair or a complete replacement, we treat every home as if it were our own.
                </p>
              </div>
              <ul class="space-y-4 pt-4">
                <li class="flex items-start gap-3">
                  <div class="mt-1 size-5 bg-(--brand-soft) rounded-full flex items-center justify-center text-(--brand-ink)">
                    <UIcon name="i-lucide-check" class="size-3" />
                  </div>
                  <span class="text-neutral-700 font-medium">Fast and dependable service timelines</span>
                </li>
                <li class="flex items-start gap-3">
                  <div class="mt-1 size-5 bg-(--brand-soft) rounded-full flex items-center justify-center text-(--brand-ink)">
                    <UIcon name="i-lucide-check" class="size-3" />
                  </div>
                  <span class="text-neutral-700 font-medium">Professional workmanship guaranteed</span>
                </li>
                <li class="flex items-start gap-3">
                  <div class="mt-1 size-5 bg-(--brand-soft) rounded-full flex items-center justify-center text-(--brand-ink)">
                    <UIcon name="i-lucide-check" class="size-3" />
                  </div>
                  <span class="text-neutral-700 font-medium">Exceptional customer satisfaction focus</span>
                </li>
              </ul>
            </div>
            <div class="mt-12 lg:mt-0 grid grid-cols-2 gap-4">
              <div class="space-y-4">
                <img src="https://images.unsplash.com/photo-1449156001935-d2863fb72690?auto=format&fit=crop&q=80&w=600" alt="Roof repair work" class="rounded-2xl shadow-lg aspect-square object-cover" />
                <img src="https://images.unsplash.com/photo-1632759145351-1d592919f522?auto=format&fit=crop&q=80&w=600" alt="New roof shingles" class="rounded-2xl shadow-lg aspect-[3/4] object-cover" />
              </div>
              <div class="space-y-4 pt-12">
                <img src="https://images.unsplash.com/photo-1516880711640-ef7db81be3e1?auto=format&fit=crop&q=80&w=600" alt="Residential building" class="rounded-2xl shadow-lg aspect-[3/4] object-cover" />
                <img src="https://images.unsplash.com/photo-1541888946425-d81bb19480c5?auto=format&fit=crop&q=80&w=600" alt="Construction detail" class="rounded-2xl shadow-lg aspect-square object-cover" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-neutral-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <h2 class="text-sm font-bold tracking-widest text-(--brand-ink) uppercase">Specialized Solutions</h2>
            <h3 class="text-4xl font-bold text-neutral-900">What We Do Best</h3>
            <p class="text-lg text-neutral-600">Expert services tailored to protect your home from the elements.</p>
          </div>
          
          <div class="grid md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-3xl shadow-xs border border-neutral-100 hover:shadow-md transition-shadow">
              <div class="size-14 bg-(--brand-soft) rounded-2xl flex items-center justify-center text-(--brand-ink) mb-6">
                <UIcon name="i-lucide-home" class="size-8" />
              </div>
              <h4 class="text-xl font-bold mb-4">Residential Roofing</h4>
              <p class="text-neutral-600 leading-relaxed">Full installation of high-quality roofing systems designed to last for decades.</p>
            </div>
            
            <div class="bg-white p-8 rounded-3xl shadow-xs border border-neutral-100 hover:shadow-md transition-shadow">
              <div class="size-14 bg-(--brand-soft) rounded-2xl flex items-center justify-center text-(--brand-ink) mb-6">
                <UIcon name="i-lucide-hammer" class="size-8" />
              </div>
              <h4 class="text-xl font-bold mb-4">Roof Repairs</h4>
              <p class="text-neutral-600 leading-relaxed">Fast, dependable leak detection and structural repairs to restore your roof's integrity.</p>
            </div>

            <div class="bg-white p-8 rounded-3xl shadow-xs border border-neutral-100 hover:shadow-md transition-shadow">
              <div class="size-14 bg-(--brand-soft) rounded-2xl flex items-center justify-center text-(--brand-ink) mb-6">
                <UIcon name="i-lucide-zap" class="size-8" />
              </div>
              <h4 class="text-xl font-bold mb-4">Emergency Service</h4>
              <p class="text-neutral-600 leading-relaxed">We understand when things need fixing fast. Dependable response when you need it most.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section id="gallery" class="py-24 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-12 gap-6">
            <div class="space-y-4">
              <h2 class="text-sm font-bold tracking-widest text-(--brand-ink) uppercase">Project Showcase</h2>
              <h3 class="text-4xl font-bold text-neutral-900">Our Work in Action</h3>
            </div>
            <p class="text-neutral-500 max-w-sm">A glimpse into the quality and professionalism we bring to every job site.</p>
          </div>

          <div class="grid grid-cols-2 lg:grid-cols-3 gap-4 lg:gap-6">
            <div v-if="b?.thumbnail" class="aspect-video rounded-2xl overflow-hidden group">
              <img :src="b.thumbnail" alt="Sea Breeze Roofing Office" class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-110" referrerpolicy="no-referrer" />
            </div>
            <div class="aspect-video rounded-2xl overflow-hidden group">
              <img src="https://images.unsplash.com/photo-1635424710928-0544e851294a?auto=format&fit=crop&q=80&w=800" alt="Roof installation" class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-110" />
            </div>
            <div class="aspect-video rounded-2xl overflow-hidden group">
              <img src="https://images.unsplash.com/photo-1449156001935-d2863fb72690?auto=format&fit=crop&q=80&w=800" alt="Roof detailing" class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-110" />
            </div>
            <div class="aspect-video rounded-2xl overflow-hidden group">
              <img src="https://images.unsplash.com/photo-1584622781564-1d9876a13d00?auto=format&fit=crop&q=80&w=800" alt="Modern house roof" class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-110" />
            </div>
            <div class="aspect-video rounded-2xl overflow-hidden group">
              <img src="https://images.unsplash.com/photo-1541888946425-d81bb19480c5?auto=format&fit=crop&q=80&w=800" alt="Shingle installation" class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-110" />
            </div>
            <div class="aspect-video rounded-2xl overflow-hidden group">
              <img src="https://images.unsplash.com/photo-1605276374104-dee2a0ed3cd6?auto=format&fit=crop&q=80&w=800" alt="Roof construction site" class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-110" />
            </div>
          </div>
          <p class="mt-8 text-center text-sm text-neutral-400 italic">Images above are illustrative of our professional roofing capabilities.</p>
        </div>
      </section>

      <!-- Testimonials Section -->
      <section id="reviews" class="py-24 bg-(--brand-soft) scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-sm font-bold tracking-widest text-(--brand-ink) uppercase mb-4">Client Feedback</h2>
            <h3 class="text-4xl font-bold text-neutral-900 mb-6">What Our Customers Say</h3>
            <div v-if="rating" class="flex flex-col items-center gap-2">
              <div class="flex items-center text-amber-400 gap-1">
                <UIcon v-for="i in 5" :key="i" :name="i <= Math.floor(rating) ? 'i-lucide-star' : 'i-lucide-star-half'" class="size-6 fill-current" />
              </div>
              <p class="text-neutral-600 font-medium">Rated {{ rating }} out of 5 based on {{ reviewCount }} Google reviews</p>
            </div>
          </div>

          <div class="grid md:grid-cols-2 gap-8">
            <div v-for="review in reviews" :key="review.review_id" class="bg-white p-8 rounded-3xl shadow-sm border border-neutral-100 flex flex-col h-full">
              <div class="flex items-center gap-4 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="lg" />
                <div>
                  <p class="font-bold text-neutral-900">{{ review.Name }}</p>
                  <p class="text-xs text-neutral-500">{{ review.When }}</p>
                </div>
                <div class="ml-auto flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" v-show="i <= review.Rating" />
                </div>
              </div>
              <blockquote class="text-neutral-700 italic flex-grow leading-relaxed">
                "{{ review.Description || review.text_original }}"
              </blockquote>
              <div v-if="review.reply_text_original" class="mt-6 pl-4 border-l-2 border-(--brand-soft) italic text-sm text-neutral-500">
                <p class="font-semibold text-neutral-800 mb-1">Response from Owner:</p>
                "{{ review.reply_text_original }}"
              </div>
            </div>
          </div>
          
          <div class="mt-12 text-center">
            <UButton v-if="b?.reviews_link" :to="b.reviews_link" target="_blank" variant="outline" size="lg" class="rounded-full border-2">
              Read all reviews on Google
            </UButton>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24 bg-white">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-12">
            <h2 class="text-3xl font-bold text-neutral-900">Frequently Asked Questions</h2>
          </div>
          <div class="space-y-4">
            <details class="group bg-neutral-50 rounded-2xl border border-neutral-100">
              <summary class="flex items-center justify-between p-6 cursor-pointer list-none">
                <span class="font-bold text-neutral-900">How quickly can you start a roofing project?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="px-6 pb-6 text-neutral-600">
                Our customers describe us as fast and dependable. We aim to get your repairs or installation started as promptly as possible, especially for emergency fixes.
              </div>
            </details>
            <details class="group bg-neutral-50 rounded-2xl border border-neutral-100">
              <summary class="flex items-center justify-between p-6 cursor-pointer list-none">
                <span class="font-bold text-neutral-900">Are you a professional roofing company?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="px-6 pb-6 text-neutral-600">
                Yes, Sea Breeze Roofing is a professional roofing contractor. Reviewers consistently mention our professionalism and high-quality workmanship.
              </div>
            </details>
            <details class="group bg-neutral-50 rounded-2xl border border-neutral-100">
              <summary class="flex items-center justify-between p-6 cursor-pointer list-none">
                <span class="font-bold text-neutral-900">What services do you provide?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="px-6 pb-6 text-neutral-600">
                We specialize in residential roofing installations and dependable roof repairs. Whether you have a leak or need a completely new roof, we can help.
              </div>
            </details>
            <details class="group bg-neutral-50 rounded-2xl border border-neutral-100">
              <summary class="flex items-center justify-between p-6 cursor-pointer list-none">
                <span class="font-bold text-neutral-900">Do you offer free estimates?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="px-6 pb-6 text-neutral-600">
                Yes! Please call us at {{ phone }} or use the contact form below to request your estimate.
              </div>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-neutral-900 text-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-2 lg:gap-16">
            <div>
              <h2 class="text-3xl sm:text-4xl font-bold mb-6">Get in Touch</h2>
              <p class="text-neutral-400 text-lg mb-10">Ready to start your project or need a repair? Contact us today for dependable service.</p>
              
              <div class="space-y-8">
                <div v-if="phone" class="flex items-center gap-6 group">
                  <div class="size-14 bg-neutral-800 rounded-2xl flex items-center justify-center text-(--brand-ink) group-hover:bg-(--brand) group-hover:text-white transition-colors">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <p class="text-sm font-medium text-neutral-500 uppercase tracking-wider">Call Us</p>
                    <a :href="`tel:${phone}`" class="text-xl font-bold hover:text-(--brand-ink) transition-colors">{{ phone }}</a>
                  </div>
                </div>

                <div v-if="b?.emails?.[0]" class="flex items-center gap-6 group">
                  <div class="size-14 bg-neutral-800 rounded-2xl flex items-center justify-center text-(--brand-ink) group-hover:bg-(--brand) group-hover:text-white transition-colors">
                    <UIcon name="i-lucide-mail" class="size-6" />
                  </div>
                  <div>
                    <p class="text-sm font-medium text-neutral-500 uppercase tracking-wider">Email Us</p>
                    <a :href="`mailto:${b.emails[0]}`" class="text-xl font-bold hover:text-(--brand-ink) transition-colors">{{ b.emails[0] }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-6 group">
                  <div class="size-14 bg-neutral-800 rounded-2xl flex items-center justify-center text-(--brand-ink) group-hover:bg-(--brand) group-hover:text-white transition-colors">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <p class="text-sm font-medium text-neutral-500 uppercase tracking-wider">Location</p>
                    <p class="text-xl font-bold">Serving the Central Valley & Coast</p>
                  </div>
                </div>
              </div>

              <!-- Map Embed -->
              <div v-if="b?.latitude && (b?.longitude || b?.longtitude)" class="mt-12 h-64 bg-neutral-800 rounded-3xl overflow-hidden border border-neutral-700">
                <iframe
                  width="100%"
                  height="100%"
                  frameborder="0"
                  style="border:0"
                  :src="`https://www.google.com/maps?q=${b.latitude},${b.longitude || b.longtitude}&hl=en&z=14&output=embed`"
                  allowfullscreen
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                ></iframe>
              </div>
            </div>

            <!-- Contact Form Card -->
            <div class="mt-12 lg:mt-0">
              <div class="bg-white rounded-3xl p-8 shadow-2xl text-neutral-900">
                <h3 class="text-2xl font-bold mb-2">Request an Estimate</h3>
                <p class="text-neutral-500 mb-8">Fill out the form below and we'll be in touch soon.</p>
                
                <form @submit.prevent="handleContact" class="space-y-5">
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <input v-model="form.website" type="text" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="grid sm:grid-cols-2 gap-5">
                    <div class="space-y-2">
                      <label for="name" class="text-sm font-bold text-neutral-700">Full Name *</label>
                      <input id="name" v-model="form.name" required type="text" placeholder="John Doe" 
                             class="w-full bg-neutral-50 border-2 border-neutral-100 rounded-xl px-4 py-3 focus:outline-hidden focus:border-(--brand) transition-colors" />
                    </div>
                    <div class="space-y-2">
                      <label for="email" class="text-sm font-bold text-neutral-700">Email Address *</label>
                      <input id="email" v-model="form.email" required type="email" placeholder="john@example.com" 
                             class="w-full bg-neutral-50 border-2 border-neutral-100 rounded-xl px-4 py-3 focus:outline-hidden focus:border-(--brand) transition-colors" />
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="phone" class="text-sm font-bold text-neutral-700">Phone Number</label>
                    <input id="phone" v-model="form.phone" type="tel" placeholder="(555) 000-0000" 
                           class="w-full bg-neutral-50 border-2 border-neutral-100 rounded-xl px-4 py-3 focus:outline-hidden focus:border-(--brand) transition-colors" />
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="text-sm font-bold text-neutral-700">Message *</label>
                    <textarea id="message" v-model="form.message" required rows="4" placeholder="How can we help?" 
                              class="w-full bg-neutral-50 border-2 border-neutral-100 rounded-xl px-4 py-3 focus:outline-hidden focus:border-(--brand) transition-colors resize-none"></textarea>
                  </div>

                  <div v-if="formStatus === 'success'" class="bg-green-50 text-green-700 p-4 rounded-xl border border-green-100 animate-in fade-in slide-in-from-top-2">
                    <p class="font-bold flex items-center gap-2">
                      <UIcon name="i-lucide-check-circle" class="size-5" />
                      Ready to send!
                    </p>
                    <p class="text-sm">Your email application should have opened. If not, please contact us directly at {{ phone }}.</p>
                  </div>

                  <UButton type="submit" block size="xl" color="blue" 
                           :disabled="formStatus === 'sending'" 
                           class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold py-4 rounded-xl transition-all active:scale-[0.98]">
                    <span v-if="formStatus === 'sending'">Opening Email App...</span>
                    <span v-else>Send Message</span>
                  </UButton>
                  
                  <p class="text-center text-xs text-neutral-400">
                    This form opens your email app with your message ready to send.
                  </p>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-white border-t border-neutral-100 pt-16 pb-32">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid md:grid-cols-3 gap-12">
        <div class="space-y-6">
          <div class="flex items-center gap-2">
            <div class="size-8 bg-(--brand) rounded-lg flex items-center justify-center text-white shrink-0">
              <UIcon name="i-lucide-waves" class="size-5" />
            </div>
            <span class="text-xl font-bold text-neutral-900">{{ businessName }}</span>
          </div>
          <p class="text-neutral-500 leading-relaxed">
            Professional and dependable roofing services serving the Central California region. We specialize in residential installations and fast, effective repairs.
          </p>
          <div class="flex items-center gap-4">
             <UButton v-if="b?.link" :to="b.link" target="_blank" icon="i-lucide-map" color="neutral" variant="ghost" class="rounded-full" />
             <UButton v-if="b?.web_site" :to="b.web_site" target="_blank" icon="i-lucide-globe" color="neutral" variant="ghost" class="rounded-full" />
          </div>
        </div>

        <div>
          <h4 class="font-bold text-neutral-900 mb-6">Quick Links</h4>
          <ul class="space-y-4">
            <li v-for="link in navLinks" :key="link.href">
              <a :href="link.href" class="text-neutral-500 hover:text-(--brand-ink) transition-colors">{{ link.name }}</a>
            </li>
          </ul>
        </div>

        <div>
          <h4 class="font-bold text-neutral-900 mb-6">Contact Info</h4>
          <ul class="space-y-4">
            <li v-if="phone" class="flex items-start gap-3">
              <UIcon name="i-lucide-phone" class="size-5 text-neutral-400" />
              <a :href="`tel:${phone}`" class="text-neutral-500 hover:text-(--brand-ink)">{{ phone }}</a>
            </li>
            <li class="flex items-start gap-3">
              <UIcon name="i-lucide-map-pin" class="size-5 text-neutral-400" />
              <span class="text-neutral-500">Service areas across California</span>
            </li>
            <li class="flex items-start gap-3">
              <UIcon name="i-lucide-clock" class="size-5 text-neutral-400" />
              <span class="text-neutral-500">Contact us for business hours & availability</span>
            </li>
          </ul>
        </div>
      </div>
      
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 mt-16 pt-8 border-t border-neutral-100 flex flex-col md:flex-row justify-between items-center gap-4 text-sm text-neutral-400">
        <p>&copy; {{ currentYear }} {{ businessName }}. All rights reserved.</p>
        <p>Expert Roofing Contractor Services</p>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full bg-white border-t border-neutral-100 px-4 py-3 z-50 pb-[env(safe-area-inset-bottom)] shadow-[0_-4px_12px_rgba(0,0,0,0.05)]">
      <div class="grid grid-cols-2 gap-3">
        <UButton v-if="phone" :to="`tel:${phone}`" size="xl" block color="blue" class="bg-(--brand) hover:bg-(--brand-dark) rounded-xl font-bold">
          <template #leading>
            <UIcon name="i-lucide-phone" class="size-5" />
          </template>
          Call
        </UButton>
        <UButton href="#contact" size="xl" block variant="outline" color="neutral" class="border-2 rounded-xl font-bold">
          <template #leading>
            <UIcon name="i-lucide-mail" class="size-5" />
          </template>
          Inquire
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
@keyframes bounce-subtle {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-10px); }
}

.animate-bounce-subtle {
  animation: bounce-subtle 4s ease-in-out infinite;
}

@media (prefers-reduced-motion: reduce) {
  .animate-bounce-subtle {
    animation: none;
  }
  .scroll-smooth {
    scroll-behavior: auto !important;
  }
}

/* Custom UI Overrides */
.text-balance {
  text-wrap: balance;
}
.text-pretty {
  text-wrap: pretty;
}
</style>
</template>
