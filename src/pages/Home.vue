<script setup>
import { computed, onMounted, ref } from 'vue'
import {
  authState,
  getMyTrainingResults,
  getNetworkInfo
} from '../utils/authClient'

const trainingModules = [
  {
    step: '01',
    mode: 'learning',
    title: '基础学习',
    code: 'LRN',
    tag: '认识结构与位置',
    description: '建立盆底肌、痛点与勿触区域的完整解剖认知。',
    outcome: '适合首次使用与设备调试后进入'
  },
  {
    step: '02',
    mode: 'intensive',
    title: '准确性训练',
    code: 'ACC',
    tag: '单目标反复校准',
    description: '按系统目标完成痛点、肌群或勿触区域定位。',
    outcome: '每题三次机会，错误后显示标准答案'
  },
  {
    step: '03',
    mode: 'comprehensive',
    title: '全面性训练',
    code: 'CMP',
    tag: '完整检查流程',
    description: '覆盖 15 个痛点和 2 个勿触区域，并完成名称确认。',
    outcome: '实时显示已完成数量与遗漏项'
  },
  {
    step: '04',
    mode: 'exam',
    title: '模拟考场',
    code: 'EXM',
    tag: '综合能力测评',
    description: '随机完成书面判断与按压定位，考试中不提前显示答案。',
    outcome: '提交后输出分数、错题与误触记录'
  }
]

const preparationModules = [
  {
    title: '使用说明',
    code: 'DOC',
    description: '了解系统分区、训练顺序和设备准备要求。',
    to: '/begin'
  },
  {
    title: '理论知识',
    code: '3D',
    description: '通过 3D 模型查看肌肉、骨骼及其解剖信息。',
    to: '/theory'
  }
]

const toolModules = [
  {
    title: '设备校准',
    code: 'ADC',
    description: '检查电极分布、通道数值、静置基线、阈值与数据帧状态。',
    to: '/sensor',
    tag: '设备校准'
  },
  {
    title: '波形诊断与记录',
    code: 'SIG',
    description: '查看实时波形、通道记录并验证模型映射关系。',
    to: '/test',
    tag: '管理员诊断'
  }
]

const isAdmin = computed(() => authState.user?.role === 'admin')
const adminToolModules = [
  ...toolModules,
  {
    title: '用户管理',
    code: 'USR',
    description: '创建用户、调整角色、重置密码并查看管理员成绩记录。',
    to: '/admin',
    tag: '系统管理'
  }
]
const visibleToolModules = computed(() =>
  isAdmin.value
    ? adminToolModules
    : []
)

const lanAddresses = ref([])
const myTrainingResults = ref([])
const resultsLoading = ref(false)
const resultsError = ref('')
const selectedMistakeResult = ref(null)

const examResults = computed(() =>
  myTrainingResults.value
    .filter((result) => result.module === 'exam')
    .sort(
      (left, right) =>
        new Date(right.completedAt).getTime() -
        new Date(left.completedAt).getTime()
    )
)
const latestExamResult = computed(() => examResults.value[0] ?? null)
const examAverage = computed(() => {
  if (!examResults.value.length) return '—'
  const total = examResults.value.reduce(
    (sum, result) => sum + Number(result.score || 0),
    0
  )
  return Math.round((total / examResults.value.length) * 10) / 10
})
const examBest = computed(() => {
  if (!examResults.value.length) return '—'
  return Math.max(...examResults.value.map((result) => Number(result.score || 0)))
})
const selectedMistakeItems = computed(() =>
  selectedMistakeResult.value
    ? collectMistakes(selectedMistakeResult.value)
    : []
)

function collectMistakes(result) {
  const details = Array.isArray(result?.details) ? result.details : []
  const mistakes = []

  details.forEach((record, recordIndex) => {
    const target = [record.code, record.title].filter(Boolean).join(' ')
    if (!record.writtenCorrect) {
      mistakes.push({
        key: `${recordIndex}-written`,
        type: 'written',
        label: record.kind === 'noTouch' ? '勿触区答案错误' : '书面答案错误',
        expected: target || '未记录目标',
        actual: ''
      })
    }

    if (
      record.kind !== 'noTouch' &&
      record.pressureCorrect === false
    ) {
      const wrongPoints = Array.isArray(record.wrongPoints)
        ? record.wrongPoints.filter(Boolean)
        : []
      if (wrongPoints.length) {
        wrongPoints.forEach((actual, wrongIndex) => {
          mistakes.push({
            key: `${recordIndex}-pressure-${wrongIndex}`,
            type: 'pressure',
            label: '按压区域错误',
            expected: target || '未记录目标',
            actual
          })
        })
      } else {
        mistakes.push({
          key: `${recordIndex}-pressure-empty`,
          type: 'pressure',
          label: '按压区域错误',
          expected: target || '未记录目标',
          actual: '未检测到正确按压区域'
        })
      }
    }
  })

  if (!mistakes.length && Number(result?.wrongCount) > 0) {
    mistakes.push({
      key: 'summary',
      type: 'summary',
      label: '本次存在错题',
      expected: '该历史成绩未保存逐题详情',
      actual: ''
    })
  }
  return mistakes.sort((left, right) => {
    const order = { pressure: 0, written: 1, summary: 2 }
    return order[left.type] - order[right.type]
  })
}

function openMistakeDetails(result) {
  selectedMistakeResult.value = result
}

function closeMistakeDetails() {
  selectedMistakeResult.value = null
}

function formatResultDate(value) {
  if (!value) return '—'
  return new Date(value).toLocaleString('zh-CN', {
    year: 'numeric',
    month: '2-digit',
    day: '2-digit',
    hour: '2-digit',
    minute: '2-digit'
  })
}

function scoreTone(score) {
  const value = Number(score)
  if (value >= 85) return 'excellent'
  if (value >= 60) return 'pass'
  return 'weak'
}

async function loadMyResults() {
  resultsLoading.value = true
  resultsError.value = ''
  try {
    myTrainingResults.value = await getMyTrainingResults()
    selectedMistakeResult.value = null
  } catch (error) {
    resultsError.value = error.message
  } finally {
    resultsLoading.value = false
  }
}

onMounted(async () => {
  try {
    const info = await getNetworkInfo()
    lanAddresses.value = (info.addresses ?? []).map(
      (address) => `http://${address}:${info.ports.frontend}`
    )
  } catch {
    lanAddresses.value = []
  }
  if (!isAdmin.value) {
    await loadMyResults()
  }
})
</script>

<template>
  <div class="home-page">
    <section class="hero">
      <div class="hero-copy">
        <span class="eyebrow">MPPS PELVIC TRAINING WORKSPACE</span>
        <h1>盆底肌数字训练系统</h1>
        <p v-if="isAdmin">
          统一管理设备校准、波形诊断、理论模型、使用说明与用户权限，
          管理员账号不参与训练和模拟考场。
        </p>
        <p v-else>
          从解剖学习到准确性训练、全面性训练与模拟考核，
          按照统一路径完成盆底肌触诊能力培养。
        </p>
        <div v-if="isAdmin" class="hero-actions">
          <RouterLink to="/sensor" class="primary-action">
            设备校准
          </RouterLink>
          <RouterLink to="/test" class="secondary-action">
            波形诊断与记录
          </RouterLink>
        </div>
        <div v-else class="hero-actions">
          <RouterLink
            :to="{ path: '/training', query: { mode: 'learning' } }"
            class="primary-action"
          >
            开始基础学习
          </RouterLink>
          <RouterLink to="/begin" class="secondary-action">
            查看使用说明
          </RouterLink>
        </div>
        <div v-if="isAdmin" class="hero-badges">
          <span>设备管理</span>
          <span>波形诊断</span>
          <span>用户权限</span>
          <span>成绩数据库</span>
        </div>
        <div v-else class="hero-badges">
          <span>15 个痛点</span>
          <span>2 个勿触区域</span>
          <span>固定 3 V 量程</span>
          <span>文字提示模式</span>
        </div>
        <p v-if="lanAddresses.length" class="lan-address">
          局域网访问：
          <a :href="lanAddresses[0]" target="_blank" rel="noreferrer">
            {{ lanAddresses[0] }}
          </a>
        </p>
      </div>

      <aside class="workflow-summary">
        <div class="summary-heading">
          <span>{{ isAdmin ? '管理员工作路径' : '标准使用路径' }}</span>
          <strong>{{ isAdmin ? '系统维护入口' : '建议按顺序完成' }}</strong>
        </div>
        <ol v-if="isAdmin">
          <li>
            <b>01</b>
            <div>
              <strong>检查设备校准</strong>
              <small>确认串口、基线、阈值与 15 通道状态</small>
            </div>
          </li>
          <li>
            <b>02</b>
            <div>
              <strong>执行波形诊断</strong>
              <small>查看实时波形并记录通道信号</small>
            </div>
          </li>
          <li>
            <b>03</b>
            <div>
              <strong>维护理论与说明</strong>
              <small>查看解剖模型和系统使用方法</small>
            </div>
          </li>
          <li>
            <b>04</b>
            <div>
              <strong>管理用户与成绩</strong>
              <small>维护账号、权限和成绩记录</small>
            </div>
          </li>
        </ol>
        <ol v-else>
          <li>
            <b>01</b>
            <div>
              <strong>连接训练设备</strong>
              <small>选择串口，保持静置并采集训练基线</small>
            </div>
          </li>
          <li>
            <b>02</b>
            <div>
              <strong>完成基础学习</strong>
              <small>确认痛点、肌群和勿触区位置</small>
            </div>
          </li>
          <li>
            <b>03</b>
            <div>
              <strong>进入训练</strong>
              <small>先准确性，再全面性</small>
            </div>
          </li>
          <li>
            <b>04</b>
            <div>
              <strong>参加模拟考场</strong>
              <small>查看得分、错题和误触记录</small>
            </div>
          </li>
        </ol>
      </aside>
    </section>

    <section v-if="!isAdmin" class="exam-history-section">
      <header class="section-heading exam-history-heading">
        <div>
          <span>MY EXAM RESULTS</span>
          <h2>{{ authState.user?.displayName || '当前用户' }}的模拟考场成绩</h2>
        </div>
        <div class="exam-history-actions">
          <p>每次完成模拟考场后自动保存到数据库。</p>
          <button
            type="button"
            :disabled="resultsLoading"
            @click="loadMyResults"
          >
            {{ resultsLoading ? '读取中…' : '刷新成绩' }}
          </button>
        </div>
      </header>

      <p v-if="resultsError" class="exam-results-error">
        成绩读取失败：{{ resultsError }}
      </p>

      <div v-if="examResults.length" class="exam-result-overview">
        <article class="latest-exam-result">
          <span>最近一次</span>
          <strong :class="scoreTone(latestExamResult.score)">
            {{ latestExamResult.score }}
          </strong>
          <small>{{ formatResultDate(latestExamResult.completedAt) }}</small>
        </article>
        <article>
          <span>已参加次数</span>
          <strong>{{ examResults.length }}</strong>
          <small>当前账号累计</small>
        </article>
        <article>
          <span>平均成绩</span>
          <strong>{{ examAverage }}</strong>
          <small>全部模拟考场</small>
        </article>
        <article>
          <span>历史最好</span>
          <strong>{{ examBest }}</strong>
          <small>最高分</small>
        </article>
      </div>

      <div v-if="examResults.length" class="exam-result-list">
        <div
          v-for="(result, index) in examResults"
          :key="result.id"
          class="exam-result-row"
        >
          <article class="exam-result-item">
            <div class="exam-result-index">
              {{ String(examResults.length - index).padStart(2, '0') }}
            </div>
            <div class="exam-result-main">
              <div>
                <span>模拟考场</span>
                <strong>{{ formatResultDate(result.completedAt) }}</strong>
              </div>
              <div class="exam-result-counts">
                <span>正确 {{ result.correctCount }}</span>
                <span>错误 {{ result.wrongCount }}</span>
                <span>总题数 {{ result.totalCount }}</span>
              </div>
            </div>
            <strong class="exam-result-score" :class="scoreTone(result.score)">
              {{ result.score }} 分
            </strong>
          </article>

          <button
            type="button"
            class="exam-mistake-card"
            :class="{ clear: collectMistakes(result).length === 0 }"
            @click="openMistakeDetails(result)"
          >
            <span>错题集</span>
            <strong>
              {{
                collectMistakes(result).length
                  ? `${collectMistakes(result).length} 项`
                  : '本次无错题'
              }}
            </strong>
            <small>
              {{
                collectMistakes(result).length
                  ? '查看误按区域和错误答案'
                  : '查看本次答题结果'
              }}
            </small>
            <b>查看详情 →</b>
          </button>
        </div>
      </div>

      <div v-else-if="resultsLoading" class="exam-results-empty">
        正在读取当前用户的模拟考场成绩…
      </div>
      <div v-else class="exam-results-empty">
        <strong>还没有模拟考场成绩</strong>
        <span>完成一次模拟考场后，成绩会显示在这里。</span>
        <RouterLink :to="{ path: '/training', query: { mode: 'exam' } }">
          进入模拟考场
        </RouterLink>
      </div>
    </section>

    <Teleport to="body">
      <Transition name="mistake-modal">
        <section
          v-if="selectedMistakeResult"
          class="mistake-modal-backdrop"
          @click.self="closeMistakeDetails"
        >
          <article class="mistake-modal">
            <header>
              <div>
                <span>EXAM MISTAKE REVIEW</span>
                <h2>本次模拟考场错题集</h2>
                <p>
                  {{ formatResultDate(selectedMistakeResult.completedAt) }}
                  · 得分 {{ selectedMistakeResult.score }}
                </p>
              </div>
              <button
                type="button"
                aria-label="关闭错题集"
                @click="closeMistakeDetails"
              >
                ×
              </button>
            </header>

            <div v-if="selectedMistakeItems.length" class="mistake-list">
              <article
                v-for="mistake in selectedMistakeItems"
                :key="mistake.key"
                class="mistake-item"
                :class="mistake.type"
              >
                <span>{{ mistake.label }}</span>
                <div>
                  <p>
                    <b>目标区域</b>
                    {{ mistake.expected }}
                  </p>
                  <p v-if="mistake.actual">
                    <b>
                      {{
                        mistake.type === 'pressure'
                          ? '实际误按'
                          : '说明'
                      }}
                    </b>
                    {{ mistake.actual }}
                  </p>
                </div>
              </article>
            </div>
            <div v-else class="mistake-empty">
              本次模拟考场没有错题。
            </div>
          </article>
        </section>
      </Transition>
    </Teleport>

    <section v-if="!isAdmin" class="module-section">
      <header class="section-heading">
        <div>
          <span>01 · TRAINING PATH</span>
          <h2>训练与考核路径</h2>
        </div>
        <p>四个模块按能力递进组织，每次只聚焦当前训练目标。</p>
      </header>

      <div class="training-grid">
        <RouterLink
          v-for="module in trainingModules"
          :key="module.mode"
          :to="{ path: '/training', query: { mode: module.mode } }"
          class="training-card"
        >
          <div class="card-top">
            <span class="step-number">{{ module.step }}</span>
            <span class="card-tag">{{ module.tag }}</span>
          </div>
          <div class="module-code" aria-hidden="true">{{ module.code }}</div>
          <h3>{{ module.title }}</h3>
          <p>{{ module.description }}</p>
          <small>{{ module.outcome }}</small>
          <span class="card-action">进入模块 <b>→</b></span>
        </RouterLink>
      </div>
    </section>

    <section class="support-grid" :class="{ 'single-column': !isAdmin }">
      <article v-if="visibleToolModules.length" class="support-section">
        <header class="section-heading compact">
          <div>
            <span>02 · PREPARATION</span>
            <h2>{{ isAdmin ? '资料与说明' : '学习准备' }}</h2>
          </div>
        </header>
        <div class="compact-links">
          <RouterLink
            v-for="item in preparationModules"
            :key="item.to"
            :to="item.to"
            class="compact-link"
          >
            <span class="compact-icon" aria-hidden="true">{{ item.code }}</span>
            <div>
              <strong>{{ item.title }}</strong>
              <p>{{ item.description }}</p>
            </div>
            <b>→</b>
          </RouterLink>
        </div>
      </article>

      <article class="support-section">
        <header class="section-heading compact">
          <div>
            <span>03 · DEVICE TOOLS</span>
            <h2>{{ isAdmin ? '设备与系统管理' : '设备与信号工具' }}</h2>
          </div>
        </header>
        <div class="compact-links">
          <RouterLink
            v-for="item in visibleToolModules"
            :key="item.to"
            :to="item.to"
            class="compact-link"
          >
            <span class="compact-icon" aria-hidden="true">{{ item.code }}</span>
            <div>
              <strong>{{ item.title }}</strong>
              <p>{{ item.description }}</p>
            </div>
            <small>{{ item.tag }}</small>
          </RouterLink>
        </div>
      </article>
    </section>
  </div>
</template>

<style scoped>
.home-page {
  min-height: calc(100vh - 66px);
  padding: 24px clamp(18px, 3vw, 42px) 44px;
  overflow-x: hidden;
  color: #172839;
  background:
    radial-gradient(circle at 8% 4%, rgba(70, 191, 170, 0.12), transparent 25%),
    radial-gradient(circle at 92% 12%, rgba(81, 143, 219, 0.1), transparent 28%),
    #eef3f7;
}

.hero,
.exam-history-section,
.module-section,
.support-section {
  width: min(1420px, 100%);
  margin-inline: auto;
}

.hero {
  display: grid;
  grid-template-columns: minmax(0, 1.5fr) minmax(330px, 0.72fr);
  gap: 22px;
  padding: clamp(26px, 4vw, 46px);
  overflow: hidden;
  border-radius: 26px;
  color: #f5fbff;
  background:
    radial-gradient(circle at 82% 20%, rgba(64, 218, 186, 0.2), transparent 32%),
    linear-gradient(128deg, #0d2136, #174c5d);
  box-shadow: 0 22px 52px rgba(22, 51, 76, 0.18);
}

.eyebrow,
.section-heading span,
.summary-heading span {
  color: #5ce2c1;
  font-size: 11px;
  font-weight: 900;
  letter-spacing: 0.16em;
}

.hero h1 {
  margin: 10px 0 12px;
  font-size: clamp(34px, 4.2vw, 58px);
  line-height: 1.08;
  letter-spacing: -0.045em;
}

.hero-copy > p {
  max-width: 760px;
  margin: 0;
  color: #b8cfdd;
  font-size: 16px;
  line-height: 1.85;
}

.hero-copy,
.workflow-summary {
  min-width: 0;
}

.hero-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  margin-top: 24px;
}

.primary-action,
.secondary-action {
  display: inline-flex;
  align-items: center;
  min-height: 42px;
  padding: 0 18px;
  border-radius: 11px;
  font-size: 14px;
  font-weight: 800;
  text-decoration: none;
}

.primary-action {
  color: #07261f;
  background: #5ce2c1;
}

.secondary-action {
  color: #e5f1f8;
  border: 1px solid rgba(255, 255, 255, 0.18);
  background: rgba(255, 255, 255, 0.06);
}

.hero-badges {
  display: flex;
  flex-wrap: wrap;
  gap: 7px;
  margin-top: 20px;
}

.hero-badges span {
  padding: 6px 9px;
  border: 1px solid rgba(255, 255, 255, 0.12);
  border-radius: 999px;
  color: #acc4d3;
  background: rgba(255, 255, 255, 0.04);
  font-size: 11px;
}

.lan-address {
  margin: 13px 0 0;
  color: #9fb8c8;
  font-size: 11px;
}

.lan-address a {
  color: #68e0c4;
  text-decoration: none;
}

.workflow-summary {
  padding: 20px;
  border: 1px solid rgba(255, 255, 255, 0.13);
  border-radius: 19px;
  background: rgba(4, 20, 30, 0.28);
  backdrop-filter: blur(12px);
}

.summary-heading {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 14px;
}

.summary-heading strong {
  color: #dbeaef;
  font-size: 12px;
}

.workflow-summary ol {
  display: grid;
  gap: 8px;
  margin: 15px 0 0;
  padding: 0;
  list-style: none;
}

.workflow-summary li {
  display: grid;
  grid-template-columns: 32px 1fr;
  align-items: center;
  gap: 10px;
  padding: 9px 10px;
  border-radius: 11px;
  background: rgba(255, 255, 255, 0.055);
}

.workflow-summary li b {
  display: grid;
  place-items: center;
  width: 30px;
  height: 30px;
  border-radius: 9px;
  color: #062b24;
  background: #5ce2c1;
  font-size: 10px;
}

.workflow-summary li strong,
.workflow-summary li small {
  display: block;
}

.workflow-summary li strong {
  font-size: 13px;
}

.workflow-summary li small {
  margin-top: 2px;
  color: #97afbe;
  font-size: 11px;
  line-height: 1.45;
}

.exam-history-section {
  margin-top: 24px;
  padding: 20px;
  border: 1px solid rgba(49, 80, 109, 0.1);
  border-radius: 22px;
  background: rgba(255, 255, 255, 0.94);
  box-shadow: 0 14px 32px rgba(35, 62, 87, 0.08);
}

.exam-history-heading {
  align-items: center;
  margin-bottom: 14px;
}

.exam-history-actions {
  display: flex;
  align-items: center;
  gap: 12px;
}

.exam-history-actions p {
  margin: 0;
  color: #718598;
  font-size: 12px;
}

.exam-history-actions button {
  min-height: 36px;
  padding: 0 13px;
  border: 1px solid #cbdbe2;
  border-radius: 9px;
  color: #2d5d6c;
  background: #f4f8fa;
  font: inherit;
  font-size: 12px;
  font-weight: 800;
  cursor: pointer;
}

.exam-history-actions button:disabled {
  cursor: not-allowed;
  opacity: 0.55;
}

.exam-results-error {
  margin: 0 0 12px;
  padding: 10px 12px;
  border-radius: 9px;
  color: #99434c;
  background: #fff1f2;
  font-size: 12px;
}

.exam-result-overview {
  display: grid;
  grid-template-columns: 1.25fr repeat(3, minmax(0, 1fr));
  gap: 9px;
}

.exam-result-overview article {
  display: grid;
  align-content: center;
  gap: 3px;
  min-height: 98px;
  padding: 13px 15px;
  border: 1px solid #e1eaee;
  border-radius: 14px;
  background: #f7fafb;
}

.exam-result-overview article.latest-exam-result {
  color: #effcff;
  border-color: #1b5f6d;
  background: linear-gradient(135deg, #12384a, #1b6a70);
}

.exam-result-overview span,
.exam-result-overview small {
  color: #748897;
  font-size: 10px;
}

.latest-exam-result span,
.latest-exam-result small {
  color: #b9dbe0;
}

.exam-result-overview strong {
  color: #1b6f61;
  font-size: 27px;
  line-height: 1;
}

.latest-exam-result strong {
  color: #ffffff;
  font-size: 38px;
}

.exam-result-overview strong.weak,
.exam-result-score.weak {
  color: #b34a55;
}

.exam-result-overview strong.excellent,
.exam-result-score.excellent {
  color: #168a72;
}

.latest-exam-result strong.weak,
.latest-exam-result strong.excellent {
  color: #ffffff;
}

.exam-result-list {
  display: grid;
  grid-template-columns: 1fr;
  gap: 8px;
  margin-top: 10px;
}

.exam-result-row {
  display: grid;
  grid-template-columns: minmax(0, 1fr) minmax(230px, 0.36fr);
  gap: 8px;
}

.exam-result-item {
  display: grid;
  grid-template-columns: 38px minmax(0, 1fr) auto;
  align-items: center;
  gap: 11px;
  padding: 11px 12px;
  border: 1px solid #e2eaee;
  border-radius: 12px;
  background: #fbfcfd;
}

.exam-result-index {
  display: grid;
  place-items: center;
  width: 34px;
  height: 34px;
  border-radius: 10px;
  color: #1b806d;
  background: #e9f7f3;
  font-size: 11px;
  font-weight: 900;
}

.exam-result-main {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  min-width: 0;
}

.exam-result-main > div:first-child {
  display: grid;
  gap: 2px;
  min-width: 0;
}

.exam-result-main span {
  color: #738795;
  font-size: 9px;
}

.exam-result-main strong {
  overflow: hidden;
  color: #294454;
  font-size: 12px;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.exam-result-counts {
  display: flex;
  flex-wrap: wrap;
  justify-content: flex-end;
  gap: 5px;
}

.exam-result-counts span {
  padding: 3px 6px;
  border-radius: 999px;
  background: #edf3f5;
  white-space: nowrap;
}

.exam-result-score {
  color: #1b7e69;
  font-size: 17px;
  white-space: nowrap;
}

.exam-mistake-card {
  display: grid;
  align-content: center;
  justify-items: start;
  gap: 2px;
  padding: 10px 13px;
  border: 1px solid #e4c9cc;
  border-radius: 12px;
  color: #7f3841;
  background: #fff6f7;
  font: inherit;
  text-align: left;
  cursor: pointer;
  transition: border-color 0.18s ease, background 0.18s ease;
}

.exam-mistake-card:hover {
  border-color: #cf7e86;
  background: #fff0f2;
}

.exam-mistake-card.clear {
  color: #306b61;
  border-color: #c7dfd9;
  background: #f2faf7;
}

.exam-mistake-card span {
  font-size: 9px;
  font-weight: 900;
  letter-spacing: 0.1em;
}

.exam-mistake-card strong {
  font-size: 15px;
}

.exam-mistake-card small {
  color: currentColor;
  font-size: 9px;
  opacity: 0.78;
}

.exam-mistake-card b {
  margin-top: 4px;
  font-size: 10px;
}

.exam-results-empty {
  display: grid;
  min-height: 130px;
  place-items: center;
  gap: 5px;
  border: 1px dashed #cbdbdf;
  border-radius: 14px;
  color: #7b909c;
  font-size: 12px;
  text-align: center;
}

.exam-results-empty strong {
  color: #345365;
  font-size: 16px;
}

.exam-results-empty a {
  margin-top: 4px;
  color: #147965;
  font-weight: 800;
  text-decoration: none;
}

.mistake-modal-backdrop {
  position: fixed;
  inset: 0;
  z-index: 6000;
  display: grid;
  place-items: center;
  padding: 24px;
  background: rgba(8, 22, 34, 0.58);
  backdrop-filter: blur(5px);
}

.mistake-modal {
  width: min(760px, 100%);
  max-height: min(78vh, 760px);
  overflow: auto;
  border: 1px solid #d7e0e6;
  border-radius: 20px;
  background: #ffffff;
  box-shadow: 0 28px 80px rgba(8, 26, 39, 0.3);
}

.mistake-modal > header {
  position: sticky;
  top: 0;
  z-index: 2;
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 20px;
  padding: 20px 22px;
  border-bottom: 1px solid #e2e9ed;
  background: rgba(255, 255, 255, 0.97);
  backdrop-filter: blur(10px);
}

.mistake-modal header span {
  color: #338d7b;
  font-size: 10px;
  font-weight: 900;
  letter-spacing: 0.13em;
}

.mistake-modal h2 {
  margin: 5px 0 3px;
  color: #203b4b;
  font-size: 23px;
}

.mistake-modal header p {
  margin: 0;
  color: #748897;
  font-size: 11px;
}

.mistake-modal header button {
  display: grid;
  flex: none;
  width: 34px;
  height: 34px;
  place-items: center;
  border: 0;
  border-radius: 50%;
  color: #5c7180;
  background: #edf3f5;
  font-size: 22px;
  cursor: pointer;
}

.mistake-list {
  display: grid;
  gap: 8px;
  padding: 16px;
}

.mistake-item {
  display: grid;
  grid-template-columns: 105px minmax(0, 1fr);
  gap: 12px;
  padding: 12px 14px;
  border: 1px solid #ead7d9;
  border-radius: 12px;
  background: #fff8f8;
}

.mistake-item.written {
  border-color: #ecdabf;
  background: #fffaf1;
}

.mistake-item > span {
  color: #9e434c;
  font-size: 10px;
  font-weight: 900;
}

.mistake-item.written > span {
  color: #9a6b21;
}

.mistake-item > div {
  display: grid;
  gap: 5px;
}

.mistake-item p {
  margin: 0;
  color: #526a78;
  font-size: 12px;
  line-height: 1.55;
}

.mistake-item p b {
  margin-right: 7px;
  color: #314e5d;
}

.mistake-empty {
  display: grid;
  min-height: 180px;
  place-items: center;
  color: #687e8c;
  font-size: 13px;
}

.mistake-modal-enter-active,
.mistake-modal-leave-active {
  transition: opacity 0.18s ease;
}

.mistake-modal-enter-active .mistake-modal,
.mistake-modal-leave-active .mistake-modal {
  transition: transform 0.18s ease;
}

.mistake-modal-enter-from,
.mistake-modal-leave-to {
  opacity: 0;
}

.mistake-modal-enter-from .mistake-modal,
.mistake-modal-leave-to .mistake-modal {
  transform: translateY(10px) scale(0.985);
}

.module-section {
  margin-top: 28px;
}

.section-heading {
  display: flex;
  align-items: flex-end;
  justify-content: space-between;
  gap: 28px;
  margin-bottom: 14px;
  padding: 0 3px;
}

.section-heading span {
  color: #398e7c;
}

.section-heading h2 {
  margin: 5px 0 0;
  font-size: 29px;
  letter-spacing: -0.03em;
}

.section-heading p {
  max-width: 500px;
  margin: 0;
  color: #718598;
  font-size: 13px;
  text-align: right;
}

.training-grid {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 12px;
}

.training-card {
  position: relative;
  display: flex;
  min-height: 300px;
  flex-direction: column;
  padding: 19px;
  overflow: hidden;
  border: 1px solid rgba(49, 80, 109, 0.1);
  border-radius: 19px;
  color: #1d3345;
  background: rgba(255, 255, 255, 0.95);
  box-shadow: 0 13px 30px rgba(35, 62, 87, 0.08);
  text-decoration: none;
  transition: transform 0.2s ease, border-color 0.2s ease, box-shadow 0.2s ease;
}

.training-card::after {
  position: absolute;
  right: -42px;
  bottom: -50px;
  width: 140px;
  height: 140px;
  border-radius: 50%;
  background: radial-gradient(circle, rgba(88, 220, 189, 0.16), transparent 68%);
  content: "";
}

.training-card:hover {
  z-index: 2;
  border-color: rgba(49, 185, 155, 0.45);
  box-shadow: 0 20px 42px rgba(31, 77, 90, 0.14);
  transform: translateY(-4px);
}

.card-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
}

.step-number {
  color: #15927a;
  font-size: 12px;
  font-weight: 900;
  letter-spacing: 0.1em;
}

.card-tag {
  padding: 5px 7px;
  border-radius: 999px;
  color: #557083;
  background: #edf3f6;
  font-size: 11px;
  font-weight: 800;
}

.module-code {
  display: grid;
  place-items: center;
  width: 54px;
  height: 35px;
  margin-top: 22px;
  border: 1px solid #cfe1df;
  border-radius: 7px;
  color: #1b7164;
  background: #edf7f4;
  font-family: "Cascadia Code", Consolas, monospace;
  font-size: 12px;
  font-weight: 900;
  letter-spacing: 0.08em;
}

.training-card h3 {
  margin: 13px 0 7px;
  font-size: 22px;
}

.training-card p {
  margin: 0;
  color: #607689;
  font-size: 13px;
  line-height: 1.7;
}

.training-card > small {
  margin-top: 10px;
  color: #8a9cab;
  font-size: 11px;
  line-height: 1.6;
}

.card-action {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-top: auto;
  padding-top: 17px;
  color: #137f6b;
  font-size: 12px;
  font-weight: 900;
}

.card-action b {
  font-size: 16px;
}

.support-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 16px;
  width: min(1420px, 100%);
  margin: 28px auto 0;
}

.support-grid.single-column {
  grid-template-columns: 1fr;
}

.support-section {
  padding: 19px;
  border: 1px solid rgba(49, 80, 109, 0.1);
  border-radius: 20px;
  background: rgba(255, 255, 255, 0.9);
  box-shadow: 0 12px 28px rgba(35, 62, 87, 0.07);
}

.section-heading.compact {
  align-items: flex-start;
  margin-bottom: 12px;
}

.section-heading.compact h2 {
  font-size: 22px;
}

.compact-links {
  display: grid;
  gap: 8px;
}

.compact-link {
  display: grid;
  grid-template-columns: 42px minmax(0, 1fr) auto;
  align-items: center;
  gap: 11px;
  padding: 11px;
  border: 1px solid #e4ebf0;
  border-radius: 13px;
  color: #263c4e;
  background: #f8fafb;
  text-decoration: none;
  transition: border-color 0.18s ease, background 0.18s ease;
}

.compact-link:hover {
  border-color: #99ddcc;
  background: #f1fbf8;
}

.compact-icon {
  display: grid;
  place-items: center;
  width: 42px;
  height: 42px;
  border-radius: 12px;
  background: #e8f2f3;
  font-family: "Cascadia Code", Consolas, monospace;
  font-size: 10px;
  font-weight: 900;
  letter-spacing: 0.04em;
}

.compact-link strong {
  font-size: 14px;
}

.compact-link p {
  margin: 3px 0 0;
  color: #718496;
  font-size: 11px;
  line-height: 1.55;
}

.compact-link > b,
.compact-link > small {
  color: #168b73;
  font-size: 11px;
  white-space: nowrap;
}

@media (max-width: 1180px) {
  .hero {
    grid-template-columns: minmax(0, 1fr);
  }

  .training-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  .exam-result-overview {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  .exam-result-list {
    grid-template-columns: 1fr;
  }

  .exam-result-row {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 760px) {
  .home-page {
    padding: 14px;
  }

  .hero {
    padding: 24px 20px;
    border-radius: 20px;
  }

  .hero h1 {
    font-size: 36px;
  }

  .summary-heading {
    align-items: flex-start;
    flex-direction: column;
    gap: 4px;
  }

  .training-grid,
  .support-grid {
    grid-template-columns: 1fr;
  }

  .section-heading {
    align-items: flex-start;
    flex-direction: column;
  }

  .section-heading p {
    text-align: left;
  }

  .exam-history-heading,
  .exam-history-actions {
    align-items: flex-start;
    flex-direction: column;
  }

  .exam-result-overview {
    grid-template-columns: 1fr;
  }

  .exam-result-main {
    align-items: flex-start;
    flex-direction: column;
  }

  .exam-result-counts {
    justify-content: flex-start;
  }

  .mistake-modal-backdrop {
    padding: 12px;
  }

  .mistake-item {
    grid-template-columns: 1fr;
  }
}
</style>
