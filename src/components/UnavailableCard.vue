<template>
  <div class="unavailable-page">
    <div class="unavailable-card">
      <!-- Overlay -->
      <div class="unavailable-overlay"></div>

      <!-- Content -->
      <div class="unavailable-content">
        <p class="unavailable-text">
          This Product is Unavailable to Show
        </p>

        <button class="next-btn" @click="$emit('next')">
          Next Product
        </button>
      </div>
    </div>
  </div>
</template>

<script>
export default {};
</script>
