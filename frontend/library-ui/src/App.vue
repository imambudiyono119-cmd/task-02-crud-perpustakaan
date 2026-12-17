<script setup>
import { ref, onMounted } from 'vue'

const API_BASE_URL = import.meta.env.VITE_API_BASE_URL
const API_URL = `${API_BASE_URL}/api/books`

const books = ref([])
const loading = ref(false)
const errorMessage = ref('')
const successMessage = ref('')
const showForm = ref(false)
const editingId = ref(null)

const form = ref({
  isbn: '',
  title: '',
  author: '',
  publisher: '',
  publishedYear: null,
  category: '',
  stock: 0
})

function resetForm() {
  form.value = {
    isbn: '',
    title: '',
    author: '',
    publisher: '',
    publishedYear: null,
    category: '',
    stock: 0
  }
  editingId.value = null
}

function openCreateForm() {
  errorMessage.value = ''
  successMessage.value = ''
  resetForm()
  showForm.value = true
}

function openEditForm(book) {
  errorMessage.value = ''
  successMessage.value = ''
  editingId.value = book.id
  form.value = {
    isbn: book.isbn,
    title: book.title,
    author: book.author,
    publisher: book.publisher ?? '',
    publishedYear: book.publishedYear,
    category: book.category,
    stock: book.stock
  }
  showForm.value = true
}

function cancelForm() {
  showForm.value = false
  resetForm()
}

async function loadBooks() {
  loading.value = true
  errorMessage.value = ''
  try {
    const response = await fetch(API_URL)
    if (!response.ok) {
      throw new Error('Gagal memuat daftar buku.')
    }
    books.value = await response.json()
  } catch (error) {
    errorMessage.value = error.message
  } finally {
    loading.value = false
  }
}

async function saveBook() {
  errorMessage.value = ''
  successMessage.value = ''

  const isEditing = editingId.value !== null
  const url = isEditing
    ? `${API_URL}/${editingId.value}`
    : API_URL

  try {
    const response = await fetch(url, {
      method: isEditing ? 'PUT' : 'POST',
      headers: {
        'Content-Type': 'application/json'
      },
      body: JSON.stringify(form.value)
    })
    if (!response.ok) {
      const result = await response.json().catch(() => ({}))
      throw new Error(result.message || 'Gagal menyimpan buku.')
    }
    successMessage.value = isEditing
      ? 'Buku berhasil diperbarui.'
      : 'Buku berhasil ditambahkan.'
    showForm.value = false
    resetForm()
    await loadBooks()
  } catch (error) {
    errorMessage.value = error.message
  }
}

async function deleteBook(book) {
  errorMessage.value = ''
  successMessage.value = ''

  if (!window.confirm(`Hapus buku "${book.title}"?`)) {
    return
  }

  try {
    const response = await fetch(`${API_URL}/${book.id}`, {
      method: 'DELETE'
    })
    if (!response.ok) {
      throw new Error('Gagal menghapus buku.')
    }
    successMessage.value = 'Buku berhasil dihapus.'
    await loadBooks()
  } catch (error) {
    errorMessage.value = error.message
  }
}

onMounted(loadBooks)
</script>

<template>
  <div class="container">
    <header class="page-header">
      <div>
        <h1>Library Book Directory</h1>
        <p class="subtitle">
          Direktori katalog buku perpustakaan terintegrasi API Vue 3, .NET 10, Dapper, dan SQL Server.
        </p>
      </div>
      <button type="button" class="btn btn-primary" @click="openCreateForm">
        Tambah Buku
      </button>
    </header>

    <div v-if="successMessage" class="alert alert-success">
      {{ successMessage }}
    </div>

    <div v-if="errorMessage" class="alert alert-error">
      {{ errorMessage }}
    </div>

    <section v-if="showForm" class="card form-section">
      <h2>{{ editingId !== null ? 'Edit Buku' : 'Tambah Buku Baru' }}</h2>

      <form @submit.prevent="saveBook" class="book-form">
        <div class="form-grid">
          <div class="form-group">
            <label for="isbn">ISBN</label>
            <input
              id="isbn"
              v-model="form.isbn"
              type="text"
              required
              placeholder="Contoh: 978-602-03-8591-4"
            />
          </div>

          <div class="form-group">
            <label for="title">Judul</label>
            <input
              id="title"
              v-model="form.title"
              type="text"
              required
              placeholder="Judul buku"
            />
          </div>

          <div class="form-group">
            <label for="author">Penulis</label>
            <input
              id="author"
              v-model="form.author"
              type="text"
              required
              placeholder="Nama penulis"
            />
          </div>

          <div class="form-group">
            <label for="publisher">Penerbit</label>
            <input
              id="publisher"
              v-model="form.publisher"
              type="text"
              placeholder="Nama penerbit"
            />
          </div>

          <div class="form-group">
            <label for="publishedYear">Tahun terbit</label>
            <input
              id="publishedYear"
              v-model.number="form.publishedYear"
              type="number"
              min="1000"
              max="2100"
              placeholder="Contoh: 2024"
            />
          </div>

          <div class="form-group">
            <label for="category">Kategori</label>
            <input
              id="category"
              v-model="form.category"
              type="text"
              required
              placeholder="Contoh: Pemrograman"
            />
          </div>

          <div class="form-group">
            <label for="stock">Stok</label>
            <input
              id="stock"
              v-model.number="form.stock"
              type="number"
              min="0"
              required
            />
          </div>
        </div>

        <div class="form-actions">
          <button type="submit" class="btn btn-primary">Simpan</button>
          <button type="button" class="btn btn-secondary" @click="cancelForm">Batal</button>
        </div>
      </form>
    </section>

    <section class="card">
      <div v-if="loading" class="status-text">Memuat data buku...</div>

      <div v-else class="table-wrapper">
        <table>
          <thead>
            <tr>
              <th>ISBN</th>
              <th>Judul</th>
              <th>Penulis</th>
              <th>Penerbit</th>
              <th>Tahun</th>
              <th>Kategori</th>
              <th>Stok</th>
              <th>Aksi</th>
            </tr>
          </thead>
          <tbody>
            <tr v-if="books.length === 0">
              <td colspan="8" class="empty-row">Belum ada data buku.</td>
            </tr>
            <tr v-for="book in books" :key="book.id">
              <td>{{ book.isbn }}</td>
              <td>{{ book.title }}</td>
              <td>{{ book.author }}</td>
              <td>{{ book.publisher || '-' }}</td>
              <td>{{ book.publishedYear ?? '-' }}</td>
              <td>{{ book.category }}</td>
              <td>{{ book.stock }}</td>
              <td class="action-cell">
                <button type="button" class="btn btn-edit" @click="openEditForm(book)">
                  Edit
                </button>
                <button type="button" class="btn btn-delete" @click="deleteBook(book)">
                  Hapus
                </button>
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </section>
  </div>
</template>

<style scoped>
.container {
  max-width: 1120px;
  margin: 0 auto;
  padding: 24px 16px;
  font-family: system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  color: #1f2937;
}

.page-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 16px;
  margin-bottom: 20px;
  flex-wrap: wrap;
}

.page-header h1 {
  margin: 0 0 6px;
  font-size: 1.75rem;
}

.subtitle {
  margin: 0;
  color: #4b5563;
  font-size: 0.95rem;
}

.card {
  background: #ffffff;
  border: 1px solid #e5e7eb;
  border-radius: 10px;
  padding: 20px;
  margin-bottom: 20px;
}

.form-section h2 {
  margin: 0 0 16px;
  font-size: 1.2rem;
}

.form-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 14px;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.form-group label {
  font-size: 0.875rem;
  font-weight: 600;
  color: #374151;
}

.form-group input {
  padding: 8px 10px;
  border: 1px solid #d1d5db;
  border-radius: 6px;
  font-size: 0.95rem;
}

.form-group input:focus {
  outline: none;
  border-color: #2563eb;
}

.form-actions {
  display: flex;
  gap: 10px;
  margin-top: 18px;
}

.table-wrapper {
  overflow-x: auto;
}

table {
  width: 100%;
  border-collapse: collapse;
  font-size: 0.92rem;
}

th,
td {
  text-align: left;
  padding: 10px 12px;
  border-bottom: 1px solid #e5e7eb;
}

th {
  background-color: #f9fafb;
  font-weight: 600;
  color: #374151;
}

.action-cell {
  display: flex;
  gap: 8px;
  white-space: nowrap;
}

.empty-row,
.status-text {
  text-align: center;
  padding: 18px;
  color: #6b7280;
}

.alert {
  padding: 12px 14px;
  border-radius: 8px;
  margin-bottom: 16px;
  font-size: 0.92rem;
}

.alert-success {
  background-color: #ecfdf5;
  color: #065f46;
  border: 1px solid #a7f3d0;
}

.alert-error {
  background-color: #fef2f2;
  color: #991b1b;
  border: 1px solid #fecaca;
}

.btn {
  border: none;
  border-radius: 6px;
  padding: 8px 14px;
  font-size: 0.875rem;
  font-weight: 600;
  cursor: pointer;
}

.btn-primary {
  background-color: #2563eb;
  color: #ffffff;
}

.btn-secondary {
  background-color: #e5e7eb;
  color: #1f2937;
}

.btn-edit {
  background-color: #eff6ff;
  color: #1d4ed8;
}

.btn-delete {
  background-color: #fef2f2;
  color: #b91c1c;
}
</style>