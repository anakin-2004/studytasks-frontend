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

const title = ref('')
const description = ref('')
const dueDate = ref('')
const saving = ref(false)
const saveError = ref('')

async function createTask() {
  saving.value = true
  saveError.value = ''

  try {
    const response = await fetch('https://studytask-backend-haxh.onrender.com/api/tasks', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        title: title.value.trim(),
        description: description.value.trim(),
        dueDate: dueDate.value,
      }),
    })

    if (!response.ok) throw new Error(`HTTP ${response.status}`)

    const savedTask: Task = await response.json()
    tasks.value.push(savedTask)
    title.value = ''
    description.value = ''
    dueDate.value = ''
  } catch {
    saveError.value = 'Die Aufgabe konnte nicht gespeichert werden.'
  } finally {
    saving.value = false
  }
}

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
    <form @submit.prevent="createTask">
      <label>Titel <input v-model.trim="title" required /></label>
      <label>Beschreibung <input v-model="description" /></label>
      <label>Abgabedatum <input v-model="dueDate" type="date" required /></label>

      <button type="submit" :disabled="saving || loading">
        {{ saving ? 'Wird gespeichert …' : 'Aufgabe hinzufügen' }}
      </button>

      <p v-if="saveError" role="alert">{{ saveError }}</p>
    </form>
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
