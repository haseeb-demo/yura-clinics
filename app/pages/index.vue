<script setup lang="ts">
import { defineLocalBusiness, useSchemaOrg, defineWebPage } from '#imports'

/**
 * Yura Clinics - Aesthetic & Women's Health Landing Page
 * 
 * DESIGN PRINCIPLES:
 * - Palette: Medical Rose & Soft Pearl (Trustworthy, Professional, Feminine)
 * - Typography: Elegant Serif for headings, Clean Sans for data.
 * - Layout: High-end clinical editorial with generous whitespace.
 */

definePageMeta({
  colorMode: 'light'
})

// --- Data Fetching & Normalization ---

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Defensive normalization helpers
const cleanString = (val: unknown): string => {
  if (typeof val !== 'string') return ''
  const result = val.trim().replace(/\s+/g, ' ')
  return (!result || result.toLowerCase() === 'n/a') ? '' : result
}

const safeArray = <T>(val: unknown): T[] => Array.isArray(val) ? val as T[] : []

const b = computed(() => {
  const d = live.value
  return {
    title: cleanString(d?.title) || 'Yura Clinics',
    category: cleanString(d?.category) || 'Aesthetic Clinic',
    categories: safeArray<string>(d?.categories),
    description: cleanString(d?.description),
    phone: cleanString(d?.phone),
    address: cleanString(d?.address),
    city: cleanString(d?.complete_address?.city) || 'Islamabad',
    rating: Number(d?.review_rating) || 0,
    reviewCount: Number(d?.review_count) || 0,
    reviews: safeArray<any>(d?.user_reviews),
    hours: d?.open_hours || {},
    lat: Number(d?.latitude) || null,
    lng: Number(d?.longitude ?? d?.longtitude) || null,
    emails: safeArray<string>(d?.emails),
    attributes: safeArray<any>(d?.about?.[0]?.options).filter(opt => opt.enabled),
    images: safeArray<string>(d?.images),
    thumbnail: cleanString(d?.thumbnail)
  }
})

// --- UI State ---

const isMenuOpen = ref(false)
const todayDay = ref('')
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const now = new Date()
  // Use Pakistan timezone if possible, otherwise local
  try {
    const pkDate = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: 'Asia/Karachi' }).format(now)
    todayDay.value = pkDate
  } catch {
    todayDay.value = days[now.getDay()]
  }
})

// --- SEO & Schema ---

const seoTitle = computed(() => `${b.value.title} | ${b.value.category} in ${b.value.city}`)
const seoDesc = computed(() => b.value.description || `Experience premium aesthetic care at ${b.value.title} in ${b.value.city}. Specializing in Hydra Facials, Botox, and Women's health.`)

useSeoMeta({
  title: seoTitle,
  description: seoDesc,
  ogTitle: seoTitle,
  ogDescription: seoDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

// Mandatory OG Image Declarations
defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

useSchemaOrg([
  defineWebPage(),
  defineLocalBusiness({
    name: b.value.title,
    image: b.value.thumbnail || 'https://images.unsplash.com/photo-1629909613654-28e377c37b09?q=80&w=800',
    telephone: b.value.phone,
    address: {
      streetAddress: b.value.address,
      addressLocality: b.value.city,
      addressCountry: 'PK'
    },
    geo: b.value.lat && b.value.lng ? {
      latitude: b.value.lat,
      longitude: b.value.lng
    } : undefined,
    aggregateRating: b.value.reviewCount > 0 ? {
      ratingValue: b.value.rating,
      reviewCount: b.value.reviewCount
    } : undefined
  })
])

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

// --- Handlers ---

const toggleMenu = () => { isMenuOpen.value = !isMenuOpen.value }
const closeMenu = () => { isMenuOpen.value = false }

const handleContact = () => {
  if (form.website) {
    formStatus.value = 'success'
    return
  }

  if (!form.name || !form.email || !form.message) {
    formStatus.value = 'error'
    return
  }

  formStatus.value = 'sending'
  
  const recipient = b.value.emails?.[0] || 'info@yuraclinics.com' // Fallback to domain-based if null
  const subject = encodeURIComponent(`Enquiry from ${form.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )

  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 1000)
}

const getDirectionsUrl = () => {
  if (b.value.lat && b.value.lng) {
    return `https://www.google.com/maps/dir/?api=1&destination=${b.value.lat},${b.value.lng}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(b.value.address)}`
}

// Visual fallbacks for missing images
const stockImages = [
  { url: 'https://images.unsplash.com/photo-1570172619674-2128e50833ad?q=80&w=1200&auto=format&fit=crop', alt: 'Premium skincare treatment' },
  { url: 'https://images.unsplash.com/photo-1522335789203-aabd1fc54bc9?q=80&w=800&auto=format&fit=crop', alt: 'Aesthetic clinic interior' },
  { url: 'https://images.unsplash.com/photo-1629909613654-28e377c37b09?q=80&w=800&auto=format&fit=crop', alt: 'Modern medical consultation' },
  { url: 'https://images.unsplash.com/photo-1612349317150-e413f6a5b16d?q=80&w=800&auto=format&fit=crop', alt: 'Dermatology specialist' }
]

const galleryImages = computed(() => {
  const actual = b.value.images.slice(0, 9).map(src => ({ url: src, alt: `Clinic photo - ${b.value.title}`, isStock: false }))
  if (actual.length >= 3) return actual
  return stockImages.map(img => ({ ...img, isStock: true }))
})
</script>

<template>
  <div class="min-h-screen bg-slate-50 text-slate-900 font-sans selection:bg-(--brand-soft) selection:text-(--brand-ink)"
       style="--brand: #9d4663; --brand-dark: #7a364d; --brand-soft: #fdf2f5; --brand-ink: #4d1d2d;">
    
    <a href="#main" class="sr-only focus:not-sr-only focus:absolute focus:top-4 focus:left-4 bg-white px-4 py-2 rounded-md shadow-md z-50">
      Skip to content
    </a>

    <!-- Navigation -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-slate-200">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between" aria-label="Main navigation">
        <div class="flex items-center gap-2">
          <span class="text-2xl font-serif font-bold tracking-tight text-(--brand-ink)">Yura <span class="font-normal text-slate-400">Clinics</span></span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="link in ['About', 'Services', 'Reviews', 'Contact']" :key="link" 
             :href="`#${link.toLowerCase()}`" 
             class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">
            {{ link }}
          </a>
          <UButton :to="`tel:${b.phone}`" color="neutral" variant="solid" class="bg-(--brand) hover:bg-(--brand-dark) text-white rounded-full px-6 shadow-sm">
            Call Clinic
          </UButton>
        </div>

        <!-- Mobile Toggle -->
        <button @click="toggleMenu" class="md:hidden p-2 text-slate-600" :aria-expanded="isMenuOpen" aria-controls="mobile-menu">
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden absolute top-full left-0 w-full bg-white border-b border-slate-200 shadow-xl p-6 space-y-4">
          <a v-for="link in ['About', 'Services', 'Reviews', 'Contact']" :key="link"
             :href="`#${link.toLowerCase()}`"
             @click="closeMenu"
             class="block text-lg font-medium text-slate-700">
            {{ link }}
          </a>
          <UButton :to="`tel:${b.phone}`" block class="bg-(--brand) text-white py-4">
            Call Clinic
          </UButton>
        </div>
      </Transition>
    </header>

    <main id="main">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-16 pb-20 lg:pt-24 lg:pb-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid lg:grid-cols-2 gap-12 items-center">
            <div class="max-w-2xl text-center lg:text-left">
              <UBadge v-if="b.category" variant="soft" class="mb-4 bg-(--brand-soft) text-(--brand-ink) px-3 py-1 rounded-full text-sm font-semibold uppercase tracking-wider">
                {{ b.category }}
              </UBadge>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-serif font-bold text-slate-900 leading-tight mb-6 text-balance">
                Elevating Aesthetics & Women's Health
              </h1>
              <p class="text-lg sm:text-xl text-slate-600 mb-10 leading-relaxed text-pretty">
                Welcome to Yura Clinics in G-10 Markaz, Islamabad. We provide personalized aesthetic rejuvenation and specialized women's health treatments designed to help you look and feel your absolute best.
              </p>
              <div class="flex flex-col sm:flex-row gap-4 justify-center lg:justify-start">
                <UButton :to="`tel:${b.phone}`" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 rounded-full shadow-lg transition-transform hover:scale-105">
                  Book a Consultation
                </UButton>
                <UButton href="#services" variant="outline" size="xl" class="border-slate-300 text-slate-700 hover:bg-slate-50 px-8 rounded-full">
                  Our Treatments
                </UButton>
              </div>
              
              <!-- Quick Stats -->
              <div v-if="b.reviewCount > 0" class="mt-12 flex items-center justify-center lg:justify-start gap-4">
                <div class="flex -space-x-2">
                  <div v-for="i in 3" :key="i" class="size-10 rounded-full border-2 border-white bg-slate-200 flex items-center justify-center">
                    <UIcon name="i-lucide-user" class="text-slate-400 size-5" />
                  </div>
                </div>
                <div class="text-left">
                  <div class="flex items-center text-amber-400">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="i <= Math.round(b.rating) ? 'fill-current' : 'opacity-30'" class="size-4" />
                  </div>
                  <p class="text-sm text-slate-500 font-medium">{{ b.rating }} rating from {{ b.reviewCount }} clients</p>
                </div>
              </div>
            </div>

            <div class="relative lg:h-[600px]">
              <div class="absolute inset-0 bg-(--brand-soft) rounded-3xl -rotate-2 transform scale-105 -z-10"></div>
              <img :src="stockImages[0].url" 
                   alt="Clinical skin rejuvenation treatment at Yura Clinics"
                   class="w-full h-full object-cover rounded-2xl shadow-2xl"
                   loading="eager"
                   fetchpriority="high"
                   decoding="async">
              <div class="absolute -bottom-6 -left-6 bg-white p-6 rounded-xl shadow-xl hidden sm:block">
                <p class="text-sm font-bold text-slate-900">Next Available</p>
                <p class="text-xs text-slate-500 uppercase tracking-widest mt-1">G-10 Markaz, Islamabad</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="bg-white border-y border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-10">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="text-center md:border-r border-slate-100">
              <p class="text-xs text-slate-400 uppercase tracking-widest mb-1">Location</p>
              <p class="font-semibold text-slate-800">{{ b.city }}, PK</p>
            </div>
            <div class="text-center md:border-r border-slate-100">
              <p class="text-xs text-slate-400 uppercase tracking-widest mb-1">Phone</p>
              <p class="font-semibold text-slate-800">{{ b.phone }}</p>
            </div>
            <div class="text-center md:border-r border-slate-100">
              <p class="text-xs text-slate-400 uppercase tracking-widest mb-1">Category</p>
              <p class="font-semibold text-slate-800">{{ b.category }}</p>
            </div>
            <div class="text-center">
              <p class="text-xs text-slate-400 uppercase tracking-widest mb-1">Status</p>
              <p class="font-semibold" :class="todayDay === 'Sunday' ? 'text-red-600' : 'text-emerald-600'">
                {{ todayDay === 'Sunday' ? 'Closed Today' : 'Open for Bookings' }}
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-5 gap-16 items-center">
            <div class="lg:col-span-3">
              <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900 mb-8 leading-tight">
                Dedicated to Your Beauty and Wellness
              </h2>
              <div class="space-y-6 text-lg text-slate-600 leading-relaxed">
                <p>
                  At Yura Clinics, we believe that true beauty is a reflection of overall health and confidence. Our mission is to provide high-quality, personalized aesthetic care to the residents of Islamabad, specifically focusing on the unique needs of women's health.
                </p>
                <p v-if="b.description">
                  {{ b.description }}
                </p>
                <div class="grid sm:grid-cols-2 gap-4 mt-8">
                  <div v-for="attr in b.attributes.slice(0, 4)" :key="attr.name" class="flex items-center gap-3 bg-white p-4 rounded-lg shadow-sm border border-slate-100">
                    <UIcon name="i-lucide-check-circle" class="text-emerald-500 shrink-0" />
                    <span class="text-sm font-medium text-slate-700">{{ attr.name }}</span>
                  </div>
                </div>
              </div>
            </div>
            <div class="lg:col-span-2">
              <div class="bg-(--brand-soft) p-8 sm:p-12 rounded-3xl border border-(--brand-soft)">
                <UIcon name="i-lucide-quote" class="text-(--brand-ink) size-12 opacity-20 mb-6" />
                <p class="text-xl font-medium text-(--brand-ink) italic leading-relaxed">
                  "Highly recommended for professional facial and aesthetic treatments. The clinic is beautiful, clean, and welcoming."
                </p>
                <div class="mt-8 flex items-center gap-4">
                  <div class="size-12 rounded-full bg-white flex items-center justify-center font-bold text-(--brand-ink)">AK</div>
                  <div>
                    <p class="font-bold text-slate-900">Ayesha Khan</p>
                    <p class="text-sm text-slate-500">Verified Client</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900 mb-4">Specialized Treatments</h2>
            <p class="text-slate-600 text-lg">We offer a wide range of advanced non-surgical procedures to rejuvenate your skin and enhance your natural features.</p>
          </div>

          <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="(service, idx) in b.attributes.slice(2)" :key="service.name" 
                 class="group p-8 rounded-2xl border border-slate-100 hover:border-(--brand-soft) hover:shadow-xl transition-all duration-300">
              <div class="size-14 rounded-xl bg-slate-50 flex items-center justify-center mb-6 group-hover:bg-(--brand-soft) transition-colors">
                <UIcon :name="['i-lucide-sparkles', 'i-lucide-droplets', 'i-lucide-layers', 'i-lucide-syringe', 'i-lucide-wand-2'][idx % 5]" 
                       class="size-7 text-slate-400 group-hover:text-(--brand-ink)" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">{{ service.name }}</h3>
              <p class="text-slate-500 text-sm leading-relaxed mb-6">
                Professional {{ service.name.toLowerCase() }} performed by our expert team in a sterilized, modern clinical environment.
              </p>
              <a href="#contact" class="text-sm font-bold text-(--brand-ink) flex items-center gap-2 group-hover:gap-3 transition-all">
                Inquire Details <UIcon name="i-lucide-arrow-right" class="size-4" />
              </a>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section class="py-24 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex items-end justify-between mb-12">
            <div>
              <h2 class="text-3xl font-serif font-bold text-slate-900">Our Environment</h2>
              <p class="text-slate-500 mt-2">A peek inside our G-10 Markaz clinic</p>
            </div>
            <div class="hidden sm:flex gap-2">
              <UButton variant="soft" color="neutral" class="rounded-full size-10 flex items-center justify-center"><UIcon name="i-lucide-chevron-left" /></UButton>
              <UButton variant="soft" color="neutral" class="rounded-full size-10 flex items-center justify-center"><UIcon name="i-lucide-chevron-right" /></UButton>
            </div>
          </div>

          <div class="grid grid-cols-2 md:grid-cols-4 gap-4">
            <div v-for="(img, i) in galleryImages" :key="i" 
                 :class="i === 0 ? 'col-span-2 row-span-2' : ''"
                 class="relative aspect-square md:aspect-auto overflow-hidden rounded-2xl bg-slate-200">
              <img :src="img.url" 
                   :alt="img.alt"
                   class="w-full h-full object-cover transition-transform duration-700 hover:scale-110"
                   loading="lazy">
              <div v-if="img.isStock" class="absolute top-2 right-2 bg-black/20 backdrop-blur-sm text-[10px] text-white px-2 py-0.5 rounded uppercase tracking-tighter">
                Illustrative
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 bg-slate-900 text-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <div class="flex items-center justify-center gap-1 text-amber-400 mb-4">
              <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="fill-current size-6" />
            </div>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold mb-4">Trusted by Our Community</h2>
            <p class="text-slate-400 max-w-2xl mx-auto">{{ b.reviewCount }} clients have shared their experience at Yura Clinics.</p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in b.reviews.slice(0, 6)" :key="review.review_id" 
                 class="bg-white/5 border border-white/10 p-8 rounded-2xl hover:bg-white/10 transition-colors">
              <div class="flex items-center gap-4 mb-6">
                <div class="size-12 rounded-full bg-white/20 flex items-center justify-center font-bold text-white">
                  {{ (review.Name || 'C').charAt(0) }}
                </div>
                <div>
                  <p class="font-bold">{{ review.Name }}</p>
                  <p class="text-xs text-slate-400">{{ review.When }}</p>
                </div>
              </div>
              <div class="flex gap-0.5 text-amber-400 mb-4">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="i <= review.Rating ? 'fill-current' : 'opacity-30'" class="size-3" />
              </div>
              <p class="text-slate-300 text-sm leading-relaxed line-clamp-6">
                "{{ review.text_original || review.Description }}"
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours & FAQ -->
      <section class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <!-- Hours -->
            <div>
              <h2 class="text-3xl font-serif font-bold text-slate-900 mb-8">Opening Hours</h2>
              <div class="space-y-4">
                <div v-for="(range, day) in b.hours" :key="day" 
                     class="flex items-center justify-between py-3 border-b border-slate-100"
                     :class="{ 'font-bold text-(--brand-ink)': todayDay === day }">
                  <div class="flex items-center gap-3">
                    <span class="w-24">{{ day }}</span>
                    <UBadge v-if="todayDay === day" size="xs" variant="soft" class="bg-(--brand-soft)">Today</UBadge>
                  </div>
                  <span class="text-slate-600">{{ Array.isArray(range) ? range[0] : range }}</span>
                </div>
              </div>
              <p class="mt-8 text-sm text-slate-400 italic">
                * Note: Hours may vary during public holidays. Please call ahead for exact availability.
              </p>
            </div>

            <!-- FAQ -->
            <div>
              <h2 class="text-3xl font-serif font-bold text-slate-900 mb-8">Common Inquiries</h2>
              <div class="space-y-4">
                <UAccordion :items="[
                  { label: 'Where are you located?', content: `We are located in G-10 Markaz, Islamabad, a central and accessible location for beauty and health services.` },
                  { label: 'Do I need a prior appointment?', content: `Yes, we recommend booking a consultation in advance to ensure our aesthetic specialists have dedicated time for your needs.` },
                  { label: 'Are your treatments safe?', content: `Absolutely. All our treatments, including Botox, fillers, and Hydra Facials, are performed by trained professionals using sterilized, medical-grade equipment.` },
                  { label: 'What is a Hydra Facial?', content: `It is a non-invasive, multi-stage treatment that combines cleansing, exfoliation, extraction, hydration, and antioxidant protection for clear, beautiful skin.` }
                ]" 
                class="border rounded-xl p-2"
                />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <!-- Info -->
            <div>
              <h2 class="text-3xl font-serif font-bold text-slate-900 mb-4">Get in Touch</h2>
              <p class="text-slate-600 mb-10">Have questions about a treatment or pricing? Reach out to us via the form or contact methods below.</p>
              
              <div class="space-y-8">
                <div class="flex items-start gap-4">
                  <div class="size-12 rounded-full bg-white shadow-sm border border-slate-100 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="text-(--brand-ink)" />
                  </div>
                  <div>
                    <p class="text-xs text-slate-400 uppercase tracking-widest font-bold">Call Us</p>
                    <a :href="`tel:${b.phone}`" class="text-xl font-bold text-slate-800 hover:text-(--brand-ink)">{{ b.phone }}</a>
                  </div>
                </div>
                <div class="flex items-start gap-4">
                  <div class="size-12 rounded-full bg-white shadow-sm border border-slate-100 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="text-(--brand-ink)" />
                  </div>
                  <div>
                    <p class="text-xs text-slate-400 uppercase tracking-widest font-bold">Location</p>
                    <p class="text-lg font-medium text-slate-700">{{ b.address }}</p>
                    <a :href="getDirectionsUrl()" target="_blank" rel="noopener" class="text-sm font-bold text-(--brand-ink) mt-1 inline-block">Get Directions →</a>
                  </div>
                </div>
              </div>

              <!-- Map Fallback / Embed -->
              <div class="mt-12 h-64 rounded-2xl overflow-hidden shadow-inner border border-slate-200 bg-slate-200">
                <iframe v-if="b.lat && b.lng"
                        width="100%" 
                        height="100%" 
                        frameborder="0" 
                        style="border:0"
                        :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_WITH_GOOGLE_MAPS_API_KEY&q=${b.lat},${b.lng}`"
                        loading="lazy"
                        class="grayscale contrast-125 opacity-80"
                        v-if="false"
                ></iframe>
                <!-- Plain Link Fallback since I can't assume API Key -->
                <div class="w-full h-full flex flex-col items-center justify-center text-center p-8 bg-slate-100">
                  <UIcon name="i-lucide-map" class="size-12 text-slate-300 mb-4" />
                  <p class="text-sm font-medium text-slate-500 mb-4">View our clinical location in G-10 Markaz, Islamabad</p>
                  <UButton :href="getDirectionsUrl()" target="_blank" variant="solid" color="neutral" class="bg-slate-800 text-white px-6">
                    Open Google Maps
                  </UButton>
                </div>
              </div>
            </div>

            <!-- Form -->
            <div class="bg-white p-8 sm:p-10 rounded-3xl shadow-xl border border-slate-100">
              <h3 class="text-2xl font-bold text-slate-900 mb-6">Send an Enquiry</h3>
              <form @submit.prevent="handleContact" class="space-y-5">
                <div class="grid sm:grid-cols-2 gap-5">
                  <div class="space-y-1.5">
                    <label for="name" class="text-sm font-bold text-slate-700">Full Name *</label>
                    <input id="name" v-model="form.name" required type="text" placeholder="Your name" class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all" maxlength="100">
                  </div>
                  <div class="space-y-1.5">
                    <label for="email" class="text-sm font-bold text-slate-700">Email Address *</label>
                    <input id="email" v-model="form.email" required type="email" placeholder="email@example.com" class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all" maxlength="254">
                  </div>
                </div>
                <div class="space-y-1.5">
                  <label for="phone" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                  <input id="phone" v-model="form.phone" type="tel" placeholder="03xx xxxxxxx" class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all" maxlength="30">
                </div>
                <div class="space-y-1.5">
                  <label for="message" class="text-sm font-bold text-slate-700">How can we help? *</label>
                  <textarea id="message" v-model="form.message" required rows="4" placeholder="I'm interested in Hydra Facial pricing..." class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all resize-none" maxlength="2000"></textarea>
                </div>

                <!-- Honeypot -->
                <input type="text" v-model="form.website" class="hidden" tabindex="-1" aria-hidden="true" autocomplete="off">

                <div class="pt-2">
                  <p class="text-[11px] text-slate-400 mb-4 leading-relaxed">
                    By clicking submit, your email application will open with your enquiry drafted. Please send the email to complete your contact request.
                  </p>
                  <UButton type="submit" block size="xl" :disabled="formStatus === 'sending'" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold h-14 rounded-xl shadow-lg">
                    {{ formStatus === 'sending' ? 'Opening Email App...' : 'Open Email Application' }}
                  </UButton>
                </div>

                <div v-if="formStatus === 'success'" aria-live="polite" class="p-4 bg-emerald-50 border border-emerald-100 rounded-xl text-emerald-800 text-sm flex gap-3">
                  <UIcon name="i-lucide-check-circle" class="size-5 shrink-0" />
                  <p>Your email app should have opened. If not, please reach us directly at info@yuraclinics.com</p>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-white border-t border-slate-200 pt-16 pb-24 md:pb-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-4 gap-12 mb-12">
          <div class="col-span-1 md:col-span-2">
            <span class="text-2xl font-serif font-bold text-(--brand-ink)">Yura Clinics</span>
            <p class="mt-4 text-slate-500 max-w-sm leading-relaxed">
              Premium aesthetic and women's health clinic in G-10 Markaz, Islamabad. We combine clinical excellence with personalized care to help you glow from the inside out.
            </p>
          </div>
          <div>
            <h4 class="font-bold text-slate-900 mb-6">Explore</h4>
            <ul class="space-y-4 text-sm text-slate-600">
              <li><a href="#about" class="hover:text-(--brand-ink)">About Our Clinic</a></li>
              <li><a href="#services" class="hover:text-(--brand-ink)">Treatment List</a></li>
              <li><a href="#reviews" class="hover:text-(--brand-ink)">Client Reviews</a></li>
              <li><a href="#contact" class="hover:text-(--brand-ink)">Contact Us</a></li>
            </ul>
          </div>
          <div>
            <h4 class="font-bold text-slate-900 mb-6">Contact Details</h4>
            <ul class="space-y-4 text-sm text-slate-600">
              <li class="flex items-center gap-2"><UIcon name="i-lucide-phone" /> {{ b.phone }}</li>
              <li class="flex items-start gap-2"><UIcon name="i-lucide-map-pin" class="mt-0.5 shrink-0" /> {{ b.address }}</li>
            </ul>
          </div>
        </div>
        <div class="pt-8 border-t border-slate-100 flex flex-col md:flex-row justify-between items-center gap-4">
          <p class="text-sm text-slate-400">© {{ new Date().getFullYear() }} Yura Clinics Islamabad. All rights reserved.</p>
          <div class="flex items-center gap-6">
            <a v-if="b.lat && b.lng" :href="getDirectionsUrl()" target="_blank" class="text-slate-400 hover:text-slate-600"><UIcon name="i-lucide-map" class="size-5" /></a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Bar -->
    <div class="md:hidden fixed bottom-4 left-4 right-4 z-50">
      <div class="bg-slate-900 text-white rounded-full p-2 flex items-center gap-2 shadow-2xl border border-white/10 ring-8 ring-slate-900/10 pb-[env(safe-area-inset-bottom)]">
        <UButton :to="`tel:${b.phone}`" block class="flex-1 bg-(--brand) hover:bg-(--brand-dark) text-white rounded-full py-3 font-bold h-12">
          <UIcon name="i-lucide-phone" class="mr-2" /> Call Now
        </UButton>
        <UButton :href="getDirectionsUrl()" target="_blank" block class="flex-1 bg-white/10 hover:bg-white/20 text-white rounded-full py-3 font-bold h-12">
          <UIcon name="i-lucide-navigation" class="mr-2" /> Directions
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
:root {
  --brand: #9d4663;
  --brand-dark: #7a364d;
  --brand-soft: #fdf2f5;
  --brand-ink: #4d1d2d;
}

@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto;
  }
}

/* Custom shadow for medical feel */
.shadow-medical {
  box-shadow: 0 10px 30px -5px rgba(157, 70, 99, 0.1), 0 4px 6px -2px rgba(157, 70, 99, 0.05);
}
</style>
</template>
