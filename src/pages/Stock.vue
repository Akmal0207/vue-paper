<template>
  <div class="row">
    <div class="col-12">
      <!--Top content-->
      <div class="head-content">
        <card :class="calendar">
          <div class="calendar">
            <span>Tanggal</span>
            <div class="calendar-obj">
                <a href="#">
                  <i class="ti-calendar">{{ calendar }}</i>
                </a>
            </div>
          </div>
          <Calendar />
        </card>
      </div>
      <!--Main Content-->
      <div class="col-md-6 col-xl-3"
           v-for="stock in stocks"
           :key="stock.title"
      >
        <h4>Stok saat ini</h4>
        <stats-card class="card-stock">
          <!--Title stock card-->
          <div class="stock-header" 
          :class="`stock-header-${stock.title}`" slot="header">
            <p>{{ stock.title }}</p>
            <h4>{{ stock.value }}</h4>
          </div>
          <!--Image stock card-->
          <div class="image" :class="`image-${stock.image}`" slot="image">
            <img src="" alt="product-image">
          </div>
          <!--Content stock card-->
          <div class="content" :class="`content-${stock.content}`" slot="content">
            <h5>{{ stock.content }}</h5>
          </div>
          <!--Button stock card-->
          <div class="button" :class="`button-${stock.button}`" slot="button"> 
            <i class="ti-refresh"></i>
            <p-button>Update</p-button>
          </div>

        </stats-card>
      </div>
    </div>
  </div>
</template>
<script>
import { Card } from '@/components/Cards/Card.vue'
import Button from '../components/Button.vue'
import StatsCard from '../components/Cards/StatsCard.vue';


export default {
  components: {
    Card, Button, StatsCard
  },
  data() {
    return {
      stocks: [
        {
          title: "Stock",
          value: "telur ayam",
          image: "ti-reload",
          content: {
            unit: "120KG",
            price: "Rp25.000"
          },
        },
        {
          title: "Stock",
          value: "daging kalkun",
          image: "ti-reload/",
          content: {
            unit: "180KG",
            price: "Rp42.000"
          }
        }
      ]
    }
  },
  mounted() {
   
  }
};
</script>
<style>
.row {
  display: flexbox;
}
</style>
