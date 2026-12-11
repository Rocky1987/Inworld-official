<script setup lang="ts">
// 答案內容皆以官網既有說法為依據（聯絡頁、導入流程、服務項目、技術專欄），
// 修改前請確認與實際作業方式一致。
const faqs = [
  {
    q: '諮詢要收費嗎？費用怎麼算？',
    a: '初次諮詢免費。我們會先了解你的需求和現況，再依預估工時提出報價與時程，你確認後才開始進行。'
  },
  {
    q: '從開始到上線要多久？',
    a: '依系統規模而定，評估後會附上預估時程。開發期間每兩週交付一次可以實際操作的版本，進度隨時看得到，不會等到最後才發現不對。'
  },
  {
    q: '公司規模不大，也適合做系統嗎？',
    a: '適合。不必一次做很大，可以先從最常用、最花時間的一張表單或一個流程開始，花費和風險都比較小，用順了再逐步擴充。'
  },
  {
    q: '可以先看到畫面再決定嗎？',
    a: '可以。正式開發前，我們會先做可點擊的雛型，讓你實際操作畫面和流程，確認沒問題才進入開發。'
  },
  {
    q: '舊系統裡的資料可以搬過來嗎？',
    a: '可以。我們會先盤點既有的資料和系統，規劃搬移方式，把舊資料完整轉進新系統，不必重新輸入。'
  },
  {
    q: '系統上線後，誰負責維護？',
    a: '上線時會完成教育訓練和文件交接，之後也提供長期維運：出問題有人處理，要加功能有人評估。'
  },
  {
    q: '公司的資料安全嗎？',
    a: '系統會依職務設定權限，每個人只看得到該看的資料。導入 AI 功能時，公司資料不會拿去訓練外部模型；你提供給我們的資料也不會交給第三方。'
  }
]
</script>

<template>
  <section class="faq">
    <div class="container faq__grid">
      <div class="faq__main">
        <div class="faq__head" v-reveal>
          <span class="faq__kicker">
            <span class="faq__kicker-line" aria-hidden="true"></span>
            SECTION 05 ／ 常見問題
          </span>
          <h2 class="faq__title">常見問題</h2>
        </div>

        <div class="faq__list" v-reveal>
          <details v-for="item in faqs" :key="item.q" class="faq__item" name="faq">
            <summary class="faq__q">
              <span>{{ item.q }}</span>
              <span class="faq__icon" aria-hidden="true"></span>
            </summary>
            <p class="faq__a">{{ item.a }}</p>
          </details>
        </div>
      </div>

      <aside class="faq__cta" v-reveal>
        <span class="faq__cta-kicker">CONTACT</span>
        <h2 class="faq__cta-title">想改善哪一項作業？<br />先聊聊看。</h2>
        <p class="faq__cta-desc">
          告訴我們現在怎麼做、哪裡最花時間，我們會評估可行的做法、大致費用與時程。
        </p>
        <ul class="faq__cta-points">
          <li>諮詢免費，依工時報價</li>
          <li>1–2 個工作日內回覆</li>
          <li>先看雛型，確認再開發</li>
        </ul>
        <div class="faq__cta-actions">
          <a class="btn btn--gold" href="/contact">
            填寫諮詢表單
            <svg viewBox="0 0 24 24" fill="none"><path d="M5 12H19M19 12L13 6M19 12L13 18" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/></svg>
          </a>
          <a class="btn btn--line faq__cta-line" href="/line">LINE 洽詢</a>
        </div>
      </aside>
    </div>
  </section>
</template>

<style scoped>
.faq {
  position: relative;
  display: flex;
  align-items: center;
  padding: clamp(32px, 4.5vw, 64px) 0;
}

.faq > .container {
  width: 100%;
}

.faq__grid {
  display: grid;
  grid-template-columns: minmax(0, 1.4fr) minmax(0, 1fr);
  gap: clamp(32px, 5vw, 72px);
  align-items: start;
}

.faq__head {
  margin-bottom: clamp(20px, 3vw, 32px);
}

.faq__kicker {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  font-family: var(--font-mono);
  font-size: 11.5px;
  letter-spacing: 0.2em;
  color: var(--gold);
  text-transform: uppercase;
  margin-bottom: 16px;
}

.faq__kicker-line {
  width: 28px;
  height: 2px;
  background: var(--gold);
}

.faq__title {
  font-family: var(--font-display);
  font-weight: 700;
  font-size: clamp(28px, 3.4vw, 38px);
  color: var(--ink);
  margin: 0;
}

.faq__list {
  border-top: 1px solid var(--line);
}

.faq__item {
  border-bottom: 1px solid var(--line);
}

.faq__q {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  padding: 15px 4px;
  font-family: var(--font-display);
  font-weight: 700;
  font-size: 16.5px;
  color: var(--ink);
  cursor: pointer;
  list-style: none;
  transition: color 0.2s ease;
}

.faq__q::-webkit-details-marker {
  display: none;
}

.faq__q:hover {
  color: var(--blue-700);
}

.faq__q:focus-visible {
  outline: 2px solid var(--blue-500);
  outline-offset: 2px;
  border-radius: 4px;
}

.faq__icon {
  position: relative;
  flex: 0 0 auto;
  width: 22px;
  height: 22px;
  border-radius: 50%;
  border: 1px solid var(--line);
  transition: transform 0.25s ease, background 0.2s ease, border-color 0.2s ease;
}

.faq__icon::before,
.faq__icon::after {
  content: "";
  position: absolute;
  top: 50%;
  left: 50%;
  width: 9px;
  height: 1.6px;
  background: var(--blue-700);
  transform: translate(-50%, -50%);
}

.faq__icon::after {
  transform: translate(-50%, -50%) rotate(90deg);
}

.faq__item[open] .faq__icon {
  transform: rotate(45deg);
  background: var(--gold);
  border-color: var(--gold);
}

.faq__item[open] .faq__icon::before,
.faq__item[open] .faq__icon::after {
  background: #ffffff;
}

.faq__item[open] .faq__q {
  color: var(--blue-700);
}

.faq__a {
  margin: 0;
  padding: 0 44px 18px 4px;
  font-size: 14.5px;
  line-height: 1.8;
  color: var(--ink-soft);
}

/* ── 右側收尾諮詢卡 ── */

.faq__cta {
  padding: clamp(24px, 3vw, 36px);
  border-radius: var(--radius-lg);
  background: var(--blue-900);
  color: #eaf1f7;
  box-shadow: 0 32px 64px -40px rgba(14, 36, 56, 0.8);
}

.faq__cta-kicker {
  display: block;
  font-family: var(--font-mono);
  font-size: 11.5px;
  letter-spacing: 0.2em;
  color: var(--gold-soft);
  margin-bottom: 14px;
}

.faq__cta-title {
  font-family: var(--font-display);
  font-weight: 700;
  font-size: clamp(24px, 2.6vw, 32px);
  line-height: 1.4;
  color: #ffffff;
  margin: 0 0 14px;
}

.faq__cta-desc {
  font-size: 15px;
  line-height: 1.8;
  color: var(--blue-100);
  margin: 0 0 20px;
}

.faq__cta-points {
  list-style: none;
  margin: 0 0 24px;
  padding: 0;
  display: grid;
  gap: 8px;
}

.faq__cta-points li {
  position: relative;
  padding-left: 22px;
  font-size: 14px;
  color: #eaf1f7;
}

.faq__cta-points li::before {
  content: "";
  position: absolute;
  left: 2px;
  top: 0.45em;
  width: 9px;
  height: 5px;
  border-left: 2px solid var(--gold-soft);
  border-bottom: 2px solid var(--gold-soft);
  transform: rotate(-45deg);
}

.faq__cta-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
}

.faq__cta-line:hover {
  color: #ffffff;
}

@media (max-width: 900px) {
  .faq__grid {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 560px) {
  .faq__q {
    font-size: 15.5px;
  }

  .faq__a {
    padding-right: 4px;
  }

  .faq__cta-actions .btn {
    flex: 1 1 100%;
    justify-content: center;
  }
}

/* 桌機：依 .app-main 可視高度（cqh）與寬度（cqw）放大，讓區塊撐滿整個畫面 */
@media (min-width: 769px) {
  .faq {
    padding: clamp(16px, 5cqh, 72px) 0;
  }

  .faq > .container {
    /* 大螢幕時放寬內容寬度，減少左右留白 */
    max-width: max(var(--container), min(84cqw, 1760px));
  }

  .faq__head {
    margin-bottom: clamp(12px, 3cqh, 40px);
  }

  .faq__kicker {
    font-size: clamp(11.5px, 1.6cqh, 15px);
    margin-bottom: clamp(10px, 1.6cqh, 18px);
  }

  .faq__title {
    font-size: clamp(28px, min(6cqh, 3.6cqw), 58px);
  }

  .faq__q {
    padding: clamp(9px, 1.9cqh, 24px) 4px;
    font-size: clamp(16px, min(2.7cqh, 1.4cqw), 24px);
  }

  .faq__icon {
    width: 1.3em;
    height: 1.3em;
  }

  .faq__icon::before,
  .faq__icon::after {
    width: 0.5em;
  }

  .faq__a {
    padding-right: 2.6em;
    padding-bottom: clamp(12px, 2cqh, 24px);
    font-size: clamp(14.5px, min(2.3cqh, 1.2cqw), 20px);
  }

  .faq__cta {
    padding: clamp(24px, 5cqh, 60px) clamp(24px, 2.6cqw, 56px);
  }

  .faq__cta-kicker {
    font-size: clamp(11.5px, 1.6cqh, 15px);
    margin-bottom: clamp(10px, 2cqh, 22px);
  }

  .faq__cta-title {
    font-size: clamp(24px, min(4.8cqh, 2.4cqw), 44px);
    margin-bottom: clamp(10px, 2cqh, 22px);
  }

  .faq__cta-desc {
    font-size: clamp(15px, min(2.3cqh, 1.2cqw), 20px);
    margin-bottom: clamp(14px, 3cqh, 32px);
  }

  .faq__cta-points {
    gap: clamp(8px, 1.4cqh, 16px);
    margin-bottom: clamp(18px, 4cqh, 40px);
  }

  .faq__cta-points li {
    font-size: clamp(14px, min(2.1cqh, 1.1cqw), 19px);
  }

  .faq__cta-actions .btn {
    font-size: clamp(14.5px, 2cqh, 18px);
    padding: 0.85em 1.6em;
  }
}
</style>
