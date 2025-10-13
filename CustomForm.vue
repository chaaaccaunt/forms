<script lang="ts" setup>
import { onMounted, PropType, ref } from "vue";
import CInput from "./components/CInput.vue";
import CSelect from "./components/CSelect.vue";

interface iRequiredFlags {
  required: boolean;
  fieldName: string;
  value: any;
  placeholder?: string;
}

interface iInputProps extends iRequiredFlags {
  type: "number" | "text";
  pattern: string;
}

interface iSelectProps extends iRequiredFlags {
  options: {
    value: any;
    name: string;
  }[];
}

export type iPropsType<T extends "fieldName" | "value"> = {
  [key: string]: {
    input?: Omit<iInputProps, T>;
    select?: Omit<iSelectProps, T>;
  };
};

type iMethods = "POST" | "PUT" | "UPDATE";

interface RequestOptions {
  method: iMethods;
  url: string;
  updateEntityId: number;
  additionalHeaders?: { key: string; value: string }[];
}

export type iRequestOptions<T extends iMethods> = T extends "POST"
  ? Omit<RequestOptions, "updateEntityId"> & { data: iPropsType<"fieldName" | "value"> }
  : RequestOptions & { data: iPropsType<"fieldName"> };

const emit = defineEmits(["result"]);

const props = defineProps({
  options: {
    type: Object as PropType<iRequestOptions<"POST"> | iRequestOptions<"PUT"> | iRequestOptions<"UPDATE">>,
    required: true,
  },
});

const payload = ref<{ [key: string]: any }>({});

const componentsList = ref<({ type: "input"; inputProps: iInputProps } | { type: "select"; selectProps: iSelectProps })[]>([]);

function doRequest(option: iRequestOptions<"POST"> | iRequestOptions<"PUT"> | iRequestOptions<"UPDATE">) {
  return new Promise((resolve, reject) => {
    if (option.method !== "POST") {
      // @ts-ignore
      if (!option.updateEntityId) throw new Error(`Missing "updateEntityId" field on making update request`);
      // @ts-ignore
      payload.value.id = option.updateEntityId;
    }
    const init: RequestInit = {
      method: option.method,
      headers: {
        "Content-Type": "application/json; charset=utf-8",
      },
      body: JSON.stringify(payload.value),
      credentials: "include",
    };
    if (Array.isArray(option.additionalHeaders) && option.additionalHeaders.length) {
      option.additionalHeaders.forEach((s) => (init.headers![s.key as keyof HeadersInit] = s.value));
    }
    fetch(option.url, init)
      .then((response) => response.json())
      .then((result) => {
        return resolve(result);
      })
      .catch((error) => reject(error));
  });
}

function finish() {
  doRequest(props.options)
    .then((result) => emit("result", result))
    .catch((error) => {
      throw new Error(error);
    });
}

function changeValue([key, value]: [string, any]) {
  payload.value[key] = value;
}

onMounted(() => {
  Object.entries(props.options.data).forEach(([k, v], i) => {
    Object.entries(v).forEach(([sk, sv]) => {
      payload.value[k] = null;
      if (sk === "input") {
        const { pattern, required, type, placeholder } = sv as iInputProps;
        // @ts-ignore
        componentsList.value.push({ type: "input", inputProps: { pattern, required, type, placeholder, fieldName: k, value: sv.value || "" } as iInputProps });
      } else if (sk === "select") {
        const { required, placeholder, options } = sv as iSelectProps;
        // @ts-ignore
        componentsList.value.push({ type: "select", selectProps: { options, required, placeholder, fieldName: k, value: sv.value || "" } });
      } else return;
    });
  });
});
</script>

<template>
  <form @submit.prevent="finish">
    <div v-for="c in componentsList">
      <CInput
        v-if="c.type === 'input'"
        :pattern="c.inputProps.pattern"
        :placeholder="c.inputProps.placeholder"
        :required="c.inputProps.required"
        :type="c.inputProps.type"
        :field-name="c.inputProps.fieldName"
        :value="c.inputProps.value.toString()"
        @changeValue="changeValue"
      />
      <CSelect
        v-else-if="c.type === 'select'"
        :options="c.selectProps.options"
        :placeholder="c.selectProps.placeholder"
        :required="c.selectProps.required"
        :field-name="c.selectProps.fieldName"
        :value="c.selectProps.value.toString()"
        @changeValue="changeValue"
      />
    </div>
    <div>
      <button type="button">Закрыть</button>
      <button type="button">Очистить</button>
      <button type="submit">Сохранить</button>
    </div>
  </form>
</template>
