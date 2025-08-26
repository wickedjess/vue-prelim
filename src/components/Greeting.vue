<!-- eslint-disable vue/multi-word-component-names -->
<template>
  <div>
    <p>Hello from Greeting Component</p>
    <p>Hello, {{ capitalize(username) }}</p>
  </div>
</template>

<script setup>
import { capitalize } from '/home/guest/vue-exam-tan/src/utils.js'

defineProps({
  username: String
})
</script>
