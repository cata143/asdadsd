# 🚀 GitHub Actions Auto-Build Guide

## ✅ CE AM CREAT:

Am configurat **GitHub Actions** să compileze automat Clarity de fiecare dată când faci push.

**Nu mai ai nevoie de Visual Studio pe PC-ul tău!** ✨

---

## 📋 PAȘI PENTRU SETUP:

### 1️⃣ Creează Repository GitHub

1. **Mergi pe** https://github.com/
2. **Login** (sau creează cont dacă nu ai)
3. **Click** pe "+" (sus-dreapta) → "New repository"
4. **Setează:**
   - Repository name: `Clarity.moe` (sau ce nume vrei)
   - Visibility: **Private** (recomandat!)
   - ✅ **NU** bifa "Add a README file"
5. **Click** "Create repository"

### 2️⃣ Upload Codul pe GitHub

**Ai 2 opțiuni:**

#### Opțiunea A: Cu Git (recomandat)

Deschide PowerShell în folderul `Clarity.moe` și rulează:

```powershell
# Inițializează git
git init

# Adaugă toate fișierele
git add .

# Commit
git commit -m "Initial commit - Clarity Purple Edition with KeyAuth"

# Conectează la GitHub (înlocuiește YOUR_USERNAME și REPO_NAME)
git remote add origin https://github.com/YOUR_USERNAME/REPO_NAME.git

# Push
git branch -M main
git push -u origin main
```

#### Opțiunea B: Fără Git (manual)

1. **Arhivează** tot folderul `Clarity.moe` în ZIP
2. **Mergi pe** GitHub repository page
3. **Click** "uploading an existing file"
4. **Drag & drop** toate fișierele (sau selectează manual)
5. **Scroll down** → Click "Commit changes"

### 3️⃣ Verifică Build-ul

1. **Mergi pe** GitHub repository page
2. **Click** tab-ul "**Actions**" (sus)
3. **Vei vedea** workflow "Build Clarity" care rulează
4. **Așteaptă** ~3-5 minute până devine verde ✅

### 4️⃣ Download Executabilul

1. **În tab Actions**, click pe build-ul verde
2. **Scroll down** la "Artifacts"
3. **Download** `Clarity-Release-x64.zip`
4. **Extract** `Clarity.exe`

---

## 🔄 PENTRU SCHIMBĂRI VIITOARE:

### Editează Owner ID:

1. **Pe GitHub**, deschide fișierul `src/keyauth.cpp`
2. **Click** pe creion (Edit)
3. **Linia 174**: Înlocuiește `"YOUR_OWNER_ID"` cu ID-ul tău
4. **Scroll down** → Click "Commit changes"
5. **GitHub va reface build automat!** ✨

După 3-5 minute, **download-ul nou** va fi gata în Actions.

---

## 📋 COMENZI GIT UTILE:

### După ce ai făcut schimbări locale:

```powershell
# Vezi ce ai modificat
git status

# Adaugă toate schimbările
git add .

# Commit cu mesaj
git commit -m "Updated KeyAuth Owner ID"

# Push pe GitHub (va trigui build automat)
git push
```

### Pull schimbări de pe GitHub:

```powershell
git pull
```

---

## 🎨 STRUCTURA REPOSITORY:

```
Clarity.moe/
├── .github/
│   └── workflows/
│       └── build.yml          ← GitHub Actions config
├── src/
│   ├── keyauth.cpp            ← Editează Owner ID aici!
│   ├── modern_menu.cpp
│   ├── modern_theme.cpp
│   └── ...
├── thirdparty/
│   ├── imgui/
│   ├── onnxruntime/
│   └── json/
├── Clarity.sln
├── Clarity.vcxproj
├── README.md
└── .gitignore
```

---

## ✅ AVANTAJE GITHUB ACTIONS:

✅ **Build automat** la fiecare push  
✅ **Nu trebuie VS** pe PC-ul tău  
✅ **Build server Microsoft** (gratuit pentru public/private repos)  
✅ **Istoric** al tuturor build-urilor  
✅ **Artifacts** păstrate 30 zile  
✅ **Badge** cu status build în README  

---

## 🐛 TROUBLESHOOTING:

### Build Failed (roșu ❌)

1. **Click** pe build-ul failed
2. **Citește** log-ul de erori
3. **Probleme comune:**
   - Fișier lipsă → Verifică că toate fișierele sunt pe GitHub
   - Eroare compilare → Verifică că Owner ID e configurat
   - Lipsă dependency → Verifică că thirdparty/ e uploaded

### "Authentication failed" la git push

```powershell
# Folosește Personal Access Token în loc de parolă
# GitHub Settings → Developer settings → Personal access tokens
# Generate new token (classic) cu repo permissions
```

### Build durează prea mult

Normal! First build durează ~5-10 min.  
Build-urile următoare sunt mai rapide (~2-3 min).

---

## 🎉 GATA!

Acum ai:
- ✅ **Build automat** pe GitHub
- ✅ **Download Clarity.exe** fără VS local
- ✅ **Update Owner ID** direct pe GitHub
- ✅ **Build nou** la fiecare schimbare

**Nu mai depinzi de Visual Studio pe PC-ul tău!** 🚀

---

## 📝 NEXT STEPS:

1. **Upload codul** pe GitHub (Pasul 2)
2. **Configurează Owner ID** în `src/keyauth.cpp` (pe GitHub)
3. **Așteaptă** build-ul să termine
4. **Download** `Clarity.exe` din Artifacts
5. **Testează** cu license key de pe keyauth.cc
6. **Enjoy** purple UI! 💜

---

**Need help?** Citește README.md pentru detalii despre features!
