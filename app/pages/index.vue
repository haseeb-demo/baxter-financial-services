<script setup lang="ts">
definePageMeta({
  colorMode: 'light'
})

// Single source of truth from business data
const business = {
  title: "Baxter Financial Services",
  category: "Accountant",
  categories: ["Accountant", "Service establishment"],
  phone: "(801) 571-7776",
  review_count: 17,
  review_rating: 4.8,
  reviews_per_rating: {
    "1": 1,
    "2": 0,
    "3": 0,
    "4": 0,
    "5": 16
  },
  latitude: 46.423669,
  longitude: -129.9427086,
  link: "https://www.google.com/maps/place/Baxter+Financial+Services/data=!4m7!3m6!1s0x8752887bace8381b:0xf783b8d8f006f3f6!8m2!3d46.423669!4d-129.9427086!16s%2Fg%2F12623bnhl!19sChIJGzjorHuIUocR9vMG8Ni4g_c?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  place_id: "ChIJGzjorHuIUocR9vMG8Ni4g_c",
  timezone: "America/Denver",
  user_reviews: [
    {
      Name: "Emily Hobbs",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjUPunQregJhMlL8oIBN0xVRiJeN8CewkdBakyq5qG0PMfxJhbW9=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Neil is great! I’ve been coming to him for at least the last 10-12 years. Very nice and professional!",
      published_at: "2026-02-05T05:30:54.43224Z"
    },
    {
      Name: "Trevor Livingston",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJ_V6rMxuaSY2nhKHo6woelbyEn3mZof7OoOadFWBHDg9C_tA=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "Neil is a pleasure to work with. We have gone through 3 accountants in the last 24 months and we are happy to say we found the right guy for our needs. We had Neil do our personal and business taxes this year and throughout the process we never felt rushed, pressured, or we're just \"another client\". Much like his email responses, he does not rush his response and gives you as much detail as possible. It was truly a personal touch and he made this whole process so painless! He took his time on our taxes and ensured everything we can deduct was deducted! I love your service and look forward to working with you for years to come!",
      published_at: "2018-03-17T23:07:27.666Z"
    },
    {
      Name: "Kayley Prebble",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjXJZ_ZZ_Wpw35s0f6t5wGnxc5Wwc3u2jSlWnPtUmx_DadQm4fU=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Neil is not only brilliant, but he is truly there to help his clients in every way possible. \"Above and beyond\" merely scrapes the surface to describe  his dedication. Kind, awesome, understanding, and BRILLIANT accountant. You won't find anyone better or more fair. It gives me peace at mind to know that he can continue to assist me with all of my financial needs no matter where I live, or what I do!",
      published_at: "2016-05-10T19:57:46.817Z"
    },
    {
      Name: "Sarah Nolan Romney",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocKY7w57lt1oeINud-spVPFeFRKsErdIFln4apEnWF5pjX31-h8=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "We've been working with Baxter Financial for a few years now. HIGHLY recommend! Friendly and professional. Neil's incredibly knowledgeable and does the heavy lifting for you. Fair pricing. Worth every dime and more. Thank you!",
      published_at: "2019-02-28T22:20:58.186762Z"
    },
    {
      Name: "Shara & Kurtis Larsen",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocIAq-nzQwgUC9H6FkDEzpwlCmaW1zO-LLxVqLflB-XErP-3178=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "We recently met with a mortgage lender to get preapproved for buying a home. We make a good amount of rental income on some rental properties we own and thought we could use that income to help us get approved. However, after reviewing our last tax return, the mortgage lender told us that our accountant, Neil Baxter, had done such a great job at doing our taxes that it appeared we weren't making much rental income. Neil does an excellent job at saving people money!",
      published_at: "2019-02-07T18:13:14.531481Z"
    }
  ]
}

// Derived properties
const telLink = computed(() => {
  const digits = business.phone.replace(/[^\d+]/g, '')
  return `tel:${digits.startsWith('+') ? digits : '+1' + digits}`
})

const mapDirectionsUrl = computed(() => {
  if (business.latitude && business.longitude) {
    let url = `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}`
    if (business.place_id) {
      url += `&destination_place_id=${encodeURIComponent(business.place_id)}`
    }
    return url
  }
  return business.link || '#'
})

const mapEmbedUrl = computed(() => {
  if (business.latitude && business.longitude) {
    return `https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`
  }
  return null
})

// Brand variables style object
const brandStyle = {
  '--brand': '#0f4c81',
  '--brand-dark': '#0b375f',
  '--brand-soft': '#f0f7fc',
  '--brand-ink': '#0b375f'
}

// Navigation structure
const navItems = [
  { label: 'Home', href: '#hero' },
  { label: 'About', href: '#about' },
  { label: 'Services', href: '#services' },
  { label: 'Why Choose Us', href: '#why-us' },
  { label: 'Reviews', href: '#reviews' },
  { label: 'Contact', href: '#contact' }
]

// State management
const isMobileMenuOpen = ref(false)
const expandedReviews = ref<Record<number, boolean>>({})

function toggleReview(index: number) {
  expandedReviews.value[index] = !expandedReviews.value[index]
}

function closeMobileMenu() {
  isMobileMenuOpen.value = false
}

// Image load error handlers
const avatarErrors = ref<Record<number, boolean>>({})
function onAvatarError(index: number) {
  avatarErrors.value[index] = true
}

function getInitials(name: string): string {
  if (!name) return '?'
  const parts = name.trim().split(/\s+/)
  if (parts.length >= 2) {
    return (parts[0][0] + parts[parts.length - 1][0]).toUpperCase()
  }
  return name.slice(0, 2).toUpperCase()
}

function formatDate(isoString: string): string {
  if (!isoString) return ''
  try {
    const date = new Date(isoString)
    return new Intl.DateTimeFormat('en-US', { month: 'short', year: 'numeric' }).format(date)
  } catch {
    return ''
  }
}

// Services derived from categories & attributed review facts
const servicesList = [
  {
    title: 'Personal Tax Preparation & Filing',
    description: 'Thorough, accurate individual tax return preparation focused on ensuring every eligible deduction is claimed.',
    icon: 'i-lucide-file-text'
  },
  {
    title: 'Business Accounting & Tax Planning',
    description: 'Comprehensive financial accounting and tax services tailored to business owners and self-employed professionals.',
    icon: 'i-lucide-calculator'
  },
  {
    title: 'Rental Property Tax Optimization',
    description: 'Specialized tax strategy and accounting for real estate investments and rental property income management.',
    icon: 'i-lucide-building-2'
  },
  {
    title: 'Personal Financial Consultation',
    description: 'Patient, highly detailed guidance for long-term financial clarity without feeling rushed or pressured.',
    icon: 'i-lucide-user-check'
  }
]

// Attributed evidence for Why Choose Us section
const whyChooseUsPoints = [
  {
    title: 'Personalized & Patient Service',
    description: 'Clients highlight a personal touch with clear, non-rushed communications that prioritize individual needs.',
    quote: 'Throughout the process we never felt rushed, pressured, or like we were just "another client."',
    author: 'Trevor L.'
  },
  {
    title: 'Meticulous Tax Deduction Strategies',
    description: 'Detailed analysis of eligible deductions to optimize tax returns for both personal and business accounts.',
    quote: 'He took his time on our taxes and ensured everything we can deduct was deducted!',
    author: 'Trevor L.'
  },
  {
    title: 'Proven Long-Term Client Trust',
    description: 'Building multi-year relationships based on reliability, fair pricing, and deep financial knowledge.',
    quote: 'I’ve been coming to him for at least the last 10-12 years. Very nice and professional!',
    author: 'Emily H.'
  }
]

// Keyboard handler for escape key on mobile menu
onMounted(() => {
  const handleKeyDown = (e: KeyboardEvent) => {
    if (e.key === 'Escape' && isMobileMenuOpen.value) {
      closeMobileMenu()
    }
  }
  window.addEventListener('keydown', handleKeyDown)
})

// SEO metadata setup
useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: `${business.title} | ${business.category}`,
  description: `${business.title} provides personal and business tax preparation, accounting, and financial consulting with a focus on detailed, friendly service. Call ${business.phone}.`,
  ogTitle: `${business.title} | Professional Accounting & Tax Services`,
  ogDescription: `Trusted accounting and tax services with a 4.8 star rating on Google. Dedicated to helping personal and business clients maximize eligible deductions.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${business.title} | ${business.category}`,
  twitterDescription: `Personal and business tax accounting with detailed, client-focused service.`
})

// Mandatory Open Graph images declarations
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

// Schema.org structured data
useSchemaOrg([
  defineLocalBusiness({
    name: business.title,
    category: business.category,
    telephone: business.phone,
    geo: {
      latitude: business.latitude,
      longitude: business.longitude
    },
    aggregateRating: {
      ratingValue: business.review_rating,
      reviewCount: business.review_count
    }
  })
])
</script>

<template>
  <div :style="brandStyle" class="min-h-dvh bg-slate-50 text-slate-800 font-sans antialiased selection:bg-(--brand-soft) selection:text-(--brand-ink)">
    <!-- Skip to main content -->
    <a
      href="#main-content"
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:text-(--brand-ink) focus:font-semibold focus:shadow-md focus:rounded-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
    >
      Skip to main content
    </a>

    <!-- Header Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-xs border-b border-slate-200/80 shadow-xs">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between gap-4">
        <!-- Logo / Brand Name -->
        <a href="#hero" class="group flex items-center gap-3 focus:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:ring-offset-2 rounded-sm py-1">
          <div class="size-10 rounded-sm bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold text-lg border border-slate-200">
            B
          </div>
          <div class="flex flex-col">
            <span class="font-semibold text-lg sm:text-xl text-slate-900 leading-tight group-hover:text-(--brand-ink) transition-colors">
              {{ business.title }}
            </span>
            <span class="text-xs text-slate-500 font-medium tracking-wide">
              {{ business.category }}
            </span>
          </div>
        </a>

        <!-- Desktop Navigation Links -->
        <nav class="hidden md:flex items-center gap-1 lg:gap-2" aria-label="Main navigation">
          <a
            v-for="item in navItems"
            :key="item.href"
            :href="item.href"
            class="px-3 py-2 text-sm font-medium text-slate-600 hover:text-(--brand-ink) hover:bg-(--brand-soft) rounded-sm transition-colors focus:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand)"
          >
            {{ item.label }}
          </a>
        </nav>

        <!-- Header CTA Button -->
        <div class="hidden sm:flex items-center gap-3">
          <a
            :href="telLink"
            class="inline-flex items-center gap-2 px-4 py-2.5 rounded-sm bg-(--brand) text-white font-medium text-sm hover:bg-(--brand-dark) transition-colors shadow-xs focus:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:ring-offset-2"
          >
            <UIcon name="i-lucide-phone" class="size-4 shrink-0" aria-hidden="true" />
            <span>Call {{ business.phone }}</span>
          </a>
        </div>

        <!-- Mobile Menu Button -->
        <div class="flex md:hidden items-center gap-2">
          <a
            :href="telLink"
            class="inline-flex sm:hidden items-center justify-center size-10 rounded-sm bg-(--brand) text-white hover:bg-(--brand-dark) focus:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand)"
            :aria-label="`Call ${business.phone}`"
          >
            <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
          </a>
          <button
            type="button"
            class="inline-flex items-center justify-center size-11 rounded-sm text-slate-700 hover:text-slate-900 hover:bg-slate-100 focus:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand)"
            :aria-expanded="isMobileMenuOpen"
            aria-controls="mobile-menu"
            aria-label="Toggle navigation menu"
            @click="isMobileMenuOpen = !isMobileMenuOpen"
          >
            <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" aria-hidden="true" />
          </button>
        </div>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div
        id="mobile-menu"
        v-show="isMobileMenuOpen"
        class="md:hidden border-b border-slate-200 bg-white px-4 pt-2 pb-6 space-y-2 shadow-lg"
      >
        <a
          v-for="item in navItems"
          :key="`mobile-${item.href}`"
          :href="item.href"
          class="block px-4 py-3 rounded-sm text-base font-medium text-slate-700 hover:bg-(--brand-soft) hover:text-(--brand-ink) transition-colors"
          @click="closeMobileMenu"
        >
          {{ item.label }}
        </a>
        <div class="pt-4 border-t border-slate-100 flex flex-col gap-2">
          <a
            :href="telLink"
            class="flex items-center justify-center gap-2 w-full py-3 rounded-sm bg-(--brand) text-white font-medium text-base hover:bg-(--brand-dark) transition-colors"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
            <span>Call {{ business.phone }}</span>
          </a>
          <a
            :href="mapDirectionsUrl"
            target="_blank"
            rel="noopener noreferrer"
            class="flex items-center justify-center gap-2 w-full py-3 rounded-sm border border-slate-300 text-slate-700 font-medium text-base hover:bg-slate-50 transition-colors"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-map-pin" class="size-5" aria-hidden="true" />
            <span>Get Directions</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section id="hero" class="scroll-mt-24 relative bg-white border-b border-slate-200 overflow-hidden">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 py-16 sm:py-24 lg:py-28">
          <div class="max-w-3xl">
            <!-- Google Rating Badge -->
            <div class="inline-flex items-center gap-2.5 px-3.5 py-1.5 rounded-full bg-(--brand-soft) border border-slate-200 text-slate-800 text-xs sm:text-sm font-medium mb-6">
              <div class="flex items-center gap-1 text-amber-500">
                <UIcon name="i-lucide-star" class="size-4 fill-amber-400 text-amber-400" aria-hidden="true" />
                <span class="font-bold text-slate-900">{{ business.review_rating }}</span>
              </div>
              <span class="text-slate-300" aria-hidden="true">•</span>
              <span class="text-slate-700">{{ business.review_count }} Google Reviews</span>
              <span class="text-slate-300 aria-hidden="true">•</span>
              <span class="text-(--brand-ink) font-semibold">{{ business.category }}</span>
            </div>

            <!-- Title & Subtitle -->
            <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold text-slate-900 tracking-tight text-balance leading-tight">
              {{ business.title }}
            </h1>

            <p class="mt-6 text-lg sm:text-xl text-slate-600 leading-relaxed text-pretty">
              Comprehensive personal and business tax preparation, accounting, and financial consulting tailored to your exact needs. Experience patient, thorough service with a personal touch.
            </p>

            <!-- Actions -->
            <div class="mt-8 sm:mt-10 flex flex-col sm:flex-row items-stretch sm:items-center gap-4">
              <a
                :href="telLink"
                class="inline-flex items-center justify-center gap-2.5 px-6 py-3.5 rounded-sm bg-(--brand) text-white font-semibold text-base sm:text-lg hover:bg-(--brand-dark) transition-colors shadow-md focus:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:ring-offset-2"
              >
                <UIcon name="i-lucide-phone" class="size-5 shrink-0" aria-hidden="true" />
                <span>Call {{ business.phone }}</span>
              </a>

              <a
                :href="mapDirectionsUrl"
                target="_blank"
                rel="noopener noreferrer"
                class="inline-flex items-center justify-center gap-2.5 px-6 py-3.5 rounded-sm bg-slate-100 hover:bg-slate-200 text-slate-800 font-semibold text-base sm:text-lg border border-slate-300/80 transition-colors focus:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:ring-offset-2"
              >
                <UIcon name="i-lucide-map-pin" class="size-5 shrink-0 text-slate-600" aria-hidden="true" />
                <span>Directions & Location</span>
              </a>
            </div>

            <!-- Client Reassurance Highlights -->
            <div class="mt-12 pt-8 border-t border-slate-100 grid grid-cols-1 sm:grid-cols-3 gap-4 text-sm text-slate-600">
              <div class="flex items-center gap-2.5">
                <UIcon name="i-lucide-check-circle" class="size-5 text-(--brand-ink) shrink-0" aria-hidden="true" />
                <span>Personal & Business Taxes</span>
              </div>
              <div class="flex items-center gap-2.5">
                <UIcon name="i-lucide-check-circle" class="size-5 text-(--brand-ink) shrink-0" aria-hidden="true" />
                <span>Thorough Deduction Review</span>
              </div>
              <div class="flex items-center gap-2.5">
                <UIcon name="i-lucide-check-circle" class="size-5 text-(--brand-ink) shrink-0" aria-hidden="true" />
                <span>Patient Consultation</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Strip Section -->
      <section class="bg-(--brand-soft) border-b border-slate-200 py-6">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-wrap items-center justify-between gap-6 text-sm text-slate-700">
            <div class="flex items-center gap-3">
              <div class="size-10 rounded-full bg-white border border-slate-200 flex items-center justify-center text-amber-500 shadow-xs">
                <UIcon name="i-lucide-star" class="size-5 fill-amber-400" aria-hidden="true" />
              </div>
              <div>
                <p class="font-semibold text-slate-900">{{ business.review_rating }} out of 5 Stars</p>
                <p class="text-xs text-slate-500">Based on {{ business.review_count }} client reviews</p>
              </div>
            </div>

            <div class="flex items-center gap-3">
              <div class="size-10 rounded-full bg-white border border-slate-200 flex items-center justify-center text-(--brand-ink) shadow-xs">
                <UIcon name="i-lucide-briefcase" class="size-5" aria-hidden="true" />
              </div>
              <div>
                <p class="font-semibold text-slate-900">Primary Services</p>
                <p class="text-xs text-slate-500">{{ business.categories.join(' • ') }}</p>
              </div>
            </div>

            <div class="flex items-center gap-3">
              <div class="size-10 rounded-full bg-white border border-slate-200 flex items-center justify-center text-(--brand-ink) shadow-xs">
                <UIcon name="i-lucide-phone-call" class="size-5" aria-hidden="true" />
              </div>
              <div>
                <p class="font-semibold text-slate-900">Direct Contact</p>
                <p class="text-xs text-slate-500">{{ business.phone }}</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="scroll-mt-24 py-16 sm:py-24 bg-slate-50 border-b border-slate-200">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-(--brand-ink)">
                <span>About Our Firm</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
                Dedicated accounting services focused on your peace of mind
              </h2>
              <p class="text-slate-600 text-base sm:text-lg leading-relaxed">
                At {{ business.title }}, tax preparation and financial planning are approached with meticulous care and personal attention. Whether managing personal income tax returns or handling business accounts, every client receives detailed guidance tailored to their financial goals.
              </p>
              <p class="text-slate-600 text-base sm:text-lg leading-relaxed">
                Clients describe working with {{ business.title }} as painless and stress-free. From optimizing eligible deductions to providing responsive email communication, the firm ensures you never feel rushed or treated like just another number.
              </p>

              <div class="pt-4 flex flex-wrap gap-3">
                <UBadge color="neutral" variant="soft" class="px-3 py-1.5 text-sm">Personal Taxes</UBadge>
                <UBadge color="neutral" variant="soft" class="px-3 py-1.5 text-sm">Business Taxes</UBadge>
                <UBadge color="neutral" variant="soft" class="px-3 py-1.5 text-sm">Rental Property Accounting</UBadge>
                <UBadge color="neutral" variant="soft" class="px-3 py-1.5 text-sm">Financial Planning</UBadge>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="bg-white p-8 rounded-sm border border-slate-200 shadow-sm space-y-6">
                <h3 class="text-xl font-bold text-slate-900 border-b border-slate-100 pb-4">
                  Firm Highlights
                </h3>

                <ul class="space-y-4 text-slate-700 text-sm">
                  <li class="flex items-start gap-3">
                    <UIcon name="i-lucide-check text-(--brand-ink)" class="size-5 shrink-0 mt-0.5" aria-hidden="true" />
                    <span><strong>10+ Years Client Loyalty:</strong> Long-term relationships built on trusted advice and steady guidance.</span>
                  </li>
                  <li class="flex items-start gap-3">
                    <UIcon name="i-lucide-check text-(--brand-ink)" class="size-5 shrink-0 mt-0.5" aria-hidden="true" />
                    <span><strong>Maximize Deductions:</strong> Careful analysis of tax laws to capture all legitimate personal and business deductions.</span>
                  </li>
                  <li class="flex items-start gap-3">
                    <UIcon name="i-lucide-check text-(--brand-ink)" class="size-5 shrink-0 mt-0.5" aria-hidden="true" />
                    <span><strong>Transparent Communication:</strong> Detailed responses to financial questions without rushing or pressuring.</span>
                  </li>
                  <li class="flex items-start gap-3">
                    <UIcon name="i-lucide-check text-(--brand-ink)" class="size-5 shrink-0 mt-0.5" aria-hidden="true" />
                    <span><strong>Fair & Honest Pricing:</strong> Professional service delivered with clarity and exceptional value.</span>
                  </li>
                </ul>

                <div class="pt-2">
                  <a
                    :href="telLink"
                    class="block w-full text-center py-3 px-4 rounded-sm bg-(--brand-soft) text-(--brand-ink) font-semibold hover:bg-slate-200/60 transition-colors"
                  >
                    Schedule a Consultation
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="scroll-mt-24 py-16 sm:py-24 bg-white border-b border-slate-200">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mb-12 sm:mb-16">
            <span class="text-xs font-bold uppercase tracking-wider text-(--brand-ink)">Our Offerings</span>
            <h2 class="mt-2 text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Accounting & Tax Solutions
            </h2>
            <p class="mt-4 text-slate-600 text-base sm:text-lg">
              Specialized services tailored to meet individual and business financial needs with precision.
            </p>
          </div>

          <!-- Asymmetric Services Grid -->
          <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
            <div
              v-for="(service, idx) in servicesList"
              :key="service.title"
              class="p-8 rounded-sm bg-slate-50 border border-slate-200/80 hover:border-slate-300 hover:shadow-sm transition-all flex flex-col justify-between"
            >
              <div>
                <div class="size-12 rounded-sm bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-6">
                  <UIcon :name="service.icon" class="size-6" aria-hidden="true" />
                </div>
                <h3 class="text-xl font-bold text-slate-900 mb-3">
                  {{ service.title }}
                </h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  {{ service.description }}
                </p>
              </div>

              <div class="mt-8 pt-4 border-t border-slate-200/60 flex items-center justify-between">
                <span class="text-xs font-semibold text-slate-500 uppercase">Service 0{{ idx + 1 }}</span>
                <a :href="telLink" class="text-sm font-semibold text-(--brand-ink) hover:underline inline-flex items-center gap-1">
                  Inquire by Phone
                  <UIcon name="i-lucide-arrow-right" class="size-4" aria-hidden="true" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us Section -->
      <section id="why-us" class="scroll-mt-24 py-16 sm:py-24 bg-slate-50 border-b border-slate-200">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16">
            <span class="text-xs font-bold uppercase tracking-wider text-(--brand-ink)">Why Choose Us</span>
            <h2 class="mt-2 text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              What sets {{ business.title }} apart
            </h2>
            <p class="mt-4 text-slate-600 text-base">
              Feedback from long-standing personal and business accounting clients.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div
              v-for="point in whyChooseUsPoints"
              :key="point.title"
              class="bg-white p-8 rounded-sm border border-slate-200 shadow-xs flex flex-col justify-between"
            >
              <div>
                <div class="size-10 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-6 font-bold">
                  <UIcon name="i-lucide-check" class="size-5" aria-hidden="true" />
                </div>
                <h3 class="text-lg font-bold text-slate-900 mb-3">
                  {{ point.title }}
                </h3>
                <p class="text-slate-600 text-sm leading-relaxed mb-6">
                  {{ point.description }}
                </p>
              </div>

              <div class="pt-6 border-t border-slate-100 bg-slate-50/50 -mx-8 -mb-8 p-6 rounded-b-sm">
                <p class="text-xs italic text-slate-600 leading-normal">
                  "{{ point.quote }}"
                </p>
                <p class="mt-2 text-xs font-semibold text-slate-800">
                  — {{ point.author }}, Verified Client
                </p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="scroll-mt-24 py-16 sm:py-24 bg-white border-b border-slate-200">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 mb-16 items-start">
            <!-- Overall Rating Breakdown -->
            <div class="lg:col-span-5 bg-slate-50 p-8 rounded-sm border border-slate-200">
              <span class="text-xs font-bold uppercase tracking-wider text-(--brand-ink)">Client Feedback</span>
              <h2 class="mt-2 text-3xl font-bold text-slate-900">
                Selected Reviews
              </h2>

              <div class="mt-6 flex items-baseline gap-4">
                <span class="text-5xl font-extrabold text-slate-900 tracking-tight">{{ business.review_rating }}</span>
                <div>
                  <div class="flex items-center gap-1 text-amber-400">
                    <UIcon v-for="star in 5" :key="star" name="i-lucide-star" class="size-5 fill-amber-400" aria-hidden="true" />
                  </div>
                  <p class="mt-1 text-xs text-slate-500 font-medium">
                    Based on {{ business.review_count }} Google reviews
                  </p>
                </div>
              </div>

              <!-- Rating Distribution Bars -->
              <div class="mt-8 space-y-2.5">
                <div v-for="rating in [5, 4, 3, 2, 1]" :key="rating" class="flex items-center gap-3 text-xs text-slate-600">
                  <span class="w-3 font-semibold text-slate-700">{{ rating }}</span>
                  <UIcon name="i-lucide-star" class="size-3.5 text-amber-400 fill-amber-400 shrink-0" aria-hidden="true" />
                  <div class="grow h-2.5 bg-slate-200 rounded-full overflow-hidden">
                    <div
                      class="h-full bg-amber-400 rounded-full"
                      :style="{ width: `${((business.reviews_per_rating[rating.toString() as keyof typeof business.reviews_per_rating] || 0) / business.review_count) * 100}%` }"
                    ></div>
                  </div>
                  <span class="w-8 text-right font-mono text-slate-500">
                    {{ business.reviews_per_rating[rating.toString() as keyof typeof business.reviews_per_rating] || 0 }}
                  </span>
                </div>
              </div>

              <div class="mt-8 pt-6 border-t border-slate-200">
                <a
                  :href="business.link"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-2 text-sm font-semibold text-(--brand-ink) hover:underline"
                >
                  <span>Read all reviews on Google</span>
                  <UIcon name="i-lucide-external-link" class="size-4" aria-hidden="true" />
                </a>
              </div>
            </div>

            <!-- Review Cards Column -->
            <div class="lg:col-span-7 space-y-6">
              <div
                v-for="(review, index) in business.user_reviews"
                :key="index"
                class="p-6 rounded-sm border border-slate-200 bg-white shadow-xs hover:border-slate-300 transition-colors"
              >
                <div class="flex items-start justify-between gap-4 mb-4">
                  <div class="flex items-center gap-3">
                    <img
                      v-if="review.ProfilePicture && !avatarErrors[index]"
                      :src="review.ProfilePicture"
                      :alt="`${review.Name}'s profile photo`"
                      class="size-11 rounded-full object-cover border border-slate-200"
                      width="44"
                      height="44"
                      decoding="async"
                      loading="lazy"
                      referrerpolicy="no-referrer"
                      @error="onAvatarError(index)"
                    />
                    <div
                      v-else
                      class="size-11 rounded-full bg-(--brand-soft) text-(--brand-ink) font-bold text-sm flex items-center justify-center border border-slate-200"
                    >
                      {{ getInitials(review.Name) }}
                    </div>

                    <div>
                      <h3 class="font-bold text-slate-900 text-sm sm:text-base">
                        {{ review.Name }}
                      </h3>
                      <p class="text-xs text-slate-500">
                        {{ formatDate(review.published_at) }}
                      </p>
                    </div>
                  </div>

                  <div class="flex items-center gap-0.5 text-amber-400">
                    <UIcon
                      v-for="s in review.Rating"
                      :key="s"
                      name="i-lucide-star"
                      class="size-4 fill-amber-400"
                      aria-hidden="true"
                    />
                  </div>
                </div>

                <!-- Review Text with Expand Toggle -->
                <div class="text-sm text-slate-700 leading-relaxed whitespace-pre-line">
                  <p :class="{ 'line-clamp-4': !expandedReviews[index] && review.Description.length > 220 }">
                    {{ review.Description }}
                  </p>
                  <button
                    v-if="review.Description.length > 220"
                    type="button"
                    class="mt-2 text-xs font-semibold text-(--brand-ink) hover:underline focus:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand)"
                    @click="toggleReview(index)"
                  >
                    {{ expandedReviews[index] ? 'Show less' : 'Read full review' }}
                  </button>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Visit Us / Location Section -->
      <section id="contact" class="scroll-mt-24 py-16 sm:py-24 bg-slate-50 border-b border-slate-200">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs font-bold uppercase tracking-wider text-(--brand-ink)">Contact & Location</span>
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
                Get in touch with {{ business.title }}
              </h2>
              <p class="text-slate-600 text-base leading-relaxed">
                Reach out by phone to schedule your tax preparation or financial consultation appointment.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-4 p-4 rounded-sm bg-white border border-slate-200 shadow-xs">
                  <div class="size-10 rounded-sm bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <h3 class="text-xs font-semibold text-slate-500 uppercase tracking-wide">Telephone</h3>
                    <a :href="telLink" class="text-lg font-bold text-slate-900 hover:text-(--brand-ink) transition-colors">
                      {{ business.phone }}
                    </a>
                    <p class="text-xs text-slate-500 mt-0.5">Call for appointments & inquiries</p>
                  </div>
                </div>

                <div class="flex items-start gap-4 p-4 rounded-sm bg-white border border-slate-200 shadow-xs">
                  <div class="size-10 rounded-sm bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <h3 class="text-xs font-semibold text-slate-500 uppercase tracking-wide">Google Maps Listing</h3>
                    <a
                      :href="mapDirectionsUrl"
                      target="_blank"
                      rel="noopener noreferrer"
                      class="text-sm font-semibold text-(--brand-ink) hover:underline inline-flex items-center gap-1 mt-1"
                    >
                      <span>View Location & Directions</span>
                      <UIcon name="i-lucide-external-link" class="size-3.5" aria-hidden="true" />
                    </a>
                  </div>
                </div>
              </div>
            </div>

            <!-- Embedded Map Frame -->
            <div class="lg:col-span-7">
              <div class="rounded-sm border border-slate-300 overflow-hidden shadow-sm bg-slate-200 h-96 relative">
                <iframe
                  v-if="mapEmbedUrl"
                  :src="mapEmbedUrl"
                  class="w-full h-full border-0"
                  loading="lazy"
                  title="Map showing Baxter Financial Services location"
                  referrerpolicy="no-referrer-when-downgrade"
                ></iframe>
                <div v-else class="w-full h-full flex flex-col items-center justify-center p-6 text-center bg-slate-100">
                  <UIcon name="i-lucide-map-pin" class="size-10 text-slate-400 mb-3" aria-hidden="true" />
                  <p class="text-slate-700 font-medium">Map view available on Google Maps</p>
                  <a
                    :href="business.link"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="mt-3 text-sm font-semibold text-(--brand-ink) hover:underline"
                  >
                    Open Google Maps
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-300 py-12 border-t border-slate-800">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8 pb-12 border-b border-slate-800">
          <div class="md:col-span-2 space-y-4">
            <div class="flex items-center gap-2">
              <div class="size-8 rounded-sm bg-(--brand) text-white font-bold flex items-center justify-center text-sm">
                B
              </div>
              <span class="text-xl font-bold text-white">{{ business.title }}</span>
            </div>
            <p class="text-slate-400 text-sm max-w-sm leading-relaxed">
              Client-focused accounting, tax preparation, and financial consulting with dedication to detail and peace of mind.
            </p>
          </div>

          <div>
            <h3 class="text-xs font-bold text-slate-100 uppercase tracking-wider mb-4">Quick Links</h3>
            <ul class="space-y-2.5 text-sm">
              <li v-for="item in navItems" :key="`footer-${item.href}`">
                <a :href="item.href" class="hover:text-white transition-colors">
                  {{ item.label }}
                </a>
              </li>
            </ul>
          </div>

          <div>
            <h3 class="text-xs font-bold text-slate-100 uppercase tracking-wider mb-4">Contact</h3>
            <ul class="space-y-2.5 text-sm">
              <li class="flex items-center gap-2">
                <UIcon name="i-lucide-phone" class="size-4 text-slate-400" aria-hidden="true" />
                <a :href="telLink" class="hover:text-white transition-colors">
                  {{ business.phone }}
                </a>
              </li>
              <li class="flex items-center gap-2">
                <UIcon name="i-lucide-star" class="size-4 text-amber-400" aria-hidden="true" />
                <span>{{ business.review_rating }} Rating on Google</span>
              </li>
            </ul>
          </div>
        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-slate-500">
          <p>© {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
          <p>Category: {{ business.category }}</p>
        </div>
      </div>
    </footer>
  </div>
</template>
