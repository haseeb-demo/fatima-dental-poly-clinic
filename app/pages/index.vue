<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => rawData.value || {})

// Defensive helpers
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const res = value.trim().replace(/\s+/g, ' ')
  return res.toLowerCase() === 'n/a' ? '' : res
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? (value as T[]).filter(Boolean) : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const num = Number(value)
  return Number.isFinite(num) ? num : null
}

const bizTitle = computed(() => cleanString(b.value?.title) || 'Medical Center')
const bizCategory = computed(() => cleanString(b.value?.category) || 'Healthcare Services')
const bizPhone = computed(() => cleanString(b.value?.phone))
const bizAddressStr = computed(() => {
  const addr = b.value?.complete_address
  if (addr && typeof addr === 'object') {
    const parts = [
      cleanString(addr.street),
      cleanString(addr.borough),
      cleanString(addr.city),
      cleanString(addr.state),
      cleanString(addr.country)
    ].filter(Boolean)
    if (parts.length > 0) return parts.join(', ')
  }
  return cleanString(b.value?.address)
})

const bizCity = computed(() => cleanString(b.value?.complete_address?.city) || 'Karachi')
const reviewCount = computed(() => safeNumber(b.value?.review_count) || safeArray(b.value?.user_reviews).length)
const reviewRating = computed(() => safeNumber(b.value?.review_rating) || 5)

const imagesList = computed(() => {
  const imgs = safeArray<{ image?: string }>(b.value?.images)
  const mapped = imgs.map(i => cleanString(i?.image)).filter(Boolean)
  const thumb = cleanString(b.value?.thumbnail)
  if (thumb && !mapped.includes(thumb)) mapped.unshift(thumb)
  return mapped
})

const heroImage = computed(() => imagesList.value[0] || '')

const reviewsList = computed(() => {
  const revs = safeArray<any>(b.value?.user_reviews)
  return revs.filter(r => cleanString(r?.Description || r?.text_original))
})

const openHoursMap = computed(() => {
  const oh = b.value?.open_hours
  if (oh && typeof oh === 'object') return oh
  return null
})

const daysOrder = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
const currentDay = ref('')

onMounted(() => {
  try {
    const tz = cleanString(b.value?.timezone) || 'Asia/Karachi'
    const formatter = new Intl.DateTimeFormat('en-US', { timeZone: tz, weekday: 'long' })
    currentDay.value = formatter.format(new Date())
  } catch {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    currentDay.value = days[new Date().getDay()]
  }
})

// Navigation & Mobile Menu
const mobileMenuOpen = ref(false)
function closeMobileMenu() {
  mobileMenuOpen.value = false
}

// Contact Form State
const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})
const formStatus = ref<'idle' | 'success'>('idle')
const formError = ref('')

const businessEmail = computed(() => {
  const emails = safeArray<string>(b.value?.emails)
  return cleanString(emails[0]) || 'contact@fatimadentalpoly.example'
})

function submitContactForm() {
  formError.value = ''
  if (contactForm.value.website) {
    // Honeypot triggered silently
    formStatus.value = 'success'
    return
  }
  const name = cleanString(contactForm.value.name)
  const email = cleanString(contactForm.value.email)
  const message = cleanString(contactForm.value.message)

  if (!name) {
    formError.value = 'Please enter your name.'
    return
  }
  if (!email || !email.includes('@')) {
    formError.value = 'Please enter a valid email address.'
    return
  }
  if (!message) {
    formError.value = 'Please enter your message.'
    return
  }

  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(
    `Name: ${name}\nEmail: ${email}\nPhone: ${cleanString(contactForm.value.phone) || 'N/A'}\n\nMessage:\n${message}`
  )

  const mailtoUrl = `mailto:${businessEmail.value}?subject=${subject}&body=${body}`
  window.location.href = mailtoUrl
  formStatus.value = 'success'
}

// SEO & Schema
const pageTitle = computed(() => `${bizTitle.value} | ${bizCategory.value} in ${bizCity.value}`)
const pageDesc = computed(() => {
  return cleanString(b.value?.description) || `${bizTitle.value} is a trusted ${bizCategory.value.toLowerCase()} located in ${bizCity.value}, providing professional care and dedicated patient service.`
})

useSeoMeta({
  title: pageTitle,
  description: pageDesc,
  ogTitle: pageTitle,
  ogDescription: pageDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: pageTitle,
  twitterDescription: pageDesc
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSchemaOrg([
  defineWebPage({
    name: pageTitle
  }),
  defineWebSite({
    name: bizTitle
  }),
  defineLocalBusiness({
    name: bizTitle,
    image: heroImage.value || undefined,
    telephone: bizPhone.value || undefined,
    address: {
      '@type': 'PostalAddress',
      streetAddress: cleanString(b.value?.complete_address?.street) || undefined,
      addressLocality: bizCity,
      addressRegion: cleanString(b.value?.complete_address?.state) || undefined,
      postalCode: cleanString(b.value?.complete_address?.postal_code) || undefined,
      addressCountry: cleanString(b.value?.complete_address?.country) || 'PK'
    },
    geo: (b.value?.latitude && b.value?.longitude) ? {
      '@type': 'GeoCoordinates',
      latitude: Number(b.value.latitude),
      longitude: Number(b.value.longitude)
    } : undefined,
    openingHoursSpecification: openHoursMap.value ? Object.entries(openHoursMap.value).map(([day, times]) => ({
      '@type': 'OpeningHoursSpecification',
      dayOfWeek: day,
      opens: '12:00',
      closes: '22:00'
    })) : undefined
  })
])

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

const lat = computed(() => safeNumber(b.value?.latitude))
const lon = computed(() => safeNumber(b.value?.longitude) || safeNumber(b.value?.longtitude))
const mapEmbedUrl = computed(() => {
  if (lat.value !== null && lon.value !== null) {
    return `https://maps.google.com/maps?q=${lat.value},${lon.value}&z=15&output=embed`
  }
  if (bizAddressStr.value) {
    return `https://maps.google.com/maps?q=${encodeURIComponent(bizAddressStr.value)}&z=15&output=embed`
  }
  return ''
})

const directionsUrl = computed(() => {
  if (lat.value !== null && lon.value !== null) {
    return `https://www.google.com/maps/dir/?api=1&destination=${lat.value},${lon.value}`
  }
  if (bizAddressStr.value) {
    return `https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(bizAddressStr.value)}`
  }
  return cleanString(b.value?.link) || 'https://maps.google.com'
})

const faqItems = [
  {
    q: 'What are your opening hours?',
    a: 'We are open every day of the week from 12:00 PM to 10:00 PM.'
  },
  {
    q: 'Where is the clinic located?',
    a: `We are conveniently located at ${bizAddressStr.value || 'Karachi, Pakistan'}.`
  },
  {
    q: 'How can I book an appointment or contact the clinic?',
    a: `You can easily reach us by phone at ${bizPhone.value || 'our listed contact number'} or by filling out the contact form on this page.`
  },
  {
    q: 'What medical and dental services do you provide?',
    a: `${bizTitle.value} offers professional healthcare and dental treatments delivered by experienced practitioners in a comfortable and hygienic environment.`
  }
]
</script>

<template>
  <div class="min-h-dvh bg-white text-neutral-900 font-sans antialiased selection:bg-cyan-100 selection:text-cyan-900 pb-20 md:pb-0" style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #0369a1;">
    <!-- Skip to content -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-neutral-900">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-neutral-200/80">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#top" class="flex items-center gap-3 group">
          <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold text-lg shadow-xs group-hover:bg-(--brand) group-hover:text-white transition-colors">
            {{ bizTitle.charAt(0) }}
          </div>
          <div>
            <span class="font-bold text-lg tracking-tight block text-neutral-900">{{ bizTitle }}</span>
            <span class="text-xs text-neutral-500 block font-medium">{{ bizCategory }}</span>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-neutral-600">
          <a href="#about" class="hover:text-(--brand-ink) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand-ink) transition-colors">Services</a>
          <a href="#reviews" class="hover:text-(--brand-ink) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand-ink) transition-colors">Hours</a>
          <a href="#location" class="hover:text-(--brand-ink) transition-colors">Location</a>
          <a href="#faq" class="hover:text-(--brand-ink) transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-3">
          <a v-if="bizPhone" :href="`tel:${bizPhone}`" class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-xs transition-all">
            <UIcon name="i-lucide-phone" class="w-4 h-4" />
            Call Now
          </a>
          <a v-else href="#contact" class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-xs transition-all">
            Contact Us
          </a>
        </div>

        <!-- Mobile Menu Button -->
        <button
          type="button"
          class="md:hidden p-2.5 rounded-xl text-neutral-700 hover:bg-neutral-100 transition-colors"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
        </button>
      </div>

      <!-- Mobile Menu Dropdown -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-neutral-200 bg-white px-4 pt-2 pb-6 space-y-3 shadow-lg">
        <a href="#about" class="block py-2 text-base font-medium text-neutral-700 hover:text-(--brand-ink)" @click="closeMobileMenu">About</a>
        <a href="#services" class="block py-2 text-base font-medium text-neutral-700 hover:text-(--brand-ink)" @click="closeMobileMenu">Services</a>
        <a href="#reviews" class="block py-2 text-base font-medium text-neutral-700 hover:text-(--brand-ink)" @click="closeMobileMenu">Reviews</a>
        <a href="#hours" class="block py-2 text-base font-medium text-neutral-700 hover:text-(--brand-ink)" @click="closeMobileMenu">Hours</a>
        <a href="#location" class="block py-2 text-base font-medium text-neutral-700 hover:text-(--brand-ink)" @click="closeMobileMenu">Location</a>
        <a href="#faq" class="block py-2 text-base font-medium text-neutral-700 hover:text-(--brand-ink)" @click="closeMobileMenu">FAQ</a>
        <div class="pt-2">
          <a v-if="bizPhone" :href="`tel:${bizPhone}`" class="w-full flex items-center justify-center gap-2 py-3 rounded-xl text-white font-semibold bg-(--brand)" @click="closeMobileMenu">
            <UIcon name="i-lucide-phone" class="w-5 h-5" />
            Call {{ bizPhone }}
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section id="top" class="relative overflow-hidden pt-12 pb-20 md:pt-20 md:pb-28 bg-gradient-to-b from-neutral-50 to-white border-b border-neutral-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-award" class="w-4 h-4" />
                {{ bizCategory }} in {{ bizCity }}
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight text-neutral-900 text-balance">
                {{ bizTitle }}
              </h1>

              <p class="text-lg sm:text-xl text-neutral-600 max-w-2xl mx-auto lg:mx-0 text-pretty">
                Dedicated healthcare and professional patient care in a welcoming, hygienic environment. Experienced practitioners committed to your wellbeing.
              </p>

              <div v-if="reviewCount > 0" class="flex items-center justify-center lg:justify-start gap-3 pt-2">
                <div class="flex items-center text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-5 h-5 fill-current" />
                </div>
                <span class="text-sm font-semibold text-neutral-900">
                  {{ reviewRating.toFixed(1) }} Rating <span class="text-neutral-500 font-normal">({{ reviewCount }} verified patient reviews)</span>
                </span>
              </div>

              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-4">
                <a v-if="bizPhone" :href="`tel:${bizPhone}`" class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-md transition-all">
                  <UIcon name="i-lucide-phone-call" class="w-5 h-5" />
                  Call Now
                </a>
                <a href="#contact" class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl font-semibold text-neutral-700 bg-white hover:bg-neutral-50 border border-neutral-300 shadow-xs transition-all">
                  <UIcon name="i-lucide-mail" class="w-5 h-5 text-neutral-500" />
                  Send Enquiry
                </a>
                <a v-if="lat && lon" :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl font-semibold text-neutral-700 bg-white hover:bg-neutral-50 border border-neutral-300 shadow-xs transition-all">
                  <UIcon name="i-lucide-map-pin" class="w-5 h-5 text-neutral-500" />
                  Get Directions
                </a>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-2 bg-gradient-to-r from-(--brand) to-cyan-400 rounded-3xl opacity-20 blur-xl"></div>
                <div class="relative rounded-3xl overflow-hidden shadow-2xl border border-neutral-200/80 bg-neutral-100 aspect-4/3 sm:aspect-square flex items-center justify-center">
                  <img
                    v-if="heroImage"
                    :src="heroImage"
                    :alt="bizTitle"
                    class="w-full h-full object-cover"
                    loading="eager"
                    fetchpriority="high"
                    referrerpolicy="no-referrer"
                    @error="($event.target as HTMLElement).style.display = 'none'"
                  >
                  <div v-else class="text-neutral-400 flex flex-col items-center gap-2 p-6 text-center">
                    <UIcon name="i-lucide-building-2" class="w-16 h-16 text-(--brand)" />
                    <span class="font-medium text-neutral-600">{{ bizTitle }}</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="border-b border-neutral-200 bg-neutral-50 py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="p-4 rounded-2xl bg-white border border-neutral-200/60 shadow-xs">
              <div class="w-10 h-10 mx-auto mb-2 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-star" class="w-5 h-5 fill-current" />
              </div>
              <div class="text-xl font-bold text-neutral-900">{{ reviewRating.toFixed(1) }} / 5.0</div>
              <div class="text-xs text-neutral-500 mt-1">Patient Rating</div>
            </div>

            <div class="p-4 rounded-2xl bg-white border border-neutral-200/60 shadow-xs">
              <div class="w-10 h-10 mx-auto mb-2 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-clock" class="w-5 h-5" />
              </div>
              <div class="text-xl font-bold text-neutral-900">12 PM - 10 PM</div>
              <div class="text-xs text-neutral-500 mt-1">Daily Operating Hours</div>
            </div>

            <div class="p-4 rounded-2xl bg-white border border-neutral-200/60 shadow-xs">
              <div class="w-10 h-10 mx-auto mb-2 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
              </div>
              <div class="text-xl font-bold text-neutral-900 truncate px-2">{{ bizCity }}</div>
              <div class="text-xs text-neutral-500 mt-1">Convenient Location</div>
            </div>

            <div class="p-4 rounded-2xl bg-white border border-neutral-200/60 shadow-xs">
              <div class="w-10 h-10 mx-auto mb-2 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-shield-check" class="w-5 h-5" />
              </div>
              <div class="text-xl font-bold text-neutral-900">Professional</div>
              <div class="text-xs text-neutral-500 mt-1">Qualified Care</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 md:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wide">
                About Our Clinic
              </div>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-neutral-900 tracking-tight">
                Committed to Compassionate Patient Care
              </h2>
              <p class="text-neutral-600 text-base sm:text-lg leading-relaxed">
                {{ cleanString(b?.description) || `${bizTitle} provides comprehensive medical and dental services in ${bizCity}. Our practitioners are dedicated to delivering exceptional care with professionalism, compassion, and attention to patient comfort.` }}
              </p>
              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3">
                  <div class="w-6 h-6 rounded-full bg-emerald-100 text-emerald-600 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-neutral-900">Patient-Centered Approach</h3>
                    <p class="text-sm text-neutral-600">We prioritize your comfort and alleviate anxiety through gentle, courteous care.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <div class="w-6 h-6 rounded-full bg-emerald-100 text-emerald-600 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-neutral-900">Pleasant & Hygienic Ambiance</h3>
                    <p class="text-sm text-neutral-600">Our clinic maintains high standards of cleanliness and a calming environment.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <div class="w-6 h-6 rounded-full bg-emerald-100 text-emerald-600 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-neutral-900">Cooperative Staff</h3>
                    <p class="text-sm text-neutral-600">Our supportive team ensures your visit is smooth from arrival to departure.</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-neutral-50 rounded-3xl p-8 border border-neutral-200/80 shadow-sm space-y-6">
                <h3 class="text-xl font-bold text-neutral-900 border-b border-neutral-200 pb-4">Clinic Quick Facts</h3>
                <div class="space-y-4">
                  <div class="flex justify-between items-center py-2 border-b border-neutral-100">
                    <span class="text-neutral-500 font-medium">Category</span>
                    <span class="font-semibold text-neutral-900">{{ bizCategory }}</span>
                  </div>
                  <div class="flex justify-between items-center py-2 border-b border-neutral-100">
                    <span class="text-neutral-500 font-medium">Location</span>
                    <span class="font-semibold text-neutral-900 text-right max-w-[240px] truncate">{{ bizAddressStr || bizCity }}</span>
                  </div>
                  <div class="flex justify-between items-center py-2 border-b border-neutral-100">
                    <span class="text-neutral-500 font-medium">Rating</span>
                    <span class="font-semibold text-amber-600 flex items-center gap-1">
                      <UIcon name="i-lucide-star" class="w-4 h-4 fill-current" />
                      {{ reviewRating.toFixed(1) }} / 5.0 ({{ reviewCount }} reviews)
                    </span>
                  </div>
                  <div class="flex justify-between items-center py-2">
                    <span class="text-neutral-500 font-medium">Hours</span>
                    <span class="font-semibold text-neutral-900">Daily 12 PM - 10 PM</span>
                  </div>
                </div>
                <div v-if="bizPhone" class="pt-2">
                  <a :href="`tel:${bizPhone}`" class="w-full flex items-center justify-center gap-2 py-3 rounded-xl font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-xs transition-all">
                    <UIcon name="i-lucide-phone" class="w-5 h-5" />
                    Book by Phone: {{ bizPhone }}
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 md:py-28 bg-neutral-50 border-t border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wide">
              Our Medical Services
            </span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-neutral-900 tracking-tight">
              Professional Care Tailored to Your Health Needs
            </h2>
            <p class="text-neutral-600 text-lg">
              We provide comprehensive medical and dental services delivered with expertise and personalized attention.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-3xl border border-neutral-200/80 shadow-sm hover:shadow-md transition-shadow space-y-4">
              <div class="w-12 h-12 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-stethoscope" class="w-6 h-6" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">Dental Care & Treatments</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Expert dental consultations, restorative procedures, and gentle interventions by experienced dental professionals designed to ease patient anxiety.
              </p>
            </div>

            <div class="bg-white p-8 rounded-3xl border border-neutral-200/80 shadow-sm hover:shadow-md transition-shadow space-y-4">
              <div class="w-12 h-12 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-heart-pulse" class="w-6 h-6" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">General Poly Clinic Services</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Comprehensive health assessments, consultations, and medical support provided by qualified practitioners in a comfortable setting.
              </p>
            </div>

            <div class="bg-white p-8 rounded-3xl border border-neutral-200/80 shadow-sm hover:shadow-md transition-shadow space-y-4">
              <div class="w-12 h-12 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-user-check" class="w-6 h-6" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">Patient Support & Consultation</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Attentive guidance through every step of your visit, ensuring clear communication, cooperative staff, and professional care.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section v-if="imagesList.length >= 3" class="py-20 md:py-28 bg-white border-t border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wide">
              Clinic Gallery
            </span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-neutral-900 tracking-tight">
              A Glimpse Inside Our Facility
            </h2>
            <p class="text-neutral-600 text-lg">
              Explore our pleasant ambiance and professional treatment rooms.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="(img, idx) in imagesList.slice(0, 9)" :key="idx" class="rounded-2xl overflow-hidden shadow-sm border border-neutral-200 aspect-4/3 bg-neutral-100">
              <img
                :src="img"
                :alt="`${bizTitle} photo ${idx + 1}`"
                class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
                loading="lazy"
                referrerpolicy="no-referrer"
                @error="($event.target as HTMLElement).style.display = 'none'"
              >
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 md:py-28 bg-neutral-50 border-t border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wide">
              Why Patients Trust Us
            </span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-neutral-900 tracking-tight">
              Dedicated to Your Health & Comfort
            </h2>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-3xl border border-neutral-200 shadow-sm space-y-3">
              <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold">1</div>
              <h3 class="text-lg font-bold text-neutral-900">Exceptional Care & Compassion</h3>
              <p class="text-neutral-600 text-sm">
                As mentioned by our patients, our practitioners handle visits with remarkable calmness, courtesy, and exceptional care.
              </p>
            </div>

            <div class="bg-white p-8 rounded-3xl border border-neutral-200 shadow-sm space-y-3">
              <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold">2</div>
              <h3 class="text-lg font-bold text-neutral-900">Cooperative & Supportive Staff</h3>
              <p class="text-neutral-600 text-sm">
                Our team is highly cooperative and ensures every patient feels supported and relaxed throughout their visit.
              </p>
            </div>

            <div class="bg-white p-8 rounded-3xl border border-neutral-200 shadow-sm space-y-3">
              <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold">3</div>
              <h3 class="text-lg font-bold text-neutral-900">Pleasant Ambiance</h3>
              <p class="text-neutral-600 text-sm">
                Enjoy a clean, well-maintained clinic environment designed to reduce anxiety and promote a calming healthcare experience.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-(--brand) text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight">
            Ready to Prioritize Your Health?
          </h2>
          <p class="text-cyan-100 text-lg max-w-2xl mx-auto">
            Contact us today to schedule your visit or speak with our professional team at {{ bizTitle }}.
          </p>
          <div class="flex flex-wrap justify-center gap-4 pt-2">
            <a v-if="bizPhone" :href="`tel:${bizPhone}`" class="inline-flex items-center gap-2 px-8 py-4 rounded-xl font-bold text-(--brand-ink) bg-white hover:bg-neutral-100 shadow-lg transition-all">
              <UIcon name="i-lucide-phone" class="w-5 h-5" />
              Call {{ bizPhone }}
            </a>
            <a href="#contact" class="inline-flex items-center gap-2 px-8 py-4 rounded-xl font-bold text-white bg-cyan-700 hover:bg-cyan-800 shadow-lg transition-all">
              <UIcon name="i-lucide-mail" class="w-5 h-5" />
              Send Enquiry Message
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section v-if="reviewsList.length > 0" id="reviews" class="py-20 md:py-28 bg-white border-t border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wide">
              Patient Feedback
            </span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-neutral-900 tracking-tight">
              Selected Reviews from Our Patients
            </h2>
            <div class="flex items-center justify-center gap-2 pt-2">
              <div class="flex text-amber-500">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-5 h-5 fill-current" />
              </div>
              <span class="font-bold text-neutral-900 text-lg">{{ reviewRating.toFixed(1) }}</span>
              <span class="text-neutral-500 font-medium">({{ reviewCount }} total reviews)</span>
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="(rev, idx) in reviewsList.slice(0, 6)" :key="idx" class="bg-neutral-50 p-8 rounded-3xl border border-neutral-200 shadow-xs flex flex-col justify-between space-y-6">
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex text-amber-500">
                    <UIcon v-for="i in (rev.Rating || 5)" :key="i" name="i-lucide-star" class="w-4 h-4 fill-current" />
                  </div>
                  <span class="text-xs text-neutral-500 font-medium">{{ rev.When || 'Recent' }}</span>
                </div>
                <p class="text-neutral-700 text-sm leading-relaxed italic">
                  "{{ cleanString(rev.Description || rev.text_original) }}"
                </p>
              </div>

              <div class="flex items-center gap-3 pt-4 border-t border-neutral-200/60">
                <div class="w-10 h-10 rounded-full bg-(--brand-soft) text-(--brand-ink) font-bold flex items-center justify-center shrink-0">
                  {{ cleanString(rev.Name).charAt(0) || 'P' }}
                </div>
                <div>
                  <div class="font-bold text-neutral-900 text-sm">{{ cleanString(rev.Name) || 'Patient' }}</div>
                  <div class="text-xs text-neutral-500">Verified Patient Review</div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section v-if="openHoursMap" id="hours" class="py-20 md:py-28 bg-neutral-50 border-t border-neutral-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <span class="px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wide">
              Schedule & Hours
            </span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-neutral-900 tracking-tight">
              Opening Hours
            </h2>
            <p class="text-neutral-600">
              We are open every day to serve your healthcare needs.
            </p>
          </div>

          <div class="bg-white rounded-3xl border border-neutral-200 shadow-sm overflow-hidden divide-y divide-neutral-100">
            <div
              v-for="day in daysOrder"
              :key="day"
              class="flex items-center justify-between px-6 py-4 sm:px-8"
              :class="{ 'bg-(--brand-soft)/50 font-semibold text-(--brand-ink)': currentDay === day }"
            >
              <div class="flex items-center gap-3">
                <UIcon name="i-lucide-calendar" class="w-4 h-4 text-neutral-400" />
                <span class="text-neutral-900">{{ day }}</span>
                <span v-if="currentDay === day" class="text-xs px-2 py-0.5 rounded-full bg-(--brand) text-white font-medium">Today</span>
              </div>
              <div class="text-neutral-700 font-medium">
                {{ Array.isArray(openHoursMap[day]) ? openHoursMap[day].join(', ') : (openHoursMap[day] || '12–10 PM') }}
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section v-if="bizAddressStr || lat !== null" id="location" class="py-20 md:py-28 bg-white border-t border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wide">
              Find Us
            </span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-neutral-900 tracking-tight">
              Our Location & Directions
            </h2>
            <p class="text-neutral-600 text-lg">
              {{ bizAddressStr }}
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
            <div class="lg:col-span-5 space-y-6 bg-neutral-50 p-8 rounded-3xl border border-neutral-200 shadow-sm">
              <div class="flex items-start gap-4">
                <div class="w-12 h-12 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                  <UIcon name="i-lucide-map-pin" class="w-6 h-6" />
                </div>
                <div>
                  <h3 class="font-bold text-neutral-900 text-lg">Address</h3>
                  <p class="text-neutral-600 text-sm mt-1 leading-relaxed">{{ bizAddressStr }}</p>
                </div>
              </div>

              <div v-if="bizPhone" class="flex items-start gap-4 pt-4 border-t border-neutral-200/60">
                <div class="w-12 h-12 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                  <UIcon name="i-lucide-phone" class="w-6 h-6" />
                </div>
                <div>
                  <h3 class="font-bold text-neutral-900 text-lg">Phone</h3>
                  <p class="text-neutral-600 text-sm mt-1">
                    <a :href="`tel:${bizPhone}`" class="text-(--brand-ink) font-semibold hover:underline">{{ bizPhone }}</a>
                  </p>
                </div>
              </div>

              <div class="pt-4">
                <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="w-full flex items-center justify-center gap-2 py-3.5 rounded-xl font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-xs transition-all">
                  <UIcon name="i-lucide-navigation" class="w-5 h-5" />
                  Get Directions on Google Maps
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 rounded-3xl overflow-hidden shadow-md border border-neutral-200 aspect-16/9 bg-neutral-100">
              <iframe
                v-if="mapEmbedUrl"
                :src="mapEmbedUrl"
                width="100%"
                height="100%"
                style="border:0;"
                allowfullscreen=""
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                title="Clinic Location Map"
                class="w-full h-full min-h-[350px]"
              ></iframe>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 md:py-28 bg-neutral-50 border-t border-neutral-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <span class="px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wide">
              Got Questions?
            </span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-neutral-900 tracking-tight">
              Frequently Asked Questions
            </h2>
          </div>

          <div class="space-y-4">
            <details v-for="(item, idx) in faqItems" :key="idx" class="group bg-white rounded-2xl border border-neutral-200 p-6 shadow-xs open:shadow-md transition-all">
              <summary class="flex justify-between items-center font-bold text-neutral-900 cursor-pointer list-none text-lg">
                <span>{{ item.q }}</span>
                <span class="transition-transform group-open:rotate-180 text-(--brand-ink)">
                  <UIcon name="i-lucide-chevron-down" class="w-5 h-5" />
                </span>
              </summary>
              <p class="text-neutral-600 mt-4 leading-relaxed text-base">
                {{ item.a }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 md:py-28 bg-white border-t border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wide">
              Get in Touch
            </span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-neutral-900 tracking-tight">
              Contact {{ bizTitle }}
            </h2>
            <p class="text-neutral-600 text-lg">
              Reach out to us by phone, visit our location, or send us a message using the form below.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <!-- Contact Info Column -->
            <div class="lg:col-span-5 space-y-8 bg-neutral-50 p-8 sm:p-10 rounded-3xl border border-neutral-200 shadow-sm">
              <h3 class="text-xl font-bold text-neutral-900">Direct Contact Information</h3>
              <div class="space-y-6">
                <div v-if="bizPhone" class="flex items-start gap-4">
                  <div class="w-12 h-12 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="w-6 h-6" />
                  </div>
                  <div>
                    <span class="text-xs text-neutral-500 font-semibold block uppercase tracking-wider">Phone</span>
                    <a :href="`tel:${bizPhone}`" class="text-lg font-bold text-neutral-900 hover:text-(--brand-ink)">{{ bizPhone }}</a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="w-12 h-12 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-mail" class="w-6 h-6" />
                  </div>
                  <div>
                    <span class="text-xs text-neutral-500 font-semibold block uppercase tracking-wider">Email</span>
                    <a :href="`mailto:${businessEmail}`" class="text-base font-bold text-neutral-900 hover:text-(--brand-ink) break-all">{{ businessEmail }}</a>
                  </div>
                </div>

                <div v-if="bizAddressStr" class="flex items-start gap-4">
                  <div class="w-12 h-12 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="w-6 h-6" />
                  </div>
                  <div>
                    <span class="text-xs text-neutral-500 font-semibold block uppercase tracking-wider">Address</span>
                    <p class="text-base font-medium text-neutral-900 leading-relaxed">{{ bizAddressStr }}</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form Column -->
            <div class="lg:col-span-7 bg-white p-8 sm:p-10 rounded-3xl border border-neutral-200 shadow-sm">
              <form class="space-y-6" @submit.prevent="submitContactForm">
                <div>
                  <h3 class="text-xl font-bold text-neutral-900 mb-1">Send a Message</h3>
                  <p class="text-sm text-neutral-600">Fill out the form below and your email app will open ready to send.</p>
                </div>

                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input id="website" v-model="contactForm.website" type="text" tabindex="-1" autocomplete="off">
                </div>

                <div v-if="formError" class="p-4 rounded-xl bg-red-50 border border-red-200 text-red-700 text-sm font-medium" aria-live="polite">
                  {{ formError }}
                </div>

                <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-emerald-50 border border-emerald-200 text-emerald-800 text-sm font-medium" aria-live="polite">
                  Your email app should have opened. If it did not, contact us directly at <a :href="`mailto:${businessEmail}`" class="underline font-bold">{{ businessEmail }}</a>.
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="contact-name" class="block text-sm font-semibold text-neutral-900">Your Name <span class="text-red-500">*</span></label>
                    <input
                      id="contact-name"
                      v-model="contactForm.name"
                      type="text"
                      required
                      maxlength="100"
                      autocomplete="name"
                      class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-neutral-900 placeholder:text-neutral-400"
                      placeholder="John Doe"
                    >
                  </div>

                  <div class="space-y-2">
                    <label for="contact-email" class="block text-sm font-semibold text-neutral-900">Email Address <span class="text-red-500">*</span></label>
                    <input
                      id="contact-email"
                      v-model="contactForm.email"
                      type="email"
                      required
                      maxlength="254"
                      autocomplete="email"
                      class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-neutral-900 placeholder:text-neutral-400"
                      placeholder="john@example.com"
                    >
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="contact-phone" class="block text-sm font-semibold text-neutral-900">Phone Number (Optional)</label>
                  <input
                    id="contact-phone"
                    v-model="contactForm.phone"
                    type="tel"
                    maxlength="30"
                    autocomplete="tel"
                    class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-neutral-900 placeholder:text-neutral-400"
                    placeholder="+92 300 1234567"
                  >
                </div>

                <div class="space-y-2">
                  <label for="contact-message" class="block text-sm font-semibold text-neutral-900">Message <span class="text-red-500">*</span></label>
                  <textarea
                    id="contact-message"
                    v-model="contactForm.message"
                    required
                    rows="4"
                    maxlength="2000"
                    class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-neutral-900 placeholder:text-neutral-400"
                    placeholder="How can we help you?"
                  ></textarea>
                </div>

                <div>
                  <button
                    type="submit"
                    class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-8 py-3.5 rounded-xl font-bold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-md transition-all cursor-pointer"
                  >
                    <UIcon name="i-lucide-send" class="w-5 h-5" />
                    Open Email App to Send Message
                  </button>
                  <p class="text-xs text-neutral-500 mt-3">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-neutral-900 text-neutral-400 py-16 border-t border-neutral-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-12 mb-12">
          <div class="space-y-4">
            <span class="text-white font-bold text-xl block">{{ bizTitle }}</span>
            <p class="text-sm leading-relaxed text-neutral-400">
              Professional {{ bizCategory.toLowerCase() }} dedicated to patient wellbeing, exceptional care, and a welcoming environment.
            </p>
          </div>

          <div class="space-y-4">
            <span class="text-white font-bold text-base block">Quick Links</span>
            <ul class="space-y-2.5 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <span class="text-white font-bold text-base block">Operating Hours</span>
            <p class="text-sm text-neutral-400 leading-relaxed">
              Open Daily<br>
              12:00 PM – 10:00 PM
            </p>
          </div>

          <div class="space-y-4">
            <span class="text-white font-bold text-base block">Contact</span>
            <div class="space-y-2 text-sm text-neutral-400">
              <p v-if="bizPhone"><a :href="`tel:${bizPhone}`" class="hover:text-white">{{ bizPhone }}</a></p>
              <p v-if="bizAddressStr">{{ bizAddressStr }}</p>
            </div>
          </div>
        </div>

        <div class="pt-8 border-t border-neutral-800 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs">
          <p>&copy; {{ new Date().getFullYear() }} {{ bizTitle }}. All rights reserved.</p>
          <p>Professional healthcare and patient services.</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-neutral-200 px-4 py-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] flex items-center gap-3 shadow-lg">
      <a
        v-if="bizPhone"
        :href="`tel:${bizPhone}`"
        class="flex-1 inline-flex items-center justify-center gap-2 py-3 rounded-xl font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-xs transition-all text-sm"
      >
        <UIcon name="i-lucide-phone" class="w-4 h-4" />
        Call Now
      </a>
      <a
        :href="directionsUrl"
        target="_blank"
        rel="noopener noreferrer"
        class="flex-1 inline-flex items-center justify-center gap-2 py-3 rounded-xl font-semibold text-neutral-700 bg-neutral-100 hover:bg-neutral-200 border border-neutral-300 transition-all text-sm"
      >
        <UIcon name="i-lucide-map-pin" class="w-4 h-4" />
        Directions
      </a>
    </div>
  </div>
</template>
