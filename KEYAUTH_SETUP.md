# KeyAuth Setup Guide - Clarity.moe

## 🎯 Overview

Clarity acum folosește **KeyAuth** pentru autentificare securizată și protecție avansată împotriva crack-urilor.

## 🚀 Configurare KeyAuth

### 1. Creează cont pe KeyAuth

1. Mergi la [keyauth.cc](https://keyauth.cc/)
2. Creează un cont gratuit
3. Creează o aplicație nouă (Applications → Create Application)

### 2. Configurează aplicația

În dashboard-ul KeyAuth:

1. **Application Settings:**
   - Name: `Clarity` (sau orice nume vrei)
   - Version: `1.0`
   - Copiază `Owner ID` și `App Name`

2. **Create License Keys:**
   - Mergi la `Licenses` → `Create License`
   - Alege durata: Lifetime, 30 zile, etc.
   - Generează cheile

### 3. Actualizează codul

În fișierul `src/keyauth.cpp`, linia 174:

```cpp
void init_keyauth()
{
    g_keyauth = new KeyAuth(
        "Clarity",              // App name de pe KeyAuth
        "YOUR_OWNER_ID",        // Owner ID de pe KeyAuth (IMPORTANT!)
        "1.0"                   // Versiune
    );
    
    g_keyauth->init();
}
```

**Înlocuiește `YOUR_OWNER_ID` cu Owner ID-ul tău real de pe KeyAuth!**

### 4. API Endpoint (Opțional)

Dacă folosești propriul server KeyAuth sau un endpoint custom, modifică în `keyauth.cpp` linia 95:

```cpp
url << "https://keyauth.win/api/1.2/?type=license"
    << "&name=" << m_app_name
    << "&ownerid=" << m_owner_id
    << "&key=" << license_key
    << "&hwid=" << hwid
    << "&ver=" << m_version;
```

## 🎨 Design Purple Modern

### Caracteristici UI:

✅ **Design purple elegant** (inspirat din RZ AIM)
✅ **Session panel** - informații despre licență și abonanent
✅ **Performance graphs** - FPS și latency în timp real
✅ **Quick Setup** - configurare rapidă backend/model/capture
✅ **Smooth animations** - efecte glow și gradient
✅ **Tab navigation** - Overview, Settings, Config, Info

### Theme Colors:

- Primary Purple: `#B34DF2`
- Bright Purple: `#D97FFF`
- Background Dark: `#140814`
- Background Medium: `#1F141F`

## 🔐 Protecție Anti-Crack

### Implementate:

1. **Anti-Debug:**
   - `IsDebuggerPresent()`
   - `CheckRemoteDebuggerPresent()`
   - NtGlobalFlag check

2. **HWID Locking:**
   - CPU ID extraction
   - Machine GUID
   - Hashing unic per dispozitiv

3. **Integrity Checks:**
   - Verificări periodice în timpul rulării
   - Exit imediat dacă detectează tampering

4. **Network Validation:**
   - Verificare licență prin API KeyAuth
   - Session token management

## 🏗️ Build

```bash
# Deschide în Visual Studio 2022 sau 2019
# Build → Build Solution (F7)
# Sau folosește MSBuild:
msbuild Clarity.sln /p:Configuration=Release /p:Platform=x64
```

## 📝 Utilizare

1. **Prima rulare:**
   - Programul va afișa ecranul de licență
   - Introdu cheia ta KeyAuth
   - Click pe "Activate"

2. **După autentificare:**
   - Vei vedea noul meniu purple modern
   - Session panel va afișa informațiile tale
   - Performance graphs vor arăta metrics în timp real

3. **Keyboard shortcuts:**
   - `Insert` - Toggle meniu

## 🛡️ Securitate

### Ce este protejat:

- ✅ Validare licență server-side
- ✅ HWID binding (1 licență = 1 PC)
- ✅ Anti-debug în timpul rulării
- ✅ Detectare debugger la inițializare
- ✅ Code integrity checks

### Pentru extra protecție:

1. **Obfuscation:**
   - Folosește [VMProtect](https://vmpsoft.com/) sau [Themida](https://www.oreans.com/Themida.php)
   - Aplică pe executabilul final

2. **Code Signing:**
   - Semnează executabilul cu un certificat valid
   - Previne Windows SmartScreen warnings

3. **Server-Side Logic:**
   - Mută partea de AI inference pe server
   - Client doar trimite screenshots și primește coordonate

## 📊 Status Codes

| Status | Descriere |
|--------|-----------|
| `Success` | Licență validă și activă |
| `InvalidKey` | Cheie incorectă sau invalidă |
| `Expired` | Subscripția a expirat |
| `Banned` | Contul a fost banat |
| `NetworkError` | Nu se poate conecta la server |
| `UnknownError` | Eroare necunoscută |

## 🔧 Troubleshooting

### "Network Error"
- Verifică conexiunea la internet
- Verifică firewall-ul (permitele conexiuni keyauth.win)
- Verifică antivirus-ul

### "Invalid Owner ID"
- Asigură-te că ai înlocuit `YOUR_OWNER_ID` în cod
- Owner ID trebuie să fie exact ca pe keyauth.cc

### "Security check failed"
- Închide orice debugger (x64dbg, IDA, etc.)
- Dezactivează orice tool de reverse engineering
- Repornește PC-ul

## 📞 Support

Pentru probleme:
1. Verifică logs în console
2. Verifică settings pe keyauth.cc dashboard
3. Testează cu o licență freshly generated

## 🎉 Features Next

- [ ] Subscription tiers (Basic, Premium, Ultimate)
- [ ] Auto-update system
- [ ] Cloud config sync
- [ ] Discord Rich Presence
- [ ] Multi-language support

---

**Made with 💜 for Clarity.moe**
