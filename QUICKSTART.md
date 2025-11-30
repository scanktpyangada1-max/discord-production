# Quick Start Guide

## 🚀 Cara Cepat Menjalankan Aplikasi

### Opsi 1: Dengan MongoDB (Recommended)

#### Install MongoDB
**Windows:**
1. Download MongoDB dari https://www.mongodb.com/try/download/community
2. Install dengan default settings
3. MongoDB akan berjalan otomatis sebagai service

**Mac:**
```bash
brew install mongodb-community
brew services start mongodb-community
```

**Linux:**
```bash
sudo apt-get install mongodb
sudo systemctl start mongodb
```

#### Jalankan Aplikasi
```bash
cd discord-account-manager-web
npm install
npm start
```

Buka browser: http://localhost:3000

---

### Opsi 2: Tanpa MongoDB (Testing)

Jika tidak ingin install MongoDB, gunakan MongoDB Atlas (gratis):

1. **Buat Account MongoDB Atlas**
   - Kunjungi https://www.mongodb.com/cloud/atlas/register
   - Sign up gratis

2. **Buat Cluster**
   - Pilih "Create a Free Cluster"
   - Pilih region terdekat
   - Klik "Create Cluster"

3. **Setup Database Access**
   - Klik "Database Access" di sidebar
   - Add New Database User
   - Username: `admin`
   - Password: `admin123` (atau password lain)
   - User Privileges: Read and write to any database

4. **Setup Network Access**
   - Klik "Network Access" di sidebar
   - Add IP Address
   - Pilih "Allow Access from Anywhere" (0.0.0.0/0)
   - Confirm

5. **Get Connection String**
   - Klik "Database" di sidebar
   - Klik "Connect" pada cluster Anda
   - Pilih "Connect your application"
   - Copy connection string
   - Contoh: `mongodb+srv://admin:<password>@cluster0.xxxxx.mongodb.net/`

6. **Update .env**
   Buat file `.env` di root folder:
   ```env
   PORT=3000
   NODE_ENV=development
   MONGODB_URI=mongodb+srv://admin:admin123@cluster0.xxxxx.mongodb.net/discord-manager?retryWrites=true&w=majority
   JWT_SECRET=discord-manager-super-secret-jwt-key-2024
   SESSION_SECRET=discord-manager-session-secret-2024
   ```
   
   Ganti `<password>` dengan password yang Anda buat
   Ganti `cluster0.xxxxx` dengan cluster URL Anda

7. **Jalankan Aplikasi**
   ```bash
   npm start
   ```

---

### Opsi 3: Deploy Langsung ke Railway (Paling Mudah!)

Tidak perlu install apapun di komputer lokal:

1. Push code ke GitHub
2. Buka https://railway.app
3. Login dengan GitHub
4. Deploy from GitHub repo
5. Add MongoDB database
6. Set environment variables
7. Done! ✅

Lihat panduan lengkap di: [RAILWAY_DEPLOYMENT.md](RAILWAY_DEPLOYMENT.md)

---

## 📝 Cara Menggunakan

### 1. Register Account
- Buka aplikasi
- Klik "Register here"
- Isi username, email, password
- Klik "Register"

### 2. Login
- Masukkan email dan password
- Klik "Login"

### 3. Tambah Discord Account
- Klik "Accounts" di navbar
- Klik "Add Account"
- Masukkan Discord token
- (Opsional) Isi email, username, notes
- Klik "Add Account"

### 4. Bulk Import
- Klik "Bulk Import"
- Paste Discord tokens (satu per baris)
- Klik "Import Accounts"

### 5. Verify Accounts
- Klik "Verify" pada account card untuk verify satu account
- Atau klik "Verify All" untuk verify semua accounts

---

## 🔑 Cara Mendapatkan Discord Token

⚠️ **PERINGATAN**: Jangan share token Discord Anda ke siapapun!

### Method 1: Browser Console
1. Buka Discord di browser (https://discord.com/app)
2. Tekan `Ctrl + Shift + I` (Windows) atau `Cmd + Option + I` (Mac)
3. Klik tab "Console"
4. Paste code ini:
   ```javascript
   (webpackChunkdiscord_app.push([[''],{},e=>{m=[];for(let c in e.c)m.push(e.c[c])}]),m).find(m=>m?.exports?.default?.getToken!==void 0).exports.default.getToken()
   ```
5. Tekan Enter
6. Copy token yang muncul (tanpa tanda kutip)

### Method 2: Discord Desktop App
1. Buka Discord Desktop
2. Tekan `Ctrl + Shift + I`
3. Ikuti langkah yang sama seperti di browser

---

## 🎨 Fitur Aplikasi

✅ **Authentication**
- Register & Login
- JWT Token
- Session Management
- Password Hashing

✅ **Dashboard**
- Total Accounts
- Active/Inactive Stats
- Nitro Accounts Count
- Recent Accounts

✅ **Account Management**
- Add Account
- Edit Account
- Delete Account
- Verify Token
- Bulk Import
- Verify All
- Search & Filter

✅ **Settings**
- Update Profile
- Change Password

✅ **UI/UX**
- Modern Dark Theme
- Smooth Animations
- Responsive Design
- Toast Notifications
- Loading States

---

## 🐛 Troubleshooting

### "Cannot connect to MongoDB"
- Pastikan MongoDB sudah running
- Check connection string di `.env`
- Untuk MongoDB Atlas, pastikan IP sudah di-whitelist

### "Port 3000 already in use"
- Ubah PORT di `.env` ke port lain (misal 3001)
- Atau stop aplikasi yang menggunakan port 3000

### "Invalid token"
- Token Discord mungkin expired atau invalid
- Generate token baru
- Pastikan copy token dengan benar (tanpa spasi atau tanda kutip)

### "Module not found"
- Jalankan `npm install` lagi
- Delete folder `node_modules` dan `package-lock.json`, lalu `npm install`

---

## 📞 Support

Jika ada masalah:
1. Check dokumentasi di README.md
2. Check troubleshooting di atas
3. Buat issue di GitHub repository

---

**Happy Managing! 🎮**
