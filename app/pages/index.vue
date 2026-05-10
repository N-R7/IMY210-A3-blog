<!--Nare Maela, u24607917-->
<template>
  <div>
    <h1>My Blog</h1>
    
    <div style="margin-bottom: 20px;">
      <NuxtLink to="/" class="nav">Home</NuxtLink> |
      <NuxtLink to="/search" class="nav">Search</NuxtLink>
    </div>

    <!-- Catergoty filtering -->
    <select v-model="selectedCategory">
      <option value="">All</option>
      <option v-for="cat in categories" :key="cat" :value="cat">
        {{ cat }}
      </option>
    </select>

    <!-- posts -->
     
      <NuxtLink
        v-for="post in filteredPosts"
        :key="post.id"
        :to="`/posts/${post.id}`"
        class="post"
      >
      <h2>{{ post.Title }}</h2>
      <p><strong>Author:</strong> {{ post.Author }}</p>
      <p><strong>Category:</strong> {{ post.Category }}</p>

      <p>
        {{ post.Content[0]?.children[0]?.text.slice(0, 50) }}...
      </p>
    </NuxtLink>
  </div>
</template>

<script setup>
const posts = ref([])
const selectedCategory = ref("")

// fetch posts
onMounted(async () => {
  const res = await fetch('http://localhost:1337/api/posts')
  const data = await res.json()
  posts.value = data.data
})

// get unique categories
const categories = computed(() => {
  return [...new Set(posts.value.map(post => post.Category))]
})

// filter posts
const filteredPosts = computed(() => {
  if (!selectedCategory.value) return posts.value
  return posts.value.filter(
    post => post.Category === selectedCategory.value
  )
})
</script>

<style>
body {
  font-family: Arial, sans-serif;
  background-color: #f5f5f5;
  padding: 20px;
}

h1 {
  font-size: 34px;
  margin-bottom: 20px;
}

select {
  padding: 8px;
  margin-bottom: 20px;
  border-radius: 5px;
}

h2 {
  color: #4CAF50;
  margin-bottom: 10px;
}

.post {
  display: block;
  background: white;
  padding: 15px;
  margin-bottom: 15px;
  border-radius: 8px;
  box-shadow: 0px 2px 5px rgba(0,0,0,0.1);
  cursor: pointer;
  text-decoration: none;
  color: black; 
}

.nav {
  color: #4CAF50;
  font-weight: bold;
}

.nav:hover {
  text-decoration: underline;
}

</style>

