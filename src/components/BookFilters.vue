<template>
  <div class="card shadow-sm border-0">
    <div class="card-body d-flex flex-wrap gap-2 justify-content-center">
      <button
          v-for="option in options"
          :key="option.value"
          @click="$emit('update:filter', option.value)"
          class="btn"
          :class="filter === option.value ? 'btn-dark' : 'btn-outline-dark'"
      >
        {{ option.label }}
      </button>
    </div>
  </div>
</template>

<script setup>
defineProps({
  filter: {
    type: String,
    default: 'all'
  }
})

defineEmits(['update:filter'])

const options = [
  { value: 'all', label: 'Все' },
  { value: 'unread', label: 'Непрочитанные' },
  { value: 'read', label: 'Прочитанные' },
  { value: 'favorite', label: 'Избранные' }
]
</script>