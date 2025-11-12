<template>
  <div class="card">
    <!-- Image -->
    <div class="card-image" v-if="$slots.image">
      <slot name="image"></slot>
    </div>

    <!--Header-->
    <div class="card-header" v-if="$slots.header || title">
      <slot name="header">
        <h4 class="card-title">{{ title }}</h4>
        <p class="card-category" v-if="subTitle">{{ subTitle }}</p>
      </slot>
    </div>
    <!--Content-->
    <div class="card-body" v-if="$slots.default">
      <slot></slot>
    </div>
    <!--Button-->
    <div class="card-button" v-if="$slots.button">
      <slot name="p-button"></slot>
    </div>
    <slot name="raw-content"></slot>
    <!--Footer-->
    <div class="card-footer" v-if="$slots.footer">
      <hr />
      <slot name="footer"></slot>
    </div>
  </div>
</template>

<style scoped>
</style>

<script>
import Button  from '@/components/Button.vue'
export default {
  name: "card",
  components: {
    Button
  },
  props: {
    title: String,
    subTitle: String,
  },
};
</script>
<style></style>
