<template>
  <div class="main-wrapper">
    <h2>📋 ระบบเช็คชื่อเข้าชั้นเรียน</h2>

    <!-- 1. การ์ดสรุปยอด -->
    <div class="summary-cards">
      <div class="card total">
        <span class="card-label">ทั้งหมด</span>
        <span class="card-value">{{ attendanceList.length }}</span>
      </div>
      <div class="card green">
        <span class="card-label">มาเรียน</span>
        <span class="card-value">{{ countByStatus('มาเรียน') }}</span>
      </div>
      <div class="card orange">
        <span class="card-label">สาย</span>
        <span class="card-value">{{ countByStatus('สาย') }}</span>
      </div>
      <div class="card red">
        <span class="card-label">ขาดเรียน</span>
        <span class="card-value">{{ countByStatus('ขาดเรียน') }}</span>
      </div>
    </div>

    <!-- 2. ฟอร์มกรอกข้อมูล -->
    <form @submit.prevent="addAttendance" class="form-card">
      <h3>➕ เพิ่มข้อมูลการเช็คชื่อ</h3>
      <div class="form-row">
        <div class="form-group flex-2">
          <label>ชื่อ - นามสกุล <span class="required">*</span></label>
          <input v-model.trim="form.fullName" type="text" placeholder="กรอกชื่อ-นามสกุล" required />
        </div>

        <div class="form-group flex-1">
          <label>สถานะ</label>
          <select v-model="form.status">
            <option value="มาเรียน">มาเรียน</option>
            <option value="สาย">สาย</option>
            <option value="ขาดเรียน">ขาดเรียน</option>
          </select>
        </div>
      </div>

      <div class="form-group">
        <label>หมายเหตุ</label>
        <input v-model.trim="form.note" type="text" placeholder="ระบุเหตุผล (ถ้ามี)" />
      </div>

      <button type="submit" class="btn-submit">บันทึกข้อมูล 💾</button>
    </form>

    <!-- 3. รายการและตัวกรอง -->
    <div class="list-container">
      <div class="list-header">
        <h3>รายการผู้เข้าร่วมชั้นเรียน ({{ filteredList.length }})</h3>
        
        <div class="filter-bar">
          <input 
            v-model="searchQuery" 
            type="text" 
            placeholder="🔍 ค้นหาชื่อ..." 
            class="search-input"
          />
          <select v-model="filterStatus" class="filter-select">
            <option value="ทั้งหมด">ทั้งหมด</option>
            <option value="มาเรียน">มาเรียน</option>
            <option value="สาย">สาย</option>
            <option value="ขาดเรียน">ขาดเรียน</option>
          </select>
        </div>
      </div>

      <!-- ตารางแสดงผล -->
      <div class="table-responsive" v-if="filteredList.length > 0">
        <table>
          <thead>
            <tr>
              <th style="width: 50px;">#</th>
              <th>ชื่อ-นามสกุล</th>
              <th style="width: 100px;">สถานะ</th>
              <th>หมายเหตุ</th>
              <th style="width: 80px; text-align: center;">จัดการ</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="(item, index) in filteredList" :key="item.id">
              <td>{{ index + 1 }}</td>
              <td class="font-semibold">{{ item.fullName }}</td>
              <td>
                <span :class="['badge', getBadgeClass(item.status)]">
                  {{ item.status }}
                </span>
              </td>
              <td class="text-subtle">{{ item.note || '-' }}</td>
              <td style="text-align: center;">
                <button @click="deleteItem(item.id)" class="btn-delete" title="ลบรายการ">
                  🗑️ ลบ
                </button>
              </td>
            </tr>
          </tbody>
        </table>
      </div>

      <div v-else class="empty-state">
        <p v-if="attendanceList.length === 0">📌 ยังไม่มีข้อมูลการเช็คชื่อในขณะนี้</p>
        <p v-else>🔍 ไม่พบข้อมูลที่ตรงกับการค้นหา</p>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, onMounted, watch } from 'vue'

interface AttendanceItem {
  id: number
  fullName: string
  status: string
  note: string
}

// State
const form = ref({
  fullName: '',
  status: 'มาเรียน',
  note: ''
})

const attendanceList = ref<AttendanceItem[]>([])
const searchQuery = ref('')
const filterStatus = ref('ทั้งหมด')

// LocalStorage
onMounted(() => {
  const savedData = localStorage.getItem('attendance_data')
  if (savedData) {
    attendanceList.value = JSON.parse(savedData)
  }
})

watch(attendanceList, (newList) => {
  localStorage.setItem('attendance_data', JSON.stringify(newList))
}, { deep: true })

// Computed
const filteredList = computed(() => {
  return attendanceList.value.filter(item => {
    const matchesSearch = item.fullName.toLowerCase().includes(searchQuery.value.toLowerCase())
    const matchesStatus = filterStatus.value === 'ทั้งหมด' || item.status === filterStatus.value
    return matchesSearch && matchesStatus
  })
})

// Methods
const addAttendance = () => {
  if (!form.value.fullName.trim()) return

  attendanceList.value.unshift({
    id: Date.now(),
    fullName: form.value.fullName,
    status: form.value.status,
    note: form.value.note
  })

  form.value.fullName = ''
  form.value.status = 'มาเรียน'
  form.value.note = ''
}

const deleteItem = (id: number) => {
  if (confirm('คุณต้องการลบรายการนี้ใช่หรือไม่?')) {
    attendanceList.value = attendanceList.value.filter(item => item.id !== id)
  }
}

const countByStatus = (status: string) => {
  return attendanceList.value.filter(item => item.status === status).length
}

const getBadgeClass = (status: string) => {
  switch (status) {
    case 'มาเรียน': return 'status-green'
    case 'สาย': return 'status-orange'
    case 'ขาดเรียน': return 'status-red'
    default: return ''
  }
}
</script>

<style scoped>
.main-wrapper {
  max-width: 800px;
  margin: 30px auto;
  padding: 24px;
  background-color: #f8fafc;
  border-radius: 16px;
  box-shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.05);
  font-family: system-ui, -apple-system, sans-serif;
  color: #334155;
}

h2 {
  margin-top: 0;
  margin-bottom: 20px;
  text-align: center;
  color: #0f172a;
}

.summary-cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(130px, 1fr));
  gap: 12px;
  margin-bottom: 24px;
}

.card {
  background: white;
  padding: 14px;
  border-radius: 10px;
  display: flex;
  flex-direction: column;
  align-items: center;
  border: 1px solid #e2e8f0;
}

.card-label {
  font-size: 13px;
  color: #64748b;
}

.card-value {
  font-size: 22px;
  font-weight: bold;
  margin-top: 4px;
}

.card.total .card-value { color: #3b82f6; }
.card.green .card-value { color: #22c55e; }
.card.orange .card-value { color: #f97316; }
.card.red .card-value { color: #ef4444; }

.form-card {
  background: white;
  padding: 20px;
  border-radius: 12px;
  margin-bottom: 24px;
  border: 1px solid #e2e8f0;
}

.form-card h3 {
  margin-top: 0;
  margin-bottom: 16px;
  font-size: 16px;
  color: #1e293b;
}

.form-row {
  display: flex;
  gap: 12px;
}

.flex-1 { flex: 1; }
.flex-2 { flex: 2; }

.form-group {
  margin-bottom: 14px;
}

label {
  display: block;
  font-size: 14px;
  font-weight: 600;
  margin-bottom: 6px;
}

.required {
  color: #ef4444;
}

input, select {
  width: 100%;
  padding: 10px 12px;
  border: 1px solid #cbd5e1;
  border-radius: 6px;
  box-sizing: border-box;
  font-size: 14px;
  outline: none;
  transition: border-color 0.2s;
}

input:focus, select:focus {
  border-color: #3b82f6;
  box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.1);
}

.btn-submit {
  width: 100%;
  padding: 12px;
  background-color: #22c55e;
  color: white;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  font-weight: 600;
  font-size: 15px;
  transition: background-color 0.2s;
}

.btn-submit:hover {
  background-color: #16a34a;
}

.list-container {
  background: white;
  padding: 20px;
  border-radius: 12px;
  border: 1px solid #e2e8f0;
}

.list-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 12px;
  margin-bottom: 16px;
}

.list-header h3 {
  margin: 0;
  font-size: 16px;
}

.filter-bar {
  display: flex;
  gap: 8px;
}

.search-input {
  width: 160px;
  padding: 6px 10px;
}

.filter-select {
  width: auto;
  padding: 6px 10px;
}

.table-responsive {
  overflow-x: auto;
}

table {
  width: 100%;
  border-collapse: collapse;
}

th, td {
  padding: 12px;
  border-bottom: 1px solid #f1f5f9;
  text-align: left;
  font-size: 14px;
}

th {
  background-color: #f8fafc;
  color: #475569;
  font-weight: 600;
}

.font-semibold { font-weight: 600; }
.text-subtle { color: #64748b; }

.badge {
  display: inline-block;
  padding: 4px 10px;
  border-radius: 20px;
  color: white;
  font-size: 12px;
  font-weight: 600;
  text-align: center;
}
.status-green { background-color: #22c55e; }
.status-orange { background-color: #f97316; }
.status-red { background-color: #ef4444; }

.btn-delete {
  background-color: #fee2e2;
  color: #ef4444;
  border: none;
  padding: 6px 10px;
  border-radius: 6px;
  cursor: pointer;
  font-size: 12px;
  transition: all 0.2s;
}

.btn-delete:hover {
  background-color: #ef4444;
  color: white;
}

.empty-state {
  text-align: center;
  padding: 30px 0;
  color: #94a3b8;
}

@media (max-width: 600px) {
  .form-row {
    flex-direction: column;
    gap: 0;
  }
  .list-header {
    flex-direction: column;
    align-items: stretch;
  }
  .filter-bar {
    flex-direction: column;
  }
  .search-input {
    width: 100%;
  }
}
</style>