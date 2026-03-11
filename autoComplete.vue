<template>
  <v-autocomplete
    v-model="selectedItem"
    :items="items"
    :loading="loading"
    :search-input.sync="searchQuery"
    label="半角数字で検索"
    placeholder="例: 12345"
    item-title="name"
    item-value="id"
    return-object
    clearable
    @update:search="onSearchInput"
  ></v-autocomplete>
</template>

<script setup>
import { ref, watch } from 'vue'
import debounce from 'lodash/debounce'

const emit = defineEmits(['selected'])

const items = ref([])
const loading = ref(false)
const searchQuery = ref('')
const selectedItem = ref(null)

// 実行中のリクエストをキャンセルするためのコントローラー
let abortController = null

// 1. 入力制御 & デバウンス
const onSearchInput = (val) => {
  // 半角数字以外を除去
  const numericVal = val.replace(/[^0-9]/g, '')
  
  if (numericVal !== val) {
    searchQuery.value = numericVal
  }

  if (numericVal) {
    debouncedFetch(numericVal)
  }
}

// 2. 0.5秒待機して検索実行
const debouncedFetch = debounce(async (query) => {
  // 以前のリクエストがあればキャンセル
  if (abortController) {
    abortController.abort()
  }
  
  abortController = new AbortController()
  loading.value = true

  try {
    // API呼び出し（ダミー）
    const response = await fetch(`https://api.example.com/search?q=${query}`, {
      signal: abortController.signal
    })
    const data = await response.json()
    items.value = data.results
  } catch (err) {
    if (err.name !== 'AbortError') {
      console.error('検索エラー:', err)
    }
  } finally {
    loading.value = false
  }
}, 500)

// 3. 選択されたら親に渡してクリア
watch(selectedItem, (newVal) => {
  if (newVal) {
    emit('selected', newVal) // 親コンポーネントへ通知
    
    // 次のティックで入力をクリア（Vuetifyの挙動を安定させるため）
    setTimeout(() => {
      selectedItem.value = null
      searchQuery.value = ''
      items.value = []
    }, 0)
  }
})
</script>