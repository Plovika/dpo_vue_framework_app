<template>
  <div class="container py-5">
    <header class="text-center mb-5">
      <h1 class="fw-bold">Личная коллекция книг</h1>
      <p class="text-muted">Добавляй книги, помечай прочитанные книги и отмечай самые понравившиеся :)</p>
    </header>

    <div class="row justify-content-center">
      <div class="col-lg-8">
        <AddBookForm @add-book="addBook" />
      </div>
    </div>

    <div class="row justify-content-center mt-4">
      <div class="col-lg-8">
        <BookFilters v-model:filter="currentFilter" />
      </div>
    </div>

    <div class="row mt-4" v-if="filteredBooks.length > 0">
      <div
          v-for="book in filteredBooks"
          :key="book.id"
          class="col-md-6 col-lg-4 mb-4"
      >
        <BookCard
            :book="book"
            @toggle-completed="toggleCompleted"
            @toggle-favorite="toggleFavorite"
            @delete-book="deleteBook"
        />
      </div>
    </div>

    <div v-else class="alert alert-light text-center mt-4 shadow-sm">
      Книги не найдены :(
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import AddBookForm from './components/AddBookForm.vue'
import BookFilters from './components/BookFilters.vue'
import BookCard from './components/BookCard.vue'

const books = ref([
  {
    id: 1,
    title: 'Котик',
    description: 'История о котике',
    image: 'https://img.freepik.com/free-photo/view-beautiful-persian-domestic-cat_23-2151773821.jpg?semt=ais_hybrid&w=740&q=80',
    completed: false,
    favorite: false
  },
  {
    id: 2,
    title: 'Котик 2',
    description: 'История о втором котике.',
    image: 'https://masterpiecer-images.s3.yandex.net/5fd531dca6427c7:upscaled',
    completed: true,
    favorite: true
  }
])

const currentFilter = ref('all')

const addBook = (bookData) => {
  books.value.push({
    id: Date.now(),
    ...bookData,
    completed: false,
    favorite: false
  })
}

const toggleCompleted = (id) => {
  const book = books.value.find(b => b.id === id)
  if (book) {
    book.completed = !book.completed
  }
}

const toggleFavorite = (id) => {
  const book = books.value.find(b => b.id === id)
  if (book) {
    book.favorite = !book.favorite
  }
}

const deleteBook = (id) => {
  books.value = books.value.filter(book => book.id !== id)
}

const filteredBooks = computed(() => {
  if (currentFilter.value === 'read') {
    return books.value.filter(book => book.completed)
  }

  if (currentFilter.value === 'unread') {
    return books.value.filter(book => !book.completed)
  }

  if (currentFilter.value === 'favorite') {
    return books.value.filter(book => book.favorite)
  }

  return books.value
})
</script>