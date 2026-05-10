<template>
  <div v-if="post">
    <h1>{{ post.Title }}</h1>

    <p><strong>Author:</strong> {{ post.Author }}</p>
    <p><strong>Category:</strong> {{ post.Category }}</p>

    <!-- The full content -->
    <div v-for="block in post.Content" :key="block">
      <p>{{ block.children[0].text }}</p>
    </div>
  </div>

  <p v-else>Loading post...</p>
</template>

<script setup>
const route = useRoute()
const post = ref(null)

onMounted(async () => {
  const res = await fetch('http://localhost:1337/api/posts')
  const data = await res.json()

  // find the correct post manually
  post.value = data.data.find(
    p => p.id == route.params.id
  )
})
</script>