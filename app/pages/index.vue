<script setup lang="ts">
definePageMeta({ colorMode: 'light' })

const brandColors = {
  '--brand': '#0f766e',
  '--brand-dark': '#115e59',
  '--brand-soft': '#f0fdf4',
  '--brand-ink': '#042f2e',
}

const business = {
  title: 'Platinum Events, PR & Marketing',
  category: 'Event planner',
  categories: [
    'Event planner',
    'Event management company',
    'Event venue',
    'Social services organization',
    'Wedding bakery',
    'Wedding photographer',
    'Wedding planner',
    'Wedding service',
    'Wedding store',
    'Wedding venue'
  ],
  address: 'OFFICE 404, 4TH FLOOR MUHAMMAD GULISTAN KHAN HOUSE, Jinnah Ave, G 7/3 Blue Area, Islamabad, 44000, Pakistan',
  complete_address: {
    borough: 'Block F G 7/3 Blue Area',
    street: 'OFFICE 404, 4TH FLOOR MUHAMMAD GULISTAN KHAN HOUSE, Jinnah Ave',
    city: 'Islamabad',
    postal_code: '44000',
    state: '',
    country: 'PK'
  },
  phone: '+92 321 8567915',
  web_site: '',
  review_count: 16,
  review_rating: 4.6,
  reviews_per_rating: {
    '1': 1,
    '2': 0,
    '3': 1,
    '4': 0,
    '5': 14
  },
  latitude: 33.7155628,
  longitude: 73.0687499,
  timezone: 'Asia/Karachi',
  thumbnail: 'https://lh3.googleusercontent.com/grass-cs/AABkmLdaq3E-QPZNXaEZSJXmoakeLG8RJRDqG_yu8kK043YFEIwyy9F-XxPyhJuGaOesZbFhe5901iSvqfUzDylM9-kvcrD1IlmE3MTIQSVeyuTIOUpAr0mzf5Mtl3DLd69YUf6Ah6nbdw=w426-h240-k-no',
  open_hours: {
    Monday: ['Open 24 hours'],
    Tuesday: ['Open 24 hours'],
    Wednesday: ['Open 24 hours'],
    Thursday: ['Open 24 hours'],
    Friday: ['Open 24 hours'],
    Saturday: ['Open 24 hours'],
    Sunday: ['Open 24 hours']
  },
  user_reviews: [
    {
      Name: 'Filum Kaar',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjVytctfyxNHR1Rdhaf9YNS1a0yqdWsplQsNPYlPbuIVKWI0UlY=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'A team of truly professional and trained staff working under the leadership of faheem UL Hassan, ceo of platinum events. We wish him best of luck for their future endeavors.',
      published_at: '2021-10-12T13:01:45.44358Z'
    },
    {
      Name: 'پیغام بلوچ دا',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjXwRz82ZflJG7es_6xQdjBVE-_vRvtJq2zkzS_K-NlemCLp97I=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'i have found team platinum events very professional. they have made our day and we recommend them for your upcoming events.',
      published_at: '2022-07-05T14:56:14.537145Z'
    },
    {
      Name: 'Sunny Tarar',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocJEMdnIFK47sB3tzHNfv6HBb0VzDSC7u1CQG7yYcBYDOl3u1g=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'Hwppy with quality services and food. Thumbs up and keep the good work going on.',
      published_at: '2021-07-03T09:59:59.373904Z'
    },
    {
      Name: 'PAKISTAN HAMARI JAAN',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjUy8Ogd4D22EyNJVwf-4O4GT2BNrzQvwW-VRPN_o6IjUUr5846e=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'excellent work',
      published_at: '2020-09-17T19:36:36.14505Z'
    },
    {
      Name: 'Usman Karim',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjW7vfH52KtrVdHOcxvEW_AwuUwu7RLL83mNDFgF5_0_tr30FKFw=s120-c-rp-mo-ba12-br100',
      Rating: 5,
      Description: 'Good madrsa',
      published_at: '2021-06-03T16:11:49.67355Z'
    }
  ]
}

const mobileMenuOpen = ref(false)
const todayDayName = ref<string | null>(null)

onMounted(() => {
  try {
    todayDayName.value = new Intl.DateTimeFormat('en-US', {
      weekday: 'long',
      timeZone: business.timezone
    }).format(new Date())
  } catch {
    todayDayName.value = null
  }
})

const cleanPhoneTel = computed(() => business.phone.replace(/[^+\d]/g, ''))
const formattedAddress = computed(() => {
  const p = business.complete_address
  const parts = [p.street, p.borough, p.city, p.postal_code].filter(Boolean)
  return parts.length ? parts.join(', ') : business.address
})

const directionsUrl = computed(() => {
  if (business.latitude && business.longitude) {
    return `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(formattedAddress.value)}`
})

const mapEmbedUrl = computed(() => {
  if (business.latitude && business.longitude) {
    return `https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`
  }
  return `https://www.google.com/maps?q=${encodeURIComponent(formattedAddress.value)}&output=embed`
})

const starRatingPercentage = computed(() => (business.review_rating / 5) * 100)

const ratingDistributionBars = computed(() => {
  const total = business.review_count || 1
  return Object.entries(business.reviews_per_rating).map(([stars, count]) => ({
    stars,
    count,
    percentage: (count / total) * 100
  })).reverse()
})

const imageLoadError = ref(false)
const handleImageError = () => {
  imageLoadError.value = true
}

const formatReviewDate = (isoString: string) => {
  try {
    const d = new Date(isoString)
    return new Intl.DateTimeFormat('en-US', { month: 'short', year: 'numeric' }).format(d)
  } catch {
    return ''
  }
}

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: 'Platinum Events, PR & Marketing | Event planner in Islamabad',
  description: 'Professional event planning, PR, marketing, wedding organization, and venue coordination in Blue Area, Islamabad. Rated 4.6 on Google.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: 'Platinum Events, PR & Marketing',
  twitterDescription: 'Professional event planning, PR, marketing, and wedding organization in Islamabad.'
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
</script>

<template>
  <div class="min-h-dvh bg-white text-stone-900 font-sans antialiased selection:bg-teal-100 selection:text-teal-900" :style="brandColors">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-stone-900">
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-stone-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="font-serif text-lg sm:text-xl font-bold tracking-tight text-stone-900 truncate pr-4">
          {{ business.title }}
        </a>

        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-stone-600">
          <a href="#about" class="hover:text-stone-900 transition-colors">About</a>
          <a href="#services" class="hover:text-stone-900 transition-colors">Services</a>
          <a href="#reviews" class="hover:text-stone-900 transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-stone-900 transition-colors">Hours</a>
          <a href="#contact" class="hover:text-stone-900 transition-colors">Contact</a>
        </nav>

        <div class="hidden sm:flex items-center gap-3">
          <a
            :href="`tel:${cleanPhoneTel}`"
            class="inline-flex items-center justify-center px-4 py-2.5 rounded-lg text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-xs transition-all duration-200 motion-reduce:transition-none"
          >
            <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
            Call Now
          </a>
        </div>

        <button
          type="button"
          class="md:hidden p-2 rounded-lg text-stone-600 hover:text-stone-900 hover:bg-stone-100 transition-colors"
          aria-label="Toggle mobile menu"
          :aria-expanded="mobileMenuOpen"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
        </button>
      </div>

      <!-- Mobile menu drawer -->
      <div v-if="mobileMenuOpen" class="md:hidden border-b border-stone-200 bg-white px-4 pt-2 pb-6 space-y-3">
        <a
          href="#about"
          class="block px-3 py-2 rounded-md text-base font-medium text-stone-700 hover:bg-stone-50"
          @click="mobileMenuOpen = false"
        >
          About
        </a>
        <a
          href="#services"
          class="block px-3 py-2 rounded-md text-base font-medium text-stone-700 hover:bg-stone-50"
          @click="mobileMenuOpen = false"
        >
          Services
        </a>
        <a
          href="#reviews"
          class="block px-3 py-2 rounded-md text-base font-medium text-stone-700 hover:bg-stone-50"
          @click="mobileMenuOpen = false"
        >
          Reviews
        </a>
        <a
          href="#hours"
          class="block px-3 py-2 rounded-md text-base font-medium text-stone-700 hover:bg-stone-50"
          @click="mobileMenuOpen = false"
        >
          Hours
        </a>
        <a
          href="#contact"
          class="block px-3 py-2 rounded-md text-base font-medium text-stone-700 hover:bg-stone-50"
          @click="mobileMenuOpen = false"
        >
          Contact
        </a>
        <div class="pt-2">
          <a
            :href="`tel:${cleanPhoneTel}`"
            class="w-full flex items-center justify-center px-4 py-3 rounded-lg text-sm font-semibold text-white bg-(--brand)"
          >
            <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
            Call Now
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-stone-50 py-20 lg:py-28">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-star" class="w-3.5 h-3.5 text-amber-500 fill-amber-500" />
                <span>{{ business.review_rating }} on Google &middot; {{ business.review_count }} verified reviews</span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-serif font-bold text-stone-900 tracking-tight text-balance">
                {{ business.title }}
              </h1>

              <p class="text-lg sm:text-xl text-stone-600 max-w-2xl mx-auto lg:mx-0 font-normal leading-relaxed text-pretty">
                Professional event planning, PR, and marketing services in Blue Area, Islamabad. Led by experienced specialists dedicated to flawless execution for your corporate and social gatherings.
              </p>

              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-4">
                <a
                  :href="`tel:${cleanPhoneTel}`"
                  class="w-full sm:w-auto inline-flex items-center justify-center px-6 py-3.5 rounded-lg text-base font-medium text-white bg-(--brand) hover:bg-(--brand-dark) shadow-sm transition-all duration-200"
                >
                  <UIcon name="i-lucide-phone" class="w-5 h-5 mr-2" />
                  Call {{ business.phone }}
                </a>
                <a
                  :href="directionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="w-full sm:w-auto inline-flex items-center justify-center px-6 py-3.5 rounded-lg text-base font-medium text-stone-700 bg-white border border-stone-300 hover:bg-stone-50 transition-colors"
                >
                  <UIcon name="i-lucide-map-pin" class="w-5 h-5 mr-2 text-stone-500" />
                  Get Directions
                </a>
              </div>
            </div>

            <div class="lg:col-span-5 flex justify-center">
              <div v-if="!imageLoadError" class="relative w-full max-w-md aspect-4/3 rounded-2xl overflow-hidden shadow-xl bg-stone-200 border border-stone-200">
                <img
                  :src="business.thumbnail"
                  :alt="`${business.title} – ${business.category}`"
                  width="426"
                  height="240"
                  class="w-full h-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  @error="handleImageError"
                />
              </div>
              <div v-else class="w-full max-w-md aspect-4/3 rounded-2xl bg-stone-100 border border-stone-200 flex flex-col items-center justify-center p-8 text-stone-400">
                <UIcon name="i-lucide-calendar" class="w-12 h-12 mb-2 text-stone-300" />
                <span class="text-sm font-medium">Professional Event Planning</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Strip -->
      <section class="border-y border-stone-200 bg-white py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="space-y-1">
              <span class="text-xs font-semibold tracking-wider text-stone-500 uppercase">Category</span>
              <p class="text-sm sm:text-base font-semibold text-stone-900">{{ business.category }}</p>
            </div>
            <div class="space-y-1">
              <span class="text-xs font-semibold tracking-wider text-stone-500 uppercase">Rating</span>
              <p class="text-sm sm:text-base font-semibold text-stone-900 flex items-center justify-center gap-1">
                <UIcon name="i-lucide-star" class="w-4 h-4 text-amber-500 fill-amber-500" />
                {{ business.review_rating }} / 5.0 ({{ business.review_count }} reviews)
              </p>
            </div>
            <div class="space-y-1">
              <span class="text-xs font-semibold tracking-wider text-stone-500 uppercase">Location</span>
              <p class="text-sm sm:text-base font-semibold text-stone-900">Blue Area, Islamabad</p>
            </div>
            <div class="space-y-1">
              <span class="text-xs font-semibold tracking-wider text-stone-500 uppercase">Availability</span>
              <p class="text-sm sm:text-base font-semibold text-stone-900">Open 24 Hours</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-6">
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-stone-900 tracking-tight">
              About Platinum Events, PR & Marketing
            </h2>
            <p class="text-lg text-stone-600 leading-relaxed font-normal">
              Located in the heart of Islamabad at Jinnah Avenue, Blue Area, Platinum Events delivers professional event planning, PR, and marketing services. Reviewers consistently note our trained staff and dedication to making events seamless and memorable.
            </p>
            <div class="pt-4 flex flex-wrap justify-center gap-3">
              <span
                v-for="cat in business.categories.slice(0, 6)"
                :key="cat"
                class="inline-flex items-center px-3 py-1 rounded-md bg-stone-100 text-stone-700 text-sm font-medium"
              >
                {{ cat }}
              </span>
            </div>
          </div>
        </div>
      </section>

      <!-- Services & Offerings -->
      <section id="services" class="py-20 bg-stone-50 border-y border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-4">
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-stone-900 tracking-tight">
              Our Professional Services
            </h2>
            <p class="text-stone-600 text-base">
              Comprehensive event planning and public relations tailored to corporate functions, social gatherings, and wedding celebrations.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div
              v-for="service in business.categories"
              :key="service"
              class="bg-white p-6 rounded-xl border border-stone-200 shadow-xs hover:border-stone-300 transition-all flex flex-col justify-between"
            >
              <div class="space-y-3">
                <div class="w-10 h-10 rounded-lg bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold">
                  <UIcon name="i-lucide-calendar" class="w-5 h-5" />
                </div>
                <h3 class="text-lg font-serif font-semibold text-stone-900">{{ service }}</h3>
                <p class="text-sm text-stone-600">
                  Expert coordination and dedicated execution for your {{ service.toLowerCase() }} needs in Islamabad.
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-stone-100">
                <a
                  :href="`tel:${cleanPhoneTel}`"
                  class="inline-flex items-center text-sm font-semibold text-(--brand) hover:underline"
                >
                  Inquire Now <UIcon name="i-lucide-arrow-right" class="w-4 h-4 ml-1" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-4">
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-stone-900 tracking-tight">
              Trusted by Our Clients
            </h2>
            <p class="text-stone-600 text-base">
              Here is what clients have shared about working with our professional team.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-stone-50 p-8 rounded-2xl border border-stone-200 space-y-4">
              <div class="flex text-amber-500">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-4 h-4 fill-amber-500" />
              </div>
              <p class="text-stone-700 italic text-sm leading-relaxed">
                &ldquo;A team of truly professional and trained staff working under the leadership of the CEO. Highly recommended.&rdquo;
              </p>
              <div class="text-xs font-semibold text-stone-900">&mdash; Filum Kaar</div>
            </div>

            <div class="bg-stone-50 p-8 rounded-2xl border border-stone-200 space-y-4">
              <div class="flex text-amber-500">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-4 h-4 fill-amber-500" />
              </div>
              <p class="text-stone-700 italic text-sm leading-relaxed">
                &ldquo;They have made our day and we recommend them for your upcoming events.&rdquo;
              </p>
              <div class="text-xs font-semibold text-stone-900">&mdash; پیغام بلوچ دا</div>
            </div>

            <div class="bg-stone-50 p-8 rounded-2xl border border-stone-200 space-y-4">
              <div class="flex text-amber-500">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-4 h-4 fill-amber-500" />
              </div>
              <p class="text-stone-700 italic text-sm leading-relaxed">
                &ldquo;Happy with quality services and food. Thumbs up and keep the good work going on.&rdquo;
              </p>
              <div class="text-xs font-semibold text-stone-900">&mdash; Sunny Tarar</div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 bg-stone-50 border-y border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            <div class="lg:col-span-4 space-y-6">
              <h2 class="text-3xl font-serif font-bold text-stone-900 tracking-tight">Client Ratings</h2>
              <div class="bg-white p-6 rounded-2xl border border-stone-200 shadow-xs space-y-4">
                <div class="flex items-baseline gap-3">
                  <span class="text-5xl font-bold font-serif text-stone-900">{{ business.review_rating }}</span>
                  <div>
                    <div class="flex text-amber-500 mb-1">
                      <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-4 h-4 fill-amber-500" />
                    </div>
                    <span class="text-xs text-stone-500">Based on {{ business.review_count }} Google reviews</span>
                  </div>
                </div>

                <div class="space-y-2 pt-2 border-t border-stone-100">
                  <div v-for="bar in ratingDistributionBars" :key="bar.stars" class="flex items-center gap-3 text-xs text-stone-600">
                    <span class="w-8">{{ bar.stars }} star</span>
                    <div class="flex-1 h-2 bg-stone-100 rounded-full overflow-hidden">
                      <div class="h-full bg-amber-400 rounded-full" :style="{ width: `${bar.percentage}%` }"></div>
                    </div>
                    <span class="w-6 text-right">{{ bar.count }}</span>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-8 space-y-6">
              <h3 class="text-xl font-serif font-semibold text-stone-900">Selected Google Reviews</h3>
              <div class="space-y-4">
                <div
                  v-for="(review, index) in business.user_reviews"
                  :key="index"
                  class="bg-white p-6 rounded-xl border border-stone-200 shadow-xs space-y-4"
                >
                  <div class="flex items-center justify-between">
                    <div class="flex items-center gap-3">
                      <img
                        :src="review.ProfilePicture"
                        :alt="review.Name"
                        width="40"
                        height="40"
                        class="w-10 h-10 rounded-full object-cover bg-stone-200"
                        referrerpolicy="no-referrer"
                      />
                      <div>
                        <h4 class="text-sm font-semibold text-stone-900">{{ review.Name }}</h4>
                        <span class="text-xs text-stone-500">{{ formatReviewDate(review.published_at) }}</span>
                      </div>
                    </div>
                    <div class="flex text-amber-500">
                      <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="w-3.5 h-3.5 fill-amber-500" />
                    </div>
                  </div>
                  <p class="text-sm text-stone-700 whitespace-pre-line leading-relaxed">
                    {{ review.Description }}
                  </p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours -->
      <section id="hours" class="py-20 bg-white">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-12 space-y-4">
            <h2 class="text-3xl font-serif font-bold text-stone-900 tracking-tight">Opening Hours</h2>
            <p class="text-stone-600 text-sm">Platinum Events is available according to the schedule below.</p>
          </div>

          <div class="bg-stone-50 rounded-2xl border border-stone-200 overflow-hidden shadow-xs">
            <div
              v-for="(times, day) in business.open_hours"
              :key="day"
              class="flex items-center justify-between px-6 py-4 border-b border-stone-200 last:border-none text-sm"
              :class="{ 'bg-teal-50/60 font-semibold': todayDayName === day }"
            >
              <span class="text-stone-900 flex items-center gap-2">
                {{ day }}
                <span v-if="todayDayName === day" class="text-xs px-2 py-0.5 rounded-full bg-(--brand) text-white font-normal">Today</span>
              </span>
              <span class="text-stone-600">
                {{ times.join(', ') }}
              </span>
            </div>
          </div>
        </div>
      </section>

      <!-- Visit Us & Map -->
      <section id="contact" class="py-20 bg-stone-50 border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <h2 class="text-3xl font-serif font-bold text-stone-900 tracking-tight">Visit Our Office</h2>
              <p class="text-stone-600 text-sm leading-relaxed">
                Stop by our office in Blue Area, Islamabad, or reach out via phone for your upcoming event requirements.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3">
                  <div class="w-10 h-10 rounded-lg bg-white border border-stone-200 flex items-center justify-center shrink-0 text-stone-700">
                    <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                  </div>
                  <div>
                    <h3 class="text-sm font-semibold text-stone-900">Address</h3>
                    <p class="text-sm text-stone-600 mt-0.5">{{ formattedAddress }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="w-10 h-10 rounded-lg bg-white border border-stone-200 flex items-center justify-center shrink-0 text-stone-700">
                    <UIcon name="i-lucide-phone" class="w-5 h-5" />
                  </div>
                  <div>
                    <h3 class="text-sm font-semibold text-stone-900">Phone</h3>
                    <a :href="`tel:${cleanPhoneTel}`" class="text-sm text-(--brand) hover:underline mt-0.5 block font-medium">
                      {{ business.phone }}
                    </a>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <a
                  :href="directionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center px-6 py-3 rounded-lg text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-xs transition-colors"
                >
                  <UIcon name="i-lucide-map-pin" class="w-4 h-4 mr-2" />
                  Get Directions on Google Maps
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="w-full h-96 rounded-2xl overflow-hidden border border-stone-200 shadow-md bg-stone-200">
                <iframe
                  :src="mapEmbedUrl"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  allowfullscreen
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  :title="`Map showing ${business.title}`"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-stone-900 text-stone-400 py-16 border-t border-stone-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8 mb-12">
          <div class="md:col-span-2 space-y-4">
            <span class="font-serif text-xl font-bold text-white">{{ business.title }}</span>
            <p class="text-sm text-stone-400 max-w-sm">
              Professional event planning, public relations, and marketing solutions based in Blue Area, Islamabad.
            </p>
          </div>

          <div class="space-y-3">
            <h4 class="text-sm font-semibold text-white uppercase tracking-wider">Navigation</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-3">
            <h4 class="text-sm font-semibold text-white uppercase tracking-wider">Contact</h4>
            <ul class="space-y-2 text-sm">
              <li><a :href="`tel:${cleanPhoneTel}`" class="hover:text-white transition-colors">{{ business.phone }}</a></li>
              <li><span class="block">Islamabad, Pakistan</span></li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-stone-800 flex flex-col sm:flex-row items-center justify-between text-xs text-stone-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
          <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="hover:text-stone-300 transition-colors">
            View on Google Maps
          </a>
        </div>
      </div>
    </footer>
  </div>
</template>
