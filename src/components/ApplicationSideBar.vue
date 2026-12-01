<template>
  <div id="sidebar" class="sidebar" :class="{ isOpen }">
    <button type="button" class="sidebar-opener" @click="toggle">
      {{ openerText }}
    </button>
    <ul class="sidebar-menu">
      <li class="sidebar-menu-item">
        <img
          class="zap-emoji"
          src="https://s3-us-west-2.amazonaws.com/s.cdpn.io/19332/zap-emoji.svg"
          alt="Zap Emoji"
        />
      </li>
      <li
        v-for="item in menu"
        :key="item"
        class="sidebar-menu-item"
      >
        {{ item }}
    </li>
    </ul>
  </div>
</template>

<script>
export default {
  name: 'AppSidebar',
  data() {
    return {
      isOpen: false,
      menu: ['Dashboard','Transactions','Rate Sheet','Admin','Status Tracker'],
    }
  },
  computed: {
    openerText() {
      return this.isOpen ? 'Close' : 'Open'
    }
  },
  methods: {
    open() {
      this.isOpen = true
    },
    close() {
      this.isOpen = false
    },
    toggle() {
      this.isOpen = !this.isOpen
    }
  }
}
</script>
