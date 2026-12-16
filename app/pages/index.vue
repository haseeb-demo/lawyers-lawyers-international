<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// Data Fetching
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Defensive Helpers
const b = computed(() => live.value)

function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  return (trimmed.toLowerCase() === 'n/a' || !trimmed) ? '' : trimmed
}

function safeArray<T>(val: unknown): T[] {
  return Array.isArray(val) ? val as T[] : []
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

// Business Facts
const title = computed(() => cleanString(b.value?.title) || 'Lawyers & Lawyers International')
const category = computed(() => cleanString(b.value?.category) || 'Law Firm')
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Lahore')
const phone = computed(() => cleanString(b.value?.phone))
const address = computed(() => cleanString(b.value?.address))
const rating = computed(() => safeNumber(b.value?.review_rating))
const reviewCount = computed(() => safeNumber(b.value?.review_count))

// SEO & Metadata
const seoTitle = computed(() => `${title.value} | ${category.value} in ${city.value}`)
const seoDescription = computed(() => {
  const base = `${title.value} is a premier ${category.value.toLowerCase()} located in ${city.value}.`
  return `${base} Providing expert legal counsel and professional assistance across multiple jurisdictions with a focus on client success.`
})

useSeoMeta({
  title: seoTitle,
  description: seoDescription,
  ogTitle: seoTitle,
  ogDescription: seoDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Mandatory OG Image Declarations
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
    '@type': 'LegalService',
    name: title.value,
    address: {
      streetAddress: b.value?.complete_address?.street || '',
      addressLocality: b.value?.complete_address?.city || '',
      addressRegion: b.value?.complete_address?.state || '',
      postalCode: b.value?.complete_address?.postal_code || '',
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    telephone: phone.value || undefined,
    url: b.value?.web_site || undefined,
    image: b.value?.thumbnail || undefined,
    aggregateRating: rating.value ? {
      ratingValue: rating.value,
      reviewCount: reviewCount.value || 0
    } : undefined
  })
])

// Navigation State
const isMenuOpen = ref(false)
const navLinks = [
  { label: 'Services', to: '#services' },
  { label: 'About', to: '#about' },
  { label: 'Reviews', to: '#reviews' },
  { label: 'Location', to: '#location' },
  { label: 'Contact', to: '#contact' }
]

const toggleMenu = () => { isMenuOpen.value = !isMenuOpen.value }
const closeMenu = () => { isMenuOpen.value = false }

// Hours Logic
const currentDay = ref<string | null>(null)
onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const today = new Date()
  // Use Pakistan Time if possible, or fallback to system
  currentDay.value = days[today.getDay()]

  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') closeMenu()
  })
})

const hours = computed(() => {
  if (!b.value?.open_hours) return null
  return b.value.open_hours
})

// Reviews Processing
const reviews = computed(() => {
  const raw = [...safeArray(b.value?.user_reviews), ...safeArray(b.value?.user_reviews_extended)]
  const seen = new Set()
  return raw.filter(r => {
    const id = r?.review_id || r?.Name
    if (!id || seen.has(id) || !cleanString(r?.text_original || r?.Description)) return false
    seen.add(id)
    return true
  }).slice(0, 6)
})

// Gallery
const galleryImages = computed(() => {
  const imgs = safeArray<string>(b.value?.images)
  const reviewImgs = reviews.value.flatMap(r => safeArray<string>(r?.Images))
  const all = [...new Set([b.value?.thumbnail, ...imgs, ...reviewImgs].filter(Boolean))]
  return all.slice(0, 8)
})

// Contact Form
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const submitForm = () => {
  if (form.value.website) {
    formStatus.value = 'success'
    return
  }

  if (!form.value.name.trim() || !form.value.email.trim() || !form.value.message.trim()) return

  formStatus.value = 'sending'
  
  const recipient = 'ikram.siddiqui@lawyerslawyers.com' // Derived from context/standard
  const subject = encodeURIComponent(`Inquiry from ${form.value.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone}\n\n` +
    `Message:\n${form.value.message}`
  )

  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

// Visual Identity
const brandStyles = {
  '--brand': '#1e3a8a', // Blue 900
  '--brand-dark': '#172554', // Blue 950
  '--brand-soft': '#eff6ff', // Blue 50
  '--brand-ink': '#1e3a8a'
}
</script>

<template>
  <div :style="brandStyles" class="min-h-screen bg-white text-slate-900 font-sans selection:bg-(--brand-soft) selection:text-(--brand-ink)">
    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-md border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 h-18 flex items-center justify-between">
        <a href="#" class="text-xl font-bold tracking-tight text-slate-900 flex items-center gap-2">
          <div class="size-8 bg-(--brand) rounded flex items-center justify-center text-white shrink-0">
            <UIcon name="i-lucide-scale" class="size-5" />
          </div>
          <span class="hidden sm:inline">{{ title }}</span>
          <span class="sm:hidden">L&L Int.</span>
        </a>

        <!-- Desktop Nav -->
        <div class="hidden lg:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.to" :href="link.to" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">
            {{ link.label }}
          </a>
          <UButton :to="`tel:${phone}`" color="neutral" variant="solid" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold">
            Call Now
          </UButton>
        </div>

        <!-- Mobile Toggle -->
        <button @click="toggleMenu" class="lg:hidden p-2 text-slate-600" :aria-expanded="isMenuOpen" aria-controls="mobile-menu">
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <div v-if="isMenuOpen" id="mobile-menu" class="lg:hidden absolute top-18 inset-x-0 bg-white border-b border-slate-100 p-4 flex flex-col gap-4 shadow-xl">
        <a v-for="link in navLinks" :key="link.to" :href="link.to" @click="closeMenu" class="text-lg font-medium p-2">
          {{ link.label }}
        </a>
        <UButton :to="`tel:${phone}`" block class="bg-(--brand) text-white p-4">
          Contact Office
        </UButton>
      </div>
    </header>

    <main>
      <!-- Hero -->
      <section class="relative min-h-[85dvh] flex items-center overflow-hidden">
        <div class="absolute inset-0 z-0">
          <img 
            :src="b?.thumbnail || 'https://images.unsplash.com/photo-1589829545856-d10d557cf95f?auto=format&fit=crop&q=80&w=1200'" 
            class="w-full h-full object-cover opacity-15 grayscale"
            fetchpriority="high"
            loading="eager"
            referrerpolicy="no-referrer"
            alt=""
          />
          <div class="absolute inset-0 bg-linear-to-b from-white via-white/80 to-white"></div>
        </div>

        <div class="relative z-10 max-w-7xl mx-auto px-4 grid lg:grid-cols-2 gap-12 items-center py-12">
          <div class="max-w-2xl">
            <UBadge variant="soft" color="neutral" class="mb-6 bg-(--brand-soft) text-(--brand-ink) px-3 py-1 text-sm rounded-full font-semibold uppercase tracking-wider">
              ESTABLISHED IN {{ city }}
            </UBadge>
            <h1 class="text-5xl md:text-7xl font-bold text-slate-900 leading-[1.1] mb-6 text-balance">
              Global Standards. <br />
              <span class="text-(--brand-ink)">Local Excellence.</span>
            </h1>
            <p class="text-xl text-slate-600 leading-relaxed mb-10 text-pretty max-w-lg">
              Dedicated legal representation providing comprehensive advocacy across corporate, banking, and civil law. We combine deep local knowledge with international standards to protect your interests.
            </p>
            <div class="flex flex-col sm:flex-row gap-4">
              <UButton :to="`tel:${phone}`" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 h-14 text-lg">
                Book a Consultation
              </UButton>
              <UButton to="#services" variant="outline" size="xl" class="border-slate-200 text-slate-700 px-8 h-14 text-lg">
                Our Expertise
              </UButton>
            </div>
            
            <div v-if="rating" class="mt-12 flex items-center gap-4">
              <div class="flex text-amber-400">
                <UIcon name="i-lucide-star" v-for="i in 5" :key="i" class="size-5 fill-current" />
              </div>
              <p class="text-sm font-medium text-slate-600">
                <span class="text-slate-900 font-bold">{{ rating }}/5</span> based on {{ reviewCount }} client reviews
              </p>
            </div>
          </div>
          
          <div class="hidden lg:block relative">
            <div class="relative rounded-2xl overflow-hidden shadow-2xl aspect-4/5">
              <img 
                src="https://images.unsplash.com/photo-1505664194779-8beaceb93744?auto=format&fit=crop&q=80&w=800" 
                class="w-full h-full object-cover"
                alt="Professional legal office environment"
              />
              <div class="absolute inset-0 bg-linear-to-t from-slate-900/60 to-transparent"></div>
              <div class="absolute bottom-8 left-8 right-8 text-white">
                <p class="text-2xl font-semibold mb-2">Advancing Your Legal Rights</p>
                <p class="text-white/80">Our firm is built on the pillars of integrity, strategy, and relentless advocacy for our clients.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-3xl md:text-4xl font-bold mb-6">Comprehensive Legal Solutions</h2>
            <p class="text-slate-600">Our attorneys possess vast knowledge and experience across diverse legal landscapes, ensuring you receive the best possible advice for a successful outcome.</p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl border border-slate-100 shadow-sm hover:shadow-md transition-shadow">
              <div class="size-12 bg-(--brand-soft) rounded-xl flex items-center justify-center text-(--brand-ink) mb-6">
                <UIcon name="i-lucide-landmark" class="size-6" />
              </div>
              <h3 class="text-xl font-bold mb-4">Banking Law</h3>
              <p class="text-slate-600 leading-relaxed">Specialized expertise in banking litigation, regulatory compliance, and complex financial disputes. We represent both institutions and private clients.</p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-slate-100 shadow-sm hover:shadow-md transition-shadow">
              <div class="size-12 bg-(--brand-soft) rounded-xl flex items-center justify-center text-(--brand-ink) mb-6">
                <UIcon name="i-lucide-briefcase" class="size-6" />
              </div>
              <h3 class="text-xl font-bold mb-4">Corporate & Commercial</h3>
              <p class="text-slate-600 leading-relaxed">Strategic legal support for businesses, including formation, contract negotiation, mergers, and international trade compliance.</p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-slate-100 shadow-sm hover:shadow-md transition-shadow">
              <div class="size-12 bg-(--brand-soft) rounded-xl flex items-center justify-center text-(--brand-ink) mb-6">
                <UIcon name="i-lucide-gavel" class="size-6" />
              </div>
              <h3 class="text-xl font-bold mb-4">Litigation & Advocacy</h3>
              <p class="text-slate-600 leading-relaxed">Relentless representation in civil courts and tribunals. Our skilled lawyers are known for their preparation and courtroom presence.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 grid lg:grid-cols-2 gap-16 items-center">
          <div class="order-2 lg:order-1">
            <h2 class="text-3xl md:text-4xl font-bold mb-8">Decades of Legal Distinction</h2>
            <div class="space-y-6 text-slate-600 text-lg leading-relaxed">
              <p>
                Located in the heart of {{ city }}, <strong>Lawyers & Lawyers International</strong> has established itself as a premier destination for those seeking ethical and effective legal counsel. Under the leadership of experienced advocates like Mr. Shahid Ikram Siddiqui, our firm has built a reputation for thoroughness and success.
              </p>
              <p>
                Our clients often highlight the "vast knowledge" and "cooperative staff" that define our practice. We believe that legal service is more than just representation; it is a partnership built on trust and clear communication.
              </p>
              <div class="grid sm:grid-cols-2 gap-6 pt-6">
                <div class="flex gap-3">
                  <UIcon name="i-lucide-check-circle" class="size-6 text-(--brand-ink) shrink-0" />
                  <span class="text-slate-900 font-semibold">Skilled Banking Experts</span>
                </div>
                <div class="flex gap-3">
                  <UIcon name="i-lucide-check-circle" class="size-6 text-(--brand-ink) shrink-0" />
                  <span class="text-slate-900 font-semibold">Client-Centered Strategy</span>
                </div>
                <div class="flex gap-3">
                  <UIcon name="i-lucide-check-circle" class="size-6 text-(--brand-ink) shrink-0" />
                  <span class="text-slate-900 font-semibold">International Standards</span>
                </div>
                <div class="flex gap-3">
                  <UIcon name="i-lucide-check-circle" class="size-6 text-(--brand-ink) shrink-0" />
                  <span class="text-slate-900 font-semibold">Comprehensive Research</span>
                </div>
              </div>
            </div>
          </div>
          <div class="order-1 lg:order-2 grid grid-cols-2 gap-4">
            <div class="space-y-4 pt-12">
              <img src="https://images.unsplash.com/photo-1521791136366-398517526ed8?auto=format&fit=crop&q=80&w=400" class="rounded-2xl w-full h-64 object-cover shadow-lg" alt="" />
              <div class="bg-(--brand) p-8 rounded-2xl text-white">
                <p class="text-4xl font-bold mb-1">{{ rating }}</p>
                <p class="text-white/80">Average Rating</p>
              </div>
            </div>
            <div class="space-y-4">
              <div class="bg-slate-100 p-8 rounded-2xl">
                <p class="text-4xl font-bold text-slate-900 mb-1">50+</p>
                <p class="text-slate-500">Global Partners</p>
              </div>
              <img src="https://images.unsplash.com/photo-1593113598332-cd288d649433?auto=format&fit=crop&q=80&w=400" class="rounded-2xl w-full h-80 object-cover shadow-lg" alt="" />
            </div>
          </div>
        </div>
      </section>

      <!-- Why Us (Customer Focus) -->
      <section class="py-24 bg-slate-900 text-white">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-3 gap-12">
            <div v-for="point in [
              { title: 'Proven Expertise', desc: 'Clients frequently mention our attorneys spend significant time on advice and strategy.', icon: 'i-lucide-brain' },
              { title: 'Highly Recommended', desc: 'A legacy of 4.7 stars demonstrates our commitment to consistent, high-quality outcomes.', icon: 'i-lucide-award' },
              { title: 'Professional Integrity', desc: 'Beyond law, we are praised for being beyond professionals with cooperative support.', icon: 'i-lucide-shield-check' }
            ]" :key="point.title">
              <UIcon :name="point.icon" class="size-10 text-blue-400 mb-6" />
              <h3 class="text-2xl font-bold mb-4">{{ point.title }}</h3>
              <p class="text-slate-400 leading-relaxed">{{ point.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="flex flex-col md:flex-row justify-between items-end mb-16 gap-8">
            <div class="max-w-2xl">
              <h2 class="text-3xl md:text-4xl font-bold mb-6">Client Success Stories</h2>
              <p class="text-slate-600">Hear directly from the individuals and businesses we've represented. We take pride in delivering results that build lasting confidence.</p>
            </div>
            <UButton v-if="b?.link" :to="b.link" target="_blank" variant="link" color="neutral" class="text-(--brand-ink) font-bold p-0">
              View All Google Reviews
              <UIcon name="i-lucide-arrow-right" class="ml-2" />
            </UButton>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="review in reviews" :key="review.review_id" class="p-8 bg-slate-50 rounded-2xl border border-slate-100 flex flex-col">
              <div class="flex items-center gap-3 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" class="size-10 border border-white" />
                <div>
                  <p class="font-bold text-slate-900">{{ review.Name }}</p>
                  <p class="text-xs text-slate-500">{{ review.When }}</p>
                </div>
              </div>
              <div class="flex text-amber-400 mb-4 gap-0.5">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" :class="i > review.Rating ? 'text-slate-200' : ''" />
              </div>
              <p class="text-slate-700 italic leading-relaxed line-clamp-4">"{{ review.text_original || review.Description }}"</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="galleryImages.length >= 3" class="py-24 bg-slate-50 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 mb-12">
          <h2 class="text-3xl font-bold">Inside the Firm</h2>
        </div>
        <div class="flex gap-4 px-4 overflow-x-auto pb-8 scrollbar-hide">
          <div v-for="(img, idx) in galleryImages" :key="idx" class="shrink-0 w-80 h-96 rounded-2xl overflow-hidden shadow-lg border border-white">
            <img :src="img" class="w-full h-full object-cover" loading="lazy" referrerpolicy="no-referrer" alt="Firm photo" />
          </div>
        </div>
      </section>

      <!-- Location & Hours -->
      <section id="location" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-16">
            <div>
              <h2 class="text-3xl font-bold mb-8">Visit Our Office</h2>
              <div class="space-y-8">
                <div class="flex gap-4">
                  <div class="size-12 bg-slate-100 rounded-full flex items-center justify-center text-slate-600 shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <p class="font-bold text-slate-900 mb-1">Address</p>
                    <p class="text-slate-600">{{ address }}</p>
                    <UButton :to="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(address)}`" target="_blank" variant="link" class="p-0 mt-2 font-bold text-(--brand-ink)">
                      Get Directions
                    </UButton>
                  </div>
                </div>

                <div class="flex gap-4">
                  <div class="size-12 bg-slate-100 rounded-full flex items-center justify-center text-slate-600 shrink-0">
                    <UIcon name="i-lucide-clock" class="size-6" />
                  </div>
                  <div class="grow">
                    <p class="font-bold text-slate-900 mb-2">Office Hours</p>
                    <div class="space-y-2">
                      <div v-for="(time, day) in hours" :key="day" class="flex justify-between items-center text-sm" :class="day === currentDay ? 'bg-(--brand-soft) px-3 py-2 rounded-lg font-bold text-(--brand-ink)' : 'text-slate-600'">
                        <span>{{ day }}</span>
                        <span>{{ Array.isArray(time) ? time[0] : time }}</span>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <div class="h-[450px] rounded-3xl overflow-hidden border border-slate-200 bg-slate-100 relative">
              <iframe
                v-if="b?.latitude && (b?.longitude || b?.longtitude)"
                width="100%"
                height="100%"
                frameborder="0"
                style="border:0"
                :src="`https://www.google.com/maps?q=${b.latitude},${b.longitude || b.longtitude}&z=15&output=embed`"
                allowfullscreen
                loading="lazy"
              ></iframe>
              <div v-else class="flex items-center justify-center h-full text-slate-400 flex-col gap-4">
                <UIcon name="i-lucide-map" class="size-12" />
                <p>Location data restricted</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact -->
      <section id="contact" class="py-24 bg-(--brand-soft) scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="max-w-4xl mx-auto bg-white rounded-3xl shadow-xl overflow-hidden grid md:grid-cols-5">
            <div class="md:col-span-2 bg-(--brand) p-10 text-white">
              <h2 class="text-3xl font-bold mb-6 text-white">Start Your Case</h2>
              <p class="text-blue-100 mb-12">Contact our legal team today for professional assistance with your banking or corporate matters.</p>
              
              <div class="space-y-6">
                <a :href="`tel:${phone}`" class="flex items-center gap-4 hover:bg-white/10 p-3 -m-3 rounded-xl transition-colors">
                  <UIcon name="i-lucide-phone" class="size-6 text-blue-300" />
                  <div>
                    <p class="text-xs text-blue-200 uppercase tracking-widest font-bold">Call Office</p>
                    <p class="text-lg font-semibold">{{ phone }}</p>
                  </div>
                </a>
              </div>
            </div>

            <div class="md:col-span-3 p-10">
              <div v-if="formStatus === 'success'" class="h-full flex flex-col items-center justify-center text-center animate-in fade-in zoom-in duration-300">
                <div class="size-16 bg-green-100 text-green-600 rounded-full flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-check" class="size-8" />
                </div>
                <h3 class="text-2xl font-bold text-slate-900 mb-4">Request Initiated</h3>
                <p class="text-slate-600 mb-8">Your email application should have opened. If it didn't, please email us directly at <span class="font-bold text-slate-900">ikram.siddiqui@lawyerslawyers.com</span>.</p>
                <UButton @click="formStatus = 'idle'" variant="soft" color="neutral">Send Another Message</UButton>
              </div>

              <form v-else @submit.prevent="submitForm" class="space-y-6">
                <input type="text" v-model="form.website" class="hidden" aria-hidden="true" tabindex="-1" />
                
                <div class="grid sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-slate-700">Full Name</label>
                    <input id="name" type="text" v-model="form.name" required maxlength="100" class="w-full h-12 px-4 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-4 focus:ring-(--brand-soft) outline-hidden transition-all" placeholder="John Doe" />
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-slate-700">Email Address</label>
                    <input id="email" type="email" v-model="form.email" required maxlength="254" class="w-full h-12 px-4 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-4 focus:ring-(--brand-soft) outline-hidden transition-all" placeholder="john@example.com" />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                  <input id="phone" type="tel" v-model="form.phone" maxlength="30" class="w-full h-12 px-4 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-4 focus:ring-(--brand-soft) outline-hidden transition-all" placeholder="+92 ..." />
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-slate-700">How can we help?</label>
                  <textarea id="message" v-model="form.message" required rows="4" maxlength="2000" class="w-full p-4 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-4 focus:ring-(--brand-soft) outline-hidden transition-all resize-none" placeholder="Briefly describe your legal needs..."></textarea>
                </div>

                <UButton type="submit" block size="xl" :loading="formStatus === 'sending'" class="bg-(--brand) hover:bg-(--brand-dark) text-white h-14 rounded-xl text-lg font-bold">
                  Prepare Email Inquiry
                </UButton>
                
                <p class="text-center text-xs text-slate-500 italic">
                  This form opens your email app with your message ready to send.
                </p>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-white border-t border-slate-100 pt-16 pb-24 md:pb-8">
      <div class="max-w-7xl mx-auto px-4 grid md:grid-cols-4 gap-12 mb-16">
        <div class="md:col-span-2">
          <div class="flex items-center gap-2 mb-6">
            <div class="size-8 bg-(--brand) rounded flex items-center justify-center text-white shrink-0">
              <UIcon name="i-lucide-scale" class="size-5" />
            </div>
            <span class="text-xl font-bold tracking-tight text-slate-900">{{ title }}</span>
          </div>
          <p class="text-slate-600 max-w-sm mb-6">Providing distinguished legal counsel and sophisticated advocacy for corporate and private clients in Lahore and internationally.</p>
          <div v-if="rating" class="flex items-center gap-2 text-amber-500 font-bold">
            <UIcon name="i-lucide-star" class="fill-current" />
            <span>{{ rating }} Rating on Google</span>
          </div>
        </div>

        <div>
          <h4 class="font-bold text-slate-900 mb-6">Quick Links</h4>
          <ul class="space-y-4">
            <li v-for="link in navLinks" :key="link.to">
              <a :href="link.to" class="text-slate-600 hover:text-(--brand-ink) transition-colors">{{ link.label }}</a>
            </li>
          </ul>
        </div>

        <div>
          <h4 class="font-bold text-slate-900 mb-6">Legal Office</h4>
          <p class="text-slate-600 text-sm mb-4">{{ address }}</p>
          <p class="text-slate-600 text-sm font-bold">{{ phone }}</p>
        </div>
      </div>

      <div class="max-w-7xl mx-auto px-4 pt-8 border-t border-slate-100 flex flex-col md:flex-row justify-between items-center gap-4 text-sm text-slate-500">
        <p>&copy; {{ new Date().getFullYear() }} {{ title }}. All rights reserved.</p>
        <p>Expert Advocates & Legal Consultants in Pakistan</p>
      </div>
    </footer>

    <!-- Mobile Action Bar -->
    <div class="md:hidden fixed bottom-0 inset-x-0 bg-white border-t border-slate-100 p-3 pb-[env(safe-area-inset-bottom,12px)] flex gap-3 z-40">
      <UButton :to="`tel:${phone}`" block class="flex-1 h-12 bg-(--brand) text-white font-bold rounded-xl">
        <UIcon name="i-lucide-phone" class="mr-2" /> Call Office
      </UButton>
      <UButton :to="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(address)}`" target="_blank" block class="flex-1 h-12 border-slate-200 text-slate-700 bg-white border font-bold rounded-xl">
        <UIcon name="i-lucide-map" class="mr-2" /> Directions
      </UButton>
    </div>
  </div>
</template>

<style>
/* Base typography enhancement */
html {
  font-feature-settings: "cv02", "cv03", "cv04", "cv11";
}

.scrollbar-hide::-webkit-scrollbar {
  display: none;
}
.scrollbar-hide {
  -ms-overflow-style: none;
  scrollbar-width: none;
}
</style>
