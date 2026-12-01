<template>
  <div>
    <div class="page-head">
      <div>
        <h2>参与情况</h2>
        <p class="sub muted">按人汇总打卡、会议、任务、素材与考评；也可切换到活动视图逐场查看</p>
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
                :percentage="percent(row)"
                :stroke-width="6"
                :show-text="false"
                :color="row.idle ? '#dcdfe6' : '#5b8fb9'"
                style="flex: 1;"
              />
              <span class="meter-num">{{ row.idle ? 0 : score(row) }}</span>
            </div>
          </template>
        </el-table-column>
        <el-table-column label="打卡" width="76" align="center">
          <template #default="{ row }">
            <span class="num">{{ row.checkinDays }}</span><span class="unit">天</span>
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
        :data="matrixRows"
        size="small"
        border
        :header-cell-style="{ background: '#f8fafc' }"
        :cell-style="{ padding: '6px 0' }"
      >
        <el-table-column label="姓名" width="110" fixed="left">
          <template #default="{ row }">
            <span style="font-weight: 500;">{{ row.name }}</span>
          </template>
        </el-table-column>
        <el-table-column prop="deptName" label="部门" width="92" fixed="left" />
        <el-table-column label="打卡" width="72" align="center" fixed="left">
          <template #default="{ row }">
            <span class="num">{{ row.checkinDays }}</span><span class="unit">天</span>
          </template>
        </el-table-column>

        <el-table-column
          v-for="act in matrixActivities"
          :key="act.key"
          :label="act.title"
          width="118"
          align="center"
        >
          <template #header>
            <el-tooltip :content="`${act.title}（${act.time}）`" placement="top">
              <div class="act-head">
                <span class="act-type" :class="act.type === 'meeting' ? 'act-meeting' : 'act-task'">
                  {{ act.type === 'meeting' ? '会' : '任' }}
                </span>
                <span class="act-title">{{ act.title }}</span>
              </div>
            </el-tooltip>
          </template>
          <template #default="{ row }">
            <span
              v-if="row.cells[act.key]"
              class="mark"
              :style="markStyle(row.cells[act.key])"
              :title="markLabel(row.cells[act.key], act.type)"
            >{{ markText(row.cells[act.key], act.type) }}</span>
          </template>
        </el-table-column>
      </el-table>
    </div>

    <p class="muted" style="font-size: 12px; margin-top: 10px;">
      口径：打卡按天记录，因此在活动视图中单列展示，不拆到每场活动；会议「到/迟」计入参与，「假/缺」不计；任务仅统计已确认报名，参与以点名结果为准；素材为未删除的上传记录。
    </p>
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

const rows = computed(() => filterByName(data.value.rows))
const matrixRows = computed(() => filterByName(matrix.value.rows))
const matrixActivities = computed(() => matrix.value.activities || [])
const maxScore = computed(() => Math.max(1, ...(data.value.rows || []).map(score)))

function filterByName(list) {
  const kw = keyword.value.trim()
  if (!kw) return list || []
  return (list || []).filter(r => (r.name || '').includes(kw))
}

function score(row) {
  return Number(row.checkinDays || 0) + Number(row.meetingPresent || 0) + Number(row.meetingLate || 0)
    + Number(row.taskAttended || 0) + Number(row.materialCount || 0)
}

function percent(row) {
  return Math.min(100, Math.round((score(row) / maxScore.value) * 100))
}

function rowClass({ row }) {
  return row.idle ? 'idle-row' : ''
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
  width: 24px;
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

.act-head {
  display: flex;
  align-items: center;
  gap: 4px;
  overflow: hidden;
}
.act-type {
  flex: none;
  width: 16px;
  height: 16px;
  line-height: 16px;
  border-radius: 4px;
  font-size: 11px;
  text-align: center;
}
.act-meeting { background: #e8f0f8; color: #3f6f97; }
.act-task { background: #f0eef8; color: #5f5497; }
.act-title {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
  font-size: 12px;
}

.mark {
  display: inline-block;
  width: 22px;
  height: 20px;
  line-height: 20px;
  border-radius: 5px;
  font-size: 12px;
  font-weight: 600;
}
</style>
