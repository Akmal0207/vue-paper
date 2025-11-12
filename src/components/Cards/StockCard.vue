<template>
    <card>
      <!-- HEADER -->
      <template #header>
        <h4 class="card-title">{{ stockData.name }}</h4>
        <p class="card-category">Tipe : {{ stockType }}</p>
      </template>
  
      <!-- CARD BODY -->
      <div>
        <p><strong>Stok saat ini:</strong> {{ stockData.stock }} {{ unit }}</p>
  
        <div style="margin-top: 10px;">
          <label>Update stok (tambah / kurang)</label>
          <input
            type="number"
            v-model.number="updatedStock"
            class="stock-input"
          />
        </div>
      </div>
  
      <!-- FOOTER (tombol aksi) -->
      <template #footer>
        <button @click="updateStock" :disabled="loading">
          {{ loading ? "Updating..." : "Update Stock" }}
        </button>
      </template>
    </card>
  </template>
  
  <script>
  import Card from "./Card.vue";
  import axios from "axios";
  
  export default {
    name: "StockManagementCard",
  
    components: { Card },
  
    props: {
      // contoh object stockData: { id: 1, name: "Stok Telur", stock: 120 }
      stockData: {
        type: Object,
        required: true,
      },
  
      // contoh: "Produk" / "Pakan"
      stockType: {
        type: String,
        default: "Produk",
      },
  
      // contoh: "pcs" / "kg"
      unit: {
        type: String,
        default: "pcs",
      },
    },
  
    data() {
      return {
        updatedStock: this.stockData.stock, // nilai default
        loading: false,
      };
    },
  
    methods: {
      async updateStock() {
        this.loading = true;
  
        try {
          await axios.put(
            `http://localhost:8080/api/stock/${this.stockData.id}`,
            {
              stock: this.updatedStock,
            }
          );
  
          alert("Stock berhasil diperbarui!");
        } catch (error) {
          alert("Gagal mengupdate stock!");
          console.error(error);
        } finally {
          this.loading = false;
        }
      },
    },
  };
  </script>
  
  <style scoped>
  .stock-input {
    width: 100%;
    padding: 6px;
    margin-top: 4px;
    border-radius: 6px;
    border: 1px solid #d0d0d0;
  }
  
  button {
    padding: 8px 10px;
    border-radius: 6px;
    cursor: pointer;
    background: #4caf50;
    color: white;
  }
  
  button:disabled {
    opacity: 0.6;
    cursor: not-allowed;
  }
  </style>
  