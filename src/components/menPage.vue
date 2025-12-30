<template>
  <div class="men-page page">
    <div class="card">
        <img :src="product.image" alt="product" />
        <div class="detail-product">
            <div class="product-information men-product">
                <h2>{{ product.title }}</h2>
                <div class="detail-information">
                    <p>men's clothing</p>
                    <div v-if="product.rating" class="rating rating-men">
                        <span class="rating-number">
                        {{ product.rating.rate }}/5
                        </span>

                        <span class="rating-dots">
                        <span
                            v-for="i in 5"
                            :key="i"
                            class="dot"
                            :class="{ filled: i <= Math.round(product.rating.rate) }"
                        >
                            ●
                        </span>
                        </span>
                    </div>
                </div>
                
            </div>
            
            <div class="product-description">
                <p>{{ product.description }}</p>
            </div>
            
            <div class="product-action">
                <p class="men-price">$ {{ product.price }}</p>
                <div class="buttons men-buttons">
                    <button>Buy Now</button>
                    <button @click="$emit('next')">Next Product</button>
                </div>
            </div>           
        </div>           
    </div>        
  </div>
</template>

<script>
export default {
  name: "MenPage",
  props: {
    product: {
      type: Object,
      required: true
    }
  }
}
</script>
