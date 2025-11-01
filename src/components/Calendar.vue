<template>
  <div class="m-auto mt-10 w-1/5 bg-white p-8 rounded-4xl text-center" v-if="selectedDateText">
    {{ selectedDateText }}
  </div>
  <div class="m-auto mt-2 w-1/5 bg-white p-8 rounded-4xl">
    <div class="outline-none mb-5 border-none">
      <select v-model="lang" @change="$emit('update:lang', lang)">
        <option value="ru">Русский</option>
        <option value="en">English</option>
      </select>
    </div>

    <div class="flex justify-between mb-5">
      <img class="rotate-180 cursor-pointer" @click="prevMonth" src="/arrows.svg" alt="prew" />
      <p>{{ monthNames[lang][month] }} {{ year }}</p>
      <img class="cursor-pointer" @click="nextMonth" src="/arrows.svg" alt="next" />
    </div>

    <div class="p-2 border border-gray-300 rounded-xl">
      <div class="grid grid-cols-7 gap-5 mb-5">
        <p class="text-center" v-for="day in dayNames[lang]" :key="day">{{ day }}</p>
      </div>

      <div class="grid grid-cols-7 gap-5">
        <p
          class="text-center border border-white"
          v-for="(day, index) in days"
          :key="index"
          :class="{ other: day.other, selected: isSelected(day.date) }"
          @click="selectDate(day.date)"
        >
          {{ day.date.getDate() }}
        </p>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, watch } from 'vue'

const props = defineProps({
  modelValue: String,
  lang: String,
})

const emit = defineEmits(['update:modelValue', 'update:lang'])

const monthNames = {
  ru: [
    'Январь',
    'Февраль',
    'Март',
    'Апрель',
    'Май',
    'Июнь',
    'Июль',
    'Август',
    'Сентябрь',
    'Октябрь',
    'Ноябрь',
    'Декабрь',
  ],
  en: [
    'January',
    'February',
    'March',
    'April',
    'May',
    'June',
    'July',
    'August',
    'September',
    'October',
    'November',
    'December',
  ],
}
const dayNames = {
  ru: ['Пн', 'Вт', 'Ср', 'Чт', 'Пт', 'Сб', 'Вс'],
  en: ['Mo', 'Tu', 'We', 'Th', 'Fr', 'Sa', 'Su'],
}

const lang = ref(props.lang)
watch(
  () => props.lang,
  (val) => (lang.value = val),
)

const selected = ref(props.modelValue ? new Date(props.modelValue) : new Date())
const month = ref(selected.value.getMonth())
const year = ref(selected.value.getFullYear())

watch(
  () => props.modelValue,
  (value) => {
    if (!value) return
    const day = new Date(value)
    selected.value = day
    month.value = day.getMonth()
    year.value = day.getFullYear()
  },
)

const days = computed(() => {
  const first = new Date(year.value, month.value, 1)
  const last = new Date(year.value, month.value + 1, 0)
  const startDay = first.getDay() || 7
  const result = []

  for (let i = startDay - 1; i > 0; i--) {
    const day = new Date(year.value, month.value, 1 - i)
    result.push({ date: day, other: true })
  }

  for (let i = 1; i <= last.getDate(); i++) {
    const day = new Date(year.value, month.value, i)
    result.push({ date: day, other: false })
  }

  while (result.length < 42) {
    const day = new Date(year.value, month.value, result.length - startDay + 2)
    result.push({ date: day, other: true })
  }

  return result
})

const prevMonth = () => {
  if (month.value === 0) {
    month.value = 11
    year.value--
  } else month.value--
}

const nextMonth = () => {
  if (month.value === 11) {
    month.value = 0
    year.value++
  } else month.value++
}

const selectDate = (date) => {
  if (!date) return
  const year = date.getFullYear()
  const mounth = String(date.getMonth() + 1).padStart(2, '0')
  const day = String(date.getDate()).padStart(2, '0')
  const iso = `${year}-${mounth}-${day}`
  selected.value = date
  emit('update:modelValue', iso)
}

const selectedDateText = computed(() => {
  if (!selected.value) return ''
  const year = selected.value.getFullYear()
  const mounth = monthNames[lang.value][selected.value.getMonth()]
  const day = selected.value.getDate()
  const isoText = `${day} ${mounth} ${year}`
  return isoText
})

const isSelected = (date) => selected.value.toDateString() === date.toDateString()
</script>

<style scoped>
p.other {
  color: #bbb;
}

p.selected {
  border-radius: 5px;
  border: 1px solid gray;
}
</style>
