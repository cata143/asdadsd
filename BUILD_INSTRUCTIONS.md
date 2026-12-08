# 🏗️ Build Instructions - Clarity.moe

## ✅ Fișiere create:

```
src/
  ├── keyauth.cpp          ✅ KeyAuth authentication (anti-debug, HWID, license validation)
  ├── keyauth.hpp          ✅ KeyAuth headers
  ├── modern_menu.cpp      ✅ Purple modern UI (RZ AIM style)
  ├── modern_menu.hpp      ✅ Modern menu headers
  ├── modern_theme.cpp     ✅ Purple theme configuration
  └── modern_theme.hpp     ✅ Theme headers

Updated:
  ├── main.cpp             ✅ Integrated KeyAuth + Modern Menu
  └── Clarity.vcxproj      ✅ Added new files to project
```

## 🔧 Configurare înainte de build:

### 1. KeyAuth Setup (IMPORTANT!)

Deschide `src/keyauth.cpp` și găsește linia **174**:

```cpp
void init_keyauth()
{
    g_keyauth = new KeyAuth(
        "Clarity",              // App name
        "YOUR_OWNER_ID",        // <-- SCHIMBĂ ASTA!
        "1.0"                   // Version
    );
    
    g_keyauth->init();
}
```

**Înlocuiește `"YOUR_OWNER_ID"` cu Owner ID-ul tău real de pe keyauth.cc!**

### 2. KeyAuth Account Setup

1. Mergi la [keyauth.cc](https://keyauth.cc/)
2. Creează cont gratuit
3. Creează o aplicație nouă:
   - Application name: `Clarity` (sau ce vrei tu)
   - Version: `1.0`
4. **Copiază Owner ID** din dashboard
5. Creează license keys în secțiunea "Licenses"

## 🏗️ Metoda 1: Build în Visual Studio (Recomandat)

1. **Deschide proiectul:**
   ```
   Deschide Clarity.sln în Visual Studio 2019/2022
   ```

2. **Selectează configurația:**
   - Configuration: `Release`
   - Platform: `x64`

3. **Build:**
   - Meniu: `Build → Build Solution` (sau `F7`)
   - Sau: `Build → Rebuild Solution` (Ctrl+Alt+F7)

4. **Executabil:**
   ```
   build\Release\Clarity.exe
   ```

## 🏗️ Metoda 2: Build din Command Line

### Varianta A: Developer Command Prompt

1. Deschide "Developer Command Prompt for VS 2022" (sau 2019)
2. Navigate la folder:
   ```batch
   cd C:\Users\cata\Music\Clarity.moe
   ```
3. Build:
   ```batch
   msbuild Clarity.sln /p:Configuration=Release /p:Platform=x64 /m
   ```

### Varianta B: PowerShell cu VsDevCmd

```powershell
cmd /c '"C:\Program Files\Microsoft Visual Studio\18\Community\Common7\Tools\VsDevCmd.bat" && msbuild Clarity.sln /p:Configuration=Release /p:Platform=x64 /m'
```

## ⚠️ Dependențe necesare:

Asigură-te că ai instalate:

1. **Visual Studio 2019 sau 2022** cu:
   - Desktop development with C++
   - Windows 10/11 SDK
   - C++ v143 tools (sau v142)

2. **Librării (deja în proiect):**
   - ✅ ImGui (thirdparty/imgui)
   - ✅ ONNX Runtime (thirdparty/onnxruntime)
   - ✅ JSON (thirdparty/json)
   - ✅ Windows SDK (d3d11, dxgi, dwmapi)
   - ✅ WinINet (pentru KeyAuth)

## 🐛 Troubleshooting Build Errors:

### Error: "Cannot open include file 'keyauth.hpp'"
**Fix:** Rebuildeză complet:
```
Build → Clean Solution
Build → Rebuild Solution
```

### Error: "unresolved external symbol KeyAuth"
**Fix:** Verifică că `keyauth.cpp` este în Clarity.vcxproj:
```xml
<ClCompile Include="src\keyauth.cpp" />
```

### Error: "LNK2019: unresolved external symbol for modern_menu"
**Fix:** Verifică că toate fișierele noi sunt în proiect:
```xml
<ClCompile Include="src\modern_menu.cpp" />
<ClCompile Include="src\modern_theme.cpp" />
```

### Error: "Cannot find wininet.lib"
**Fix:** Verifică că Windows SDK este instalat în Visual Studio Installer

### Error: MSBuild version issues
**Fix:** Folosește Visual Studio IDE direct, nu MSBuild din linie de comandă

## 🎨 Ce vei vedea după build:

1. **Prima rulare:**
   - Ecran purple de licență (elegant, ca RZ AIM)
   - Input pentru license key
   - Button "Activate" cu glow effect

2. **După autentificare:**
   - Sidebar navigation cu tabs (Overview, Settings, Config, Info)
   - Session panel cu:
     - License status (Active cu badge verde)
     - Subscription (Lifetime/Premium)
     - Member ID
     - Device ID (HWID)
     - Model loaded
   - Performance panel cu:
     - FPS graph în timp real (purple)
     - Latency graph
     - Processing metrics
   - Quick Setup panel:
     - Backend selector (TensorRT, DirectML, CUDA)
     - Model selector
     - Capture method
     - Input device

## 🔐 Protecții active:

✅ **Anti-Debug:**
- IsDebuggerPresent()
- CheckRemoteDebuggerPresent()
- NtGlobalFlag checks

✅ **HWID Locking:**
- CPU ID extraction (__cpuid)
- Machine GUID from registry
- Unique hash per device

✅ **License Validation:**
- Server-side KeyAuth API
- HTTPS encryption
- Session tokens

✅ **Integrity Checks:**
- Runtime debugger detection
- Periodic security checks
- Auto-exit on tampering

## 📊 Build Output:

```
Clarity.exe          - Main executable (~2-5 MB)
onnxruntime.dll      - AI inference engine
model.onnx           - AI model (asigură-te că e în folder!)
```

## 🚀 Rulare:

```batch
cd build\Release
.\Clarity.exe
```

Sau double-click pe `Clarity.exe`

## 💡 Tips:

1. **Pentru debugging:**
   - Folosește Configuration: `Debug` în loc de `Release`
   - Poți pune breakpoints în Visual Studio
   - Dar KeyAuth va detecta debugger-ul!

2. **Pentru testing fără KeyAuth:**
   - Comentează temporar anti-debug checks în `keyauth.cpp`
   - Sau setează `g_authenticated = true;` în `modern_menu.cpp`

3. **Pentru protecție extra:**
   - După build, folosește VMProtect sau Themida
   - Code signing cu certificat valid
   - Server-side inference în loc de local

## 📝 Logs:

Console-ul va afișa:
```
Clarity.moe v2.7.0 starting...
KeyAuth: Initializing...
KeyAuth: Initialized
Modern theme applied
Modern menu initialized
```

După autentificare:
```
KeyAuth: Validating license...
KeyAuth: License validated
License authenticated
```

## ✅ Verificare finală:

Înainte de rulare, verifică:
- [ ] Owner ID configurat în `keyauth.cpp`
- [ ] License keys create pe keyauth.cc
- [ ] `model.onnx` în folderul proiectului
- [ ] `onnxruntime.dll` în folder build
- [ ] Windows Defender exception adăugat (optional)

## 🎉 Build Success!

Dacă totul merge bine, vei avea:
- ✅ Executabil compilat
- ✅ Purple modern UI
- ✅ KeyAuth protection
- ✅ Anti-debug active
- ✅ License validation working

---

**Made with 💜 for Clarity.moe**
