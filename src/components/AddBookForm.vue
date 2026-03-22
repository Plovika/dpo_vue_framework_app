<template>
  <div class="card shadow-sm border-0">
    <div class="card-body p-4">
      <h3 class="card-title mb-4">Добавление книги</h3>

      <form @submit.prevent="submitForm">
        <div class="mb-3">
          <label class="form-label">Название книги</label>
          <input
              v-model="title"
              type="text"
              class="form-control"
              placeholder="Введите название и автора книги"
              required
          />
        </div>

        <div class="mb-3">
          <label class="form-label">Описание</label>
          <textarea
              v-model="description"
              class="form-control"
              rows="3"
              placeholder="Напишите краткий сюжет и впечатления о книге!"
              required
          ></textarea>
        </div>

        <div class="mb-3">
          <label class="form-label">Ссылка на фото</label>
          <input
              v-model="image"
              type="url"
              class="form-control"
              placeholder="https://..."
              required
          />
        </div>

        <button type="submit" class="btn btn-primary w-100">
          Добавить книгу
        </button>
      </form>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const emit = defineEmits(['add-book'])

const title = ref('')
const description = ref('')
const image = ref('')

const submitForm = () => {
  emit('add-book', {
    title: title.value,
    description: description.value,
    image: image.value
  })

  title.value = ''
  description.value = ''
  image.value = ''
}
</script>