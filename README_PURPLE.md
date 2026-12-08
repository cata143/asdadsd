# 💜 Clarity.moe - Purple Modern Edition

<div align="center">

![Clarity](https://img.shields.io/badge/Clarity-v1.0-B34DF2?style=for-the-badge)
![KeyAuth](https://img.shields.io/badge/KeyAuth-Protected-8C33BF?style=for-the-badge)
![C++](https://img.shields.io/badge/C++-17-D97FFF?style=for-the-badge)
![ImGui](https://img.shields.io/badge/ImGui-Purple-B34DF2?style=for-the-badge)

**Advanced AI Detection System with Modern Purple UI**

</div>

---

## ✨ Features

### 🎨 Modern Purple UI (RZ AIM Style)
- ✅ **Elegant purple design** (#B34DF2, #D97FFF, #8C33BF)
- ✅ **Smooth animations** with glow effects
- ✅ **Dark purple backgrounds** (#140814, #1F141F)
- ✅ **Rounded corners** everywhere
- ✅ **Gradient backgrounds** for panels
- ✅ **Professional layout** inspired by RZ AIM

### 🔐 KeyAuth Integration
- ✅ **License authentication** via KeyAuth API
- ✅ **HWID locking** (1 license = 1 PC)
- ✅ **Subscription management** (Lifetime/Premium)
- ✅ **Session tracking** with user info
- ✅ **Server-side validation**

### 🛡️ Advanced Protection
- ✅ **Anti-debug checks**
  - IsDebuggerPresent()
  - CheckRemoteDebuggerPresent()
  - NtGlobalFlag detection
- ✅ **HWID binding**
  - CPU ID extraction
  - Machine GUID
  - Unique device hash
- ✅ **Integrity checks**
  - Runtime verification
  - Tamper detection
  - Auto-exit on compromise

### 📊 UI Components

#### **License Screen**
- Purple-themed authentication
- License key input
- Real-time validation status
- Smooth transition after auth

#### **Sidebar Navigation**
- 📊 **Overview** - Main dashboard
- ⚙️ **Settings** - Aimbot configuration
- 📁 **Config** - Profile management
- ℹ️ **Info** - About & system info

#### **Session Panel**
```
License      [Active]  (green badge)
Subscription Lifetime
Member       USERNAME
Device ID    XXXXXXXX
Model        Fortnite320.onnx
```

#### **Performance Panel**
- 📈 **FPS Graph** - Real-time capture FPS (purple line chart)
- 📉 **Latency Graph** - Pipeline latency visualization
- 🔍 **Processing Breakdown**:
  - Preprocess: 0.22 ms
  - Inference: 0.37 ms
  - Copy: 0.00 ms
  - Postprocess: 0.01 ms

#### **Quick Setup Panel**
- 🖥️ **Backend**: TensorRT (NVIDIA) / DirectML / CUDA
- 🎯 **Model**: Fortnite320.onnx / Valorant320.onnx / Apex320.onnx
- 📸 **Capture**: DDA / BitBlt / WindowsGraphicsCapture
- 🎮 **Input**: RP2040/RP2350 / Arduino / Mouse

---

## 🚀 Quick Start

### 1️⃣ Prerequisites
- Windows 10/11 (x64)
- Visual Studio 2019/2022
- KeyAuth account ([keyauth.cc](https://keyauth.cc/))

### 2️⃣ Setup KeyAuth

1. **Create account** on keyauth.cc
2. **Create application**:
   - Name: `Clarity`
   - Version: `1.0`
3. **Copy Owner ID** from dashboard
4. **Generate license keys**

### 3️⃣ Configure

Edit `src/keyauth.cpp` line 174:

```cpp
void init_keyauth()
{
    g_keyauth = new KeyAuth(
        "Clarity",              // App name
        "YOUR_OWNER_ID",        // <-- PUT YOUR OWNER ID HERE!
        "1.0"                   // Version
    );
    
    g_keyauth->init();
}
```

### 4️⃣ Build

**Option A: Visual Studio**
```
1. Open Clarity.sln
2. Configuration: Release | x64
3. Build → Build Solution (F7)
```

**Option B: Developer Command Prompt**
```batch
msbuild Clarity.sln /p:Configuration=Release /p:Platform=x64 /m
```

### 5️⃣ Run

```batch
cd build\Release
.\Clarity.exe
```

---

## 🎨 Screenshots

### License Screen
```
╔════════════════════════════════════╗
║                                    ║
║           💜 CLARITY 💜            ║
║                                    ║
║   Advanced AI Detection System     ║
║                                    ║
║  ┌──────────────────────────────┐ ║
║  │ License Key: _______________│ ║
║  └──────────────────────────────┘ ║
║                                    ║
║      [      Activate      ]        ║
║                                    ║
║      Protected by KeyAuth          ║
║                                    ║
╚════════════════════════════════════╝
```

### Main Dashboard
```
╔════════════════════════════════════════════════════════════╗
║  💜 CLARITY       │  Session Panel                        ║
║                   │  License      [Active]                ║
║  [Overview]       │  Subscription Lifetime                ║
║  [ Settings ]     │  Member       USER-XXX               ║
║  [ Config   ]     │  Device ID    HWID-XXXX              ║
║  [ Info     ]     │  Model        Fortnite320.onnx       ║
║                   │                                        ║
║  v1.0 | Lifetime  │  Performance Panel                    ║
║                   │  Capture FPS  240 fps                 ║
║                   │  ▂▃▅▇█▇▅▃▂   (purple graph)          ║
║                   │                                        ║
║                   │  Pipeline latency  0.60 ms            ║
║                   │  ▂▃▄▃▂▃▄▃▂   (purple graph)          ║
╚════════════════════════════════════════════════════════════╝
```

---

## 📁 Project Structure

```
Clarity.moe/
├── src/
│   ├── keyauth.cpp          🔐 KeyAuth authentication
│   ├── keyauth.hpp          
│   ├── modern_menu.cpp      🎨 Purple modern UI
│   ├── modern_menu.hpp      
│   ├── modern_theme.cpp     💜 Theme configuration
│   ├── modern_theme.hpp     
│   ├── main.cpp             🚀 Main entry point
│   ├── aim.cpp              🎯 Aimbot logic
│   ├── capture.cpp          📸 Screen capture
│   ├── model.cpp            🤖 AI inference
│   └── ...
├── thirdparty/
│   ├── imgui/               UI framework
│   ├── onnxruntime/         AI runtime
│   └── json/                Config parsing
├── Clarity.sln              Visual Studio solution
├── Clarity.vcxproj          Project file
├── BUILD_INSTRUCTIONS.md    📋 Build guide
├── KEYAUTH_SETUP.md         🔐 KeyAuth setup
└── README_PURPLE.md         📖 This file
```

---

## 🎨 Color Palette

| Color | Hex | Usage |
|-------|-----|-------|
| **Primary Purple** | `#B34DF2` | Buttons, active tabs, accents |
| **Bright Purple** | `#D97FFF` | Hover effects, highlights |
| **Dim Purple** | `#8C33BF` | Secondary elements |
| **Subtle Purple** | `#66268C` | Borders, inactive elements |
| **Background Dark** | `#140814` | Main background |
| **Background Medium** | `#1F141F` | Panels, cards |
| **Background Light** | `#261829` | Input fields, frames |
| **Text White** | `#F2F2F7` | Main text |
| **Text Gray** | `#B3B3BF` | Secondary text |

---

## 🔧 Configuration

### Settings Tab
```cpp
bool auto_aim = true;           // Enable/disable aimbot
float smoothing = 0.5f;         // Aim smoothing (0.0 - 1.0)
float fov = 100.0f;             // Field of view (50 - 300)
```

### Quick Setup
```cpp
Backend:      TensorRT (NVIDIA)  // GPU acceleration
Model:        Fortnite320.onnx   // Game-specific model
Capture:      DDA                // Desktop Duplication API
Capture Size: 320 (small area)   // Detection area
Input:        RP2040 / RP2350    // Hardware mouse emulation
```

---

## 🛡️ Security Features

### Anti-Debug
```cpp
// Multiple detection methods
✅ IsDebuggerPresent()
✅ CheckRemoteDebuggerPresent()
✅ NtGlobalFlag checks (PEB)
✅ Runtime periodic checks
```

### HWID Locking
```cpp
// Unique device identification
✅ CPU ID via __cpuid intrinsic
✅ Machine GUID from registry
✅ Combined hash algorithm
✅ One license per hardware
```

### License Validation
```cpp
// KeyAuth API integration
✅ HTTPS encrypted requests
✅ Server-side validation
✅ Session token management
✅ Expiry tracking
```

---

## 📊 Performance

### Typical Metrics
- **Capture FPS**: 240+ fps (DDA on RTX cards)
- **Pipeline Latency**: 0.6 ms average
  - Preprocess: 0.22 ms
  - Inference: 0.37 ms (TensorRT)
  - Postprocess: 0.01 ms
- **Memory Usage**: ~200-300 MB
- **CPU Usage**: 2-5% (most work on GPU)

---

## 🐛 Troubleshooting

### "Network Error" on license validation
- Check internet connection
- Allow keyauth.win through firewall
- Disable VPN temporarily

### "Invalid Owner ID"
- Verify Owner ID in keyauth.cpp
- Must match keyauth.cc dashboard exactly

### "Security check failed" / Instant exit
- Close any debuggers (x64dbg, IDA, etc.)
- Disable Cheat Engine
- Restart PC

### UI not showing
- Check if model.onnx is present
- Verify onnxruntime.dll is in folder
- Run as Administrator

---

## 🎯 Roadmap

- [ ] Multiple subscription tiers (Basic/Premium/Ultimate)
- [ ] Auto-update system
- [ ] Cloud config synchronization
- [ ] Discord Rich Presence integration
- [ ] Multi-language support (EN, RO, ES, FR, DE)
- [ ] Custom theme colors
- [ ] Advanced statistics dashboard
- [ ] Replay system

---

## 📄 License

**Commercial License** - Protected by KeyAuth

This software requires a valid license key to operate. Unauthorized distribution, reverse engineering, or tampering is prohibited and will result in permanent ban.

---

## 🙏 Credits

- **ImGui** - UI framework
- **ONNX Runtime** - AI inference
- **KeyAuth** - Authentication system
- **Inspired by** - RZ AIM design language

---

## 📞 Support

For issues or questions:
1. Check troubleshooting section
2. Verify KeyAuth dashboard settings
3. Review build instructions
4. Check console logs

---

<div align="center">

**Made with 💜 by Clarity Team**

*Advanced AI Detection • Purple Modern UI • KeyAuth Protected*

</div>
