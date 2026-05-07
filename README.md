# Falcon Vault - C++ Example

> Official C++ SDK and loader example for [Falcon Vault Auth](https://vault.falconx64.store) - the authentication platform built for cheat developers.

![C++](https://img.shields.io/badge/C++-17-f34b7d?style=flat&logo=cplusplus&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Windows-0078d4?style=flat&logo=windows&logoColor=white)
![Dependencies](https://img.shields.io/badge/Dependencies-None-28a745?style=flat)
![License](https://img.shields.io/badge/License-MIT-yellow?style=flat)

---

## What is Falcon Vault?

Falcon Vault is a KeyAuth-style authentication system built by Falcon Bytes. It gives your cheat or tool:

- **HWID Lock** - bind each user to one machine
- **License Keys** - generate, sell, and track keys from the dashboard
- **Live Sessions** - see who's online right now, kick them instantly
- **Blacklist** - ban HWIDs, IPs, or usernames with one click
- **Variables** - push values to your app at runtime without recompiling
- **Plan Gating** - free vs paid feature separation built in

---

## Files

| File | Purpose |
|---|---|
| `FLAuth.h` | Core SDK - drop into **any** C++ project |
| `skStr.h` | Compile-time XOR string obfuscation - hides App ID from scanners |
| `storage.hpp` | Save / load credentials for auto-login |
| `imgui_auth.h` | Drop-in ImGui login window for internal cheats |
| `loader.cpp` | Full console loader example |
| `FalconVault-CPP.sln` | Visual Studio solution - open this |

---

## Requirements

- Visual Studio 2022
- Windows 10 SDK (included with VS)
- C++17 or later
- **No NuGet packages. No vcpkg. No external libraries.**

WinHTTP is built into Windows - that's all we use.

---

## Quick Start

**1. Open the solution**
```
FalconVault-CPP.sln → Visual Studio 2022
```

**2. Set your App ID** - open `loader.cpp` and change line 10:
```cpp
#define APP_ID_RAW "YOUR_APP_ID_HERE"
```
Get your App ID from [vault.falconx64.store](https://vault.falconx64.store) → Manage Apps → Credentials.

**3. Build**
```
Build → Release | x64 → Build Solution
```

**4. Run** - the loader opens with Login / Register / Upgrade options.

---

## Integrate into your existing ImGui cheat

Copy `FLAuth.h`, `skStr.h`, and `imgui_auth.h` into your project, then add **3 lines**:

```cpp
// 1. In DllMain or your init thread:
AuthSystem::Init("YOUR_APP_ID");

// 2. In your render function:
AuthSystem::Render();                    // draws login window
if (AuthSystem::IsLoggedIn()) {
    YourCheatMenu();                     // only shown after auth
}

// 3. Gate paid features:
if (AuthSystem::IsPaid()) {
    // aimbot, esp, etc.
}
```

Add `winhttp.lib` to your linker dependencies and you're done.

---

## FLAuth.h - API Reference

```cpp
FLAuth auth("YOUR_APP_ID", "1.0");

// Login
auto r = auth.Login("username", "password");
if (r.ok) { /* auth.username, auth.plan, auth.expires */ }

// Register (new customer - needs license key)
auto r = auth.Register("username", "password", "email", "SK-XXXX-XXXX-XXXX-XXXX");

// Upgrade (redeem key on existing account)
auto r = auth.Redeem("username", "SK-XXXX-XXXX-XXXX-XXXX");

// Server-side variable (set in dashboard, read at runtime)
std::string val = auth.GetVar("variable_name");

// Plan check
if (auth.IsPaid()) { /* paid/vip/lifetime */ }
```

---

## Dashboard

Manage your users, keys, sessions, and blacklist at:
**[vault.falconx64.store](https://vault.falconx64.store)**

Buy keys or upgrade plans on our Discord:
**[discord.gg/daY4c6kkVP](https://discord.gg/daY4c6kkVP)**

---

## Other SDKs

| Language | Repo |
|---|---|
| C# WinForms | [Falcon-Vault-CSharp-Example](https://github.com/FalconVault/CSharp-Example-main) |
| Python | [Falcon-Vault-Python-Example](https://github.com/FalconVault/Python-Example-main) |
