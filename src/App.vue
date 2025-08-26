<template>
  <div>
    <h1>DC 301 - Prelim Exam</h1>
    <Greeting :username="username" />
    <Students />
  </div>
</template>

<script setup>
import { ref } from 'vue'
import Greeting from './components/Greeting.vue'
import Students from './components/Students.vue'

const username = ref('jess')
</script>
