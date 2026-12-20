<template>
    <div class="container mt-4">
        <div class="card mb-2">
            <div class="card-header d-flex justify-content-between align-items-center">
                <h3><i class="bi bi-clock-history"></i> تاریخچه تغییرات محصولات</h3>
                <router-link to="/products" class="btn btn-secondary">بازگشت به محصولات</router-link>
            </div>
            <div class="card-body">
                <form @submit.prevent="fetchLogs(1)">
                    <div class="row g-2">
                        <div class="col-md-3">
                            <input v-model="filters.search" class="form-control" placeholder="جستجو در توضیحات/عنوان" />
                        </div>
                        <div class="col-md-2">
                            <select v-model="filters.action" class="form-select">
                                <option value="">همه عملیات‌ها</option>
                                <option value="created">ثبت</option>
                                <option value="updated">ویرایش</option>
                                <option value="deleted">حذف</option>
                            </select>
                        </div>
                        <div class="col-md-2">
                            <select v-model="filters.subject_type" class="form-select">
                                <option value="">همه</option>
                                <option value="product">محصول</option>
                                <option value="variant">تنوع</option>
                            </select>
                        </div>
                        <div class="col-md-2">
                            <select v-model="filters.field" class="form-select">
                                <option value="">همه فیلدها</option>
                                <option value="price">قیمت</option>
                                <option value="stock">موجودی</option>
                                <option value="title">عنوان</option>
                                <option value="status">وضعیت</option>
                            </select>
                        </div>
                        <!-- <div class="col-md-2">
                            <input v-model="filters.date_from" type="date" class="form-control"
                                placeholder="از تاریخ" />
                        </div>
                        <div class="col-md-2">
                            <input v-model="filters.date_to" type="date" class="form-control" placeholder="تا تاریخ" />
                        </div> -->
                        <div class="col-md-2">
                            <button class="btn btn-primary w-100" type="submit">فیلتر</button>
                        </div>
                    </div>
                </form>

                <div v-if="route.query.product_id" class="alert alert-info mt-3 mb-0 d-flex justify-content-between">
                    <span>در حال نمایش لاگ‌های محصول #{{ route.query.product_id }}</span>
                    <router-link :to="{ name: 'product-activity-logs' }" class="btn btn-sm btn-outline-danger">حذف فیلتر
                        محصول</router-link>
                </div>
            </div>
        </div>

        <div class="card">
            <div class="card-body">
                <div v-if="loading" class="text-center py-5">
                    <div class="spinner-border text-primary"></div>
                </div>

                <table v-else class="table table-bordered table-striped align-middle">
                    <thead>
                        <tr>
                            <th>#</th>
                            <th>تاریخ</th>
                            <th>کاربر</th>
                            <th>عملیات</th>
                            <th>موجودیت</th>
                            <th>توضیحات</th>
                            <th>تغییر</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr v-for="log in logs.data" :key="log.id">
                            <td>{{ log.id }}</td>
                            <td>{{ formatDate(log.created_at) }}</td>
                            <td>
                                <span v-if="log.user">{{ log.user.full_name }}</span>
                                <span v-else class="text-muted">سیستم</span>
                            </td>
                            <td>
                                <span :class="actionBadge(log.action)">{{ actionLabel(log.action) }}</span>
                            </td>
                            <td>
                                <span v-if="log.subject_type === 'variant'" class="badge bg-info">تنوع</span>
                                <span v-else class="badge bg-primary">محصول</span>
                            </td>
                            <td>{{ log.description }}</td>
                            <td>
                                <span v-if="log.field" class="small">
                                    <code>{{ labelReader(log.field) }}</code>:
                                    <span class="text-danger">{{ log.old_value ?? '—' }}</span>
                                    →
                                    <span class="text-success">{{ log.new_value ?? '—' }}</span>
                                </span>
                                <span v-else class="text-muted">—</span>
                            </td>
                        </tr>
                        <tr v-if="!logs.data.length">
                            <td colspan="7" class="text-center text-muted">لاگی یافت نشد</td>
                        </tr>
                    </tbody>
                </table>

                <b-pagination v-if="logs.last_page > 1" v-model="currentPage" :total-rows="logs.total"
                    :per-page="logs.per_page" @update:model-value="fetchLogs" align="center" class="mt-3" />
            </div>
        </div>
    </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';
import axios from 'axios';
import { useRoute, useRouter } from 'vue-router';

const route = useRoute();
const router = useRouter();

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
    }
    return labels[label]?? "تغییر"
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