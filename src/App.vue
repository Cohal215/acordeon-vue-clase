<script>
import AcordeonComp from './components/AcordeonComp.vue'
import BotonToogle from './components/BotonToogle.vue'
export default {
  components: {
    AcordeonComp,
    BotonToogle,
  },
  data() {
    return {
      esVisible: false,
      estado: [],
    }
  },
  computed: {
    visTotal() {
      if (this.estado.every((x) => x === true)) {
        return true
      } else if (this.estado.every((x) => x === false)) {
        return false
      }
      return this.esVisible
    },
  },
  watch: {
    visTotal() {
      this.esVisible = this.visTotal
    },
  },
}
</script>

<template>
  <div class="container">
    <header>
      <h1>Elementos Acordeón con componentes de Vue</h1>
    </header>
    <section class="row mt-5">
      <div>
        <BotonToogle @response="(res) => (esVisible = res)" padre="a" :par-visible="visTotal" />
      </div>
      <AcordeonComp :vis-parent="esVisible" @estado="(vis) => (estado[0] = vis)">
        <template #titulo>Primera pregunta</template>
        <template #texto>Respuesta a la primera pregunta</template>
      </AcordeonComp>
      <AcordeonComp :vis-parent="esVisible" @estado="(vis) => (estado[1] = vis)">
        <template #titulo>Segunda pregunta</template>
        <template #texto>Respuesta a la segunda pregunta</template>
      </AcordeonComp>
      <AcordeonComp :vis-parent="esVisible" @estado="(vis) => (estado[2] = vis)">
        <template #titulo>Tercera pregunta</template>
        <template #texto>
          <p>Bloque de texto para el tercer componente Acordeón</p>
          <p>Otro párrafo como contenido del texto de muestra</p>
        </template>
      </AcordeonComp>
    </section>
  </div>
</template>

<style scoped></style>
