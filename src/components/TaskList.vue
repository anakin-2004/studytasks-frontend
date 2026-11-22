<script setup lang="ts">
import { onMounted, ref } from 'vue'

interface Task {
  id: number
  title: string
  description: string
  dueDate: string
  completed: boolean
}

const tasks = ref<Task[]>([])
const loading = ref(true)
const error = ref('')

onMounted(async () => {
  try {
    const response = await fetch('https://studytask-backend-haxh.onrender.com/api/tasks')

    if (!response.ok) {
      throw new Error(`HTTP ${response.status}`)
    }

    tasks.value = await response.json()
  } catch (cause) {
    error.value = 'Aufgaben konnten nicht geladen werden.'
    console.error('Fehler beim Laden der Aufgaben:', cause)
  } finally {
    loading.value = false
  }
})
</script>

<template>
  <section>
    <h2>Meine Aufgaben</h2>
    <p v-if="loading">Aufgaben werden geladen …</p>
    <p v-if="error" role="alert">{{ error }}</p>

    <ul class="task-list">
      <li v-for="task in tasks" :key="task.id" class="task">
        <h3>{{ task.title }}</h3>
        <p>{{ task.description }}</p>
        <p>Abgabedatum: {{ task.dueDate }}</p>
        <span :class="{ completed: task.completed }">
          {{ task.completed ? 'Erledigt' : 'Offen' }}
        </span>
      </li>
    </ul>
  </section>
</template>

<style scoped>
.task-list {
  list-style: none;
  padding: 0;
  display: grid;
  gap: 16px;
}

.task {
  padding: 20px;
  border: 1px solid #dbe2ea;
  border-radius: 12px;
  background: white;
}

h3 {
  margin-top: 0;
}

span {
  display: inline-block;
  padding: 4px 12px;
  border-radius: 20px;
  background: #fff0cc;
  color: #704900;
}

.completed {
  background: #dcfce7;
  color: #166534;
}
</style>
