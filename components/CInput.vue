<script lang="ts" setup>
import { PropType, ref } from "vue";

const characters = ["0", "1", "2", "3", "4", "5", "6", "7", "8", "9", "a", "b", "c", "d", "e", "f"];

const emit = defineEmits(["changeValue"]);

const props = defineProps({
  placeholder: {
    type: String as PropType<string | undefined>,
    required: false,
    default: () => "",
  },
  required: {
    type: Boolean as PropType<boolean>,
    required: true,
  },
  type: {
    type: String as PropType<"text" | "number" | "date">,
    required: true,
  },
  pattern: {
    type: String as PropType<string>,
    required: true,
  },
  fieldName: {
    type: String as PropType<string>,
    required: true,
  },
  value: {
    type: String as PropType<string>,
    required: false,
  },
});

const value = ref(props.type === "number" ? (props.value ? parseInt(props.value) : props.value) : props.value || "");

function getId() {
  let res = "";
  for (let i = 0; i < 32; i++) {
    res += characters[Math.floor(Math.random() * characters.length)];
  }
  return res;
}

const _id = ref(getId());
</script>

<template>
  <label :for="_id"></label>
  <input :id="_id" :type="type" :pattern="pattern" :required="required" v-model="value" @change="(v) => emit('changeValue', [fieldName, (v.target as HTMLInputElement).value])" />
</template>
