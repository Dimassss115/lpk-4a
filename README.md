# LKP 4A — RESTful API Sederhana dengan Express.js

RESTful API dasar menggunakan **Node.js** dan **Express.js** untuk operasi CRUD (Create, Read, Update, Delete) data `items` dengan penyimpanan *in-memory* (array).

## Cara Menjalankan Project

1. Install dependencies:
   ```bash
   npm install
   ```
2. Jalankan server dalam mode development:
   ```bash
   npm run dev
   ```
   Server akan berjalan di `http://localhost:3000`.

## Daftar Endpoint API

| Method | Endpoint | Deskripsi | Status Code |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/items` | Mengambil seluruh data item | `200 OK` |
| `GET` | `/api/items/:id` | Mengambil detail 1 item berdasarkan ID | `200 OK`, `404 Not Found` |
| `POST` | `/api/items` | Menambahkan item baru | `201 Created`, `400 Bad Request` |
| `PUT` | `/api/items/:id` | Memperbarui data item berdasarkan ID | `200 OK`, `400 Bad Request`, `404 Not Found` |
| `DELETE` | `/api/items/:id` | Menghapus item berdasarkan ID | `200 OK`, `404 Not Found` |

## Contoh Request & Response

### 1. GET `/api/items`
**Response (`200 OK`):**
```json
{
  "sukses": true,
  "data": [
    { "id": 1, "nama": "Laptop", "harga": 8000000 },
    { "id": 2, "nama": "Mouse", "harga": 150000 }
  ]
}
```

### 2. GET `/api/items/:id`
**Response (`200 OK`):**
```json
{
  "sukses": true,
  "data": { "id": 1, "nama": "Laptop", "harga": 8000000 }
}
```
**Response jika tidak ditemukan (`404 Not Found`):**
```json
{
  "sukses": false,
  "pesan": "Item tidak ditemukan"
}
```

### 3. POST `/api/items`
**Request Body (`application/json`):**
```json
{
  "nama": "Keyboard",
  "harga": 300000
}
```
**Response (`201 Created`):**
```json
{
  "sukses": true,
  "data": { "id": 3, "nama": "Keyboard", "harga": 300000 }
}
```
**Response jika input tidak lengkap (`400 Bad Request`):**
```json
{
  "sukses": false,
  "pesan": "nama dan harga (berupa angka) wajib diisi"
}
```

### 4. PUT `/api/items/:id`
**Request Body (`application/json`):**
```json
{
  "harga": 7500000
}
```
**Response (`200 OK`):**
```json
{
  "sukses": true,
  "data": { "id": 1, "nama": "Laptop", "harga": 7500000 }
}
```

### 5. DELETE `/api/items/:id`
**Response (`200 OK`):**
```json
{
  "sukses": true,
  "pesan": "Item berhasil dihapus"
}
```

## Bukti Pengujian Postman

1. **GET Semua Item**  
   ![GET All](./ss/1-get-all.png)
2. **GET Item by ID**  
   ![GET By ID](./ss/2-get-by-id.png)
3. **POST Tambah Item**  
   ![POST Item](./ss/3-post-item.png)
4. **PUT Update Item**  
   ![PUT Item](./ss/4-put-item.png)
5. **DELETE Hapus Item**  
   ![DELETE Item](./ss/5-delete-item.png)
