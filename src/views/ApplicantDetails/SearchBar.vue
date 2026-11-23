<template>
  
</template>

<script>
export default {
  data() {
    return {
      data: [],
      searchQuery: "",
      submittedQuery: "",
    };
  },
  computed: {
    filteredItems() {
      const query = this.submittedQuery.trim().toLowerCase();
      console.log(`Query Type:${typeof query} Query:${query}`);
      console.log(
        this.data.find(
          (item) =>
            String(item.loanId ?? "").toLowerCase() ===
            query.toLowerCase().trim()
        )
      );
      return this.data.find(
        (item) =>
          String(item.loanId ?? "").toLowerCase() === query.toLowerCase().trim()
      );
    },
  },
  
  mounted() {
    this.getDetails();
  },
};
</script>

<style scoped>
.search-container {
  display: flex;
  flex-direction: column;
  flex: 1;
  gap: 20px;
  min-width: 0;
  max-width: 400px;
  height: 42px;
  align-items: center;
  margin-bottom: 20px;
}

.input-wrapper {
  display: flex;
  flex-direction: row;
}
.search-input {
  width: 100%;
  min-width: 0;
  height: 44px;
  padding: 0 20px;
  border: none;
  outline: none;
  border-radius: 50px 0 0 50px;
  background-color: #e0e0e0;
  font-size: 15px;
}

.search-btn {
  display: flex;
  align-items: center;
  justify-content: center;
  background-color: #0c007d;
  border-radius: 0 50px 50px 0;
}

.search {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 44px;
  height: 44px;
  padding: 0;
  background-color: #0b0080;
  border: none;
  border-radius: 0px 50px 50px 0px;
  cursor: pointer;
  transition: background-color 0.2s ease, transform 0.15s ease,
    box-shadow 0.2s ease;
  box-shadow: 0 2px 5px rgba(0, 0, 0, 0.15);
}

.search:hover {
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
  cursor: pointer;
}

.icnsrchicn {
  width: 22px;
  height: 22px;
  object-fit: contain;
  display: block;
}

.items {
  display: flex;
  justify-content: center;
  align-items: center;
}
</style>