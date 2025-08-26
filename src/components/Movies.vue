<template>
  <div>
    <h2>Movies List</h2>
    <p>Average Rating: {{ averageRating }}</p>

    <!--I'm done on my part 1-->

    <!--Part 2  -->

    <ul>
      <li v-for="movie in movies" :key="movie.title" 
          :class="movie.rating >= 8 ? 'top-rated' : 'average-rated'">
        {{ movie.title }}

        <!--Part 3-->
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

//Part 3

const showRatings = ref(true)

//Part4

const averageRating = computed(() => {
  let total = movies.value.reduce((sum, m) => sum + m.rating, 0)
  return (total / movies.value.length).toFixed(1)
})
</script>

<!--Part 8-->

<style scoped>
.top-rated {
  color: gold;
  font-weight: bold;
}

.average-rated {
  color: gray;
}
</style>