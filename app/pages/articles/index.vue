<script setup lang="ts">
import { techArticles } from '~/data/articles'

useSeo({
  title: '技術專欄｜尹渥資訊科技有限公司',
  description: '尹渥資訊科技技術專欄，分享全端開發、AI 整合、邊緣物聯網與地理資訊系統架構的產業快訊與實務筆記。',
  path: '/articles'
})
</script>

<template>
  <ArticleIndex
    kicker="ARTICLES ／ 技術專欄"
    title="技術專欄"
    subtitle="產業快訊、技術筆記與維運心得，濃縮成好讀的區塊，點進全文看完整內容。"
    :items="techArticles"
  />
</template>
