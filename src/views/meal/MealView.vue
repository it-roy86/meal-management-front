<template>
  <div class="meal-view-container">

    <!-- 헤더 -->
    <div class="header">
      <div class="header-left">
        <button class="btn-home" @click="$router.push('/dashboard')">🏠 홈</button>
        <h2>📋 식사 현황 조회</h2>
      </div>
    </div>

    <!-- 검색 조건 -->
    <div class="search-card">
      <div class="search-row">

        <!-- 시작일 -->
        <div class="search-item">
          <label>시작일</label>
          <input type="date" v-model="search.startDate" />
        </div>

        <!-- 종료일 -->
        <div class="search-item">
          <label>종료일</label>
          <input type="date" v-model="search.endDate" />
        </div>

        <!-- 회사 선택 (ADMIN만 보임) -->
        <div class="search-item" v-if="role === 'ADMIN'">
          <label>회사</label>
          <select v-model="search.companyId">
            <option value="">전체</option>
            <option v-for="company in companies" :key="company.id" :value="company.id">
              {{ company.companyName }}
            </option>
          </select>
        </div>

        <button class="btn-search" @click="loadMealRecords">조회</button>
      </div>
    </div>

    <!-- 조회 결과 테이블 -->
    <div class="result-card">
      <div class="result-header">
        <h3>조회 결과</h3>
        <span class="total-badge">총 {{ mealRecords.length }}건</span>
        <button
            class="btn-excel"
            :disabled="mealRecords.length === 0 || downloading"
            @click="downloadExcel"
        >
          <!-- 스프레드시트 + 다운로드 화살표 아이콘 (공식 Excel 로고는 상표 문제로 쓰지 않고 직접 그림) -->
          <svg
              class="icon-excel"
              viewBox="0 0 24 24"
              fill="none"
              stroke="currentColor"
              stroke-width="2"
              stroke-linecap="round"
              stroke-linejoin="round"
              aria-hidden="true"
          >
            <!-- 시트 외곽 (오른쪽 아래는 화살표 자리로 비워둠) -->
            <path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h5" />
            <path d="M14 2v4a2 2 0 0 0 2 2h4" />
            <path d="M20 8v3" />
            <!-- 표 격자 (2x2 셀) -->
            <rect x="7" y="11" width="7" height="7" rx="1" />
            <path d="M7 14.5h7M10.5 11v7" />
            <!-- 다운로드 화살표 -->
            <path d="M18 14v7M15.5 18.5 18 21l2.5-2.5" />
          </svg>
          <span>{{ downloading ? '다운로드 중...' : '엑셀 다운로드' }}</span>
        </button>
      </div>

      <table class="table">
        <thead>
        <tr>
          <th>날짜</th>
          <th>회사명</th>
          <th>팀명</th>
          <th>중식 인원</th>
          <th>석식 인원</th>
          <th>총 인원</th>
          <th>합계 금액</th>
          <th v-if="role === 'ADMIN'">관리</th>
        </tr>
        </thead>
        <tbody>
        <tr v-for="record in mealRecords" :key="record.id">
          <td>{{ record.recordDate }}</td>
          <td>{{ record.companyName }}</td>
          <td>{{ record.teamName }}</td>
          <td>{{ record.lunchCount }}명</td>
          <td>{{ record.dinnerCount }}명</td>
          <td>{{ record.totalCount }}명</td>
          <td>{{ record.totalAmount?.toLocaleString() }}원</td>
          <td v-if="role === 'ADMIN'">
            <div class="record-actions">
              <button class="btn-edit-record" @click="openEditModal(record)">✏️ 수정</button>
              <button class="btn-delete-record" @click="deleteMealRecord(record)">🗑️ 삭제</button>
            </div>
          </td>
        </tr>
        <tr v-if="mealRecords.length === 0">
          <td colspan="8" class="empty">조회된 데이터가 없습니다.</td>
        </tr>
        </tbody>
      </table>

      <!-- 모바일 카드 목록 -->
      <div class="mobile-list">
        <div class="mobile-record-card" v-for="record in mealRecords" :key="record.id">
          <div class="mobile-record-header">
            <span class="mobile-record-date">{{ record.recordDate }}</span>
            <span class="mobile-record-amount">{{ record.totalAmount?.toLocaleString() }}원</span>
          </div>
          <div class="mobile-record-body">
            <span class="mobile-record-company">🏢 {{ record.companyName }}</span>
            <span class="mobile-record-team">👥 {{ record.teamName }}</span>
          </div>
          <div class="mobile-record-footer">
            <div class="mobile-record-counts">
              <span>중식 {{ record.lunchCount }}명</span>
              <span>석식 {{ record.dinnerCount }}명</span>
              <span>총 {{ record.totalCount }}명</span>
            </div>
            <div class="record-actions" v-if="role === 'ADMIN'">
              <button class="btn-edit-record" @click="openEditModal(record)">✏️ 수정</button>
              <button class="btn-delete-record" @click="deleteMealRecord(record)">🗑️ 삭제</button>
            </div>
          </div>
        </div>
        <div v-if="mealRecords.length === 0" class="empty">조회된 데이터가 없습니다.</div>
      </div>

      <!-- 합계 -->
      <!-- 수정 모달 -->
      <div class="modal-overlay" v-if="showEditModal" @click.self="closeEditModal">
        <div class="modal">
          <h3>✏️ 식사 기록 수정</h3>

          <!-- 수정 불가 정보 (읽기 전용) -->
          <div class="modal-info">
            <div class="info-row">
              <span class="info-label">날짜</span>
              <span class="info-value">{{ editingRecord?.recordDate }}</span>
            </div>
            <div class="info-row">
              <span class="info-label">회사</span>
              <span class="info-value">{{ editingRecord?.companyName }}</span>
            </div>
            <div class="info-row">
              <span class="info-label">팀명</span>
              <span class="info-value">{{ editingRecord?.teamName }}</span>
            </div>
          </div>

          <div class="modal-divider"></div>

          <!-- 수정 가능 항목 -->
          <div class="form-group">
            <label>중식 인원</label>
            <div class="input-with-unit">
              <input
                  type="number"
                  v-model="editForm.lunchCount"
                  @focus="clearZero('lunchCount')"
                  @blur="restoreZero('lunchCount')"
                  min="0"
                  placeholder="0"
              />
              <span class="unit">명</span>
            </div>
          </div>
          <div class="form-group">
            <label>석식 인원</label>
            <div class="input-with-unit">
              <input
                  type="number"
                  v-model="editForm.dinnerCount"
                  @focus="clearZero('dinnerCount')"
                  @blur="restoreZero('dinnerCount')"
                  min="0"
                  placeholder="0"
              />
              <span class="unit">명</span>
            </div>
          </div>

          <div class="modal-buttons">
            <button class="btn-cancel" @click="closeEditModal">취소</button>
            <button class="btn-save" @click="updateMealRecord">저장</button>
          </div>
        </div>
      </div>
      <div class="summary" v-if="mealRecords.length > 0">
        <span>총 중식: {{ totalLunchCount }}명</span>
        <span>총 석식: {{ totalDinnerCount }}명</span>
        <span class="total-amount">총 금액: {{ totalAmount.toLocaleString() }}원</span>
      </div>
    </div>

  </div>
</template>

<script>
import api from '../../api/axios'
import { firstDayOfMonth, formatDate } from '../../utils/date'
import { parseFilename, saveBlob } from '../../utils/download'

export default {
  name: 'MealView',
  data() {
    return {
      // 현재 로그인한 역할
      role: localStorage.getItem('role'),

      // 검색 조건
      search: {
        // 이번 달 1일부터 오늘까지 기본값
        // (toISOString은 UTC 기준이라 한국 시간에서 하루 밀림 → utils/date 사용)
        startDate: firstDayOfMonth(),
        endDate: formatDate(),
        companyId: ''
      },

      // 회사 목록 (ADMIN용)
      companies: [],

      // 식사 기록 목록
      mealRecords: [],
      // 마지막으로 조회에 성공한 검색 조건
      // 엑셀은 화면에 보이는 결과와 같아야 해서, 입력칸의 현재 값이 아니라 이 값으로 받아요.
      lastSearchParams: null,
      // 엑셀 다운로드 중 여부 (중복 클릭 방지)
      downloading: false,
      // 수정 모달
      showEditModal: false,
      editingRecord: null,
      editForm: {
        lunchCount: 0,
        dinnerCount: 0
      }
    }
  },

  computed: {
    // 총 중식 인원
    totalLunchCount() {
      return this.mealRecords.reduce((sum, r) => sum + (r.lunchCount || 0), 0)
    },
    // 총 석식 인원
    totalDinnerCount() {
      return this.mealRecords.reduce((sum, r) => sum + (r.dinnerCount || 0), 0)
    },
    // 총 금액
    totalAmount() {
      return this.mealRecords.reduce((sum, r) => sum + (r.totalAmount || 0), 0)
    }
  },

  async mounted() {
    // ADMIN이면 회사 목록 불러오기
    if (this.role === 'ADMIN') {
      await this.loadCompanies()
    }
    // 화면 진입 시 이번 달 데이터 바로 조회
    await this.loadMealRecords()
  },

  methods: {
    /**
     * 수정 모달 인원 칸 선택 시 값이 0이면 비워서 바로 입력할 수 있게 해요.
     * (일일 식사 입력 화면과 같은 방식 — 기획설계서 26장)
     */
    clearZero(field) {
      if (Number(this.editForm[field]) === 0) {
        this.editForm[field] = null
      }
    },

    /**
     * 수정 모달 인원 칸에서 벗어날 때 아무것도 입력하지 않았으면 다시 0으로 채워요.
     */
    restoreZero(field) {
      if (this.editForm[field] === null || this.editForm[field] === '') {
        this.editForm[field] = 0
      }
    },

    /**
     * 회사 목록 조회 (ADMIN용)
     */
    async loadCompanies() {
      try {
        const response = await api.get('/api/companies')
        this.companies = response.data
      } catch (error) {
        console.error('회사 목록 조회 실패', error)
        alert('회사 목록을 불러오는데 실패했습니다.')
      }
    },

    /**
     * 식사 기록 조회
     * 날짜 범위 + 회사 조건으로 조회해요.
     */
    async loadMealRecords() {
      try {
        const params = {
          startDate: this.search.startDate,
          endDate: this.search.endDate
        }

        // ADMIN이고 회사를 선택했으면 회사 ID 추가
        if (this.role === 'ADMIN' && this.search.companyId) {
          params.companyId = this.search.companyId
        }

        const response = await api.get('/api/meal-records', { params })
        this.mealRecords = response.data
        this.lastSearchParams = params
      } catch (error) {
        console.error('식사 기록 조회 실패', error)
        alert('식사 기록을 불러오는데 실패했습니다.')
      }
    },

    /**
     * 엑셀 다운로드
     * GET /api/meal-records/excel (조회 API와 같은 파라미터)
     * 엑셀 파일은 백엔드가 만들어요 (추후 메일 발송 기능에서도 같은 파일을 첨부로 재사용하기 위해서예요).
     * 파일명은 백엔드가 Content-Disposition 헤더로 내려줘요.
     */
    async downloadExcel() {
      if (!this.lastSearchParams || this.downloading) return

      this.downloading = true
      try {
        const response = await api.get('/api/meal-records/excel', {
          params: this.lastSearchParams,
          responseType: 'blob'
        })
        const { startDate, endDate } = this.lastSearchParams
        const filename = parseFilename(
            response.headers['content-disposition'],
            `식대내역_${startDate}_${endDate}.xlsx`
        )
        saveBlob(response.data, filename)
      } catch (error) {
        console.error('엑셀 다운로드 실패', error)
        alert('엑셀 다운로드에 실패했습니다.')
      } finally {
        this.downloading = false
      }
    },
    /**
     * 수정 모달 열기
     * 선택한 식사 기록의 기존 데이터를 폼에 채워요.
     */
    openEditModal(record) {
      this.editingRecord = record
      this.editForm = {
        lunchCount: record.lunchCount,
        dinnerCount: record.dinnerCount
      }
      this.showEditModal = true
    },

    // 수정 모달 닫기
    closeEditModal() {
      this.showEditModal = false
      this.editingRecord = null
    },

    /**
     * 식사 기록 수정
     * PUT /api/meal-records/{id} API 호출
     * 저장 후 목록 새로고침
     */
    async updateMealRecord() {
      if (this.editForm.lunchCount < 0 || this.editForm.dinnerCount < 0) {
        alert('인원은 0명 이상이어야 해요.')
        return
      }
      try {
        await api.put(`/api/meal-records/${this.editingRecord.id}`, {
          lunchCount: this.editForm.lunchCount || 0,
          dinnerCount: this.editForm.dinnerCount || 0
        })
        alert('수정되었습니다!')
        this.closeEditModal()
        await this.loadMealRecords()
      } catch (error) {
        console.error('식사 기록 수정 실패', error)
        alert('수정에 실패했습니다.')
      }
    },

    /**
     * 식사 기록 삭제 (ADMIN 전용)
     * DELETE /api/meal-records/{id} API 호출
     * 되돌릴 수 없어서 어떤 기록인지 보여주고 한 번 더 확인받아요.
     */
    async deleteMealRecord(record) {
      const ok = confirm(
          '아래 식사 기록을 삭제할까요? 삭제하면 되돌릴 수 없어요.\n\n' +
          `${record.recordDate} / ${record.companyName} / ${record.teamName}\n` +
          `중식 ${record.lunchCount}명, 석식 ${record.dinnerCount}명`
      )
      if (!ok) return

      try {
        await api.delete(`/api/meal-records/${record.id}`)
        alert('삭제되었습니다.')
        await this.loadMealRecords()
      } catch (error) {
        console.error('식사 기록 삭제 실패', error)
        alert('삭제에 실패했습니다.')
      }
    }
  }
}
</script>

<style scoped>
.meal-view-container {
  padding: 30px;
  max-width: 1000px;
  margin: 0 auto;
}

.header {
  margin-bottom: 24px;
}

.header-left {
  display: flex;
  align-items: center;
  gap: 16px;
}

.header-left h2 {
  font-size: 24px;
  color: #333;
}

.btn-home {
  background: #f0f0f0;
  color: #333;
  border: none;
  padding: 8px 16px;
  border-radius: 6px;
  cursor: pointer;
  font-size: 14px;
}

.btn-home:hover { background: #e0e0e0; }

.search-card {
  background: white;
  border-radius: 10px;
  box-shadow: 0 2px 10px rgba(0,0,0,0.08);
  padding: 20px 24px;
  margin-bottom: 20px;
}

.search-row {
  display: flex;
  align-items: flex-end;
  gap: 16px;
  flex-wrap: wrap;
}

.search-item {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.search-item label {
  font-size: 13px;
  color: #555;
}

.search-item input,
.search-item select {
  padding: 8px 12px;
  border: 1px solid #ddd;
  border-radius: 6px;
  font-size: 14px;
}

.search-item input:focus,
.search-item select:focus {
  outline: none;
  border-color: #4a90e2;
}

.btn-search {
  background: #4a90e2;
  color: white;
  border: none;
  padding: 9px 24px;
  border-radius: 6px;
  cursor: pointer;
  font-size: 14px;
  height: 38px;
}

.btn-search:hover { background: #357abd; }

.result-card {
  background: white;
  border-radius: 10px;
  box-shadow: 0 2px 10px rgba(0,0,0,0.08);
  padding: 24px;
}

.result-header {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 16px;
}

.result-header h3 {
  font-size: 16px;
  color: #333;
}

.total-badge {
  background: #e8f4fd;
  color: #4a90e2;
  padding: 3px 10px;
  border-radius: 20px;
  font-size: 13px;
}

/* 엑셀 다운로드 버튼 - 조회 결과 헤더 오른쪽 끝 */
.btn-excel {
  margin-left: auto;
  display: inline-flex;
  align-items: center;
  gap: 6px;
  background: #217346;
  color: white;
  border: none;
  padding: 7px 14px;
  border-radius: 6px;
  cursor: pointer;
  font-size: 13px;
  white-space: nowrap;
}

.btn-excel:hover:not(:disabled) { background: #185c37; }

.icon-excel {
  width: 16px;
  height: 16px;
  flex-shrink: 0;
}

.btn-excel:disabled {
  background: #ccc;
  cursor: not-allowed;
}

.table {
  width: 100%;
  border-collapse: collapse;
}

.table th {
  background: #f8f9fa;
  padding: 12px;
  text-align: left;
  font-size: 14px;
  color: #555;
  border-bottom: 2px solid #eee;
}

.table td {
  padding: 12px;
  font-size: 14px;
  border-bottom: 1px solid #eee;
  color: #333;
}

.empty {
  text-align: center;
  color: #999;
  padding: 30px !important;
}

.summary {
  display: flex;
  justify-content: flex-end;
  gap: 24px;
  padding: 16px 12px 0;
  font-size: 14px;
  color: #555;
  border-top: 2px solid #eee;
  margin-top: 8px;
}

.total-amount {
  font-weight: bold;
  color: #333;
  font-size: 15px;
}

/* PC 화면에서 모바일 카드 숨기기 */
.mobile-list {
  display: none;
}

/* 숫자 입력 화살표 제거 (Chrome, Safari, Edge) */
input[type="number"]::-webkit-outer-spin-button,
input[type="number"]::-webkit-inner-spin-button {
  -webkit-appearance: none;
  margin: 0;
}

/* 숫자 입력 화살표 제거 (Firefox) */
input[type="number"] {
  -moz-appearance: textfield;
}

/* 수정 버튼 (PC 테이블 + 모바일 카드 공통) */
/* 수정/삭제 버튼 공통 크기
   이모지(✏️, 🗑️)마다 글자 폭/높이가 달라서 패딩만으로는 크기가 어긋나요 → 높이/최소 너비를 고정해요. */
.btn-edit-record,
.btn-delete-record {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 4px;
  box-sizing: border-box;
  height: 28px;
  min-width: 68px;
  padding: 0 10px;
  border-radius: 4px;
  cursor: pointer;
  font-size: 13px;
  line-height: 1;
  white-space: nowrap;
}

.btn-edit-record {
  background: #fff3e0;
  color: #e65100;
  border: 1px solid #e65100;
}

.btn-edit-record:hover {
  background: #e65100;
  color: white;
}

/* 삭제 버튼 (PC 테이블 + 모바일 카드 공통) */
.btn-delete-record {
  background: #ffebee;
  color: #c62828;
  border: 1px solid #c62828;
}

.btn-delete-record:hover {
  background: #c62828;
  color: white;
}

/* 수정/삭제 버튼 묶음 */
.record-actions {
  display: flex;
  gap: 6px;
}

/* 수정 모달 (PC/모바일 공통 — 모바일에서 달라지는 너비/여백만 아래 @media에 있음) */
.modal-overlay {
  position: fixed;
  top: 0; left: 0;
  width: 100%; height: 100%;
  background: rgba(0,0,0,0.4);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 1000;
}

.modal {
  background: white;
  padding: 30px;
  border-radius: 10px;
  width: 380px;
  box-shadow: 0 10px 30px rgba(0,0,0,0.2);
}

.modal h3 {
  margin-bottom: 20px;
  font-size: 18px;
  color: #333;
}

.modal-info {
  background: #f8f9fa;
  border-radius: 8px;
  padding: 14px;
  margin-bottom: 16px;
}

.info-row {
  display: flex;
  justify-content: space-between;
  padding: 4px 0;
  font-size: 14px;
}

.info-label {
  color: #888;
}

.info-value {
  color: #333;
  font-weight: 500;
}

.modal-divider {
  border-top: 1px solid #eee;
  margin-bottom: 16px;
}

.form-group {
  margin-bottom: 16px;
}

.form-group label {
  display: block;
  margin-bottom: 6px;
  font-size: 14px;
  color: #555;
}

.input-with-unit {
  display: flex;
  align-items: center;
  gap: 8px;
}

.input-with-unit input {
  flex: 1;
  padding: 10px;
  border: 1px solid #ddd;
  border-radius: 6px;
  font-size: 14px;
  text-align: right;
}

.input-with-unit input:focus {
  outline: none;
  border-color: #4a90e2;
}

.unit {
  font-size: 14px;
  color: #555;
}

.modal-buttons {
  display: flex;
  gap: 10px;
  justify-content: flex-end;
  margin-top: 20px;
}

.btn-cancel {
  background: #f0f0f0;
  color: #333;
  border: none;
  padding: 10px 20px;
  border-radius: 6px;
  cursor: pointer;
}

.btn-save {
  background: #4a90e2;
  color: white;
  border: none;
  padding: 10px 20px;
  border-radius: 6px;
  cursor: pointer;
}

.btn-save:hover { background: #357abd; }

/* 모바일 화면 대응 (768px 이하) */
@media (max-width: 768px) {

  .meal-view-container {
    padding: 16px;
  }

  /* 검색 조건 세로 정렬 */
  .search-card {
    padding: 16px;
  }

  .search-row {
    flex-direction: column;
    align-items: stretch;
  }

  .search-item input,
  .search-item select {
    width: 100%;
  }

  .btn-search {
    width: 100%;
    height: 42px;
  }

  /* 결과 카드 */
  .result-card {
    padding: 16px;
  }

  /* 테이블 숨기기 */
  .table {
    display: none;
  }

  /* 모바일 카드 목록 보이기 */
  .mobile-list {
    display: flex;
    flex-direction: column;
    gap: 10px;
  }

  .mobile-record-card {
    background: #f8f9fa;
    border-radius: 8px;
    padding: 14px;
    display: flex;
    flex-direction: column;
    gap: 8px;
  }

  /* 날짜 + 금액 */
  .mobile-record-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
  }

  .mobile-record-date {
    font-size: 13px;
    color: #888;
  }

  .mobile-record-amount {
    font-size: 15px;
    font-weight: bold;
    color: #4a90e2;
  }

  /* 회사명 + 팀명 */
  .mobile-record-body {
    display: flex;
    flex-direction: column;
    gap: 4px;
  }

  .mobile-record-company {
    font-size: 15px;
    font-weight: 500;
    color: #333;
  }

  .mobile-record-team {
    font-size: 13px;
    color: #555;
  }

  /* 인원 정보 + 수정 버튼 */
  .mobile-record-footer {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 12px;
    font-size: 12px;
    color: #888;
    border-top: 1px solid #eee;
    padding-top: 8px;
  }

  .mobile-record-counts {
    display: flex;
    gap: 12px;
    font-size: 12px;
    color: #888;
  }

  /* 합계 세로 정렬 */
  .summary {
    flex-direction: column;
    align-items: flex-end;
    gap: 8px;
  }

  /* 모바일 모달 */
  .modal {
    width: 90%;
    padding: 20px;
  }
}
</style>