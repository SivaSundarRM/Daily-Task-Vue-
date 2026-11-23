
<template>
  <div>
    <div>
      <SelectApplicant @sendData="assignType" />
    </div>

    <div v-if="type" class="search-container">
      <div class="input-wrapper">
        <input
          type="text"
          v-model="searchQuery"
          @keyup.enter="search"
          placeholder="Search Loan ID..."
          class="search-input"
        />

        <button @click="search" class="search-btn">
          🔍
        </button>
      </div>
    </div>

    <div v-for="item in filteredItems" :key="item.backend_loanId">
      <table border="1">
        <thead>
          <tr>
            <th>Field Name</th>
            <th>Original</th>
            <th>L1</th>
            <th>L2</th>
            <th>L3</th>
          </tr>
        </thead>

        <tbody>

          <tr>
            <th scope="row">First Name</th>
            <td>{{ item.backend_firsName }}</td>

            <td>
              {{ getLevelValue(item, 'backend_firsName', 'L1') }} |

              <button @click="openUpdate(item, 'backend_firsName', 'L1')">
                Update
              </button>
            </td>

            <td>
              {{ getLevelValue(item, 'backend_firsName', 'L2') }}  |

              <button @click="openUpdate(item, 'backend_firsName', 'L2')">
                Update
              </button>
            </td>

            <td>
              {{ getLevelValue(item, 'backend_firsName', 'L3') }} |

              <button @click="openUpdate(item, 'backend_firsName', 'L3')">
                Update
              </button>
            </td>
          </tr>

          <tr>
            <th scope="row">Last Name</th>
            <td>{{ item.backend_lastName }}</td>

            <td>
              {{ getLevelValue(item, 'backend_lastName', 'L1') }} |

              <button @click="openUpdate(item, 'backend_lastName', 'L1')">Update</button>
            </td>

            <td>
              {{ getLevelValue(item, 'backend_lastName', 'L2') }} |

              <button @click="openUpdate(item, 'backend_lastName', 'L2')">Update</button>
            </td>

            <td>
              {{ getLevelValue(item, 'backend_lastName', 'L3') }} |

              <button @click="openUpdate(item, 'backend_lastName', 'L3')">Update</button>
            </td>
          </tr>

          <tr>
            <th scope="row">Email</th>
            <td>{{ item.backend_email }}</td>

            <td>
              {{ getLevelValue(item, 'backend_email', 'L1') }} |

              <button @click="openUpdate(item, 'backend_email', 'L1')">Update</button>
            </td>

            <td>
              {{ getLevelValue(item, 'backend_email', 'L2') }} |

              <button @click="openUpdate(item, 'backend_email', 'L2')">Update</button>
            </td>

            <td>
              {{ getLevelValue(item, 'backend_email', 'L3') }} |

              <button @click="openUpdate(item, 'backend_email', 'L3')">Update</button>
            </td>
          </tr>

          <tr>
            <th scope="row">Mobile Number</th>
            <td>{{ item.backend_mobileNumber }}</td>

            <td>
              {{ getLevelValue(item, 'backend_mobileNumber', 'L1') }} |

              <button @click="openUpdate(item, 'backend_mobileNumber', 'L1')">Update</button>
            </td>

            <td>
              {{ getLevelValue(item, 'backend_mobileNumber', 'L2') }} |

              <button @click="openUpdate(item, 'backend_mobileNumber', 'L2')">Update</button>
            </td>

            <td>
              {{ getLevelValue(item, 'backend_mobileNumber', 'L3') }} |

              <button @click="openUpdate(item, 'backend_mobileNumber', 'L3')">Update</button>
            </td>
          </tr>

          <tr>
            <th scope="row">Date of Birth</th>
            <td>{{ item.backend_dob }}</td>

            <td>
              {{ getLevelValue(item, 'backend_dob', 'L1') }} |

              <button @click="openUpdate(item, 'backend_dob', 'L1')">Update</button>
            </td>

            <td>
              {{ getLevelValue(item, 'backend_dob', 'L2') }} |

              <button @click="openUpdate(item, 'backend_dob', 'L2')">Update</button>
            </td>

            <td>
              {{ getLevelValue(item, 'backend_dob', 'L3') }} |

              <button @click="openUpdate(item, 'backend_dob', 'L3')">Update</button>
            </td>
          </tr>


          <tr class="table-second__header">
            <th scope="row" colspan="5">Installation Address</th>
          </tr>

          <tr>
            <th scope="row">Street 1</th>
            <td>{{ item.backend_installationAddress?.[0]?.backend_street1 }}</td>

            <td>
              {{ getLevelValue(item, 'backend_installationAddress.0.backend_street1', 'L1') }} |

              <button @click="openUpdate(item, 'backend_installationAddress.0.backend_street1', 'L1')">Update</button>
            </td>

            <td>
              {{ getLevelValue(item, 'backend_installationAddress.0.backend_street1', 'L2') }} |

              <button @click="openUpdate(item, 'backend_installationAddress.0.backend_street1', 'L2')">Update</button>
            </td>

            <td>
              {{ getLevelValue(item, 'backend_installationAddress.0.backend_street1', 'L3') }} |

              <button @click="openUpdate(item, 'backend_installationAddress.0.backend_street1', 'L3')">Update</button>
            </td>
          </tr>

          <tr>
            <th scope="row">Street 2</th>
            <td>{{ item.backend_installationAddress?.[0]?.backend_street2 }}</td>

            <td>
              {{ getLevelValue(item, 'backend_installationAddress.0.backend_street2', 'L1') }} |

              <button @click="openUpdate(item, 'backend_installationAddress.0.backend_street2', 'L1')">Update</button>
            </td>

            <td>
              {{ getLevelValue(item, 'backend_installationAddress.0.backend_street2', 'L2') }} |

              <button @click="openUpdate(item, 'backend_installationAddress.0.backend_street2', 'L2')">Update</button>
            </td>

            <td>
              {{ getLevelValue(item, 'backend_installationAddress.0.backend_street2', 'L3') }} |

              <button @click="openUpdate(item, 'backend_installationAddress.0.backend_street2', 'L3')">Update</button>
            </td>
          </tr>

          <tr>
            <th scope="row">City</th>
            <td>{{ item.backend_installationAddress?.[0]?.backend_city }}</td>

            <td>
              {{ getLevelValue(item, 'backend_installationAddress.0.backend_city', 'L1') }} |

              <button @click="openUpdate(item, 'backend_installationAddress.0.backend_city', 'L1')">Update</button>
            </td>

            <td>
              {{ getLevelValue(item, 'backend_installationAddress.0.backend_city', 'L2') }} |

              <button @click="openUpdate(item, 'backend_installationAddress.0.backend_city', 'L2')">Update</button>
            </td>

            <td>
              {{ getLevelValue(item, 'backend_installationAddress.0.backend_city', 'L3') }} |

              <button @click="openUpdate(item, 'backend_installationAddress.0.backend_city', 'L3')">Update</button>
            </td>
          </tr>

          <tr>
            <th scope="row">State</th>
            <td>{{ item.backend_installationAddress?.[0]?.backend_state }}</td>

            <td>
              {{ getLevelValue(item, 'backend_installationAddress.0.backend_state', 'L1') }} |

              <button @click="openUpdate(item, 'backend_installationAddress.0.backend_state', 'L1')">Update</button>
            </td>

            <td>
              {{ getLevelValue(item, 'backend_installationAddress.0.backend_state', 'L2') }} |

              <button @click="openUpdate(item, 'backend_installationAddress.0.backend_state', 'L2')">Update</button>
            </td>

            <td>
              {{ getLevelValue(item, 'backend_installationAddress.0.backend_state', 'L3') }} |

              <button @click="openUpdate(item, 'backend_installationAddress.0.backend_state', 'L3')">Update</button>
            </td>
          </tr>

          <tr>
            <th scope="row">Zipcode</th>
            <td>{{ item.backend_installationAddress?.[0]?.backend_pincode }}</td>

            <td>
              {{ getLevelValue(item, 'backend_installationAddress.0.backend_pincode', 'L1') }} |

              <button @click="openUpdate(item, 'backend_installationAddress.0.backend_pincode', 'L1')">Update</button>
            </td>

            <td>
              {{ getLevelValue(item, 'backend_installationAddress.0.backend_pincode', 'L2') }} |

              <button @click="openUpdate(item, 'backend_installationAddress.0.backend_pincode', 'L2')">Update</button>
            </td>

            <td>
              {{ getLevelValue(item, 'backend_installationAddress.0.backend_pincode', 'L3') }} |

              <button @click="openUpdate(item, 'backend_installationAddress.0.backend_pincode', 'L3')">Update</button>
            </td>
          </tr>


          <tr class="table-third__header">
            <th scope="row" colspan="5">Billing Address</th>
          </tr>

          <tr>
            <th scope="row">Street 1</th>
            <td>{{ item.backend_billingAddress?.[0]?.backend_street1 }}</td>

            <td>
              {{ getLevelValue(item, 'backend_billingAddress.0.backend_street1', 'L1') }} |

              <button @click="openUpdate(item, 'backend_billingAddress.0.backend_street1', 'L1')">Update</button>
            </td>

            <td>
              {{ getLevelValue(item, 'backend_billingAddress.0.backend_street1', 'L2') }} |

              <button @click="openUpdate(item, 'backend_billingAddress.0.backend_street1', 'L2')">Update</button>
            </td>

            <td>
              {{ getLevelValue(item, 'backend_billingAddress.0.backend_street1', 'L3') }} |

              <button @click="openUpdate(item, 'backend_billingAddress.0.backend_street1', 'L3')">Update</button>
            </td>
          </tr>

          <tr>
            <th scope="row">Street 2</th>
            <td>{{ item.backend_billingAddress?.[0]?.backend_street2 }}</td>

            <td>
              {{ getLevelValue(item, 'backend_billingAddress.0.backend_street2', 'L1') }} |

              <button @click="openUpdate(item, 'backend_billingAddress.0.backend_street2', 'L1')">Update</button>
            </td>

            <td>
              {{ getLevelValue(item, 'backend_billingAddress.0.backend_street2', 'L2') }} |

              <button @click="openUpdate(item, 'backend_billingAddress.0.backend_street2', 'L2')">Update</button>
            </td>

            <td>
              {{ getLevelValue(item, 'backend_billingAddress.0.backend_street2', 'L3') }} |

              <button @click="openUpdate(item, 'backend_billingAddress.0.backend_street2', 'L3')">Update</button>
            </td>
          </tr>

          <tr>
            <th scope="row">City</th>
            <td>{{ item.backend_billingAddress?.[0]?.backend_city }}</td>

            <td>
              {{ getLevelValue(item, 'backend_billingAddress.0.backend_city', 'L1') }} |

              <button @click="openUpdate(item, 'backend_billingAddress.0.backend_city', 'L1')">Update</button>
            </td>

            <td>
              {{ getLevelValue(item, 'backend_billingAddress.0.backend_city', 'L2') }} |

              <button @click="openUpdate(item, 'backend_billingAddress.0.backend_city', 'L2')">Update</button>
            </td>

            <td>
              {{ getLevelValue(item, 'backend_billingAddress.0.backend_city', 'L3') }} |

              <button @click="openUpdate(item, 'backend_billingAddress.0.backend_city', 'L3')">Update</button>
            </td>
          </tr>

          <tr>
            <th scope="row">State</th>
            <td>{{ item.backend_billingAddress?.[0]?.backend_state }}</td>

            <td>
              {{ getLevelValue(item, 'backend_billingAddress.0.backend_state', 'L1') }} |

              <button @click="openUpdate(item, 'backend_billingAddress.0.backend_state', 'L1')">Update</button>
            </td>

            <td>
              {{ getLevelValue(item, 'backend_billingAddress.0.backend_state', 'L2') }} |

              <button @click="openUpdate(item, 'backend_billingAddress.0.backend_state', 'L2')">Update</button>
            </td>

            <td>
              {{ getLevelValue(item, 'backend_billingAddress.0.backend_state', 'L3') }} |

              <button @click="openUpdate(item, 'backend_billingAddress.0.backend_state', 'L3')">Update</button>
            </td>
          </tr>

          <tr>
            <th scope="row">Zipcode</th>
            <td>{{ item.backend_billingAddress?.[0]?.backend_pincode }}</td>

            <td>
              {{ getLevelValue(item, 'backend_billingAddress.0.backend_pincode', 'L1') }} |

              <button @click="openUpdate(item, 'backend_billingAddress.0.backend_pincode', 'L1')">Update</button>
            </td>

            <td>
              {{ getLevelValue(item, 'backend_billingAddress.0.backend_pincode', 'L2') }} |

              <button @click="openUpdate(item, 'backend_billingAddress.0.backend_pincode', 'L2')">Update</button>
            </td>

            <td>
              {{ getLevelValue(item, 'backend_billingAddress.0.backend_pincode', 'L3') }} |

              <button @click="openUpdate(item, 'backend_billingAddress.0.backend_pincode', 'L3')">Update</button>
            </td>
          </tr>
        </tbody>
      </table>
    </div>

    <div v-if="showPopup" class="modal-overlay">
      <div class="modal">

        <div class="modal-header">
          <h2>Applicant Details Form</h2>
          <button type="button" @click="closePopup">X</button>
        </div>

        <form @submit.prevent="submitUpdate">

          <h3>{{ selectedField }}</h3>

          <div class="form-group">
            <label>Original Value</label>
            <input
              :value="selectedOriginal"
              disabled
            />
          </div>

          <div v-if="selectedLevel === 'L1'">
            <div class="form-group">
              <label>Updated Value</label>
              <input
                v-model="updatedValue"
                type="text"
                required
              />
            </div>

            <button type="submit">
              Submit L1
            </button>
          </div>

          <div v-if="selectedLevel === 'L2'">

            <div class="form-group">
              <label>L1 Updated Value</label>
              <input
                :value="selectedProposed"
                disabled
              />
            </div>

            <p>
              L1 Status:
              <strong>{{ selectedStatus }}</strong>
            </p>

            <div v-if="selectedStatus === 'Submitted'">
              <button type="button" @click="approveL2">
                Approve
              </button>

              <button type="button" @click="rejectL2">
                Reject
              </button>
            </div>

            <p v-else>
              Waiting for L1 submission.
            </p>

          </div>

          <div v-if="selectedLevel === 'L3'">

            <div class="form-group">
              <label>L2 Approved Value</label>
              <input
                :value="selectedProposed"
                disabled
              />
            </div>

            <p>
              L2 Status:
              <strong>{{ selectedStatus }}</strong>
            </p>

            <div v-if="selectedStatus === 'Approved'">
              <button type="button" @click="approveL3">
                Approve
              </button>

              <button type="button" @click="rejectL3">
                Reject
              </button>
            </div>

            <p v-else>
              Waiting for L2 approval.
            </p>

          </div>

          <button type="button" @click="closePopup">
            Close
          </button>

        </form>
      </div>
    </div>

  </div>
</template>

<script>
import SelectApplicant from "./SelectApplicant.vue";

export default {
  name: "EditApplicantDetails",

  components: {
    SelectApplicant
  },

  data() {
    return {
      type: "",
      searchQuery: "",
      submittedQuery: "",

      data: [],

      workflow: {},

      showPopup: false,
      selectedItem: null,
      selectedPath: "",
      selectedLevel: "",
      selectedField: "",
      updatedValue: ""
    };
  },

  computed: {
    filteredItems() {
      if (!this.submittedQuery |
       !this.type) {
        return [];
      }

      return this.data.filter(item => {
        return (
          String(item.backend_loanId ?? "") ===
            this.submittedQuery &&
          item.backend_type === this.type
        );
      });
    },

    selectedEntry() {
      if (!this.selectedItem |
       !this.selectedPath) {
        return null;
      }

      const key = this.getWorkflowKey(
        this.selectedItem,
        this.selectedPath
      );

      return this.workflow[key] || null;
    },

    selectedOriginal() {
      if (!this.selectedItem) return "";

      return this.getOriginalValue(
        this.selectedItem,
        this.selectedPath
      ) ?? "";
    },

    selectedProposed() {
      if (!this.selectedEntry) return "";

      if (this.selectedLevel === "L2") {
        return this.selectedEntry.L1.value;
      }

      if (this.selectedLevel === "L3") {
        return this.selectedEntry.L2.value;
      }

      return "";
    },

    selectedStatus() {
      if (!this.selectedEntry) return "";

      if (this.selectedLevel === "L2") {
        return this.selectedEntry.L1.status;
      }

      if (this.selectedLevel === "L3") {
        return this.selectedEntry.L2.status;
      }

      return "";
    }
  },

  methods: {
    assignType(value) {
      this.type = value;
      this.searchQuery = "";
      this.submittedQuery = "";
    },

    async getDetails() {
      try {
        const response = await fetch(
          "http://localhost:3000/applicantDetails"
        );

        if (!response.ok) {
          throw new Error("HTTP Error Occurred");
        }

        this.data = await response.json();
        console.log("Data:",this.data);

      } catch (error) {
        console.error("Unexpected error:", error);
      }
    },

    search() {
      this.submittedQuery = this.searchQuery.trim();
    },

    getWorkflowKey(item, path) {
      return `${item.backend_loanId}::${path}`;
    },

    getOriginalValue(item, path) {
      return path.split(".").reduce((obj, key) => {
        return obj == null ? undefined : obj[key];
      }, item);
    },

    getEntry(item, path) {
      const key = this.getWorkflowKey(item, path);

      if (!this.workflow[key]) {
        this.workflow[key] = {
          L1: {
            value: "",
            status: "Pending"
          },

          L2: {
            value: "",
            status: "Pending"
          },

          L3: {
            value: "",
            status: "Pending"
          }
        };
      }
      return this.workflow[key];
    },

    getLevelValue(item, path, level) {
      const key = this.getWorkflowKey(item, path);
      const entry = this.workflow[key];

      if (!entry) return "";

      if (
        entry[level].status === "Submitted" |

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

      this.selectedField = path
        .split(".")
        .pop()
        .replace("backend_", "");

      const entry = this.getEntry(item, path);

      if (level === "L1") {
        this.updatedValue =
          entry.L1.status === "Submitted"
            ? entry.L1.value
            : String(this.getOriginalValue(item, path) ?? "");
      }

      this.showPopup = true;
    },

    submitUpdate() {
      if (this.selectedLevel !== "L1") return;

      if (
        this.updatedValue === "" |

        this.updatedValue.trim() === ""
      ) {
        alert("Please enter a value");
        return;
      }

      const entry = this.getEntry(
        this.selectedItem,
        this.selectedPath
      );

      entry.L1.value = this.updatedValue;
      entry.L1.status = "Submitted";

      entry.L2.value = "";
      entry.L2.status = "Pending";

      entry.L3.value = "";
      entry.L3.status = "Pending";

      alert("L1 submitted successfully");

      this.closePopup();
    },

    approveL2() {
      const entry = this.getEntry(
        this.selectedItem,
        this.selectedPath
      );
      console.log("Entry:",entry);
      if (entry.L1.status !== "Submitted") {
        alert("L1 has not submitted the value");
        return;
      }

      entry.L2.value = entry.L1.value;
      entry.L2.status = "Approved";

      alert("L2 approved successfully");

      this.closePopup();
    },

    rejectL2() {
      const entry = this.getEntry(
        this.selectedItem,
        this.selectedPath
      );

      entry.L2.value = "";
      entry.L2.status = "Rejected";

      entry.L3.value = "";
      entry.L3.status = "Pending";

      alert("L2 rejected the update");

      this.closePopup();
    },

    approveL3() {
      const entry = this.getEntry(
        this.selectedItem,
        this.selectedPath
      );
      if (entry.L2.status !== "Approved") {
        alert("L2 has not approved the value");
        return;
      }
      entry.L3.value = entry.L2.value;
      entry.L3.status = "Approved";
      const path = this.selectedPath;
      const parts = path.split(".");
      console.log("Parts",parts);
      console.log("SelectePath:",this.selectedItem.backend_loanId)
      if(parts.length<3){
        const targetRecord = this.data.find(record =>
          record.backend_loanId === this.selectedItem.backend_loanId
        )
        console.log("Target:",targetRecord);
        targetRecord[parts[0]] = entry.L3.value;
      }
      else{
        const targetRecord = this.data.find(record =>
          record.backend_loanId === this.selectedItem.backend_loanId
        )
        targetRecord[parts[0]][parts[1]][parts[2]] = entry.L3.value;
      }
      console.log("Approved Data:",this.data);
      alert("L3 approved successfully");

      this.closePopup();
    },

    rejectL3() {
      const entry = this.getEntry(
        this.selectedItem,
        this.selectedPath
      );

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
    }
  },

  async mounted() {
    await this.getDetails();
  }
};
</script>

