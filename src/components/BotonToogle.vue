<script>
export default {
  data() {
    return {
      esVisible: false,
    }
  },
  emits: ['response'],
  methods: {
    clcikBoton() {
      this.esVisible = !this.esVisible
      this.$emit('response', this.esVisible)
    },
  },
  props: {
    parVisible: Boolean,
    padre: String,
  },
  mounted() {
    this.esVisible = this.parVisible
  },
  watch: {
    parVisible() {
      this.esVisible = this.parVisible
    },
  },
  computed: {
    txtBtn() {
      if (this.padre === 'a') {
        return this.esVisible ? 'Ocultar todo' : 'Mostrar Todos'
      }
      return this.esVisible ? '-' : '+'
    },
  },
}
</script>

<template>
  <button
    @click="clcikBoton"
    :class="['btn', { 'btn-success': !esVisible, 'btn-danger': esVisible }]"
  >
    {{ txtBtn }}
  </button>
</template>
