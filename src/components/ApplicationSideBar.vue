<template>
  <div id="sidebar" class="sidebar" :class="{ isOpen }">
    <button
      type="button"
      class="sidebar-opener"
      :aria-expanded="isOpen"
      @click="toggle"
    >
      {{ isOpen ? "<=" : "=>" }}
    </button>

    <ul class="sidebar-menu">
      <li v-for="item in menu" :key="item.name" class="sidebar-menu-item">
        <div
          class="menu-row"
          @click="handleItemClick(item)"
          v-tooltip.right="{
            content: item.children?.length
              ? item.children.map((child) => child.name).join('<br>')
              : item.name,
            html: true,
            disabled: isOpen,
          }"
        >
          <img v-if="item.icon" :src="item.icon" :alt="item.name" />
          <span>
            {{ item.name }}
          </span>

          <span v-if="item.children?.length" class="arrow">
            {{ openMenus[item.name] ? "▲" : "▼" }}
          </span>
        </div>

        <ul
          v-if="item.children?.length && openMenus[item.name]"
          class="sidebar-submenu"
        >
          <li
            v-for="child in item.children"
            :key="child.name"
            class="sidebar-submenu-item"
            @click="handleChildClick(child)"
          >
            <span>
              <img v-if="child.icon" :src="child.icon" :alt="child.name" />
            </span>
            <span>{{ child.name }}</span>
          </li>
        </ul>
      </li>
    </ul>
  </div>
</template>

<script>
import listIcon from "../assets/list.png";
import dashboardIcon from "../assets/dashboard.png";
import transactionIcon from "../assets/transaction.png";
import ratingIcon from "../assets/rating.png";
import profileIcon from "../assets/profile.png";
import focusIcon from "../assets/focus.png";

export default {
  name: "AppSidebar",
  data() {
    return {
      listIcon,
      isOpen: false,
      openMenus: {},
      menu: [
        { name: "Dashboard", icon: dashboardIcon },
        {
          name: "Transactions",

          children: [{ name: "Financial Transactions" }],
        },
        { name: "Rate Sheet", icon: ratingIcon },
        {
          name: "Admin",
          icon: profileIcon,
          role:true,
          children: [
            { name: "User Management", icon: profileIcon ,role:true},
            { name: "Retailer Locations" },
            { name: "Reset Password" },
          ],
        },
        { name: "Status Tracker", icon: focusIcon,role:true },
      ],
    };
  },
  computed: {
    openerText() {
      return this.isOpen ? "Close sidebar" : "Open sidebar";
    },
  },
  methods: {
    toggle() {
      this.isOpen = !this.isOpen;
    },
    handleItemClick(item) {
      if (item.children) {
        this.openMenus[item.name] = !this.openMenus[item.name];
      }
    },
    handleChildClick(child) {
      console.log(`Clicked on child menu item: ${child.name}`);
    },
  },
};
</script>
