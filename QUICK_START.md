# ⚡ Quick Start - 5 Minute Setup

## 🎯 Goal
Build Clarity with purple modern UI + KeyAuth protection in 5 minutes.

---

## Step 1: KeyAuth (2 minutes)

### A. Create Account
1. Go to **[keyauth.cc](https://keyauth.cc/)**
2. Sign up (free)
3. Create new application

### B. Get Owner ID
1. Dashboard → Your App
2. Copy **Owner ID** (looks like: `abc123xyz`)

### C. Configure Code
Open `src/keyauth.cpp` line **174**:

```cpp
g_keyauth = new KeyAuth(
    "Clarity",
    "abc123xyz",    // ← PASTE YOUR OWNER ID HERE!
    "1.0"
);
```

**Save the file!**

---

## Step 2: Build (2 minutes)

### Option A: Visual Studio
1. Open `Clarity.sln`
2. Configuration: `Release | x64`
3. Press `F7` (Build Solution)
4. Wait ~1-2 minutes
5. Done! → `build\Release\Clarity.exe`

### Option B: VS Developer Prompt
```batch
cd C:\Users\cata\Music\Clarity.moe
msbuild Clarity.sln /p:Configuration=Release /p:Platform=x64 /m
```

---

## Step 3: Get License Key (1 minute)

1. KeyAuth Dashboard → **Licenses**
2. Click "Create License"
3. Choose duration (Lifetime recommended)
4. Generate key
5. Copy key (looks like: `XXXX-XXXX-XXXX-XXXX`)

---

## Step 4: Run & Test (30 seconds)

1. Run `build\Release\Clarity.exe`
2. Purple license screen appears ✨
3. Paste your license key
4. Click "Activate"
5. Main menu opens 🎉

---

## ✅ Success!

You should see:
- 💜 Purple themed interface
- 📊 Session panel with your info
- 📈 Performance graphs
- ⚙️ Quick setup panel
- 🎨 Smooth animations

---

## 🐛 Something Wrong?

### Build failed?
- Check Visual Studio has C++ workload
- Check Windows SDK installed
- Try `Clean Solution` then `Rebuild`

### "Invalid Owner ID" error?
- Double-check Owner ID in keyauth.cpp
- Must be exact from dashboard
- No extra spaces or quotes
- Rebuild after changing

### License won't validate?
- Check internet connection
- Try different license key
- Check keyauth.cc dashboard (app active?)
- Disable VPN temporarily

### UI doesn't appear?
- Check `model.onnx` in folder
- Check `onnxruntime.dll` in build folder
- Run as Administrator

---

## 📚 More Info

- **Full setup**: Read `BUILD_INSTRUCTIONS.md`
- **Configuration**: Read `CONFIGURATION.md`
- **KeyAuth details**: Read `KEYAUTH_SETUP.md`
- **Color customization**: Read `COLORS.md`
- **Pre-build check**: Read `CHECKLIST.md`

---

## 🎨 What's Different?

### Before (Old UI):
```
[ Gray boring menu ]
[ Simple buttons   ]
[ No animations    ]
```

### After (Purple Modern):
```
💜 Purple elegant design (RZ AIM style)
✨ Smooth glow effects
📊 Real-time performance graphs
🎯 Session & license info panel
⚡ Quick setup interface
🌟 Professional animations
```

---

## 🔐 Security Active

✅ **KeyAuth** - License validation  
✅ **HWID Lock** - 1 license = 1 PC  
✅ **Anti-Debug** - Blocks debuggers  
✅ **Integrity** - Tamper detection  

---

## 🚀 Next Steps

1. ✅ Test all tabs (Overview, Settings, Config, Info)
2. ✅ Customize colors if wanted (COLORS.md)
3. ✅ Add extra security (VMProtect/Themida)
4. ✅ Distribute to users

---

## 💡 Pro Tips

**For testing without KeyAuth:**
```cpp
// In modern_menu.cpp, temporarily:
g_authenticated = true;  // Skip license check
```

**For custom colors:**
```cpp
// In modern_theme.cpp, change:
const ImVec4 purple_main = ImVec4(0.70f, 0.30f, 0.95f, 1.00f);
// To your preferred color
```

**For debugging with VS:**
```cpp
// In keyauth.cpp, temporarily comment:
// if (is_debugger_present_check()) return true;
```

---

## 📊 Expected Performance

- **Build time**: 1-2 minutes
- **File size**: ~2-5 MB
- **Memory usage**: ~200-300 MB
- **CPU usage**: 2-5%
- **Startup time**: < 1 second

---

## 🎉 That's It!

You now have:
- ✅ Purple modern UI
- ✅ KeyAuth protection  
- ✅ Anti-debug active
- ✅ HWID locked licenses
- ✅ Professional interface

**Total time: ~5 minutes** ⚡

---

**💜 Enjoy Clarity!**

*Don't forget to configure Owner ID before building!*
