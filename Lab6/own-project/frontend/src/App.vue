<script setup lang="ts">
import { ref, onMounted } from 'vue'

interface HealthResponse {
  status: string
  database: string
}

const health = ref<HealthResponse | null>(null)
const error = ref<string | null>(null)
const loading = ref<boolean>(false)

const API_URL = '/api/health'

async function checkHealth() {
  loading.value = true
  error.value = null

  try {
    const response = await fetch(API_URL, {
      headers: {
        'Accept': 'application/json'
      }
    })

    const data = await response.json()

    if (!response.ok) {
      throw new Error(data.message || `HTTP ${response.status}`)
    }

    health.value = data
  } catch (err) {
    health.value = null
    error.value = err instanceof Error ? err.message : 'Unknown error'
  } finally {
    loading.value = false
  }
}

onMounted(() => {
  checkHealth()
})
</script>

<template>
  <main style="font-family: sans-serif; padding: 2rem;">
    <h1>Laravel Backend Health</h1>
    
    <button @click="checkHealth" :disabled="loading">
      {{ loading ? 'Sprawdzanie...' : 'Sprawdź ponownie' }}
    </button>

    <div v-if="health" style="color: green; margin-top: 1rem;">
      <p><strong>Status:</strong> {{ health.status }}</p>
      <p><strong>Baza danych:</strong> {{ health.database }}</p>
    </div>

    <div v-if="error" style="color: red; margin-top: 1rem;">
      <p><strong>Error:</strong> {{ error }}</p>
    </div>
  </main>
</template>
