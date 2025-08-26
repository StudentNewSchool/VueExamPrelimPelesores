<template>
  <div>
    <h2>Movies List</h2>
    <p>Average Rating: {{ averageRating }}</p>

    <ul>
      <li v-for="movie in movies" :key="movie.title" 
          :class="movie.rating >= 8 ? 'top-rated' : 'average-rated'">
        {{ movie.title }}

        <span v-if="showRatings"> - {{ toStars(movie.rating) }}</span>
      </li>
    </ul>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import { toStars } from '../utils.js'

const movies = ref([
  { title: 'KPop Demon Hunters', rating: 10 },
  { title: 'Havoc', rating: 8 },
  { title: 'Exterritorial', rating: 9 },
  { title: 'Revelations', rating: 7 }
])

const showRatings = ref(true)

const averageRating = computed(() => {
  let total = movies.value.reduce((sum, m) => sum + m.rating, 0)
  return (total / movies.value.length).toFixed(1)
})
</script>

<style scoped>
.top-rated {
  color: gold;
  font-weight: bold;
}

.average-rated {
  color: gray;
}
</style>