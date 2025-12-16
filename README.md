cat <<EOF > README.md
# Praktikum 10: Simulasi API Key & OAuth 2.0

**Web Service Engineering** **Nama:** Muhammad Hifzi  
**NIM:** 230104040210  
**Kelas:** TI23 A  

## 📖 Deskripsi Proyek
Repository ini berisi implementasi simulasi keamanan RESTful API menggunakan dua metode otentikasi:
1.  **API Key**: Digunakan untuk akses publik (Read-Only) guna membatasi akses klien tanpa login.
2.  **OAuth 2.0 (JWT)**: Digunakan untuk akses privat yang memerlukan otentikasi pengguna dan otorisasi berbasis peran (Role-Based Access Control).

Project ini menggunakan **Node.js**, **Express.js**, dan database **MongoDB Atlas**.

## 🚀 Fitur Utama
* **Public Endpoint Protection**: Middleware validasi header \`x-api-key\`.
* **Authentication**: Login user dengan verifikasi password hash (bcrypt) dan penerbitan JSON Web Token (JWT).
* **Private Endpoint Protection**: Middleware validasi \`Authorization: Bearer <token>\`.
* **Role-Based Access Control (RBAC)**: Pembatasan akses CRUD (Create, Update, Delete) hanya untuk role \`admin\`.
* **Database Seeding**: Script otomatis untuk mengisi data awal (User, Product, API Key).

## 🛠️ Teknologi yang Digunakan
* Node.js & Express.js
* MongoDB Atlas & Mongoose
* JSON Web Token (JWT)
* BcryptJS (Hashing Password)
* Dotenv

## ⚙️ Cara Instalasi & Menjalankan

### 1. Clone Repository
\`\`\`bash
git clone https://github.com/jiiskuyy/WSE-P10-OAuth2-ApiKey.git
cd WSE-P10-OAuth2-ApiKey
\`\`\`

### 2. Install Dependencies
\`\`\`bash
npm install
\`\`\`

### 3. Konfigurasi Environment Variable
Buat file \`.env\` di root folder dan isi konfigurasi berikut (sesuaikan dengan kredensial MongoDB kamu):

\`\`\`env
PORT=3000
MONGODB_URI=mongodb+srv://<username>:<password>@cluster0.xxxxx.mongodb.net/p10_db?retryWrites=true&w=majority
JWT_SECRET=rahasia-super-aman-simulasi-jwt
\`\`\`

### 4. Setup Database (Seeding)
Jalankan perintah ini **sekali saja** untuk mengisi data awal (User Admin, User Biasa, & API Key):
\`\`\`bash
node seeders/seed.js
\`\`\`
_Pastikan muncul pesan "Proses Seeding Database Berhasil"._

### 5. Jalankan Server
\`\`\`bash
node server.js
\`\`\`
Server akan berjalan di \`http://localhost:3000\`.

## 🧪 Pengujian API (Postman)

### A. Akses Publik (API Key)
* **Endpoint:** \`GET /api/v1/products/public\`
* **Header:** * \`x-api-key\`: \`PRACTICUM_API_KEY_A_1234567890\`
* **Hasil:** 200 OK (Daftar Produk)

### B. Login (Mendapatkan Token)
* **Endpoint:** \`POST /api/v1/auth/token\`
* **Body (JSON):**
    \`\`\`json
    {
      "username": "admin",
      "password": "password123"
    }
    \`\`\`
* **Hasil:** 200 OK (Mendapatkan \`access_token\`)

### C. Akses Privat (Create Product)
* **Endpoint:** \`POST /api/v1/products/private\`
* **Authorization:** Bearer Token (Paste token admin di sini)
* **Body (JSON):**
    \`\`\`json
    {
      "name": "Laptop Baru",
      "price": 15000000,
      "stock": 5,
      "description": "Barang baru"
    }
    \`\`\`
* **Hasil:** 201 Created (Hanya bisa dilakukan oleh Admin)

---
**Catatan:** Folder \`node_modules\` dan file \`.env\` tidak disertakan dalam repository ini demi keamanan dan efisiensi.
EOF

echo "✅ File README.md berhasil dibuat!"
