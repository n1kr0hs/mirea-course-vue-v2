<template>
  <div class="container py-5">
    <div class="text-center mb-4">
      <h1 class="display-5 fw-bold">Моя коллекция книг</h1>
      <p class="text-muted mb-0">Vue 3 + Bootstrap</p>
    </div>

    <div class="row justify-content-center mb-4">
      <div class="col-lg-10">
        <div class="card shadow-sm">
          <div class="card-body">
            <form @submit.prevent="addBook" class="row g-3">
              <div class="col-md-6">
                <input
                  v-model="newBook.title"
                  type="text"
                  class="form-control"
                  placeholder="Название книги"
                  required
                />
              </div>

              <div class="col-md-6">
                <input
                  v-model="newBook.author"
                  type="text"
                  class="form-control"
                  placeholder="Автор"
                  required
                />
              </div>

              <div class="col-12">
                <textarea
                  v-model="newBook.description"
                  class="form-control"
                  rows="3"
                  placeholder="Описание"
                  required
                ></textarea>
              </div>

              <div class="col-md-8">
                <input
                  v-model="newBook.image"
                  type="url"
                  class="form-control"
                  placeholder="Ссылка на фото обложки"
                  required
                />
              </div>

              <div class="col-md-4">
                <select v-model="sortBy" class="form-select">
                  <option value="newest">Сначала новые</option>
                  <option value="title">По названию</option>
                  <option value="author">По автору</option>
                </select>
              </div>

              <div class="col-12 d-grid">
                <button class="btn btn-primary" type="submit">
                  Добавить книгу
                </button>
              </div>
            </form>
          </div>
        </div>
      </div>
    </div>

    <div class="row mb-3">
      <div class="col-12">
        <div
          class="alert alert-info d-flex justify-content-between align-items-center mb-0"
        >
          <span
            >Всего книг: <strong>{{ books.length }}</strong></span
          >
          <span v-if="books.length"
            >Сортировка: <strong>{{ sortLabel }}</strong></span
          >
        </div>
      </div>
    </div>

    <div v-if="sortedBooks.length === 0" class="text-center text-muted py-5">
      Пока нет книг. Добавь первую книгу выше.
    </div>

    <div class="row g-4">
      <div v-for="book in sortedBooks" :key="book.id" class="col-sm-6 col-lg-4">
        <div class="card h-100 shadow-sm">
          <img
            :src="book.image"
            class="card-img-top"
            :alt="book.title"
            style="height: 220px; object-fit: cover"
          />
          <div class="card-body d-flex flex-column">
            <h5 class="card-title">{{ book.title }}</h5>
            <h6 class="card-subtitle mb-2 text-muted">{{ book.author }}</h6>
            <p class="card-text flex-grow-1">{{ book.description }}</p>
            <button
              @click="removeBook(book.id)"
              class="btn btn-outline-danger mt-auto"
            >
              Удалить
            </button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { computed, reactive, ref, watch } from "vue";

const STORAGE_KEY = "book-collection";

const books = ref(JSON.parse(localStorage.getItem(STORAGE_KEY)) || []);

const newBook = reactive({
  title: "",
  author: "",
  description: "",
  image: "",
});

const sortBy = ref("newest");

const sortLabel = computed(() => {
  if (sortBy.value === "title") return "По названию";
  if (sortBy.value === "author") return "По автору";
  return "Сначала новые";
});

const sortedBooks = computed(() => {
  const list = [...books.value];

  if (sortBy.value === "title") {
    return list.sort((a, b) => a.title.localeCompare(b.title, "ru"));
  }

  if (sortBy.value === "author") {
    return list.sort((a, b) => a.author.localeCompare(b.author, "ru"));
  }

  return list.sort((a, b) => b.id - a.id);
});

const addBook = () => {
  books.value.push({
    id: Date.now(),
    title: newBook.title.trim(),
    author: newBook.author.trim(),
    description: newBook.description.trim(),
    image: newBook.image.trim(),
  });

  newBook.title = "";
  newBook.author = "";
  newBook.description = "";
  newBook.image = "";
};

const removeBook = (id) => {
  books.value = books.value.filter((book) => book.id !== id);
};

watch(
  books,
  (value) => {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(value));
  },
  { deep: true },
);
</script>
