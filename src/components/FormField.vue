<template>
  <label :for="name">
    {{ label }}
    <textarea
      v-if="type === 'textarea'"
      :id="name"
      :name="name"
      :rows="rows"
      :value="modelValue"
      @input="updateValue"
    ></textarea>
    <input
      v-else
      :id="name"
      :name="name"
      :type="type"
      :value="modelValue"
      @input="updateValue"
    />
    <small>{{ error }}</small>
  </label>
</template>

<script setup>
defineProps({
  label: String,
  name: String,
  type: {
    type: String,
    default: "text"
  },
  modelValue: String,
  error: String,
  rows: Number
});

const emit = defineEmits(["update:modelValue"]);

function updateValue(event) {
  emit("update:modelValue", event.target.value);
}
</script>
