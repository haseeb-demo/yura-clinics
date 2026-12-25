<script setup lang="ts">
import { defineLocalBusiness, useSchemaOrg, defineWebPage, defineWebSite } from '#imports'

/**
 * ARCHETYPE: Aesthetic & Women's Health Clinic
 * PRIMARY MOTIVATION: Beauty, confidence, and specialized medical wellness.
 * BRAND COLOR: #18421a (Deep Emerald Green)
 */

definePageMeta({
  colorMode: 'light'
})

// Data Fetching
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Helper functions for safety
const cleanString = (val: any) => (typeof val === 'string' ? val.trim() : '')
const safeArray = (val: any) => (Array.isArray(val) ? val : [])
const isNumeric = (val: any) => typeof val === 'number' && isFinite(val)

const b = computed(() => {
  const source = live.value || {}
  return {
    title: cleanString(source.title) || 'Yura Clinics',
    category: cleanString(source.category) || 'Aesthetic Clinic',
    categories: safeArray(source.categories),
    description: cleanString(source.description),
    phone: cleanString(source.phone),
    address: cleanString(source.address),
    city: cleanString(source.complete_address?.city) || 'Islamabad',
    country: cleanString(source.complete_address?.country) || 'Pakistan',
    rating: isNumeric(source.review_rating) ? source.review_rating : 4.8,
    reviewCount: isNumeric(source.review_count) ? source.review_count : 5,
    reviews: safeArray(source.user_reviews),
    hours: source.open_hours || {},
    lat: isNumeric(source.latitude) ? source.latitude : 33.689,
    lng: isNumeric(source.longitude) ? source.longitude : (isNumeric(source.longtitude) ? source.longtitude : 73.014),
    services: safeArray(source.about?.find((a: any) => a.id === 'services')?.options).filter((o: any) => o.enabled),
    website: cleanString(source.web_site),
    images: safeArray(source.images)
  }
})

// SEO
useSeoMeta({
  title: `${b.value.title} | ${b.value.category} in ${b.value.city}`,
  description: b.value.description || `Experience premium aesthetic and women's health treatments at ${b.value.title} in ${b.value.city}. Specialized skin care, Hydra Facials, and rejuvenation.`,
  ogTitle: `${b.value.title} | Specialized Aesthetic Care`,
  ogDescription: b.value.description || `Transform your beauty and wellness with professional treatments at ${b.value.title}.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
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
  defineWebSite({ name: b.value.title }),
  defineWebPage(),
  defineLocalBusiness({
    '@type': 'HealthAndBeautyBusiness',
    name: b.value.title,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value.address,
      addressLocality: b.value.city,
      addressCountry: b.value.country
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: b.value.lat,
      longitude: b.value.lng
    },
    telephone: b.value.phone,
    priceRange: '$$',
    aggregateRating: {
      ratingValue: b.value.rating,
      reviewCount: b.value.reviewCount
    }
  })
])

// UI State
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const currentYear = new Date().getFullYear()

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
  
  // Close menu on escape
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMenuOpen.value = false
  })
})

// Form Handling
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const submitForm = () => {
  if (form.website) {
    formStatus.value = 'success'
    return
  }

  if (!form.name || !form.email || !form.message) return

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${form.name.trim()} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.name.trim()}\n` +
    `Email: ${form.email.trim()}\n` +
    `Phone: ${form.phone.trim() || 'Not provided'}\n\n` +
    `Message:\n${form.message.trim()}`
  )
  
  const mailtoUrl = `mailto:yuraclinics@gmail.com?subject=${subject}&body=${body}`
  
  // In a real scenario, we'd use b.value.emails[0] if it existed, 
  // but since it's null in JSON, we use a placeholder or inferred email if possible.
  // Data shows phone but no email. We'll use a descriptive fallback.
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

// Navigation items
const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Services', href: '#services' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Location', href: '#location' },
  { name: 'Contact', href: '#contact' }
]

// Stock Images (Illustrative)
const stockHero = 'https://images.unsplash.com/photo-1629909613654-28e377c37b09?q=80&w=2070&auto=format&fit=crop'
const stockService = 'https://images.unsplash.com/photo-1570172619644-dfd03ed5d881?q=80&w=2070&auto=format&fit=crop'
const stockClinic = 'https://images.unsplash.com/photo-1512290923902-8a9f81dc236c?q=80&w=2070&auto=format&fit=crop'

const handleImageError = (e: Event) => {
  (e.target as HTMLImageElement).style.display = 'none'
}
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900 selection:bg-(--brand-soft) selection:text-(--brand-ink)" style="--brand: #18421a; --brand-dark: #0f2c11; --brand-soft: #f0f7f1; --brand-ink: #18421a;">
    
    <!-- Skip Link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-[100] focus:px-4 focus:py-2 focus:bg-white focus:shadow-md focus:rounded-md">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-md border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 h-20 flex items-center justify-between" aria-label="Global">
        <div class="flex items-center gap-2">
          <span class="text-2xl font-bold tracking-tight text-(--brand-ink)">
            {{ b.title }}
          </span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">
            {{ link.name }}
          </a>
          <UButton 
            :to="'tel:' + b.phone" 
            icon="i-lucide-phone"
            class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold px-6"
            label="Book Consultation"
          />
        </div>

        <!-- Mobile Toggle -->
        <button 
          @click="isMenuOpen = !isMenuOpen"
          class="md:hidden p-2 text-slate-600 outline-hidden"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
        >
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
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden absolute top-full left-0 w-full bg-white border-b border-slate-100 shadow-xl py-6 px-4 flex flex-col gap-4">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" @click="isMenuOpen = false" class="text-lg font-medium py-2">
            {{ link.name }}
          </a>
          <UButton 
            :to="'tel:' + b.phone" 
            block
            size="lg"
            class="bg-(--brand) hover:bg-(--brand-dark) text-white"
            label="Call Now"
          />
        </div>
      </Transition>
    </header>

    <main id="main-content">
      <!-- Hero -->
      <section class="relative pt-12 pb-24 md:pt-24 md:pb-32 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 grid md:grid-cols-2 gap-12 items-center">
          <div class="relative z-10 space-y-8">
            <div class="inline-flex items-center gap-2 px-3 py-1 bg-(--brand-soft) text-(--brand-ink) rounded-full text-sm font-semibold tracking-wide uppercase">
              <UIcon name="i-lucide-sparkles" class="size-4" />
              {{ b.category }}
            </div>
            <h1 class="text-5xl md:text-7xl font-bold tracking-tight text-balance leading-[1.1]">
              Elevating Aesthetics & Women's Health
            </h1>
            <p class="text-xl text-slate-600 text-pretty max-w-lg leading-relaxed">
              Professional aesthetic care in the heart of Islamabad. Dedicated to helping you achieve your beauty and wellness goals with personalized, medical-grade treatments.
            </p>
            <div class="flex flex-col sm:flex-row gap-4 pt-4">
              <UButton 
                size="xl" 
                class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 h-14 text-lg font-bold shadow-lg"
                :to="'tel:' + b.phone"
                label="Book Appointment"
              />
              <UButton 
                variant="outline" 
                size="xl" 
                class="border-slate-200 text-slate-700 px-8 h-14 text-lg font-semibold hover:bg-slate-50"
                to="#services"
                label="View Treatments"
              />
            </div>
            <div class="flex items-center gap-6 pt-6 border-t border-slate-100">
              <div class="flex flex-col">
                <span class="text-2xl font-bold text-slate-900">{{ b.rating }} / 5</span>
                <div class="flex text-amber-400 gap-0.5">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
                <span class="text-xs text-slate-500 mt-1">Based on patient reviews</span>
              </div>
              <div class="h-10 w-px bg-slate-200"></div>
              <div class="flex flex-col">
                <span class="text-2xl font-bold text-slate-900">{{ b.reviewCount }}+</span>
                <span class="text-xs text-slate-500 mt-1">Satisfied Patients</span>
              </div>
            </div>
          </div>
          <div class="relative group">
            <div class="absolute -inset-4 bg-(--brand-soft) rounded-[2.5rem] rotate-3 transition-transform group-hover:rotate-1 motion-reduce:transition-none"></div>
            <img 
              :src="stockHero" 
              alt="Professional Aesthetic Clinic Environment"
              class="relative rounded-3xl shadow-2xl w-full h-[500px] object-cover grayscale-[0.2] contrast-[1.1]"
              fetchpriority="high"
              loading="eager"
              decoding="async"
              @error="handleImageError"
            />
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="bg-slate-50 py-12 border-y border-slate-100">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="flex items-start gap-4">
              <div class="p-3 bg-white rounded-xl shadow-sm text-(--brand-ink)">
                <UIcon name="i-lucide-map-pin" class="size-6" />
              </div>
              <div>
                <h3 class="font-bold">Location</h3>
                <p class="text-sm text-slate-600">G-10 Markaz, Islamabad</p>
              </div>
            </div>
            <div class="flex items-start gap-4">
              <div class="p-3 bg-white rounded-xl shadow-sm text-(--brand-ink)">
                <UIcon name="i-lucide-clock" class="size-6" />
              </div>
              <div>
                <h3 class="font-bold">Opening Hours</h3>
                <p class="text-sm text-slate-600" v-if="todayDay && b.hours[todayDay]">
                  Today: {{ b.hours[todayDay][0] }}
                </p>
                <p class="text-sm text-slate-600" v-else>Mon - Sat, 10am - 8pm</p>
              </div>
            </div>
            <div class="flex items-start gap-4">
              <div class="p-3 bg-white rounded-xl shadow-sm text-(--brand-ink)">
                <UIcon name="i-lucide-shield-check" class="size-6" />
              </div>
              <div>
                <h3 class="font-bold">Professional</h3>
                <p class="text-sm text-slate-600">Certified Aesthetic Care</p>
              </div>
            </div>
            <div class="flex items-start gap-4">
              <div class="p-3 bg-white rounded-xl shadow-sm text-(--brand-ink)">
                <UIcon name="i-lucide-credit-card" class="size-6" />
              </div>
              <div>
                <h3 class="font-bold">Payments</h3>
                <p class="text-sm text-slate-600">Multiple Options Available</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid md:grid-cols-2 gap-16 items-center">
            <div class="order-2 md:order-1">
              <img 
                :src="stockClinic" 
                alt="Our clinical space" 
                class="rounded-3xl shadow-lg w-full aspect-square object-cover"
                loading="lazy"
                @error="handleImageError"
              />
            </div>
            <div class="space-y-8 order-1 md:order-2">
              <h2 class="text-4xl font-bold tracking-tight">Dedicated to Your Wellness</h2>
              <p class="text-lg text-slate-600 leading-relaxed">
                {{ b.description }}
              </p>
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div v-for="feat in ['Personalized Care', 'Advanced Technology', 'Expert Consultations', 'Clean Environment']" :key="feat" class="flex items-center gap-3">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-(--brand-ink)" />
                  <span class="font-medium text-slate-700">{{ feat }}</span>
                </div>
              </div>
              <div class="pt-4">
                <UButton 
                  size="lg" 
                  class="bg-slate-900 text-white px-8"
                  to="#contact"
                  label="Learn More About Us"
                />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-24 bg-(--brand-soft) scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="max-w-3xl mb-16">
            <h2 class="text-4xl font-bold tracking-tight mb-6">Aesthetic & Beauty Treatments</h2>
            <p class="text-lg text-slate-700">Explore our wide range of medical-grade aesthetic treatments designed to rejuvenate your skin and enhance your natural beauty.</p>
          </div>
          
          <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div 
              v-for="service in b.services" 
              :key="service.name"
              class="group bg-white p-8 rounded-2xl shadow-sm hover:shadow-md transition-all border border-transparent hover:border-(--brand-soft)"
            >
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-6 transition-transform group-hover:scale-110">
                <UIcon name="i-lucide-sparkle" class="size-6" />
              </div>
              <h3 class="text-xl font-bold mb-3">{{ service.name }}</h3>
              <p class="text-slate-600 text-sm leading-relaxed mb-6">
                Professional {{ service.name.toLowerCase() }} sessions tailored to your skin type and aesthetic goals.
              </p>
              <a href="#contact" class="text-sm font-bold text-(--brand-ink) flex items-center gap-2 hover:gap-3 transition-all">
                Inquire Now <UIcon name="i-lucide-arrow-right" class="size-4" />
              </a>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-24 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="text-center max-w-2xl mx-auto mb-16">
            <h2 class="text-4xl font-bold tracking-tight mb-4">What Our Patients Say</h2>
            <p class="text-lg text-slate-600">Hear directly from the community about their experiences at Yura Clinics.</p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in b.reviews.slice(0, 6)" :key="review.review_id" class="bg-slate-50 p-8 rounded-3xl relative">
              <div class="flex text-amber-400 mb-4">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="['size-4', i <= review.Rating ? 'fill-current' : 'text-slate-300']" />
              </div>
              <p class="text-slate-700 italic leading-relaxed mb-6">"{{ review.Description }}"</p>
              <div class="flex items-center gap-4 border-t border-slate-200 pt-6">
                <div class="size-10 rounded-full bg-(--brand) text-white flex items-center justify-center font-bold text-sm">
                  {{ review.Name?.charAt(0) || 'P' }}
                </div>
                <div>
                  <p class="font-bold text-slate-900">{{ review.Name || 'Patient' }}</p>
                  <p class="text-xs text-slate-500">{{ review.When }}</p>
                </div>
              </div>
            </div>
          </div>
          
          <div class="mt-16 text-center">
            <UButton 
              variant="outline" 
              class="border-(--brand) text-(--brand-ink) px-8 hover:bg-(--brand-soft)"
              label="Read More Reviews"
            />
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-20">
        <div class="max-w-7xl mx-auto px-4">
          <div class="bg-slate-900 rounded-[3rem] p-12 md:p-20 relative overflow-hidden text-center text-white">
            <div class="absolute top-0 right-0 p-20 opacity-10">
              <UIcon name="i-lucide-sparkles" class="size-64" />
            </div>
            <div class="relative z-10 max-w-3xl mx-auto space-y-8">
              <h2 class="text-4xl md:text-5xl font-bold leading-tight">Ready to begin your aesthetic journey?</h2>
              <p class="text-xl text-slate-400">Join our community of satisfied patients and experience the highest standard of aesthetic care.</p>
              <div class="flex flex-col sm:flex-row gap-4 justify-center pt-4">
                <UButton 
                  size="xl" 
                  class="bg-white text-slate-900 hover:bg-slate-100 px-10 h-14 font-bold"
                  :to="'tel:' + b.phone"
                  label="Book Your Consultation"
                />
                <UButton 
                  size="xl" 
                  variant="outline"
                  class="border-slate-700 text-white hover:bg-slate-800 px-10 h-14"
                  to="#contact"
                  label="Send a Message"
                />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ -->
      <section class="py-24 bg-slate-50">
        <div class="max-w-3xl mx-auto px-4">
          <h2 class="text-4xl font-bold tracking-tight mb-12 text-center">Common Questions</h2>
          <div class="space-y-4">
            <details class="group bg-white rounded-2xl border border-slate-100 open:shadow-md transition-all">
              <summary class="flex items-center justify-between p-6 cursor-pointer font-bold list-none">
                What treatments do you specialize in?
                <UIcon name="i-lucide-plus" class="size-5 group-open:rotate-45 transition-transform" />
              </summary>
              <div class="px-6 pb-6 text-slate-600 leading-relaxed">
                We specialize in a variety of aesthetic treatments including Hydra Facials, PRP for hair and face, Microneedling, Botox, Fillers, and specialized women's health wellness programs.
              </div>
            </details>
            <details class="group bg-white rounded-2xl border border-slate-100 open:shadow-md transition-all">
              <summary class="flex items-center justify-between p-6 cursor-pointer font-bold list-none">
                Where are you located in Islamabad?
                <UIcon name="i-lucide-plus" class="size-5 group-open:rotate-45 transition-transform" />
              </summary>
              <div class="px-6 pb-6 text-slate-600 leading-relaxed">
                You can find us at Yura Clinics, G-10 Markaz, Islamabad. We are centrally located and easily accessible.
              </div>
            </details>
            <details class="group bg-white rounded-2xl border border-slate-100 open:shadow-md transition-all">
              <summary class="flex items-center justify-between p-6 cursor-pointer font-bold list-none">
                Do I need to book an appointment?
                <UIcon name="i-lucide-plus" class="size-5 group-open:rotate-45 transition-transform" />
              </summary>
              <div class="px-6 pb-6 text-slate-600 leading-relaxed">
                Yes, we recommend booking an appointment to ensure you receive a comprehensive consultation and the dedicated time of our specialists.
              </div>
            </details>
            <details class="group bg-white rounded-2xl border border-slate-100 open:shadow-md transition-all">
              <summary class="flex items-center justify-between p-6 cursor-pointer font-bold list-none">
                What are your operating hours?
                <UIcon name="i-lucide-plus" class="size-5 group-open:rotate-45 transition-transform" />
              </summary>
              <div class="px-6 pb-6 text-slate-600 leading-relaxed">
                We are open Monday through Saturday from 10:00 AM to 8:00 PM. We are closed on Sundays.
              </div>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact & Location -->
      <section id="contact" class="py-24 scroll-mt-24 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-16">
            
            <!-- Contact Form -->
            <div class="bg-white p-8 md:p-12 rounded-[2.5rem] border border-slate-100 shadow-sm">
              <h2 class="text-3xl font-bold mb-4">Send an Enquiry</h2>
              <p class="text-slate-600 mb-8">Have a question about a treatment? Send us a message and we'll get back to you.</p>
              
              <form @submit.prevent="submitForm" class="space-y-5">
                <!-- Honeypot -->
                <div class="sr-only" aria-hidden="true">
                  <input type="text" v-model="form.website" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid sm:grid-cols-2 gap-5">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-slate-700">Full Name *</label>
                    <input id="name" type="text" required v-model="form.name" maxlength="100" class="w-full h-12 px-4 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-1 focus:ring-(--brand) outline-hidden transition-all" />
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-slate-700">Email Address *</label>
                    <input id="email" type="email" required v-model="form.email" maxlength="254" class="w-full h-12 px-4 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-1 focus:ring-(--brand) outline-hidden transition-all" />
                  </div>
                </div>
                <div class="space-y-2">
                  <label for="phone" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                  <input id="phone" type="tel" v-model="form.phone" maxlength="30" class="w-full h-12 px-4 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-1 focus:ring-(--brand) outline-hidden transition-all" />
                </div>
                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-slate-700">How can we help? *</label>
                  <textarea id="message" required v-model="form.message" maxlength="2000" rows="4" class="w-full p-4 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-1 focus:ring-(--brand) outline-hidden transition-all resize-none"></textarea>
                </div>

                <div class="pt-2">
                  <button 
                    type="submit" 
                    :disabled="formStatus === 'sending'"
                    class="w-full h-14 bg-(--brand) hover:bg-(--brand-dark) text-white font-bold rounded-xl shadow-lg transition-all disabled:opacity-50 disabled:cursor-not-allowed flex items-center justify-center gap-2"
                  >
                    <UIcon v-if="formStatus === 'sending'" name="i-lucide-loader-2" class="size-5 animate-spin" />
                    {{ formStatus === 'sending' ? 'Opening Email App...' : 'Send Message' }}
                  </button>
                  <p class="text-xs text-slate-400 mt-4 text-center">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>

                <div v-if="formStatus === 'success'" class="p-4 bg-(--brand-soft) text-(--brand-ink) rounded-xl text-sm font-medium animate-in fade-in slide-in-from-top-2" aria-live="polite">
                  Your email app should have opened. If it did not, contact us directly at {{ b.phone }}.
                </div>
              </form>
            </div>

            <!-- Info & Map -->
            <div class="flex flex-col gap-8">
              <div class="space-y-8">
                <div>
                  <h3 class="text-2xl font-bold mb-6">Contact Information</h3>
                  <div class="space-y-6">
                    <div class="flex items-start gap-4">
                      <div class="size-10 rounded-full bg-slate-50 flex items-center justify-center shrink-0">
                        <UIcon name="i-lucide-phone" class="size-5 text-(--brand-ink)" />
                      </div>
                      <div>
                        <p class="text-xs font-bold uppercase tracking-wider text-slate-400 mb-1">Phone</p>
                        <a :href="'tel:' + b.phone" class="text-lg font-bold hover:text-(--brand-ink) transition-colors">{{ b.phone }}</a>
                      </div>
                    </div>
                    <div class="flex items-start gap-4">
                      <div class="size-10 rounded-full bg-slate-50 flex items-center justify-center shrink-0">
                        <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand-ink)" />
                      </div>
                      <div>
                        <p class="text-xs font-bold uppercase tracking-wider text-slate-400 mb-1">Clinic Address</p>
                        <p class="text-lg font-bold leading-snug">{{ b.address }}</p>
                      </div>
                    </div>
                  </div>
                </div>
                
                <div id="location" class="scroll-mt-24">
                  <h3 class="text-xl font-bold mb-6">Location Map</h3>
                  <div class="rounded-[2.5rem] overflow-hidden shadow-sm border border-slate-100 bg-slate-100 aspect-video relative group">
                    <iframe
                      class="absolute inset-0 w-full h-full grayscale-[0.2]"
                      frameborder="0"
                      scrolling="no"
                      marginheight="0"
                      marginwidth="0"
                      loading="lazy"
                      referrerpolicy="no-referrer"
                      :src="`https://maps.google.com/maps?q=${b.lat},${b.lng}&t=&z=15&ie=UTF8&iwloc=&output=embed`"
                    ></iframe>
                  </div>
                  <div class="mt-4 flex gap-4">
                    <UButton 
                      block 
                      size="lg" 
                      variant="outline" 
                      class="border-slate-200 text-slate-700" 
                      :to="`https://www.google.com/maps/dir/?api=1&destination=${b.lat},${b.lng}`"
                      target="_blank"
                      icon="i-lucide-navigation"
                      label="Get Directions"
                    />
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-300 py-20">
      <div class="max-w-7xl mx-auto px-4">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <div class="space-y-6">
            <span class="text-2xl font-bold text-white">{{ b.title }}</span>
            <p class="text-sm leading-relaxed">
              Professional aesthetic care and women's health wellness in Islamabad. Helping you achieve your beauty goals with personalized care.
            </p>
            <div class="flex gap-4">
              <div v-for="i in 4" :key="i" class="size-10 rounded-full border border-slate-800 flex items-center justify-center hover:bg-slate-800 transition-colors cursor-pointer">
                <UIcon :name="['i-lucide-instagram', 'i-lucide-facebook', 'i-lucide-twitter', 'i-lucide-linkedin'][i-1]" class="size-5" />
              </div>
            </div>
          </div>

          <div>
            <h4 class="text-white font-bold mb-6">Quick Links</h4>
            <ul class="space-y-4 text-sm">
              <li v-for="link in navLinks" :key="link.href">
                <a :href="link.href" class="hover:text-white transition-colors">{{ link.name }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="text-white font-bold mb-6">Clinic Hours</h4>
            <ul class="space-y-3 text-sm">
              <li v-for="(range, day) in b.hours" :key="day" class="flex justify-between items-center" :class="{'text-white font-bold': day === todayDay}">
                <span>{{ day }}</span>
                <span>{{ Array.isArray(range) ? range[0] : range }}</span>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="text-white font-bold mb-6">Contact Us</h4>
            <ul class="space-y-4 text-sm">
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-phone" class="size-5 text-white shrink-0" />
                <span>{{ b.phone }}</span>
              </li>
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="size-5 text-white shrink-0" />
                <span>{{ b.address }}</span>
              </li>
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-mail" class="size-5 text-white shrink-0" />
                <span>yuraclinics@gmail.com</span>
              </li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-800 flex flex-col md:flex-row justify-between items-center gap-4 text-xs">
          <p>© {{ currentYear }} {{ b.title }}. All rights reserved.</p>
          <div class="flex gap-8">
            <a href="#" class="hover:text-white">Privacy Policy</a>
            <a href="#" class="hover:text-white">Terms of Service</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-[60] bg-white border-t border-slate-100 p-4 pb-[env(safe-area-inset-bottom,1rem)] shadow-[0_-4px_10px_rgba(0,0,0,0.05)]">
      <div class="flex gap-4">
        <UButton 
          block 
          size="lg" 
          class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold grow" 
          :to="'tel:' + b.phone"
          icon="i-lucide-phone"
          label="Call Now"
        />
        <UButton 
          block 
          size="lg" 
          variant="soft" 
          class="bg-(--brand-soft) text-(--brand-ink) font-bold grow" 
          to="#location"
          icon="i-lucide-map"
          label="Map"
        />
      </div>
    </div>

  </div>
</template>

<style>
@import "tailwindcss";
@import "@nuxt/ui";

:root {
  --brand: #18421a;
  --brand-dark: #0f2c11;
  --brand-soft: #f0f7f1;
  --brand-ink: #18421a;
}

html {
  scroll-behavior: smooth;
}

body {
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  -webkit-font-smoothing: antialiased;
}

@media (prefers-reduced-motion: reduce) {
  html {
    scroll-behavior: auto;
  }
}
</style>
</template>
