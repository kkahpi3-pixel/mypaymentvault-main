# Railway Deployment Guide - MyPaymentVault

## 🚀 Setup Railway Deployment

### Step 1: Siapkan GitHub
```bash
# Pastikan semua changes sudah di-commit
git add .
git commit -m "Add Railway deployment config"
git push origin claude/wizardly-mendel-4zxw0c
```

### Step 2: Buat Akun Railway
1. Kunjungi [railway.app](https://railway.app)
2. Sign up dengan GitHub (kami sudah terhubung)
3. Create New Project

### Step 3: Connect Repository
1. Pilih "Deploy from GitHub"
2. Authorize Railway GitHub App
3. Select repository: `kkahpi3-pixel/mypaymentvault-main`
4. Select branch: `claude/wizardly-mendel-4zxw0c` atau `main`

### Step 4: Setup Environment Variables
Di Railway dashboard, tambahkan variables berikut:

```
DATABASE_URL=postgresql://[user]:[password]@[host]:[port]/[database]
SESSION_SECRET=your-secure-random-string-here
ENCRYPTION_SECRET=32-character-encryption-secret-here
ENCRYPTION_SALT=16-character-salt-here
RESEND_API_KEY=optional
TELEGRAM_BOT_TOKEN=optional
TELEGRAM_CHAT_ID=optional
PORT=8080
NODE_ENV=production
```

### Step 5: Setup PostgreSQL Database
1. Di Railway dashboard, klik "Create"
2. Pilih "Database" → "PostgreSQL"
3. Railway akan auto-generate `DATABASE_URL`

### Step 6: Deploy
1. Railway akan auto-deploy saat Anda push ke branch
2. Monitor deployment di Railway dashboard
3. Akses app di: `https://your-project-name.up.railway.app`

## 📋 Project Structure
```
mypaymentvault-main/
├── server/          # Express backend
├── client/          # React frontend
├── shared/          # Shared utilities
├── package.json     # Dependencies
├── Procfile         # Railway config
├── railway.json     # Railway settings
└── tsconfig.json    # TypeScript config
```

## 🔧 Build & Start Commands
- **Build**: `npm run build`
- **Start**: `npm start`
- **Dev**: `npm run dev`

## ✅ Pre-deployment Checklist
- [ ] Semua changes sudah di-commit
- [ ] Repository sudah di-push
- [ ] Railway account sudah buat
- [ ] GitHub App sudah authorize
- [ ] PostgreSQL sudah connect
- [ ] Environment variables sudah set
- [ ] Deploy berhasil

## 🌐 Output
Setelah deploy sukses, app akan accessible di:
- **Frontend**: https://your-project.up.railway.app
- **API**: https://your-project.up.railway.app/api
- **Database**: Railway-managed PostgreSQL

## 📞 Monitoring
Railway dashboard menyediakan:
- Real-time logs
- Deployment history
- Environment variables management
- Database browser
- Performance metrics
