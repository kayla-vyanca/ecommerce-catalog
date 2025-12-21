<template>
  <div :class="['page-wrapper', pageClass]">

      <header class="app-header">
        <img src="@/assets/logo-core.png" alt="Logo" class="app-logo" />
        <h1 class="app-title">E-Commerce Catalog</h1>
      </header>

      <component
        :is="currentComponent"
        :product="product"
        :unavailable="unavailable"
        @next="nextProduct"
      />

  </div>
</template>

<script>
import MenCard from './components/MenCard.vue'
import WomenCard from './components/WomenCard.vue'
import UnavailableCard from './components/UnavailableCard.vue'

export default {
  data() {
    return {
      index: 1,
      product: {},
      unavailable: false
    }
  },

  computed: {
    currentComponent() {
      if (this.unavailable) return UnavailableCard

      if (this.product?.category === "men's clothing") return MenCard
      if (this.product?.category === "women's clothing") return WomenCard

      return UnavailableCard
    },

    pageClass() {
      if (this.unavailable) return "unavailable-page"
      if (this.product?.category === "men's clothing") return "men-page"
      if (this.product?.category === "women's clothing") return "women-page"
      return "unavailable-page"
    }
  },

  methods: {
    async fetchProduct() {
      try {
        const response = await fetch(`https://fakestoreapi.com/products/${this.index}`)
        const data = await response.json()

        if (data.category === "men's clothing" || data.category === "women's clothing") {
          this.product = data
          this.unavailable = false
        } else {
          this.unavailable = true
          this.product = {}
        }
      } catch (error) {
        console.error(error)
        this.unavailable = true
        this.product = {}
      }
    },

    nextProduct() {
      this.index++
      if (this.index > 20) this.index = 1
      this.fetchProduct()
    }
  },

  mounted() {
    this.fetchProduct()
  }
}
</script>