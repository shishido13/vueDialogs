<template>
  <v-dialog v-model="dialog" max-width="400">
    <v-card>
      <v-card-title class="text-h5">確認</v-card-title>
      <v-card-text>{{ message }}</v-card-text>
      <v-card-actions>
        <v-spacer></v-spacer>
        <v-btn color="grey-darken-1" variant="text" @click="cancel">
          {{ cancelText }}
        </v-btn>
        <v-btn color="primary" variant="text" @click="agree">
          {{ okText }}
        </v-btn>
      </v-card-actions>
    </v-card>
  </v-dialog>
</template>

<script setup>
import { ref } from 'vue'

const dialog = ref(false)
const message = ref('')
const okText = ref('はい')
const cancelText = ref('いいえ')

// Promiseの解消関数を保持する変数
let resolvePromise

const open = (msg, ok = 'はい', cancel = 'いいえ') => {
  message.value = msg
  okText.value = ok
  cancelText.value = cancel
  dialog.value = true

  // Promiseを返し、外部でawaitできるようにする
  return new Promise((resolve) => {
    resolvePromise = resolve
  })
}

const agree = () => {
  dialog.value = false
  resolvePromise(true) // trueを返してPromiseを完了
}

const cancel = () => {
  dialog.value = false
  resolvePromise(false) // falseを返してPromiseを完了
}

// 親コンポーネントからメソッドを呼べるように公開
defineExpose({ open })
</script>