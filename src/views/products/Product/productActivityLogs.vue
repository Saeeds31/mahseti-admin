<template>
    <div class="logs-page container mt-3 mt-md-4 px-2 px-md-3" v-if="checkPermission(['product_view'])">

        <!-- هدر و فیلترها -->
        <div class="card mb-2 header-card">
            <div class="card-header">
                <div
                    class="d-flex flex-column flex-sm-row justify-content-between align-items-stretch align-items-sm-center gap-2 mb-3">
                    <h3 class="mb-0 page-title">
                        <i class="bi bi-clock-history"></i>
                        <span>تاریخچه تغییرات محصولات</span>
                    </h3>
                    <router-link to="/products" class="btn btn-secondary back-btn">
                        <i class="bi bi-arrow-right"></i>
                        <span>بازگشت به محصولات</span>
                    </router-link>
                </div>
            </div>

            <div class="card-body p-2 p-md-3">
                <form @submit.prevent="fetchLogs(1)">
                    <div class="row g-2">
                        <div class="col-12 col-sm-6 col-md-3">
                            <input v-model="filters.search" class="form-control search-input"
                                placeholder="جستجو در توضیحات/عنوان" />
                        </div>
                        <div class="col-12 col-sm-6 col-md-2">
                            <select v-model="filters.action" class="form-select">
                                <option value="">همه عملیات‌ها</option>
                                <option value="created">ثبت</option>
                                <option value="updated">ویرایش</option>
                                <option value="deleted">حذف</option>
                            </select>
                        </div>
                        <div class="col-12 col-sm-6 col-md-2">
                            <select v-model="filters.subject_type" class="form-select">
                                <option value="">همه</option>
                                <option value="product">محصول</option>
                                <option value="variant">تنوع</option>
                            </select>
                        </div>
                        <div class="col-12 col-sm-6 col-md-2">
                            <select v-model="filters.field" class="form-select">
                                <option value="">همه فیلدها</option>
                                <option value="price">قیمت</option>
                                <option value="stock">موجودی</option>
                                <option value="title">عنوان</option>
                                <option value="status">وضعیت</option>
                            </select>
                        </div>
                        <div class="col-12 col-sm-6 col-md-2">
                            <button class="btn btn-primary w-100 filter-btn" type="submit">
                                <i class="bi bi-funnel"></i>
                                <span>فیلتر</span>
                            </button>
                        </div>
                    </div>
                </form>

                <div v-if="route.query.product_id"
                    class="alert alert-info mt-3 mb-0 d-flex flex-column flex-sm-row justify-content-between align-items-stretch align-items-sm-center gap-2">
                    <span>در حال نمایش لاگ‌های محصول #{{ route.query.product_id }}</span>
                    <router-link :to="{ name: 'product-activity-logs' }" class="btn btn-sm btn-outline-danger">
                        <i class="bi bi-x-circle"></i>
                        <span>حذف فیلتر محصول</span>
                    </router-link>
                </div>
            </div>
        </div>

        <!-- لیست -->
        <div class="card">
            <div class="card-body p-2 p-md-3">
                <div v-if="loading" class="text-center py-5">
                    <div class="spinner-border text-primary"></div>
                </div>

                <div v-else>
                    <!-- ===== حالت خالی ===== -->
                    <div v-if="!logs.data || logs.data.length === 0" class="text-center py-5 text-muted">
                        <i class="bi bi-inbox fs-1 d-block mb-2"></i>
                        <p>لاگی یافت نشد</p>
                    </div>

                    <!-- ===== نمایش جدول در دسکتاپ ===== -->
                    <div v-else class="table-responsive d-none d-md-block">
                        <table class="table table-bordered table-striped mb-0 align-middle">
                            <thead>
                                <tr>
                                    <th>#</th>
                                    <th>تاریخ</th>
                                    <th>کاربر</th>
                                    <th>عملیات</th>
                                    <th>محصول</th>
                                    <th>توضیحات</th>
                                    <th>تغییر</th>
                                </tr>
                            </thead>
                            <tbody>
                                <tr v-for="log in logs.data" :key="log.id">
                                    <td>{{ log.id }}</td>
                                    <td class="log-date">{{ formatDate(log.created_at) }}</td>
                                    <td>
                                        <span v-if="log.user">{{ log.user.full_name }}</span>
                                        <span v-else class="text-muted">سیستم</span>
                                    </td>
                                    <td>
                                        <span :class="actionBadge(log.action)">{{ actionLabel(log.action) }}</span>
                                    </td>
                                    <td>
                                        {{ log.product?.title }}
                                    </td>
                                    <td class="log-description">{{ log.description }}</td>
                                    <td>
                                        <span v-if="log.field" class="small change-cell">
                                            <code>{{ labelReader(log.field) }}</code>:
                                            <span class="text-danger">{{ log.old_value ?? '—' }}</span>
                                            →
                                            <span class="text-success">{{ log.new_value ?? '—' }}</span>
                                        </span>
                                        <span v-else class="text-muted">—</span>
                                    </td>
                                </tr>
                            </tbody>
                        </table>
                    </div>

                    <!-- ===== نمایش کارتی در موبایل ===== -->
                    <div v-if="logs.data && logs.data.length > 0" class="d-md-none log-cards">
                        <div v-for="log in logs.data" :key="log.id" class="log-card">
                            <div class="log-card-header">
                                <div class="log-id">#{{ log.id }}</div>
                                <span :class="actionBadge(log.action)">{{ actionLabel(log.action) }}</span>
                            </div>

                            <div class="log-card-body">
                                <div class="info-row">
                                    <i class="bi bi-calendar-event"></i>
                                    <span class="info-label">تاریخ:</span>
                                    <span class="info-value">{{ formatDate(log.created_at) }}</span>
                                </div>

                                <div class="info-row">
                                    <i class="bi bi-person"></i>
                                    <span class="info-label">کاربر:</span>
                                    <span class="info-value">
                                        <span v-if="log.user">{{ log.user.full_name }}</span>
                                        <span v-else class="muted">سیستم</span>
                                    </span>
                                </div>

                                <div class="info-row">
                                    <i class="bi bi-box-seam"></i>
                                    <span class="info-label">محصول:</span>
                                    <span class="info-value">
                                        {{ log.product?.title }}
                                    </span>
                                </div>

                                <div class="info-row">
                                    <i class="bi bi-chat-dots"></i>
                                    <span class="info-label">توضیحات:</span>
                                    <span class="info-value log-description">{{ log.description }}</span>
                                </div>

                                <div v-if="log.field" class="info-row change-row">
                                    <i class="bi bi-pencil-square"></i>
                                    <span class="info-label">تغییر:</span>
                                    <span class="info-value change-value">
                                        <code>{{ labelReader(log.field) }}</code>:
                                        <span class="text-danger">{{ log.old_value ?? '—' }}</span>
                                        →
                                        <span class="text-success">{{ log.new_value ?? '—' }}</span>
                                    </span>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Pagination -->
                    <b-pagination v-model="currentPage" :total-rows="logs.total" v-if="logs.last_page > 1"
                        :per-page="logs.per_page" @update:model-value="fetchLogs" align="center"
                        class="mt-3 pagination-responsive" />
                </div>
            </div>
        </div>
    </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';
import axios from 'axios';
import { useRoute, useRouter } from 'vue-router';
import { useAdmin } from '@/stores/modules/admin';

const route = useRoute();
const router = useRouter();

const store = useAdmin();
const checkPermission = store.checkPermission;

const logs = ref({ data: [], total: 0, per_page: 20, last_page: 1 });
const loading = ref(false);
const currentPage = ref(1);

const filters = ref({
    search: '',
    action: '',
    subject_type: '',
    field: '',
    date_from: '',
    date_to: '',
    product_id: route.query.product_id ?? '',
});

function labelReader(label) {
    let labels = {
        'title': "عنوان",
        'price': "قیمت",
        'stock': "موجودی",
        'discount_value': "مقدار تخفیف",
        'discount_type': "نوع تخفیف",
        'status': "وضعیت",
        'main_image': "تصویر",
    };
    return labels[label] ?? "تغییر";
}

function formatDate(d) {
    return new Date(d).toLocaleString('fa-IR');
}

function actionLabel(a) {
    return { created: 'ثبت', updated: 'ویرایش', deleted: 'حذف' }[a] ?? a;
}

function actionBadge(a) {
    return {
        created: 'badge bg-success',
        updated: 'badge bg-warning text-dark',
        deleted: 'badge bg-danger',
    }[a] ?? 'badge bg-secondary';
}

async function fetchLogs(page = 1) {
    loading.value = true;
    try {
        const params = { ...filters.value, page };
        Object.keys(params).forEach(k => (params[k] === '' || params[k] == null) && delete params[k]);

        const { data } = await axios.get('/products-activity-logs', { params });
        logs.value = data;
        currentPage.value = data.current_page;
        router.replace({ query: { ...route.query, page } });
    } finally {
        loading.value = false;
    }
}

onMounted(() => fetchLogs(currentPage.value ?? 1));
</script>

<style scoped>
/* ===== هدر صفحه ===== */
.header-card .card-header {
    padding: 16px 20px;
    background: transparent;
    border-bottom: 2px solid #f8f9fa;
}

.page-title {
    font-weight: 700;
    color: #2d3436;
    font-size: 1.5rem;
    display: flex;
    align-items: center;
    gap: 8px;
}

.back-btn {
    white-space: nowrap;
    display: inline-flex;
    align-items: center;
    gap: 6px;
    justify-content: center;
}

.search-input {
    border-radius: 10px;
    padding: 10px 14px;
    border: 1px solid #e0e0e0;
    transition: all 0.2s ease;
}

.search-input:focus {
    border-color: #6c5ce7;
    box-shadow: 0 0 0 3px rgba(108, 92, 231, 0.1);
}

.form-select {
    border-radius: 10px;
    padding: 10px 14px;
    border: 1px solid #e0e0e0;
}

.filter-btn {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: 6px;
    white-space: nowrap;
}

/* ===== جدول ===== */
.table {
    margin-bottom: 0;
}

.table thead th {
    background: #f8f9fa;
    font-weight: 600;
    color: #2d3436;
    white-space: nowrap;
    font-size: 0.9rem;
}

.table tbody td {
    vertical-align: middle;
    font-size: 0.9rem;
}

.log-date {
    white-space: nowrap;
    font-size: 0.82rem;
    color: #495057;
}

.log-description {
    max-width: 260px;
    word-break: break-word;
}

.change-cell {
    display: inline-block;
    line-height: 1.7;
}

/* ===== کارت‌های موبایل ===== */
.log-cards {
    display: flex;
    flex-direction: column;
    gap: 12px;
}

.log-card {
    background: #fff;
    border: 1px solid #e9ecef;
    border-radius: 14px;
    padding: 14px;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.04);
    transition: all 0.2s ease;
}

.log-card:hover {
    box-shadow: 0 6px 18px rgba(0, 0, 0, 0.08);
    transform: translateY(-2px);
}

.log-card-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding-bottom: 12px;
    border-bottom: 1px solid #f0f0f0;
    margin-bottom: 12px;
}

.log-id {
    font-weight: 700;
    color: #2d3436;
    font-size: 0.95rem;
}

.log-card-body {
    display: flex;
    flex-direction: column;
    gap: 8px;
}

.info-row {
    display: flex;
    align-items: flex-start;
    gap: 8px;
    font-size: 0.82rem;
}

.info-row>i {
    color: #6c5ce7;
    font-size: 0.9rem;
    width: 16px;
    text-align: center;
    flex-shrink: 0;
    margin-top: 2px;
}

.info-label {
    color: #6c757d;
    flex-shrink: 0;
    font-weight: 500;
}

.info-value {
    color: #2d3436;
    font-weight: 600;
    margin-right: auto;
    word-break: break-word;
}

.info-value.muted {
    color: #adb5bd;
}

.log-description {
    font-weight: 500;
    line-height: 1.6;
}

.change-row {
    padding-top: 8px;
    border-top: 1px dashed #f0f0f0;
    margin-top: 4px;
}

.change-value {
    line-height: 1.8;
    font-weight: 500;
}

.pagination-responsive {
    flex-wrap: wrap;
    justify-content: center;
}

@media (max-width: 767.98px) {
    .header-card .card-header {
        padding: 12px 14px;
    }

    .header-card .card-body {
        padding: 12px 14px;
    }

    .page-title {
        font-size: 1.15rem;
        justify-content: center;
        text-align: center;
        width: 100%;
    }

    .back-btn {
        width: 100%;
    }

    .filter-btn {
        width: 100%;
    }
}

@media (max-width: 399.98px) {
    .page-title {
        font-size: 1rem;
    }

    .log-card {
        padding: 12px;
    }

    .info-row {
        font-size: 0.75rem;
    }

    .info-row>i {
        font-size: 0.82rem;
        width: 14px;
    }

    .log-id {
        font-size: 0.88rem;
    }
}

@media (min-width: 768px) {
    .log-cards {
        display: none;
    }
}
</style>