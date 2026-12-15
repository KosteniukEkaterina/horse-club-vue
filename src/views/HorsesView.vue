<script setup>
import { ref, computed } from 'vue'
import { horses } from '../data/horses.js'

const levels = [
  { value: 'all', label: 'All' },
  { value: 'beginner', label: 'Beginner' },
  { value: 'intermediate', label: 'Intermediate' },
  { value: 'advanced', label: 'Advanced' }
]

const levelNames = {
  'beginner': 'Beginner',
  'intermediate': 'Intermediate',
  'advanced': 'Advanced',
  'not-ridden': 'Not ridden'
}
const currentLevel = ref('all')

const visibleHorses = computed(() => {
  const sorted = [...horses].sort((a, b) => a.name.localeCompare(b.name))
  return currentLevel.value === 'all'
    ? sorted
    : sorted.filter((horse) => horse.level === currentLevel.value)
})
</script>

<template>
  <section class="page-hero page-hero--horses">
    <div class="container">
      <p class="eyebrow">OUR HORSES</p>
      <h1>Meet the <span>herd.</span></h1>
      <p class="page-hero-text">Every horse has its own character. Find your companion.</p>
    </div>
  </section>

  <section class="page-section section-padding">
    <div class="container">
      <div class="filters" role="group" aria-label="Filter horses by level">
        <button
          v-for="item in levels"
          :key="item.value"
          class="filter-btn"
          :class="{ 'is-active': currentLevel === item.value }"
          type="button"
          :aria-pressed="currentLevel === item.value"
          @click="currentLevel = item.value"
        >
          {{ item.label }}
        </button>
      </div>

      <p class="horse-count">{{ visibleHorses.length }} horses</p>

      <div class="horse-grid">
        <article v-for="horse in visibleHorses" :key="horse.name" class="horse-card">
          <div class="horse-photo">
            <img v-if="horse.photo" :src="horse.photo" :alt="horse.name" loading="lazy" />
            <span v-else>{{ horse.name[0] }}</span>
          </div>
          <div class="horse-info">
            <span class="horse-level">{{ levelNames[horse.level] }}</span>
            <h3>{{ horse.name }}</h3>
            <p>{{ horse.breed }} · {{ horse.sex }}</p>
          </div>
        </article>
      </div>
    </div>
  </section>
</template>