<template>
  <div>
    <div>
      <Fields @send-sections="handleSections" />
    </div>

    <div>
      <SelectApplicant @sendData="assignType" />
    </div>

    <div v-if="type" class="search-container">
      <div class="input-wrapper">
        <input
          type="text"
          v-model="searchQuery"
          placeholder="Search Loan ID..."
          class="search-input"
        />
        <button @click="search" class="search-btn">🔍</button>
      </div>
    </div>

    <div v-for="item in filteredItems" :key="item.backend_loanId" class="table">
      <table border="1">
        <thead>
          <tr>
            <th v-for="field in fieldNames" :key="field">
              {{ field }}
            </th>
          </tr>
        </thead>

        <tbody>
          <template v-for="section in sections" :key="section.name">
            <tr class="table_header">
              <th colspan="5" v-if="section.name !== 'Applicant Details'">
                {{ section.name }}
              </th>
            </tr>

            <tr v-for="field in section.fields" :key="field.key">
              <th>{{ field.label }}</th>

              <td>
                {{ getValue(item, field.key) }}
              </td>

              <td v-for="level in levels" :key="level">
                <p v-if="level === 'L1'">{{ getL1Value(item, field.key) }}</p>
                <p v-else>
                  {{
                    getLevelValue(item, field.key, level)
                      ? getLevelValue(item, field.key, level) + " | "
                      : " "
                  }}
                  <button
                    class="btn"
                    @click="openUpdate(item, field.key, level)"
                  >
                    Update
                  </button>
                </p>
              </td>
            </tr>
          </template>
        </tbody>
      </table>
    </div>

    <div v-if="showPopup" class="modal-overlay">
      <div class="modal">
        <div class="modal-header">
          <h2>Application details</h2>
          <button type="button" @click="closePopup">X</button>
        </div>

        <form @submit.prevent="submitUpdate">
          <h3>{{ selectedField }}</h3>

          <div class="form-group">
            <label>Original Value</label>
            <input :value="selectedOriginal" disabled />
          </div>

          <div v-if="selectedLevel === 'L2'">
            <div class="form-group">
              <label>Updated Value</label>

              <input v-model="updatedValue" type="text" />
            </div>

            <button type="submit">Submit L2</button>
          </div>

          <div v-if="selectedLevel === 'L3'">
            <div class="form-group">
              <label>L2 Updated Value</label>

              <input :value="selectedProposed" disabled />
            </div>

            <p>L2 Status: {{ selectedStatus }}</p>

            <div v-if="selectedStatus === 'Submitted'">
              <button type="button" @click="approveL3">Approve</button>

              <button type="button" @click="rejectL3">Reject</button>
            </div>

            <p v-else>Waiting for L2 submission.</p>
          </div>
        </form>
      </div>
    </div>
  </div>
</template>

<script>
import Fields from "../components/Fields.vue";
import SelectApplicant from "../components/SelectApplicant.vue";

export default {
  components: {
    Fields,
    SelectApplicant,
  },

  data() {
    return {
      type: "",
      searchQuery: "",
      submittedQuery: "",

      data: [],
      workflow: {},
      L1_data: [],
      showPopup: false,

      selectedItem: null,
      selectedPath: "",
      selectedField: "",
      selectedLevel: "",

      updatedValue: "",

      fieldNames: ["Field Name", "Original", "L1", "L2", "L3"],

      levels: ["L1", "L2", "L3"],

      sections: [],
    };
  },

  computed: {
    filteredItems() {
      if (!this.submittedQuery || !this.type) {
        return [];
      }

      return this.data.filter((item) => {
        return (
          String(item.backend_loanId ?? "") === this.submittedQuery &&
          item.backend_type === this.type
        );
      });
    },

    selectedEntry() {
      if (!this.selectedItem || !this.selectedPath) {
        return null;
      }

      const key = this.getWorkflowKey(this.selectedItem, this.selectedPath);

      return this.workflow[key] || null;
    },

    selectedOriginal() {
      if (!this.selectedItem) {
        return "";
      }

      return this.getOriginalValue(this.selectedItem, this.selectedPath) ?? "";
    },

    selectedProposed() {
      if (!this.selectedEntry) {
        return "";
      }

      // if (this.selectedLevel === "L2") {
      //   return this.selectedEntry.L1.value;
      // }

      if (this.selectedLevel === "L3") {
        return this.selectedEntry.L2.value;
      }

      return "";
    },

    selectedStatus() {
      if (!this.selectedEntry) {
        return "";
      }

      // if (this.selectedLevel === "L2") {
      //   return this.selectedEntry.L1.status;
      // }

      if (this.selectedLevel === "L3") {
        return this.selectedEntry.L2.status;
      }

      return "";
    },
  },

  methods: {
    assignType(value) {
      this.type = value;
      this.searchQuery = "";
      this.submittedQuery = "";
    },

    async getDetails() {
      try {
        const response = await fetch("http://localhost:3000/applicantDetails");
        if (!response.ok) {
          throw new Error("HTTP Error Occurred");
        }

        const details = await response.json();

        this.data = details;

        console.log("Data:", this.data);
      } catch (error) {
        console.log("Error:", error);
      }
    },
    async getL1dDetails() {
      try {
        const res = await fetch("http://localhost:5000/L1applicantDetails");
        if (!res.ok) {
          throw new Error("Http Error occured");
        }
        const data = await res.json();
        this.L1_data = data;
        console.log("L1_data:", this.L1_data);
      } catch (err) {
        console.log("Error:", err);
      }
    },
    search() {
      this.submittedQuery = this.searchQuery.trim();

      console.log("Query:", this.submittedQuery);
    },

    handleSections(data) {
      this.sections = data;

      console.log("Received Data:", this.sections);
    },

    getWorkflowKey(item, path) {
      return `${item.backend_loanId}::${path}`;
    },

    getValue(item, path) {
      return path.split(".").reduce((obj, key) => {
        return obj == null ? undefined : obj[key];
      }, item);
    },
    getL1Value(item, path) {
      const data = this.L1_data.find((element) => {
        return element.L1_backend_loanId === item.backend_loanId;
      });
      console.log("Data:", data);
      const L1path = path.split(".").map((element) => {
        return isNaN(element) ? `L1_${element}` : element;
      });
      console.log("L1path:", L1path);
      console.log(
        "L1data:",
        L1path.reduce((obj, key) => (obj == null ? undefined : obj[key]), data),
      );
      return L1path.reduce((obj, key) => {
        return obj == null ? undefined : obj[key];
      }, data);
    },
    getOriginalValue(item, path) {
      return this.getValue(item, path);
    },

    getEntry(item, path) {
      const key = this.getWorkflowKey(item, path);

      if (!this.workflow[key]) {
        this.workflow[key] = {
          L2: {
            value: "",
            status: "Pending",
          },

          L3: {
            value: "",
            status: "Pending",
          },
        };
      }
      console.log("Workflow:", this.workflow[key]);
      return this.workflow[key];
    },

    getLevelValue(item, path, level) {
      const key = this.getWorkflowKey(item, path);

      const entry = this.workflow[key];

      if (!entry) {
        return "";
      }

      if (
        entry[level].status === "Submitted" ||
        entry[level].status === "Approved"
      ) {
        return entry[level].value;
      }

      if (entry[level].status === "Rejected") {
        return "Rejected";
      }

      return "";
    },

    openUpdate(item, path, level) {
      this.selectedItem = item;
      this.selectedPath = path;
      this.selectedLevel = level;
      this.selectedField = path.split(".").pop().replace("backend_", "");
      console.log("Item:", item);
      console.log(` Path:${path} Level:${level}`);
      const entry = this.getEntry(item, path);
      console.log("Entry", entry);
      if (level === "L2") {
        this.updatedValue =
          entry.L2.status === "Submitted"
            ? entry.L2.value
            : String(this.getOriginalValue(item, path) ?? "");
      }

      this.showPopup = true;
    },

    submitUpdate() {
      if (this.selectedLevel !== "L2") {
        return;
      }

      if (this.updatedValue === "" || this.updatedValue.trim() === "") {
        alert("Please enter a value");
        return;
      }

      const entry = this.getEntry(this.selectedItem, this.selectedPath);

      entry.L2.value = this.updatedValue;
      entry.L2.status = "Submitted";
      entry.L3.value = "";
      entry.L3.status = "Pending";

      alert("L2 submitted successfully");

      this.closePopup();
    },
    approveL3() {
      const entry = this.getEntry(this.selectedItem, this.selectedPath);
      if (entry.L2.status !== "Submitted") {
        alert("L2 has not Submitted the value");
        return;
      }
      entry.L3.value = entry.L2.value;
      entry.L3.status = "Approved";

      const path = this.selectedPath;
      const parts = path.split(".");
      console.log("Parts", parts);
      console.log("SelectePath:", this.selectedItem.backend_loanId);
      if (parts.length < 3) {
        const targetRecord = this.data.find(
          (record) =>
            record.backend_loanId === this.selectedItem.backend_loanId,
        );
        console.log("Target:", targetRecord);
        targetRecord[parts[0]] = entry.L3.value;
      } else {
        const targetRecord = this.data.find(
          (record) =>
            record.backend_loanId === this.selectedItem.backend_loanId,
        );
        targetRecord[parts[0]][parts[1]][parts[2]] = entry.L3.value;
      }
      console.log("Approved Data:", this.data);
      alert("L3 approved successfully");

      this.closePopup();
    },

    rejectL3() {
      const entry = this.getEntry(this.selectedItem, this.selectedPath);

      entry.L3.value = "";
      entry.L3.status = "Rejected";

      alert("L3 rejected the update");

      this.closePopup();
    },

    closePopup() {
      this.showPopup = false;

      this.selectedItem = null;
      this.selectedPath = "";
      this.selectedLevel = "";
      this.selectedField = "";
      this.updatedValue = "";
    },
  },

  mounted() {
    this.getDetails();
    this.getL1dDetails();
  },
};
</script>

<style></style>
