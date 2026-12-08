# ✅ Pre-Build Checklist

## 🔐 KeyAuth Setup

- [ ] **Cont KeyAuth creat** pe [keyauth.cc](https://keyauth.cc/)
- [ ] **Aplicație creată** în dashboard
- [ ] **Owner ID copiat** din dashboard
- [ ] **Owner ID configurat** în `src/keyauth.cpp` linia 174
- [ ] **License keys generate** în secțiunea Licenses
- [ ] **API endpoint verificat** (default: keyauth.win/api/1.2/)

```cpp
// src/keyauth.cpp - Line 174
g_keyauth = new KeyAuth(
    "Clarity",
    "YOUR_OWNER_ID",  // ← SCHIMBAT?
    "1.0"
);
```

---

## 🎨 UI Customization (Optional)

- [ ] **Culori purple** verificate în `src/modern_theme.cpp`
- [ ] **Logo text** schimbat dacă vrei (default: "CLARITY")
- [ ] **Window size** ajustat dacă e nevoie (default: 1100x700)
- [ ] **Sidebar width** OK (default: 220px)

---

## 📁 Project Files

- [ ] **Toate fișierele noi** adăugate:
  - `src/keyauth.cpp` ✅
  - `src/keyauth.hpp` ✅
  - `src/modern_menu.cpp` ✅
  - `src/modern_menu.hpp` ✅
  - `src/modern_theme.cpp` ✅
  - `src/modern_theme.hpp` ✅

- [ ] **main.cpp** updated cu includes noi ✅
- [ ] **Clarity.vcxproj** updated cu fișierele noi ✅
- [ ] **Dependencies** adăugate (wininet.lib, advapi32.lib) ✅

---

## 🔧 Visual Studio Setup

- [ ] **Visual Studio 2019 sau 2022** instalat
- [ ] **Desktop development with C++** workload
- [ ] **Windows 10/11 SDK** instalat
- [ ] **C++ v143 tools** (sau v142) instalat

---

## 📦 Dependencies

- [ ] **ImGui** present în `thirdparty/imgui/` ✅
- [ ] **ONNX Runtime** present în `thirdparty/onnxruntime/` ✅
- [ ] **model.onnx** present în root folder
- [ ] **onnxruntime.dll** va fi copiat în build folder

---

## ⚙️ Build Configuration

- [ ] **Configuration**: Release (sau Debug pentru testing)
- [ ] **Platform**: x64
- [ ] **Solution file**: Clarity.sln poate fi deschis

---

## 🛡️ Security (Optional)

### Pentru Testing:
- [ ] Anti-debug poate fi temporar disabled în `keyauth.cpp`
- [ ] Debugger checks comentate dacă testezi în VS debugger

### Pentru Release:
- [ ] Anti-debug ENABLED ✅
- [ ] HWID locking ENABLED ✅
- [ ] Integrity checks ENABLED ✅
- [ ] Obfuscation aplicat (VMProtect/Themida)
- [ ] Code signing cu certificat valid

---

## 🚀 Build Steps

### Visual Studio:
1. [ ] Deschide `Clarity.sln`
2. [ ] Verifică Configuration: `Release | x64`
3. [ ] `Build → Clean Solution`
4. [ ] `Build → Rebuild Solution` (F7)
5. [ ] Verifică output în `build\Release\Clarity.exe`

### Command Line:
1. [ ] Deschide "Developer Command Prompt for VS"
2. [ ] `cd C:\Users\cata\Music\Clarity.moe`
3. [ ] `msbuild Clarity.sln /p:Configuration=Release /p:Platform=x64 /m`
4. [ ] Verifică success message

---

## ✅ Post-Build Verification

- [ ] **Clarity.exe** exists în `build\Release\`
- [ ] **File size** ~2-5 MB (normal)
- [ ] **onnxruntime.dll** copiat în build folder
- [ ] **model.onnx** copiat sau symlink în build folder

---

## 🧪 Testing

### License Screen:
- [ ] Run `Clarity.exe`
- [ ] Purple license screen appears
- [ ] License key input field visible
- [ ] "Activate" button works

### Authentication:
- [ ] Enter valid license key
- [ ] "Validating..." appears
- [ ] Success message shows
- [ ] Main menu appears

### UI Elements:
- [ ] Sidebar navigation works (Overview, Settings, Config, Info)
- [ ] Session panel shows license info
- [ ] Performance graphs animate
- [ ] Quick Setup dropdowns work
- [ ] Purple theme applied correctly

### Anti-Debug:
- [ ] Run normally - should work ✅
- [ ] Attach debugger - should exit ❌
- [ ] Run with x64dbg - should exit ❌

---

## 🐛 Common Issues

### Build Errors

**Error**: `Cannot open include file 'keyauth.hpp'`
- [ ] Rebuild project (`Clean + Rebuild`)
- [ ] Check file exists in `src/`
- [ ] Check include path in project settings

**Error**: `unresolved external symbol KeyAuth`
- [ ] Verify `keyauth.cpp` in `Clarity.vcxproj`
- [ ] Clean and rebuild
- [ ] Check all files saved

**Error**: `Cannot find wininet.lib`
- [ ] Install Windows SDK via VS Installer
- [ ] Repair Visual Studio installation

### Runtime Errors

**Error**: "Network Error" on license validation
- [ ] Check internet connection
- [ ] Allow through firewall
- [ ] Disable VPN

**Error**: "Invalid Owner ID"
- [ ] Verify Owner ID matches keyauth.cc exactly
- [ ] No extra spaces or quotes
- [ ] Rebuild after change

**Error**: Instant crash / exit
- [ ] Close all debuggers
- [ ] Disable Cheat Engine
- [ ] Run as Administrator
- [ ] Check anti-debug settings

---

## 📊 Performance Check

After successful run:

- [ ] **FPS**: Should show capture FPS (240+ ideal)
- [ ] **Latency**: Should show ~0.6 ms pipeline
- [ ] **Graphs**: Should animate smoothly
- [ ] **Memory**: ~200-300 MB normal
- [ ] **CPU**: 2-5% normal (most work on GPU)

---

## 🎉 Success Criteria

✅ **Build Success**:
```
Build succeeded.
    0 Warning(s)
    0 Error(s)
```

✅ **Run Success**:
- Purple license screen appears
- License validates correctly
- Main menu loads with purple theme
- All UI elements functional
- Performance metrics update
- No crashes

✅ **Security Active**:
- Anti-debug blocks debuggers
- HWID locked to device
- License validated server-side
- Session tracked

---

## 📝 Final Steps

- [ ] **Test license activation** com mai multe keys
- [ ] **Test expired license** behavior
- [ ] **Test invalid key** error message
- [ ] **Test UI responsiveness**
- [ ] **Test all tabs** (Overview, Settings, Config, Info)
- [ ] **Screenshot** pentru documentation
- [ ] **Backup** license keys într-un loc sigur

---

## 🎯 Ready for Release?

Before distributing:

- [ ] All features tested ✅
- [ ] No debug code left
- [ ] No test license keys hardcoded
- [ ] Anti-debug fully enabled
- [ ] Obfuscation applied
- [ ] Code signed
- [ ] README updated
- [ ] License terms clear
- [ ] Support channel ready

---

## 📞 Need Help?

1. ✅ Check this checklist again
2. ✅ Read `BUILD_INSTRUCTIONS.md`
3. ✅ Read `KEYAUTH_SETUP.md`
4. ✅ Check `CONFIGURATION.md` for settings
5. ✅ Review console logs for errors

---

**💜 Good luck with your build!**

Remember: `Owner ID` în `keyauth.cpp` este cel mai important pas! 🔐
