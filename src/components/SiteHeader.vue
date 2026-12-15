<script setup>
import { ref } from 'vue'

// isOpen = «меню открыто?». Сейчас закрыто (false)
const isOpen = ref(false)

function toggleMenu() {
  isOpen.value = !isOpen.value
}
function closeMenu() {
  isOpen.value = false
}
</script>

<template>
  <header class="site-header" @keydown.esc="closeMenu">
    <div class="container header-inner">
      <a href="#/" class="logo" aria-label="Horse Club Bălți - Home">
        <span class="logo-main">HORSE CLUB</span>
        <span class="logo-sub">BĂLȚI · MOLDOVA</span>
      </a>

      <button
        class="menu-toggle"
        type="button"
        :aria-label="isOpen ? 'Close navigation menu' : 'Open navigation menu'"
        :aria-expanded="isOpen"
        aria-controls="main-nav"
        @click="toggleMenu"
      >
        <span></span>
        <span></span>
        <span></span>
      </button>

           <nav class="main-nav" :class="{ 'is-open': isOpen }" id="main-nav" aria-label="Main navigation">
        <RouterLink to="/" class="nav-link" active-class="active" @click="closeMenu">Home</RouterLink>
        <RouterLink to="/services" class="nav-link" active-class="active" @click="closeMenu">Services</RouterLink>
        <RouterLink to="/horses" class="nav-link" active-class="active" @click="closeMenu">Our Horses</RouterLink>
        <RouterLink to="/contacts" class="nav-link nav-contact" active-class="active" @click="closeMenu">Contact Us</RouterLink>
      </nav>
    </div>
  </header>
</template>