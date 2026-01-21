<script>
import BotonToogle from './BotonToogle.vue'

export default {
  components: {
    BotonToogle,
  },
  emits: ['estado'],
  data() {
    return {
      visible: true,
    }
  },
  props: {
    visParent: Boolean,
  },
  mounted() {
    this.visible = this.visParent
  },
  watch: {
    visParent() {
      this.visible = this.visParent
    },
    visible() {
      this.$emit('estado', this.visible)
    },
  },
}
</script>

<template>
  <div class="contenedor">
    <header class="d-flex justify-content-between my-2">
      <h3 @click="visible = !visible"><slot name="titulo">Título de respaldo</slot></h3>
      <boton-toogle @response="(res) => (visible = res)" :par-visible="visible" padre="b" />
    </header>
    <div v-if="visible" class="respuesta">
      <div><slot name="texto">Texto de muestra</slot></div>
    </div>
  </div>
</template>

<style scoped>
.respuesta {
  border: 1px solid lightgray;
  padding: 1rem;
}
</style>
