<script setup lang="ts">
import { academyArticles } from '~/data/articles'

useSeo({
  title: '數位轉型小學堂｜尹渥資訊科技有限公司',
  description: '寫給經營者與承辦人的數位轉型入門文章：不談技術名詞，只談流程改善、導入規劃、成本評估與團隊溝通。',
  path: '/academy'
})
</script>

<template>
  <ArticleIndex
    kicker="ACADEMY ／ 數位轉型小學堂"
    title="數位轉型小學堂"
    subtitle="寫給經營者與承辦人的入門文章。不談技術名詞，只談流程、成本，以及導入系統時會遇到的問題。"
    :items="academyArticles"
  />
</template>
