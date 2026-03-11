#### 使用例

```
<template>
  <v-container>
    <v-btn color="error" @click="handleDelete">データを削除する</v-btn>

    <ConfirmDialog ref="confirm" />
  </v-container>
</template>

<script setup>
import { ref } from 'vue'
import ConfirmDialog from './ConfirmDialog.vue'

const confirm = ref(null)

const handleDelete = async () => {
  // await でダイアログが閉じるのを待機
  const result = await confirm.value.open(
    "本当に削除してもよろしいですか？",
    "削除する",
    "やめる"
  )

  if (result) {
    console.log("削除を実行します")
    // ここに削除処理を記述
  } else {
    console.log("キャンセルされました")
  }
}
</script>
```