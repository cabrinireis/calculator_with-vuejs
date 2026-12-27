<template>
  <main class="calculator-shell" aria-label="Calculadora">
    <section class="calculator">
      <header class="calculator-titlebar" aria-hidden="true">
        <span class="window-dot window-dot--red"></span>
        <span class="window-dot window-dot--yellow"></span>
        <span class="window-dot window-dot--green"></span>
      </header>

      <div class="display" aria-live="polite">{{ formattedDisplay }}</div>

      <div class="keypad">
        <button
          v-for="button in buttons"
          :key="button.label"
          type="button"
          class="key"
          :class="[`key--${button.kind}`, { 'key--wide': button.label === '0' }]"
          @click="press(button)"
        >
          {{ button.label }}
        </button>
      </div>
    </section>
  </main>
</template>

<script>
export default {
  data() {
    return {
      display: '0',
      value: null,
      operator: null,
      waiting: false,
      buttons: [
        'C',
        '±',
        '%',
        '÷',
        '7',
        '8',
        '9',
        '×',
        '4',
        '5',
        '6',
        '−',
        '1',
        '2',
        '3',
        '+',
        '0',
        ',',
        '='
      ].map((label, index) => ({
        label,
        kind:
          index < 3
            ? 'function'
            : ['÷', '×', '−', '+'].includes(label)
            ? 'operator'
            : label === '='
            ? 'equals'
            : 'number'
      }))
    }
  },
  computed: {
    formattedDisplay() {
      return this.display.replace('.', ',')
    }
  },
  mounted() {
    window.addEventListener('keydown', this.keydown)
  },
  beforeDestroy() {
    window.removeEventListener('keydown', this.keydown)
  },
  methods: {
    reset() {
      this.display = '0'
      this.value = null
      this.operator = null
      this.waiting = false
    },
    calculate(a, b) {
      if (this.operator === '+') return a + b
      if (this.operator === '-') return a - b
      if (this.operator === '×') return a * b
      return b === 0 ? null : a / b
    },
    press(button) {
      const { label } = button

      if (label === 'C') return this.reset()
      if (label === '±') {
        this.display = String(Number(this.display) * -1)
        return
      }
      if (label === '%') {
        this.display = String(Number(this.display) / 100)
        return
      }
      if (/^\d$/.test(label)) {
        if (this.waiting) {
          this.display = label
          this.waiting = false
        } else {
          this.display = this.display === '0' ? label : this.display + label
        }
        return
      }
      if (label === ',' && !this.display.includes('.')) {
        this.display += '.'
        return
      }
      if (['÷', '×', '−', '+'].includes(label)) {
        this.value = Number(this.display)
        this.operator = label === '−' ? '-' : label
        this.waiting = true
        return
      }
      if (label === '=' && this.operator) {
        const result = this.calculate(this.value, Number(this.display))
        this.display = result === null ? 'Não é possível dividir por zero' : String(result)
        this.value = null
        this.operator = null
        this.waiting = true
      }
    },
    keydown(event) {
      const map = {
        '*': '×',
        '/': '÷',
        '-': '−',
        '+': '+',
        Enter: '=',
        Escape: 'C',
        '.': ','
      }
      const key = map[event.key] || event.key

      if (/^\d$/.test(key) || [',', 'C', '±', '%', '÷', '×', '−', '+', '='].includes(key)) {
        this.press({ label: key })
      }
    }
  }
}
</script>

<style lang="scss">
@import './style.scss';
</style>
