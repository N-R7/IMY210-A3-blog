<!--Nare Maela, u24607917-->
<template>
  <div>
    <h1>Search Posts</h1>

    <div style="margin-bottom: 20px;">
      <NuxtLink to="/" class="nav">Home</NuxtLink> |
      <NuxtLink to="/search" class="nav">Search</NuxtLink>
    </div>

    <!-- Search input -->
    <input 
      v-model="searchQuery" 
      placeholder="Search by title or author..." 
    />

    <!-- The results -->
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

    <p v-if="filteredPosts.length === 0">No results found</p>
  </div>
</template>

<script setup>
const posts = ref([])
const searchQuery = ref("")

// fetch posts
onMounted(async () => {
  const res = await fetch('http://localhost:1337/api/posts')
  const data = await res.json()
  posts.value = data.data
})

// filter logic
const filteredPosts = computed(() => {
  return posts.value.filter(post =>
    post.Title.toLowerCase().includes(searchQuery.value.toLowerCase()) ||
    post.Author.toLowerCase().includes(searchQuery.value.toLowerCase())
  )
})
</script>