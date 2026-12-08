# 📤 Ghid Rapid - Upload pe GitHub

## 🎯 METODA CEA MAI SIMPLĂ (Fără Git):

### Pasul 1: Creează Repository
1. **Deschide browser** → https://github.com/new
2. **Login** la GitHub (sau creează cont)
3. **Setează:**
   ```
   Repository name: Clarity.moe
   Description: Advanced AI Detection with Purple UI
   Visibility: ● Private (recomandat!)
   
   ❌ NU bifa "Add a README file"
   ❌ NU bifa ".gitignore"
   ❌ NU bifa "Choose a license"
   ```
4. **Click** "Create repository"

### Pasul 2: Pregătește Fișierele

**Metoda A - Direct Upload (Simplu):**

1. **Pe pagina noului repository**, vei vedea:
   ```
   Quick setup — if you've done this kind of thing before
   ```

2. **Click** pe linkul: "uploading an existing file"

3. **Deschide File Explorer** în `C:\Users\cata\Music\Clarity.moe`

4. **Selectează TOATE fișierele și folderele:**
   - Apasă `Ctrl + A` (selectează tot)
   - SAU selectează manual:
     - `.github` folder
     - `src` folder  
     - `thirdparty` folder
     - `Clarity.sln`
     - `Clarity.vcxproj`
     - Toate fișierele `.md`
     - `.gitignore`

5. **Drag & Drop** toate fișierele în fereastra GitHub
   - SAU click "choose your files" și selectează manual

6. **Așteaptă** ca toate să se încarce (1-2 minute)

7. **Scroll jos**, în "Commit changes":
   ```
   Commit message: Initial commit - Clarity Purple Edition
   ```

8. **Click** "Commit changes" (buton verde)

9. **GATA!** Fișierele sunt pe GitHub

**Metoda B - Cu ZIP (Alternativă):**

1. **Click dreapta** pe folderul `Clarity.moe`
2. **Send to** → **Compressed (zipped) folder**
3. **Upload ZIP-ul** pe GitHub
4. GitHub va extrage automat fișierele

### Pasul 3: Verifică Upload-ul

După upload, pe pagina repository vei vedea:
```
Clarity.moe/
├── .github/
├── src/
├── thirdparty/
├── Clarity.sln
├── Clarity.vcxproj
├── README.md
└── ... (alte fișiere)
```

**Dacă vezi această structură → SUCCESS! ✅**

### Pasul 4: Pornește Build-ul

GitHub Actions va detecta automat codul și va începe build-ul.

1. **Click** pe tab-ul **"Actions"** (sus, lângă Code)

2. **Vei vedea:**
   ```
   Build Clarity
   Initial commit - Clarity Purple Edition
   ⚠️ In progress (galben) → ~5 minute
   SAU
   ✅ Success (verde) → gata!
   ```

3. **Așteaptă** până devine verde ✅

### Pasul 5: Download Executabilul

După ce build-ul e verde:

1. **Click pe build** (rândul cu ✅)

2. **Scroll jos** la secțiunea **"Artifacts"**

3. **Vei vedea:**
   ```
   📦 Clarity-Release-x64
   ```

4. **Click** pe `Clarity-Release-x64` → Download ZIP

5. **Extract ZIP-ul** → Vei avea `Clarity.exe`!

---

## 🔧 Configurare Owner ID (După Upload)

### Direct pe GitHub (Fără Git):

1. **Pe pagina repository**, deschide folderul `src/`

2. **Click** pe fișierul `keyauth.cpp`

3. **Click** pe creion ✏️ (Edit this file)

4. **Scroll** la **linia 174**:
   ```cpp
   g_keyauth = new KeyAuth(
       "Clarity",
       "YOUR_OWNER_ID",    // ← Schimbă asta!
       "1.0"
   );
   ```

5. **Înlocuiește** `YOUR_OWNER_ID` cu Owner ID-ul tău de pe keyauth.cc

6. **Scroll jos**, commit message:
   ```
   Updated KeyAuth Owner ID
   ```

7. **Click** "Commit changes"

8. **GitHub va reface build automat!**

9. **După 5 minute**, download-ul nou va fi gata în Actions

---

## 🎯 ALTERNATIVĂ - Cu Git (Pentru Avansați):

### Instalează Git:
```
Download de pe: https://git-scm.com/download/win
Instalează cu setări default
```

### Upload:
```powershell
# În PowerShell, în folderul Clarity.moe:

git init
git add .
git commit -m "Initial commit - Clarity Purple Edition"
git remote add origin https://github.com/YOUR_USERNAME/Clarity.moe.git
git branch -M main
git push -u origin main
```

**Înlocuiește `YOUR_USERNAME` cu username-ul tău GitHub!**

---

## ✅ CHECKLIST FINAL:

Înainte de upload:
- [x] Toate fișierele există
- [x] `.github/workflows/build.yml` creat
- [x] `README.md` creat
- [x] `.gitignore` creat

După upload:
- [ ] Repository creat pe GitHub
- [ ] Toate fișierele uploaded
- [ ] Actions tab arată build in progress
- [ ] Build succeeded (verde ✅)
- [ ] Downloaded Clarity.exe din Artifacts
- [ ] Owner ID configurat în keyauth.cpp
- [ ] Build refăcut cu Owner ID corect
- [ ] Testat cu license key

---

## 🐛 PROBLEME COMUNE:

### "Repository not found"
- Verifică că ești logged in
- Verifică spelling-ul numelui

### Upload-ul durează mult
- Normal pentru first upload (~2-3 minute)
- thirdparty/ folder e mare

### Build failed (roșu ❌)
- Click pe build → citește error log
- Cel mai probabil: fișier lipsă
- Verifică că toate folderele au fost uploaded

### "No workflows found"
- Verifică că `.github/workflows/build.yml` e uploaded
- Verifică că nu ai schimbat structura de foldere

---

## 🎉 SUCCESS!

După ce urmezi pașii:
- ✅ Cod pe GitHub
- ✅ Build automat funcționează
- ✅ Download Clarity.exe oricând
- ✅ Update Owner ID direct pe GitHub
- ✅ Nu mai ai nevoie de VS pe PC!

**Enjoy Clarity cu Purple Modern UI! 💜**

---

**Next:** Configurează Owner ID și testează cu license key de pe keyauth.cc!
