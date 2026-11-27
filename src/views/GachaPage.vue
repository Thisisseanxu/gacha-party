<template>
  <div class="gacha-bg-fill" :style="bgFillStyle">
    <!-- 返回主页按钮：屏幕左上角，不随画布缩放，点击退出全屏并返回主页 -->
    <button
      v-if="!showGachaResultOverlay"
      class="back-to-home-btn"
      @click="HandleFloatingButton"
      title="返回主页"
    >
      <BackOne v-if="isFullscreen" theme="outline" :size="26" fill="var(--color-text-primary)" />
      <FullScreenOne v-else theme="outline" :size="26" fill="var(--color-text-primary)" />
    </button>

    <div
      ref="landscapeRootRef"
      class="gacha-landscape-root"
      :style="canvasStyle"
      :class="{ 'overlay-active': showGachaResultOverlay }"
    >
      <!-- 左侧卡池列表 -->
      <aside ref="poolPanelRef" class="pool-panel" v-show="!showGachaResultOverlay">
        <nav class="pool-list">
          <div
            ref="availablePoolsTransitionRef"
            class="available-pools-transition"
            :class="{ 'is-collapsed': showEndedPools }"
          >
            <div class="available-pools-inner">
              <div
                v-for="[id, pool] in availablePools"
                :key="id"
                class="pool-item radius-8"
                :class="{ active: route.params.poolId === id }"
                @click="navigateToPool(id)"
              >
                <img
                  v-if="pool.imageUrl"
                  :src="pool.imageUrl"
                  :alt="pool.name"
                  class="pool-item-image"
                />
                <span v-else class="pool-item-name">{{ pool.name }}</span>
                <span
                  v-if="pool.tag_type && pool.tag_name"
                  class="pool-item-tag"
                  :style="{
                    backgroundImage: `url('/images/cardpools/tag_bg/${pool.tag_type}.webp')`,
                  }"
                >
                  <span
                    class="pool-item-tag-text"
                    :class="{ 'pool-item-tag-text--small': pool.tag_name.length === 3 }"
                  >
                    {{ pool.tag_name }}
                  </span>
                </span>
              </div>
            </div>
          </div>

          <!-- 已结束卡池 -->
          <div
            v-if="endedPools.length > 0"
            class="ended-pools-section"
            :class="{ 'is-expanded': showEndedPools }"
          >
            <button type="button" class="ended-pools-header" @click="toggleEndedPools">
              <span class="ended-pools-title">已结束卡池</span>
              <span class="ended-pools-icon" :class="{ 'is-open': showEndedPools }">▼</span>
            </button>
            <div
              ref="endedPoolsListRef"
              class="ended-pools-list"
              :class="{ 'is-open': showEndedPools }"
            >
              <div class="ended-pools-list-inner">
                <div
                  v-for="[id, pool] in endedPools"
                  :key="id"
                  class="pool-item radius-8"
                  :class="{ active: route.params.poolId === id }"
                  @click="navigateToPool(id)"
                >
                  <img
                    v-if="pool.imageUrl"
                    :src="pool.imageUrl"
                    :alt="pool.name"
                    class="pool-item-image"
                  />
                  <span v-else class="pool-item-name">{{ pool.name }}</span>
                  <span
                    v-if="pool.tag_type && pool.tag_name"
                    class="pool-item-tag"
                    :style="{
                      backgroundImage: `url('/images/cardpools/tag_bg/${pool.tag_type}.webp')`,
                    }"
                  >
                    <span
                      class="pool-item-tag-text"
                      :class="{ 'pool-item-tag-text--small': pool.tag_name.length === 3 }"
                    >
                      {{ pool.tag_name }}
                    </span>
                  </span>
                </div>
              </div>
            </div>
          </div>

          <div
            class="pool-item pool-item--custom radius-8"
            :class="{ active: route.params.poolId === 'custom' }"
            @click="navigateToCustomPool"
          >
            <span class="custom-pool-icon">＋</span>
            <span class="custom-pool-label">自定义卡池</span>
          </div>
        </nav>
      </aside>

      <!-- 右侧主内容区 -->
      <main class="main-panel" v-if="currentPool" v-show="!showGachaResultOverlay">
        <!-- 左侧内容列 -->
        <div class="content-col">
          <!-- 顶部栏：卡池名 -->
          <div class="top-bar">
            <div class="top-bar__title">
              <div class="title-row">
                <h1 class="pool-name">{{ currentPool.name }}</h1>
                <button class="pool-info-btn" @click="showProbabilityPopup = true" title="概率公示">
                  <Info theme="outline" :size="18" fill="var(--color-text-secondary)" />
                </button>
                <button
                  type="button"
                  class="pool-info-btn"
                  :title="soundEnabled ? '关闭抽卡音效' : '开启抽卡音效'"
                  :aria-label="soundEnabled ? '关闭抽卡音效' : '开启抽卡音效'"
                  @click="soundEnabled = !soundEnabled"
                >
                  <VolumeNotice
                    v-if="soundEnabled"
                    theme="outline"
                    :size="18"
                    fill="var(--color-text-secondary)"
                  />
                  <VolumeMute
                    v-else
                    theme="outline"
                    :size="18"
                    fill="var(--color-text-secondary)"
                  />
                </button>
                <div class="pull-count-control" :class="{ 'is-insufficient': pullCountWarning }">
                  <img
                    :src="currentPool?.niudanUrl || '/images/niudan/8002.webp'"
                    :alt="`${currentPool?.name || '当前卡池'}扭蛋`"
                    class="pull-count-image"
                  />
                  <span class="pull-count-value">
                    <span class="pull-count-number" :class="{ 'is-error': pullCountWarning }">
                      {{ remainingPulls }}
                    </span>
                  </span>
                  <button
                    type="button"
                    class="pull-count-add"
                    title="增加100抽"
                    aria-label="增加100抽"
                    @click="addPulls"
                  >
                    ＋
                  </button>
                </div>
                <button
                  v-if="isCustomPool"
                  @click="shareCustomPool"
                  class="gacha-button btn-confirm"
                >
                  分享卡池
                </button>
                <button v-if="isCustomPool" @click="goBackToEdit" class="gacha-button btn-primary">
                  重新编辑
                </button>
              </div>
              <button
                v-if="poolSsrCards.length > 0"
                @click="showSsrPopup = true"
                class="button btn-secondary"
                style="font-size: 1.25rem"
              >
                卡池SSR一览 ({{ poolSsrCards.length }})
              </button>
            </div>
          </div>

          <!-- 选择区：主题或 UP 组、UP 角色、心愿自选 -->
          <div class="selection-area">
            <div v-if="isSelectableUpGroupPool" class="up-group-in-controls">
              <span class="selection-label-sm">{{
                isGroupedWishPool ? '选择主题' : '选择UP组'
              }}</span>
              <div class="up-group-scroll">
                <button
                  v-for="group in selectableUpGroups"
                  :key="group.id"
                  type="button"
                  class="up-group-item"
                  :class="{
                    'up-group-item--theme': isGroupedWishPool,
                    selected: group.id === selectedUpGroup?.id,
                  }"
                  :aria-pressed="group.id === selectedUpGroup?.id"
                  @click="setSelectedUpGroup(group)"
                >
                  <img
                    v-if="group.image_url"
                    :src="group.image_url"
                    :alt="group.name"
                    class="up-group-image"
                  />
                  <span v-else class="up-group-name">{{ group.name }}</span>
                </button>
              </div>
            </div>
            <div v-if="isSelectableUpPool" class="up-select-group">
              <span class="selection-label">{{
                upCardDetails.length > 1 ? '选择UP角色：' : '当前UP：'
              }}</span>
              <div class="selection-scroll">
                <button
                  v-for="card in upCardDetails"
                  :key="card.id"
                  type="button"
                  :class="[
                    'up-card-option',
                    `rarity-border-${card.rarity.toLowerCase()}`,
                    { selected: selectedUpCard === card.id },
                  ]"
                  :aria-pressed="selectedUpCard === card.id"
                  @click="selectUpCard(card.id)"
                >
                  <img :src="card.imageUrl" :alt="card.name" class="up-card-image" />
                  <span
                    v-if="isGroupedWishPool && selectedUpCard === card.id"
                    class="theme-up-badge"
                    >UP</span
                  >
                  <span class="up-card-name">{{ card.name }}</span>
                </button>
              </div>
            </div>

            <div v-else-if="isWishPool" class="wish-select-group">
              <span class="selection-label"
                >心愿角色 ({{ selectedWishCards.length }}/{{ maxWishSelection }})：</span
              >
              <div class="selection-scroll">
                <div
                  v-for="card in selectableWishCards"
                  :key="card.id"
                  class="wish-card-option"
                  :class="{
                    selected: selectedWishCards.includes(card.id),
                    'current-up': isWishUpPool && selectedUpCard === card.id,
                  }"
                  @click="toggleWishCard(card.id)"
                >
                  <div class="image-wrapper">
                    <img :src="card.imageUrl" :alt="card.name" class="wish-card-image" />
                    <div v-if="selectedWishCards.includes(card.id)" class="wish-badge">
                      {{ selectedWishCards.indexOf(card.id) + 1 }}
                    </div>
                    <div v-else class="wish-mask"></div>
                  </div>
                  <span class="wish-card-name">{{ card.name }}</span>
                </div>
              </div>
              <div v-if="isWishUpPool && selectedWishCardDetails.length > 0" class="wish-up-panel">
                <span class="selection-label-sm">当前UP：</span>
                <div class="wish-up-options">
                  <button
                    v-for="card in selectedWishCardDetails"
                    :key="card.id"
                    class="wish-up-option"
                    :class="{ selected: selectedUpCard === card.id }"
                    @click="selectUpCard(card.id)"
                  >
                    {{ card.name }}
                  </button>
                </div>
              </div>
            </div>
          </div>

          <!-- 底部操作栏（无分隔线，靠右对齐） -->
          <div class="controls-bar">
            <div class="controls-right-block">
              <!-- 保底计数 + 抽卡按钮 -->
              <div class="controls-pull-row">
                <!-- 共享保底开关（最左侧） -->
                <div v-if="!isGroupedWishPool" class="shared-pity-control">
                  <SwitchComponent v-model="sharedPity" label="共享保底" />
                </div>
                <div class="pity-counter" v-if="pityDisplayText">
                  <span class="pity-number">{{ pityRemaining }}</span>
                  <span class="pity-label">{{ pityDisplayText }}</span>
                </div>
                <div class="pull-buttons" v-if="canPullCurrentPool">
                  <button @click="checkAndPull(1)" class="gacha-button single-pull">单抽</button>
                  <button @click="checkAndPull(10)" class="gacha-button ten-pull">十抽</button>
                </div>
                <div v-else class="wish-incomplete-warning">{{ wishPullWarning }}</div>
              </div>
            </div>
          </div>
        </div>

        <!-- 右侧历史记录悬浮列 -->
        <div class="history-float">
          <!-- 稀有度统计 -->
          <div class="rarity-counts" v-if="gachaHistory.length > 0">
            <span v-if="rarityCounts[SP]" class="rarity-count-item text-rarity-sp"
              >限定×{{ rarityCounts[SP] }}</span
            >
            <span v-if="rarityCounts[SSR]" class="rarity-count-item text-rarity-ssr"
              >SSR×{{ rarityCounts[SSR] }}</span
            >
            <span v-if="rarityCounts[SR]" class="rarity-count-item text-rarity-sr"
              >SR×{{ rarityCounts[SR] }}</span
            >
            <span v-if="rarityCounts[R]" class="rarity-count-item text-rarity-r"
              >R×{{ rarityCounts[R] }}</span
            >
          </div>
          <!-- 历史记录列表（竖排，10条/页） -->
          <div class="history-list">
            <p v-if="gachaHistory.length === 0" class="history-empty">暂无记录</p>
            <div
              v-for="(card, index) in paginatedHistory"
              :key="card.id + '_' + index"
              :class="['history-item', `text-rarity-${card.rarity.toLowerCase()}`]"
            >
              {{ card.name }}
            </div>
          </div>
          <!-- 翻页按钮 -->
          <div class="history-pagination" v-if="totalHistoryPages > 1">
            <button class="hist-page-btn" @click="prevHistoryPage" :disabled="historyPage === 1">
              上一页
            </button>
            <span class="hist-page-info">{{ historyPage }}/{{ totalHistoryPages }}</span>
            <button
              class="hist-page-btn"
              @click="nextHistoryPage"
              :disabled="historyPage === totalHistoryPages"
            >
              下一页
            </button>
          </div>
        </div>
      </main>

      <p v-else class="loading-text">卡池加载中或不存在...</p>

      <!-- 结果层位于固定画布内，跟随伪横屏旋转和缩放。 -->
      <div v-if="showGachaResultOverlay" class="gacha-result-overlay">
        <div class="overlay-content">
          <h2 class="overlay-title">恭喜获得</h2>
          <div class="pulled-cards-container" ref="cardsContainerRef">
            <div
              class="pulled-cards-grid"
              :class="{
                'grid-single-pull': lastPullCount === 1,
                'grid-ten-pull': lastPullCount === 10,
              }"
            >
              <div
                v-for="(card, index) in displayedCards"
                :key="resultAnimationKey + '_' + index"
                :class="[
                  'card-item',
                  resultAnimationClass(index),
                  `rarity-bg-${card.rarity.toLowerCase()}`,
                ]"
              >
                <div
                  :class="[
                    'card-image-wrapper',
                    `rarity-border-${card.rarity.toLowerCase()}`,
                    { 'highlight-rarity': isHighlightRarity(card.rarity) },
                  ]"
                >
                  <img
                    :src="card.imageUrl || '/images/characters/1101.webp'"
                    :alt="`${card.name}的立绘图`"
                    class="card-image"
                  />
                </div>
                <p class="card-name">{{ card.name }}</p>
              </div>
            </div>
          </div>
          <div class="result-actions">
            <button
              @click="checkAndPull(lastPullCount)"
              class="confirm-button single-pull"
              :disabled="isAnimating"
            >
              {{ isAnimating ? '...' : `再来${lastPullCount}抽` }}
            </button>
            <button
              @click="confirmGachaResult"
              class="confirm-button ten-pull"
              :disabled="isAnimating"
            >
              {{ isAnimating ? '...' : '确定' }}
            </button>
          </div>
        </div>
      </div>

      <!-- 分享弹窗 -->
      <PopUp :display="showSharePopUp" title="分享你的卡池" @close="closeSharePopUp">
        <p class="share-modal-text-info">长按二维码保存或点击下方链接复制分享</p>
        <div class="qr-code-container">
          <img
            v-if="qrCodeDataUrl"
            :src="qrCodeDataUrl"
            alt="卡池分享二维码"
            class="share-modal-qr-code"
          />
          <p v-else>二维码生成中...</p>
        </div>
        <textarea
          readonly
          class="share-modal-textarea"
          @click="copyShareText"
          v-model="shareText"
        ></textarea>
        <p v-if="copyStatusMessage" class="copy-status-message">{{ copyStatusMessage }}</p>
      </PopUp>

      <!-- 卡池类型不一致警告 -->
      <PopUp :display="showPoolTypeMismatch" title="切换不同类型卡池" @close="cancelPoolSwitch">
        <p class="pool-type-warning-text">
          正在从「{{ currentPool?.type }}」切换到「{{ pendingPoolType }}」，<br />
          两者类型不同，继续切换将会<strong>重置所有保底信息</strong>。
        </p>
        <div class="button-group">
          <button @click="confirmPoolSwitch" class="button btn-confirm">继续切换</button>
          <button @click="cancelPoolSwitch" class="button btn-secondary">稍后再说</button>
        </div>
      </PopUp>

      <!-- SSR详情弹窗 -->
      <PopUp :display="showSsrPopup" title="卡池SSR一览" @close="showSsrPopup = false">
        <div class="ssr-popup-grid">
          <div v-for="card in poolSsrCards" :key="card.id" class="ssr-list-item">
            <img :src="card.imageUrl" :alt="card.name" class="ssr-list-card-image" />
            <span v-if="upSsrIds.has(card.id)" class="up-marker">UP</span>
            <p class="ssr-list-card-name">{{ card.name }}</p>
          </div>
        </div>
      </PopUp>

      <!-- 概率公示弹窗 -->
      <PopUp :display="showProbabilityPopup" title="概率公示" @close="showProbabilityPopup = false">
        <div class="probability-popup-content">
          <p>本模拟器使用1.25%的基础概率来拟合游戏内的2%的综合概率</p>
          <p v-if="isGroupedWishPool">
            获得 SP 时，当前主题内的角色等概率抽取。抽到其他 SP 后，下次获得的 SP 必为当前 UP
            角色。切换主题或 UP 角色会保留保底进度。
          </p>
          <template v-else>
            <p>
              <strong>常驻卡池：</strong
              >抽到SSR的概率为8%，SR为20%。连续59次未出UP组SSR，第60抽必为UP组中的SSR角色。获取SSR时，有50%概率为UP组中的SSR角色，若"歪"，则下次抽到SSR必为UP组中的SSR角色。
            </p>
            <p>
              <strong>限定卡池：</strong
              >抽到限定的综合概率为2%，40抽未出则之后的每抽概率额外提升2%。SSR为6%，SR为20%。60抽必出限定角色。获取限定角色时，有50%概率为UP的限定角色，若"歪"，则下次抽到限定必为UP限定角色。
            </p>
          </template>
          <p class="probability-footer">
            本项目完全开源，欢迎前往<a
              href="https://github.com/Thisisseanxu/gacha-party"
              target="_blank"
              >Github</a
            >参与开发，或加入Q群 1049576192 交流。
          </p>
        </div>
      </PopUp>
    </div>
  </div>
  <!-- /.gacha-bg-fill -->

  <!-- 全屏提示：Teleport 到 body，确保竖屏时不随画布旋转 -->
  <Teleport to="body">
    <div
      v-if="showOrientationPrompt"
      class="gacha-orient-overlay"
      @click.self="showOrientationPrompt = false"
      :style="{ backgroundColor: 'var(--color-background-overlay)' }"
    >
      <div
        class="gacha-orient-box"
        :style="{
          backgroundColor: 'var(--color-background-content)',
          border: '1px solid var(--color-border-primary)',
          color: 'var(--color-text-primary)',
        }"
      >
        <p style="font-size: 1rem; margin: 0; line-height: 1.5">
          建议进入全屏横屏模式以获得最佳体验
        </p>
        <div class="button-group">
          <button @click="enterFullscreen" class="button btn-confirm">进入全屏</button>
          <button @click="showOrientationPrompt = false" class="button btn-secondary">
            稍后再说
          </button>
        </div>
      </div>
    </div>
  </Teleport>
</template>

<script setup>
import { ref, computed, watch, nextTick, onMounted, onUnmounted } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { useGacha } from '@/utils/useGacha'
import { SP, SSR, SR, R } from '@/data/constant.js'
import { cardPools, cardPoolsInOrder, isCardPoolAvailable } from '@/data/cardPools'
import { cardMap } from '@/data/cards'
import { getGachaSource } from '@/utils/getGachaSource.js'
import QRCode from 'qrcode'

import PopUp from '@/components/PopUp.vue'
import SwitchComponent from '@/components/SwitchComponent.vue'
import { BackOne, Info, FullScreenOne, VolumeMute, VolumeNotice } from '@icon-park/vue-next'
import { logger } from '@/utils/logger'

// 模板有多个根节点（div + Teleport），禁用自动属性继承以消除 Vue 警告
defineOptions({ inheritAttrs: false })

// 动画相关
const showGachaResultOverlay = ref(false)
const displayedCards = ref([])
const isAnimating = ref(false)
const resultAnimationKey = ref(0)
let animationTimeout = null
// 最后一张卡片：0.2667s 延迟 + 0.6667s 飞入，结束后立即允许继续抽取。
const TEN_RESULT_ANIMATION_DURATION = 950
const SINGLE_RESULT_ANIMATION_DURATION = 700
const cardsContainerRef = ref(null)

// 分享弹窗
const showSharePopUp = ref(false)
const shareText = ref('')
const qrCodeDataUrl = ref('')
const copyStatusMessage = ref('')

// SSR详情弹窗
const showSsrPopup = ref(false)

// 概率公示弹窗
const showProbabilityPopup = ref(false)

// 抽卡音效默认关闭，避免进入页面后自动播放声音。
const soundEnabled = ref(false)
const remainingPulls = ref(200)
const PULLS_PER_RECHARGE = 100
const pullCountWarning = ref(false)
let pullCountWarningTimer = null
let gachaAudio = null
let audioPreloadIdleCallback = null
let audioPreloadTimer = null
let audioLoadHandler = null

const preloadGachaAudio = () => {
  if (gachaAudio) return

  gachaAudio = new Audio('/assets/gacha.m4a')
  gachaAudio.preload = 'auto'
  gachaAudio.load()
}

const scheduleGachaAudioPreload = () => {
  const scheduleDuringIdle = () => {
    if ('requestIdleCallback' in window) {
      audioPreloadIdleCallback = window.requestIdleCallback(preloadGachaAudio, {
        timeout: 3000,
      })
    } else {
      audioPreloadTimer = window.setTimeout(preloadGachaAudio, 1000)
    }
  }

  if (document.readyState === 'complete') {
    scheduleDuringIdle()
  } else {
    audioLoadHandler = scheduleDuringIdle
    window.addEventListener('load', audioLoadHandler, { once: true })
  }
}

const playGachaSound = () => {
  if (!soundEnabled.value) return

  if (!gachaAudio) {
    gachaAudio = new Audio('/assets/gacha.m4a')
  }
  gachaAudio.currentTime = 0
  gachaAudio.play().catch((error) => logger.error('抽卡音效播放失败:', error))
}

const addPulls = () => {
  remainingPulls.value += PULLS_PER_RECHARGE
}

const triggerPullCountWarning = () => {
  // 先移除再添加 class，确保连续点击时每次都能重新播放晃动动画。
  pullCountWarning.value = false
  nextTick(() => {
    pullCountWarning.value = true
  })
  if (pullCountWarningTimer) window.clearTimeout(pullCountWarningTimer)
  pullCountWarningTimer = window.setTimeout(() => {
    pullCountWarning.value = false
    pullCountWarningTimer = null
  }, 650)
}

// 全屏/横屏提示
const showOrientationPrompt = ref(true)
const isFullscreen = ref(false)
const landscapeRootRef = ref(null)
const currentTimeMs = ref(Date.now())
let currentTimeTimer = null
const poolPanelRef = ref(null)
const availablePoolsTransitionRef = ref(null)
const endedPoolsListRef = ref(null)
let poolSectionAnimationFrame = null
let poolSectionAnimationTimer = null
const POOL_SECTION_ANIMATION_DURATION = 420
const touchScrollState = {
  el: null,
  startX: 0,
  startY: 0,
  startScrollTop: 0,
}
const TOUCH_SCROLL_FACTOR = 1.8

const onFullscreenChange = () => {
  isFullscreen.value = !!document.fullscreenElement
  touchScrollState.el = null
}

const enterFullscreen = async () => {
  showOrientationPrompt.value = false
  try {
    await document.documentElement.requestFullscreen()
    if (screen.orientation?.lock) {
      await screen.orientation.lock('landscape').catch(() => {})
    }
    isFullscreen.value = true
  } catch {
    // 全屏被拒绝或不支持，忽略
  }
}

const HandleFloatingButton = async () => {
  if (document.fullscreenElement) {
    try {
      await document.exitFullscreen()
    } catch {
      /* 忽略 */
    }
    router.push({ name: '主页' })
  } else {
    await enterFullscreen()
  }
}

// 16:10 固定画布缩放布局
const CANVAS_W = 1200
const CANVAS_H = 675
const canvasStyle = ref({})

// 抽卡时背景填充层切换为背景图，延伸到画布外的黑边区域
const bgFillStyle = computed(() =>
  showGachaResultOverlay.value
    ? {
        backgroundImage: "url('/images/gacha_bg.webp')",
        backgroundSize: 'cover',
        backgroundPosition: 'center',
      }
    : {},
)

const updateLayout = () => {
  const sw = window.innerWidth
  const sh = window.innerHeight
  const isPortrait = sh > sw

  if (isPortrait) {
    // 竖屏：顺时针旋转90°后缩放到填满屏幕
    // 旋转后有效宽=sh, 有效高=sw
    const scale = Math.min(sh / CANVAS_W, sw / CANVAS_H)
    // 令画布中心对齐屏幕中心，变换序：scale → rotate(90deg) → translate
    // 画布中心(W/2,H/2)经过 scale→rotate→translate 后到达 (sw/2, sh/2)
    // rotate(90deg): (x,y)→(-y,x) → 画布中心 (-H*s/2, W*s/2) → 加偏移
    const tx = sw / 2 + (CANVAS_H / 2) * scale
    const ty = sh / 2 - (CANVAS_W / 2) * scale
    canvasStyle.value = {
      transform: `translate(${tx}px, ${ty}px) rotate(90deg) scale(${scale})`,
      transformOrigin: '0 0',
    }
  } else {
    // 横屏：居中缩放
    const scale = Math.min(sw / CANVAS_W, sh / CANVAS_H)
    const tx = (sw - CANVAS_W * scale) / 2
    const ty = (sh - CANVAS_H * scale) / 2
    canvasStyle.value = {
      transform: `translate(${tx}px, ${ty}px) scale(${scale})`,
      transformOrigin: '0 0',
    }
  }
}

const isPortraitNonFullscreen = () =>
  window.innerHeight > window.innerWidth && !document.fullscreenElement

const findTouchScrollContainer = (target) => {
  if (!(target instanceof Element)) return null

  return target.closest('.pool-panel, .selection-scroll, .up-group-scroll')
}

const resetTouchScrollState = () => {
  touchScrollState.el = null
}

const handleLandscapeTouchStart = (event) => {
  if (!isPortraitNonFullscreen() || event.touches.length !== 1) {
    resetTouchScrollState()
    return
  }

  const scrollEl = findTouchScrollContainer(event.target)
  if (!scrollEl || scrollEl.scrollHeight <= scrollEl.clientHeight + 1) {
    resetTouchScrollState()
    return
  }

  const touch = event.touches[0]
  touchScrollState.el = scrollEl
  touchScrollState.startX = touch.clientX
  touchScrollState.startY = touch.clientY
  touchScrollState.startScrollTop = scrollEl.scrollTop
}

const handleLandscapeTouchMove = (event) => {
  const scrollEl = touchScrollState.el
  if (!scrollEl || !isPortraitNonFullscreen() || event.touches.length !== 1) return

  const touch = event.touches[0]
  const deltaX = touch.clientX - touchScrollState.startX
  const deltaY = touch.clientY - touchScrollState.startY
  const dominantDelta = Math.abs(deltaX) > Math.abs(deltaY) ? deltaX : deltaY

  if (Math.abs(dominantDelta) < 3) return

  const maxScrollTop = scrollEl.scrollHeight - scrollEl.clientHeight
  const nextScrollTop = Math.max(
    0,
    Math.min(maxScrollTop, touchScrollState.startScrollTop + dominantDelta * TOUCH_SCROLL_FACTOR),
  )

  if (event.cancelable) event.preventDefault()
  scrollEl.scrollTop = nextScrollTop
}

onMounted(() => {
  currentTimeTimer = window.setInterval(() => {
    currentTimeMs.value = Date.now()
  }, 60 * 1000)
  updateLayout()
  window.addEventListener('resize', updateLayout)
  document.addEventListener('fullscreenchange', onFullscreenChange)
  scheduleGachaAudioPreload()
  landscapeRootRef.value?.addEventListener('touchstart', handleLandscapeTouchStart, {
    passive: true,
  })
  landscapeRootRef.value?.addEventListener('touchmove', handleLandscapeTouchMove, {
    passive: false,
  })
  landscapeRootRef.value?.addEventListener('touchend', resetTouchScrollState)
  landscapeRootRef.value?.addEventListener('touchcancel', resetTouchScrollState)
})

onUnmounted(() => {
  if (currentTimeTimer) window.clearInterval(currentTimeTimer)
  if (poolSectionAnimationFrame) window.cancelAnimationFrame(poolSectionAnimationFrame)
  if (poolSectionAnimationTimer) window.clearTimeout(poolSectionAnimationTimer)
  if (animationTimeout) window.clearTimeout(animationTimeout)
  if (audioLoadHandler) window.removeEventListener('load', audioLoadHandler)
  if (audioPreloadIdleCallback !== null && 'cancelIdleCallback' in window) {
    window.cancelIdleCallback(audioPreloadIdleCallback)
  }
  if (audioPreloadTimer) window.clearTimeout(audioPreloadTimer)
  if (pullCountWarningTimer) window.clearTimeout(pullCountWarningTimer)
  gachaAudio?.pause()
  gachaAudio = null
  window.removeEventListener('resize', updateLayout)
  document.removeEventListener('fullscreenchange', onFullscreenChange)
  landscapeRootRef.value?.removeEventListener('touchstart', handleLandscapeTouchStart)
  landscapeRootRef.value?.removeEventListener('touchmove', handleLandscapeTouchMove)
  landscapeRootRef.value?.removeEventListener('touchend', resetTouchScrollState)
  landscapeRootRef.value?.removeEventListener('touchcancel', resetTouchScrollState)
})

// 路由
const route = useRoute()
const router = useRouter()

const isCustomPool = computed(() => route.params.poolId === 'custom')
const gachaSource = computed(() => getGachaSource(route))

// ===== 共享保底开关 & 卡池切换 =====
const sharedPity = ref(false)
const showPoolTypeMismatch = ref(false)
const pendingPoolId = ref(null)
const pendingPoolType = computed(() => {
  if (!pendingPoolId.value || pendingPoolId.value === 'custom') return '自定义'
  return cardPools[pendingPoolId.value]?.type || ''
})

const doNavigate = (id) => {
  if (id === 'custom') {
    router.push({ name: '自定义卡池' })
  } else {
    router.push({ name: '抽卡模拟器', params: { poolId: id } })
  }
}

const navigateToPool = (id) => {
  if (id === route.params.poolId) return
  if (isGroupedWishPool.value || cardPools[id]?.rules?.[SP]?.SelectUpCardsGroup) {
    doNavigate(id)
    return
  }
  if (!sharedPity.value) {
    // 关闭共享保底：直接重置并跳转
    resetAll()
    doNavigate(id)
    return
  }
  // 开启共享保底：检查卡池类型是否一致
  const currentType = currentPool.value?.type
  const newType = cardPools[id]?.type
  if (currentType && newType && currentType !== newType) {
    pendingPoolId.value = id
    showPoolTypeMismatch.value = true
    return
  }
  doNavigate(id)
}

const navigateToCustomPool = () => {
  if (!sharedPity.value) resetAll()
  router.push({ name: '自定义卡池' })
}

const confirmPoolSwitch = () => {
  showPoolTypeMismatch.value = false
  if (pendingPoolId.value) {
    resetAll()
    doNavigate(pendingPoolId.value)
    pendingPoolId.value = null
  }
}

const cancelPoolSwitch = () => {
  showPoolTypeMismatch.value = false
  pendingPoolId.value = null
}

const lastPullCount = ref(1)
// 卡池类型判断
const isSelectableUpPool = computed(
  () => isGroupedWishPool.value || currentPool.value?.rules?.[SP]?.SelectUpCards === true,
)
const isSelectableUpGroupPool = computed(
  () => isGroupedWishPool.value || currentPool.value?.rules?.[SSR]?.SelectUpCardsGroup === true,
)
const isWishPool = computed(
  () => !isGroupedWishPool.value && currentPool.value?.rules?.[SP]?.WishSelection === true,
)
const isWishUpPool = computed(
  () => isWishPool.value && currentPool.value?.rules?.[SP]?.WishUpGuarantee === true,
)
const maxWishSelection = computed(() => currentPool.value?.rules?.[SP]?.MaximumSelection || 4)

const availablePools = computed(() => {
  return cardPoolsInOrder.filter(([, pool]) => isCardPoolAvailable(pool, currentTimeMs.value))
})

const endedPools = computed(() => {
  return cardPoolsInOrder.filter(([, pool]) => !isCardPoolAvailable(pool, currentTimeMs.value))
})

const showEndedPools = ref(false)

const scrollPoolPanelToBoundary = (showEnded, behavior = 'smooth') => {
  const poolPanel = poolPanelRef.value
  if (!poolPanel) return

  poolPanel.scrollTo({
    top: showEnded ? 0 : poolPanel.scrollHeight,
    behavior,
  })
}

const animatePoolSections = (showEnded) => {
  const availablePoolsElement = availablePoolsTransitionRef.value
  const endedPoolsElement = endedPoolsListRef.value
  if (!availablePoolsElement || !endedPoolsElement) return

  if (poolSectionAnimationFrame) window.cancelAnimationFrame(poolSectionAnimationFrame)
  if (poolSectionAnimationTimer) window.clearTimeout(poolSectionAnimationTimer)

  const availablePoolsHeight = availablePoolsElement.scrollHeight
  const endedPoolsHeight = endedPoolsElement.scrollHeight

  if (showEnded) {
    // 展开后从列表顶部开始，确保第一个已结束卡池可见。
    availablePoolsElement.style.height = `${availablePoolsHeight}px`
    endedPoolsElement.style.height = '0px'
  } else {
    availablePoolsElement.style.height = '0px'
    endedPoolsElement.style.height = `${endedPoolsHeight}px`
  }

  // 强制浏览器先提交起始高度，下一帧再设置目标高度，确保触发 height 过渡。
  void availablePoolsElement.offsetHeight
  poolSectionAnimationFrame = window.requestAnimationFrame(() => {
    if (showEnded) {
      availablePoolsElement.style.height = '0px'
      endedPoolsElement.style.height = `${endedPoolsHeight}px`
      scrollPoolPanelToBoundary(true)
    } else {
      availablePoolsElement.style.height = `${availablePoolsHeight}px`
      endedPoolsElement.style.height = '0px'
      // 与折叠高度过渡在同一帧开始滚动，避免出现先收起再下滑。
      scrollPoolPanelToBoundary(false)
    }
  })

  poolSectionAnimationTimer = window.setTimeout(() => {
    availablePoolsElement.style.height = showEnded ? '0px' : 'auto'
    endedPoolsElement.style.height = showEnded ? 'auto' : '0px'
  }, POOL_SECTION_ANIMATION_DURATION)
}

const toggleEndedPools = () => {
  const nextShowEndedPools = !showEndedPools.value
  const availablePoolsElement = availablePoolsTransitionRef.value
  const endedPoolsElement = endedPoolsListRef.value

  // 在切换 class 前先固定当前状态的高度，避免首次点击时从 auto/0 直接切换，
  // 让 animatePoolSections 能稳定地建立过渡起点。
  if (availablePoolsElement && endedPoolsElement) {
    const availablePoolsHeight = availablePoolsElement.scrollHeight
    const endedPoolsHeight = endedPoolsElement.scrollHeight
    availablePoolsElement.style.height = nextShowEndedPools ? `${availablePoolsHeight}px` : '0px'
    endedPoolsElement.style.height = nextShowEndedPools ? '0px' : `${endedPoolsHeight}px`
  }

  showEndedPools.value = nextShowEndedPools
  nextTick(() => {
    animatePoolSections(nextShowEndedPools)
  })
}

watch(
  () => route.params.poolId,
  (newId) => {
    showEndedPools.value = endedPools.value.some(([id]) => id === newId)
  },
  { immediate: true },
)

// UP卡选择
const selectedUpCard = ref(null)

// 心愿卡选择
const selectableWishCards = computed(() => {
  if (!isWishPool.value) return []
  return currentPool.value.cardIds?.[SP]?.map((id) => cardMap.get(id)).filter(Boolean) || []
})
const selectedWishCards = ref([])
const selectedWishCardDetails = computed(() =>
  selectedWishCards.value.map((id) => cardMap.get(id)).filter(Boolean),
)
const selectableWishCardIds = computed(
  () => new Set(selectableWishCards.value.map((card) => card.id)),
)
const canPullCurrentPool = computed(() => {
  if (isGroupedWishPool.value) return canPullGroupedWish.value
  if (!isWishPool.value) return true
  if (selectedWishCards.value.length !== maxWishSelection.value) return false
  return !isWishUpPool.value || selectedWishCards.value.includes(selectedUpCard.value)
})
const wishPullWarning = computed(() => {
  if (isGroupedWishPool.value && groupedWishCards.value.length !== maxWishSelection.value) {
    return '当前主题的角色数据不完整'
  }
  if (isGroupedWishPool.value) return '请选择当前UP角色'
  if (!isWishPool.value) return ''
  if (selectedWishCards.value.length !== maxWishSelection.value) {
    return `必须选择 ${maxWishSelection.value} 个角色才能抽卡`
  }
  if (isWishUpPool.value && !selectedWishCards.value.includes(selectedUpCard.value)) {
    return '请选择当前UP角色'
  }
  return ''
})

watch(
  () => route.params.poolId,
  (newId, oldId) => {
    if (!oldId || newId === oldId) return
    if (isGroupedWishPool.value || cardPools[oldId]?.rules?.[SP]?.SelectUpCardsGroup) resetAll()
    selectedWishCards.value = []
    if (isWishPool.value) {
      selectedUpCard.value = null
    }
  },
)

const isHighlightRarity = (rarity) => rarity === SP || rarity === SSR

const startPullAnimation = () => {
  if (animationTimeout) window.clearTimeout(animationTimeout)
  resultAnimationKey.value += 1
  displayedCards.value = [...lastPulledCards.value]
  isAnimating.value = true
  const duration =
    lastPullCount.value === 1 ? SINGLE_RESULT_ANIMATION_DURATION : TEN_RESULT_ANIMATION_DURATION
  animationTimeout = window.setTimeout(() => {
    animationTimeout = null
    isAnimating.value = false
  }, duration)
}

const stopAnimation = () => {
  if (animationTimeout) clearTimeout(animationTimeout)
  animationTimeout = null
  isAnimating.value = false
  displayedCards.value = [...lastPulledCards.value]
  nextTick(() => {
    if (cardsContainerRef.value) {
      cardsContainerRef.value.scrollTop = cardsContainerRef.value.scrollHeight
    }
  })
}

const resultAnimationClass = (index) => {
  if (lastPullCount.value === 1) return 'result-card-single'
  if (index < 5) return `result-card-from-left result-card-left-${index + 1}`
  return `result-card-from-right result-card-right-${index - 4}`
}

const {
  currentPool,
  gachaHistory,
  lastPulledCards,
  rarityCounts,
  performSinglePull,
  performTenPulls,
  resetAll,
  setSelectedUpGroup,
  selectableUpGroups,
  selectedUpGroup,
  isGroupedWishPool,
  groupedWishCards,
  canPullGroupedWish,
  pityCounters,
  pityRarity,
  pityValue,
  nextIsUP,
} = useGacha(gachaSource, selectedUpCard, selectedWishCards)

watch(
  selectableWishCardIds,
  (validIds) => {
    if (!isWishPool.value) {
      selectedWishCards.value = []
      return
    }

    const validSelected = selectedWishCards.value.filter((id) => validIds.has(id))
    if (validSelected.length !== selectedWishCards.value.length) {
      selectedWishCards.value = validSelected
    }
  },
  { immediate: true },
)

// 保底剩余计算
const pityRemaining = computed(() =>
  pityValue.value ? pityValue.value - pityCounters.value : null,
)

const pityDisplayText = computed(() => {
  if (!pityRarity.value || !pityValue.value) return null
  if (isGroupedWishPool.value && nextIsUP.value) return '抽内必得当前UP'
  if (pityRarity.value === SP) return '抽内必得SP'
  if (pityRarity.value === SSR && isSelectableUpGroupPool.value) return '抽内必得UP组SSR'
  return `抽内必得${pityRarity.value}`
})

// 历史记录分页（竖排，10条/页，最新在前）
const historyPage = ref(1)
const HISTORY_PER_PAGE = 10
const totalHistoryPages = computed(() =>
  Math.max(1, Math.ceil(gachaHistory.value.length / HISTORY_PER_PAGE)),
)
const paginatedHistory = computed(() => {
  const reversed = [...gachaHistory.value].reverse()
  const start = (historyPage.value - 1) * HISTORY_PER_PAGE
  return reversed.slice(start, start + HISTORY_PER_PAGE)
})
const prevHistoryPage = () => {
  if (historyPage.value > 1) historyPage.value--
}
const nextHistoryPage = () => {
  if (historyPage.value < totalHistoryPages.value) historyPage.value++
}
watch(
  () => gachaHistory.value.length,
  () => {
    historyPage.value = 1
  },
)

// UP卡详情
const upCardDetails = computed(() => {
  if (isGroupedWishPool.value) return groupedWishCards.value
  if (!isSelectableUpPool.value) return []
  const upCardIds = currentPool.value.rules[SP].UpCards || []
  return upCardIds.map((id) => cardMap.get(id)).filter(Boolean)
})

watch(
  upCardDetails,
  (list) => {
    if (list.length > 0) {
      const exists = list.find((c) => c.id === selectedUpCard.value)
      if (!exists) {
        selectedUpCard.value = list[0].id
      }
    } else {
      selectedUpCard.value = null
    }
  },
  { immediate: true },
)

watch(
  selectedWishCards,
  (list) => {
    if (!isWishUpPool.value) return
    if (list.length === 0) {
      selectedUpCard.value = null
      return
    }
    if (!list.includes(selectedUpCard.value)) {
      selectedUpCard.value = list[0]
    }
  },
  { deep: true },
)

// UP SSR ID集合
const upSsrIds = computed(() => {
  const ids = new Set()
  const ssrRules = currentPool.value?.rules?.[SSR]
  if (!ssrRules) return ids
  if (ssrRules.SelectUpCardsGroup && selectedUpGroup.value?.cards) {
    selectedUpGroup.value.cards.forEach((id) => ids.add(id))
  }
  if (ssrRules.doubleRateCards) {
    ssrRules.doubleRateCards.forEach((id) => ids.add(id))
  }
  return ids
})

// 卡池内所有SSR
const poolSsrCards = computed(() => {
  if (!currentPool.value?.cards) return []
  return currentPool.value.cards
    .filter((card) => card && card.rarity === SSR)
    .sort((a, b) => {
      const aIsUp = upSsrIds.value.has(a.id)
      const bIsUp = upSsrIds.value.has(b.id)
      if (aIsUp && !bIsUp) return -1
      if (!aIsUp && bIsUp) return 1
      return a.id - b.id
    })
})

// UP卡选择
const selectUpCard = (cardId) => {
  selectedUpCard.value = cardId
}

// 心愿卡选择
const toggleWishCard = (cardId) => {
  const index = selectedWishCards.value.indexOf(cardId)
  if (index > -1) {
    selectedWishCards.value.splice(index, 1)
  } else {
    if (selectedWishCards.value.length >= maxWishSelection.value) {
      return
    }
    selectedWishCards.value.push(cardId)
    if (isWishUpPool.value && !selectedUpCard.value) {
      selectedUpCard.value = cardId
    }
  }
}

const checkAndPull = (count) => {
  lastPullCount.value = count
  if (!canPullCurrentPool.value) {
    return
  }
  if (remainingPulls.value < count) {
    if (showGachaResultOverlay.value) {
      showGachaResultOverlay.value = false
      nextTick(triggerPullCountWarning)
    } else {
      triggerPullCountWarning()
    }
    return
  }
  if (count === 1) {
    performSinglePull()
  } else {
    performTenPulls()
  }
  remainingPulls.value -= count
  playGachaSound()
  showGachaResultOverlay.value = true
  nextTick(startPullAnimation)
}

const confirmGachaResult = () => {
  if (isAnimating.value) {
    stopAnimation()
  } else {
    showGachaResultOverlay.value = false
  }
}

const goBackToEdit = () => router.back()

// 分享自定义卡池
const shareCustomPool = async () => {
  if (!isCustomPool.value || !currentPool.value) return
  qrCodeDataUrl.value = ''
  copyStatusMessage.value = ''

  const poolName = currentPool.value.name
  const data = encodeURIComponent(route.query.data)
  const shareUrl = `${window.location.origin}${route.path}?data=${data}`
  const textToShare = `这是我在织夜工具箱创建的【${poolName}】卡池，快来试试吧！\n${shareUrl}`
  shareText.value = textToShare

  await nextTick()

  try {
    const dataUrl = await QRCode.toDataURL(shareUrl, {
      width: 220,
      margin: 1,
      errorCorrectionLevel: 'H',
    })
    qrCodeDataUrl.value = dataUrl
  } catch (err) {
    logger.error('二维码生成失败:', err)
    qrCodeDataUrl.value = ''
  }
  showSharePopUp.value = true
}

const closeSharePopUp = () => {
  showSharePopUp.value = false
}

const copyShareText = async (event) => {
  try {
    await navigator.clipboard.writeText(shareText.value)
    copyStatusMessage.value = '已复制到剪贴板！'
    event.target.select()
  } catch (err) {
    copyStatusMessage.value = '复制失败，请手动复制。'
    logger.error('复制失败: ', err)
  }
  setTimeout(() => {
    copyStatusMessage.value = ''
  }, 2000)
}
</script>

<style scoped>
/* ===== 背景填充层：用背景色覆盖画布外的空白区域 ===== */
.gacha-bg-fill {
  position: fixed;
  inset: 0;
  background-color: var(--color-background-primary);
}

/* ===== 返回主页按钮（屏幕左上角，不受画布 transform 影响） ===== */
.back-to-home-btn {
  position: absolute;
  top: 10px;
  left: 10px;
  z-index: 9000;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 6px;
  border-radius: 50%;
  border: 1px solid var(--color-border-primary);
  background-color: var(--color-background-content);
  cursor: pointer;
  opacity: 0.75;
  transition:
    opacity 0.2s,
    transform 0.15s;
  line-height: 0;
}

.back-to-home-btn:hover {
  opacity: 1;
  transform: scale(1.1);
}

/* ===== 16:10 固定画布（1400×875），由 JS scale() 适配所有屏幕 ===== */
.gacha-landscape-root {
  position: absolute;
  top: 0;
  left: 0;
  width: 1200px;
  height: 675px;
  display: grid;
  grid-template-columns: 200px 1fr;
  grid-template-rows: 675px;
  overflow: hidden;
  background-color: var(--color-background-primary);
  color: var(--color-text-primary);
}

/* 抽卡展示时隐藏布局，画布背景透明，让 bg-fill 的背景图无缝延伸到黑边区域 */
.gacha-landscape-root.overlay-active {
  background-color: transparent;
}

/* ===== 左侧卡池列表（无背景/边框/滚动条） ===== */
.pool-panel {
  /* 高度由 grid-template-columns 控制，不显式设置 */
  overflow-y: auto;
  overflow-x: hidden;
  scrollbar-width: none;
  background-color: transparent;
}

.pool-panel::-webkit-scrollbar {
  display: none;
}

.pool-list {
  display: flex;
  flex-direction: column;
  gap: 5px;
  padding: 10px;
}

.pool-item {
  position: relative;
  display: flex;
  justify-content: center;
  align-items: center;
  cursor: pointer;
  text-decoration: none;
  overflow: hidden;
  border: 2px solid transparent;
  opacity: 0.7;
  transition:
    opacity 0.2s,
    border-color 0.2s,
    transform 0.15s;
  flex-shrink: 0;
}

.pool-item:hover {
  opacity: 1;
  transform: scale(1.02);
}

.pool-item.active {
  border-color: var(--color-brand-primary);
  opacity: 1;
}

.pool-item-image {
  width: 105%;
  aspect-ratio: 2.5;
  object-fit: cover;
  display: block;
}

.pool-item-name {
  display: block;
  padding: 0.75rem;
  font-size: 0.975rem;
  font-weight: bold;
  text-align: center;
  color: var(--color-text-secondary);
  background-color: var(--color-background-content);
}

.pool-item-tag {
  position: absolute;
  right: 0;
  bottom: 0;
  width: 66px;
  height: 31px;
  display: flex;
  align-items: center;
  justify-content: center;
  background-repeat: no-repeat;
  background-size: 100% 100%;
  color: #fff;
  font-size: 1rem;
  font-style: italic;
  font-weight: 700;
  line-height: 1;
  text-align: center;
  white-space: nowrap;
  pointer-events: none;
}

.pool-item-tag-text {
  display: block;
  letter-spacing: 0.06em;
  transform: translate(-1px, -1px);
}

.pool-item-tag-text--small {
  font-size: 0.8rem;
}

/* 已结束卡池折叠区 */
.available-pools-transition,
.ended-pools-list {
  overflow: hidden;
  height: auto;
  transition: height 0.4s ease;
}

.available-pools-transition.is-collapsed,
.ended-pools-list:not(.is-open) {
  height: 0;
  pointer-events: none;
}

.available-pools-inner,
.ended-pools-list-inner {
  display: flex;
  flex-direction: column;
  gap: 5px;
}

.ended-pools-section {
  display: flex;
  flex-direction: column;
  gap: 5px;
}

.ended-pools-header {
  width: 100%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 10px 12px;
  background-color: transparent;
  border-radius: 8px;
  cursor: pointer;
  color: var(--color-text-secondary);
  font-size: 0.9rem;
  font-weight: bold;
  border: 1px solid var(--color-border-primary);
  text-align: left;
  transition: background-color 0.2s;
}

.ended-pools-section.is-expanded .ended-pools-header {
  position: sticky;
  top: 0;
  z-index: 1;
  background-color: var(--color-background-primary);
}

.ended-pools-header:hover {
  background-color: var(--color-background-hover);
}

.ended-pools-icon {
  font-size: 0.7rem;
  transition: transform 0.3s ease;
}

.ended-pools-icon.is-open {
  transform: rotate(180deg);
}

.ended-pools-list {
  height: 0;
}

.ended-pools-list.is-open {
  height: auto;
}

/* 自定义卡池入口 */
.pool-item--custom {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 12px 8px;
  gap: 4px;
  min-height: 65px;
  background: linear-gradient(
    135deg,
    var(--color-brand-primary-background),
    var(--color-background-lighter)
  );
  border: 1.5px dashed var(--color-brand-primary);
  text-decoration: none;
  border-radius: 6px;
}

.pool-item--custom.active {
  border-style: solid;
}

.custom-pool-icon {
  font-size: 1.75rem;
  color: var(--color-brand-primary);
  line-height: 1;
  font-style: normal;
}

.custom-pool-label {
  font-size: 0.875rem;
  font-weight: bold;
  color: var(--color-brand-primary);
}

/* ===== 主内容区（两列：内容 + 历史） ===== */
.main-panel {
  display: flex;
  flex-direction: column;
  box-sizing: border-box;
  min-height: 0;
  overflow: hidden;
  position: relative;
}

.content-col {
  display: flex;
  flex-direction: column;
  min-height: 0;
  overflow: hidden;
  padding: 10px 10px 10px 14px;
  gap: 8px;
  flex: 1;
}

/* ===== 顶部栏 ===== */
.top-bar {
  display: flex;
  align-items: flex-start;
  gap: 12px;
  flex-shrink: 0;
}

.top-bar__title {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 5px;
  flex-shrink: 0;
}

.title-row {
  display: flex;
  align-items: center;
  gap: 8px;
}

.pool-name {
  font-size: 2rem;
  font-weight: bold;
  color: var(--color-text-primary);
  margin: 0;
  white-space: nowrap;
}

/* 卡池名旁的圆形信息按钮 */
.pool-info-btn {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 2rem;
  height: 2rem;
  border-radius: 50%;
  border: 1px solid var(--color-border-primary);
  background-color: var(--color-background-content);
  cursor: pointer;
  opacity: 0.65;
  transition:
    opacity 0.2s,
    transform 0.15s;
  flex-shrink: 0;
  line-height: 0;
}

.pool-info-btn:hover {
  opacity: 1;
  transform: scale(1.1);
}

/* 扭蛋余额提示 */
.pull-count-control {
  display: flex;
  align-items: center;
  gap: 3px;
  min-height: 2rem;
  padding: 2px 4px 2px 2px;
  border: 1px solid var(--color-border-primary);
  border-radius: 999px;
  background-color: var(--color-background-content);
  flex-shrink: 0;
}

.pull-count-control.is-insufficient {
  animation: pull-count-shake 0.5s ease;
}

.pull-count-image {
  width: 2rem;
  height: 2rem;
  object-fit: contain;
  flex-shrink: 0;
}

.pull-count-value {
  display: flex;
  align-items: baseline;
  gap: 1px;
  color: var(--color-text-primary);
}

.pull-count-number {
  font-size: 1.05rem;
  font-weight: bold;
  line-height: 1;
  transition: color 0.1s ease;
}

.pull-count-number.is-error {
  color: #f04444;
  animation: pull-count-number-flash 0.65s ease;
}

.pull-count-add {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 1.6rem;
  height: 1.6rem;
  padding: 0;
  border: 1px solid var(--color-brand-primary);
  border-radius: 50%;
  background-color: var(--color-brand-primary-background);
  color: var(--color-brand-primary);
  cursor: pointer;
  font-size: 1.2rem;
  line-height: 1;
  transition:
    background-color 0.2s,
    transform 0.15s;
}

.pull-count-add:hover {
  background-color: var(--color-brand-primary);
  color: white;
  transform: scale(1.08);
}

@keyframes pull-count-shake {
  0%,
  100% {
    transform: translateX(0);
  }
  20% {
    transform: translateX(-6px);
  }
  40% {
    transform: translateX(6px);
  }
  60% {
    transform: translateX(-4px);
  }
  80% {
    transform: translateX(4px);
  }
}

@keyframes pull-count-number-flash {
  0%,
  100% {
    color: #f04444;
  }
  50% {
    color: #ff8585;
  }
}

/* ===== 右侧历史悬浮列 ===== */
.history-float {
  position: absolute;
  top: 10px;
  right: 10px;
  width: 360px;
  max-height: calc(100% - 20px);
  z-index: 20;
  border-radius: 8px;
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.3);
  border: 1px solid var(--color-border-primary);
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 10px 8px;
  gap: 0.25rem;
  background-color: var(--color-background-content);
  overflow: hidden;
  box-sizing: border-box;
}

.rarity-counts {
  display: flex;
  flex-direction: row;
  flex-wrap: wrap;
  justify-content: center;
  align-items: center;
  gap: 6px;
  flex-shrink: 0;
  width: 100%;
  padding-bottom: 4px;
  border-bottom: 1px solid var(--color-border-primary);
}

.rarity-count-item {
  font-size: 1rem;
  font-weight: bold;
  white-space: nowrap;
}

.history-list {
  flex: 1;
  min-height: 0;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 2px;
  width: 100%;
  overflow: hidden;
}

.history-item {
  font-size: 1rem;
  font-weight: bold;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  width: 100%;
  text-align: center;
}

.history-empty {
  font-size: 0.75rem;
  color: var(--color-text-tertiary);
  text-align: center;
  margin: 0;
}

.history-pagination {
  display: flex;
  align-items: center;
  gap: 4px;
  flex-shrink: 0;
}

.hist-page-btn {
  cursor: pointer;
  background: transparent;
  border: 1px solid var(--color-border-primary);
  color: var(--color-text-primary);
  border-radius: 4px;
  padding: 1px 5px;
  font-size: 0.75rem;
  line-height: 1;
}

.hist-page-btn:disabled {
  opacity: 0.3;
  cursor: default;
}

.hist-page-info {
  font-size: 0.75rem;
  color: var(--color-text-secondary);
  white-space: nowrap;
}

/* ===== 选择区（弹性填充，内容贴底对齐） ===== */
.selection-area {
  flex: 1;
  min-height: 0;
  display: flex;
  flex-direction: column;
  justify-content: flex-end;
  gap: 12px;
  /* 不使用 overflow:hidden，否则会裁切卡片 scale 动画 */
}

.up-select-group,
.wish-select-group {
  display: flex;
  flex-direction: column;
  align-items: stretch;
  gap: 6px;
  min-width: 0;
  flex-shrink: 0;
  width: 100%;
}

.selection-label {
  font-size: 0.82rem;
  font-weight: bold;
  color: var(--color-text-secondary);
  white-space: nowrap;
  align-self: flex-end;
  text-align: right;
}

/* 换行容器（禁止横向滚动，超出后多行，可纵向滚动，内容靠右） */
.selection-scroll {
  display: flex;
  flex-direction: row;
  flex-wrap: wrap;
  justify-content: flex-end;
  gap: 10px;
  overflow-x: hidden;
  overflow-y: auto;
  scrollbar-width: thin;
  scrollbar-color: var(--color-scrollbar) transparent;
  padding: 10px 4px;
  max-height: 210px;
  min-width: 0;
  align-items: flex-start;
  align-content: flex-start;
}

.selection-scroll::-webkit-scrollbar {
  width: 4px;
}

.selection-scroll::-webkit-scrollbar-thumb {
  background-color: var(--color-scrollbar);
  border-radius: 2px;
}

/* UP卡选项 */
.up-card-option {
  position: relative;
  cursor: pointer;
  padding: 4px;
  border-radius: 10px;
  border: 3px solid transparent;
  background: transparent;
  transition:
    transform 0.2s,
    border-color 0.2s,
    box-shadow 0.2s;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 4px;
  flex-shrink: 0;
}

.up-card-option:hover {
  transform: scale(1.05);
}

.up-card-option.selected {
  transform: scale(1.08);
}

.up-card-option.selected.rarity-border-sp {
  box-shadow: 0 0 2px var(--color-rarity-sp);
}

.up-card-option.selected.rarity-border-ssr {
  box-shadow: 0 0 2px var(--color-rarity-ssr);
}

.up-card-image {
  width: 72px;
  height: 72px;
  border-radius: 8px;
  display: block;
  object-fit: cover;
}

.up-card-name {
  font-size: 0.75rem;
  color: var(--color-text-primary);
  white-space: nowrap;
}

.theme-up-badge {
  position: absolute;
  inset: 4px auto auto 4px;
  padding: 2px 5px;
  border-radius: 6px 0 6px 0;
  background: var(--color-text-highlight);
  color: var(--color-text-black);
  font-size: 0.7rem;
  font-weight: bold;
}

/* 心愿卡选项 */
.wish-card-option {
  cursor: pointer;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 4px;
  flex-shrink: 0;
  width: 72px;
}

.wish-card-option .image-wrapper {
  position: relative;
  width: 72px;
  height: 72px;
  border-radius: 8px;
  overflow: hidden;
  border: 3px solid transparent;
  transition: all 0.2s;
}

.wish-card-option .wish-card-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.wish-card-option.selected .image-wrapper {
  border-color: var(--color-rarity-sp);
  box-shadow: 0 0 8px var(--color-rarity-sp);
  transform: scale(1.05);
}

.wish-card-option.current-up .image-wrapper {
  border-color: var(--color-text-highlight);
  box-shadow: 0 0 12px var(--color-text-highlight);
}

.wish-card-option.current-up .image-wrapper::after {
  content: 'UP';
  position: absolute;
  left: 0;
  bottom: 0;
  padding: 2px 6px;
  border-top-right-radius: 8px;
  background-color: var(--color-text-highlight);
  color: #1f1200;
  font-size: 0.7rem;
  font-weight: bold;
}

.wish-badge {
  position: absolute;
  top: 0;
  right: 0;
  background-color: var(--color-rarity-sp);
  color: white;
  width: 22px;
  height: 22px;
  border-bottom-left-radius: 8px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: bold;
  font-size: 0.85rem;
}

.wish-mask {
  position: absolute;
  inset: 0;
  background-color: rgba(0, 0, 0, 0.3);
  transition: background-color 0.2s;
}

.wish-card-option:hover .wish-mask {
  background-color: rgba(0, 0, 0, 0);
}

.wish-card-option.selected .wish-mask {
  background-color: transparent;
}

.wish-card-name {
  font-size: 0.7rem;
  color: var(--color-text-secondary);
  text-align: center;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  width: 100%;
}

.wish-up-panel {
  display: flex;
  align-items: center;
  justify-content: flex-end;
  gap: 8px;
  min-width: 0;
}

.wish-up-options {
  display: flex;
  flex-wrap: wrap;
  justify-content: flex-end;
  gap: 6px;
  min-width: 0;
}

.wish-up-option {
  cursor: pointer;
  border: 1px solid var(--color-border-primary);
  border-radius: 6px;
  background-color: var(--color-background-content);
  color: var(--color-text-secondary);
  padding: 0.35rem 0.65rem;
  font-size: 0.75rem;
  font-weight: bold;
  white-space: nowrap;
  transition:
    color 0.2s,
    border-color 0.2s,
    background-color 0.2s;
}

.wish-up-option.selected {
  border-color: var(--color-text-highlight);
  background-color: rgba(255, 196, 74, 0.18);
  color: var(--color-text-highlight);
}

/* UP组选项 */
.up-group-item {
  cursor: pointer;
  border-radius: 8px;
  overflow: hidden;
  border: 2px solid var(--color-border-primary);
  transition: all 0.2s;
  flex-shrink: 0;
  width: 140px;
  padding: 0;
  background-color: var(--color-background-content);
}

.up-group-item:hover {
  transform: translateY(-3px);
  box-shadow: 0 6px 14px rgba(0, 0, 0, 0.4);
}

.up-group-item.selected {
  border-color: var(--color-rarity-ssr);
  box-shadow: 0 0 16px -4px var(--color-rarity-ssr);
}

.up-group-item--theme {
  width: auto;
  min-height: 38px;
  padding: 0 5px;
  white-space: nowrap;
}

.up-group-item--theme.selected {
  border-color: var(--color-brand-primary);
  background-color: var(--color-brand-primary-background);
  box-shadow: none;
}

.up-group-image {
  width: 100%;
  aspect-ratio: 16/7;
  object-fit: cover;
  display: block;
}

.up-group-name {
  display: block;
  padding: 6px;
  font-size: 0.75rem;
  font-weight: bold;
  text-align: center;
  color: var(--color-text-primary);
}

/* ===== 底部操作栏（无分隔线，右对齐） ===== */
.controls-bar {
  display: flex;
  align-items: flex-end;
  justify-content: flex-end;
  flex-shrink: 0;
}

.controls-right-block {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  gap: 6px;
}

.controls-pull-row {
  display: flex;
  align-items: center;
  gap: 14px;
}

/* UP组（贴近抽卡按钮，标签在上，内容靠右） */
.up-group-in-controls {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  gap: 4px;
  max-width: 100%;
}

.selection-label-sm {
  font-size: 0.75rem;
  font-weight: bold;
  color: var(--color-text-secondary);
  flex-shrink: 0;
  white-space: nowrap;
}

.up-group-scroll {
  display: flex;
  flex-direction: row;
  flex-wrap: wrap;
  gap: 8px;
  overflow-x: hidden;
  overflow-y: auto;
  scrollbar-width: thin;
  scrollbar-color: var(--color-scrollbar) transparent;
  padding: 4px 2px;
  max-height: 180px;
  align-content: flex-start;
  justify-content: flex-end;
}

.up-group-scroll::-webkit-scrollbar {
  width: 3px;
}

.up-group-scroll::-webkit-scrollbar-thumb {
  background-color: var(--color-scrollbar);
  border-radius: 2px;
}

/* 保底计数器 */
.pity-counter {
  display: flex;
  flex-direction: column;
  align-items: center;
  min-width: 56px;
  gap: 1px;
}

.pity-number {
  font-size: 1.6rem;
  font-weight: bold;
  color: var(--color-rarity-sp);
  line-height: 1;
}

.pity-label {
  font-size: 0.65rem;
  color: var(--color-text-secondary);
  white-space: nowrap;
}

/* 抽卡按钮行 */
.pull-buttons {
  display: flex;
  gap: 10px;
}

.wish-incomplete-warning {
  font-size: 0.9rem;
  font-weight: bold;
  color: var(--color-text-secondary);
  padding: 0.65rem 0;
}

/* ===== 通用按钮样式 ===== */
.button {
  cursor: pointer;
  border: none;
  border-radius: 8px;
  font-weight: bold;
  color: white;
  padding: 0.75rem;
  font-size: 1rem;
  transition: all 0.2s ease;
  white-space: nowrap;
}

.button-group {
  display: flex;
  gap: 12px;
  justify-content: center;
}

.gacha-button {
  cursor: pointer;
  border: none;
  border-radius: 8px;
  font-weight: bold;
  color: white;
  padding: 0.75rem 3rem;
  font-size: 1rem;
  transition: all 0.2s ease;
  white-space: nowrap;
}

.gacha-button:hover {
  transform: translateY(-2px);
}

.single-pull {
  background-color: var(--color-gacha-single-pull);
}

.ten-pull {
  background-color: var(--color-gacha-ten-pull);
}

.btn-confirm {
  background-color: var(--color-brand-confirm);
}

.btn-confirm:hover {
  background-color: var(--color-brand-confirm-hover);
}

.btn-primary {
  background-color: var(--color-brand-primary);
}

.btn-primary:hover {
  background-color: var(--color-brand-hover);
}

.btn-secondary {
  background-color: var(--color-button-secondary-bg);
  color: var(--color-button-secondary-text);
  border: 1px solid var(--color-border-primary);
}

.btn-secondary:hover {
  background-color: var(--color-background-hover);
}

.loading-text {
  grid-column: 2;
  text-align: center;
  font-size: 1.1rem;
  color: var(--color-text-secondary);
  padding: 4rem 0;
  align-self: center;
}

/* ===== 结果动画 overlay（背景透明，依赖 bg-fill 的背景图） ===== */
.gacha-result-overlay {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  background: transparent;
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 1000;
  color: white;
  padding: 1rem;
  box-sizing: border-box;
  overflow: hidden;
}

.overlay-content {
  position: relative;
  z-index: 2;
  text-align: center;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  width: 100%;
  height: 100%;
}

.overlay-title {
  color: var(--color-text-highlight);
  font-size: 2.2em;
  margin-bottom: 1.5rem;
}

.pulled-cards-container {
  width: 100%;
  min-width: 0;
  overflow: hidden;
  padding: 1rem;
  margin: auto;
  box-sizing: border-box;
}

.pulled-cards-grid {
  display: grid;
  width: 100%;
  min-width: 0;
  grid-template-columns: repeat(5, 1fr);
  gap: 1.5rem;
}

.pulled-cards-grid.grid-ten-pull {
  grid-template-columns: repeat(5, 1fr) !important;
}

.pulled-cards-grid.grid-single-pull {
  grid-template-columns: 1fr;
}

.card-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.5rem;
}

.card-item.result-card-from-left {
  animation: result-fly-in-left 0.6667s cubic-bezier(0.165, 0.84, 0.44, 1) both;
}

.card-item.result-card-from-right {
  animation: result-fly-in-right 0.6667s cubic-bezier(0.25, 0.46, 0.45, 0.94) both;
}

.card-item.result-card-single {
  animation: result-scale-in 0.7s cubic-bezier(0.22, 0.61, 0.36, 1) both;
}

/* 与 FairyGUI tenGachaComponent.t0 对齐：0.1s 起播，间隔 1/24s。 */
.card-item.result-card-left-1,
.card-item.result-card-right-5 {
  animation-delay: 0.1s;
}
.card-item.result-card-left-2,
.card-item.result-card-right-4 {
  animation-delay: 0.1417s;
}
.card-item.result-card-left-3,
.card-item.result-card-right-3 {
  animation-delay: 0.1833s;
}
.card-item.result-card-left-4,
.card-item.result-card-right-2 {
  animation-delay: 0.225s;
}
.card-item.result-card-left-5,
.card-item.result-card-right-1 {
  animation-delay: 0.2667s;
}

.card-image-wrapper {
  width: 110px;
  height: 110px;
  padding: 5px;
  border-radius: 12px;
  border-width: 4px;
  border-style: solid;
  position: relative;
}

.card-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  border-radius: 8px;
}

.card-name {
  font-weight: bold;
  font-size: 0.9rem;
  white-space: nowrap;
}

.result-actions {
  display: flex;
  gap: 20px;
  margin-top: auto;
}

.confirm-button {
  cursor: pointer;
  border-radius: 8px;
  transition: all 0.2s ease;
  font-weight: bold;
  border: none;
  padding: 0.9rem 4rem;
  margin-top: 0;
  font-size: 1.1em;
  color: white;
}

.confirm-button:disabled {
  cursor: wait;
}

.confirm-button:hover:not(:disabled) {
  transform: translateY(-2px);
}

@keyframes result-fly-in-left {
  from {
    opacity: 0;
    transform: translateX(-85.6667vw);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}

@keyframes result-fly-in-right {
  from {
    opacity: 0;
    transform: translateX(85.6667vw);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}

@keyframes result-scale-in {
  from {
    opacity: 0;
    transform: scale(0.15);
  }
  to {
    opacity: 1;
    transform: scale(1);
  }
}

/* ===== SSR弹窗内容 ===== */
.ssr-popup-grid {
  display: grid;
  overflow-y: auto;
  grid-template-columns: repeat(auto-fill, minmax(90px, 1fr));
  gap: 0 1.2rem;
  padding-top: 0.5rem;
  max-height: 20rem;
}

.ssr-list-item {
  position: relative;
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
}

.ssr-list-card-image {
  width: 80px;
  height: 80px;
  border-radius: 8px;
  border: 3px solid var(--color-rarity-ssr);
  object-fit: cover;
  background-color: #2c2c2c;
}

.ssr-list-card-name {
  font-size: 0.78rem;
  margin-top: 0.4rem;
  color: var(--color-text-secondary);
  font-weight: bold;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  width: 100%;
}

.up-marker {
  position: absolute;
  top: -6px;
  right: -6px;
  background-color: var(--color-brand-cancel);
  color: white;
  padding: 2px 6px;
  border-radius: 10px;
  font-size: 0.7rem;
  font-weight: bold;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.4);
  z-index: 5;
  border: 1px solid rgba(255, 255, 255, 0.3);
}

/* ===== 概率公示弹窗内容 ===== */
.probability-popup-content {
  text-align: left;
  padding: 0.25rem 0.5rem;
  line-height: 1.8;
  color: var(--color-text-secondary);
}

.probability-popup-content p {
  margin-bottom: 0.75rem;
}

.probability-popup-content p:last-child {
  margin-bottom: 0;
}

.probability-footer {
  margin-top: 0.75rem;
  padding-top: 0.75rem;
  border-top: 1px solid var(--color-border-primary);
}

.probability-footer a {
  color: var(--color-text-highlight);
  text-decoration: none;
  font-weight: bold;
}

.probability-footer a:hover {
  text-decoration: underline;
}

/* ===== 分享弹窗 ===== */
.share-modal-text-info {
  font-size: 0.9rem;
  color: var(--color-text-secondary);
  margin-bottom: 1.5rem;
}

.qr-code-container {
  padding: 10px;
  background-color: white;
  border-radius: 8px;
  display: inline-block;
  margin-bottom: 1.5rem;
}

.share-modal-qr-code {
  display: block;
}

.share-modal-textarea {
  width: 100%;
  min-height: 100px;
  padding: 0.75rem;
  background-color: var(--color-background-primary);
  border: 1px solid var(--color-border-primary);
  border-radius: 8px;
  color: var(--color-text-primary);
  font-size: 0.9rem;
  resize: vertical;
  box-sizing: border-box;
  cursor: pointer;
}

.copy-status-message {
  margin-top: 0.5rem;
  color: var(--color-brand-primary);
  font-weight: bold;
  font-size: 0.9rem;
  min-height: 1.2em;
}

/* ===== 全屏提示（Teleport 到 body，:global 确保样式生效） ===== */
:global(.gacha-orient-overlay) {
  position: fixed;
  inset: 0;
  backdrop-filter: blur(8px);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 9999;
}

:global(.gacha-orient-box) {
  border-radius: 14px;
  padding: 2rem 2.5rem;
  text-align: center;
  display: flex;
  flex-direction: column;
  gap: 1.2rem;
  max-width: 320px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.5);
}

/* ===== 稀有度颜色 ===== */
.text-rarity-sp,
.rarity-border-sp {
  color: var(--color-rarity-sp);
  border-color: var(--color-rarity-sp);
}

.text-rarity-ssr,
.rarity-border-ssr {
  color: var(--color-rarity-ssr);
  border-color: var(--color-rarity-ssr);
}

.text-rarity-sr,
.rarity-border-sr {
  color: var(--color-rarity-sr);
  border-color: var(--color-rarity-sr);
}

.text-rarity-r,
.rarity-border-r {
  color: var(--color-rarity-r);
  border-color: var(--color-rarity-r);
}

.rarity-bg-sp {
  background: radial-gradient(
    ellipse at center,
    rgba(222, 33, 30, 0.3) 0%,
    rgba(222, 33, 30, 0) 70%
  );
}

.rarity-bg-ssr {
  background: radial-gradient(
    ellipse at center,
    rgba(232, 119, 33, 0.3) 0%,
    rgba(232, 119, 33, 0) 70%
  );
}

.rarity-bg-sr {
  background: radial-gradient(
    ellipse at center,
    rgba(178, 30, 251, 0.25) 0%,
    rgba(178, 30, 251, 0) 70%
  );
}

/* ===== 高光动画 ===== */
@keyframes highlight-flash-sp {
  0%,
  100% {
    box-shadow: 0 0 10px 2px var(--color-rarity-sp);
    transform: scale(1);
  }

  50% {
    box-shadow: 0 0 28px 8px var(--color-rarity-sp);
    transform: scale(1.08);
  }
}

@keyframes highlight-flash-ssr {
  0%,
  100% {
    box-shadow: 0 0 10px 2px var(--color-rarity-ssr);
    transform: scale(1);
  }

  50% {
    box-shadow: 0 0 28px 8px var(--color-rarity-ssr);
    transform: scale(1.08);
  }
}

.highlight-rarity.rarity-border-sp {
  animation: highlight-flash-sp 1s ease-in-out;
}

.highlight-rarity.rarity-border-ssr {
  animation: highlight-flash-ssr 0.5s ease-in-out;
}

/* 竖屏旋转与缩放由 JS updateLayout() 动态计算并注入 canvasStyle */
</style>
