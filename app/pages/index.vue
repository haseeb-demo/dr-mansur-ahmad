<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value || {
  longitude: 67.0347257,
  title: "Dr Mansur Ahmad",
  categories: ["Dentist"],
  category: "Dentist",
  address: "Ste 519, Dr Mansur Ahmad, Doctors Plaza, Medilink, Plaza Building, First Floor, Do Talwar Roundabout, Main Clifton Road, Khayaban-e-Iqbal, Block 9 Clifton, Karachi, 75600, Pakistan",
  open_hours: {
    Friday: ["11:30 AM–8 PM"],
    Monday: ["11:30 AM–8 PM"],
    Saturday: ["11:30 AM–8 PM"],
    Sunday: ["Closed"],
    Thursday: ["11:30 AM–8 PM"],
    Tuesday: ["11:30 AM–8 PM"],
    Wednesday: ["11:30 AM–8 PM"]
  },
  phone: "+92 301 8222220",
  review_count: 5,
  review_rating: 5,
  latitude: 24.8216604,
  complete_address: {
    borough: "Block 9 Clifton",
    street: "Ste 519, Doctors Plaza, Medilink, Plaza Building, First Floor, Do Talwar Roundabout, Main Clifton Road, Khayaban-e-Iqbal",
    city: "Karachi",
    postal_code: "75600",
    country: "PK"
  },
  user_reviews: [
    {
      Name: "Kainat Bibi",
      Rating: 5,
      Description: "Excellent 👍🏻",
      When: "8 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2xGU2VHUmpSamsyTTBOcWEyMTZWaTE0VkV0NVJFRRAB",
      published_at: "2026-04-03T17:21:39.314843Z",
      text_original: "Excellent 👍🏻"
    },
    {
      Name: "Siddiqui Family",
      Rating: 5,
      Description: "Best dental surgeon",
      When: "4 years ago",
      review_id: "ChdDSUhNMG9nS0VJQ0FnSUMtbWZXTy1BRRAB",
      published_at: "2022-11-07T20:36:20.510165Z",
      text_original: "Best dental surgeon"
    }
  ]
})

const titleText = computed(() => `${b.value?.title || 'Dr Mansur Ahmad'} | ${b.value?.category || 'Dentist'} in ${b.value?.complete_address?.city || 'Karachi'}`)
const descriptionText = computed(() => `Professional dental care services provided by ${b.value?.title || 'Dr Mansur Ahmad'} at ${b.value?.complete_address?.city || 'Karachi'}. Expert dental surgeon with verified 5-star patient reviews.`)

useSeoMeta({
  title: titleText,
  description: descriptionText,
  ogTitle: titleText,
  ogDescription: descriptionText,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: titleText,
  twitterDescription: descriptionText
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
  defineWebPage({
    name: titleText
  }),
  defineWebSite({
    name: computed(() => b.value?.title || 'Dr Mansur Ahmad')
  }),
  defineLocalBusiness({
    '@type': 'Dentist',
    name: computed(() => b.value?.title || 'Dr Mansur Ahmad'),
    telephone: computed(() => b.value?.phone || ''),
    address: computed(() => {
      const addr = b.value?.complete_address
      return {
        '@type': 'PostalAddress',
        streetAddress: addr?.street || '',
        addressLocality: addr?.city || '',
        postalCode: addr?.postal_code || '',
        addressCountry: addr?.country || 'PK'
      }
    }),
    geo: computed(() => {
      if (b.value?.latitude && b.value?.longitude) {
        return {
          '@type': 'GeoCoordinates',
          latitude: b.value.latitude,
          longitude: b.value.longitude
        }
      }
      return undefined
    })
  })
])

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

const mobileMenuOpen = ref(false)
const todayName = ref('')

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const d = new Date()
  todayName.value = days[d.getDay()] || ''
})

const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' 
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formMessage = ref('')

function handleContactSubmit() {
  if (contactForm.value.website) {
    formStatus.value = 'success'
    formMessage.value = 'Your email app should have opened. If it did not, contact us directly.'
    return
  }

  const name = contactForm.value.name.trim()
  const email = contactForm.value.email.trim()
  const phone = contactForm.value.phone.trim()
  const message = contactForm.value.message.trim()

  if (!name || !email || !message) {
    formStatus.value = 'error'
    formMessage.value = 'Please fill out all required fields correctly.'
    return
  }

  formStatus.value = 'sending'
  
  const recipient = 'info@example.com' 
  const subject = encodeURIComponent(`Enquiry from ${name} via the website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${phone}\n\nMessage:\n${message}`)

  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`

  formStatus.value = 'success'
  formMessage.value = 'Your email app should have opened with your message ready to send.'
}

const faqs = [
  {
    q: 'Where is the clinic located?',
    a: computed(() => b.value?.address || 'The clinic is located in Karachi, Pakistan.')
  },
  {
    q: 'What are the opening hours?',
    a: 'We are open Monday through Saturday from 11:30 AM to 8 PM. Sundays are closed.'
  },
  {
    q: 'How can I schedule an appointment?',
    a: computed(() => `You can easily reach us by phone at ${b.value?.phone || 'our contact number'} or send us an enquiry using the contact form below.`)
  },
  {
    q: 'What dental services are provided?',
    a: 'We offer expert dental surgery and professional dental care services tailored to your needs.'
  }
]
</script>

<template>
  <div class="min-h-dvh bg-white text-neutral-900 font-sans selection:bg-cyan-100 selection:text-cyan-900" style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #0369a1;">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 bg-white px-4 py-2 shadow-md rounded-md">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-neutral-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="text-xl font-semibold tracking-tight text-neutral-900 flex items-center gap-2">
          <UIcon name="i-lucide-stethoscope" class="size-6 text-(--brand)" />
          <span>{{ b?.title || 'Dr Mansur Ahmad' }}</span>
        </a>

        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-neutral-600">
          <a href="#about" class="hover:text-neutral-900 transition-colors">About</a>
          <a href="#services" class="hover:text-neutral-900 transition-colors">Services</a>
          <a href="#reviews" class="hover:text-neutral-900 transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-neutral-900 transition-colors">Hours</a>
          <a href="#location" class="hover:text-neutral-900 transition-colors">Location</a>
          <a href="#faq" class="hover:text-neutral-900 transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a 
            v-if="b?.phone" 
            :href="`tel:${b.phone}`"
            class="inline-flex items-center gap-2 px-4 py-2 text-sm font-medium rounded-full bg-(--brand-soft) text-(--brand-ink) hover:bg-sky-100 transition-colors"
          >
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>{{ b.phone }}</span>
          </a>
          <a 
            href="#contact" 
            class="inline-flex items-center gap-2 px-5 py-2.5 text-sm font-medium rounded-full bg-(--brand) text-white hover:bg-(--brand-dark) transition-colors shadow-xs"
          >
            Contact Us
          </a>
        </div>

        <button 
          @click="mobileMenuOpen = !mobileMenuOpen"
          class="md:hidden p-2 rounded-lg text-neutral-600 hover:text-neutral-900 hover:bg-neutral-100 focus:outline-hidden focus:ring-2 focus:ring-cyan-500"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <div 
        v-if="mobileMenuOpen" 
        id="mobile-menu"
        class="md:hidden border-b border-neutral-200 bg-white px-4 pt-2 pb-6 space-y-3"
      >
        <a 
          href="#about" 
          @click="mobileMenuOpen = false"
          class="block py-2 text-base font-medium text-neutral-700 hover:text-neutral-900"
        >
          About
        </a>
        <a 
          href="#services" 
          @click="mobileMenuOpen = false"
          class="block py-2 text-base font-medium text-neutral-700 hover:text-neutral-900"
        >
          Services
        </a>
        <a 
          href="#reviews" 
          @click="mobileMenuOpen = false"
          class="block py-2 text-base font-medium text-neutral-700 hover:text-neutral-900"
        >
          Reviews
        </a>
        <a 
          href="#hours" 
          @click="mobileMenuOpen = false"
          class="block py-2 text-base font-medium text-neutral-700 hover:text-neutral-900"
        >
          Hours
        </a>
        <a 
          href="#location" 
          @click="mobileMenuOpen = false"
          class="block py-2 text-base font-medium text-neutral-700 hover:text-neutral-900"
        >
          Location
        </a>
        <a 
          href="#faq" 
          @click="mobileMenuOpen = false"
          class="block py-2 text-base font-medium text-neutral-700 hover:text-neutral-900"
        >
          FAQ
        </a>
        <div class="pt-4 flex flex-col gap-3">
          <a 
            v-if="b?.phone" 
            :href="`tel:${b.phone}`"
            class="flex items-center justify-center gap-2 w-full py-3 text-sm font-medium rounded-xl bg-(--brand-soft) text-(--brand-ink)"
          >
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>{{ b.phone }}</span>
          </a>
          <a 
            href="#contact" 
            @click="mobileMenuOpen = false"
            class="flex items-center justify-center gap-2 w-full py-3 text-sm font-medium rounded-xl bg-(--brand) text-white shadow-xs"
          >
            Contact Us
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative py-20 lg:py-32 overflow-hidden bg-neutral-50 border-b border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-sm font-medium">
                <UIcon name="i-lucide-award" class="size-4" />
                <span>{{ b?.category || 'Dentist' }} Practice</span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-neutral-900 text-balance">
                {{ b?.title || 'Dr Mansur Ahmad' }}
              </h1>

              <p class="text-lg sm:text-xl text-neutral-600 text-pretty max-w-2xl">
                Dedicated professional dental care and surgical treatments located in {{ b?.complete_address?.borough || b?.complete_address?.city || 'Karachi' }}. Committed to your oral health and comfortable patient experience.
              </p>

              <div class="flex flex-wrap items-center gap-4 pt-2">
                <a 
                  v-if="b?.phone"
                  :href="`tel:${b.phone}`"
                  class="inline-flex items-center gap-2.5 px-6 py-3.5 rounded-xl bg-(--brand) text-white font-medium hover:bg-(--brand-dark) transition-colors shadow-sm"
                >
                  <UIcon name="i-lucide-phone-call" class="size-5" />
                  <span>Call {{ b.phone }}</span>
                </a>
                <a 
                  href="#contact"
                  class="inline-flex items-center gap-2.5 px-6 py-3.5 rounded-xl bg-white text-neutral-900 font-medium border border-neutral-300 hover:bg-neutral-50 transition-colors shadow-xs"
                >
                  <span>Send Enquiry</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>

              <div class="pt-6 border-t border-neutral-200 flex flex-wrap items-center gap-6 text-sm text-neutral-600">
                <div v-if="b?.review_rating" class="flex items-center gap-1.5">
                  <div class="flex text-amber-500">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-500" />
                  </div>
                  <span class="font-semibold text-neutral-900">{{ b.review_rating }} / 5.0</span>
                  <span v-if="b?.review_count" class="text-neutral-500">({{ b.review_count }} verified reviews)</span>
                </div>
                <div v-if="b?.complete_address?.city" class="flex items-center gap-1.5">
                  <UIcon name="i-lucide-map-pin" class="size-4 text-neutral-400" />
                  <span>{{ b.complete_address.city }}, {{ b.complete_address.country }}</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="bg-white p-8 rounded-3xl border border-neutral-200 shadow-xl space-y-6 relative">
                <div class="absolute -top-3 -right-3 bg-(--brand-soft) text-(--brand-ink) p-3 rounded-2xl shadow-xs">
                  <UIcon name="i-lucide-shield-check" class="size-6" />
                </div>
                <div>
                  <h3 class="text-xl font-bold text-neutral-900 mb-2">Practice Overview</h3>
                  <p class="text-neutral-600 text-sm">Professional dental care delivered with precision and patient comfort in mind.</p>
                </div>
                
                <div class="space-y-4 pt-2">
                  <div class="flex items-start gap-3">
                    <div class="p-2 rounded-xl bg-neutral-100 text-neutral-700 mt-0.5">
                      <UIcon name="i-lucide-map-pin" class="size-5" />
                    </div>
                    <div>
                      <h4 class="text-sm font-semibold text-neutral-900">Location</h4>
                      <p class="text-sm text-neutral-600">{{ b?.address || 'Karachi, Pakistan' }}</p>
                    </div>
                  </div>

                  <div class="flex items-start gap-3">
                    <div class="p-2 rounded-xl bg-neutral-100 text-neutral-700 mt-0.5">
                      <UIcon name="i-lucide-clock" class="size-5" />
                    </div>
                    <div>
                      <h4 class="text-sm font-semibold text-neutral-900">Working Hours</h4>
                      <p class="text-sm text-neutral-600">Monday – Saturday: 11:30 AM – 8:00 PM</p>
                    </div>
                  </div>

                  <div class="flex items-start gap-3">
                    <div class="p-2 rounded-xl bg-neutral-100 text-neutral-700 mt-0.5">
                      <UIcon name="i-lucide-phone" class="size-5" />
                    </div>
                    <div>
                      <h4 class="text-sm font-semibold text-neutral-900">Direct Contact</h4>
                      <p class="text-sm text-neutral-600">{{ b?.phone || 'Available via phone' }}</p>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="bg-white border-b border-neutral-200 py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="p-4 rounded-2xl bg-neutral-50">
              <div class="text-2xl font-bold text-neutral-900">{{ b?.review_rating || '5.0' }}</div>
              <div class="text-xs text-neutral-500 uppercase tracking-wider mt-1">Patient Rating</div>
            </div>
            <div class="p-4 rounded-2xl bg-neutral-50">
              <div class="text-2xl font-bold text-neutral-900">{{ b?.review_count || '5' }}+</div>
              <div class="text-xs text-neutral-500 uppercase tracking-wider mt-1">Verified Reviews</div>
            </div>
            <div class="p-4 rounded-2xl bg-neutral-50">
              <div class="text-2xl font-bold text-neutral-900">Mon-Sat</div>
              <div class="text-xs text-neutral-500 uppercase tracking-wider mt-1">Open 6 Days</div>
            </div>
            <div class="p-4 rounded-2xl bg-neutral-50">
              <div class="text-2xl font-bold text-neutral-900">Clifton</div>
              <div class="text-xs text-neutral-500 uppercase tracking-wider mt-1">Karachi Location</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                About The Practice
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
                Professional Dental Care in Karachi
              </h2>
              <p class="text-neutral-600 leading-relaxed">
                Operated by {{ b?.title || 'Dr Mansur Ahmad' }}, our practice is dedicated to delivering expert dental surgery and comprehensive oral health services. Located centrally in Doctors Plaza, Clifton, we maintain high standards of patient care and surgical excellence.
              </p>
              <div class="space-y-4 pt-2">
                <div class="flex items-center gap-3">
                  <div class="size-8 rounded-full bg-sky-100 flex items-center justify-center text-(--brand)">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-neutral-800 font-medium">Expert Dental Surgery and Consultation</span>
                </div>
                <div class="flex items-center gap-3">
                  <div class="size-8 rounded-full bg-sky-100 flex items-center justify-center text-(--brand)">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-neutral-800 font-medium">Convenient Location in Block 9 Clifton</span>
                </div>
                <div class="flex items-center gap-3">
                  <div class="size-8 rounded-full bg-sky-100 flex items-center justify-center text-(--brand)">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-neutral-800 font-medium">Trusted by Patients with 5-Star Ratings</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6 bg-neutral-50 p-8 sm:p-10 rounded-3xl border border-neutral-200">
              <h3 class="text-xl font-bold text-neutral-900 mb-6 flex items-center gap-2">
                <UIcon name="i-lucide-info" class="size-5 text-(--brand)" />
                <span>Practice Details</span>
              </h3>
              <dl class="space-y-4 text-sm">
                <div class="flex justify-between py-3 border-b border-neutral-200">
                  <dt class="font-medium text-neutral-500">Practitioner</dt>
                  <dd class="font-semibold text-neutral-900">{{ b?.title || 'Dr Mansur Ahmad' }}</dd>
                </div>
                <div class="flex justify-between py-3 border-b border-neutral-200">
                  <dt class="font-medium text-neutral-500">Specialty</dt>
                  <dd class="font-semibold text-neutral-900">Dentist & Dental Surgeon</dd>
                </div>
                <div class="flex justify-between py-3 border-b border-neutral-200">
                  <dt class="font-medium text-neutral-500">City</dt>
                  <dd class="font-semibold text-neutral-900">Karachi, Pakistan</dd>
                </div>
                <div class="flex justify-between py-3">
                  <dt class="font-medium text-neutral-500">Phone</dt>
                  <dd class="font-semibold text-neutral-900">{{ b?.phone || 'Available' }}</dd>
                </div>
              </dl>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 bg-neutral-50 border-t border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-4">
            <span class="px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              Our Services
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold text-neutral-900">
              Comprehensive Dental Services
            </h2>
            <p class="text-neutral-600">
              Providing professional dental treatments and surgical care tailored to maintain your optimal oral health.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-3xl border border-neutral-200 shadow-xs space-y-4">
              <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-smile" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">General Dentistry</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Routine check-ups, preventive care, cleaning, and maintenance for long-term dental health.
              </p>
            </div>

            <div class="bg-white p-8 rounded-3xl border border-neutral-200 shadow-xs space-y-4">
              <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-activity" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">Dental Surgery</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Specialized dental surgical procedures performed with expert precision and patient comfort in focus.
              </p>
            </div>

            <div class="bg-white p-8 rounded-3xl border border-neutral-200 shadow-xs space-y-4">
              <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-heart-pulse" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">Consultation & Care</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Personalized consultations to discuss treatment options, oral hygiene guidance, and restorative care.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <span class="px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                Why Choose Us
              </span>
              <h2 class="text-3xl font-bold text-neutral-900">
                Trusted Dental Care in Clifton, Karachi
              </h2>
              <p class="text-neutral-600 leading-relaxed">
                Reviewers consistently highlight our dedication, expertise, and professional service quality. We prioritize your comfort and dental well-being.
              </p>
              <div class="pt-2">
                <a 
                  v-if="b?.phone"
                  :href="`tel:${b.phone}`"
                  class="inline-flex items-center gap-2 px-6 py-3 rounded-xl bg-(--brand) text-white font-medium hover:bg-(--brand-dark) transition-colors shadow-xs"
                >
                  <UIcon name="i-lucide-phone" class="size-4" />
                  <span>Call to Book Appointment</span>
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-6">
              <div class="p-6 rounded-2xl bg-neutral-50 border border-neutral-200 space-y-3">
                <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                  <UIcon name="i-lucide-star" class="size-5" />
                </div>
                <h3 class="font-bold text-neutral-900">5-Star Patient Rating</h3>
                <p class="text-sm text-neutral-600">Rated exceptionally well by patients for professional and reliable dental treatment.</p>
              </div>

              <div class="p-6 rounded-2xl bg-neutral-50 border border-neutral-200 space-y-3">
                <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                  <UIcon name="i-lucide-map-pin" class="size-5" />
                </div>
                <h3 class="font-bold text-neutral-900">Accessible Location</h3>
                <p class="text-sm text-neutral-600">Centrally located at Doctors Plaza near Do Talwar Roundabout, Clifton.</p>
              </div>

              <div class="p-6 rounded-2xl bg-neutral-50 border border-neutral-200 space-y-3">
                <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                  <UIcon name="i-lucide-clock" class="size-5" />
                </div>
                <h3 class="font-bold text-neutral-900">Flexible Schedule</h3>
                <p class="text-sm text-neutral-600">Open Monday to Saturday from 11:30 AM to 8:00 PM to fit your routine.</p>
              </div>

              <div class="p-6 rounded-2xl bg-neutral-50 border border-neutral-200 space-y-3">
                <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                  <UIcon name="i-lucide-user-check" class="size-5" />
                </div>
                <h3 class="font-bold text-neutral-900">Experienced Care</h3>
                <p class="text-sm text-neutral-600">Expert dental surgeon providing personalized patient attention.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-(--brand) text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-bold tracking-tight">
            Ready to Schedule Your Dental Visit?
          </h2>
          <p class="text-sky-100 max-w-2xl mx-auto text-lg">
            Contact Dr Mansur Ahmad's clinic today for expert consultation and professional dental care.
          </p>
          <div class="flex flex-wrap justify-center gap-4 pt-2">
            <a 
              v-if="b?.phone"
              :href="`tel:${b.phone}`"
              class="inline-flex items-center gap-2 px-8 py-4 rounded-xl bg-white text-(--brand-ink) font-semibold hover:bg-neutral-100 transition-colors shadow-md"
            >
              <UIcon name="i-lucide-phone-call" class="size-5" />
              <span>Call {{ b.phone }}</span>
            </a>
            <a 
              href="#contact"
              class="inline-flex items-center gap-2 px-8 py-4 rounded-xl bg-sky-900 text-white font-semibold hover:bg-sky-950 transition-colors shadow-md border border-sky-700"
            >
              <span>Send Message</span>
              <UIcon name="i-lucide-arrow-right" class="size-4" />
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 bg-neutral-50 border-b border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-4">
            <span class="px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              Patient Reviews
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold text-neutral-900">
              Selected Reviews
            </h2>
            <div class="flex items-center justify-center gap-2 pt-2">
              <div class="flex text-amber-500">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-amber-500" />
              </div>
              <span class="font-bold text-lg text-neutral-900">{{ b?.review_rating || '5.0' }} / 5.0</span>
              <span class="text-neutral-500">({{ b?.review_count || '5' }} total reviews)</span>
            </div>
          </div>

          <div v-if="Array.isArray(b?.user_reviews) && b.user_reviews.length > 0" class="grid grid-cols-1 md:grid-cols-2 gap-6">
            <div 
              v-for="(rev, idx) in b.user_reviews.slice(0, 6)" 
              :key="rev.review_id || idx"
              class="bg-white p-8 rounded-3xl border border-neutral-200 shadow-xs space-y-4 flex flex-col justify-between"
            >
              <div class="space-y-3">
                <div class="flex items-center justify-between">
                  <div class="flex text-amber-500">
                    <UIcon v-for="i in (rev.Rating || 5)" :key="i" name="i-lucide-star" class="size-4 fill-amber-500" />
                  </div>
                  <span class="text-xs text-neutral-400">{{ rev.When || 'Verified patient' }}</span>
                </div>
                <p class="text-neutral-700 italic">
                  "{{ rev.text_original || rev.Description || 'Excellent service and professional care.' }}"
                </p>
              </div>
              <div class="pt-4 border-t border-neutral-100 flex items-center justify-between text-sm">
                <span class="font-semibold text-neutral-900">{{ rev.Name || 'Patient' }}</span>
                <span class="text-xs text-neutral-400">Google Review</span>
              </div>
            </div>
          </div>
          <div v-else class="text-center text-neutral-500 py-8">
            No patient reviews available at the moment.
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <span class="px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                Schedule
              </span>
              <h2 class="text-3xl font-bold text-neutral-900">
                Opening Hours
              </h2>
              <p class="text-neutral-600 leading-relaxed">
                Visit our clinic during regular operational hours. We recommend calling ahead to confirm availability and schedule your appointment.
              </p>
              <div v-if="b?.phone" class="pt-2">
                <a 
                  :href="`tel:${b.phone}`"
                  class="inline-flex items-center gap-2 px-6 py-3 rounded-xl bg-(--brand) text-white font-medium hover:bg-(--brand-dark) transition-colors shadow-xs"
                >
                  <UIcon name="i-lucide-phone" class="size-4" />
                  <span>Call {{ b.phone }}</span>
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 bg-neutral-50 p-8 rounded-3xl border border-neutral-200">
              <h3 class="text-xl font-bold text-neutral-900 mb-6 flex items-center gap-2">
                <UIcon name="i-lucide-clock" class="size-5 text-(--brand)" />
                <span>Weekly Timings</span>
              </h3>
              
              <div v-if="b?.open_hours" class="space-y-3">
                <div 
                  v-for="(hoursList, dayName) in b.open_hours" 
                  :key="dayName"
                  class="flex justify-between items-center py-3 border-b border-neutral-200 text-sm"
                  :class="{ 'font-bold text-(--brand-ink) bg-sky-50/50 px-3 rounded-lg': todayName === dayName }"
                >
                  <span class="text-neutral-700 flex items-center gap-2">
                    {{ dayName }}
                    <span v-if="todayName === dayName" class="text-xs px-2 py-0.5 rounded-full bg-(--brand-soft) text-(--brand-ink)">Today</span>
                  </span>
                  <span class="text-neutral-900">
                    {{ Array.isArray(hoursList) ? hoursList.join(', ') : hoursList }}
                  </span>
                </div>
              </div>
              <div v-else class="text-neutral-500 text-sm">
                Hours information not currently available. Please contact us directly.
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 bg-neutral-50 border-t border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-4">
            <span class="px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              Location
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold text-neutral-900">
              Find Our Clinic
            </h2>
            <p class="text-neutral-600">
              {{ b?.address || 'Doctors Plaza, Clifton, Karachi, Pakistan' }}
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-stretch">
            <div class="lg:col-span-5 bg-white p-8 rounded-3xl border border-neutral-200 flex flex-col justify-between space-y-6">
              <div class="space-y-6">
                <h3 class="text-xl font-bold text-neutral-900">Contact Information</h3>
                <div class="space-y-4 text-sm text-neutral-700">
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                    <span>{{ b?.address || 'Doctors Plaza, Medilink, Plaza Building, First Floor, Do Talwar Roundabout, Main Clifton Road, Karachi' }}</span>
                  </div>
                  <div v-if="b?.phone" class="flex items-center gap-3">
                    <UIcon name="i-lucide-phone" class="size-5 text-(--brand) shrink-0" />
                    <a :href="`tel:${b.phone}`" class="hover:underline font-medium text-neutral-900">{{ b.phone }}</a>
                  </div>
                  <div v-if="b?.timezone" class="flex items-center gap-3">
                    <UIcon name="i-lucide-globe" class="size-5 text-(--brand) shrink-0" />
                    <span>Timezone: {{ b.timezone }}</span>
                  </div>
                </div>
              </div>

              <div class="pt-6 border-t border-neutral-100 flex flex-col gap-3">
                <a 
                  v-if="b?.phone"
                  :href="`tel:${b.phone}`"
                  class="flex items-center justify-center gap-2 w-full py-3 rounded-xl bg-(--brand) text-white font-medium hover:bg-(--brand-dark) transition-colors shadow-xs"
                >
                  <UIcon name="i-lucide-phone" class="size-4" />
                  <span>Call Clinic Now</span>
                </a>
                <a 
                  v-if="b?.latitude && b?.longitude"
                  :href="`https://www.google.com/maps/search/?api=1&query=${b.latitude},${b.longitude}`"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="flex items-center justify-center gap-2 w-full py-3 rounded-xl bg-white text-neutral-900 font-medium border border-neutral-300 hover:bg-neutral-50 transition-colors shadow-xs"
                >
                  <UIcon name="i-lucide-navigation" class="size-4" />
                  <span>Open in Google Maps</span>
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 bg-white rounded-3xl border border-neutral-200 overflow-hidden min-h-[400px]">
              <iframe 
                v-if="b?.latitude && b?.longitude"
                class="w-full h-full min-h-[400px] border-0"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                :src="`https://maps.google.com/maps?q=${b.latitude},${b.longitude}&z=15&output=embed`"
                title="Clinic Map Location"
              ></iframe>
              <div v-else class="w-full h-full min-h-[400px] flex items-center justify-center text-neutral-400 bg-neutral-100">
                Map location currently unavailable
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 bg-white">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-4">
            <span class="px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              FAQ
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold text-neutral-900">
              Frequently Asked Questions
            </h2>
            <p class="text-neutral-600">
              Common questions about our practice, location, and services.
            </p>
          </div>

          <div class="space-y-4">
            <details 
              v-for="(faq, idx) in faqs" 
              :key="idx"
              class="group bg-neutral-50 p-6 rounded-2xl border border-neutral-200 open:bg-white open:shadow-md transition-all"
            >
              <summary class="font-bold text-neutral-900 cursor-pointer flex justify-between items-center list-none">
                <span>{{ faq.q }}</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-neutral-600 text-sm leading-relaxed">
                {{ faq.a }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 bg-neutral-50 border-t border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-4">
            <span class="px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              Get in Touch
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold text-neutral-900">
              Contact Our Office
            </h2>
            <p class="text-neutral-600">
              Reach out via phone or send us a message using the form below.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            <div class="lg:col-span-5 bg-white p-8 rounded-3xl border border-neutral-200 space-y-6">
              <h3 class="text-xl font-bold text-neutral-900">Direct Contact</h3>
              <div class="space-y-4 text-sm text-neutral-700">
                <div class="flex items-start gap-3">
                  <div class="p-2 rounded-xl bg-neutral-100 text-neutral-700">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <strong class="block text-neutral-900">Address</strong>
                    <span class="text-neutral-600">{{ b?.address || 'Karachi, Pakistan' }}</span>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="p-2 rounded-xl bg-neutral-100 text-neutral-700">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <strong class="block text-neutral-900">Phone</strong>
                    <a v-if="b?.phone" :href="`tel:${b.phone}`" class="text-(--brand-ink) hover:underline font-medium">{{ b.phone }}</a>
                    <span v-else class="text-neutral-600">Not provided</span>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="p-2 rounded-xl bg-neutral-100 text-neutral-700">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div>
                    <strong class="block text-neutral-900">Working Hours</strong>
                    <span class="text-neutral-600">Mon - Sat: 11:30 AM – 8:00 PM</span>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7 bg-white p-8 sm:p-10 rounded-3xl border border-neutral-200 shadow-xs">
              <h3 class="text-xl font-bold text-neutral-900 mb-6">Send an Enquiry</h3>
              
              <form @submit.prevent="handleContactSubmit" class="space-y-6" novalidate>
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website-input">Website</label>
                  <input id="website-input" v-model="contactForm.website" type="text" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="contact-name" class="block text-sm font-medium text-neutral-700">Full Name <span class="text-red-500">*</span></label>
                    <input 
                      id="contact-name" 
                      v-model="contactForm.name" 
                      type="text" 
                      required 
                      maxlength="100"
                      autocomplete="name"
                      class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-neutral-900 text-sm"
                      placeholder="Your name"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="contact-email" class="block text-sm font-medium text-neutral-700">Email Address <span class="text-red-500">*</span></label>
                    <input 
                      id="contact-email" 
                      v-model="contactForm.email" 
                      type="email" 
                      required 
                      maxlength="254"
                      autocomplete="email"
                      class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-neutral-900 text-sm"
                      placeholder="your.email@example.com"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="contact-phone" class="block text-sm font-medium text-neutral-700">Phone Number (Optional)</label>
                  <input 
                    id="contact-phone" 
                    v-model="contactForm.phone" 
                    type="tel" 
                    maxlength="30"
                    autocomplete="tel"
                    class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-neutral-900 text-sm"
                    placeholder="Your phone number"
                  />
                </div>

                <div class="space-y-2">
                  <label for="contact-message" class="block text-sm font-medium text-neutral-700">Message <span class="text-red-500">*</span></label>
                  <textarea 
                    id="contact-message" 
                    v-model="contactForm.message" 
                    required 
                    rows="4"
                    maxlength="2000"
                    class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-neutral-900 text-sm"
                    placeholder="How can we help you?"
                  ></textarea>
                </div>

                <div class="space-y-3">
                  <button 
                    type="submit"
                    class="w-full py-4 px-6 rounded-xl bg-(--brand) text-white font-medium hover:bg-(--brand-dark) transition-colors shadow-xs flex items-center justify-center gap-2 cursor-pointer"
                  >
                    <UIcon name="i-lucide-send" class="size-4" />
                    <span>Send Enquiry via Email App</span>
                  </button>
                  <p class="text-xs text-neutral-500 text-center">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>

                <div v-if="formMessage" aria-live="polite" class="p-4 rounded-xl text-sm" :class="formStatus === 'error' ? 'bg-red-50 text-red-700 border border-red-200' : 'bg-sky-50 text-sky-800 border border-sky-200'">
                  {{ formMessage }}
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-neutral-900 text-white py-12 border-t border-neutral-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
          <div class="space-y-4 md:col-span-2">
            <h3 class="text-xl font-bold tracking-tight flex items-center gap-2">
              <UIcon name="i-lucide-stethoscope" class="size-6 text-(--brand)" />
              <span>{{ b?.title || 'Dr Mansur Ahmad' }}</span>
            </h3>
            <p class="text-neutral-400 text-sm max-w-md leading-relaxed">
              Professional dental surgery and clinical care services located in Karachi. Dedicated to patient health, comfort, and clinical excellence.
            </p>
          </div>

          <div class="space-y-3 text-sm">
            <h4 class="font-semibold text-white">Quick Links</h4>
            <ul class="space-y-2 text-neutral-400">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-3 text-sm">
            <h4 class="font-semibold text-white">Contact</h4>
            <ul class="space-y-2 text-neutral-400">
              <li v-if="b?.phone"><a :href="`tel:${b.phone}`" class="hover:text-white transition-colors">{{ b.phone }}</a></li>
              <li>{{ b?.complete_address?.city || 'Karachi' }}, {{ b?.complete_address?.country || 'Pakistan' }}</li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-neutral-800 text-center text-xs text-neutral-500">
          &copy; {{ new Date().getFullYear() }} {{ b?.title || 'Dr Mansur Ahmad' }}. All rights reserved.
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-neutral-200 p-4 pb-[calc(1rem+env(safe-area-inset-bottom))] flex gap-3 shadow-lg">
      <a 
        v-if="b?.phone"
        :href="`tel:${b.phone}`"
        class="flex-1 flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-(--brand) text-white font-medium text-sm shadow-xs"
      >
        <UIcon name="i-lucide-phone" class="size-4" />
        <span>Call</span>
      </a>
      <a 
        href="#contact"
        class="flex-1 flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-neutral-900 text-white font-medium text-sm shadow-xs"
      >
        <UIcon name="i-lucide-mail" class="size-4" />
        <span>Enquire</span>
      </a>
    </div>
  </div>
</template>
