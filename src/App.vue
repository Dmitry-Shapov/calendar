<template>
  <Calendar v-model="selectedDate" v-model:lang="lang" />
</template>

<script setup>
import { ref } from 'vue'
import Calendar from './components/Calendar.vue'

// const selectedDate = ref('2026-01-28')
const lang = ref('en')
</script>
