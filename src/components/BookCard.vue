<template>
  <div class="card h-100 shadow-sm border-0">
    <img
        :src="book.image"
        class="card-img-top"
        alt="Обложка книги"
        style="height: 300px; object-fit: cover;"
    />

    <div class="card-body d-flex flex-column">
      <h5 class="card-title">{{ book.title }}</h5>
      <p class="card-text text-muted">{{ book.description }}</p>

      <div class="mt-auto d-grid gap-2">
        <button
            @click="emit('toggle-completed', book.id)"
            class="btn"
            :class="book.completed ? 'btn-success' : 'btn-outline-success'"
        >
          {{ book.completed ? 'Прочитано' : 'Не прочитано' }}
        </button>

        <button
            @click="emit('toggle-favorite', book.id)"
            class="btn"
            :class="book.favorite ? 'btn-warning' : 'btn-outline-warning'"
        >
          {{ book.favorite ? ' В избранном' : ' В избранное' }}
        </button>

        <button
            @click="emit('delete-book', book.id)"
            class="btn btn-danger"
        >
          Удалить
        </button>
      </div>
    </div>
  </div>
</template>

<script setup>
const props = defineProps({
  book: {
    type: Object,
    required: true
  }
})

const emit = defineEmits(['toggle-completed', 'toggle-favorite', 'delete-book'])
</script>