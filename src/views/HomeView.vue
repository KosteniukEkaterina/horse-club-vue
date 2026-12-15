<script setup>
import ArrowIcon from '../components/ArrowIcon.vue'

const services = [
  { number: '01', label: 'FOR EVERY GENERATION', title: 'Horse Riding', link: '#/services#riding' },
  { number: '02', label: 'BEYOND THE ORDINARY', title: 'Trail Rides', link: '#/services#trails' },
  { number: '03', label: 'MEET YOUR COMPANION', title: 'Our Horses', link: '/#horses' },
  { number: '04', label: 'A MOMENT TO YOURSELF', title: 'Stable Café', link: '#/services#cafe' }
]
</script>

<template>
  <section class="hero">
    <div class="hero-image" role="img" aria-label="Horse standing in a natural landscape"></div>
    <div class="hero-shade"></div>
    <div class="container hero-inner">
      <p class="eyebrow">HORSE CLUB BĂLȚI · EST. IN PASSION</p>
      <h1>A timeless<br /><span>bond.</span></h1>
      <p class="hero-description">
        More than a ride. A connection between freedom, nature and the spirit of the horse.
      </p>
      <a href="#/contacts" class="button button-gold">Book your ride <ArrowIcon /></a>
      <div class="hero-bottom">
        <span>DISCOVER THE ART OF RIDING</span>
        <span class="hero-index">01 - 05</span>
      </div>
    </div>
  </section>

  <section class="about section-padding">
    <div class="container about-grid">
      <div class="about-heading">
        <p class="eyebrow">OUR PHILOSOPHY</p>
        <h2>Where elegance<br />meets <span>freedom.</span></h2>
      </div>
      <div class="about-content">
        <p>
          Horse Club Bălți is a place for everyone who wants to discover the world of horses.
          From your very first lesson to confident riding, we create an experience built on
          care, patience and a genuine connection with these remarkable animals.
        </p>
        <a href="#/services" class="text-link">Discover our world <ArrowIcon /></a>
      </div>
    </div>
  </section>

  <section class="services-preview section-padding">
    <div class="container">
      <div class="section-heading">
        <div>
          <p class="eyebrow">THE EXPERIENCE</p>
          <h2>Find your own rhythm.</h2>
        </div>
        <a href="#/services" class="text-link">All services <ArrowIcon /></a>
      </div>
      <div class="service-grid">
        <a v-for="item in services" :key="item.number" :href="item.link" class="service-card">
          <span class="service-number">{{ item.number }}</span>
          <div class="service-card-content">
            <p>{{ item.label }}</p>
            <h3>{{ item.title }}</h3>
            <span class="card-arrow"><ArrowIcon /></span>
          </div>
        </a>
      </div>
    </div>
  </section>

  <section class="visit-section">
    <div class="container visit-inner">
      <div>
        <p class="eyebrow">YOUR NEXT CHAPTER</p>
        <h2>We look forward<br />to welcoming you.</h2>
      </div>
      <div class="visit-hours">
        <span>OPENING HOURS</span>
        <p>Tuesday - Sunday</p>
        <strong>10:00 - 18:00</strong>
        <small>Monday · Closed</small>
      </div>
      <a href="#/contacts" class="button button-outline">Contact us <ArrowIcon /></a>
    </div>
  </section>
</template>