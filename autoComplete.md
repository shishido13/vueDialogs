#### 使用例
```
<template>
  <v-container>
    <NumericSearch @selected="addToGrid" />

    <v-divider class="my-6"></v-divider>

    <v-list v-if="selectedList.length">
      <v-list-item v-for="item in selectedList" :key="item.id">
        {{ item.name }} (ID: {{ item.id }})
      </v-list-item>
    </v-list>
  </v-container>
</template>

<script setup>
import { ref } from 'vue'
import NumericSearch from './NumericSearch.vue'

const selectedList = ref([])

const addToGrid = (item) => {
  selectedList.value.push(item)
}
</script>
```