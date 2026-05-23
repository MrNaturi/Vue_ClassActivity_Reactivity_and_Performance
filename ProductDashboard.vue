<script setup>
import { ref, computed } from 'vue'

// Simulated API data — imagine this is 2,000 products
const products = ref([
  { id: 1, name: 'Keyboard', price: 79,  category: 'Electronics', featured: true  },
  { id: 2, name: 'Desk Mat',  price: 29,  category: 'Accessories', featured: false },
  { id: 3, name: 'Monitor',   price: 349, category: 'Electronics', featured: true  },
  { id: 4, name: 'Cable',     price: 9,   category: 'Accessories', featured: false },
  { id: 5, name: 'Webcam',    price: 99,  category: 'Electronics', featured: true  },
  // ... imagine 1,995 more items here
])

// ❌ BUG 1
// products is a large array that is always replaced wholesale (never mutated deeply).
// The current setup makes Vue track every nested property — wasted work.
// Fix: use the right reactive primitive for this use case.
function refreshProducts(newData) {
  products.value = newData
}

// ❌ BUG 2
// This function mutates items inside the array but Vue never re-renders.
// Fix: tell Vue that something changed after the mutation.
function markAllFeatured() {
  products.value.forEach(p => p.featured = true)
  // Vue doesn't know anything changed!
}

const appVersion = ref('v2.4.1')
const selectedId  = ref(null)

const selectedProduct = computed(() =>
  products.value.find(p => p.id === selectedId.value)
)
</script>

<template>
  <!-- ❌ BUG 3 -->
  <!-- This header only displays a static version string. It never changes.
       But Vue re-renders it on every products update. Fix: render it once only. -->
  <header>
    <h1>Product Dashboard</h1>
    <span>Version: {{ appVersion }}</span>
  </header>

  <!-- ❌ BUG 4 -->
  <!-- Clicking any row changes selectedId, which re-renders ALL rows —
       even the 1,998 rows where nothing changed. Fix: skip rows whose
       selected state hasn't changed. -->
  <ul>
    <li
      v-for="product in products"
      :key="product.id"
      @click="selectedId = product.id"
    >
      {{ product.name }} — ${{ product.price }}
    </li>
  </ul>

  <div v-if="selectedProduct">
    <strong>Selected:</strong> {{ selectedProduct.name }}
  </div>
</template>
