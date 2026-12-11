<script setup lang="ts">
// 以經營者與承辦人熟悉的日常情境開場，每張卡片導向對應的應用實例。
const pains = [
  {
    problem: '現場拍的照片散在每個人的手機裡，要做報告得一張張翻、一張張傳。',
    solution: '現場用手機直接拍照上傳，自動標好地點與階段，辦公室勾選就能排進報表。',
    href: '/cases/site-inspection'
  },
  {
    problem: '同一筆工程名稱和日期，要在好幾份表單裡重複填，填錯一次文件就對不起來。',
    solution: '基本資料只填一次，匯出各份文件時自動帶入，格式固定不跑版。',
    href: '/cases/site-inspection'
  },
  {
    problem: '圖面和文件有好幾個版本，不確定手上這份是不是最新的。',
    solution: '圖資集中在線上，誰改了什麼都有紀錄，每個人看到的都是同一份。',
    href: '/cases/gis'
  },
  {
    problem: '工程進度要打電話問、等回報，主管看到的永遠是落後的資訊。',
    solution: '現場線上填報，進度自動彙整，落後時系統先提醒。',
    href: '/cases/engineering'
  }
]
</script>

<template>
  <section class="pain">
    <div class="container">
      <div class="pain__head" v-reveal>
        <span class="pain__kicker">
          <span class="pain__kicker-line" aria-hidden="true"></span>
          你可能遇過的情況
        </span>
        <h2 class="pain__title">這些麻煩，其實可以交給系統。</h2>
      </div>

      <ul class="pain__grid">
        <li v-for="item in pains" :key="item.problem" class="pain__card" v-reveal>
          <p class="pain__problem">{{ item.problem }}</p>
          <p class="pain__solution">
            <span class="pain__tag">改成這樣</span>
            {{ item.solution }}
          </p>
          <NuxtLink class="pain__link" :to="item.href">
            看實際做法
            <svg viewBox="0 0 24 24" fill="none"><path d="M5 12H19M19 12L13 6M19 12L13 18" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/></svg>
          </NuxtLink>
        </li>
      </ul>
    </div>
  </section>
</template>

<style scoped>
.pain {
  position: relative;
  display: flex;
  align-items: center;
  padding: clamp(24px, 3.5vw, 48px) 0;
}

.pain > .container {
  width: 100%;
}

.pain__head {
  margin-bottom: clamp(16px, 2.2vw, 24px);
}

.pain__kicker {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  font-family: var(--font-mono);
  font-size: 11.5px;
  letter-spacing: 0.2em;
  color: var(--gold);
  margin-bottom: 10px;
}

.pain__kicker-line {
  width: 28px;
  height: 2px;
  background: var(--gold);
}

.pain__title {
  font-family: var(--font-display);
  font-weight: 700;
  font-size: clamp(28px, 3.4vw, 38px);
  color: var(--ink);
  margin: 0;
}

.pain__grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 14px;
  list-style: none;
  margin: 0;
  padding: 0;
}

.pain__card {
  display: flex;
  flex-direction: column;
  gap: 10px;
  background: var(--panel);
  border-radius: var(--radius-md);
  padding: 18px 24px;
  box-shadow: 0 24px 48px -32px rgba(16, 29, 44, 0.35);
}

.pain__problem {
  margin: 0;
  font-family: var(--font-display);
  font-weight: 700;
  font-size: 16px;
  line-height: 1.55;
  color: var(--ink);
}

.pain__solution {
  margin: 0;
  font-size: 14px;
  line-height: 1.7;
  color: var(--ink-soft);
}

.pain__tag {
  display: inline-block;
  margin-right: 8px;
  padding: 1px 10px;
  border-radius: 999px;
  background: var(--gold);
  color: #ffffff;
  font-size: 12px;
  font-weight: 700;
  letter-spacing: 0.04em;
}

.pain__link {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  margin-top: auto;
  font-size: 13.5px;
  font-weight: 600;
  color: var(--blue-700);
}

.pain__link svg {
  width: 15px;
  height: 15px;
}

.pain__link:hover {
  color: var(--blue-900);
}

@media (max-width: 760px) {
  .pain__grid {
    grid-template-columns: 1fr;
  }
}

/* 桌機：依 .app-main 可視高度（cqh）與寬度（cqw）放大，讓區塊撐滿整個畫面 */
@media (min-width: 769px) {
  .pain {
    align-items: stretch;
    padding: clamp(16px, 5cqh, 72px) 0;
  }

  .pain > .container {
    display: flex;
    flex-direction: column;
    /* 大螢幕時放寬內容寬度，減少左右留白 */
    max-width: max(var(--container), min(84cqw, 1760px));
  }

  .pain__head {
    margin-bottom: clamp(12px, 3cqh, 44px);
  }

  .pain__kicker {
    font-size: clamp(11.5px, 1.6cqh, 15px);
    margin-bottom: clamp(10px, 1.6cqh, 18px);
  }

  .pain__title {
    font-size: clamp(28px, min(6cqh, 3.6cqw), 58px);
  }

  .pain__grid {
    flex: 1 1 auto;
    grid-auto-rows: 1fr;
    gap: clamp(12px, 2.4cqh, 32px);
  }

  .pain__card {
    gap: clamp(8px, 2cqh, 24px);
    padding: clamp(16px, 4cqh, 52px) clamp(24px, 2.8cqw, 56px);
  }

  .pain__problem {
    font-size: clamp(16px, min(3.2cqh, 1.75cqw), 30px);
  }

  .pain__solution {
    font-size: clamp(14px, min(2.3cqh, 1.3cqw), 21px);
  }

  .pain__tag {
    font-size: clamp(12px, 1.7cqh, 15px);
    padding: 0.15em 0.9em;
  }

  .pain__link {
    font-size: clamp(13.5px, 1.9cqh, 18px);
  }

  .pain__link svg {
    width: 1.1em;
    height: 1.1em;
  }
}
</style>
