# 💜 Clarity.moe - Purple Modern Edition

![Build Status](https://github.com/YOUR_USERNAME/Clarity.moe/workflows/Build%20Clarity/badge.svg)

**Advanced AI Detection System with Modern Purple UI & KeyAuth Protection**

## ✨ Features

- 🎨 **Purple Modern UI** (RZ AIM inspired design)
- 🔐 **KeyAuth Integration** (License validation, HWID locking)
- 🛡️ **Anti-Debug Protection** (Multiple detection methods)
- 📊 **Performance Metrics** (Real-time FPS & latency graphs)
- 💜 **Smooth Animations** (Glow effects & gradients)

## 🚀 Auto-Build

This repository uses **GitHub Actions** to automatically build the project.

### Download Pre-Built Binary:

1. Go to [Actions tab](../../actions)
2. Click on the latest successful build
3. Download `Clarity-Release-x64` artifact
4. Extract `Clarity.exe`

## ⚠️ IMPORTANT - Before Running

**Configure KeyAuth Owner ID:**

1. Open `src/keyauth.cpp`
2. Line 174: Replace `"YOUR_OWNER_ID"` with your ID from [keyauth.cc](https://keyauth.cc/)
3. Push changes to trigger auto-build

## 📋 Setup

### 1. KeyAuth Configuration

```cpp
// src/keyauth.cpp - Line 174
g_keyauth = new KeyAuth(
    "Clarity",
    "YOUR_OWNER_ID",    // ← Replace with your Owner ID!
    "1.0"
);
```

### 2. Get KeyAuth Owner ID

- Go to https://keyauth.cc/
- Create account (free)
- Create new application
- Copy **Owner ID** from dashboard

### 3. Generate License Keys

- In KeyAuth dashboard: Licenses → Create License
- Choose duration (Lifetime recommended)
- Generate keys for distribution

## 🏗️ Manual Build (Optional)

If you have Visual Studio installed:

```
1. Open Clarity.sln in Visual Studio 2022
2. Configuration: Release | x64
3. Build → Build Solution (F7)
4. Output: build\Release\Clarity.exe
```

## 🎨 UI Preview

### License Screen
```
╔═══════════════════════════════════╗
║          💜 CLARITY 💜            ║
║  Advanced AI Detection System     ║
║                                   ║
║  License Key: [____________]      ║
║  [      Activate      ]           ║
║                                   ║
║  Protected by KeyAuth             ║
╚═══════════════════════════════════╝
```

### Main Dashboard
- **Sidebar:** Overview | Settings | Config | Info
- **Session Panel:** License status, Subscription, Member ID, Device ID
- **Performance:** FPS graph, Latency metrics
- **Quick Setup:** Backend, Model, Capture settings

## 🔐 Security Features

✅ **KeyAuth** - Server-side license validation  
✅ **HWID Locking** - One license per device  
✅ **Anti-Debug** - Multiple detection methods  
✅ **Integrity Checks** - Runtime tamper detection  

## 📖 Documentation

- [Quick Start](QUICK_START.md) - 5 minute setup
- [Build Instructions](BUILD_INSTRUCTIONS.md) - Detailed build guide
- [KeyAuth Setup](KEYAUTH_SETUP.md) - KeyAuth configuration
- [Configuration](CONFIGURATION.md) - All settings
- [Colors](COLORS.md) - Color palette reference

## 🎨 Color Palette

| Color | Hex | Usage |
|-------|-----|-------|
| Purple Main | `#B34DF2` | Primary accent |
| Purple Bright | `#D97FFF` | Highlights |
| Purple Dim | `#8C33BF` | Secondary |
| BG Dark | `#140814` | Main background |
| BG Medium | `#1F141F` | Panels |

## 🐛 Troubleshooting

### "Network Error" on license validation
- Check internet connection
- Allow keyauth.win through firewall

### "Invalid Owner ID"
- Verify exact Owner ID from keyauth.cc dashboard
- Rebuild after changing

### UI not showing
- Ensure model.onnx is present
- Check onnxruntime.dll exists

## 📝 License

**Commercial License** - Protected by KeyAuth

Requires valid license key to operate.

## 🙏 Credits

- **ImGui** - UI framework
- **ONNX Runtime** - AI inference
- **KeyAuth** - Authentication system

---

**Made with 💜 for Clarity.moe**

*Purple Modern UI • KeyAuth Protected • Auto-Build Ready*
