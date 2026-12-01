<template>
  <div>
    <div class="page-head">
      <div>
        <h2>参与情况</h2>
        <p class="sub muted">按人汇总或按活动查看；参与度按会议与任务计算，打卡仅展示不计分</p>
      </div>
    </div>

    <div class="flex-between status-toolbar">
      <div class="status-filters">
        <div>
          <label class="muted" style="margin-right:8px;">月份</label>
          <el-date-picker
            v-model="month"
            type="month"
            value-format="YYYY-MM"
            :clearable="false"
            style="width:140px"
            @change="onMonthChange"
          />
        </div>
        <div>
          <label class="muted" style="margin-right:8px;">姓名</label>
          <el-input v-model="keyword" clearable placeholder="筛选姓名" style="width:150px" />
        </div>
      </div>
      <div class="view-switch">
        <span class="muted" style="margin-right:12px;">
          成员 <b class="total-count">{{ data.memberCount }}</b> 人 ·
          零参与 <b class="total-count" :style="{ color: data.idleCount ? '#e6a23c' : '' }">{{ data.idleCount }}</b> 人
        </span>
        <el-radio-group v-model="view" size="small" @change="onViewChange">
          <el-radio-button label="person">按人汇总</el-radio-button>
          <el-radio-button label="matrix">按活动</el-radio-button>
        </el-radio-group>
      </div>
    </div>

    <!-- ===== 视图一：按人汇总 ===== -->
    <div v-if="view === 'person'" class="surface-card" style="padding: 0; overflow: hidden;" v-loading="loading">
      <el-table
        :data="rows"
        :row-class-name="rowClass"
        size="small"
        border
        empty-text="该月暂无可统计成员"
        :header-cell-style="{ background: '#f8fafc' }"
      >
        <el-table-column type="index" label="#" width="46" align="center" fixed="left" />
        <el-table-column label="姓名" width="120" fixed="left">
          <template #default="{ row }">
            <span style="font-weight: 500;">{{ row.name }}</span>
            <el-tag v-if="row.idle" size="small" type="warning" effect="plain" style="margin-left: 6px;">未参与</el-tag>
          </template>
        </el-table-column>
        <el-table-column prop="deptName" label="部门" width="100" />
        <el-table-column label="参与度" width="150">
          <template #default="{ row }">
            <div class="meter">
              <el-progress
                :percentage="percent(row.score)"
                :stroke-width="6"
                :show-text="false"
                :color="Number(row.score) > 0 ? '#5b8fb9' : '#dcdfe6'"
                style="flex: 1;"
              />
              <span class="meter-num">{{ formatScore(row.score) }}</span>
            </div>
          </template>
        </el-table-column>
        <el-table-column label="打卡" width="76" align="center">
          <template #default="{ row }">
            <span v-if="Number(row.role) < 1">
              <span class="num">{{ row.checkinDays }}</span><span class="unit">天</span>
            </span>
            <span v-else class="na" title="部长/主任不参与打卡">／</span>
          </template>
        </el-table-column>
        <el-table-column label="会议 到/迟/假/缺" width="168" align="center">
          <template #default="{ row }">
            <span class="chip chip-green">{{ row.meetingPresent }}</span>
            <span class="chip chip-amber">{{ row.meetingLate }}</span>
            <span class="chip chip-gray">{{ row.meetingLeave }}</span>
            <span class="chip chip-red">{{ row.meetingAbsent }}</span>
          </template>
        </el-table-column>
        <el-table-column label="任务 报名/参与/缺席" width="168" align="center">
          <template #default="{ row }">
            <span class="chip chip-gray">{{ row.taskJoined }}</span>
            <span class="chip chip-green">{{ row.taskAttended }}</span>
            <span class="chip chip-red">{{ row.taskAbsent }}</span>
          </template>
        </el-table-column>
        <el-table-column label="素材" width="76" align="center">
          <template #default="{ row }">
            <span class="num">{{ row.materialCount }}</span><span class="unit">个</span>
          </template>
        </el-table-column>
        <el-table-column label="当月考评" width="124" align="center">
          <template #default="{ row }">
            <template v-if="row.evaluated">
              <el-tag size="small" :type="getEvalLevelType(row.level)" effect="plain">{{ getEvalLevelLabel(row.level) }}</el-tag>
              <span style="margin-left: 6px;">{{ row.evalTotal }}</span>
            </template>
            <span v-else class="muted">未发布</span>
          </template>
        </el-table-column>
        <el-table-column label="最近参与" width="110" align="center">
          <template #default="{ row }">
            <span :class="{ muted: !row.lastActiveDate }">{{ row.lastActiveDate || '从未参与' }}</span>
          </template>
        </el-table-column>
      </el-table>
    </div>

    <!-- ===== 视图二：按活动 ===== -->
    <div v-else class="surface-card" style="padding: 0; overflow: hidden;" v-loading="matrixLoading">
      <div v-if="!matrixLoading && !matrixActivities.length" class="matrix-empty muted">
        本月暂无会议与任务记录，无法生成活动视图；打卡等汇总数据可切回「按人汇总」查看。
      </div>
      <el-table
        v-else
        :data="groupedRows"
        size="small"
        border
        :span-method="spanMethod"
        :row-class-name="matrixRowClass"
        :header-cell-style="{ background: '#f8fafc' }"
        :cell-style="{ padding: '4px 0' }"
        @row-click="onMatrixRowClick"
      >
        <el-table-column :label="`姓名（${matrixColCount} 列）`" width="132">
          <template #header>
            <span>姓名 / 部门</span>
          </template>
          <template #default="{ row }">
            <div v-if="row.__group" class="g-head">
              <span class="g-toggle">{{ collapsed.has(row.deptName) ? '▸' : '▾' }}</span>
              <span class="g-name">{{ row.deptName }}</span>
              <span class="g-stats">{{ row.memberCount }} 人 · 均分 {{ row.avgScore }} · 零参与 {{ row.idleCount }}</span>
            </div>
            <span v-else class="m-name">{{ row.name }}</span>
          </template>
        </el-table-column>
        <el-table-column label="参与度" width="70" align="center">
          <template #default="{ row }">
            <span v-if="!row.__group" class="score">{{ formatScore(row.score) }}</span>
          </template>
        </el-table-column>
        <el-table-column label="打卡" width="56" align="center">
          <template #default="{ row }">
            <span v-if="row.__group"></span>
            <span v-else-if="Number(row.role) >= 1" class="na" title="部长/主任不参与打卡">／</span>
            <span v-else>{{ row.checkinDays }}</span>
          </template>
        </el-table-column>
        <el-table-column label="会议到" width="56" align="center">
          <template #default="{ row }">
            <span v-if="!row.__group" class="chip chip-green">{{ row.meetingPresent }}</span>
          </template>
        </el-table-column>
        <el-table-column label="会议迟" width="56" align="center">
          <template #default="{ row }">
            <span v-if="!row.__group" class="chip chip-amber">{{ row.meetingLate }}</span>
          </template>
        </el-table-column>
        <el-table-column label="任务参" width="60" align="center">
          <template #default="{ row }">
            <span v-if="!row.__group" class="chip chip-green">{{ row.taskAttended }}</span>
          </template>
        </el-table-column>

        <el-table-column
          v-for="act in matrixActivities"
          :key="act.key"
          :label="shortDate(act.time)"
          width="46"
          align="center"
        >
          <template #header>
            <el-tooltip :content="`${act.type === 'meeting' ? '会议' : '任务'}：${act.title}（${act.time}）`" placement="top">
              <div class="act-head">
                <span class="act-date">{{ shortDate(act.time) }}</span>
                <span class="act-type" :class="act.type === 'meeting' ? 'act-meeting' : 'act-task'">
                  {{ act.type === 'meeting' ? '会' : '任' }}
                </span>
              </div>
            </el-tooltip>
          </template>
          <template #default="{ row }">
            <span
              v-if="!row.__group && row.cells && row.cells[act.key]"
              class="mark"
              :style="markStyle(row.cells[act.key])"
              :title="markLabel(row.cells[act.key])"
            >{{ markText(row.cells[act.key]) }}</span>
          </template>
        </el-table-column>
      </el-table>
    </div>

    <p class="muted" style="font-size: 12px; margin-top: 10px;">
      口径：参与度 = 会议到场×2 + 会议迟到×1 + 任务实际参与×2 + 素材上传×0.5；打卡、请假、缺席、仅报名未参与不计分。
      部长与主任不参与打卡，显示「／」。点击成员行可查看其当月全部活动明细。
    </p>

    <!-- 成员活动明细 -->
    <el-drawer v-model="detailVisible" :title="detailRow ? `${detailRow.name} · ${detailRow.deptName}` : ''" size="420px">
      <template v-if="detailRow">
        <div class="d-summary">
          <span>参与度 <b>{{ formatScore(detailRow.score) }}</b></span>
          <span>会议到场 {{ detailRow.meetingPresent }} · 迟到 {{ detailRow.meetingLate }}</span>
          <span>任务参与 {{ detailRow.taskAttended }}</span>
          <span>素材 {{ detailRow.materialCount }}</span>
        </div>
        <div v-if="!detailActivities.length" class="muted" style="font-size:13px; padding: 12px 0;">当月没有会议或任务参与记录。</div>
        <div v-for="act in detailActivities" :key="act.key" class="d-item">
          <div class="d-main">
            <span class="act-type" :class="act.type === 'meeting' ? 'act-meeting' : 'act-task'">
              {{ act.type === 'meeting' ? '会' : '任' }}
            </span>
            <span class="d-title">{{ act.title }}</span>
          </div>
          <div class="d-meta">
            <span class="muted">{{ act.time }}</span>
            <span class="mark" :style="markStyle(act.status)">{{ markText(act.status) }}</span>
            <span class="muted" style="font-size:12px;">{{ markLabel(act.status) }}</span>
          </div>
        </div>
      </template>
    </el-drawer>
  </div>
</template>

<script setup>
import { computed, onMounted, ref } from 'vue'
import { adminApi } from '@/api'
import { getEvalLevelLabel, getEvalLevelType } from '@/utils/dict'
import { useDelayedLoading } from '@/utils/loading'

const loading = useDelayedLoading()
const matrixLoading = useDelayedLoading()

// 本地时区的当前月（不要用 toISOString，它按 UTC 取，月初凌晨会少一个月）
function localMonth() {
  const d = new Date()
  return `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, '0')}`
}

const month = ref(localMonth())
const keyword = ref('')
const view = ref('person')
const data = ref({ month: '', memberCount: 0, idleCount: 0, rows: [] })
const matrix = ref({ month: '', activities: [], rows: [] })

const collapsed = ref(new Set())
const detailVisible = ref(false)
const detailRow = ref(null)

const rows = computed(() => filterByName(data.value.rows))
const matrixActivities = computed(() => matrix.value.activities || [])
const matrixColCount = computed(() => 6 + matrixActivities.value.length)

// 部长/主任视角下按部门分组；同一部门成员相邻（后端已按部门排序）
const groupedRows = computed(() => {
  const map = new Map()
  for (const r of filterByName(matrix.value.rows)) {
    const key = r.deptName || '未分配部门'
    if (!map.has(key)) map.set(key, [])
    map.get(key).push(r)
  }
  const out = []
  for (const [dept, members] of map) {
    const total = members.reduce((s, m) => s + Number(m.score || 0), 0)
    out.push({
      __group: true,
      deptName: dept,
      memberCount: members.length,
      idleCount: members.filter(m => m.idle).length,
      avgScore: (members.length ? total / members.length : 0).toFixed(1)
    })
    if (!collapsed.value.has(dept)) {
      out.push(...members)
    }
  }
  return out
})

const detailActivities = computed(() => {
  const row = detailRow.value
  if (!row) return []
  return matrixActivities.value
    .filter(a => row.cells && row.cells[a.key])
    .map(a => ({ ...a, status: row.cells[a.key] }))
})

function filterByName(list) {
  const kw = keyword.value.trim()
  if (!kw) return list || []
  return (list || []).filter(r => (r.name || '').includes(kw))
}

// 参与度归一化：分母取当前数据权限范围内的最高分
const maxScore = computed(() => Math.max(1, ...(data.value.rows || []).map(r => Number(r.score || 0))))

function percent(score) {
  return Math.min(100, Math.round((Number(score || 0) / maxScore.value) * 100))
}

function formatScore(score) {
  const v = Number(score || 0)
  return Number.isInteger(v) ? String(v) : v.toFixed(1)
}

function rowClass({ row }) {
  return row.idle ? 'idle-row' : ''
}

function matrixRowClass({ row }) {
  if (row.__group) return 'group-row'
  return row.idle ? 'idle-row' : ''
}

// 部门分组行整行合并
function spanMethod({ row, columnIndex }) {
  if (row.__group) {
    return columnIndex === 0 ? { rowspan: 1, colspan: matrixColCount.value } : { rowspan: 0, colspan: 0 }
  }
  return { rowspan: 1, colspan: 1 }
}

function toggleGroup(dept) {
  const next = new Set(collapsed.value)
  if (next.has(dept)) next.delete(dept)
  else next.add(dept)
  collapsed.value = next
}

function onMatrixRowClick(row) {
  if (row.__group) {
    toggleGroup(row.deptName)
  } else {
    detailRow.value = row
    detailVisible.value = true
  }
}

function shortDate(time) {
  return (time || '').slice(5, 10) || '—'
}

const MARKS = {
  present: { text: '到', color: '#529b2e', bg: '#eaf5e3', label: '会议到场' },
  late: { text: '迟', color: '#b88230', bg: '#fdf3e3', label: '会议迟到' },
  leave: { text: '假', color: '#8a9099', bg: '#f1f3f5', label: '请假' },
  absent: { text: '缺', color: '#c45656', bg: '#fbeaea', label: '缺席' },
  attended: { text: '参', color: '#529b2e', bg: '#eaf5e3', label: '任务参与' }
}

function markText(status) {
  return (MARKS[status] || {}).text || ''
}

function markStyle(status) {
  const m = MARKS[status] || {}
  return { color: m.color, background: m.bg }
}

function markLabel(status) {
  return (MARKS[status] || {}).label || ''
}

async function load() {
  loading.value = true
  try {
    const res = await adminApi.participations(month.value)
    data.value = res || { month: month.value, memberCount: 0, idleCount: 0, rows: [] }
  } finally {
    loading.value = false
  }
}

async function loadMatrix() {
  matrixLoading.value = true
  try {
    const res = await adminApi.participationMatrix(month.value)
    matrix.value = res || { month: month.value, activities: [], rows: [] }
  } finally {
    matrixLoading.value = false
  }
}

function onViewChange(val) {
  if (val === 'matrix') loadMatrix()
}

function onMonthChange() {
  load()
  if (view.value === 'matrix') loadMatrix()
}

onMounted(async () => {
  // 默认月份取「最近有参与数据的月份」，避免月初打开时全是 0
  try {
    const m = await adminApi.participationDefaultMonth()
    if (typeof m === 'string' && /^\d{4}-\d{2}$/.test(m)) {
      month.value = m
    }
  } catch (e) {
    console.warn('获取默认月份失败，使用当前月', e)
  }
  load()
})
</script>

<style scoped>
.idle-row :deep(td) {
  background: #fffbf3;
}
.group-row :deep(td) {
  background: #f4f7fb;
  cursor: pointer;
}

.view-switch {
  display: flex;
  align-items: center;
}

.meter {
  display: flex;
  align-items: center;
  gap: 8px;
  padding-left: 4px;
}
.meter-num {
  width: 26px;
  text-align: right;
  font-size: 12px;
  color: var(--text-sub);
}

.num {
  font-weight: 600;
}
.unit {
  font-size: 12px;
  color: var(--text-sub);
  margin-left: 2px;
}

.na {
  color: #c0c4cc;
  font-size: 14px;
}

.chip {
  display: inline-block;
  min-width: 26px;
  padding: 1px 6px;
  margin: 0 2px;
  border-radius: 5px;
  font-size: 12px;
  font-weight: 600;
  line-height: 18px;
}
.chip-green { background: #eaf5e3; color: #529b2e; }
.chip-amber { background: #fdf3e3; color: #b88230; }
.chip-gray  { background: #f1f3f5; color: #8a9099; }
.chip-red   { background: #fbeaea; color: #c45656; }

.matrix-empty {
  padding: 48px 16px;
  text-align: center;
  font-size: 13px;
}

/* 部门分组行 */
.g-head {
  display: flex;
  align-items: center;
  gap: 6px;
  overflow: hidden;
}
.g-toggle {
  width: 12px;
  color: #8a9099;
  font-size: 12px;
}
.g-name {
  font-weight: 600;
}
.g-stats {
  font-size: 12px;
  color: var(--text-sub);
  white-space: nowrap;
}
.m-name {
  font-weight: 500;
}
.score {
  font-weight: 600;
}

/* 活动列：窄列，表头两行（日期 + 会/任），悬浮看全名 */
.act-head {
  display: flex;
  flex-direction: column;
  align-items: center;
  line-height: 1.2;
}
.act-date {
  font-size: 11px;
  color: var(--text-sub);
}
.act-type {
  display: inline-block;
  width: 16px;
  height: 16px;
  line-height: 16px;
  border-radius: 4px;
  font-size: 11px;
  text-align: center;
}
.act-meeting { background: #e8f0f8; color: #3f6f97; }
.act-task { background: #f0eef8; color: #5f5497; }

.mark {
  display: inline-block;
  width: 20px;
  height: 18px;
  line-height: 18px;
  border-radius: 5px;
  font-size: 11px;
  font-weight: 600;
}

/* 明细抽屉 */
.d-summary {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  padding: 10px 12px;
  background: #f8fafc;
  border-radius: 8px;
  font-size: 12px;
  color: var(--text-sub);
  margin-bottom: 12px;
}
.d-item {
  padding: 10px 0;
  border-bottom: 1px solid #eef2f6;
}
.d-main {
  display: flex;
  align-items: center;
  gap: 6px;
  margin-bottom: 4px;
}
.d-title {
  font-size: 13px;
  line-height: 1.4;
}
.d-meta {
  display: flex;
  align-items: center;
  gap: 8px;
  padding-left: 22px;
}
</style>
