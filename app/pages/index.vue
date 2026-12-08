<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value || {
  longitude: 67.0346374,
  input_id: 'a46a8d33-b4d0-4394-ac0b-660b1ed7719f',
  link: 'https://www.google.com/maps/place/Dental+Solutions+Clifton/data=!4m7!3m6!1s0x3eb33dcfa143d9fd:0x6a8937b8a351f496!8m2!3d24.8316794!4d67.0346374!16s%2Fg%2F11fqd4zn_g!19sChIJ_dlDoc89sz4RlvRRo7g3iWo?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1',
  cid: '7676728305983288470',
  title: 'Dental Solutions Clifton',
  categories: ['Dental clinic'],
  category: 'Dental clinic',
  address: 'M-25, Dental Solutions Clifton, Yousuf Grand Square, near gulf shopping centre, near Teen Talwar, Block 8 Clifton, Karachi, 74700, Pakistan',
  open_hours: {
    Friday: ['5–8:30 PM'],
    Monday: ['4–8:30 PM'],
    Saturday: ['4–8:30 PM'],
    Sunday: ['Closed'],
    Thursday: ['4–8:30 PM'],
    Tuesday: ['4–8:30 PM'],
    Wednesday: ['4–8:30 PM']
  },
  popular_times: {},
  web_site: '',
  phone: '+92 333 3137190',
  plus_code: 'R2JM+MV Clifton, Karachi, Pakistan',
  review_count: 6,
  review_rating: 5,
  reviews_per_rating: { '1': 0, '2': 0, '3': 0, '4': 0, '5': 6 },
  latitude: 24.8316794,
  longtitude: 67.0346374,
  status: '',
  description: '',
  reviews_link: '',
  thumbnail: 'https://lh3.googleusercontent.com/grass-cs/AABkmLfiZTTDvnDo3WdRgM0j9jrmHw3xIHXPLlIkJsqbak0XLxKIVyfg_3AhownhF23-7XkrMTHW2SIc6nB85pZBlXjgyaab1f0EBGycLLdH9Tg4AX8dn3rBYwk4FJ_r4Hr3O29CIkj7=w408-h281-k-no',
  timezone: 'Asia/Karachi',
  price_range: '',
  data_id: '0x3eb33dcfa143d9fd:0x6a8937b8a351f496',
  street_view_url: '',
  place_id: 'ChIJ_dlDoc89sz4RlvRRo7g3iWo',
  images: [],
  reservations: null,
  order_online: null,
  menu: { link: '', source: '' },
  owner: {
    id: '103696877089364617492',
    name: 'Dental Solutions Clifton (Owner)',
    link: 'https://www.google.com/maps/contrib/103696877089364617492'
  },
  complete_address: {
    borough: 'Block 8 Clifton',
    street: 'M-25, Yousuf Grand Square, near gulf shopping centre, near Teen Talwar',
    city: 'Karachi',
    postal_code: '74700',
    state: '',
    country: 'PK'
  },
  credit_cards_accepted: null,
  about: null,
  user_reviews: [
    {
      Name: 'AYESHA AKMAL',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjUsR1RESAuGmHtvFgS1_OtORiWdzxZz0v8AR8aWHtuGyiKMQXo=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'I have done my treatment from dental Solution Clifton a few days ago...It was very Good experience total hygienic, neat nd clean , experience doctors (Specially shout out or DR UMER and DR ANUM) They know how to treat patients well....\nDr ANUM was their for give me comfort zone...😘\nI recommend u all to go there for better and satisfied treatment...😇',
      Images: null,
      When: '6 years ago',
      review_id: 'ChZDSUhNMG9nS0VJQ0FnSURNek03c2JnEAE',
      source: 'Google',
      rating_scale: 5,
      rating_float: 5,
      author_url: 'https://www.google.com/maps/contrib/107816305940846790853/reviews?hl=en-US',
      published_at: '2019-12-19T15:02:16.026343Z'
    },
    {
      Name: 'Kashmala Sikendar',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjUZY_6aETUq-NwZUfB_Wfc18TpTZQDBoMxbXlJ5_oaVCxOGCGCZ=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'I have got my filling done from here. Its still fine. Highly recommended',
      Images: null,
      When: '6 years ago',
      review_id: 'ChdDSUhNMG9nS0VJQ0FnSURNd3JxSzZnRRAB',
      source: 'Google',
      rating_scale: 5,
      rating_float: 5,
      author_url: 'https://www.google.com/maps/contrib/115025612029906362761/reviews?hl=en-US',
      published_at: '2019-12-22T16:53:26.420598Z'
    },
    {
      Name: 'waqas ahmad',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocLu_WP4a6CzLrDiBbyZo63gWwXpnvCHDmho1SFA5k_qhr3-zQ=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'Wonderful experience here with Dr. Friendly and helpful..',
      Images: null,
      When: '6 years ago',
      review_id: 'ChdDSUhNMG9nS0VJQ0FnSUNNbjRHU3FnRRAB',
      source: 'Google',
      rating_scale: 5,
      rating_float: 5,
      author_url: 'https://www.google.com/maps/contrib/114142955053670385813/reviews?hl=en-US',
      published_at: '2019-12-11T07:47:10.106054Z'
    },
    {
      Name: 'Hiba Khalid',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjWel-hGOVTnSt0QsccLkzGPBqGu4N2M6CXlBubFZZwuXhh4V0pg=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'Wonderful experience here.very much satisfied',
      Images: null,
      When: '6 years ago',
      review_id: 'ChdDSUhNMG9nS0VJQ0FnSURNd3NxQnFnRRAB',
      source: 'Google',
      rating_scale: 5,
      rating_float: 5,
      author_url: 'https://www.google.com/maps/contrib/103364603564539677582/reviews?hl=en-US',
      published_at: '2019-12-22T16:34:54.664269Z'
    },
    {
      Name: 'Umaimah Khalid',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocI1qtvHpu0BQCyUxfelNsvhDWQe7PplNQspbqvgBMk6BbJNQw=s120-c-rp-mo-br100',
      Rating: 5,
      Description: '',
      Images: null,
      When: '6 years ago',
      review_id: 'ChdDSUhNMG9nS0VJQ0FnSURNd3ByQm5nRRAB',
      source: 'Google',
      rating_scale: 5,
      rating_float: 5,
      author_url: 'https://www.google.com/maps/contrib/108191317074893859625/reviews?hl=en-US',
      published_at: '2019-12-22T16:46:31.196324Z'
    }
  ],
  user_reviews_extended: null,
  emails: null
})

const titleClean = computed(() => b.value?.title || 'Dental Solutions Clifton')
const categoryClean = computed(() => b.value?.category || 'Dental clinic')
const cityClean = computed(() => b.value?.complete_address?.city || 'Karachi')
const boroughClean = computed(() => b.value?.complete_address?.borough || 'Block 8 Clifton')
const addressClean = computed(() => b.value?.address || 'M-25, Yousuf Grand Square, Block 8 Clifton, Karachi')
const phoneClean = computed(() => b.value?.phone || '+92 333 3137190')

useSeoMeta({
  title: `${titleClean.value} | ${categoryClean.value} in ${cityClean.value}`,
  description: `Professional dental care at ${titleClean.value} located in ${boroughClean.value}, ${cityClean.value}. Patient-focused treatments in a hygienic and clean environment.`,
  ogTitle: `${titleClean.value} | ${categoryClean.value} in ${cityClean.value}`,
  ogDescription: `Professional dental care at ${titleClean.value} located in ${boroughClean.value}, ${cityClean.value}. Patient-focused treatments in a hygienic and clean environment.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${titleClean.value} | ${categoryClean.value} in ${cityClean.value}`,
  twitterDescription: `Professional dental care at ${titleClean.value} located in ${boroughClean.value}, ${cityClean.value}. Patient-focused treatments in a hygienic and clean environment.`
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

const mobileMenuOpen = ref(false)
const todayName = ref('')

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const d = new Date()
  todayName.value = days[d.getDay()] || ''
})

const reviewsList = computed(() => {
  const raw = Array.isArray(b.value?.user_reviews) ? b.value.user_reviews : []
  return raw.filter((r: any) => typeof r?.Description === 'string' && r.Description.trim().length > 0)
})

const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: ''
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrorMsg = ref('')

function submitContactForm() {
  formErrorMsg.value = ''
  if (contactForm.value.website) {
    formStatus.value = 'success'
    return
  }
  const name = contactForm.value.name.trim()
  const email = contactForm.value.email.trim()
  const phone = contactForm.value.phone.trim()
  const message = contactForm.value.message.trim()

  if (!name || name.length > 100) {
    formErrorMsg.value = 'Please enter a valid name (up to 100 characters).'
    formStatus.value = 'error'
    return
  }
  if (!email || email.length > 254 || !email.includes('@')) {
    formErrorMsg.value = 'Please enter a valid email address.'
    formStatus.value = 'error'
    return
  }
  if (!message || message.length > 2000) {
    formErrorMsg.value = 'Please enter a message (up to 2000 characters).'
    formStatus.value = 'error'
    return
  }

  formStatus.value = 'sending'
  const recipient = 'info@dentalsolutionsclifton.com' 
  const subject = encodeURIComponent(`Enquiry from ${name} via the website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${phone}\n\nMessage:\n${message}`)

  setTimeout(() => {
    window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
    formStatus.value = 'success'
  }, 300)
}
</script>

<template>
  <div class="min-h-dvh bg-slate-50 text-slate-800 font-sans antialiased selection:bg-teal-500 selection:text-white" style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #ccfbf1; --brand-ink: #115e59;">
    
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-teal-900 shadow-md">
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-2 font-bold text-xl text-slate-900 tracking-tight">
          <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-extrabold shadow-xs">
            <UIcon name="i-lucide-activity" class="size-6" />
          </div>
          <span>{{ titleClean }}</span>
        </a>

        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Treatments</a>
          <a href="#highlights" class="hover:text-(--brand) transition-colors">Highlights</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
          <a href="#location" class="hover:text-(--brand) transition-colors">Location</a>
          <a href="#contact" class="hover:text-(--brand) transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a :href="`tel:${phoneClean.replace(/\s+/g, '')}`" class="inline-flex items-center gap-2 text-sm font-semibold text-slate-900 hover:text-(--brand)">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ phoneClean }}</span>
          </a>
          <UButton as="a" href="#contact" size="md" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium shadow-sm px-5 rounded-xl cursor-pointer">
            Book Appointment
          </UButton>
        </div>

        <button 
          @click="mobileMenuOpen = !mobileMenuOpen" 
          class="md:hidden p-2 rounded-lg text-slate-600 hover:bg-slate-100"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile navigation panel -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-slate-200 bg-white px-4 pt-2 pb-6 space-y-3">
        <a @click="mobileMenuOpen = false" href="#about" class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand)">About</a>
        <a @click="mobileMenuOpen = false" href="#services" class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand)">Treatments</a>
        <a @click="mobileMenuOpen = false" href="#highlights" class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand)">Highlights</a>
        <a @click="mobileMenuOpen = false" href="#reviews" class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand)">Reviews</a>
        <a @click="mobileMenuOpen = false" href="#hours" class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand)">Hours</a>
        <a @click="mobileMenuOpen = false" href="#location" class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand)">Location</a>
        <a @click="mobileMenuOpen = false" href="#contact" class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand)">Contact</a>
        <div class="pt-2 border-t border-slate-100 flex flex-col gap-3">
          <a :href="`tel:${phoneClean.replace(/\s+/g, '')}`" class="flex items-center justify-center gap-2 py-3 rounded-xl bg-slate-100 font-semibold text-slate-900">
            <UIcon name="i-lucide-phone" class="size-5 text-(--brand)" />
            <span>{{ phoneClean }}</span>
          </a>
          <UButton @click="mobileMenuOpen = false" as="a" href="#contact" block size="lg" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium justify-center rounded-xl">
            Book Appointment
          </UButton>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden py-20 lg:py-32 bg-linear-to-b from-teal-50/50 via-white to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <div class="lg:col-span-7 space-y-6 text-left">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase shadow-2xs">
                <UIcon name="i-lucide-sparkles" class="size-3.5" />
                <span>{{ categoryClean }} in {{ boroughClean }}, {{ cityClean }}</span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-slate-900 tracking-tight text-balance leading-[1.1]">
                Advanced Dental Care with a Gentle Touch
              </h1>

              <p class="text-lg sm:text-xl text-slate-600 text-pretty max-w-2xl leading-relaxed">
                Experience comfortable, professional dental treatments at {{ titleClean }}. Providing a completely hygienic, neat, and clean environment with experienced practitioners dedicated to your oral health and comfort.
              </p>

              <div class="flex flex-wrap items-center gap-4 pt-2">
                <UButton as="a" href="#contact" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold px-8 py-4 rounded-xl shadow-md transition-all cursor-pointer">
                  Book an Appointment
                </UButton>
                <UButton as="a" :href="`tel:${phoneClean.replace(/\s+/g, '')}`" variant="outline" size="xl" class="border-slate-300 text-slate-700 hover:bg-slate-100 font-semibold px-6 py-4 rounded-xl">
                  <UIcon name="i-lucide-phone" class="size-5 mr-2 text-(--brand)" />
                  Call {{ phoneClean }}
                </UButton>
              </div>

              <div v-if="b?.review_count && b?.review_rating" class="pt-6 flex items-center gap-4 border-t border-slate-200/80">
                <div class="flex items-center text-amber-500 gap-1">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-amber-400 text-amber-400" />
                </div>
                <div>
                  <div class="text-sm font-bold text-slate-900">
                    {{ b.review_rating }}.0 Rating
                    <span class="font-normal text-slate-500">({{ b.review_count }} verified reviews)</span>
                  </div>
                  <p class="text-xs text-slate-500">Rated highly by patients for professional care and cleanliness.</p>
                </div>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-4 bg-gradient-to-tr from-teal-200/50 to-emerald-100/50 rounded-3xl filter blur-xl opacity-70"></div>
                <div class="relative rounded-2xl overflow-hidden shadow-xl border border-slate-200 bg-white">
                  <img 
                    src="https://lh3.googleusercontent.com/grass-cs/AABkmLfiZTTDvnDo3WdRgM0j9jrmHw3xIHXPLlIkJsqbak0XLxKIVyfg_3AhownhF23-7XkrMTHW2SIc6nB85pZBlXjgyaab1f0EBGycLLdH9Tg4AX8dn3rBYwk4FJ_r4Hr3O29CIkj7=w408-h281-k-no" 
                    alt="Dental Solutions Clifton clinic interior" 
                    class="w-full h-80 sm:h-96 object-cover"
                    loading="eager"
                    fetchpriority="high"
                    @error="($event.target as HTMLElement).style.display = 'none'"
                  />
                  <div class="p-6 bg-white space-y-3">
                    <div class="flex items-center justify-between">
                      <span class="text-xs font-bold uppercase tracking-wider text-teal-700 bg-teal-50 px-2.5 py-1 rounded-md">Featured Location</span>
                      <span class="text-xs text-slate-500 flex items-center gap-1">
                        <UIcon name="i-lucide-map-pin" class="size-3.5 text-slate-400" />
                        {{ boroughClean }}
                      </span>
                    </div>
                    <h3 class="font-bold text-lg text-slate-900">{{ titleClean }}</h3>
                    <p class="text-sm text-slate-600 line-clamp-2">{{ addressClean }}</p>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Highlights Section -->
      <section id="highlights" class="py-16 bg-white border-y border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            
            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-100">
              <div class="size-12 mx-auto mb-4 rounded-xl bg-teal-100 text-teal-700 flex items-center justify-center">
                <UIcon name="i-lucide-award" class="size-6" />
              </div>
              <div class="text-2xl font-black text-slate-900">{{ b?.review_rating || 5 }}.0 / 5.0</div>
              <p class="text-sm font-medium text-slate-600 mt-1">Patient Satisfaction</p>
              <span class="text-xs text-slate-400 mt-0.5 block">{{ b?.review_count || 0 }} reviews</span>
            </div>

            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-100">
              <div class="size-12 mx-auto mb-4 rounded-xl bg-teal-100 text-teal-700 flex items-center justify-center">
                <UIcon name="i-lucide-shield-check" class="size-6" />
              </div>
              <div class="text-2xl font-black text-slate-900">100%</div>
              <p class="text-sm font-medium text-slate-600 mt-1">Hygienic Standards</p>
              <span class="text-xs text-slate-400 mt-0.5 block">Neat and clean environment</span>
            </div>

            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-100">
              <div class="size-12 mx-auto mb-4 rounded-xl bg-teal-100 text-teal-700 flex items-center justify-center">
                <UIcon name="i-lucide-clock" class="size-6" />
              </div>
              <div class="text-2xl font-black text-slate-900">Evening Slots</div>
              <p class="text-sm font-medium text-slate-600 mt-1">Flexible Timings</p>
              <span class="text-xs text-slate-400 mt-0.5 block">Mon–Sat (4:00 PM onwards)</span>
            </div>

            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-100">
              <div class="size-12 mx-auto mb-4 rounded-xl bg-teal-100 text-teal-700 flex items-center justify-center">
                <UIcon name="i-lucide-map-pin" class="size-6" />
              </div>
              <div class="text-2xl font-black text-slate-900">Prime Spot</div>
              <p class="text-sm font-medium text-slate-600 mt-1">Clifton, Karachi</p>
              <span class="text-xs text-slate-400 mt-0.5 block">Near Teen Talwar</span>
            </div>

          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <span class="text-xs font-bold uppercase tracking-wider text-teal-700 bg-teal-100 px-3 py-1 rounded-full">About Our Clinic</span>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight text-balance">
                Dedicated Dental Care Centered Around Patient Comfort
              </h2>
              <p class="text-slate-600 text-lg leading-relaxed">
                Located conveniently at Yousuf Grand Square near Teen Talwar in Block 8 Clifton, Karachi, {{ titleClean }} delivers professional dental treatments in a completely neat, clean, and hygienic clinic setting.
              </p>
              <p class="text-slate-600 leading-relaxed">
                Patients consistently highlight the supportive, friendly atmosphere created by our doctors, who take the time to ensure comfort during procedures such as fillings and routine dental checkups.
              </p>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-4">
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-100 text-teal-700 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900 text-sm">Hygienic Setup</h4>
                    <p class="text-xs text-slate-500 mt-0.5">Sterilized equipment and immaculate environment.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-100 text-teal-700 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900 text-sm">Experienced Doctors</h4>
                    <p class="text-xs text-slate-500 mt-0.5">Skilled clinicians focused on patient ease.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-100 text-teal-700 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900 text-sm">Convenient Location</h4>
                    <p class="text-xs text-slate-500 mt-0.5">Near Gulf Shopping Centre & Teen Talwar.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-100 text-teal-700 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900 text-sm">Patient Guidance</h4>
                    <p class="text-xs text-slate-500 mt-0.5">Clear explanations for every dental procedure.</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-white p-8 rounded-3xl shadow-lg border border-slate-200/80 space-y-6">
                <h3 class="text-xl font-bold text-slate-900 flex items-center gap-2">
                  <UIcon name="i-lucide-building-2" class="size-5 text-(--brand)" />
                  Practice Information
                </h3>
                
                <div class="space-y-4 text-sm divide-y divide-slate-100">
                  <div class="flex items-start justify-between pt-3">
                    <span class="font-medium text-slate-500">Category</span>
                    <span class="font-semibold text-slate-900 text-right">{{ categoryClean }}</span>
                  </div>
                  <div class="flex items-start justify-between pt-3">
                    <span class="font-medium text-slate-500">Address</span>
                    <span class="font-semibold text-slate-900 text-right max-w-xs">{{ addressClean }}</span>
                  </div>
                  <div class="flex items-start justify-between pt-3">
                    <span class="font-medium text-slate-500">Phone</span>
                    <a :href="`tel:${phoneClean.replace(/\s+/g, '')}`" class="font-semibold text-(--brand) hover:underline text-right">{{ phoneClean }}</a>
                  </div>
                  <div class="flex items-start justify-between pt-3">
                    <span class="font-medium text-slate-500">Timezone</span>
                    <span class="font-semibold text-slate-900 text-right">{{ b?.timezone || 'Asia/Karachi' }}</span>
                  </div>
                </div>

                <div class="pt-2">
                  <UButton as="a" href="#contact" block size="lg" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold rounded-xl">
                    Get in Touch
                  </UButton>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Services / Treatments Section -->
      <section id="services" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-bold uppercase tracking-wider text-teal-700 bg-teal-50 px-3 py-1 rounded-full">Our Services</span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Comprehensive Dental Treatments
            </h2>
            <p class="text-slate-600 text-lg">
              We offer essential dental care procedures performed with modern tools and meticulous hygiene standards.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            
            <div class="p-8 rounded-2xl bg-slate-50 border border-slate-200/80 hover:shadow-md transition-shadow space-y-4">
              <div class="size-12 rounded-xl bg-teal-100 text-teal-700 flex items-center justify-center font-bold">
                <UIcon name="i-lucide-smile" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Dental Fillings</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Restore decayed or damaged teeth effectively with high-grade, durable filling treatments ensuring a natural look and lasting protection.
              </p>
            </div>

            <div class="p-8 rounded-2xl bg-slate-50 border border-slate-200/80 hover:shadow-md transition-shadow space-y-4">
              <div class="size-12 rounded-xl bg-teal-100 text-teal-700 flex items-center justify-center font-bold">
                <UIcon name="i-lucide-activity" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Routine Checkups & Consultations</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Regular dental examinations to detect issues early, receive expert advice, and maintain optimal oral hygiene and gum health.
              </p>
            </div>

            <div class="p-8 rounded-2xl bg-slate-50 border border-slate-200/80 hover:shadow-md transition-shadow space-y-4">
              <div class="size-12 rounded-xl bg-teal-100 text-teal-700 flex items-center justify-center font-bold">
                <UIcon name="i-lucide-heart-pulse" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Patient Comfort & Care</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Specialized patient management focused on alleviating anxiety, ensuring a comforting environment, and addressing individual dental concerns.
              </p>
            </div>

          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-teal-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight">Ready for a Healthier, Brighter Smile?</h2>
          <p class="text-teal-100 max-w-2xl mx-auto text-lg">
            Contact {{ titleClean }} today to schedule your visit or consultation at our Clifton, Karachi clinic.
          </p>
          <div class="flex flex-wrap justify-center gap-4 pt-2">
            <UButton as="a" href="#contact" size="xl" class="bg-white text-teal-900 hover:bg-teal-50 font-semibold px-8 py-4 rounded-xl shadow-md">
              Book Appointment Now
            </UButton>
            <UButton as="a" :href="`tel:${phoneClean.replace(/\s+/g, '')}`" variant="outline" size="xl" class="border-teal-700 text-white hover:bg-teal-800 font-semibold px-6 py-4 rounded-xl">
              <UIcon name="i-lucide-phone" class="size-5 mr-2 text-teal-300" />
              Call {{ phoneClean }}
            </UButton>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-bold uppercase tracking-wider text-teal-700 bg-teal-100 px-3 py-1 rounded-full">Patient Reviews</span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Selected Reviews from Our Patients
            </h2>
            <p class="text-slate-600 text-lg">
              Read authentic experiences shared by patients who visited our clinic.
            </p>
          </div>

          <div v-if="reviewsList.length > 0" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in reviewsList" :key="review.review_id" class="bg-white p-8 rounded-2xl shadow-sm border border-slate-200/80 flex flex-col justify-between space-y-6">
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center text-amber-500 gap-1">
                    <UIcon v-for="i in (review.Rating || 5)" :key="i" name="i-lucide-star" class="size-4 fill-amber-400 text-amber-400" />
                  </div>
                  <span class="text-xs text-slate-400">{{ review.When }}</span>
                </div>
                <p class="text-slate-700 text-sm leading-relaxed italic">
                  "{{ review.Description }}"
                </p>
              </div>

              <div class="flex items-center gap-3 pt-4 border-t border-slate-100">
                <div class="size-10 rounded-full bg-teal-100 text-teal-800 font-bold flex items-center justify-center shrink-0">
                  {{ review.Name ? review.Name.charAt(0) : 'P' }}
                </div>
                <div>
                  <h4 class="font-bold text-sm text-slate-900">{{ review.Name }}</h4>
                  <span class="text-xs text-slate-500">Verified Google Review</span>
                </div>
              </div>
            </div>
          </div>
          <div v-else class="text-center py-12 text-slate-500">
            No reviews available at the moment.
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto">
            <div class="text-center space-y-4 mb-16">
              <span class="text-xs font-bold uppercase tracking-wider text-teal-700 bg-teal-50 px-3 py-1 rounded-full">Schedule</span>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
                Opening Hours
              </h2>
              <p class="text-slate-600 text-lg">
                Plan your visit to our Clifton clinic according to our weekly schedule.
              </p>
            </div>

            <div class="bg-slate-50 rounded-3xl border border-slate-200/80 p-8 shadow-sm">
              <div v-if="b?.open_hours" class="divide-y divide-slate-200">
                <div v-for="(times, day) in b.open_hours" :key="day" class="py-4 flex items-center justify-between text-sm sm:text-base">
                  <span class="font-semibold" :class="day === todayName ? 'text-teal-700 font-bold' : 'text-slate-700'">
                    {{ day }} <span v-if="day === todayName" class="ml-2 text-xs bg-teal-100 text-teal-800 px-2 py-0.5 rounded-full">Today</span>
                  </span>
                  <span class="font-medium" :class="Array.isArray(times) && times[0] === 'Closed' ? 'text-rose-600 font-semibold' : 'text-slate-900'">
                    {{ Array.isArray(times) ? times.join(', ') : times }}
                  </span>
                </div>
              </div>
              <div v-else class="text-slate-500 text-center py-4">
                Opening hours information is currently unavailable.
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-24 bg-slate-50 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs font-bold uppercase tracking-wider text-teal-700 bg-teal-100 px-3 py-1 rounded-full">Find Us</span>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
                Clinic Location & Directions
              </h2>
              <p class="text-slate-600 leading-relaxed">
                Easily accessible in Block 8 Clifton, Karachi. Visit us at Yousuf Grand Square near Gulf Shopping Centre and Teen Talwar.
              </p>

              <div class="space-y-4 pt-2 text-sm">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                  <div>
                    <strong class="block text-slate-900">Address</strong>
                    <span class="text-slate-600">{{ addressClean }}</span>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-phone" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                  <div>
                    <strong class="block text-slate-900">Phone Number</strong>
                    <a :href="`tel:${phoneClean.replace(/\s+/g, '')}`" class="text-(--brand) hover:underline font-medium">{{ phoneClean }}</a>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-compass" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                  <div>
                    <strong class="block text-slate-900">Plus Code</strong>
                    <span class="text-slate-600">{{ b?.plus_code || 'R2JM+MV Clifton, Karachi' }}</span>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <UButton as="a" :href="b?.link || '#'" target="_blank" rel="noopener noreferrer" size="lg" class="bg-slate-900 hover:bg-slate-800 text-white font-semibold rounded-xl">
                  Open in Google Maps
                </UButton>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="rounded-3xl overflow-hidden shadow-lg border border-slate-200 bg-white h-96">
                <iframe 
                  v-if="b?.latitude && b?.longitude"
                  class="w-full h-full border-0"
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  :src="`https://maps.google.com/maps?q=${b.latitude},${b.longitude}&z=15&output=embed`"
                  title="Dental Solutions Clifton location map"
                ></iframe>
                <div v-else class="w-full h-full flex items-center justify-center bg-slate-100 text-slate-500 font-medium">
                  Map view unavailable
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24 bg-white border-t border-slate-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <span class="text-xs font-bold uppercase tracking-wider text-teal-700 bg-teal-50 px-3 py-1 rounded-full">FAQ</span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Frequently Asked Questions
            </h2>
            <p class="text-slate-600 text-lg">
              Find quick answers regarding our location, hours, and appointment scheduling.
            </p>
          </div>

          <div class="space-y-4">
            <details class="group bg-slate-50 rounded-2xl border border-slate-200/80 p-6 open:bg-teal-50/30 transition-colors">
              <summary class="flex justify-between items-center font-semibold text-slate-900 cursor-pointer list-none">
                <span>Where is Dental Solutions Clifton located?</span>
                <span class="transition group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500" />
                </span>
              </summary>
              <p class="mt-4 text-slate-600 text-sm leading-relaxed">
                We are located at M-25, Yousuf Grand Square, near Gulf Shopping Centre and Teen Talwar, Block 8 Clifton, Karachi.
              </p>
            </details>

            <details class="group bg-slate-50 rounded-2xl border border-slate-200/80 p-6 open:bg-teal-50/30 transition-colors">
              <summary class="flex justify-between items-center font-semibold text-slate-900 cursor-pointer list-none">
                <span>What are your operating hours?</span>
                <span class="transition group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500" />
                </span>
              </summary>
              <p class="mt-4 text-slate-600 text-sm leading-relaxed">
                We are open Monday through Saturday from 4:00 PM to 8:30 PM (Friday timings are 5:00 PM to 8:30 PM). Sunday is closed.
              </p>
            </details>

            <details class="group bg-slate-50 rounded-2xl border border-slate-200/80 p-6 open:bg-teal-50/30 transition-colors">
              <summary class="flex justify-between items-center font-semibold text-slate-900 cursor-pointer list-none">
                <span>How can I book an appointment?</span>
                <span class="transition group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500" />
                </span>
              </summary>
              <p class="mt-4 text-slate-600 text-sm leading-relaxed">
                You can easily contact us directly via phone at {{ phoneClean }} or use the contact form on this page to send an enquiry.
              </p>
            </details>

            <details class="group bg-slate-50 rounded-2xl border border-slate-200/80 p-6 open:bg-teal-50/30 transition-colors">
              <summary class="flex justify-between items-center font-semibold text-slate-900 cursor-pointer list-none">
                <span>What treatments are provided at the clinic?</span>
                <span class="transition group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500" />
                </span>
              </summary>
              <p class="mt-4 text-slate-600 text-sm leading-relaxed">
                We provide professional dental treatments including dental fillings, routine consultations, and patient-focused oral care in a hygienic environment.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-slate-50 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs font-bold uppercase tracking-wider text-teal-700 bg-teal-100 px-3 py-1 rounded-full">Contact Us</span>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
                Get in Touch With Our Team
              </h2>
              <p class="text-slate-600 leading-relaxed">
                Have questions or want to book an appointment? Reach out via phone or fill out the enquiry form.
              </p>

              <div class="space-y-4 pt-4 text-sm">
                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-xl bg-teal-100 text-teal-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <strong class="block text-slate-900">Phone</strong>
                    <a :href="`tel:${phoneClean.replace(/\s+/g, '')}`" class="text-(--brand) font-semibold hover:underline">{{ phoneClean }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-xl bg-teal-100 text-teal-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <strong class="block text-slate-900">Location</strong>
                    <span class="text-slate-600">{{ addressClean }}</span>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="bg-white p-8 sm:p-10 rounded-3xl shadow-lg border border-slate-200/80">
                <h3 class="text-xl font-bold text-slate-900 mb-2">Send an Enquiry</h3>
                <p class="text-sm text-slate-500 mb-6">Fill out the form below to prepare your message in your email application.</p>

                <form @submit.prevent="submitContactForm" class="space-y-5">
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website">Website</label>
                    <input type="text" id="website" v-model="contactForm.website" tabindex="-1" autocomplete="off" />
                  </div>

                  <div>
                    <label for="contact-name" class="block text-sm font-semibold text-slate-700 mb-1.5">Full Name <span class="text-rose-500">*</span></label>
                    <input 
                      type="text" 
                      id="contact-name" 
                      v-model="contactForm.name" 
                      required 
                      maxlength="100"
                      autocomplete="name"
                      placeholder="Your full name"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:outline-hidden focus:ring-2 focus:ring-teal-500 focus:border-transparent text-sm bg-slate-50"
                    />
                  </div>

                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                    <div>
                      <label for="contact-email" class="block text-sm font-semibold text-slate-700 mb-1.5">Email Address <span class="text-rose-500">*</span></label>
                      <input 
                        type="email" 
                        id="contact-email" 
                        v-model="contactForm.email" 
                        required 
                        maxlength="254"
                        autocomplete="email"
                        placeholder="your.email@example.com"
                        class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:outline-hidden focus:ring-2 focus:ring-teal-500 focus:border-transparent text-sm bg-slate-50"
                      />
                    </div>

                    <div>
                      <label for="contact-phone" class="block text-sm font-semibold text-slate-700 mb-1.5">Phone Number (Optional)</label>
                      <input 
                        type="tel" 
                        id="contact-phone" 
                        v-model="contactForm.phone" 
                        maxlength="30"
                        autocomplete="tel"
                        placeholder="+92 ..."
                        class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:outline-hidden focus:ring-2 focus:ring-teal-500 focus:border-transparent text-sm bg-slate-50"
                      />
                    </div>
                  </div>

                  <div>
                    <label for="contact-message" class="block text-sm font-semibold text-slate-700 mb-1.5">Message <span class="text-rose-500">*</span></label>
                    <textarea 
                      id="contact-message" 
                      v-model="contactForm.message" 
                      required 
                      rows="4" 
                      maxlength="2000"
                      placeholder="How can we help you with your dental care?"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:outline-hidden focus:ring-2 focus:ring-teal-500 focus:border-transparent text-sm bg-slate-50"
                    ></textarea>
                  </div>

                  <div v-if="formStatus === 'error'" class="p-4 rounded-xl bg-rose-50 text-rose-700 text-sm font-medium" aria-live="polite">
                    {{ formErrorMsg }}
                  </div>

                  <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-teal-50 text-teal-800 text-sm font-medium" aria-live="polite">
                    Your email app should have opened with your message. If it did not, please contact us directly at <a href="mailto:info@dentalsolutionsclifton.com" class="underline font-bold">info@dentalsolutionsclifton.com</a>.
                  </div>

                  <div>
                    <button 
                      type="submit" 
                      :disabled="formStatus === 'sending'"
                      class="w-full py-4 px-6 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold text-base shadow-md transition-all cursor-pointer disabled:opacity-50"
                    >
                      {{ formStatus === 'sending' ? 'Preparing email...' : 'Send Enquiry' }}
                    </button>
                    <p class="text-xs text-slate-400 text-center mt-3">This form opens your email app with your message ready to send.</p>
                  </div>
                </form>
              </div>
            </div>

          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-400 py-16 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid grid-cols-1 md:grid-cols-12 gap-12 pb-12 border-b border-slate-800">
        
        <div class="md:col-span-5 space-y-4">
          <div class="flex items-center gap-2 font-bold text-xl text-white">
            <div class="size-8 rounded-lg bg-teal-500 text-white flex items-center justify-center font-bold">
              <UIcon name="i-lucide-activity" class="size-5" />
            </div>
            <span>{{ titleClean }}</span>
          </div>
          <p class="text-sm text-slate-400 leading-relaxed max-w-sm">
            Professional dental treatments in a hygienic, clean, and welcoming environment in Block 8 Clifton, Karachi.
          </p>
          <div class="text-sm text-slate-300">
            <strong>Phone:</strong> <a :href="`tel:${phoneClean.replace(/\s+/g, '')}`" class="hover:text-white">{{ phoneClean }}</a>
          </div>
        </div>

        <div class="md:col-span-3 space-y-4">
          <h4 class="font-bold text-white text-sm uppercase tracking-wider">Quick Links</h4>
          <ul class="space-y-2 text-sm">
            <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
            <li><a href="#services" class="hover:text-white transition-colors">Treatments</a></li>
            <li><a href="#highlights" class="hover:text-white transition-colors">Highlights</a></li>
            <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
            <li><a href="#hours" class="hover:text-white transition-colors">Opening Hours</a></li>
            <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
            <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
          </ul>
        </div>

        <div class="md:col-span-4 space-y-4">
          <h4 class="font-bold text-white text-sm uppercase tracking-wider">Location & Hours</h4>
          <p class="text-sm text-slate-400">{{ addressClean }}</p>
          <p class="text-sm text-slate-400">Mon–Sat: 4:00 PM – 8:30 PM (Fri: 5:00 PM – 8:30 PM)</p>
        </div>

      </div>

      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-slate-500">
        <p>&copy; {{ new Date().getFullYear() }} {{ titleClean }}. All rights reserved.</p>
        <p class="mt-4 sm:mt-0">Professional Dental Clinic in {{ cityClean }}</p>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-slate-200 p-3 pb-[env(safe-area-inset-bottom)] flex items-center gap-3">
      <a :href="`tel:${phoneClean.replace(/\s+/g, '')}`" class="flex-1 flex items-center justify-center gap-2 py-3 rounded-xl bg-slate-100 font-semibold text-slate-900 text-sm">
        <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
        <span>Call Now</span>
      </a>
      <UButton as="a" href="#contact" class="flex-1 py-3 bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold justify-center rounded-xl text-sm">
        Book Visit
      </UButton>
    </div>

  </div>
</template>
