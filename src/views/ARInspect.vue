<template>
  <div class="ar-page">
    <!-- 状态栏 -->
    <div class="status-bar">
      <span class="sb-time">9:41</span>
      <div class="sb-right">
        <span class="sb-item">📡 GPS 1.2m</span>
        <span class="sb-item">📶 4G</span>
        <span class="sb-item">🔋 82%</span>
      </div>
    </div>

    <!-- 顶部标题栏 -->
    <div class="ar-header">
      <div class="ar-header-left">
        <span class="ar-logo-icon">🏗️</span>
        <span class="ar-header-title">巡堤AR</span>
        <span class="ar-header-dam" @click="showDamPicker = true">
          江宁堤段 K12+400
          <van-icon name="arrow-down" size="10" />
        </span>
      </div>
      <div class="ar-header-right">
        <span class="ar-water">💧 水位 21.35m</span>
        <span class="ar-water-tag safe">低于警戒 1.65m</span>
      </div>
    </div>

    <!-- 四个模式 Tab -->
    <div class="ar-mode-tabs">
      <button
        v-for="tab in modeTabs"
        :key="tab.key"
        class="ar-mode-tab"
        :class="{ active: activeMode === tab.key }"
        @click="activeMode = tab.key"
      >
        {{ tab.label }}
      </button>
    </div>

    <!-- 主场景区域 -->
    <div class="ar-scene" ref="sceneRef">
      <video
        v-if="activeMode === 'real'"
        ref="videoRef"
        autoplay
        playsinline
        muted
        class="ar-video-bg"
      ></video>
      <div v-else class="ar-scene-bg" :class="`bg-${activeMode}`"></div>

      <!-- === 实景 === -->
      <template v-if="activeMode === 'real'">
        <div class="ar-start-mask" v-if="!arActive" @click="initAR">
          <div class="ar-start-icon">📷</div>
          <p class="ar-start-text">点击启动 AR 实景巡检</p>
          <p class="ar-start-sub">需要获取摄像头、方向和位置权限</p>
        </div>
        <div class="ar-float-card progress-card" v-if="arActive">
          <div class="fc-head">
            <span class="fc-icon">🛣️</span
            ><span class="fc-title">巡查路线进度</span
            ><span class="fc-locate">📍</span>
          </div>
          <div class="fc-body">
            <div class="fc-progress">
              <span class="fc-progress-val">3.2</span
              ><span class="fc-progress-unit">/ 7.0 km</span>
            </div>
            <div class="fc-progress-bar">
              <div class="fc-progress-fill" style="width: 45%"></div>
            </div>
            <div class="fc-progress-est">预计剩余 1h 20min</div>
          </div>
        </div>
        <div class="ar-float-card nav-card" v-if="arActive">
          <div class="nav-arrow">⬆</div>
          <div class="nav-body">
            <div class="nav-dist">前方 210 m</div>
            <div class="nav-hint">继续沿堤顶直行</div>
          </div>
        </div>
        <div
          class="ar-marker"
          v-for="m in realMarkers"
          :key="m.id"
          :style="markerStyle(m)"
          :class="m.type"
        >
          <div class="am-pin"></div>
          <div class="am-label">
            <div class="am-title">{{ m.title }}</div>
            <div class="am-sub" v-if="m.sub">{{ m.sub }}</div>
          </div>
        </div>
        <div class="ar-ground-arrows" v-if="arActive">
          <div class="ga-arrow"></div>
          <div class="ga-arrow"></div>
          <div class="ga-arrow"></div>
          <div class="ga-dist">210 m</div>
        </div>
      </template>

      <!-- === 结构透视 === -->
      <template v-if="activeMode === 'structure'">
        <div class="ar-opacity-control">
          <div class="opc-head">
            <span class="opc-icon">👁️</span
            ><span class="opc-title">透视透明度</span>
          </div>
          <div
            class="opc-slider-wrap"
            @click="onOpacityClick($event, 'opacity')"
            ref="opacityTrackRef"
          >
            <div class="opc-track">
              <div class="opc-fill" :style="{ width: opacity + '%' }"></div>
              <div class="opc-thumb" :style="{ left: opacity + '%' }"></div>
            </div>
            <div class="opc-val">{{ opacity }}%</div>
          </div>
          <div class="opc-hint">拖动调节透视层透明度</div>
        </div>
        <div
          class="ar-marker struct"
          v-for="m in structMarkers"
          :key="m.id"
          :style="markerStyle(m)"
        >
          <div class="am-struct-label">{{ m.title }}</div>
          <div class="am-struct-sub" v-if="m.sub">{{ m.sub }}</div>
        </div>
        <div class="ar-risk-zone" style="top: 58%; left: 35%">
          <span class="rz-icon">⚠️</span><span class="rz-text">疑似渗漏区</span>
        </div>
      </template>

      <!-- === 风险透视 === -->
      <template v-if="activeMode === 'risk'">
        <div class="ar-risk-layers">
          <div class="rl-head">
            <span class="rl-icon">🔥</span
            ><span class="rl-title">风险图层</span>
          </div>
          <div
            class="rl-slider-wrap"
            @click="onOpacityClick($event, 'riskOpacity')"
            ref="riskOpacityTrackRef"
          >
            <div class="rl-track">
              <div class="rl-fill" :style="{ width: riskOpacity + '%' }"></div>
              <div class="rl-thumb" :style="{ left: riskOpacity + '%' }"></div>
            </div>
            <div class="rl-opacity-val">透明度 {{ riskOpacity }}%</div>
          </div>
          <div class="rl-tags">
            <div class="rl-tag active">
              <span class="rl-tag-icon">🔥</span>渗漏
            </div>
            <div class="rl-tag active">
              <span class="rl-tag-icon">💧</span>管涌
            </div>
            <div class="rl-tag active">
              <span class="rl-tag-icon">⚡</span>裂缝
            </div>
            <div class="rl-tag active">
              <span class="rl-tag-icon">📐</span>位移
            </div>
            <div class="rl-tag active">
              <span class="rl-tag-icon">🌊</span>漫溢
            </div>
          </div>
        </div>
        <div class="ar-compass">
          <div class="compass-dial">
            <span class="compass-n">N</span><span class="compass-s">S</span
            ><span class="compass-e">E</span><span class="compass-w">W</span>
            <div class="compass-arrow"></div>
          </div>
        </div>
        <div
          class="ar-marker risk"
          v-for="m in riskMarkers"
          :key="m.id"
          :style="markerStyle(m)"
          :class="m.level"
        >
          <div class="am-risk-label">
            <div class="am-risk-icon">{{ m.icon }}</div>
            <div class="am-risk-body">
              <div class="am-risk-title">{{ m.title }}</div>
              <div class="am-risk-sub">{{ m.sub }}</div>
            </div>
          </div>
        </div>
      </template>

      <!-- === 数据透视 === -->
      <template v-if="activeMode === 'data'">
        <div class="ar-data-overlay">
          <div class="data-card">
            <div class="data-head">📊 实时监测数据</div>
            <div class="data-grid">
              <div class="data-item">
                <span class="data-label">水位</span
                ><span class="data-val">21.35<small>m</small></span
                ><span class="data-trend">↗ +0.02</span>
              </div>
              <div class="data-item">
                <span class="data-label">渗流量</span
                ><span class="data-val warn">15<small>L/min</small></span
                ><span class="data-trend warn">↗ 超标</span>
              </div>
              <div class="data-item">
                <span class="data-label">位移</span
                ><span class="data-val">2.8<small>mm</small></span
                ><span class="data-trend">→ 正常</span>
              </div>
              <div class="data-item">
                <span class="data-label">裂缝</span
                ><span class="data-val">0<small>条</small></span
                ><span class="data-trend">→ 正常</span>
              </div>
            </div>
          </div>
          <div class="data-card">
            <div class="data-head">📈 监测点列表</div>
            <div class="data-list">
              <div class="data-row" v-for="s in dataStations" :key="s.id">
                <span class="dr-dot" :class="s.status"></span>
                <span class="dr-name">{{ s.name }}</span>
                <span class="dr-val">{{ s.value }}</span>
                <span class="dr-time">{{ s.time }}</span>
              </div>
            </div>
          </div>
        </div>
      </template>

      <!-- 右侧工具栏 -->
      <div class="ar-right-tools">
        <div
          class="ar-tool"
          v-for="tool in rightTools"
          :key="tool.label"
          @click="tool.action"
        >
          <span class="ar-tool-icon">{{ tool.icon }}</span>
          <span class="ar-tool-label">{{ tool.label }}</span>
        </div>
      </div>
    </div>

    <!-- 底部信息面板 -->
    <div class="ar-bottom-panel" :class="activeMode">
      <template v-if="activeMode === 'real' || activeMode === 'structure'">
        <div class="bp-col">
          <div class="bp-head">
            {{ activeMode === "real" ? "巡查进度" : "巡堤进度" }}
          </div>
          <div class="bp-progress">
            <svg viewBox="0 0 60 60" class="bp-pie">
              <circle
                cx="30"
                cy="30"
                r="24"
                fill="none"
                stroke="rgba(255,255,255,0.06)"
                stroke-width="5"
              />
              <circle
                cx="30"
                cy="30"
                r="24"
                fill="none"
                stroke="url(#bpGrad)"
                stroke-width="5"
                stroke-linecap="round"
                :stroke-dasharray="`${68 * 1.508} 150.8`"
                stroke-dashoffset="0"
                transform="rotate(-90 30 30)"
              />
              <defs>
                <linearGradient id="bpGrad" x1="0" y1="0" x2="1" y2="0">
                  <stop offset="0%" stop-color="#00d4ff" />
                  <stop offset="100%" stop-color="#00ff88" />
                </linearGradient>
              </defs>
              <text
                x="30"
                y="28"
                text-anchor="middle"
                fill="#00d4ff"
                font-size="12"
                font-weight="700"
              >
                68%
              </text>
            </svg>
          </div>
          <div class="bp-stat">
            <span class="bp-stat-val">已巡查 4.8 km</span
            ><span class="bp-stat-unit">/ 7.0 km</span>
          </div>
          <div class="bp-est">预计剩余 1h 20min</div>
        </div>
        <div class="bp-divider"></div>
        <div class="bp-col">
          <div class="bp-head">
            {{ activeMode === "real" ? "当前状态" : "当前风险等级" }}
          </div>
          <div class="bp-status" :class="currentStatus.class">
            <span class="bp-status-icon">{{ currentStatus.icon }}</span>
            <span class="bp-status-text">{{ currentStatus.text }}</span>
          </div>
          <div class="bp-status-desc" v-if="activeMode === 'real'">
            堤防运行平稳，未发现异常
          </div>
          <div class="bp-risk-bar" v-if="activeMode === 'structure'">
            <div class="bp-rb-item low active"></div>
            <div class="bp-rb-item medium"></div>
            <div class="bp-rb-item high"></div>
            <div class="bp-rb-item extreme"></div>
          </div>
          <div class="bp-risk-labels" v-if="activeMode === 'structure'">
            <span>低</span><span>中</span><span>高</span><span>极高</span>
          </div>
        </div>
        <div class="bp-divider"></div>
        <div class="bp-col">
          <div class="bp-head">巡查建议</div>
          <div class="bp-suggest-icon">📋</div>
          <div class="bp-suggest-text">
            {{
              activeMode === "real"
                ? "继续前行，重点关注重点巡查区及历史渗漏点。"
                : "总体稳定，局部渗压略有偏高，建议加强渗漏区监测。"
            }}
          </div>
          <div class="bp-suggest-link" @click="$router.push('/patrol/1')">
            查看详情 >
          </div>
        </div>
      </template>

      <template v-if="activeMode === 'risk'">
        <div class="bp-risk-panel">
          <div class="bp-rp-left">
            <div class="bp-rp-legend-title">风险等级图例</div>
            <div class="bp-rp-legend-bar">
              <span class="lr-low"></span><span class="lr-medium"></span
              ><span class="lr-high"></span><span class="lr-extreme"></span>
            </div>
            <div class="bp-rp-legend-labels">
              <span>低</span><span>中</span><span>高</span><span>极高</span>
            </div>
          </div>
          <div class="bp-rp-center">
            <div class="bp-rp-status high">
              <span class="bp-rp-icon">🛡️</span>
              <div class="bp-rp-body">
                <div class="bp-rp-label">当前风险等级</div>
                <div class="bp-rp-val">高风险</div>
              </div>
            </div>
            <div class="bp-rp-features">
              <div class="bp-rp-feat">
                <span class="feat-icon">🔥</span>渗漏为主
              </div>
              <div class="bp-rp-feat">
                <span class="feat-icon">💧</span>管涌风险次之
              </div>
            </div>
          </div>
          <div class="bp-rp-right">
            <div class="bp-rp-stat">
              <span class="rp-stat-label">受影响范围</span
              ><span class="rp-stat-val">约 1,285 m²</span>
            </div>
            <div class="bp-rp-stat">
              <span class="rp-stat-label">风险点数量</span
              ><span class="rp-stat-val">8 个</span>
            </div>
          </div>
          <div class="bp-rp-suggest">
            <div class="bp-rp-suggest-title">建议措施</div>
            <div class="bp-rp-suggest-text">
              加强观测频率，重点关注渗漏与管涌发展，如趋势持续，请立即上报。
            </div>
            <button class="bp-rp-report-btn" @click="$router.push('/report')">
              立即上报
            </button>
          </div>
        </div>
      </template>

      <template v-if="activeMode === 'data'">
        <div class="bp-data-panel">
          <div class="bp-data-col">
            <div class="bp-data-head">📊 数据概览</div>
            <div class="bp-data-stat">
              <span class="bds-val">12</span
              ><span class="bds-label">监测点位</span>
            </div>
            <div class="bp-data-stat">
              <span class="bds-val warn">3</span
              ><span class="bds-label">异常预警</span>
            </div>
          </div>
          <div class="bp-data-col">
            <div class="bp-data-head">📈 趋势分析</div>
            <div class="bp-trend-text">
              渗流量近 24h 呈上升趋势，需持续关注。
            </div>
          </div>
          <div class="bp-data-col">
            <div class="bp-data-head">📋 数据建议</div>
            <div class="bp-trend-text">
              建议加密巡查频次，重点监测 PZ-12 渗压变化。
            </div>
          </div>
        </div>
      </template>
    </div>

    <!-- 底部操作栏 -->
    <div class="ar-action-bar">
      <div
        class="ar-action"
        v-for="a in bottomActions"
        :key="a.label"
        @click="a.action"
        :class="{ highlight: a.highlight }"
      >
        <span class="aa-icon">{{ a.icon }}</span>
        <span class="aa-label">{{ a.label }}</span>
      </div>
    </div>

    <!-- 地图弹窗 -->
    <van-popup
      v-model:show="showMap"
      position="bottom"
      :style="{ height: '92%' }"
      class="map-popup"
      round
    >
      <div class="map-popup-head">
        <span class="map-popup-title">🗺️ 巡查地图</span>
        <span class="map-popup-close" @click="showMap = false">✕</span>
      </div>
      <div class="map-popup-scroll">
        <!-- 统计卡片 -->
        <div class="map-stats-row">
          <div class="map-stat-item">
            <div class="map-stat-label">巡查总距离</div>
            <div class="map-stat-val">4.8<span class="map-stat-unit">km</span></div>
            <div class="map-stat-desc">本次巡查</div>
          </div>
          <div class="map-stat-item">
            <div class="map-stat-label">关键风险点</div>
            <div class="map-stat-val danger">3<span class="map-stat-unit">处</span></div>
            <div class="map-stat-desc">2处高风险</div>
          </div>
          <div class="map-stat-item">
            <div class="map-stat-label">监测预警</div>
            <div class="map-stat-val warning">2<span class="map-stat-unit">条</span></div>
            <div class="map-stat-desc">1条未确认</div>
          </div>
          <div class="map-stat-item progress">
            <div class="progress-mini-ring">
              <svg viewBox="0 0 36 36">
                <circle cx="18" cy="18" r="15" fill="none" stroke="rgba(255,255,255,0.06)" stroke-width="3"/>
                <circle cx="18" cy="18" r="15" fill="none" stroke="url(#miniGrad)" stroke-width="3"
                  stroke-linecap="round" :stroke-dasharray="`${68*0.94} 94`" stroke-dashoffset="0" transform="rotate(-90 18 18)"/>
                <defs><linearGradient id="miniGrad" x1="0" y1="0" x2="1" y2="0"><stop offset="0%" stop-color="#00d4ff"/><stop offset="100%" stop-color="#00ff88"/></linearGradient></defs>
              </svg>
              <div class="progress-mini-text">68%</div>
            </div>
            <div class="progress-mini-meta">
              <div class="progress-mini-label">预计剩余</div>
              <div class="progress-mini-time">1h 20min</div>
            </div>
          </div>
        </div>

        <!-- 地图区域 -->
        <div class="map-popup-map-wrap">
          <div class="map-popup-body" ref="popupMapRef"></div>

          <!-- 图例 -->
          <div class="map-popup-legend">
            <div class="legend-title">图例</div>
            <div class="legend-row"><span class="legend-icon line" style="background:#00d4ff"></span>堤防轴线</div>
            <div class="legend-row"><span class="legend-icon line" style="background:#00ff88"></span>巡查轨迹</div>
            <div class="legend-row"><span class="legend-icon dot" style="background:#00d4ff"></span>当前位置</div>
            <div class="legend-row"><span class="legend-icon triangle" style="color:#ff4757">▲</span>风险点（高）</div>
            <div class="legend-row"><span class="legend-icon triangle" style="color:#ffa502">▲</span>风险点（中）</div>
            <div class="legend-row"><span class="legend-icon circle" style="border-color:#00d4ff"></span>监测点</div>
            <div class="legend-row"><span class="legend-icon hex" style="color:#8899aa">⬡</span>水利设施</div>
          </div>

          <!-- 右侧工具 -->
          <div class="map-popup-tools">
            <div class="tool-item"><span class="tool-icon">🗂️</span><span class="tool-label">图层</span></div>
            <div class="tool-item"><span class="tool-icon">📏</span><span class="tool-label">测量</span></div>
            <div class="tool-item" @click="locateOnMap"><span class="tool-icon">🎯</span><span class="tool-label">定位</span></div>
          </div>

          <!-- 指北针 -->
          <div class="map-compass">
            <div class="compass-arrow"></div>
            <span class="compass-n">N</span>
          </div>
          <!-- 比例尺 -->
          <div class="map-scale">200 m</div>
        </div>

        <!-- 巡查记录 -->
        <div class="map-popup-records">
          <div class="records-head">
            <span>巡查记录（最近）</span>
            <span class="records-more" @click="router.push('/records/patrol')">查看全部 <van-icon name="arrow" size="10"/></span>
          </div>
          <div class="records-list">
            <div class="record-item" v-for="r in patrolRecords" :key="r.id">
              <span class="record-risk" :class="r.level">{{ r.level === 'danger' ? '🔴' : r.level === 'warning' ? '🟡' : '🔵' }}</span>
              <div class="record-info">
                <div class="record-title">{{ r.title }}</div>
                <div class="record-desc">{{ r.desc }}</div>
              </div>
              <div class="record-meta">
                <div class="record-time">{{ r.time }}</div>
                <div class="record-user">{{ r.user }}</div>
              </div>
              <span class="record-status" :class="r.status">{{ statusText(r.status) }}</span>
              <van-icon name="arrow" class="record-arrow" size="12" color="#556677"/>
            </div>
          </div>
        </div>
      </div>
    </van-popup>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, watch, onMounted, onUnmounted } from "vue";
import { useRouter } from "vue-router";

const router = useRouter();
const activeMode = ref<"real" | "structure" | "risk" | "data">("real");
const arActive = ref(false);
const videoRef = ref<HTMLVideoElement | null>(null);
const sceneRef = ref<HTMLElement | null>(null);
const popupMapRef = ref<HTMLElement | null>(null);
const showMap = ref(false);
const showDamPicker = ref(false);
const opacity = ref(30);
const riskOpacity = ref(65);
const opacityTrackRef = ref<HTMLElement | null>(null);
const riskOpacityTrackRef = ref<HTMLElement | null>(null);

const patrolRecords = ref([
  { id: 'r1', title: 'K12+280 渗透出逸', desc: '发现渗水集中，伴有细小砂粒。', time: '今天 09:21', user: '张工', level: 'danger', status: 'reported' },
  { id: 'r2', title: 'K12+560 管涌迹象', desc: '背水坡局部鼓胀，疑似管涌。', time: '今天 08:47', user: '李工', level: 'warning', status: 'pending' },
  { id: 'r3', title: 'K12+980 渗压异常（监测）', desc: '渗压监测值持续升高，已超阈值。', time: '昨天 16:35', user: '系统', level: 'info', status: 'resolved' },
]);

function statusText(s: string) {
  const map: Record<string, string> = { reported: '已上报', pending: '待复核', resolved: '已处置' };
  return map[s] || s;
}

function locateOnMap() {
  if (!popupMap) return;
  const AMap = (window as any).AMap;
  if (!AMap) return;
  AMap.plugin('AMap.Geolocation', () => {
    const geo = new AMap.Geolocation({ enableHighAccuracy: true, timeout: 10000 });
    geo.getCurrentPosition((status: string, result: any) => {
      if (status === 'complete') popupMap.setCenter([result.position.lng, result.position.lat]);
    });
  });
}

const modeTabs = [
  { key: "real" as const, label: "实景" },
  { key: "structure" as const, label: "结构透视" },
  { key: "risk" as const, label: "风险透视" },
  { key: "data" as const, label: "数据透视" },
];

const realMarkers = [
  {
    id: "r1",
    title: "视频监控",
    sub: "120 m",
    top: "22%",
    left: "58%",
    type: "info",
  },
  {
    id: "r2",
    title: "水位监测点",
    sub: "PZ-12 21.35m",
    top: "40%",
    left: "18%",
    type: "blue",
  },
  {
    id: "r3",
    title: "重点巡查区",
    sub: "45 m",
    top: "55%",
    left: "20%",
    type: "yellow",
  },
  {
    id: "r4",
    title: "历史渗漏点",
    sub: "K12+380",
    top: "62%",
    left: "45%",
    type: "red",
  },
  {
    id: "r5",
    title: "裂缝观测点",
    sub: "K12+420",
    top: "48%",
    left: "72%",
    type: "blue",
  },
];

const structMarkers = [
  { id: "s1", title: "堤顶", top: "18%", left: "50%" },
  { id: "s2", title: "水侧坡", top: "35%", left: "22%" },
  { id: "s3", title: "堤身", top: "38%", left: "45%" },
  { id: "s4", title: "背水侧坡", top: "30%", left: "78%" },
  {
    id: "s5",
    title: "渗压监测点",
    sub: "PZ-12 21.35m",
    top: "42%",
    left: "75%",
  },
  { id: "s6", title: "反滤层", top: "55%", left: "68%" },
  { id: "s7", title: "排水通道", top: "60%", left: "20%" },
  { id: "s8", title: "堤基", top: "72%", left: "45%" },
  { id: "s9", title: "涵闸", sub: "φ1200mm", top: "68%", left: "78%" },
];

const riskMarkers = [
  {
    id: "k1",
    title: "高风险渗漏区",
    sub: "PZ-12 21.35m",
    top: "38%",
    left: "42%",
    level: "high",
    icon: "🔥",
  },
  {
    id: "k2",
    title: "疑似管涌",
    sub: "PZ-14 21.30m",
    top: "32%",
    left: "68%",
    level: "medium",
    icon: "💧",
  },
  {
    id: "k3",
    title: "裂缝影响带",
    sub: "L=18.6m",
    top: "50%",
    left: "20%",
    level: "medium",
    icon: "⚡",
  },
  {
    id: "k4",
    title: "位移异常点",
    sub: "D=28mm",
    top: "65%",
    left: "50%",
    level: "medium",
    icon: "📐",
  },
];

const dataStations = [
  {
    id: "d1",
    name: "水位监测站 PZ-12",
    value: "21.35m",
    time: "2min前",
    status: "normal",
  },
  {
    id: "d2",
    name: "渗压监测点 PZ-14",
    value: "15L/min",
    time: "1min前",
    status: "warn",
  },
  {
    id: "d3",
    name: "位移监测点 D-03",
    value: "2.8mm",
    time: "5min前",
    status: "normal",
  },
  {
    id: "d4",
    name: "裂缝监测 F-01",
    value: "0.0mm",
    time: "10min前",
    status: "normal",
  },
];

const rightTools = computed(() => {
  const base = [
    { icon: "🧭", label: "复位", action: () => {} },
    { icon: "📦", label: "图例", action: () => {} },
    { icon: "📏", label: "测量", action: () => {} },
    { icon: "☰", label: "图层", action: () => {} },
  ];
  if (activeMode.value === "real")
    base.push({ icon: "⋯", label: "更多", action: () => {} });
  return base;
});

const bottomActions = computed(() => {
  if (activeMode.value === "real") {
    return [
      { icon: "📷", label: "拍照", action: () => {} },
      { icon: "🎥", label: "录像", action: () => {} },
      { icon: "🎤", label: "语音", action: () => {} },
      { icon: "⚠️", label: "上报险情", action: () => router.push("/risk-report") },
      { icon: "🗺️", label: "地图", action: () => openMap() },
      { icon: "▶", label: "继续巡查", action: () => {}, highlight: true },
    ];
  }
  return [
    { icon: "📷", label: "拍照", action: () => {} },
    { icon: "🎥", label: "录像", action: () => {} },
    { icon: "⚠️", label: "上报险情", action: () => router.push("/risk-report") },
    { icon: "🗺️", label: "地图", action: () => openMap() },
    { icon: "✓", label: "完成巡查", action: () => {}, highlight: true },
  ];
});

const currentStatus = computed(() => {
  if (activeMode.value === "real")
    return { icon: "🛡️", text: "正常", class: "safe" };
  if (activeMode.value === "structure")
    return { icon: "🛡️", text: "低风险", class: "low" };
  return { icon: "⚠️", text: "高风险", class: "high" };
});

function markerStyle(m: { top: string; left: string }) {
  return {
    position: "absolute" as const,
    top: m.top,
    left: m.left,
    transform: "translate(-50%, -50%)",
  };
}

function onOpacityClick(e: MouseEvent, type: "opacity" | "riskOpacity") {
  const trackEl =
    type === "opacity" ? opacityTrackRef.value : riskOpacityTrackRef.value;
  if (!trackEl) return;
  const rect = trackEl.getBoundingClientRect();
  const x = e.clientX - rect.left;
  const pct = Math.max(0, Math.min(100, Math.round((x / rect.width) * 100)));
  if (type === "opacity") opacity.value = pct;
  else riskOpacity.value = pct;
}

function initAR() {
  if (!videoRef.value) return;
  navigator.mediaDevices
    ?.getUserMedia({ video: { facingMode: "environment" } })
    .then((stream) => {
      if (videoRef.value) {
        videoRef.value.srcObject = stream;
        arActive.value = true;
      }
    })
    .catch(() => {
      arActive.value = true;
    });
}

function openMap() {
  showMap.value = true;
  setTimeout(() => initPopupMap(), 300);
}

let popupMap: any = null;
function initPopupMap() {
  if (!popupMapRef.value || popupMap) return;
  const AMap = (window as any).AMap;
  if (!AMap) {
    const script = document.createElement("script");
    script.src = `https://webapi.amap.com/maps?v=2.0&key=${import.meta.env.VITE_AMAP_KEY || "YOUR_KEY"}`;
    script.onload = () => buildMap();
    document.head.appendChild(script);
  } else {
    buildMap();
  }
}

function buildMap() {
  const AMap = (window as any).AMap;
  if (!AMap || !popupMapRef.value) return;
  popupMap = new AMap.Map(popupMapRef.value, {
    zoom: 14,
    center: [114.315, 30.607],
    viewMode: "2D",
    mapStyle: "amap://styles/darkblue",
  });
  const markers = [
    { pos: [114.312, 30.605], label: "坝顶检查点A" },
    { pos: [114.315, 30.607], label: "渗流异常区" },
    { pos: [114.318, 30.608], label: "背水坡监测站" },
    { pos: [114.32, 30.61], label: "排水口检查点" },
  ];
  markers.forEach((m) => {
    new AMap.Marker({
      position: m.pos,
      content: `<div style="text-align:center;color:#00d4ff;font-size:20px">📍<br><span style="font-size:10px;background:rgba(0,0,0,0.7);padding:2px 6px;border-radius:4px;color:#fff">${m.label}</span></div>`,
      offset: new AMap.Pixel(-16, -40),
    }).setMap(popupMap);
  });
  new AMap.Polyline({
    path: [
      [114.312, 30.605],
      [114.315, 30.607],
      [114.318, 30.608],
      [114.324, 30.61],
    ],
    strokeColor: "#00d4ff",
    strokeWeight: 4,
    strokeOpacity: 0.7,
    strokeStyle: "dashed",
    showDir: true,
  }).setMap(popupMap);
}

watch(showMap, (v) => {
  if (!v && popupMap) {
    popupMap.destroy();
    popupMap = null;
  }
});

onMounted(() => {
  if (typeof navigator.mediaDevices?.getUserMedia === "function") initAR();
  else arActive.value = true;
});

onUnmounted(() => {
  if (popupMap) {
    popupMap.destroy();
    popupMap = null;
  }
});
</script>

<style scoped>
.ar-page {
  position: fixed;
  inset: 0;
  display: flex;
  flex-direction: column;
  background: #0a0e17;
  z-index: 100;
  overflow: hidden;
}
.status-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 4px 16px;
  padding-top: max(4px, env(safe-area-inset-top));
  background: rgba(10, 14, 23, 0.95);
  z-index: 50;
  font-size: 11px;
  color: var(--text-secondary);
  flex-shrink: 0;
}
.sb-right {
  display: flex;
  gap: 10px;
}
.ar-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 8px 12px;
  background: rgba(10, 14, 23, 0.95);
  border-bottom: 1px solid rgba(255, 255, 255, 0.04);
  z-index: 50;
  flex-shrink: 0;
}
.ar-header-left {
  display: flex;
  align-items: center;
  gap: 6px;
}
.ar-logo-icon {
  font-size: 18px;
}
.ar-header-title {
  font-size: 15px;
  font-weight: 700;
  color: #fff;
}
.ar-header-dam {
  display: flex;
  align-items: center;
  gap: 3px;
  padding: 3px 10px;
  background: rgba(0, 212, 255, 0.08);
  border: 1px solid var(--border);
  border-radius: 12px;
  font-size: 11px;
  color: var(--primary);
  cursor: pointer;
}
.ar-header-right {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 11px;
}
.ar-water {
  color: var(--text-secondary);
}
.ar-water-tag {
  padding: 2px 8px;
  border-radius: 10px;
  font-size: 10px;
  font-weight: 600;
}
.ar-water-tag.safe {
  background: rgba(0, 255, 136, 0.12);
  color: #00ff88;
  border: 1px solid rgba(0, 255, 136, 0.2);
}
.ar-water-tag.warn {
  background: rgba(255, 71, 87, 0.12);
  color: #ff4757;
  border: 1px solid rgba(255, 71, 87, 0.2);
}
.ar-mode-tabs {
  display: flex;
  gap: 6px;
  padding: 8px 12px;
  background: rgba(10, 14, 23, 0.95);
  z-index: 50;
  flex-shrink: 0;
}
.ar-mode-tab {
  flex: 1;
  padding: 8px 4px;
  background: transparent;
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 8px;
  color: var(--text-muted);
  font-size: 12px;
  cursor: pointer;
  transition: all 0.2s;
}
.ar-mode-tab.active {
  background: linear-gradient(
    135deg,
    rgba(0, 212, 255, 0.15),
    rgba(0, 212, 255, 0.05)
  );
  border-color: var(--primary);
  color: var(--primary);
  box-shadow: 0 0 12px rgba(0, 212, 255, 0.15);
}
.ar-scene {
  position: relative;
  flex: 1;
  overflow: hidden;
  min-height: 0;
}
.ar-video-bg {
  width: 100%;
  height: 100%;
  object-fit: cover;
  position: absolute;
  inset: 0;
}
.ar-scene-bg {
  position: absolute;
  inset: 0;
}
.bg-structure {
  background: linear-gradient(
    180deg,
    #1a3a5c 0%,
    #0f2847 30%,
    #1a3a3a 60%,
    #2a1a0a 100%
  );
}
.bg-risk {
  background: linear-gradient(
    180deg,
    #1a2040 0%,
    #2a1030 40%,
    #3a1a1a 70%,
    #2a1a0a 100%
  );
}
.bg-data {
  background: linear-gradient(180deg, #0a1a2a 0%, #0a1420 100%);
}
.ar-start-mask {
  position: absolute;
  inset: 0;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  background: rgba(10, 14, 23, 0.92);
  z-index: 20;
  cursor: pointer;
}
.ar-start-icon {
  font-size: 56px;
  margin-bottom: 14px;
}
.ar-start-text {
  font-size: 17px;
  color: var(--primary);
  font-weight: 600;
}
.ar-start-sub {
  font-size: 11px;
  color: var(--text-muted);
  margin-top: 6px;
}
.ar-float-card {
  position: absolute;
  z-index: 10;
  background: rgba(10, 14, 23, 0.85);
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 10px;
  padding: 10px;
  font-size: 11px;
  color: #fff;
}
.progress-card {
  top: 12px;
  left: 12px;
  width: 150px;
}
.fc-head {
  display: flex;
  align-items: center;
  gap: 6px;
  margin-bottom: 8px;
  font-size: 10px;
  color: var(--text-secondary);
}
.fc-icon {
  font-size: 14px;
}
.fc-title {
  flex: 1;
}
.fc-locate {
  font-size: 12px;
}
.fc-progress {
  display: flex;
  align-items: baseline;
  gap: 4px;
  margin-bottom: 6px;
}
.fc-progress-val {
  font-size: 22px;
  font-weight: 700;
  color: var(--primary);
  font-family: "SF Mono", monospace;
}
.fc-progress-unit {
  font-size: 10px;
  color: var(--text-muted);
}
.fc-progress-bar {
  height: 3px;
  background: rgba(255, 255, 255, 0.06);
  border-radius: 2px;
  margin-bottom: 6px;
}
.fc-progress-fill {
  height: 100%;
  background: linear-gradient(90deg, var(--primary), #00ff88);
  border-radius: 2px;
}
.fc-progress-est {
  font-size: 10px;
  color: var(--text-muted);
}
.nav-card {
  top: 12px;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 10px 16px;
}
.nav-arrow {
  font-size: 20px;
  color: #fff;
}
.nav-body {
  text-align: center;
}
.nav-dist {
  font-size: 14px;
  font-weight: 700;
  color: #fff;
}
.nav-hint {
  font-size: 10px;
  color: var(--text-muted);
  margin-top: 2px;
}
.ar-marker {
  position: absolute;
  z-index: 10;
}
.am-pin {
  width: 10px;
  height: 10px;
  border-radius: 50%;
  background: var(--primary);
  box-shadow: 0 0 8px var(--primary);
  margin: 0 auto 4px;
}
.am-label {
  background: rgba(0, 0, 0, 0.75);
  backdrop-filter: blur(6px);
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 6px;
  padding: 5px 8px;
  text-align: center;
  white-space: nowrap;
}
.am-title {
  font-size: 11px;
  color: #fff;
  font-weight: 500;
}
.am-sub {
  font-size: 9px;
  color: var(--text-muted);
  margin-top: 2px;
}
.ar-marker.blue .am-pin {
  background: #00d4ff;
  box-shadow: 0 0 8px #00d4ff;
}
.ar-marker.blue .am-label {
  border-color: rgba(0, 212, 255, 0.3);
}
.ar-marker.yellow .am-pin {
  background: #ffa502;
  box-shadow: 0 0 8px #ffa502;
}
.ar-marker.yellow .am-label {
  border-color: rgba(255, 165, 2, 0.3);
}
.ar-marker.red .am-pin {
  background: #ff4757;
  box-shadow: 0 0 8px #ff4757;
}
.ar-marker.red .am-label {
  border-color: rgba(255, 71, 87, 0.3);
}
.ar-ground-arrows {
  position: absolute;
  bottom: 28%;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 4px;
  z-index: 8;
}
.ga-arrow {
  width: 0;
  height: 0;
  border-left: 10px solid transparent;
  border-right: 10px solid transparent;
  border-bottom: 14px solid rgba(0, 212, 255, 0.6);
  filter: drop-shadow(0 0 6px rgba(0, 212, 255, 0.4));
  animation: gaPulse 1.5s ease-in-out infinite;
}
.ga-arrow:nth-child(2) {
  animation-delay: 0.3s;
  opacity: 0.8;
}
.ga-arrow:nth-child(3) {
  animation-delay: 0.6s;
  opacity: 0.5;
}
@keyframes gaPulse {
  0%,
  100% {
    transform: translateY(0);
    opacity: 0.5;
  }
  50% {
    transform: translateY(-4px);
    opacity: 1;
  }
}
.ga-dist {
  font-size: 12px;
  font-weight: 700;
  color: var(--primary);
  margin-top: 6px;
  text-shadow: 0 0 8px rgba(0, 212, 255, 0.5);
}
.ar-opacity-control {
  position: absolute;
  top: 12px;
  left: 12px;
  z-index: 10;
  background: rgba(10, 14, 23, 0.85);
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 10px;
  padding: 10px;
  width: 160px;
}
.opc-head {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 11px;
  color: var(--text-secondary);
  margin-bottom: 8px;
}
.opc-slider-wrap {
  display: flex;
  align-items: center;
  gap: 8px;
  cursor: pointer;
}
.opc-track {
  position: relative;
  flex: 1;
  height: 4px;
  background: rgba(255, 255, 255, 0.08);
  border-radius: 2px;
}
.opc-fill {
  position: absolute;
  left: 0;
  top: 0;
  height: 100%;
  background: var(--primary);
  border-radius: 2px;
}
.opc-thumb {
  position: absolute;
  top: 50%;
  transform: translate(-50%, -50%);
  width: 12px;
  height: 12px;
  background: #fff;
  border-radius: 50%;
  box-shadow: 0 0 6px rgba(0, 212, 255, 0.5);
  margin-left: -6px;
}
.opc-val {
  font-size: 11px;
  color: var(--primary);
  font-weight: 600;
  width: 32px;
  text-align: right;
  font-family: "SF Mono", monospace;
}
.opc-hint {
  font-size: 9px;
  color: var(--text-muted);
  margin-top: 6px;
}
.am-struct-label {
  background: rgba(0, 212, 255, 0.15);
  border: 1px solid rgba(0, 212, 255, 0.3);
  border-radius: 6px;
  padding: 4px 10px;
  font-size: 11px;
  color: #fff;
  white-space: nowrap;
  backdrop-filter: blur(4px);
}
.am-struct-sub {
  font-size: 9px;
  color: var(--primary);
  margin-top: 2px;
  text-align: center;
}
.ar-risk-zone {
  position: absolute;
  z-index: 9;
  background: rgba(255, 71, 87, 0.15);
  border: 1px dashed rgba(255, 71, 87, 0.4);
  border-radius: 50%;
  width: 80px;
  height: 60px;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 4px;
  font-size: 10px;
  color: #ff4757;
  animation: rzPulse 2s ease-in-out infinite;
}
@keyframes rzPulse {
  0%,
  100% {
    box-shadow: 0 0 10px rgba(255, 71, 87, 0.2);
  }
  50% {
    box-shadow: 0 0 20px rgba(255, 71, 87, 0.4);
  }
}
.ar-risk-layers {
  position: absolute;
  top: 12px;
  left: 12px;
  z-index: 10;
  background: rgba(10, 14, 23, 0.85);
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 10px;
  padding: 10px;
  width: 180px;
}
.rl-head {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 11px;
  color: var(--text-secondary);
  margin-bottom: 8px;
}
.rl-slider-wrap {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 8px;
  cursor: pointer;
}
.rl-track {
  position: relative;
  flex: 1;
  height: 4px;
  background: rgba(255, 255, 255, 0.08);
  border-radius: 2px;
}
.rl-fill {
  position: absolute;
  left: 0;
  top: 0;
  height: 100%;
  background: var(--danger);
  border-radius: 2px;
}
.rl-thumb {
  position: absolute;
  top: 50%;
  transform: translate(-50%, -50%);
  width: 12px;
  height: 12px;
  background: #fff;
  border-radius: 50%;
  box-shadow: 0 0 6px rgba(255, 71, 87, 0.5);
  margin-left: -6px;
}
.rl-opacity-val {
  font-size: 10px;
  color: var(--text-muted);
}
.rl-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 5px;
}
.rl-tag {
  display: flex;
  align-items: center;
  gap: 3px;
  padding: 3px 8px;
  border-radius: 12px;
  font-size: 10px;
  border: 1px solid rgba(255, 255, 255, 0.1);
  color: var(--text-muted);
  background: rgba(255, 255, 255, 0.03);
}
.rl-tag.active {
  border-color: var(--primary);
  color: var(--primary);
  background: rgba(0, 212, 255, 0.08);
}
.rl-tag-icon {
  font-size: 10px;
}
.ar-compass {
  position: absolute;
  top: 12px;
  left: 50%;
  transform: translateX(-50%);
  z-index: 8;
}
.compass-dial {
  width: 48px;
  height: 48px;
  border-radius: 50%;
  background: rgba(10, 14, 23, 0.7);
  border: 1px solid rgba(255, 255, 255, 0.1);
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
}
.compass-n {
  position: absolute;
  top: 3px;
  left: 50%;
  transform: translateX(-50%);
  font-size: 8px;
  color: #ff4757;
  font-weight: 700;
}
.compass-s {
  position: absolute;
  bottom: 3px;
  left: 50%;
  transform: translateX(-50%);
  font-size: 8px;
  color: var(--text-muted);
}
.compass-e {
  position: absolute;
  right: 3px;
  top: 50%;
  transform: translateY(-50%);
  font-size: 8px;
  color: var(--text-muted);
}
.compass-w {
  position: absolute;
  left: 3px;
  top: 50%;
  transform: translateY(-50%);
  font-size: 8px;
  color: var(--text-muted);
}
.compass-arrow {
  width: 0;
  height: 0;
  border-left: 5px solid transparent;
  border-right: 5px solid transparent;
  border-bottom: 12px solid #ff4757;
  filter: drop-shadow(0 0 4px rgba(255, 71, 87, 0.5));
}
.am-risk-label {
  display: flex;
  align-items: center;
  gap: 6px;
  background: rgba(0, 0, 0, 0.8);
  backdrop-filter: blur(6px);
  border-radius: 8px;
  padding: 6px 10px;
  white-space: nowrap;
}
.am-risk-icon {
  font-size: 16px;
}
.am-risk-body {
  text-align: left;
}
.am-risk-title {
  font-size: 11px;
  color: #fff;
  font-weight: 500;
}
.am-risk-sub {
  font-size: 9px;
  color: var(--text-muted);
  margin-top: 1px;
}
.ar-marker.risk.high .am-risk-label {
  border: 1px solid rgba(255, 71, 87, 0.4);
  box-shadow: 0 0 10px rgba(255, 71, 87, 0.2);
}
.ar-marker.risk.medium .am-risk-label {
  border: 1px solid rgba(255, 165, 2, 0.4);
  box-shadow: 0 0 10px rgba(255, 165, 2, 0.2);
}
.ar-marker.risk.high .am-risk-title {
  color: #ff4757;
}
.ar-marker.risk.medium .am-risk-title {
  color: #ffa502;
}
.ar-data-overlay {
  position: absolute;
  inset: 0;
  z-index: 10;
  display: flex;
  flex-direction: column;
  gap: 12px;
  padding: 16px;
  overflow-y: auto;
}
.data-card {
  background: rgba(10, 14, 23, 0.85);
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 12px;
  padding: 14px;
}
.data-head {
  font-size: 13px;
  color: #fff;
  font-weight: 600;
  margin-bottom: 12px;
  display: flex;
  align-items: center;
  gap: 6px;
}
.data-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 10px;
}
.data-item {
  background: rgba(255, 255, 255, 0.03);
  border: 1px solid rgba(255, 255, 255, 0.05);
  border-radius: 8px;
  padding: 10px;
  display: flex;
  flex-direction: column;
  gap: 4px;
}
.data-label {
  font-size: 10px;
  color: var(--text-muted);
}
.data-val {
  font-size: 18px;
  font-weight: 700;
  color: var(--primary);
  font-family: "SF Mono", monospace;
}
.data-val.warn {
  color: #ff4757;
}
.data-val small {
  font-size: 10px;
  font-weight: 400;
  color: var(--text-muted);
  margin-left: 2px;
}
.data-trend {
  font-size: 10px;
  color: var(--text-secondary);
}
.data-trend.warn {
  color: #ff4757;
}
.data-list {
  display: flex;
  flex-direction: column;
  gap: 6px;
}
.data-row {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 8px;
  background: rgba(255, 255, 255, 0.03);
  border-radius: 6px;
  font-size: 11px;
}
.dr-dot {
  width: 6px;
  height: 6px;
  border-radius: 50%;
  flex-shrink: 0;
}
.dr-dot.normal {
  background: #00ff88;
}
.dr-dot.warn {
  background: #ff4757;
}
.dr-name {
  flex: 1;
  color: var(--text-primary);
}
.dr-val {
  color: var(--primary);
  font-weight: 600;
  font-family: "SF Mono", monospace;
}
.dr-time {
  font-size: 9px;
  color: var(--text-muted);
}
.ar-right-tools {
  position: absolute;
  right: 10px;
  top: 50%;
  transform: translateY(-50%);
  display: flex;
  flex-direction: column;
  gap: 10px;
  z-index: 15;
}
.ar-tool {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 3px;
  width: 44px;
  padding: 8px 4px;
  background: rgba(10, 14, 23, 0.8);
  backdrop-filter: blur(8px);
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 10px;
  cursor: pointer;
  transition: all 0.2s;
}
.ar-tool:active {
  border-color: var(--border-active);
  background: rgba(0, 212, 255, 0.08);
}
.ar-tool-icon {
  font-size: 16px;
}
.ar-tool-label {
  font-size: 9px;
  color: var(--text-muted);
}
.ar-bottom-panel {
  flex-shrink: 0;
  z-index: 20;
  background: rgba(10, 14, 23, 0.92);
  backdrop-filter: blur(12px);
  border-top: 1px solid rgba(255, 255, 255, 0.06);
  padding: 12px 14px;
  display: flex;
  gap: 10px;
  overflow-x: auto;
}
.bp-col {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 6px;
  min-width: 0;
}
.bp-head {
  font-size: 11px;
  color: var(--text-secondary);
  font-weight: 500;
}
.bp-divider {
  width: 1px;
  background: rgba(255, 255, 255, 0.06);
  align-self: stretch;
}
.bp-progress {
  display: flex;
  justify-content: center;
}
.bp-pie {
  width: 60px;
  height: 60px;
}
.bp-stat {
  text-align: center;
}
.bp-stat-val {
  font-size: 12px;
  color: var(--primary);
  font-weight: 600;
}
.bp-stat-unit {
  font-size: 10px;
  color: var(--text-muted);
}
.bp-est {
  font-size: 9px;
  color: var(--text-muted);
}
.bp-status {
  display: flex;
  align-items: center;
  gap: 4px;
}
.bp-status-icon {
  font-size: 16px;
}
.bp-status-text {
  font-size: 14px;
  font-weight: 700;
}
.bp-status.safe .bp-status-text {
  color: #00ff88;
}
.bp-status.low .bp-status-text {
  color: #00ff88;
}
.bp-status.high .bp-status-text {
  color: #ff4757;
}
.bp-status-desc {
  font-size: 9px;
  color: var(--text-muted);
  text-align: center;
  line-height: 1.4;
}
.bp-risk-bar {
  display: flex;
  gap: 3px;
}
.bp-rb-item {
  width: 18px;
  height: 4px;
  border-radius: 2px;
  background: rgba(255, 255, 255, 0.06);
}
.bp-rb-item.low.active {
  background: #00ff88;
}
.bp-rb-item.medium {
  background: #ffa502;
}
.bp-rb-item.high {
  background: #ff4757;
}
.bp-rb-item.extreme {
  background: #ff0044;
}
.bp-risk-labels {
  display: flex;
  gap: 8px;
  font-size: 9px;
  color: var(--text-muted);
}
.bp-suggest-icon {
  font-size: 18px;
}
.bp-suggest-text {
  font-size: 9px;
  color: var(--text-muted);
  text-align: center;
  line-height: 1.4;
}
.bp-suggest-link {
  font-size: 10px;
  color: var(--primary);
  cursor: pointer;
}
.bp-risk-panel {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
  gap: 10px;
  width: 100%;
  align-items: start;
}
.bp-rp-left {
  display: flex;
  flex-direction: column;
  gap: 6px;
}
.bp-rp-legend-title {
  font-size: 10px;
  color: var(--text-muted);
}
.bp-rp-legend-bar {
  display: flex;
  height: 4px;
  border-radius: 2px;
  overflow: hidden;
}
.bp-rp-legend-bar span {
  flex: 1;
}
.lr-low {
  background: #00ff88;
}
.lr-medium {
  background: #ffa502;
}
.lr-high {
  background: #ff4757;
}
.lr-extreme {
  background: #ff0044;
}
.bp-rp-legend-labels {
  display: flex;
  justify-content: space-between;
  font-size: 9px;
  color: var(--text-muted);
}
.bp-rp-center {
  display: flex;
  flex-direction: column;
  gap: 6px;
}
.bp-rp-status {
  display: flex;
  align-items: center;
  gap: 6px;
}
.bp-rp-status.high .bp-rp-val {
  color: #ff4757;
}
.bp-rp-status.medium .bp-rp-val {
  color: #ffa502;
}
.bp-rp-icon {
  font-size: 20px;
}
.bp-rp-body {
  text-align: left;
}
.bp-rp-label {
  font-size: 9px;
  color: var(--text-muted);
}
.bp-rp-val {
  font-size: 16px;
  font-weight: 700;
}
.bp-rp-features {
  display: flex;
  flex-direction: column;
  gap: 4px;
}
.bp-rp-feat {
  display: flex;
  align-items: center;
  gap: 4px;
  font-size: 9px;
  color: var(--text-muted);
}
.feat-icon {
  font-size: 10px;
}
.bp-rp-right {
  display: flex;
  flex-direction: column;
  gap: 8px;
}
.bp-rp-stat {
  display: flex;
  flex-direction: column;
  gap: 2px;
}
.rp-stat-label {
  font-size: 9px;
  color: var(--text-muted);
}
.rp-stat-val {
  font-size: 12px;
  color: #fff;
  font-weight: 600;
}
.bp-rp-suggest {
  grid-column: 1 / -1;
  display: flex;
  align-items: center;
  gap: 10px;
  border-top: 1px solid rgba(255, 255, 255, 0.06);
  padding-top: 8px;
}
.bp-rp-suggest-title {
  font-size: 10px;
  color: var(--text-muted);
  flex-shrink: 0;
}
.bp-rp-suggest-text {
  flex: 1;
  font-size: 10px;
  color: var(--text-secondary);
  line-height: 1.4;
}
.bp-rp-report-btn {
  padding: 5px 14px;
  background: linear-gradient(135deg, var(--primary-dark), var(--primary));
  border: none;
  border-radius: 12px;
  color: #fff;
  font-size: 11px;
  font-weight: 600;
  cursor: pointer;
  box-shadow: 0 4px 12px rgba(0, 212, 255, 0.3);
  flex-shrink: 0;
}
.bp-data-panel {
  display: flex;
  gap: 10px;
  width: 100%;
}
.bp-data-col {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 6px;
  min-width: 0;
}
.bp-data-head {
  font-size: 11px;
  color: var(--text-secondary);
  font-weight: 500;
}
.bp-data-stat {
  display: flex;
  align-items: center;
  gap: 6px;
}
.bds-val {
  font-size: 18px;
  font-weight: 700;
  color: var(--primary);
  font-family: "SF Mono", monospace;
}
.bds-val.warn {
  color: #ff4757;
}
.bds-label {
  font-size: 10px;
  color: var(--text-muted);
}
.bp-trend-text {
  font-size: 10px;
  color: var(--text-secondary);
  line-height: 1.4;
}
.ar-action-bar {
  display: flex;
  justify-content: space-around;
  align-items: center;
  padding: 8px 12px;
  padding-bottom: max(8px, env(safe-area-inset-bottom));
  background: rgba(10, 14, 23, 0.95);
  z-index: 50;
  flex-shrink: 0;
  border-top: 1px solid rgba(255, 255, 255, 0.06);
  gap: 8px;
}
.ar-action {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 3px;
  flex: 1;
  padding: 6px 2px;
  border-radius: 10px;
  cursor: pointer;
  transition: all 0.2s;
  border: 1px solid rgba(255, 255, 255, 0.06);
  background: rgba(255, 255, 255, 0.02);
}
.ar-action:active {
  background: rgba(0, 212, 255, 0.05);
  border-color: rgba(0, 212, 255, 0.2);
}
.ar-action.highlight {
  background: linear-gradient(
    135deg,
    rgba(0, 212, 255, 0.2),
    rgba(0, 212, 255, 0.1)
  );
  border-color: var(--primary);
  box-shadow: 0 0 12px rgba(0, 212, 255, 0.2);
}
.aa-icon {
  font-size: 20px;
}
.aa-label {
  font-size: 10px;
  color: var(--text-secondary);
}
.ar-action.highlight .aa-label {
  color: var(--primary);
  font-weight: 600;
}
.map-popup :deep(.van-popup) {
  background: #0a0e17;
  overflow: hidden;
}
.map-popup-head {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 12px 16px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.06);
  background: rgba(10, 14, 23, 0.95);
  flex-shrink: 0;
}
.map-popup-title {
  font-size: 14px;
  color: #fff;
  font-weight: 600;
}
.map-popup-close {
  font-size: 16px;
  color: var(--text-muted);
  cursor: pointer;
}
.map-popup-scroll {
  width: 100%;
  height: calc(100% - 46px);
  overflow-y: auto;
  background: #0a0e17;
}

/* 统计卡片 */
.map-stats-row {
  display: flex;
  padding: 12px 10px;
  gap: 6px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.04);
}
.map-stat-item {
  flex: 1;
  text-align: center;
  padding: 8px 4px;
  background: rgba(255, 255, 255, 0.02);
  border-radius: 8px;
  border: 1px solid rgba(255, 255, 255, 0.04);
}
.map-stat-item.progress {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 6px;
  padding: 6px 4px;
}
.map-stat-label {
  font-size: 10px;
  color: var(--text-muted);
  margin-bottom: 4px;
}
.map-stat-val {
  font-size: 18px;
  font-weight: 700;
  color: #fff;
  line-height: 1;
}
.map-stat-val.danger {
  color: #ff4757;
}
.map-stat-val.warning {
  color: #ffa502;
}
.map-stat-unit {
  font-size: 10px;
  font-weight: 400;
  color: var(--text-muted);
  margin-left: 2px;
}
.map-stat-desc {
  font-size: 9px;
  color: var(--text-muted);
  margin-top: 3px;
}
.progress-mini-ring {
  position: relative;
  width: 36px;
  height: 36px;
  flex-shrink: 0;
}
.progress-mini-ring svg {
  width: 100%;
  height: 100%;
}
.progress-mini-text {
  position: absolute;
  inset: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 10px;
  font-weight: 700;
  color: #00d4ff;
}
.progress-mini-meta {
  text-align: left;
}
.progress-mini-label {
  font-size: 9px;
  color: var(--text-muted);
}
.progress-mini-time {
  font-size: 11px;
  font-weight: 600;
  color: #fff;
}

/* 地图区域 */
.map-popup-map-wrap {
  position: relative;
  width: 100%;
  height: 280px;
  background: #0a0e17;
}
.map-popup-body {
  width: 100%;
  height: 100%;
}

/* 图例 */
.map-popup-legend {
  position: absolute;
  top: 8px;
  left: 8px;
  display: flex;
  flex-direction: column;
  gap: 4px;
  padding: 8px 10px;
  background: rgba(10, 14, 23, 0.92);
  border-radius: 8px;
  border: 1px solid rgba(255, 255, 255, 0.06);
  z-index: 10;
}
.map-popup-legend .legend-title {
  font-size: 10px;
  font-weight: 600;
  color: #fff;
  margin-bottom: 2px;
}
.legend-row {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 9px;
  color: var(--text-secondary);
}
.legend-icon {
  display: inline-block;
  width: 10px;
  height: 2px;
  flex-shrink: 0;
}
.legend-icon.dot {
  width: 6px;
  height: 6px;
  border-radius: 50%;
}
.legend-icon.triangle {
  width: auto;
  height: auto;
  font-size: 8px;
  line-height: 1;
}
.legend-icon.circle {
  width: 7px;
  height: 7px;
  border-radius: 50%;
  border: 1.5px solid;
  background: transparent;
}
.legend-icon.hex {
  width: auto;
  height: auto;
  font-size: 9px;
  line-height: 1;
}

/* 右侧工具 */
.map-popup-tools {
  position: absolute;
  top: 8px;
  right: 8px;
  display: flex;
  flex-direction: column;
  gap: 4px;
  z-index: 10;
}
.tool-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  width: 36px;
  height: 36px;
  background: rgba(10, 14, 23, 0.92);
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 8px;
  cursor: pointer;
}
.tool-icon {
  font-size: 14px;
  line-height: 1;
}
.tool-label {
  font-size: 8px;
  color: var(--text-muted);
  margin-top: 1px;
}

/* 指北针 */
.map-compass {
  position: absolute;
  top: 8px;
  right: 50px;
  width: 28px;
  height: 28px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: rgba(10, 14, 23, 0.9);
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 50%;
  z-index: 10;
}
.compass-arrow {
  width: 0;
  height: 0;
  border-left: 4px solid transparent;
  border-right: 4px solid transparent;
  border-bottom: 8px solid #ff4757;
  position: absolute;
  top: 3px;
}
.compass-n {
  font-size: 8px;
  color: #fff;
  font-weight: 700;
  margin-top: 6px;
}

/* 比例尺 */
.map-scale {
  position: absolute;
  bottom: 8px;
  left: 8px;
  font-size: 9px;
  color: var(--text-muted);
  background: rgba(10, 14, 23, 0.8);
  padding: 2px 6px;
  border-radius: 4px;
  z-index: 10;
}

/* 巡查记录 */
.map-popup-records {
  padding: 12px 16px;
  background: #0a0e17;
}
.records-head {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 12px;
  font-weight: 600;
  color: #fff;
  margin-bottom: 10px;
}
.records-more {
  font-size: 10px;
  color: var(--text-muted);
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 2px;
}
.records-list {
  display: flex;
  flex-direction: column;
  gap: 8px;
}
.record-item {
  display: flex;
  align-items: flex-start;
  gap: 10px;
  padding: 10px 12px;
  background: rgba(255, 255, 255, 0.02);
  border: 1px solid rgba(255, 255, 255, 0.04);
  border-radius: 10px;
}
.record-risk {
  font-size: 14px;
  flex-shrink: 0;
  margin-top: 2px;
}
.record-info {
  flex: 1;
  min-width: 0;
}
.record-title {
  font-size: 12px;
  font-weight: 600;
  color: #fff;
}
.record-desc {
  font-size: 10px;
  color: var(--text-muted);
  margin-top: 2px;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
.record-meta {
  text-align: right;
  flex-shrink: 0;
}
.record-time {
  font-size: 10px;
  color: var(--text-muted);
}
.record-user {
  font-size: 10px;
  color: var(--text-secondary);
  margin-top: 1px;
}
.record-status {
  font-size: 9px;
  padding: 2px 6px;
  border-radius: 4px;
  flex-shrink: 0;
  white-space: nowrap;
}
.record-status.reported {
  background: rgba(0, 212, 255, 0.1);
  color: #00d4ff;
  border: 1px solid rgba(0, 212, 255, 0.2);
}
.record-status.pending {
  background: rgba(255, 165, 2, 0.1);
  color: #ffa502;
  border: 1px solid rgba(255, 165, 2, 0.2);
}
.record-status.resolved {
  background: rgba(0, 255, 136, 0.1);
  color: #00ff88;
  border: 1px solid rgba(0, 255, 136, 0.2);
}
.record-arrow {
  flex-shrink: 0;
  margin-top: 4px;
}
</style>
