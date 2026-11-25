<template>
  <div>
  </div>
</template>

<script>
export default {
  emits:['send-sections'],
  data() {
    return {
      Impsections: [
        {
          name: "Applicant Details",
          fields: [
            {
              label: "First Name",
              key: "backend_firstName",
            },

            {
              label: "Last Name",
              key: "backend_lastName",
            },

            {
              label: "Email",
              key: "backend_email",
            },

            {
              label: "Mobile Number",
              key: "backend_mobileNumber",
            },

            {
              label: "Date of Birth",
              key: "backend_dob",
            },
          ],
        },
        {
          name: "Installation Address",
          fields: [
            {
              label: "Street1",
              key: "backend_installationAddress.0.backend_street1",
            },
            {
              label: "Street2",
              key: "backend_installationAddress.0.backend_street2",
            },
            {
              label: "City",
              key: "backend_installationAddress.0.backend_city",
            },
            {
              label: "State",
              key: "backend_installationAddress.0.backend_state",
            },
            {
              label: "Pincode",
              key: "backend_installationAddress.0.backend_pincode",
            },
          ],
        },
        {
          name: "Billing Address",
          fields: [
            {
              label: "Street1",
              key: "backend_billingAddress.0.backend_street1",
            },
            {
              label: "Street2",
              key: "backend_billingAddress.0.backend_street2",
            },
            {
              label: "City",
              key: "backend_billingAddress.0.backend_city",
            },
            {
              label: "State",
              key: "backend_billingAddress.0.backend_state",
            },
            {
              label: "Pincode",
              key: "backend_billingAddress.0.backend_pincode",
            },
          ],
        },
      ],
    };
  },
  mounted(){
    this.$emit('send-sections',this.Impsections);
  }
};
</script>

<style></style>
