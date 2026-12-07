<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value || {
  longitude: 67.03471809999999,
  title: "The 32 Dental & Aesthetics Clinic",
  categories: ["Dental clinic"],
  category: "Dental clinic",
  address: "Room 555, 5th Floor, C Block, The 32 Dental & Aesthetics Clinic, Doctors Plaza, Khayaban-e-Iqbal, near Do Talwar, Block 9 Clifton, Karachi, 75600, Pakistan",
  open_hours: {
    "Friday": ["2–10 PM"],
    "Monday": ["12–10 PM"],
    "Saturday": ["12–10 PM"],
    "Sunday": ["Closed"],
    "Thursday": ["12–10 PM"],
    "Tuesday": ["12–10 PM"],
    "Wednesday": ["12–10 PM"]
  },
  phone: "+92 308 8373333",
  plus_code: "R2CM+JV Clifton, Karachi, Pakistan",
  latitude: 24.8216197,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLerntuMVTrgbISXzwdNiefEo4t2kbaN_p_-RKRrlRPEzJB1Hn6q5r6g4iJkKoF6wxPQ55zBjzBz9n44Rnpgr6Zal6MWug_K-4VuWnC7FWUxPPqiYyiSWJZc5kfvx1R7ghVi1acZbUFjcw8=w408-h544-k-no",
  timezone: "Asia/Karachi",
  complete_address: {
    borough: "Block 9 Clifton",
    street: "Room 555, 5th Floor, C Block, Doctors Plaza, Khayaban-e-Iqbal, near Do Talwar",
    city: "Karachi",
    postal_code: "75600",
    state: "",
    country: "PK"
  },
  images: [],
  user_reviews: []
})

useSeoMeta({
  title: `${b.value?.title || 'Dental Clinic'} | ${b.value?.category || 'Healthcare'} in ${b.value?.complete_address?.city || 'Karachi'}`,
  description: `Professional dental and aesthetics care located at ${b.value?.address || 'Karachi'}. Open Monday through Saturday. Book an appointment or contact us today.`,
  ogTitle: `${b.value?.title || 'Dental Clinic'}`,
  ogDescription: `Professional dental and aesthetics care located in ${b.value?.complete_address?.city || 'Karachi'}.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${b.value?.title || 'Dental Clinic'}`,
  twitterDescription: `Professional dental and aesthetics care located in ${b.value?.complete_address?.city || 'Karachi'}.`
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

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSchemaOrg([
  defineLocalBusiness({
    name: b.value?.title || 'Dental Clinic',
    image: b.value?.thumbnail || undefined,
    telephone: b.value?.phone || undefined,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value?.complete_address?.street || b.value?.address || '',
      addressLocality: b.value?.complete_address?.city || 'Karachi',
      postalCode: b.value?.complete_address?.postal_code || '',
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: b.value?.latitude && (b.value?.longitude || b.value?.longtitude) ? {
      '@type': 'GeoCoordinates',
      latitude: b.value.latitude,
      longitude: b.value.longitude || b.value.longtitude
    } : undefined
  })
])

const mobileMenuOpen = ref(false)
const todayName = ref('')

onMounted(() => {
  try {
    const tz = b.value?.timezone || 'Asia/Karachi'
    const formatter = new Intl.DateTimeFormat('en-US', {
      timeZone: tz,
      weekday: 'long'
    })
    todayName.value = formatter.format(new Date())
  } catch {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    todayName.value = days[new Date().getDay()]
  }
})

const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})

const formStatus = ref<'idle' | 'success'>('idle')
const formError = ref('')

function handleContactSubmit() {
  formError.value = ''
  if (contactForm.value.website) {
    // Honeypot triggered silently
    formStatus.value = 'success'
    return
  }

  const name = contactForm.value.name.trim()
  const email = contactForm.value.email.trim()
  const message = contactForm.value.message.trim()

  if (!name || !email || !message) {
    formError.value = 'Please fill in all required fields.'
    return
  }

  if (name.length > 100 || email.length > 254 || message.length > 2000) {
    formError.value = 'One or more fields exceed the maximum length.'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailRegex.test(email)) {
    formError.value = 'Please provide a valid email address.'
    return
  }

  const recipient = '' // No direct email in data, use default or placeholder
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${contactForm.value.phone || 'Not provided'}\n\nMessage:\n${message}`)

  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  formStatus.value = 'success'
}
</script>

<template>
  <div class="min-h-dvh bg-white text-zinc-900 selection:bg-cyan-100 selection:text-cyan-900 font-sans antialiased" style="--brand: #0e7490; --brand-dark: #155e75; --brand-soft: #ecfeff; --brand-ink: #164e63;">
    <!-- Skip link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-cyan-900">
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-zinc-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="font-semibold text-lg tracking-tight text-zinc-900 flex items-center gap-2">
          <span class="size-8 rounded-lg bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold">32</span>
          <span class="truncate max-w-[240px] sm:max-w-md">{{ b?.title || 'Dental & Aesthetics Clinic' }}</span>
        </a>

        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-zinc-600">
          <a href="#about" class="hover:text-zinc-900 transition-colors">About</a>
          <a href="#services" class="hover:text-zinc-900 transition-colors">Services</a>
          <a href="#hours" class="hover:text-zinc-900 transition-colors">Hours</a>
          <a href="#location" class="hover:text-zinc-900 transition-colors">Location</a>
          <a href="#faq" class="hover:text-zinc-900 transition-colors">FAQ</a>
          <a href="#contact" class="hover:text-zinc-900 transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a v-if="b?.phone" :href="`tel:${b.phone}`" class="inline-flex items-center gap-2 text-sm font-medium text-zinc-900 bg-zinc-50 hover:bg-zinc-100 px-4 py-2.5 rounded-xl transition-colors border border-zinc-200">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            {{ b.phone }}
          </a>
          <a href="#contact" class="inline-flex items-center justify-center text-sm font-medium text-white bg-(--brand) hover:bg-(--brand-dark) px-5 py-2.5 rounded-xl transition-colors shadow-xs">
            Book Appointment
          </a>
        </div>

        <button
          type="button"
          class="md:hidden p-2 text-zinc-600 hover:text-zinc-900 rounded-lg"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <span class="sr-only">Open menu</span>
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile menu -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden bg-white border-b border-zinc-100 px-4 pt-2 pb-6 space-y-3">
        <a href="#about" class="block py-2 text-base font-medium text-zinc-600 hover:text-zinc-900" @click="mobileMenuOpen = false">About</a>
        <a href="#services" class="block py-2 text-base font-medium text-zinc-600 hover:text-zinc-900" @click="mobileMenuOpen = false">Services</a>
        <a href="#hours" class="block py-2 text-base font-medium text-zinc-600 hover:text-zinc-900" @click="mobileMenuOpen = false">Hours</a>
        <a href="#location" class="block py-2 text-base font-medium text-zinc-600 hover:text-zinc-900" @click="mobileMenuOpen = false">Location</a>
        <a href="#faq" class="block py-2 text-base font-medium text-zinc-600 hover:text-zinc-900" @click="mobileMenuOpen = false">FAQ</a>
        <a href="#contact" class="block py-2 text-base font-medium text-zinc-600 hover:text-zinc-900" @click="mobileMenuOpen = false">Contact</a>
        <div class="pt-4 flex flex-col gap-3">
          <a v-if="b?.phone" :href="`tel:${b.phone}`" class="flex items-center justify-center gap-2 text-sm font-medium text-zinc-900 bg-zinc-50 px-4 py-3 rounded-xl border border-zinc-200">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            {{ b.phone }}
          </a>
          <a href="#contact" class="flex items-center justify-center text-sm font-medium text-white bg-(--brand) px-4 py-3 rounded-xl shadow-xs" @click="mobileMenuOpen = false">
            Book Appointment
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative pt-12 pb-20 lg:pt-20 lg:pb-32 overflow-hidden bg-(--brand-soft)/30">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-sparkles" class="size-3.5" />
                {{ b?.category || 'Dental Clinic' }}
              </div>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-zinc-900 text-balance">
                {{ b?.title || 'Professional Dental & Aesthetics Care' }}
              </h1>
              <p class="text-lg text-zinc-600 max-w-2xl mx-auto lg:mx-0 text-pretty">
                Providing specialized dental and aesthetics services in {{ b?.complete_address?.borough || b?.complete_address?.city || 'Karachi' }}. Dedicated to professional care and patient comfort.
              </p>
              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-2">
                <a href="#contact" class="w-full sm:w-auto inline-flex items-center justify-center px-6 py-3.5 rounded-xl font-medium text-white bg-(--brand) hover:bg-(--brand-dark) shadow-xs transition-colors">
                  Book an Appointment
                </a>
                <a v-if="b?.phone" :href="`tel:${b.phone}`" class="w-full sm:w-auto inline-flex items-center justify-center px-6 py-3.5 rounded-xl font-medium text-zinc-700 bg-white hover:bg-zinc-50 border border-zinc-200 transition-colors">
                  <UIcon name="i-lucide-phone" class="size-4 mr-2 text-(--brand)" />
                  Call {{ b.phone }}
                </a>
              </div>
              <div class="pt-6 border-t border-zinc-200/60 flex flex-wrap items-center justify-center lg:justify-start gap-6 text-xs text-zinc-500 font-medium">
                <div class="flex items-center gap-1.5">
                  <UIcon name="i-lucide-map-pin" class="size-4 text-(--brand)" />
                  <span>{{ b?.complete_address?.city || 'Karachi' }}</span>
                </div>
                <div v-if="b?.complete_address?.street" class="flex items-center gap-1.5">
                  <UIcon name="i-lucide-building" class="size-4 text-(--brand)" />
                  <span>{{ b?.complete_address?.street }}</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="aspect-4/5 rounded-3xl overflow-hidden shadow-2xl bg-zinc-100 border border-zinc-200/60">
                  <img
                    v-if="b?.thumbnail"
                    :src="b.thumbnail"
                    :alt="b?.title || 'Clinic Image'"
                    class="w-full h-full object-cover"
                    loading="eager"
                    fetchpriority="high"
                    referrerpolicy="no-referrer"
                  />
                  <div v-else class="w-full h-full flex flex-col items-center justify-center p-8 text-zinc-400 bg-zinc-50">
                    <UIcon name="i-lucide-stethoscope" class="size-16 text-(--brand) mb-4 opacity-50" />
                    <span class="text-sm font-medium">{{ b?.title }}</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Section -->
      <section class="py-12 bg-white border-y border-zinc-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="p-6 rounded-2xl bg-zinc-50 border border-zinc-100">
              <div class="size-10 mx-auto mb-3 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-award" class="size-5" />
              </div>
              <h3 class="text-sm font-medium text-zinc-500">Specialty</h3>
              <p class="text-base font-semibold text-zinc-900 mt-1">{{ b?.category || 'Dental Clinic' }}</p>
            </div>
            <div class="p-6 rounded-2xl bg-zinc-50 border border-zinc-100">
              <div class="size-10 mx-auto mb-3 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-map-pin" class="size-5" />
              </div>
              <h3 class="text-sm font-medium text-zinc-500">Location</h3>
              <p class="text-base font-semibold text-zinc-900 mt-1 truncate">{{ b?.complete_address?.borough || b?.complete_address?.city || 'Karachi' }}</p>
            </div>
            <div class="p-6 rounded-2xl bg-zinc-50 border border-zinc-100">
              <div class="size-10 mx-auto mb-3 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-phone-call" class="size-5" />
              </div>
              <h3 class="text-sm font-medium text-zinc-500">Direct Line</h3>
              <p class="text-base font-semibold text-zinc-900 mt-1 truncate">{{ b?.phone || 'Available' }}</p>
            </div>
            <div class="p-6 rounded-2xl bg-zinc-50 border border-zinc-100">
              <div class="size-10 mx-auto mb-3 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-calendar-days" class="size-5" />
              </div>
              <h3 class="text-sm font-medium text-zinc-500">Schedule</h3>
              <p class="text-base font-semibold text-zinc-900 mt-1">Mon - Sat</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4">
            <h2 class="text-xs font-semibold tracking-wider text-(--brand) uppercase">About the Practice</h2>
            <p class="text-3xl font-bold tracking-tight text-zinc-900">Dedicated to your dental health and aesthetic well-being</p>
            <p class="text-zinc-600 text-lg leading-relaxed pt-2">
              Located conveniently in {{ b?.complete_address?.borough || b?.complete_address?.city || 'Karachi' }}, {{ b?.title || 'The 32 Dental & Aesthetics Clinic' }} offers professional clinical care tailored to your needs. Visit our modern facilities at Doctors Plaza on Khayaban-e-Iqbal.
            </p>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 lg:py-28 bg-zinc-50 border-t border-zinc-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-xs font-semibold tracking-wider text-(--brand) uppercase">Our Focus</h2>
            <p class="text-3xl font-bold tracking-tight text-zinc-900">Clinical & Aesthetic Services</p>
            <p class="text-zinc-600">Comprehensive professional services customized for every patient.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-8 max-w-4xl mx-auto">
            <div class="bg-white p-8 rounded-3xl border border-zinc-200/60 shadow-xs space-y-4">
              <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-activity" class="size-6" />
              </div>
              <h3 class="text-xl font-semibold text-zinc-900">Dental Care</h3>
              <p class="text-zinc-600 text-sm leading-relaxed">
                Professional dental consultations, examinations, and treatments delivered with precision and patient comfort in mind.
              </p>
            </div>

            <div class="bg-white p-8 rounded-3xl border border-zinc-200/60 shadow-xs space-y-4">
              <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-sparkle" class="size-6" />
              </div>
              <h3 class="text-xl font-semibold text-zinc-900">Aesthetics</h3>
              <p class="text-zinc-600 text-sm leading-relaxed">
                Specialized aesthetic treatments designed to enhance your natural look within a clinical environment.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 lg:py-28 bg-white border-t border-zinc-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-xs font-semibold tracking-wider text-(--brand) uppercase">Timing</h2>
            <p class="text-3xl font-bold tracking-tight text-zinc-900">Opening Hours</p>
            <p class="text-zinc-600">Plan your visit according to our weekly schedule.</p>
          </div>

          <div class="max-w-xl mx-auto bg-zinc-50 rounded-3xl p-6 sm:p-8 border border-zinc-200/60">
            <div class="space-y-4">
              <div
                v-for="(hoursList, day) in (b?.open_hours || {})"
                :key="day"
                class="flex items-center justify-between py-3 border-b border-zinc-200/60 last:border-0 text-sm"
                :class="{ 'font-bold text-(--brand)': day === todayName }"
              >
                <span class="text-zinc-700 flex items-center gap-2">
                  {{ day }}
                  <UBadge v-if="day === todayName" size="xs" color="primary" variant="subtle">Today</UBadge>
                </span>
                <span class="text-zinc-900">
                  {{ Array.isArray(hoursList) ? hoursList.join(', ') : hoursList }}
                </span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 lg:py-28 bg-zinc-50 border-t border-zinc-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-xs font-semibold tracking-wider text-(--brand) uppercase">Find Us</h2>
            <p class="text-3xl font-bold tracking-tight text-zinc-900">Clinic Location & Directions</p>
            <p class="text-zinc-600 max-w-lg mx-auto">{{ b?.address }}</p>
          </div>

          <div class="max-w-4xl mx-auto bg-white rounded-3xl overflow-hidden border border-zinc-200/60 shadow-xs">
            <div class="h-96 w-full bg-zinc-100">
              <iframe
                v-if="b?.latitude && (b?.longitude || b?.longtitude)"
                class="w-full h-full border-0"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                :src="`https://maps.google.com/maps?q=${b.latitude},${b.longitude || b.longtitude}&z=15&output=embed`"
                title="Clinic Location Map"
              ></iframe>
              <div v-else class="w-full h-full flex items-center justify-center text-zinc-400">
                Map location currently unavailable
              </div>
            </div>
            <div class="p-6 sm:p-8 flex flex-col sm:flex-row items-center justify-between gap-4">
              <div class="space-y-1 text-center sm:text-left">
                <h3 class="font-semibold text-zinc-900">Visit Doctors Plaza</h3>
                <p class="text-sm text-zinc-600">{{ b?.complete_address?.street || b?.address }}</p>
              </div>
              <a
                v-if="b?.latitude && (b?.longitude || b?.longtitude)"
                :href="`https://www.google.com/maps/dir/?api=1&destination=${b.latitude},${b.longitude || b.longtitude}`"
                target="_blank"
                rel="noopener noreferrer"
                class="inline-flex items-center justify-center px-5 py-2.5 rounded-xl text-sm font-medium text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors"
              >
                Get Directions
                <UIcon name="i-lucide-external-link" class="size-4 ml-2" />
              </a>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 lg:py-28 bg-white border-t border-zinc-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-xs font-semibold tracking-wider text-(--brand) uppercase">Questions</h2>
            <p class="text-3xl font-bold tracking-tight text-zinc-900">Frequently Asked Questions</p>
            <p class="text-zinc-600">Find answers regarding appointments, location, and services.</p>
          </div>

          <div class="max-w-3xl mx-auto space-y-4">
            <details class="group bg-zinc-50 rounded-2xl p-6 border border-zinc-200/60 open:bg-white transition-all">
              <summary class="flex justify-between items-center font-semibold text-zinc-900 cursor-pointer list-none">
                <span>What are your operating hours?</span>
                <span class="transition group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500" />
                </span>
              </summary>
              <p class="mt-4 text-zinc-600 text-sm leading-relaxed">
                We are open Monday through Saturday from 12 PM onwards (Fridays starting at 2 PM). We are closed on Sundays.
              </p>
            </details>

            <details class="group bg-zinc-50 rounded-2xl p-6 border border-zinc-200/60 open:bg-white transition-all">
              <summary class="flex justify-between items-center font-semibold text-zinc-900 cursor-pointer list-none">
                <span>Where is the clinic located?</span>
                <span class="transition group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500" />
                </span>
              </summary>
              <p class="mt-4 text-zinc-600 text-sm leading-relaxed">
                {{ b?.address || 'We are located at Doctors Plaza, Khayaban-e-Iqbal, near Do Talwar, Block 9 Clifton, Karachi.' }}
              </p>
            </details>

            <details class="group bg-zinc-50 rounded-2xl p-6 border border-zinc-200/60 open:bg-white transition-all">
              <summary class="flex justify-between items-center font-semibold text-zinc-900 cursor-pointer list-none">
                <span>How can I book an appointment?</span>
                <span class="transition group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500" />
                </span>
              </summary>
              <p class="mt-4 text-zinc-600 text-sm leading-relaxed">
                You can reach us directly at {{ b?.phone || 'our phone number' }} or fill out the contact form below to send an enquiry.
              </p>
            </details>

            <details class="group bg-zinc-50 rounded-2xl p-6 border border-zinc-200/60 open:bg-white transition-all">
              <summary class="flex justify-between items-center font-semibold text-zinc-900 cursor-pointer list-none">
                <span>What services do you offer?</span>
                <span class="transition group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500" />
                </span>
              </summary>
              <p class="mt-4 text-zinc-600 text-sm leading-relaxed">
                We offer professional dental care and aesthetic treatments tailored to individual patient requirements.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 lg:py-28 bg-zinc-50 border-t border-zinc-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-xs font-semibold tracking-wider text-(--brand) uppercase">Get in Touch</h2>
            <p class="text-3xl font-bold tracking-tight text-zinc-900">Contact Us</p>
            <p class="text-zinc-600">Reach out for inquiries or appointment bookings.</p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 max-w-5xl mx-auto items-start">
            <div class="lg:col-span-5 space-y-8 bg-white p-8 rounded-3xl border border-zinc-200/60 shadow-xs">
              <h3 class="text-xl font-semibold text-zinc-900">Clinic Information</h3>
              <div class="space-y-6 text-sm text-zinc-600">
                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <strong class="block text-zinc-900 mb-0.5">Address</strong>
                    <span>{{ b?.address }}</span>
                  </div>
                </div>

                <div v-if="b?.phone" class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <strong class="block text-zinc-900 mb-0.5">Phone</strong>
                    <a :href="`tel:${b.phone}`" class="hover:text-(--brand) transition-colors">{{ b.phone }}</a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div>
                    <strong class="block text-zinc-900 mb-0.5">Hours</strong>
                    <span>Mon - Sat: 12 PM - 10 PM (Fri from 2 PM)</span>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7 bg-white p-8 rounded-3xl border border-zinc-200/60 shadow-xs">
              <form @submit.prevent="handleContactSubmit" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input id="website" v-model="contactForm.website" type="text" tabindex="-1" autocomplete="off" />
                </div>

                <div v-if="formError" class="p-4 rounded-xl bg-red-50 border border-red-200 text-red-700 text-sm">
                  {{ formError }}
                </div>

                <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-emerald-50 border border-emerald-200 text-emerald-800 text-sm space-y-1" aria-live="polite">
                  <p class="font-semibold">Your email app should have opened.</p>
                  <p class="text-xs">If it did not open automatically, please contact us directly at our phone number.</p>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="block text-sm font-medium text-zinc-900">Your Name <span class="text-red-500">*</span></label>
                    <input
                      id="name"
                      v-model="contactForm.name"
                      type="text"
                      required
                      maxlength="100"
                      autocomplete="name"
                      class="w-full px-4 py-3 rounded-xl border border-zinc-200 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-sm"
                      placeholder="John Doe"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="email" class="block text-sm font-medium text-zinc-900">Email Address <span class="text-red-500">*</span></label>
                    <input
                      id="email"
                      v-model="contactForm.email"
                      type="email"
                      required
                      maxlength="254"
                      autocomplete="email"
                      class="w-full px-4 py-3 rounded-xl border border-zinc-200 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-sm"
                      placeholder="john@example.com"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="block text-sm font-medium text-zinc-900">Phone Number (Optional)</label>
                  <input
                    id="phone"
                    v-model="contactForm.phone"
                    type="tel"
                    maxlength="30"
                    autocomplete="tel"
                    class="w-full px-4 py-3 rounded-xl border border-zinc-200 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-sm"
                    placeholder="+92 ..."
                  />
                </div>

                <div class="space-y-2">
                  <label for="message" class="block text-sm font-medium text-zinc-900">Message <span class="text-red-500">*</span></label>
                  <textarea
                    id="message"
                    v-model="contactForm.message"
                    required
                    rows="4"
                    maxlength="2000"
                    class="w-full px-4 py-3 rounded-xl border border-zinc-200 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-sm resize-y"
                    placeholder="Please let us know how we can help you..."
                  ></textarea>
                </div>

                <button
                  type="submit"
                  class="w-full py-3.5 px-6 rounded-xl font-medium text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-xs"
                >
                  Send Message via Email App
                </button>

                <p class="text-xs text-zinc-500 text-center">
                  This form opens your email app with your message ready to send.
                </p>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-zinc-900 text-zinc-400 py-16 border-t border-zinc-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
          <div class="md:col-span-2 space-y-4">
            <span class="text-lg font-semibold text-white tracking-tight">{{ b?.title || 'Dental Clinic' }}</span>
            <p class="text-sm text-zinc-400 max-w-sm">
              Professional dental and aesthetics care in {{ b?.complete_address?.borough || b?.complete_address?.city || 'Karachi' }}.
            </p>
          </div>

          <div class="space-y-4">
            <h4 class="text-sm font-semibold text-white uppercase tracking-wider">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <h4 class="text-sm font-semibold text-white uppercase tracking-wider">Contact</h4>
            <ul class="space-y-2 text-sm">
              <li v-if="b?.phone">
                <a :href="`tel:${b.phone}`" class="hover:text-white transition-colors">{{ b.phone }}</a>
              </li>
              <li class="text-zinc-500 text-xs leading-relaxed">{{ b?.address }}</li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-zinc-800 text-xs flex flex-col sm:flex-row items-center justify-between gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ b?.title || 'Dental Clinic' }}. All rights reserved.</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-zinc-200 p-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] flex items-center gap-3">
      <a
        v-if="b?.phone"
        :href="`tel:${b.phone}`"
        class="flex-1 inline-flex items-center justify-center gap-2 py-3 px-4 rounded-xl font-medium text-zinc-900 bg-zinc-100 border border-zinc-200 text-sm"
      >
        <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
        Call Us
      </a>
      <a
        href="#contact"
        class="flex-1 inline-flex items-center justify-center gap-2 py-3 px-4 rounded-xl font-medium text-white bg-(--brand) text-sm shadow-xs"
      >
        <UIcon name="i-lucide-calendar" class="size-4" />
        Book Now
      </a>
    </div>
  </div>
</template>
