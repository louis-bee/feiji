<script setup lang="ts">
import { computed, ref } from "vue";
import {
  ArrowRight,
  PenLine,
  ChevronDown,
  ChevronUp,
} from "lucide-vue-next";
import { state, today, isUnread, unreadEntries } from "../store";
import { writeEntry } from "../ui";
import EntryCard from "./EntryCard.vue";

const RECENT_PAGE = 3;
const visibleRecent = ref(2);
const sortedRecent = computed(() =>
  [...state.entries].sort(
    (a, b) =>
      b.updatedAt.localeCompare(a.updatedAt) ||
      b.createdAt.localeCompare(a.createdAt),
  ),
);
const recent = computed(() => sortedRecent.value.slice(0, visibleRecent.value));
const totalRecent = computed(() => sortedRecent.value.length);
const hasMore = computed(() => visibleRecent.value < totalRecent.value);
const expanded = computed(() => visibleRecent.value > 2);
const recentHeading = ref<HTMLElement | null>(null);
function loadMore() {
  visibleRecent.value = Math.min(
    visibleRecent.value + RECENT_PAGE,
    totalRecent.value,
  );
}
function animateScrollTo(targetY: number) {
  const startY = window.scrollY;
  const diff = targetY - startY;
  if (Math.abs(diff) < 1) return;
  const duration = Math.min(520, Math.max(260, Math.abs(diff) * 0.45));
  const start = performance.now();
  const ease = (t: number) => 1 - Math.pow(1 - t, 3); // easeOutCubic，开头动、结尾缓停
  const step = (now: number) => {
    const t = Math.min(1, (now - start) / duration);
    window.scrollTo(0, startY + diff * ease(t));
    if (t < 1) requestAnimationFrame(step);
  };
  requestAnimationFrame(step);
}
function collapse() {
  const el = recentHeading.value;
  const targetY = el ? el.getBoundingClientRect().top + window.scrollY : null;
  // 先触发收起，让卡片播放滑出动画；同时平滑滚回标题顶部，
  // 两个动画并行，视觉上更连贯。
  visibleRecent.value = 2;
  if (targetY !== null) animateScrollTo(targetY);
}
// 未读按人分开计数，圆点颜色跟着是谁的记录走
const unreadByRole = computed(() =>
  state.profiles
    .map((profile) => ({
      id: profile.id,
      nickname: profile.nickname,
      count: unreadEntries.value.filter((e) => e.authorId === profile.id)
        .length,
    }))
    .filter((item) => item.count > 0),
);
const unreadLabel = computed(() =>
  unreadByRole.value
    .map((item) => `${item.nickname} ${item.count} 条未读`)
    .join("，"),
);
</script>

<template>
  <div>
    <div ref="recentHeading" class="section-heading">
      <div>
        <span class="eyebrow">RECENT PAGES</span>
        <h2 class="recent-heading">
          最近留下的几笔<span
            v-if="unreadByRole.length"
            class="unread-badges"
            role="status"
            :aria-label="unreadLabel"
          >
            <span
              v-for="item in unreadByRole"
              :key="item.id"
              :class="['unread-badge', item.id]"
              :title="`${item.nickname}新写或改动了 ${item.count} 条记录`"
              >{{ item.count }}</span
            >
          </span>
        </h2>
      </div>
      <RouterLink to="/calendar" class="text-button"
        >翻翻日历<ArrowRight :size="15"
      /></RouterLink>
    </div>
    <template v-if="recent.length">
      <TransitionGroup name="recent" tag="div" class="recent-stack">
        <EntryCard
          v-for="entry in recent"
          :key="entry.id"
          :entry="entry"
          :unread="isUnread(entry)"
          compact
        />
      </TransitionGroup>
      <div v-if="totalRecent > 2" class="recent-toggle">
        <button
          v-if="hasMore"
          type="button"
          class="text-button recent-toggle-btn"
          @click="loadMore"
        >
          再看几笔<ChevronDown :size="12" />
        </button>
        <button
          v-if="expanded"
          type="button"
          class="text-button recent-toggle-btn recent-toggle-collapse"
          @click="collapse"
        >
          收起<ChevronUp :size="12" />
        </button>
      </div>
    </template>
    <div v-else class="empty-paper">
      <span class="empty-icon"><PenLine :size="26" /></span>
      <h3>每段故事，都从第一笔开始。</h3>
      <p>今天一起做了什么？<br />一句话、一张照片，都值得留下。</p>
      <button type="button" class="text-button" @click="writeEntry(today)">
        写下第一条记录<ArrowRight :size="15" /></button
      ><span class="paper-lines" />
    </div>
  </div>
</template>

<style scoped>
.section-heading {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  margin: 0 0 19px;

  .eyebrow {
    font-size: 8px;
    letter-spacing: 0.18em;
    margin-bottom: 5px;
  }

  h2 {
    font-size: 19px;
  }

  > .text-button {
    font-size: 10px;
  }
}
/* 让未读圆点与 h2 文字视觉中心对齐 */
.recent-heading {
  display: flex;
  align-items: center;
}
.unread-badges {
  display: inline-flex;
  align-items: center;
}
.unread-badge {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-width: 18px;
  height: 18px;
  padding: 0 5px;
  margin-left: 6px;
  border-radius: 50%;
  background: var(--dot-her);
  color: var(--paper);
  opacity: 0.9;
  font-size: 11px;
  font-weight: 500;
  line-height: 1;

  /* 谁写的记录，就用谁的颜色：绿色是她，金色是他 */
  &.her {
    background: var(--dot-her);
  }

  &.him {
    background: var(--dot-him-soft);
    opacity: 1;
    color: #ffffff;
  }
}
.empty-paper {
  position: relative;
  border: 1px solid #e4e3d6;
  border-radius: 10px;
  background: #fffdf6;
  min-height: 262px;
  padding: 26px;
  overflow: hidden;

  h3 {
    font-size: 15px;
  }

  p {
    font-size: 12px;
    color: #65715f;
    line-height: 1.9;
    margin: 9px 0 10px;
  }
}
.empty-icon {
  display: inline-flex;
  width: 43px;
  height: 43px;
  align-items: center;
  justify-content: center;
  border: 1px dashed #c9cdb7;
  border-radius: 50%;
  color: #8a997c;
  margin-bottom: 13px;
}
.paper-lines {
  position: absolute;
  width: 115px;
  height: 100px;
  right: 26px;
  bottom: 32px;
  background: repeating-linear-gradient(
    0deg,
    transparent 0,
    transparent 18px,
    #dedfd138 18px,
    #dedfd138 19px
  );
  transform: rotate(-5deg);
  pointer-events: none;
}
.recent-stack {
  display: grid;
  gap: 5px;
}
/* 记录卡片动画：加载更多时从上方滑入展开，收起时向上滑出收回（沿列表方向）。
   过渡类加在子组件 EntryCard 的根元素上，用 :global 确保命中；
   transition 加 !important 覆盖 EntryCard compact 自带的 border/background 过渡。 */
:global(.recent-enter-active),
:global(.recent-leave-active) {
  transition:
    opacity 0.28s ease,
    transform 0.34s cubic-bezier(0.22, 0.75, 0.25, 1) !important;
  transform-origin: top center;
}
:global(.recent-enter-from),
:global(.recent-leave-to) {
  opacity: 0;
  transform: translateY(-20px) scaleY(0.94);
}
.recent-toggle {
  display: grid;
  grid-template-columns: minmax(0, 1fr) auto minmax(0, 1fr);
  align-items: center;
}
.recent-toggle-btn {
  grid-column: 2;
  justify-self: center;
  gap: 4px;
  font-size: 10px;
  color: #a4ac9a;
  min-height: 24px;
  padding: 2px 2px;
  text-decoration: none;
}
.recent-toggle-collapse {
  grid-column: 3;
  justify-self: start;
  margin-left: 12px;

  /* 只剩收起时，回到中间 */
  &:only-child {
    grid-column: 2;
    margin-left: 0;
  }
}
@media (hover: hover) {
  .recent-toggle-btn:hover {
    color: #7e8c76;
    text-decoration: none;
  }
}
@media (max-width: 540px) {
  .recent-toggle-btn {
    min-height: 32px;
    font-size: 11px;
  }
}
@media (min-width: 1500px) {
  .empty-paper {
    min-height: 280px;
  }
}
@media (max-width: 1000px) {
  .section-heading h2 {
    font-size: 17px;
  }
  .section-heading > .text-button {
    font-size: 9px;
  }
  .empty-paper {
    padding: 20px;
  }
}
@media (max-width: 540px) {
  .section-heading {
    margin-bottom: 15px;
  }
  .section-heading h2 {
    font-size: 19px;
  }
  .section-heading > .text-button {
    font-size: 11px;
  }
  .empty-paper {
    min-height: 235px;
    padding: 24px;
  }
  .empty-paper h3 {
    font-size: 15px;
  }
  .empty-paper p {
    font-size: 12px;
  }
  .section-heading > .small {
    font-size: 9px;
  }
}
</style>
