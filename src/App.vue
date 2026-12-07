<template>
  <CollectionView v-if="currentPage === 'collection'" @back-home="currentPage = 'home'" />

  <div v-else class="page-wrapper">
    <!-- Hero and navigation section -->
    <div class="hero-wrapper">
      <div class="hero-bg">
        <div class="hero-overlay"></div>
      </div>

      <header class="navbar">
        <div class="navbar-container">
          <a href="#" class="brand-logo" @click.prevent="currentPage = 'home'">
            <span class="brand-top">YOUR</span>
            <span class="brand-bottom">BUSINESS</span>
          </a>

          <nav class="nav-links" :class="{ 'is-open': mobileMenuOpen }">
            <a
              v-for="link in navLinks"
              :key="link.label"
              :href="link.href"
              class="nav-item"
              @click="handleNavClick($event, link)"
            >
              {{ link.label }}
            </a>
          </nav>

          <div class="nav-actions">
            <button class="lang-btn" @click="toggleLang" aria-label="Change language">
              {{ currentLang }}
            </button>
            <a
              href="#collection"
              class="btn-primary btn-nav"
              @click.prevent="goToCollection"
            >
              View collection
            </a>
            <button
              class="menu-toggle"
              @click="mobileMenuOpen = !mobileMenuOpen"
              aria-label="Toggle menu"
            >
              <span></span>
              <span></span>
            </button>
          </div>
        </div>
      </header>

      <main class="hero-content">
        <div class="hero-container">
          <div class="hero-text-block">
            <div class="eyebrow">
              <span class="eyebrow-line"></span>
              <span class="eyebrow-text">AUTOMOTIVE COLLECTION 2026 / 2027</span>
            </div>

            <h1 class="hero-title">
              DON'T JUST<br />
              LOOK AT IT.<br />
              FEEL IT.
            </h1>

            <p class="hero-description">
              Cars designed for the joy of driving. Design, mechanics, and emotion
              come together in a collection for those who live behind the wheel.
            </p>

            <div class="hero-cta-group">
              <a
                href="#collection"
                class="btn-primary btn-hero"
                @click.prevent="goToCollection"
              >
                Explore the collection
              </a>

              <button class="btn-ghost" @click="isVideoModalOpen = true">
                <svg
                  class="play-icon"
                  width="10"
                  height="12"
                  viewBox="0 0 10 12"
                  fill="none"
                  xmlns="http://www.w3.org/2000/svg"
                >
                  <path
                    d="M1 1.5L8.5 6L1 10.5V1.5Z"
                    stroke="currentColor"
                    stroke-width="1.3"
                    stroke-linejoin="round"
                  />
                </svg>
                <span>Watch the film</span>
              </button>
            </div>
          </div>

          <div class="hero-highlights">
            <div
              v-for="item in highlights"
              :key="item"
              class="highlight-item"
            >
              <svg
                class="check-icon"
                width="12"
                height="10"
                viewBox="0 0 12 10"
                fill="none"
                xmlns="http://www.w3.org/2000/svg"
              >
                <path
                  d="M1 5L4.3 8.3L11 1.5"
                  stroke="#E59858"
                  stroke-width="1.4"
                  stroke-linecap="round"
                  stroke-linejoin="round"
                />
              </svg>
              <span>{{ item }}</span>
            </div>
          </div>
        </div>
      </main>
    </div>

    <!-- Section 01: Brand story and metrics -->
    <section id="about" class="story-section">
      <div class="section-container">
        <div class="story-top-grid">
          <div>
            <span class="section-eyebrow">01 / IT'S NOT JUST A CAR. IT'S A STORY.</span>
            <p class="story-lead-note">
              We were born to find cars worth driving. We exist to make every journey an experience.
            </p>
          </div>

          <div>
            <h2 class="story-headline">
              Some cars aren't just looked at. They're felt from behind the wheel.
            </h2>
            <p class="story-body">
              We're not just looking for a car. We're looking for an experience. Design, mechanics,
              character, and emotion come together in a collection for those who live behind the wheel.
            </p>
          </div>
        </div>

        <div class="metrics-grid">
          <div v-for="metric in metrics" :key="metric.label" class="metric-item">
            <div class="metric-value">{{ metric.value }}</div>
            <div class="metric-label">{{ metric.label }}</div>
          </div>
        </div>
      </div>
    </section>

    <!-- Section 02: Curated collections -->
    <section id="collection" class="collections-section">
      <div class="section-container">
        <div class="collections-header">
          <div>
            <span class="section-eyebrow">02 / CHOOSE YOUR NEXT CAR</span>
            <h2 class="section-title">
              Three collections. A<br />
              thousand ways to drive.
            </h2>
          </div>

          <p class="collections-header-copy">
            From an elegant classic to a road car with personality. Find the vehicle that best defines you.
          </p>
        </div>

        <div class="collections-grid">
          <article
            v-for="item in collections"
            :key="item.code"
            class="collection-card"
          >
            <div class="card-media">
              <img
                :src="item.image"
                :alt="item.title"
                class="card-media-img"
                loading="lazy"
                @error="handleImageError"
              />
              <div class="card-media-gradient"></div>
              <span class="card-badge">{{ item.badge }}</span>
              <span class="card-code">{{ item.code }}</span>
            </div>

            <div class="card-body">
              <div class="card-title-row">
                <h3 class="card-title">{{ item.title }}</h3>
                <a
                  href="#collection"
                  class="card-arrow"
                  :aria-label="'Explore ' + item.title"
                  @click.prevent="goToCollection"
                >↗</a>
              </div>

              <p class="card-subtitle">{{ item.subtitle }}</p>

              <div class="card-tags">
                <span class="tag-pill">{{ item.primaryTag }}</span>
                <span class="tag-text">{{ item.secondaryTag }}</span>
              </div>

              <div class="card-footer">
                <div class="price-block">
                  <span class="price-from">From</span>
                  <span class="price-amount">{{ item.price }}</span>
                </div>
                <span class="price-note">base price</span>
              </div>
            </div>
          </article>
        </div>

        <div class="collections-bottom-bar">
          <p class="collections-footnote">
            Your style, your budget, your use? We also create personalized selections.
          </p>
          <button
            type="button"
            class="btn-see-more"
            @click="goToCollection"
          >
            <span>See more</span>
            <span>↗</span>
          </button>
        </div>
      </div>
    </section>

    <!-- Cinematic road film banner -->
    <section class="cinematic-banner">
      <img
        :src="roadBannerImage"
        alt="Road driving film banner"
        class="cinematic-bg-img"
        loading="lazy"
        @error="handleImageError"
      />
      <div class="cinematic-overlay"></div>

      <button
        class="cinematic-play-btn"
        @click="isVideoModalOpen = true"
        aria-label="Play road film"
      >
        <svg width="14" height="16" viewBox="0 0 10 12" fill="none">
          <path
            d="M1 1.5L8.5 6L1 10.5V1.5Z"
            stroke="currentColor"
            stroke-width="1.3"
            stroke-linejoin="round"
          />
        </svg>
      </button>

      <div class="cinematic-bottom">
        <div class="section-container cinematic-bottom-inner">
          <div>
            <span class="section-eyebrow">LESS NOISE. MORE WHEEL.</span>
            <h2 class="cinematic-title">
              Sometimes the best trip is the one<br />
              you don't plan.
            </h2>
          </div>

          <span class="cinematic-tag">THE WHEEL, UNFILTERED</span>
        </div>
      </div>
    </section>

    <!-- Section 03: How we drive -->
    <section id="workshop" class="workshop-section">
      <div class="section-container">
        <div class="workshop-grid">
          <div class="workshop-media-col">
            <div class="workshop-photo-frame">
              <img
                :src="workshopImage"
                alt="Specialist inspecting classic coupe in Your Business Garage"
                class="workshop-photo-img"
                loading="lazy"
                @error="handleImageError"
              />
            </div>
            <div class="workshop-caption-bar">
              <span>PASSION IN EVERY DETAIL.</span>
              <span>YOUR BUSINESS GARAGE</span>
            </div>
          </div>

          <div class="workshop-content-col">
            <span class="section-eyebrow">03 / HOW WE DRIVE</span>
            <h2 class="section-title">
              Real cars. Well<br />
              accompanied.
            </h2>
            <p class="workshop-intro">
              What matters is the car, not the paperwork. We handle the essentials so you can focus on driving.
            </p>

            <div class="pillars-list">
              <div v-for="pillar in drivingPillars" :key="pillar.title" class="pillar-item">
                <!-- Steering wheel icon -->
                <svg
                  v-if="pillar.icon === 'car'"
                  class="pillar-icon"
                  viewBox="0 0 24 24"
                  fill="none"
                  stroke="currentColor"
                  stroke-width="1.5"
                >
                  <circle cx="12" cy="12" r="9" />
                  <circle cx="12" cy="12" r="2.5" />
                  <path d="M12 3v6.5M3.8 15.5l5.8-2.3M20.2 15.5l-5.8-2.3" />
                </svg>

                <!-- Specialists icon -->
                <svg
                  v-else-if="pillar.icon === 'people'"
                  class="pillar-icon"
                  viewBox="0 0 24 24"
                  fill="none"
                  stroke="currentColor"
                  stroke-width="1.5"
                >
                  <circle cx="12" cy="12" r="9" />
                  <path d="M8.5 14.5c1 1.3 2.2 2 3.5 2s2.5-.7 3.5-2" stroke-linecap="round" />
                  <circle cx="9" cy="10" r="1" fill="currentColor" />
                  <circle cx="15" cy="10" r="1" fill="currentColor" />
                </svg>

                <!-- Shield icon -->
                <svg
                  v-else
                  class="pillar-icon"
                  viewBox="0 0 24 24"
                  fill="none"
                  stroke="currentColor"
                  stroke-width="1.5"
                >
                  <path d="M12 3l7 3v6c0 4.5-3 7.8-7 9-4-1.2-7-4.5-7-9V6l7-3z" />
                  <path d="M9 12l2 2 4-4" stroke-linecap="round" stroke-linejoin="round" />
                </svg>

                <div>
                  <h3 class="pillar-title">{{ pillar.title }}</h3>
                  <p class="pillar-desc">{{ pillar.description }}</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Section 04: Visits and test drives -->
    <section id="visits" class="schedule-section">
      <div class="section-container">
        <div class="schedule-header">
          <div>
            <span class="section-eyebrow">04 / THE TIME TO DRIVE</span>
            <h2 class="section-title">Meet it. Test it. Choose it.</h2>
          </div>

          <span class="schedule-side-label">VISITS AND TEST DRIVES</span>
        </div>

        <div class="schedule-table">
          <div class="schedule-table-head">
            <span>FORMAT</span>
            <span>COLLECTION</span>
            <span>DURATION</span>
            <span>AVAILABILITY</span>
            <span></span>
          </div>

          <a
            v-for="slot in visitFormats"
            :key="slot.format"
            href="#visits"
            class="schedule-row"
            @click.prevent="selectVisit(slot)"
          >
            <span class="col-format">{{ slot.format }}</span>
            <div class="col-main-pair">
              <span class="col-collection">{{ slot.collection }}</span>
              <span class="col-duration">{{ slot.duration }}</span>
            </div>
            <div class="col-status-pair">
              <span class="col-availability">
                <span class="availability-dot"></span>
                {{ slot.availability }}
              </span>
              <span class="col-action">↗</span>
            </div>
          </a>
        </div>

        <div class="schedule-footer">
          <p class="schedule-footnote">
            Find your next car with personalized guidance. Visits and test drives by appointment.
          </p>
          <a
            href="#collection"
            class="link-arrow"
            @click.prevent="goToCollection"
          >
            <span>View all deliveries</span>
            <span>↗</span>
          </a>
        </div>
      </div>
    </section>

    <!-- Section: Driver testimonials -->
    <section class="testimonials-section">
      <div class="section-container">
        <div class="testimonials-grid">
          <div class="testimonial-photo-frame">
            <img
              :src="activeTestimonial.image"
              :alt="activeTestimonial.author"
              class="testimonial-photo-img"
              loading="lazy"
              @error="handleImageError"
            />
          </div>

          <div class="testimonial-content">
            <span class="section-eyebrow">STORIES THAT STAY BEHIND THE WHEEL</span>

            <div class="testimonial-stars" aria-label="5 out of 5 stars">
              <span v-for="star in 5" :key="star">★</span>
            </div>

            <blockquote class="testimonial-quote">
              “{{ activeTestimonial.quote }}”
            </blockquote>

            <div class="testimonial-footer">
              <div>
                <div class="testimonial-author">{{ activeTestimonial.author }}</div>
                <div class="testimonial-meta">{{ activeTestimonial.meta }}</div>
              </div>

              <div class="testimonial-controls">
                <button
                  class="testimonial-nav-btn"
                  @click="prevTestimonial"
                  aria-label="Previous testimonial"
                >
                  ←
                </button>
                <span class="testimonial-counter">
                  0{{ currentTestimonialIndex + 1 }} / 0{{ testimonials.length }}
                </span>
                <button
                  class="testimonial-nav-btn"
                  @click="nextTestimonial"
                  aria-label="Next testimonial"
                >
                  →
                </button>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Section 05: Field journal -->
    <section id="journal" class="journal-section">
      <div class="section-container">
        <div class="journal-header">
          <div>
            <span class="section-eyebrow">05 / FIELD JOURNAL</span>
            <h2 class="section-title">The wheel can also be read.</h2>
          </div>

          <a href="#journal" class="link-arrow">
            <span>All notes</span>
            <span>↗</span>
          </a>
        </div>

        <div class="journal-grid">
          <a
            v-for="article in journalArticles"
            :key="article.title"
            href="#journal"
            class="journal-card"
            @click.prevent
          >
            <div class="journal-media">
              <img
                :src="article.image"
                :alt="article.title"
                class="journal-media-img"
                loading="lazy"
                @error="handleImageError"
              />
            </div>

            <div class="journal-meta-row">
              <span>{{ article.category }}</span>
              <span class="journal-read-time">{{ article.readTime }}</span>
            </div>

            <div class="journal-title-row">
              <h3 class="journal-title">{{ article.title }}</h3>
              <span class="journal-arrow">↗</span>
            </div>
          </a>
        </div>
      </div>
    </section>

    <!-- Section 06: Before you drive (FAQ) -->
    <section id="faq" class="faq-section">
      <div class="section-container">
        <div class="faq-grid">
          <div>
            <span class="section-eyebrow">06 / BEFORE YOU DRIVE</span>
            <h2 class="section-title">
              Good questions.<br />
              Better cars.
            </h2>
            <p class="faq-intro">
              Every purchase starts with a conversation. Here are some answers to help you take the first step.
            </p>
            <a href="#visits" class="link-arrow">
              <span>Talk to a specialist</span>
              <span>↗</span>
            </a>
          </div>

          <div class="faq-list">
            <div
              v-for="(item, index) in faqs"
              :key="item.question"
              class="faq-item"
            >
              <button
                class="faq-trigger"
                @click="toggleFaq(index)"
                :aria-expanded="openFaqIndex === index"
              >
                <span>{{ item.question }}</span>
                <span class="faq-toggle-icon">{{ openFaqIndex === index ? '−' : '+' }}</span>
              </button>

              <p v-if="openFaqIndex === index" class="faq-answer">
                {{ item.answer }}
              </p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Final orange CTA banner -->
    <section class="cta-banner-section">
      <div class="section-container cta-banner-grid">
        <div>
          <span class="cta-eyebrow">YOU DON'T NEED ANOTHER TEST.</span>
          <h2 class="cta-headline">
            Your next car starts here.
          </h2>
        </div>

        <div class="cta-action-box">
          <p class="cta-subcopy">
            Tell us how you like to drive.<br />
            We'll find the car.
          </p>
          <a
            href="#collection"
            class="btn-dark"
            @click.prevent="goToCollection"
          >
            <span>View collection</span>
            <span>↗</span>
          </a>
          <a href="#visits" class="cta-secondary-link">
            <span>Or talk to a specialist</span>
            <span>↗</span>
          </a>
        </div>
      </div>
    </section>

    <!-- Site footer -->
    <footer class="site-footer">
      <div class="section-container">
        <div class="footer-top-grid">
          <div class="footer-brand-col">
            <a href="#" class="brand-logo" @click.prevent="currentPage = 'home'">
              <span class="brand-top">YOUR</span>
              <span class="brand-bottom">BUSINESS</span>
            </a>
            <p class="footer-tagline">
              Cars selected for those who live behind the wheel.
            </p>
            <p class="footer-coords">
              PERÚ · MARCA · 48°51'N 2°21'E
            </p>
          </div>

          <div class="footer-explore-col">
            <h3 class="footer-col-title">EXPLORE</h3>
            <ul class="footer-links-list">
              <li v-for="link in footerExploreLinks" :key="link.label">
                <a
                  :href="link.href"
                  class="footer-link"
                  @click="handleFooterLinkClick($event, link)"
                >
                  {{ link.label }}
                </a>
              </li>
            </ul>
          </div>

          <div class="footer-company-col">
            <h3 class="footer-col-title">GARAGE</h3>
            <ul class="footer-links-list">
              <li v-for="link in footerCompanyLinks" :key="link.label">
                <a
                  :href="link.href"
                  class="footer-link"
                  @click="handleFooterLinkClick($event, link)"
                >
                  {{ link.label }}
                </a>
              </li>
            </ul>
          </div>

          <div class="footer-contact-col">
            <h3 class="footer-col-title">FOLLOW THE WHEEL</h3>
            <a href="mailto:hola@yourbusiness.com" class="footer-email">
              hola@yourbusiness.com
            </a>

            <div class="footer-socials">
              <a href="#" class="social-icon-link" aria-label="Instagram">
                <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6">
                  <rect x="3" y="3" width="18" height="18" rx="5" />
                  <circle cx="12" cy="12" r="4" />
                  <circle cx="17.5" cy="6.5" r="1" fill="currentColor" stroke="none" />
                </svg>
              </a>
              <a href="#" class="social-icon-link" aria-label="Journal feed">
                <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6">
                  <rect x="4" y="4" width="16" height="16" rx="2" />
                  <path d="M8 9h8M8 13h8M8 17h5" stroke-linecap="round" />
                </svg>
              </a>
            </div>

            <p class="footer-note">
              We drive with respect. We support those who bring the wheel to life.
            </p>
          </div>
        </div>

        <div class="footer-bottom-bar">
          <span class="footer-copyright-text">© 2026 MiguelJFP. All rights reserved.</span>

          <div class="footer-legal-links">
            <a href="#" class="footer-legal-link">Privacy</a>
            <a href="#" class="footer-legal-link">Terms and conditions</a>
            <a href="#" class="footer-legal-link">Made by Miguelangel Flores (MiguelJFP) ↗</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Optional film modal -->
    <div
      v-if="isVideoModalOpen"
      class="video-modal"
      @click.self="isVideoModalOpen = false"
    >
      <div class="video-modal-content">
        <button class="modal-close" @click="isVideoModalOpen = false">✕</button>
        <div class="video-placeholder">
          <p>Automotive Collection 2026 / 2027 — Official Film</p>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { computed, ref } from 'vue'
import CollectionView from './js/collection.vue'
import './css/base.css'
import './css/hero.css'
import './css/sections.css'

// Helper to encode paths containing spaces inside public/img
const assetPath = (path) => encodeURI(path)

// Reactive UI state
const currentPage = ref('home')
const currentLang = ref('EN')
const isVideoModalOpen = ref(false)
const mobileMenuOpen = ref(false)
const selectedSlot = ref(null)
const currentTestimonialIndex = ref(0)
const openFaqIndex = ref(0)

// Informative section image paths
const roadBannerImage = assetPath('/img/catalog/catalog - 5.png')
const workshopImage = assetPath('/img/catalog/catalog - 4.png')

// Primary navigation items
const navLinks = [
  { label: 'Collection', href: '#collection', isCollection: true },
  { label: 'The workshop', href: '#workshop', isCollection: false },
  { label: 'About us', href: '#about', isCollection: false },
  { label: 'Journal', href: '#journal', isCollection: false }
]

// Key value propositions displayed below the primary CTAs
const highlights = [
  'Personalized guidance',
  'Hand-picked cars',
  'Mechanical and styling expertise'
]

// Section 01 metrics
const metrics = [
  { value: '100%', label: 'Curated selection' },
  { value: 'Bespoke', label: 'Unique cars' },
  { value: '4 wheels', label: 'Design and mechanics' },
  { value: 'No rush', label: 'Personal experience' }
]

// Section 02 vehicle collections
const collections = [
  {
    code: 'YB / 01',
    badge: 'THE PERFECT START',
    title: 'The classic',
    subtitle: 'Timeless design · smooth mechanics · city and road',
    primaryTag: 'Classic coupés',
    secondaryTag: 'Timeless design',
    price: '€ 89,000',
    image: assetPath('/img/catalog/catalog - 1.png')
  },
  {
    code: 'YB / 02',
    badge: "THE WORKSHOP'S CHOICE",
    title: 'Grand tourer',
    subtitle: 'Long trips · secondary roads · comfort and character',
    primaryTag: 'Grand tourer',
    secondaryTag: 'Comfort and power',
    price: '€ 129,000',
    image: assetPath('/img/catalog/catalog - 2.png')
  },
  {
    code: 'YB / 03',
    badge: 'FOR THOSE WHO WANT MORE',
    title: 'Performance',
    subtitle: 'Track · mountain · intense driving · instant response',
    primaryTag: 'Sports cars',
    secondaryTag: 'Precision at the wheel',
    price: '€ 189,000',
    image: assetPath('/img/catalog/catalog - 3.png')
  }
]

// Section 03 driving pillars
const drivingPillars = [
  {
    icon: 'car',
    title: 'The right car. No complications.',
    description: 'Cars selected for their character, condition, and ability to make every trip memorable.'
  },
  {
    icon: 'people',
    title: 'People who understand cars. Real processes.',
    description: 'Specialists who speak your language and know mechanics, style, and paperwork, so every step is clear.'
  },
  {
    icon: 'shield',
    title: 'You decide. We take care of the rest.',
    description: 'Documentation, review, delivery, and support. Every detail is designed so you can focus on driving.'
  }
]

// Section 04 visit and test drive formats
const visitFormats = [
  {
    format: 'Showroom visit',
    collection: 'The classic',
    duration: '45 min',
    availability: '3 units available'
  },
  {
    format: 'Test drive',
    collection: 'Grand tourer',
    duration: '60 min',
    availability: '2 units available'
  },
  {
    format: 'Specialist session',
    collection: 'Performance',
    duration: '60 min',
    availability: '4 units available'
  },
  {
    format: 'Personalized selection',
    collection: 'Grand tourer',
    duration: 'Bespoke',
    availability: '6 units available'
  }
]

// Driver testimonials list
const testimonials = [
  {
    quote: 'I came for the design and mechanics. I left with a different way of seeing the road. And with a car that became part of the story.',
    author: 'Carlos M. · Spain',
    meta: 'Grand tourer · February 2026',
    image: assetPath('/img/comments/comment - 1.png')
  },
  {
    quote: 'Every detail was inspected before delivery. Driving out of the garage felt like taking the wheel of a car built specifically for my weekends.',
    author: 'Elena R. · Portugal',
    meta: 'The classic · January 2026',
    image: assetPath('/img/catalog/catalog - 1.png')
  },
  {
    quote: 'Zero pressure, honest mechanical insight, and a mountain test route that immediately proved why this car belonged in my garage.',
    author: 'Mateo V. · Italy',
    meta: 'Performance · December 2025',
    image: assetPath('/img/catalog/catalog - 3.png')
  }
]

// Active testimonial computed property
const activeTestimonial = computed(() => testimonials[currentTestimonialIndex.value])

// Section 05 field journal articles
const journalArticles = [
  {
    category: 'CARS, FROM THE INSIDE',
    readTime: '6 min read',
    title: 'The classic: more than just an image.',
    image: assetPath('/img/catalog/catalog - 1.png')
  },
  {
    category: 'MODERN DRIVING',
    readTime: '4 min read',
    title: 'Why choose a car with character?',
    image: assetPath('/img/catalog/catalog - 6.png')
  },
  {
    category: 'PEOPLE BEHIND THE WHEEL',
    readTime: '5 min read',
    title: 'The stories behind every car.',
    image: assetPath('/img/catalog/catalog - 4.png')
  }
]

// Section 06 frequently asked questions
const faqs = [
  {
    question: 'Do I need experience with classic cars?',
    answer: 'You need to drive with confidence and have a valid license. For classic or character cars, we recommend previous experience; for more accessible collections, we can guide you from the first step. We’ll talk to you to find the right car.'
  },
  {
    question: 'What does the car price include?',
    answer: 'Every vehicle includes a full mechanical inspection, verified service documentation, basic registration handling, and a personalized handover session at our workshop.'
  },
  {
    question: 'What is the best time to buy?',
    answer: 'Whenever you find the unit that fits how you want to drive. Our inventory is curated year-round, and private search mandates can be opened at any season.'
  },
  {
    question: 'What documentation do I need?',
    answer: 'A valid driver’s license, national ID or passport, and proof of address. Our team prepares the transfer and registration paperwork so you only need to sign at delivery.'
  },
  {
    question: 'Can I finance or reserve?',
    answer: 'Yes. You can place a refundable hold on any available car prior to your test drive, and we work with specialized automotive finance partners for tailored plans.'
  }
]

// Footer navigation groups
const footerExploreLinks = [
  { label: 'Collection', href: '#collection', isCollection: true },
  { label: 'Deliveries 2026 / 2027', href: '#collection', isCollection: true },
  { label: 'Private selections', href: '#collection', isCollection: true },
  { label: 'Field journal', href: '#journal', isCollection: false }
]

const footerCompanyLinks = [
  { label: 'Our story', href: '#about', isCollection: false },
  { label: 'The cars', href: '#collection', isCollection: true },
  { label: 'FAQs', href: '#faq', isCollection: false },
  { label: 'Buying with purpose', href: '#workshop', isCollection: false }
]

const goToCollection = () => {
  mobileMenuOpen.value = false
  currentPage.value = 'collection'
  window.scrollTo({ top: 0, behavior: 'smooth' })
}

const handleNavClick = (event, link) => {
  mobileMenuOpen.value = false
  if (link.isCollection) {
    event.preventDefault()
    goToCollection()
  }
}

const handleFooterLinkClick = (event, link) => {
  if (link.isCollection) {
    event.preventDefault()
    goToCollection()
  }
}

// Toggle language code between EN and ES
const toggleLang = () => {
  currentLang.value = currentLang.value === 'EN' ? 'ES' : 'EN'
}

// Store the selected visit slot
const selectVisit = (slot) => {
  selectedSlot.value = slot
}

// Navigate testimonials carousel
const prevTestimonial = () => {
  currentTestimonialIndex.value =
    (currentTestimonialIndex.value - 1 + testimonials.length) % testimonials.length
}

const nextTestimonial = () => {
  currentTestimonialIndex.value =
    (currentTestimonialIndex.value + 1) % testimonials.length
}

// Toggle FAQ accordion item
const toggleFaq = (index) => {
  openFaqIndex.value = openFaqIndex.value === index ? -1 : index
}

// Hide broken image element if file extension differs (e.g. .jpg vs .png)
const handleImageError = (event) => {
  event.target.style.display = 'none'
}
</script>