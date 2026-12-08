# ⚙️ Configuration Guide

## 🔐 KeyAuth Configuration

### File: `src/keyauth.cpp` (Line 174)

```cpp
void init_keyauth()
{
    g_keyauth = new KeyAuth(
        "Clarity",              // ← App Name from keyauth.cc
        "YOUR_OWNER_ID",        // ← CHANGE THIS! Owner ID from dashboard
        "1.0"                   // ← Version (must match keyauth.cc)
    );
    
    g_keyauth->init();
}
```

### KeyAuth API Endpoint (Line 95)

Default: `https://keyauth.win/api/1.2/`

If using custom server:
```cpp
url << "https://your-domain.com/api/1.2/?type=license"
    << "&name=" << m_app_name
    << "&ownerid=" << m_owner_id
    << "&key=" << license_key
    << "&hwid=" << hwid
    << "&ver=" << m_version;
```

---

## 🎨 Theme Customization

### File: `src/modern_theme.cpp` (Line 11)

```cpp
// Purple color palette
const ImVec4 bg_dark = ImVec4(0.08f, 0.05f, 0.12f, 0.95f);         // #140814
const ImVec4 bg_medium = ImVec4(0.12f, 0.08f, 0.15f, 0.95f);       // #1F141F
const ImVec4 bg_light = ImVec4(0.15f, 0.10f, 0.18f, 0.95f);        // #261829
const ImVec4 purple_main = ImVec4(0.70f, 0.30f, 0.95f, 1.00f);     // #B34DF2
const ImVec4 purple_bright = ImVec4(0.85f, 0.50f, 1.00f, 1.00f);   // #D97FFF
const ImVec4 purple_dim = ImVec4(0.55f, 0.20f, 0.75f, 1.00f);      // #8C33BF
const ImVec4 purple_subtle = ImVec4(0.40f, 0.15f, 0.55f, 0.60f);   // #66268C
const ImVec4 text_white = ImVec4(0.95f, 0.95f, 0.97f, 1.00f);      // #F2F2F7
const ImVec4 text_gray = ImVec4(0.70f, 0.70f, 0.75f, 1.00f);       // #B3B3BF
```

### Change Colors

Want different colors? Edit RGB values:
```cpp
// Example: Blue theme instead of purple
const ImVec4 purple_main = ImVec4(0.30f, 0.60f, 0.95f, 1.00f);  // Blue
const ImVec4 purple_bright = ImVec4(0.50f, 0.75f, 1.00f, 1.00f); // Light blue
```

### Style Settings (Line 65)

```cpp
style.WindowRounding = 8.0f;        // Window corner radius
style.ChildRounding = 6.0f;         // Panel corner radius
style.FrameRounding = 6.0f;         // Input/button radius
style.ScrollbarRounding = 8.0f;     // Scrollbar radius
style.GrabRounding = 6.0f;          // Slider grab radius

style.WindowPadding = ImVec2(12.0f, 12.0f);     // Window padding
style.FramePadding = ImVec2(10.0f, 6.0f);       // Button padding
style.ItemSpacing = ImVec2(8.0f, 8.0f);         // Space between items
```

---

## 🛡️ Security Settings

### Anti-Debug Configuration

**File: `src/keyauth.cpp`**

#### Disable for Testing (NOT RECOMMENDED FOR RELEASE)

```cpp
// Line 56: Comment out debugger check
bool is_debugger_present_check()
{
    // return false;  // ← Uncomment to disable anti-debug
    
    if (IsDebuggerPresent()) return true;
    // ... rest of checks
}
```

#### Adjust Sensitivity

```cpp
// Line 115: Skip integrity check during init
bool KeyAuth::init()
{
    console::log_info("KeyAuth: Initializing...");
    
    // Comment out for less aggressive checking:
    // integrity_check();  
    
    console::log_success("KeyAuth: Initialized");
    return true;
}
```

### HWID Generation

**File: `src/keyauth.cpp` (Line 44)**

```cpp
std::string compute_hwid()
{
    std::string combined = get_cpu_id() + get_machine_guid();
    
    // Hash algorithm - change for different HWID format
    DWORD hash = 0x811c9dc5;  // FNV-1a hash
    for (char c : combined) {
        hash ^= static_cast<DWORD>(c);
        hash *= 0x01000193;
    }
    
    char result[16];
    sprintf_s(result, "%08X", hash);
    return std::string(result);
}
```

---

## 📊 UI Configuration

### Window Size & Position

**File: `src/modern_menu.cpp` (Line 528)**

```cpp
void draw_main_menu()
{
    ImGui::SetNextWindowPos(ImVec2(100, 100), ImGuiCond_FirstUseEver);     // Initial position
    ImGui::SetNextWindowSize(ImVec2(1100, 700), ImGuiCond_FirstUseEver);   // Initial size
    
    ImGui::Begin("Clarity", &g_visible, ImGuiWindowFlags_NoCollapse);
    // ...
}
```

### Sidebar Width

**File: `src/modern_menu.cpp` (Line 86)**

```cpp
void draw_sidebar()
{
    ImGui::BeginChild("Sidebar", ImVec2(220, 0), true);  // ← Width: 220px
    // ...
    ImVec2 button_size(190, 40);  // ← Button size
    // ...
}
```

### Panel Heights

```cpp
// Line 157: Session panel
ImGui::BeginChild("Session", ImVec2(0, 180), true);  // ← Height: 180px

// Line 213: Performance panel
ImGui::BeginChild("Performance", ImVec2(0, 320), true);  // ← Height: 320px
```

---

## 🎯 Performance Metrics

### Update Rate

**File: `src/modern_menu.cpp` (Line 594)**

```cpp
void render()
{
    // Update metrics (runs every frame)
    g_metrics.current_fps = 240.0f;      // ← Get real FPS from capture
    g_metrics.current_latency = 0.6f;    // ← Get real latency from pipeline
    
    // History buffer size
    int max_history = 100;  // ← Number of data points in graph
}
```

### Graph Configuration

```cpp
// Line 227: FPS graph
ImGui::PlotLines("##FPS", g_metrics.fps_history.data(), 
    static_cast<int>(g_metrics.fps_history.size()), 
    0,              // Offset
    nullptr,        // Overlay text
    0.0f,           // Min value
    300.0f,         // Max value  ← Adjust Y-axis range
    ImVec2(0, 80)   // Size       ← Graph height
);

// Line 241: Latency graph
ImGui::PlotLines("##Latency", g_metrics.latency_history.data(),
    static_cast<int>(g_metrics.latency_history.size()), 
    0, 
    nullptr,
    0.0f,           // Min
    10.0f,          // Max        ← Adjust Y-axis range
    ImVec2(0, 80)   // Size
);
```

---

## 🎮 Quick Setup Defaults

**File: `src/modern_menu.cpp` (Line 348)**

```cpp
// Backend selection
static int backend = 0;  // ← 0=TensorRT, 1=DirectML, 2=CUDA
const char* backends[] = { "TensorRT (NVIDIA)", "DirectML", "CUDA" };

// Model selection  
static int model = 0;    // ← 0=Fortnite, 1=Valorant, 2=Apex
const char* models[] = { "Fortnite320.onnx", "Valorant320.onnx", "Apex320.onnx" };

// Capture method
static int capture = 0;  // ← 0=DDA, 1=BitBlt, 2=WGC
const char* captures[] = { "DDA", "BitBlt", "WindowsGraphicsCapture" };

// Capture size
static int size = 1;     // ← 0=160, 1=320, 2=640
const char* sizes[] = { "160 (tiny)", "320 (small area)", "640 (large area)" };

// Input device
static int input = 0;    // ← 0=RP2040, 1=Arduino, 2=Mouse
const char* inputs[] = { "RP2040 / RP2350", "Arduino", "Mouse" };
```

---

## 🔊 Console Logging

### Enable/Disable Logs

**File: `src/console.cpp`**

```cpp
namespace clarity::console {

void log_info(const std::string& msg)
{
    // Comment out to disable info logs:
    std::cout << "[INFO] " << msg << "\n";
}

void log_success(const std::string& msg)
{
    // Comment out to disable success logs:
    std::cout << "[SUCCESS] " << msg << "\n";
}

void log_error(const std::string& msg)
{
    // Keep error logs enabled
    std::cerr << "[ERROR] " << msg << "\n";
}

}
```

---

## 🌐 Network Configuration

### Timeout Settings

**File: `src/keyauth.cpp` (Line 90)**

```cpp
std::string http_request(const std::string& url, const std::string& post_data = "")
{
    HINTERNET hInternet = InternetOpenA(
        "KeyAuth/1.0",              // User agent
        INTERNET_OPEN_TYPE_DIRECT,  // Connection type
        nullptr,                     // Proxy
        nullptr,                     // Proxy bypass
        0                           // Flags
    );
    
    // Add timeout:
    DWORD timeout = 30000;  // 30 seconds
    InternetSetOption(hInternet, INTERNET_OPTION_CONNECT_TIMEOUT, &timeout, sizeof(timeout));
    InternetSetOption(hInternet, INTERNET_OPTION_RECEIVE_TIMEOUT, &timeout, sizeof(timeout));
    
    // ... rest of code
}
```

---

## 📝 Build Configuration

### Optimization Level

**File: `Clarity.vcxproj`**

**Debug Build:**
```xml
<Optimization>Disabled</Optimization>
<RuntimeLibrary>MultiThreadedDebugDLL</RuntimeLibrary>
```

**Release Build:**
```xml
<Optimization>MaxSpeed</Optimization>
<RuntimeLibrary>MultiThreadedDLL</RuntimeLibrary>
<IntrinsicFunctions>true</IntrinsicFunctions>
<FunctionLevelLinking>true</FunctionLevelLinking>
```

### Additional Options

```xml
<AdditionalOptions>/utf-8 %(AdditionalOptions)</AdditionalOptions>
```

Add for extra optimization:
```xml
<AdditionalOptions>/utf-8 /O2 /GL %(AdditionalOptions)</AdditionalOptions>
```

---

## 🎨 Glow Effect Intensity

**File: `src/modern_theme.cpp` (Line 118)**

```cpp
void draw_glow_text(const char* text, ImVec2 pos, ImU32 color, float glow_strength)
{
    ImDrawList* draw_list = ImGui::GetWindowDrawList();
    
    // Adjust number of glow layers (more = stronger glow)
    for (int i = 0; i < 3; i++) {  // ← Change to 5 for more glow
        float offset = (3.0f - i) * glow_strength;  // ← Adjust multiplier
        ImU32 glow_color = ImGui::ColorConvertFloat4ToU32(
            ImVec4(
                ((color >> 0) & 0xFF) / 255.0f,
                ((color >> 8) & 0xFF) / 255.0f,
                ((color >> 16) & 0xFF) / 255.0f,
                (glow_strength * 0.3f) / (i + 1)  // ← Alpha falloff
            )
        );
        // ...
    }
}
```

---

## 🔄 Session Info Update

**File: `src/modern_menu.cpp` (Line 575)**

```cpp
void init()
{
    modern_theme::apply_purple_theme();
    
    // Load session info from KeyAuth
    if (keyauth::g_keyauth && keyauth::g_keyauth->is_authenticated()) {
        const auto& user_info = keyauth::g_keyauth->get_user_info();
        g_session.member_id = user_info.username;      // ← From KeyAuth
        g_session.device_id = user_info.hwid;          // ← HWID
        g_session.subscription = user_info.subscription; // ← Sub type
        g_session.is_lifetime = user_info.is_lifetime;  // ← Lifetime flag
        g_authenticated = true;
    }
}
```

---

## 📌 Quick Reference

| Setting | File | Line | Default |
|---------|------|------|---------|
| Owner ID | keyauth.cpp | 174 | `"YOUR_OWNER_ID"` |
| Main Color | modern_theme.cpp | 14 | `#B34DF2` |
| Window Size | modern_menu.cpp | 528 | `1100x700` |
| Sidebar Width | modern_menu.cpp | 86 | `220px` |
| Graph Points | modern_menu.cpp | 44 | `100` |
| Anti-Debug | keyauth.cpp | 56-78 | Enabled |

---

**💜 Enjoy Clarity with Purple Modern UI!**
