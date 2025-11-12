<template>
  <card>
    <div :class="outerCard">
      <div class="row">
        <!--Header-->
        <div class="col-5" v-if="$slots.header">
          <slot name="header"></slot>
        </div>
        <!--Image-->
        <div class="col-5" v-if="$slots.image">
          <slot name="image"></slot>
        </div>
        <!--Content-->
        <div class="col-7" v-if="$slots.content">
          <slot name="content"></slot>
        </div>
      </div>
      <!--Footer-->
      <div v-if="$slots.footer">
        <hr />
        <slot name="footer"></slot>
      </div>
      <!--Button-->
      <div class="col-5" v-if="$slots.button">
        <slot name="button"></slot>
      </div>
    </div>
  </card>
</template>
<script>
import Card from "./Card.vue";

export default {
  name: "stats-card",
  components: {
    Card,
  },
  data() {
    return {
      outerCard: "borderDefault"
    }
  }
};
</script>
<style>

div {
  padding: 2px;
}

.borderDefault {
  border: solid black 1px
}

</style>
