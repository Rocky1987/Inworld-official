<script setup lang="ts">
import { academyArticles, articlePath } from '~/data/articles'

// 首頁導讀：挑出數位轉型小學堂的前三篇，引導一般讀者進入入門文章
const featured = academyArticles.slice(0, 3).map((item) => ({
  ...item,
  points: item.sections.slice(0, 5).map((section) => section.title)
}))
</script>

<template>
  <section class="academy">
    <div class="container">
      <div class="academy__head" v-reveal>
        <div>
          <span class="academy__kicker">
            <span class="academy__kicker-line" aria-hidden="true"></span>
            數位轉型小學堂
          </span>
          <h2 class="academy__title">導入系統前，先讀這幾篇。</h2>
          <p class="academy__subtitle">不談技術名詞，用經營者的角度聊流程、成本和導入時會遇到的問題。</p>
        </div>
        <NuxtLink class="academy__all" to="/academy">
          看全部文章
          <svg viewBox="0 0 24 24" fill="none"><path d="M5 12H19M19 12L13 6M19 12L13 18" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/></svg>
        </NuxtLink>
      </div>

      <ul class="academy__grid">
        <li v-for="(item, index) in featured" :key="item.slug" v-reveal>
          <NuxtLink class="academy__card" :to="articlePath(item)">
            <span class="academy__no">{{ String(index + 1).padStart(2, '0') }}</span>
            <h3 class="academy__card-title">{{ item.title }}</h3>
            <p class="academy__card-excerpt">{{ item.excerpt }}</p>
            <div class="academy__points">
              <span class="academy__points-label">你會讀到</span>
              <ul>
                <li v-for="point in item.points" :key="point">{{ point }}</li>
              </ul>
            </div>
            <span class="academy__card-foot">
              <span>約 {{ item.readTime }} 分鐘</span>
              <span class="academy__card-read">
                閱讀全文
                <svg viewBox="0 0 24 24" fill="none"><path d="M5 12H19M19 12L13 6M19 12L13 18" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/></svg>
              </span>
            </span>
          </NuxtLink>
        </li>
      </ul>
    </div>
  </section>
</template>

<style scoped>
.academy {
  position: relative;
  display: flex;
  align-items: center;
  padding: clamp(40px, 6vw, 80px) 0;
}

.academy > .container {
  width: 100%;
}

.academy__head {
  display: flex;
  align-items: flex-end;
  justify-content: space-between;
  gap: 24px;
  margin-bottom: clamp(20px, 3vw, 36px);
}

.academy__kicker {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  font-family: var(--font-mono);
  font-size: 11.5px;
  letter-spacing: 0.2em;
  color: var(--gold);
  margin-bottom: 12px;
}

.academy__kicker-line {
  width: 28px;
  height: 2px;
  background: var(--gold);
}

.academy__title {
  font-family: var(--font-display);
  font-weight: 700;
  font-size: clamp(28px, 3.4vw, 38px);
  color: var(--ink);
  margin: 0 0 10px;
}

.academy__subtitle {
  font-size: 15px;
  line-height: 1.8;
  color: var(--ink-soft);
  margin: 0;
}

.academy__all {
  flex-shrink: 0;
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 10px 20px;
  border-radius: 999px;
  border: 1px solid var(--line);
  background: var(--panel);
  font-size: 14px;
  font-weight: 700;
  color: var(--blue-700);
  transition: border-color 0.2s ease, color 0.2s ease;
}

.academy__all svg {
  width: 16px;
  height: 16px;
}

.academy__all:hover {
  border-color: var(--blue-500);
  color: var(--blue-900);
}

.academy__grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
  list-style: none;
  margin: 0;
  padding: 0;
}

.academy__grid > li {
  display: flex;
}

.academy__card {
  display: flex;
  flex-direction: column;
  gap: 12px;
  width: 100%;
  padding: 24px 26px;
  border-radius: var(--radius-md);
  border: 1px solid var(--line-soft);
  background: var(--panel);
  box-shadow: 0 24px 48px -32px rgba(16, 29, 44, 0.35);
  color: inherit;
  transition: border-color 0.2s ease, transform 0.2s ease;
}

.academy__card:hover {
  border-color: var(--blue-300);
  transform: translateY(-3px);
}

.academy__no {
  font-family: var(--font-mono);
  font-size: 13px;
  font-weight: 600;
  letter-spacing: 0.1em;
  color: var(--gold);
}

.academy__card-title {
  font-family: var(--font-display);
  font-weight: 700;
  font-size: 18px;
  line-height: 1.5;
  color: var(--ink);
  margin: 0;
}

.academy__card-excerpt {
  display: -webkit-box;
  -webkit-box-orient: vertical;
  -webkit-line-clamp: 3;
  line-clamp: 3;
  overflow: hidden;
  font-size: 14px;
  line-height: 1.75;
  color: var(--ink-soft);
  margin: 0;
}

/* 「你會讀到」只在畫面夠高時顯示，避免小螢幕卡片過長 */
.academy__points {
  display: none;
}

.academy__points-label {
  display: block;
  font-size: 12.5px;
  font-weight: 700;
  letter-spacing: 0.08em;
  color: var(--ink-faint);
  margin-bottom: 8px;
}

.academy__points ul {
  list-style: none;
  margin: 0;
  padding: 0;
  display: grid;
  gap: 6px;
}

.academy__points li {
  position: relative;
  padding-left: 16px;
  font-size: 14px;
  line-height: 1.6;
  color: var(--ink);
}

.academy__points li::before {
  content: '';
  position: absolute;
  left: 2px;
  top: 0.65em;
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: var(--gold);
}

.academy__points li:nth-child(n + 4) {
  display: none;
}

@container (min-height: 900px) {
  .academy__points li:nth-child(n + 4) {
    display: block;
  }
}

@container (min-height: 620px) {
  .academy__points {
    display: block;
  }

  .academy__points-label {
    font-size: clamp(12.5px, 1.7cqh, 15px);
  }

  .academy__points li {
    font-size: clamp(14px, min(2.1cqh, 1.05cqw), 18px);
  }
}

.academy__card-foot {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  margin-top: auto;
  padding-top: 14px;
  border-top: 1px solid var(--line-soft);
  font-size: 13px;
  color: var(--ink-faint);
}

.academy__card-read {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  font-weight: 700;
  color: var(--blue-700);
}

.academy__card-read svg {
  width: 1.1em;
  height: 1.1em;
  transition: transform 0.2s ease;
}

.academy__card:hover .academy__card-read svg {
  transform: translateX(3px);
}

@media (max-width: 900px) {
  .academy__grid {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 600px) {
  .academy__head {
    flex-direction: column;
    align-items: flex-start;
  }
}

/* 桌機：依 .app-main 可視高度（cqh）與寬度（cqw）放大，讓區塊撐滿整個畫面 */
@media (min-width: 769px) {
  .academy {
    align-items: stretch;
    padding: clamp(24px, 6cqh, 80px) 0;
  }

  .academy > .container {
    display: flex;
    flex-direction: column;
    /* 大螢幕時放寬內容寬度，減少左右留白 */
    max-width: max(var(--container), min(84cqw, 1760px));
  }

  .academy__head {
    margin-bottom: clamp(16px, 3.4cqh, 44px);
  }

  .academy__kicker {
    font-size: clamp(11.5px, 1.6cqh, 15px);
    margin-bottom: clamp(10px, 1.6cqh, 18px);
  }

  .academy__title {
    font-size: clamp(28px, min(6.4cqh, 3.6cqw), 58px);
  }

  .academy__subtitle {
    font-size: clamp(15px, min(2.3cqh, 1.3cqw), 21px);
  }

  .academy__all {
    font-size: clamp(14px, 1.9cqh, 18px);
    padding: 0.7em 1.4em;
  }

  .academy__grid {
    flex: 1 1 auto;
    gap: clamp(14px, 2.6cqh, 32px);
  }

  .academy__card {
    gap: clamp(10px, 2.2cqh, 24px);
    padding: clamp(20px, 4.2cqh, 52px) clamp(22px, 2.4cqw, 48px);
  }

  .academy__no {
    font-size: clamp(13px, 2cqh, 18px);
  }

  .academy__card-title {
    font-size: clamp(17px, min(3.2cqh, 1.6cqw), 28px);
  }

  .academy__card-excerpt {
    font-size: clamp(14px, min(2.2cqh, 1.15cqw), 19px);
    -webkit-line-clamp: 4;
    line-clamp: 4;
  }

  .academy__card-foot {
    font-size: clamp(13px, 1.8cqh, 17px);
  }
}
</style>
