# Render.com Deployment Guide - MyPaymentVault

## 🚀 Setup Render Deployment

### ✅ Prerequisites
- GitHub repository dengan kode project ✓
- Render.com account (buat gratis)
- Database PostgreSQL

---

## 📋 STEP-BY-STEP GUIDE

### **STEP 1️⃣: Buka Render.com**

1. Kunjungi: https://render.com
2. Klik **"Get Started"** atau **"Sign Up"**
3. Pilih **"GitHub"** untuk sign in
4. Authorize Render GitHub App
5. Confirm email

✅ **Status**: Dashboard terbuka

---

### **STEP 2️⃣: Create Web Service**

Di Render dashboard:

1. Klik **"New +"** → **"Web Service"**
2. Pilih **"Build and deploy from a Git repository"**
3. Authorize Render untuk GitHub (jika belum)
4. Cari repository: **`kkahpi3-pixel/mypaymentvault-main`**
5. Klik **"Connect"**

✅ **Status**: Repository terhubung

---

### **STEP 3️⃣: Configure Web Service**

**Form yang akan muncul, isi dengan:**

| Field | Value |
|-------|-------|
| **Name** | `mypaymentvault` |
| **Environment** | `Node` |
| **Region** | `Singapore` (atau pilih terdekat) |
| **Branch** | `claude/wizardly-mendel-4zxw0c` |
| **Build Command** | `npm install && npm run build` |
| **Start Command** | `npm start` |
| **Plan** | `Free` |

✅ **Status**: Siap create service

---

### **STEP 4️⃣: Add Environment Variables**

Sebelum deploy, klik **"Advanced"** dan tambahkan:

```
NODE_ENV = production
SESSION_SECRET = your-secure-random-string-here
ENCRYPTION_SECRET = 12345678901234567890123456789012
ENCRYPTION_SALT = 1234567890123456
PORT = 10000
```

**DATABASE_URL** akan ditambahkan setelah buat database (STEP 5)

✅ **Status**: Environment variables siap

---

### **STEP 5️⃣: Create PostgreSQL Database**

1. Klik **"New +"** → **"PostgreSQL"**
2. Isi form:
   - **Name**: `mypaymentvault-db`
   - **Database**: `mypaymentvault`
   - **User**: `postgres` (atau pilih username)
   - **Region**: `Singapore` (sama seperti web service)
   - **Plan**: `Free`
3. Klik **"Create Database"**

✅ Tunggu ~2-3 menit hingga database ready

---

### **STEP 6️⃣: Connect Database ke Web Service**

Setelah database ready:

1. Copy **Internal Database URL** dari Render (bukan External)
2. Pergi ke Web Service settings
3. Edit **Environment Variables**
4. Tambahkan:
   ```
   DATABASE_URL = <paste-internal-url-here>
   ```

✅ **Status**: Database terhubung

---

### **STEP 7️⃣: Deploy!**

Kembali ke Web Service:
1. Render akan auto-detect push ke GitHub
2. Atau klik **"Deploy"** / **"Redeploy"** manual
3. Monitor logs untuk progress
4. Tunggu sampai **"Live"** ✓

✅ **Status**: Aplikasi deployed!

---

## 🌐 Access Your App

Setelah deploy berhasil:

```
Frontend: https://mypaymentvault.onrender.com
API:      https://mypaymentvault.onrender.com/api
Database: PostgreSQL (Internal URL)
```

---

## 📊 Service URLs

Render akan memberikan:
- **Web Service URL**: `https://[service-name].onrender.com`
- **Database URL**: `postgresql://[user]:[pass]@[host]:[port]/[db]`

---

## 🔧 Important Notes

### Free Tier Limitations:
- ⏸️ Service spins down after 15 min inactivity
- 🔄 Redeploy harian (keep it alive)
- 💾 0.4 GB RAM
- 🗄️ 1 GB Database storage

### Keep Service Alive:
Render provides free monitoring - gunakan untuk ping app setiap 15 menit

---

## ✅ Deployment Checklist

- [ ] Render account dibuat
- [ ] GitHub App authorized
- [ ] Web Service connected ke repo
- [ ] Environment variables ditambahkan
- [ ] PostgreSQL Database dibuat
- [ ] DATABASE_URL connected
- [ ] Deploy sukses
- [ ] Akses via URL berhasil

---

## 🆘 Troubleshooting

### App crashed/not starting?
- Check **Logs** tab di Render dashboard
- Pastikan **Build Command** dan **Start Command** benar
- Verify semua **Environment Variables** sudah set

### Database connection error?
- Verify DATABASE_URL format benar
- Pastikan Internal URL (bukan External)
- Check database sudah ready

### Need help?
- Render Docs: https://render.com/docs
- Support: https://support.render.com

---

## 🎉 Success!

Aplikasi MyPaymentVault sekarang live di internet! 🚀

Share link Anda: `https://mypaymentvault.onrender.com`
