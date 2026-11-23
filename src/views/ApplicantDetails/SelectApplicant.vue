<template>
  <div>
    <div class="applicant">
      <div class="applicant_details">
        <div class="applicant_select">
          <div>
            <label for="applicant-select">Type of Update:</label>
          </div>

          <div>
            <select id="applicant-select" v-model="applicantSelect" >
              <option disabled value="">Please select one</option>

              <option
                v-for="option in applicantSelectOptions"
                :key="option"
                :value="option"
              >
                {{ option }}
              </option>
            </select>
          </div>
        </div>

        <div class="applicant_type">
          <div>
            <label for="applicant-type">Sub Type:</label>
          </div>

          <div>
            <select id="applicant-type" v-model="applicantType">
              <option disabled value="">Please select one</option>

              <option
                v-for="option in applicantTypeOptions"
                :key="option"
                :value="option"
              >
                {{ option }}
              </option>
            </select>
          </div>
        </div>
      </div>
    </div>
    <div></div>
  </div>
</template>

<script>
export default {
  emits: ["sendData"],
  data() {
    return {
      applicantSelect: "",
      applicantType: "",

      applicantSelectOptions: [
        "Update Applicant Details",
        "Update Co-Applicant Details",
      ],

      applicantTypeOptions: ["Applicant", "Co-Applicant"],

      data: [],
      filteredData: [],
      flowData: [],
    };
  },
  watch: {
    applicantSelect(newVal) {
      if (newVal === "Update Applicant Details") {
        this.applicantType = "Applicant";
      } else if (newVal === "Update Co-Applicant Details") {
        this.applicantType = "Co-Applicant";
      }
      this.$emit("sendData", this.applicantType);
    },
    applicantType(newVal) {
      if (newVal === "Applicant") {
        this.applicantSelect = "Update Applicant Details";
      } else if (newVal === "Co-Applicant") {
        this.applicantSelect = "Update Co-Applicant Details";
      }
      this.$emit("sendData", this.applicantType);
    },
  },
};
</script>

<style scoped>

</style>