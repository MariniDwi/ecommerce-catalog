<template>
  <div class="container">
     <!-- LOADING -->
    <div v-if="loading" class="loader-wrapper">
      <div class="loader"></div>
    </div>

    <!-- Pages -->
    <MenPage
      v-else-if="category === 'men'"
      :product="product"
      @next="nextProduct"
    />

    <WomenPage
      v-else-if="category === 'women'"
      :product="product"
      @next="nextProduct"
    />

    <UnavailablePage
      v-else
      @next="nextProduct"
    />
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import MenPage from './menPage.vue'
import WomenPage from './womenPage.vue'
import UnavailablePage from './unavailablePage.vue'

/* ================= STATE ================= */
const index = ref(1)
const product = ref({})
const loading = ref(false)

/* ================= FETCH API ================= */
const fetchProduct = async () => {
  loading.value = true

  try {
    const res = await fetch(
      `https://fakestoreapi.com/products/${index.value}`
    )
    const data = await res.json()

    if (
      data.category === "men's clothing" ||
      data.category === "women's clothing"
    ) {
      product.value = data
    } else {
      product.value = { category: 'unavailable' }
    }
  } catch (err) {
    console.error(err)
    product.value = { category: 'unavailable' }
  } finally {
    loading.value = false
  }
}

/* ================= NEXT PRODUCT ================= */
const nextProduct = () => {
  index.value++
  if (index.value > 20) index.value = 1
  fetchProduct()
}

/* ================= CATEGORY ================= */
const category = computed(() => {
  if (product.value.category === "men's clothing") return 'men'
  if (product.value.category === "women's clothing") return 'women'
  return 'unavailable'
})

onMounted(fetchProduct)
</script>

