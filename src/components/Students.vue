<!-- eslint-disable vue/multi-word-component-names -->
<template>
  <div>
    <h2>Students</h2>
    <p>Passing Students: {{ passCount }}</p>

    <ul v-if="showList">
      <li
        v-for="s in students"
        :key="s.name"
        :class="{ highlight: s.score > 90 }"
      >
        {{ s.name }} - {{ s.score }}
      </li>
    </ul>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const showList = ref(true)

const students = ref([
  { name: 'Jesses', score: 95 },
  { name: 'Jess', score: 90 },
  { name: 'Jes', score: 70 }
])

const passCount = computed(() => students.value.filter(s => s.score >= 70).length)
</script>

<style scoped>
.highlight { color: green; font-weight: bold; }
</style>
