<template>
  <div class="product-card women-card">
  
    <!-- Left Content -->
    <div class="image-wrapper">
      <img :src="product.image" alt="product" class="product-image" />
    </div>

    <!-- Right Content -->
    <div class="details">
      <h2 class="title">
        {{ product.title }}
      </h2>

      <div class="information-row">
        <!-- Left Row -->
        <p class="category">{{ product.category }}</p>

        <!-- Right Row -->
        <div class="rating">
          {{ product.rating.rate }}/5
          <span v-for="n in 5" :key="n">
            <span :class="['dot', { active: n <= Math.round(product.rating.rate) }]"></span>
          </span>
        </div>
      </div>

      <hr class="divider-line" />
      <p class="description">{{ product.description }}</p>
      <hr class="divider-line" />
      
      <span class="price">${{ product.price }}</span>

      <div class="buttons">
        <button class="buy-btn">Buy Now</button>
        <button class="next-btn" @click="$emit('next')">Next Product</button>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  props: ["product"],
};
</script>

