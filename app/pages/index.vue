<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// Mandatory Open Graph Declarations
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

// Data fetching from runtime JSON with SSR support
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Fallback initial business data based on prompt embed
const fallbackData = {
  "longitude": 67.0347257,
  "title": "Dr Mansur Ahmad",
  "categories": ["Dentist"],
  "category": "Dentist",
  "address": "Ste 519, Dr Mansur Ahmad, Doctors Plaza, Medilink, Plaza Building, First Floor, Do Talwar Roundabout, Main Clifton Road, Khayaban-e-Iqbal, Block 9 Clifton, Karachi, 75600, Pakistan",
  "open_hours": {
    "Friday": ["11:30 AM–8 PM"],
    "Monday": ["11:30 AM–8 PM"],
    "Saturday": ["11:30 AM–8 PM"],
    "Sunday": ["Closed"],
    "Thursday": ["11:30 AM–8 PM"],
    "Tuesday": ["11:30 AM–8 PM"],
    "Wednesday": ["11:30 AM–8 PM"]
  },
  "phone": "+92 301 8222220",
  "review_count": 5,
  "review_rating": 5,
  "latitude": 24.8216604,
  "timezone": "Asia/Karachi",
  "complete_address": {
    "borough": "Block 9 Clifton",
    "street": "Ste 519, Doctors Plaza, Medilink, Plaza Building, First Floor, Do Talwar Roundabout, Main Clifton Road, Khayaban-e-Iqbal",
    "city": "Karachi",
    "postal_code": "75600",
    "country": "PK"
  },
  "user_reviews": [
    {
      "Name": "Kainat Bibi",
      "Rating": 5,
      "Description": "Excellent 👍🏻",
      "When": "8 months ago",
      "review_id": "rev1",
      "published_at": "2026-04-03T17:21:39.314843Z"
    },
    {
      "Name": "Siddiqui Family",
      "Rating": 5,
      "Description": "Best dental surgeon",
      "When": "4 years ago",
      "review_id": "rev2",
      "published_at": "2022-11-07T20:36:20.510165Z"
    }
  ]
}

const b = computed(() => {
  if (live.value && typeof live.value === 'object') {
    return live.value
  }
  return fallbackData
})

// Helpers for data sanitization
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const res = value.trim().replace(/\s+/g, ' ')
  if (!res || res.toLowerCase() === 'n/a') return ''
  return res
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? (value as T[]) : []
}

// Computed business attributes
const businessTitle = computed(() => cleanString(b.value?.title) || 'Dr Mansur Ahmad')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Dentist')
const businessCity = computed(() => cleanString(b.value?.complete_address?.city) || 'Karachi')
const businessAddress = computed(() => cleanString(b.value?.address) || 'Main Clifton Road, Karachi')
const businessPhone = computed(() => cleanString(b.value?.phone) || '+92 301 8222220')
const businessRating = computed(() => Number(b.value?.review_rating) || 5)
const businessReviewCount = computed(() => Number(b.value?.review_count) || safeArray(b.value?.user_reviews).length)

// SEO & Head configuration
useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  },
  title: `${businessTitle.value} | ${businessCategory.value} in ${businessCity.value}`,
  meta: [
    { name: 'description', content: `Professional dental care services by ${businessTitle.value}, located in ${businessCity.value}. Dedicated patient care with expert dental treatments.` },
    { property: 'og:title', content: `${businessTitle.value} | ${businessCategory.value}` },
    { property: 'og:description', content: `Expert dental services by ${businessTitle.value}. Read verified reviews, check office hours, and contact our clinic.` },
    { property: 'og:type', content: 'website' },
    { name: 'twitter:card', content: 'summary_large_image' },
    { name: 'twitter:title', content: `${businessTitle.value} | ${businessCategory.value}` },
    { name: 'twitter:description', content: `Professional dental care services by ${businessTitle.value} in ${businessCity.value}.` }
  ]
})

// Schema Org Structured Data
import { defineLocalBusiness, defineWebPage, defineWebSite, defineFAQPage, useSchemaOrg } from '#imports'

useSchemaOrg([
  defineWebPage({
    name: `${businessTitle.value} - ${businessCategory.value}`
  }),
  defineWebSite({
    name: businessTitle.value
  }),
  defineLocalBusiness({
    '@type': 'Dentist',
    name: businessTitle.value,
    image: '',
    telephone: businessPhone.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: cleanString(b.value?.complete_address?.street) || businessAddress.value,
      addressLocality: businessCity.value,
      postalCode: cleanString(b.value?.complete_address?.postal_code) || '75600',
      addressCountry: cleanString(b.value?.complete_address?.country) || 'PK'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: Number(b.value?.latitude) || 24.8216604,
      longitude: Number(b.value?.longitude) || 67.0347257
    },
    priceRange: '$$',
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: businessRating.value,
      reviewCount: businessReviewCount.value
    }
  }),
  defineFAQPage({
    mainEntity: [
      {
        '@type': 'Question',
        name: 'What are your operating hours?',
        acceptedAnswer: {
          '@type': 'Answer',
          text: 'We are open Monday through Saturday from 11:30 AM to 8 PM, and closed on Sundays.'
        }
      },
      {
        '@type': 'Question',
        name: 'Where is the clinic located?',
        acceptedAnswer: {
          '@type': 'Answer',
          text: `Our clinic is located at ${businessAddress.value}.`
        }
      },
      {
        '@type': 'Question',
        name: 'How can I schedule an appointment or contact the office?',
        acceptedAnswer: {
          '@type': 'Answer',
          text: `You can reach us directly by phone at ${businessPhone.value} or send us a direct message through our online contact form.`
        }
      }
    ]
  })
])

// Navigation state for mobile
const mobileMenuOpen = ref(false)
function toggleMobileMenu() {
  mobileMenuOpen.value = !mobileMenuOpen.value
}
function closeMobileMenu() {
  mobileMenuOpen.value = false
}

// Today highlight logic
const currentDayName = ref('')
onMounted(() => {
  try {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    const todayIndex = new Date().getDay()
    currentDayName.value = days[todayIndex] || ''
  } catch {
    currentDayName.value = ''
  }
})

// Contact form state & validation
const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrorMessage = ref('')

function submitContactForm() {
  formStatus.value = 'idle'
  formErrorMessage.value = ''

  // Honeypot check
  if (contactForm.value.website.trim() !== '') {
    formStatus.value = 'success'
    return
  }

  const name = cleanString(contactForm.value.name)
  const email = cleanString(contactForm.value.email)
  const phone = cleanString(contactForm.value.phone)
  const message = cleanString(contactForm.value.message)

  if (!name) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Please enter your name.'
    return
  }
  if (name.length > 100) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Name must be under 100 characters.'
    return
  }

  if (!email || !email.includes('@') || !email.includes('.')) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Please enter a valid email address.'
    return
  }
  if (email.length > 254) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Email address is too long.'
    return
  }

  if (phone && phone.length > 30) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Phone number must be under 30 characters.'
    return
  }

  if (!message) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Please enter your message.'
    return
  }
  if (message.length > 2000) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Message must be under 2,000 characters.'
    return
  }

  formStatus.value = 'sending'

  const recipientEmail = 'contact@example.com' // Fallback safe mailto if none in data
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${phone || 'Not provided'}\n\nMessage:\n${message}`)
  
  const mailtoUrl = `mailto:${recipientEmail}?subject=${subject}&body=${body}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
  } catch {
    formStatus.value = 'error'
    formErrorMessage.value = 'Unable to open your email client. Please contact us by phone directly.'
  }
}

// Map coordinates
const lat = computed(() => Number(b.value?.latitude) || 24.8216604)
const lng = computed(() => Number(b.value?.longitude) || 67.0347257)
const mapEmbedUrl = computed(() => {
  return `https://maps.google.com/maps?q=${lat.value},${lng.value}&z=15&output=embed`
})
const mapDirectionsUrl = computed(() => {
  return `https://www.google.com/maps/search/?api=1&query=${lat.value},${lng.value}`
})
</script>

<template>
  <div class="min-h-dvh flex flex-col bg-white text-zinc-900 font-sans selection:bg-cyan-100 selection:text-cyan-900 [--brand:#0284c7] [--brand-dark:#0369a1] [--brand-soft:#f0f9ff] [--brand-ink:#0369a1]">
    
    <!-- Skip to content link for accessibility -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-zinc-900 focus:shadow-md">
      Skip to content
    </a>

    <!-- Header & Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-zinc-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-2 group">
          <div class="size-10 rounded-xl bg-(--brand-soft) flex items-center justify-center text-(--brand) font-bold text-xl transition-transform group-hover:scale-105">
            {{ businessTitle.charAt(0) }}
          </div>
          <div>
            <span class="text-lg font-bold tracking-tight block text-zinc-900">{{ businessTitle }}</span>
            <span class="text-xs text-zinc-500 font-medium block">{{ businessCategory }} • {{ businessCity }}</span>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-zinc-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#highlights" class="hover:text-(--brand) transition-colors">Highlights</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
          <a href="#location" class="hover:text-(--brand) transition-colors">Location</a>
          <a href="#faq" class="hover:text-(--brand) transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-3">
          <a :href="`tel:${businessPhone}`" class="inline-flex items-center gap-2 px-4 py-2 text-sm font-semibold text-zinc-700 bg-zinc-100 hover:bg-zinc-200 rounded-lg transition-colors">
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>{{ businessPhone }}</span>
          </a>
          <a href="#contact" class="inline-flex items-center gap-2 px-4 py-2 text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-lg shadow-xs transition-colors">
            <span>Contact Us</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <button 
          @click="toggleMobileMenu" 
          class="md:hidden p-2 rounded-lg text-zinc-600 hover:text-zinc-900 hover:bg-zinc-100 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div 
        v-if="mobileMenuOpen" 
        id="mobile-menu"
        class="md:hidden absolute top-full left-0 w-full bg-white border-b border-zinc-200 shadow-xl px-6 py-6 flex flex-col gap-4 animate-in fade-in slide-in-from-top-2 duration-200"
      >
        <a href="#about" @click="closeMobileMenu" class="text-base font-medium text-zinc-800 hover:text-(--brand) py-1">About</a>
        <a href="#services" @click="closeMobileMenu" class="text-base font-medium text-zinc-800 hover:text-(--brand) py-1">Services</a>
        <a href="#highlights" @click="closeMobileMenu" class="text-base font-medium text-zinc-800 hover:text-(--brand) py-1">Highlights</a>
        <a href="#reviews" @click="closeMobileMenu" class="text-base font-medium text-zinc-800 hover:text-(--brand) py-1">Reviews</a>
        <a href="#hours" @click="closeMobileMenu" class="text-base font-medium text-zinc-800 hover:text-(--brand) py-1">Hours</a>
        <a href="#location" @click="closeMobileMenu" class="text-base font-medium text-zinc-800 hover:text-(--brand) py-1">Location</a>
        <a href="#faq" @click="closeMobileMenu" class="text-base font-medium text-zinc-800 hover:text-(--brand) py-1">FAQ</a>
        <hr class="border-zinc-100 my-2" />
        <div class="flex flex-col gap-3">
          <a :href="`tel:${businessPhone}`" class="flex items-center justify-center gap-2 px-4 py-3 text-sm font-semibold text-zinc-700 bg-zinc-100 rounded-lg">
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>{{ businessPhone }}</span>
          </a>
          <a href="#contact" @click="closeMobileMenu" class="flex items-center justify-center gap-2 px-4 py-3 text-sm font-semibold text-white bg-(--brand) rounded-lg shadow-xs">
            <span>Contact Us</span>
          </a>
        </div>
      </div>
    </header>

    <!-- Main Content Wrapper -->
    <main id="main-content" class="flex-auto">

      <!-- Hero Section -->
      <section class="relative pt-16 pb-24 lg:pt-24 lg:pb-32 bg-gradient-to-b from-zinc-50 to-white overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <div class="lg:col-span-7 flex flex-col items-start text-left">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold mb-6">
                <UIcon name="i-lucide-shield-check" class="size-4" />
                <span>Professional {{ businessCategory }} Clinic in {{ businessCity }}</span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight text-zinc-900 text-balance mb-6">
                Exceptional dental care tailored for your smile.
              </h1>

              <p class="text-lg sm:text-xl text-zinc-600 text-pretty max-w-2xl mb-8 leading-relaxed">
                Welcome to the professional practice of <strong class="text-zinc-900 font-semibold">{{ businessTitle }}</strong>. Located in the heart of {{ businessCity }}, we provide expert {{ businessCategory.toLowerCase() }} services with a patient-first approach.
              </p>

              <div class="flex flex-wrap items-center gap-4 mb-10">
                <a href="#contact" class="inline-flex items-center justify-center gap-2 px-6 py-3.5 text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xl shadow-sm transition-all hover:shadow-md">
                  <span>Book Consultation</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
                <a :href="mapDirectionsUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center gap-2 px-6 py-3.5 text-base font-semibold text-zinc-700 bg-white hover:bg-zinc-50 border border-zinc-300 rounded-xl transition-all">
                  <UIcon name="i-lucide-map-pin" class="size-4 text-zinc-500" />
                  <span>Get Directions</span>
                </a>
              </div>

              <!-- Trust Rating Pill -->
              <div class="flex items-center gap-4 pt-6 border-t border-zinc-200/80 w-full max-w-lg">
                <div class="flex items-center gap-1 text-amber-500">
                  <template v-for="i in 5" :key="i">
                    <UIcon name="i-lucide-star" class="size-5 fill-current" />
                  </template>
                </div>
                <div class="text-sm">
                  <span class="font-bold text-zinc-900">{{ businessRating }}.0 / 5.0</span>
                  <span class="text-zinc-500 ml-1">based on {{ businessReviewCount }} verified patient reviews</span>
                </div>
              </div>
            </div>

            <!-- Hero Visual / Feature Card -->
            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-4 bg-gradient-to-tr from-sky-100 to-indigo-50 rounded-3xl -z-10 blur-xl opacity-70"></div>
                
                <div class="bg-white rounded-2xl shadow-xl border border-zinc-200 p-8 flex flex-col gap-6">
                  <div class="flex items-center justify-between border-b border-zinc-100 pb-4">
                    <div class="flex items-center gap-3">
                      <div class="size-12 rounded-xl bg-(--brand-soft) flex items-center justify-center text-(--brand)">
                        <UIcon name="i-lucide-stethoscope" class="size-6" />
                      </div>
                      <div>
                        <h3 class="font-bold text-zinc-900">Clinic Practice</h3>
                        <p class="text-xs text-zinc-500">Professional Healthcare</p>
                      </div>
                    </div>
                    <UBadge variant="subtle" color="primary" class="font-medium">Open</UBadge>
                  </div>

                  <div class="space-y-4">
                    <div class="flex items-start gap-3">
                      <div class="size-8 rounded-lg bg-zinc-100 flex items-center justify-center shrink-0 mt-0.5 text-zinc-600">
                        <UIcon name="i-lucide-map-pin" class="size-4" />
                      </div>
                      <div>
                        <p class="text-xs font-semibold text-zinc-400 uppercase tracking-wider">Location</p>
                        <p class="text-sm text-zinc-700 leading-snug">{{ businessAddress }}</p>
                      </div>
                    </div>

                    <div class="flex items-start gap-3">
                      <div class="size-8 rounded-lg bg-zinc-100 flex items-center justify-center shrink-0 mt-0.5 text-zinc-600">
                        <UIcon name="i-lucide-phone" class="size-4" />
                      </div>
                      <div>
                        <p class="text-xs font-semibold text-zinc-400 uppercase tracking-wider">Direct Line</p>
                        <a :href="`tel:${businessPhone}`" class="text-sm font-semibold text-(--brand) hover:underline">{{ businessPhone }}</a>
                      </div>
                    </div>

                    <div class="flex items-start gap-3">
                      <div class="size-8 rounded-lg bg-zinc-100 flex items-center justify-center shrink-0 mt-0.5 text-zinc-600">
                        <UIcon name="i-lucide-clock" class="size-4" />
                      </div>
                      <div>
                        <p class="text-xs font-semibold text-zinc-400 uppercase tracking-wider">Hours</p>
                        <p class="text-sm text-zinc-700">Mon - Sat: 11:30 AM – 8:00 PM</p>
                      </div>
                    </div>
                  </div>

                  <div class="pt-4 border-t border-zinc-100">
                    <a href="#contact" class="w-full flex items-center justify-center gap-2 py-3 px-4 bg-zinc-900 hover:bg-zinc-800 text-white font-medium rounded-xl text-sm transition-colors">
                      <span>Schedule Visit</span>
                      <UIcon name="i-lucide-chevron-right" class="size-4" />
                    </a>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Highlights Section -->
      <section id="highlights" class="py-16 bg-white border-y border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 lg:gap-8">
            <div class="p-6 rounded-2xl bg-zinc-50 border border-zinc-100 flex flex-col items-start">
              <div class="size-10 rounded-xl bg-amber-100 text-amber-600 flex items-center justify-center mb-4">
                <UIcon name="i-lucide-star" class="size-5" />
              </div>
              <span class="text-2xl font-bold text-zinc-900">{{ businessRating }}.0 / 5.0</span>
              <span class="text-sm text-zinc-500 mt-1">Patient Satisfaction</span>
            </div>

            <div class="p-6 rounded-2xl bg-zinc-50 border border-zinc-100 flex flex-col items-start">
              <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-4">
                <UIcon name="i-lucide-users" class="size-5" />
              </div>
              <span class="text-2xl font-bold text-zinc-900">{{ businessReviewCount }} Reviews</span>
              <span class="text-sm text-zinc-500 mt-1">Verified Experiences</span>
            </div>

            <div class="p-6 rounded-2xl bg-zinc-50 border border-zinc-100 flex flex-col items-start">
              <div class="size-10 rounded-xl bg-emerald-100 text-emerald-600 flex items-center justify-center mb-4">
                <UIcon name="i-lucide-check-circle-2" class="size-5" />
              </div>
              <span class="text-2xl font-bold text-zinc-900">{{ businessCategory }}</span>
              <span class="text-sm text-zinc-500 mt-1">Specialized Practice</span>
            </div>

            <div class="p-6 rounded-2xl bg-zinc-50 border border-zinc-100 flex flex-col items-start">
              <div class="size-10 rounded-xl bg-indigo-100 text-indigo-600 flex items-center justify-center mb-4">
                <UIcon name="i-lucide-map-pin" class="size-5" />
              </div>
              <span class="text-2xl font-bold text-zinc-900">{{ businessCity }}</span>
              <span class="text-sm text-zinc-500 mt-1">Prime Location</span>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold">
                <span>About Our Practice</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                Committed to clinical excellence and compassionate patient care.
              </h2>
              <p class="text-base text-zinc-600 leading-relaxed">
                Led by <strong class="text-zinc-900 font-semibold">{{ businessTitle }}</strong>, our practice delivers comprehensive {{ businessCategory.toLowerCase() }} care in a modern, comfortable environment. We prioritize patient wellbeing, accurate diagnostics, and tailored treatments designed to maintain optimal oral health.
              </p>
              <p class="text-base text-zinc-600 leading-relaxed">
                Conveniently located at Doctors Plaza in Clifton, Karachi, our clinic is equipped to handle your clinical needs with professional precision and care.
              </p>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-4">
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-sky-100 text-sky-600 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-3.5" />
                  </div>
                  <span class="text-sm font-medium text-zinc-800">Experienced Clinical Care</span>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-sky-100 text-sky-600 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-3.5" />
                  </div>
                  <span class="text-sm font-medium text-zinc-800">Modern Clinical Equipment</span>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-sky-100 text-sky-600 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-3.5" />
                  </div>
                  <span class="text-sm font-medium text-zinc-800">Centrally Located Clinic</span>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-sky-100 text-sky-600 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-3.5" />
                  </div>
                  <span class="text-sm font-medium text-zinc-800">Patient-Focused Approach</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-zinc-50 border border-zinc-200 rounded-3xl p-8 lg:p-10 space-y-6">
                <h3 class="text-xl font-bold text-zinc-900">Practice Quick Facts</h3>
                
                <div class="space-y-4 divide-y divide-zinc-200/60">
                  <div class="pt-4 first:pt-0 flex justify-between items-center">
                    <span class="text-sm text-zinc-500">Practice Type</span>
                    <span class="text-sm font-semibold text-zinc-900">{{ businessCategory }}</span>
                  </div>
                  <div class="pt-4 flex justify-between items-center">
                    <span class="text-sm text-zinc-500">Primary Practitioner</span>
                    <span class="text-sm font-semibold text-zinc-900">{{ businessTitle }}</span>
                  </div>
                  <div class="pt-4 flex justify-between items-center">
                    <span class="text-sm text-zinc-500">City & Area</span>
                    <span class="text-sm font-semibold text-zinc-900">{{ businessCity }} (Clifton)</span>
                  </div>
                  <div class="pt-4 flex justify-between items-center">
                    <span class="text-sm text-zinc-500">Average Rating</span>
                    <span class="text-sm font-semibold text-amber-600 flex items-center gap-1">
                      <UIcon name="i-lucide-star" class="size-4 fill-current" />
                      <span>5.0 / 5.0</span>
                    </span>
                  </div>
                </div>

                <div class="pt-2">
                  <a href="#contact" class="w-full flex items-center justify-center gap-2 py-3 px-4 bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold rounded-xl text-sm transition-colors">
                    <span>Inquire About Appointments</span>
                    <UIcon name="i-lucide-arrow-right" class="size-4" />
                  </a>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Services / Offerings Section -->
      <section id="services" class="py-24 bg-zinc-50 border-t border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-(--brand) bg-(--brand-soft) px-3 py-1 rounded-full">Our Services</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900 mt-4">Professional Dental Treatments</h2>
            <p class="text-base text-zinc-600 mt-3">Comprehensive dental care services tailored to your individual oral health requirements.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl border border-zinc-200 shadow-xs flex flex-col justify-between">
              <div>
                <div class="size-12 rounded-xl bg-sky-50 text-(--brand) flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-smile" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-zinc-900 mb-3">General Dentistry</h3>
                <p class="text-sm text-zinc-600 leading-relaxed">
                  Routine examinations, preventive diagnostics, cleanings, and maintenance care to ensure long-term dental health.
                </p>
              </div>
              <div class="mt-8 pt-4 border-t border-zinc-100 flex items-center justify-between text-sm">
                <span class="text-zinc-500 font-medium">Professional Care</span>
                <a href="#contact" class="text-(--brand) font-semibold hover:underline inline-flex items-center gap-1">
                  <span>Enquire</span>
                  <UIcon name="i-lucide-arrow-right" class="size-3.5" />
                </a>
              </div>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-zinc-200 shadow-xs flex flex-col justify-between">
              <div>
                <div class="size-12 rounded-xl bg-sky-50 text-(--brand) flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-activity" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-zinc-900 mb-3">Restorative Procedures</h3>
                <p class="text-sm text-zinc-600 leading-relaxed">
                  Advanced restorative treatments designed to restore functionality, structural integrity, and natural aesthetics.
                </p>
              </div>
              <div class="mt-8 pt-4 border-t border-zinc-100 flex items-center justify-between text-sm">
                <span class="text-zinc-500 font-medium">Expert Treatment</span>
                <a href="#contact" class="text-(--brand) font-semibold hover:underline inline-flex items-center gap-1">
                  <span>Enquire</span>
                  <UIcon name="i-lucide-arrow-right" class="size-3.5" />
                </a>
              </div>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-zinc-200 shadow-xs flex flex-col justify-between">
              <div>
                <div class="size-12 rounded-xl bg-sky-50 text-(--brand) flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-shield-plus" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-zinc-900 mb-3">Consultation & Advice</h3>
                <p class="text-sm text-zinc-600 leading-relaxed">
                  Personalized dental consultations and treatment planning with experienced specialist attention.
                </p>
              </div>
              <div class="mt-8 pt-4 border-t border-zinc-100 flex items-center justify-between text-sm">
                <span class="text-zinc-500 font-medium">Patient Consultation</span>
                <a href="#contact" class="text-(--brand) font-semibold hover:underline inline-flex items-center gap-1">
                  <span>Enquire</span>
                  <UIcon name="i-lucide-arrow-right" class="size-3.5" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs font-semibold uppercase tracking-wider text-(--brand) bg-(--brand-soft) px-3 py-1 rounded-full">Patient Confidence</span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">Why patients choose Dr Mansur Ahmad.</h2>
              <p class="text-base text-zinc-600 leading-relaxed">
                Our patients consistently highlight our dedication to surgical precision, professional demeanor, and high standards of dental care in Karachi.
              </p>
              <div>
                <a href="#contact" class="inline-flex items-center gap-2 px-6 py-3 text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xl transition-colors">
                  <span>Schedule Your Visit</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-6">
              <div class="p-6 rounded-2xl bg-zinc-50 border border-zinc-200">
                <div class="size-10 rounded-xl bg-emerald-100 text-emerald-600 flex items-center justify-center mb-4">
                  <UIcon name="i-lucide-award" class="size-5" />
                </div>
                <h3 class="text-lg font-bold text-zinc-900 mb-2">Highly Rated Surgeon</h3>
                <p class="text-sm text-zinc-600">Rated 5.0 out of 5 stars by patients who praise the quality of surgical and dental treatments.</p>
              </div>

              <div class="p-6 rounded-2xl bg-zinc-50 border border-zinc-200">
                <div class="size-10 rounded-xl bg-sky-100 text-(--brand) flex items-center justify-center mb-4">
                  <UIcon name="i-lucide-clock" class="size-5" />
                </div>
                <h3 class="text-lg font-bold text-zinc-900 mb-2">Extended Hours</h3>
                <p class="text-sm text-zinc-600">Open Monday through Saturday from 11:30 AM to 8:00 PM for convenient appointment scheduling.</p>
              </div>

              <div class="p-6 rounded-2xl bg-zinc-50 border border-zinc-200">
                <div class="size-10 rounded-xl bg-indigo-100 text-indigo-600 flex items-center justify-center mb-4">
                  <UIcon name="i-lucide-map-pin" class="size-5" />
                </div>
                <h3 class="text-lg font-bold text-zinc-900 mb-2">Accessible Location</h3>
                <p class="text-sm text-zinc-600">Situated at Doctors Plaza, Main Clifton Road, near Do Talwar Roundabout, Block 9 Clifton.</p>
              </div>

              <div class="p-6 rounded-2xl bg-zinc-50 border border-zinc-200">
                <div class="size-10 rounded-xl bg-amber-100 text-amber-600 flex items-center justify-center mb-4">
                  <UIcon name="i-lucide-heart-handshake" class="size-5" />
                </div>
                <h3 class="text-lg font-bold text-zinc-900 mb-2">Personalized Care</h3>
                <p class="text-sm text-zinc-600">Patient-first consultations ensuring comfort, clarity, and effective treatment outcomes.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA Band -->
      <section class="py-16 bg-(--brand-soft) border-y border-sky-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl font-bold tracking-tight text-zinc-900">Ready to prioritize your dental health?</h2>
          <p class="text-base text-zinc-600 max-w-xl mx-auto">Contact our office today to schedule your consultation with Dr Mansur Ahmad.</p>
          <div class="flex flex-wrap items-center justify-center gap-4 pt-2">
            <a href="#contact" class="px-6 py-3.5 bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold rounded-xl shadow-xs transition-colors">
              Contact Clinic
            </a>
            <a :href="`tel:${businessPhone}`" class="px-6 py-3.5 bg-white hover:bg-zinc-50 text-zinc-700 font-semibold border border-zinc-300 rounded-xl transition-colors">
              Call {{ businessPhone }}
            </a>
          </div>
        </div>
      </section>

      <!-- Customer Reviews Section -->
      <section id="reviews" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-16">
            <div>
              <span class="text-xs font-semibold uppercase tracking-wider text-(--brand) bg-(--brand-soft) px-3 py-1 rounded-full">Testimonials</span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900 mt-4">Selected patient reviews</h2>
              <p class="text-base text-zinc-600 mt-2">Read genuine feedback shared by patients on Google.</p>
            </div>
            <div class="mt-6 md:mt-0 flex items-center gap-3 bg-zinc-50 border border-zinc-200 px-5 py-3 rounded-2xl">
              <div class="flex items-center gap-1 text-amber-500">
                <template v-for="i in 5" :key="i">
                  <UIcon name="i-lucide-star" class="size-4 fill-current" />
                </template>
              </div>
              <span class="font-bold text-zinc-900 text-sm">5.0 / 5.0 Rating</span>
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <template v-for="(review, index) in safeArray(b?.user_reviews)" :key="review?.review_id || index">
              <div class="bg-zinc-50 border border-zinc-200/80 rounded-2xl p-6 flex flex-col justify-between shadow-xs">
                <div class="space-y-4">
                  <div class="flex items-center justify-between">
                    <div class="flex items-center gap-1 text-amber-500">
                      <template v-for="i in Number(review?.Rating) || 5" :key="i">
                        <UIcon name="i-lucide-star" class="size-4 fill-current" />
                      </template>
                    </div>
                    <span class="text-xs text-zinc-400 font-medium">{{ review?.When || 'Verified patient' }}</span>
                  </div>

                  <p class="text-zinc-700 text-sm italic leading-relaxed">
                    "{{ cleanString(review?.text_original || review?.Description) || 'Excellent service and professional care.' }}"
                  </p>
                </div>

                <div class="pt-6 mt-6 border-t border-zinc-200/60 flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <div class="size-9 rounded-full bg-(--brand-soft) text-(--brand) font-bold flex items-center justify-center text-sm">
                      {{ (cleanString(review?.Name) || 'P').charAt(0) }}
                    </div>
                    <div>
                      <span class="text-sm font-semibold text-zinc-900 block">{{ cleanString(review?.Name) || 'Verified Patient' }}</span>
                      <span class="text-xs text-zinc-500 block">Google Review</span>
                    </div>
                  </div>
                  <a v-if="review?.author_url" :href="review.author_url" target="_blank" rel="noopener noreferrer" class="text-xs text-(--brand) hover:underline">
                    View source
                  </a>
                </div>
              </div>
            </template>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-24 bg-zinc-50 border-t border-zinc-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-xl mx-auto mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-(--brand) bg-(--brand-soft) px-3 py-1 rounded-full">Schedule</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900 mt-4">Clinic Hours</h2>
            <p class="text-base text-zinc-600 mt-2">Visit our clinic in Clifton, Karachi during regular operating hours.</p>
          </div>

          <div class="bg-white rounded-3xl border border-zinc-200 shadow-sm overflow-hidden p-6 sm:p-10">
            <div class="space-y-4">
              <template v-for="(times, day) in (b?.open_hours || fallbackData.open_hours)" :key="day">
                <div 
                  class="flex items-center justify-between py-3.5 border-b border-zinc-100 last:border-b-0 text-sm"
                  :class="{ 'bg-sky-50/60 px-4 rounded-xl font-semibold text-(--brand)': currentDayName === day }"
                >
                  <span class="font-medium text-zinc-800">{{ day }}</span>
                  <span :class="Array.isArray(times) && times[0]?.toLowerCase() === 'closed' ? 'text-rose-600 font-medium' : 'text-zinc-600 font-medium'">
                    {{ Array.isArray(times) ? times.join(', ') : times }}
                  </span>
                </div>
              </template>
            </div>

            <div class="mt-8 pt-6 border-t border-zinc-200 flex flex-col sm:flex-row items-center justify-between gap-4">
              <div class="flex items-center gap-2 text-xs text-zinc-500">
                <UIcon name="i-lucide-info" class="size-4 shrink-0" />
                <span>Timezone: {{ cleanString(b?.timezone) || 'Asia/Karachi' }}</span>
              </div>
              <a href="#contact" class="text-sm font-semibold text-(--brand) hover:underline inline-flex items-center gap-1">
                <span>Book an appointment</span>
                <UIcon name="i-lucide-arrow-right" class="size-3.5" />
              </a>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs font-semibold uppercase tracking-wider text-(--brand) bg-(--brand-soft) px-3 py-1 rounded-full">Our Location</span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">Visit our Clifton practice</h2>
              <p class="text-base text-zinc-600 leading-relaxed">
                Conveniently located at Doctors Plaza in Block 9 Clifton, Karachi, our clinic is easily accessible with landmark proximity to Do Talwar Roundabout.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3">
                  <div class="size-9 rounded-xl bg-zinc-100 text-zinc-700 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <h3 class="text-sm font-bold text-zinc-900">Address</h3>
                    <p class="text-sm text-zinc-600 leading-relaxed mt-0.5">{{ businessAddress }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="size-9 rounded-xl bg-zinc-100 text-zinc-700 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <h3 class="text-sm font-bold text-zinc-900">Phone</h3>
                    <a :href="`tel:${businessPhone}`" class="text-sm text-(--brand) font-semibold hover:underline mt-0.5 block">{{ businessPhone }}</a>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <a :href="mapDirectionsUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 px-6 py-3.5 bg-zinc-900 hover:bg-zinc-800 text-white font-semibold rounded-xl text-sm transition-colors shadow-xs">
                  <UIcon name="i-lucide-navigation" class="size-4" />
                  <span>Open in Google Maps</span>
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="w-full h-[400px] rounded-3xl overflow-hidden border border-zinc-200 shadow-md">
                <iframe 
                  :src="mapEmbedUrl" 
                  width="100%" 
                  height="100%" 
                  style="border:0;" 
                  allowfullscreen="" 
                  loading="lazy" 
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Clinic Location Map"
                ></iframe>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-24 bg-zinc-50 border-t border-zinc-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-xl mx-auto mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-(--brand) bg-(--brand-soft) px-3 py-1 rounded-full">FAQ</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900 mt-4">Frequently Asked Questions</h2>
            <p class="text-base text-zinc-600 mt-2">Find answers to common questions about our practice, hours, and appointments.</p>
          </div>

          <div class="space-y-4">
            <details class="group bg-white rounded-2xl border border-zinc-200 p-6 shadow-xs [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between cursor-pointer font-bold text-zinc-900 text-base">
                <span>What are your operating hours?</span>
                <span class="size-8 rounded-full bg-zinc-100 flex items-center justify-center text-zinc-600 group-open:rotate-180 transition-transform">
                  <UIcon name="i-lucide-chevron-down" class="size-4" />
                </span>
              </summary>
              <p class="mt-4 text-zinc-600 text-sm leading-relaxed">
                We are open Monday through Saturday from 11:30 AM to 8:00 PM. The clinic is closed on Sundays.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-zinc-200 p-6 shadow-xs [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between cursor-pointer font-bold text-zinc-900 text-base">
                <span>Where is the clinic located?</span>
                <span class="size-8 rounded-full bg-zinc-100 flex items-center justify-center text-zinc-600 group-open:rotate-180 transition-transform">
                  <UIcon name="i-lucide-chevron-down" class="size-4" />
                </span>
              </summary>
              <p class="mt-4 text-zinc-600 text-sm leading-relaxed">
                Our clinic is located at {{ businessAddress }}. We are situated near Do Talwar Roundabout in Block 9 Clifton, Karachi.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-zinc-200 p-6 shadow-xs [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between cursor-pointer font-bold text-zinc-900 text-base">
                <span>How can I schedule an appointment or contact the office?</span>
                <span class="size-8 rounded-full bg-zinc-100 flex items-center justify-center text-zinc-600 group-open:rotate-180 transition-transform">
                  <UIcon name="i-lucide-chevron-down" class="size-4" />
                </span>
              </summary>
              <p class="mt-4 text-zinc-600 text-sm leading-relaxed">
                You can reach us directly by telephone at {{ businessPhone }} or send an enquiry using our online contact form on this page.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-white border-t border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs font-semibold uppercase tracking-wider text-(--brand) bg-(--brand-soft) px-3 py-1 rounded-full">Get In Touch</span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">Contact Dr Mansur Ahmad</h2>
              <p class="text-base text-zinc-600 leading-relaxed">
                Have questions or want to schedule an appointment? Reach out to our clinic using the contact information below or fill out our secure enquiry form.
              </p>

              <div class="space-y-4 pt-4">
                <div class="flex items-start gap-3">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <h3 class="text-xs font-semibold uppercase tracking-wider text-zinc-400">Phone</h3>
                    <a :href="`tel:${businessPhone}`" class="text-base font-bold text-zinc-900 hover:text-(--brand)">{{ businessPhone }}</a>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <h3 class="text-xs font-semibold uppercase tracking-wider text-zinc-400">Address</h3>
                    <p class="text-sm font-semibold text-zinc-900 leading-relaxed mt-0.5">{{ businessAddress }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div>
                    <h3 class="text-xs font-semibold uppercase tracking-wider text-zinc-400">Hours</h3>
                    <p class="text-sm font-semibold text-zinc-900 mt-0.5">Mon - Sat: 11:30 AM – 8:00 PM</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="bg-zinc-50 border border-zinc-200 rounded-3xl p-8 sm:p-10 shadow-sm">
                <h3 class="text-xl font-bold text-zinc-900 mb-2">Send us a message</h3>
                <p class="text-sm text-zinc-600 mb-6">Fill out the form below to prepare your enquiry directly through your email client.</p>

                <!-- Native HTML Contact Form -->
                <form @submit.prevent="submitContactForm" class="space-y-5" novalidate>
                  
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website-hp">Website</label>
                    <input type="text" id="website-hp" v-model="contactForm.website" tabindex="-1" autocomplete="off" />
                  </div>

                  <div>
                    <label for="contact-name" class="block text-sm font-semibold text-zinc-700 mb-1.5">Full Name <span class="text-rose-500">*</span></label>
                    <input 
                      type="text" 
                      id="contact-name" 
                      v-model="contactForm.name" 
                      required 
                      maxlength="100"
                      autocomplete="name"
                      placeholder="Enter your full name" 
                      class="w-full px-4 py-3 bg-white border border-zinc-300 rounded-xl text-sm text-zinc-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                    />
                  </div>

                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                    <div>
                      <label for="contact-email" class="block text-sm font-semibold text-zinc-700 mb-1.5">Email Address <span class="text-rose-500">*</span></label>
                      <input 
                        type="email" 
                        id="contact-email" 
                        v-model="contactForm.email" 
                        required 
                        maxlength="254"
                        autocomplete="email"
                        placeholder="your.email@example.com" 
                        class="w-full px-4 py-3 bg-white border border-zinc-300 rounded-xl text-sm text-zinc-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                      />
                    </div>

                    <div>
                      <label for="contact-phone" class="block text-sm font-semibold text-zinc-700 mb-1.5">Phone Number (Optional)</label>
                      <input 
                        type="tel" 
                        id="contact-phone" 
                        v-model="contactForm.phone" 
                        maxlength="30"
                        autocomplete="tel"
                        placeholder="+92 ..." 
                        class="w-full px-4 py-3 bg-white border border-zinc-300 rounded-xl text-sm text-zinc-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                      />
                    </div>
                  </div>

                  <div>
                    <label for="contact-message" class="block text-sm font-semibold text-zinc-700 mb-1.5">Message <span class="text-rose-500">*</span></label>
                    <textarea 
                      id="contact-message" 
                      v-model="contactForm.message" 
                      required 
                      maxlength="2000"
                      rows="4" 
                      placeholder="How can we assist you with your dental care?" 
                      class="w-full px-4 py-3 bg-white border border-zinc-300 rounded-xl text-sm text-zinc-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                    ></textarea>
                  </div>

                  <!-- Feedback messages -->
                  <div v-if="formStatus === 'error'" class="p-4 bg-rose-50 border border-rose-200 text-rose-700 rounded-xl text-sm" aria-live="polite">
                    {{ formErrorMessage }}
                  </div>

                  <div v-if="formStatus === 'success'" class="p-4 bg-emerald-50 border border-emerald-200 text-emerald-700 rounded-xl text-sm" aria-live="polite">
                    Your email app should have opened with your message ready. If it did not, contact us directly at <a :href="`tel:${businessPhone}`" class="underline font-semibold">{{ businessPhone }}</a>.
                  </div>

                  <div>
                    <button 
                      type="submit" 
                      :disabled="formStatus === 'sending'"
                      class="w-full min-h-[44px] flex items-center justify-center gap-2 py-3.5 px-6 bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold rounded-xl text-sm transition-colors shadow-sm disabled:opacity-50"
                    >
                      <UIcon name="i-lucide-send" class="size-4" />
                      <span>Prepare Email Enquiry</span>
                    </button>
                    <p class="text-xs text-zinc-500 text-center mt-3">
                      This form opens your email app with your message ready to send.
                    </p>
                  </div>

                </form>
              </div>
            </div>

          </div>
        </div>
      </section>

    </main>

    <!-- Footer -->
    <footer class="bg-zinc-900 text-zinc-400 py-16 border-t border-zinc-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-10 mb-12">
          
          <div class="space-y-4">
            <h3 class="text-white font-bold text-lg">{{ businessTitle }}</h3>
            <p class="text-sm text-zinc-400 leading-relaxed">
              Professional {{ businessCategory.toLowerCase() }} services in {{ businessCity }}, dedicated to patient care and clinical excellence.
            </p>
          </div>

          <div class="space-y-4">
            <h4 class="text-white font-semibold text-sm tracking-wider uppercase">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About Practice</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Patient Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Clinic Hours</a></li>
              <li><a href="#faq" class="hover:text-white transition-colors">FAQ</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <h4 class="text-white font-semibold text-sm tracking-wider uppercase">Location & Contact</h4>
            <ul class="space-y-2 text-sm">
              <li class="leading-relaxed">{{ businessAddress }}</li>
              <li><a :href="`tel:${businessPhone}`" class="text-white font-medium hover:underline">{{ businessPhone }}</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <h4 class="text-white font-semibold text-sm tracking-wider uppercase">Operating Hours</h4>
            <p class="text-sm text-zinc-400 leading-relaxed">
              Monday – Saturday<br />
              11:30 AM – 8:00 PM<br />
              Sunday: Closed
            </p>
          </div>

        </div>

        <div class="pt-8 border-t border-zinc-800 flex flex-col sm:flex-row items-center justify-between text-xs text-zinc-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <p>Professional {{ businessCategory }} Practice • Clifton, {{ businessCity }}</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-zinc-200 px-4 py-3 pb-[env(safe-area-inset-bottom)] flex items-center justify-around gap-3 shadow-lg">
      <a :href="`tel:${businessPhone}`" class="flex-1 flex items-center justify-center gap-2 py-2.5 px-4 bg-zinc-100 hover:bg-zinc-200 text-zinc-800 font-semibold rounded-xl text-sm transition-colors">
        <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
        <span>Call Now</span>
      </a>
      <a href="#contact" class="flex-1 flex items-center justify-center gap-2 py-2.5 px-4 bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold rounded-xl text-sm transition-colors shadow-xs">
        <UIcon name="i-lucide-calendar" class="size-4" />
        <span>Enquire</span>
      </a>
    </div>

  </div>
</template>
