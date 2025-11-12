<template>
  <card>
    <div :class="outerCard">
      <div class="row">
          <!-- Slot Image -->
        <div class="col-5" v-if="$slot.image">
          <img
            :src="product.imageUrl"
            alt="product-image"
            style="width: 100%; height: auto; border-radius: 8px;"
          >
        </div>

        <!-- Slot Header -->
        <div class="col-5" v-if="$slot.header">
          <h4 class="card-title">{{ product.name }}</h4>
          <p class="card-category">Kode Produk: {{ product.code }}</p>
        </div>

        <!-- Default Slot (Body) -->
        <div v-if="$slot.content">
          <p><strong>Harga:</strong> Rp {{ product.price.toLocaleString() }}</p>
          <p><strong>Stok:</strong> {{ product.stock }} Kg</p>
        </div>
      </div>
    </div>
  </card>
</template>

<script>
import Card from "./Card.vue";

export default {
  name: "broken-card",
  components: { Card },
  
  data() {
    return {
      outerCard: "defaultBorder"
    }
  }
};
</script>

<style>
/* Styling opsional */
div {
  padding: 2px;
}

.defaultBorder {
  border: solid red 3px;
}

p {
  margin: 4px 0;
}
</style>
