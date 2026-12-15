<script setup>
import { ref } from 'vue'

const name = ref('')
const phone = ref('')
const message = ref('')
const status = ref('')
const isError = ref(false)

function submitForm() {
  const digits = phone.value.replace(/\D/g, '') // только цифры

  if (name.value.trim().length < 2) {
    status.value = 'Please enter your name (at least 2 letters).'
    isError.value = true
    return
  }
  if (digits.length < 8) {
    status.value = 'Please enter a valid phone number.'
    isError.value = true
    return
  }

  status.value = 'Thank you! We will contact you soon.'
  isError.value = false
  name.value = ''
  phone.value = ''
  message.value = ''
}
</script>

<template>
  <section class="page-hero page-hero--contacts">
    <div class="container">
      <p class="eyebrow">CONTACT</p>
      <h1>Let's <span>meet.</span></h1>
      <p class="page-hero-text">Call us, write on Instagram or leave a request below.</p>
    </div>
  </section>

  <section class="page-section section-padding">
    <div class="container split split-top">
      <div>
        <p class="eyebrow">GET IN TOUCH</p>
        <h2>Book your ride.</h2>
        <ul class="contact-list">
          <li>
            <span>PHONE</span>
            <a href="tel:+37378302150">0783 02 150</a>
          </li>
          <li>
            <span>INSTAGRAM</span>
            <a href="https://www.instagram.com/club_de_hipism_balti/" target="_blank" rel="noopener">@club_de_hipism_balti</a>
          </li>
          <li>
            <span>LOCATION</span>
            <p>Aerodromnaya St. 1/A, Bălți, Moldova</p>
          </li>
          <li>
            <span>OPENING HOURS</span>
            <p>Tue – Sat 10:00 – 18:00<br />Sun 11:00 – 18:00<br />Break 13:00 – 14:00 · Monday closed</p>
          </li>
        </ul>
      </div>

      <form class="contact-form" novalidate @submit.prevent="submitForm">
        <label for="name">Your name
          <input type="text" id="name" v-model="name" autocomplete="name" />
        </label>
        <label for="phone">Phone number
          <input type="tel" id="phone" v-model="phone" autocomplete="tel" />
        </label>
        <label for="message">Message (optional)
          <textarea id="message" v-model="message" rows="4"></textarea>
        </label>
        <p class="form-message" :class="{ 'is-error': isError, 'is-success': status && !isError }" role="alert">{{ status }}</p>
        <button type="submit" class="button button-gold">Send request</button>
      </form>
    </div>

    <div class="container map-wrap">
      <iframe
        class="map"
        title="Map: Horse Club Bălți, Aerodromnaya St. 1/A"
        src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d10726.221426595872!2d27.94646144842978!3d47.7706783582293!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x40cb60d8a37577f5%3A0x5328c1a45aa688d5!2sClub%20sportiv%20de%20cai!5e0!3m2!1sru!2s!4v1797282582842!5m2!1sru!2s"
        loading="lazy"
        referrerpolicy="no-referrer-when-downgrade"
      ></iframe>
    </div>
  </section>
</template>