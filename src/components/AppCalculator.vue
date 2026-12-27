<template>
  <main class="calculator-shell" aria-label="Calculadora">
    <section class="calculator">
      <header class="calculator-titlebar" aria-hidden="true">
        <span class="window-dot window-dot--red"></span>
        <span class="window-dot window-dot--yellow"></span>
        <span class="window-dot window-dot--green"></span>
      </header>

      <div class="display" aria-live="polite">
        <div class="expression" :class="{ 'expression--result': expression && !operator }">
          {{ formattedExpression }}
        </div>
        <div v-if="!operator" class="display-value">{{ formattedDisplay }}</div>
      </div>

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
      expression: '',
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
    formattedExpression() {
      return this.expression.replace(/\./g, ',')
    },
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
      this.expression = ''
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
        this.updateExpression()
        return
      }
      if (label === '%') {
        this.display = String(Number(this.display) / 100)
        this.updateExpression()
        return
      }
      if (/^\d$/.test(label)) {
        if (this.waiting) {
          this.display = label
          this.waiting = false
          if (!this.operator) this.expression = ''
        } else {
          this.display = this.display === '0' ? label : this.display + label
        }
        this.updateExpression()
        return
      }
      if (label === ',' && !this.display.includes('.')) {
        this.display += '.'
        this.updateExpression()
        return
      }
      if (['÷', '×', '−', '+'].includes(label)) {
        this.value = Number(this.display)
        this.operator = label === '−' ? '-' : label
        this.expression = `${this.display}${label}`
        this.waiting = true
        return
      }
      if (label === '=' && this.operator) {
        const operatorSymbol = this.operator === '-' ? '−' : this.operator
        this.expression = `${this.value}${operatorSymbol}${this.display}`
        const result = this.calculate(this.value, Number(this.display))
        this.display = result === null ? 'Não é possível dividir por zero' : String(result)
        this.value = null
        this.operator = null
        this.waiting = true
      }
    },
    updateExpression() {
      if (this.operator && !this.waiting) {
        const operatorSymbol = this.operator === '-' ? '−' : this.operator
        this.expression = `${this.value}${operatorSymbol}${this.display}`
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
