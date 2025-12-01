<template>
  <div class="unavailable-container">
    <div class="unavailable-card">

      <!-- Sad Face -->
      <div class="emoji-wrapper">
        <img src="@/assets/sad-face.svg" alt="Sad Face" class="sad-img" />
      </div>

      <!-- Text + Button -->
      <p class="unavailable-text">This Product is Unavailable to Show</p>
      <button class="next-btn" @click="$emit('next')">Next Product</button>

    </div>
  </div>
</template>

<script>
export default {
  props: ["unavailable"]
};
</script>
