<template>
  <div>
    <div class="page-head">
      <div>
        <h2>参与情况</h2>
        <p class="sub muted">按人汇总当月打卡、会议、任务、素材与考评，零参与沉底显示</p>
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
            @change="load"
          />
        </div>
        <div>
          <label class="muted" style="margin-right:8px;">姓名</label>
          <el-input v-model="keyword" clearable placeholder="筛选姓名" style="width:160px" />
        </div>
      </div>
      <div class="muted">
        成员 <span class="total-count">{{ data.memberCount }}</span> 人 ·
        本月零参与 <span class="total-count" :style="{ color: data.idleCount ? '#e6a23c' : '' }">{{ data.idleCount }}</span> 人
      </div>
    </div>

    <div class="surface-card" style="padding: 0; overflow: hidden;" v-loading="loading">
      <el-table
        :data="rows"
        :row-class-name="rowClass"
        size="small"
        border
        empty-text="该月暂无可统计成员"
        :header-cell-style="{ background: '#f8fafc' }"
      >
        <el-table-column label="姓名" width="130" fixed="left">
          <template #default="{ row }">
            <span style="font-weight: 500;">{{ row.name }}</span>
            <el-tag v-if="row.idle" size="small" type="warning" effect="plain" style="margin-left: 6px;">未参与</el-tag>
          </template>
        </el-table-column>
        <el-table-column prop="deptName" label="部门" width="110" />
        <el-table-column label="打卡" width="80" align="center">
          <template #default="{ row }">{{ row.checkinDays }} 天</template>
        </el-table-column>
        <el-table-column label="会议（到/迟/假/缺）" width="170" align="center">
          <template #default="{ row }">
            <span style="color:#67c23a;">{{ row.meetingPresent }}</span>
            <span class="muted"> / </span>
            <span style="color:#e6a23c;">{{ row.meetingLate }}</span>
            <span class="muted"> / </span>
            <span class="muted">{{ row.meetingLeave }}</span>
            <span class="muted"> / </span>
            <span style="color:#f56c6c;">{{ row.meetingAbsent }}</span>
          </template>
        </el-table-column>
        <el-table-column label="任务（参与/缺席）" width="150" align="center">
          <template #default="{ row }">
            <span style="color:#67c23a;">{{ row.taskAttended }}</span>
            <span class="muted"> / </span>
            <span style="color:#f56c6c;">{{ row.taskAbsent }}</span>
          </template>
        </el-table-column>
        <el-table-column label="素材" width="80" align="center">
          <template #default="{ row }">{{ row.materialCount }} 个</template>
        </el-table-column>
        <el-table-column label="当月考评" width="130" align="center">
          <template #default="{ row }">
            <template v-if="row.evaluated">
              <el-tag size="small" :type="getEvalLevelType(row.level)" effect="plain">{{ getEvalLevelLabel(row.level) }}</el-tag>
              <span style="margin-left: 6px;">{{ row.evalTotal }}</span>
            </template>
            <span v-else class="muted">未发布</span>
          </template>
        </el-table-column>
        <el-table-column label="最近参与" width="120" align="center">
          <template #default="{ row }">
            <span :class="{ muted: !row.lastActiveDate }">{{ row.lastActiveDate || '从未参与' }}</span>
          </template>
        </el-table-column>
      </el-table>
    </div>

    <p class="muted" style="font-size: 12px; margin-top: 10px;">
      口径：打卡为已打卡记录；会议「到/迟」计入参与，「假/缺」不计；任务仅统计已确认报名，参与以点名结果为准；素材为未删除的上传记录；考评取当月已发布结果。
    </p>
  </div>
</template>

<script setup>
import { computed, onMounted, ref } from 'vue'
import { adminApi } from '@/api'
import { getEvalLevelLabel, getEvalLevelType } from '@/utils/dict'
import { useDelayedLoading } from '@/utils/loading'

const loading = useDelayedLoading()
const month = ref(new Date().toISOString().slice(0, 7))
const keyword = ref('')
const data = ref({ month: '', memberCount: 0, idleCount: 0, rows: [] })

const rows = computed(() => {
  const kw = keyword.value.trim()
  if (!kw) return data.value.rows
  return data.value.rows.filter(r => (r.name || '').includes(kw))
})

function rowClass({ row }) {
  return row.idle ? 'idle-row' : ''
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

onMounted(load)
</script>

<style scoped>
.idle-row :deep(td) {
  background: #fffbf3;
}
</style>
