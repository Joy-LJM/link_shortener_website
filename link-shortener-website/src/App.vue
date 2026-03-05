<script setup>
import { ref, onMounted, onUnmounted } from 'vue';
import ClipboardJS from 'clipboard';

// Define reactive variables
const link = ref('');
const newLink = ref('');
const token = import.meta.env.VITE_BITLY_TOKEN;
console.log(token,'token')

// Function to shorten URL
async function getNewUrl() {
  if (!link.value) {
    return;
  }

  try {
    const options = {
      method: "POST",
      headers: {
        'Authorization': `Bearer ${token}`,
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({
        "long_url": link.value,
      })
    };

    const res = await fetch('https://api-ssl.bitly.com/v4/shorten', options);
    
    if (!res.ok) {
      throw new Error(`HTTP error! status: ${res.status}`);
    }
    
    const data = await res.json();
    newLink.value = data.link || data.id;
    console.log(data);
  } catch (error) {
    console.error('Error shortening URL:', error);
    // Handle error appropriately (show user message)
  }
}

// Initialize clipboard after component is mounted
let clipboard;
onMounted(() => {
  clipboard = new ClipboardJS('.copy-btn');
});

onUnmounted(() => {
  if (clipboard) {
    clipboard.destroy();
  }
});
</script>

<template>
  <div>
    <h1>Link Shortener</h1>
    <div class="content">
      <input 
        v-model="link" 
        type="text" 
        placeholder="https://www.example.co"
      />
      <button @click="getNewUrl">Shorten</button>
      <div v-if="newLink">Shortened URL: {{ newLink }}</div>
      <button 
        v-if="newLink" 
        class="copy-btn" 
        :data-clipboard-text="newLink"
      >
        Copy
      </button>
    </div>
  </div>
</template>

<style scoped>
.content {
  display: flex;
  flex-direction: column;
  gap: 10px;
  max-width: 400px;
  margin: 0 auto;
}
</style>