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
  options: {
    type: Array as PropType<{ value: any; name: any }[]>,
    required: true,
  },
  fieldName: {
    type: String as PropType<string>,
    required: true,
  },
  value: {
    type: String as PropType<any>,
    required: false,
  },
});

const selectedValue = ref(props.value || "");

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
  <select
    :placeholder="placeholder"
    :id="_id"
    :required="required"
    v-model="selectedValue"
    @change="(v) => emit('changeValue', [fieldName, (v.target as HTMLSelectElement).value])"
  >
    <option :value="''">{{ placeholder ? placeholder : "Выберите значение" }}</option>
    <option v-for="(o, i) in options" :value="o.value" :key="i">{{ o.name }}</option>
  </select>
</template>
