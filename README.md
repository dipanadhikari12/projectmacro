# Macro Hotbar Mod
### Developed by **DarkBlade_XDD**
**Version:** 1.0.0 | **Minecraft:** 1.20.4 | **Loader:** Fabric

---

## 📖 Description

Macro Hotbar is a Fabric client-side mod that gives you a sophisticated, fully configurable macro system triggered by a two-key combo. It adds a polished dark-themed GUI for managing your settings, and executes a hotbar slot switch **only** after a confirmed player attack—giving you a seamless combat macro experience.

---

## ✨ Features

| Feature | Details |
|---|---|
| **Open GUI Key** | Default `P` — fully remappable |
| **Macro Key** | Default `Caps Lock` — fully remappable |
| **Hotbar Slot Selector** | Buttons 1–9 to choose which slot activates |
| **Enable Toggle** | ON/OFF switch for the macro |
| **Hit Detection** | Macro only fires after a confirmed attack hit |
| **Persistent Config** | All settings saved to `.minecraft/config/macrohotbar.json` |
| **RGB Title** | Animated rainbow "Welcome, DarkBlade" with purple glow |

---

## 🎮 Usage Instructions

1. **Install** the mod `.jar` into your `.minecraft/mods/` folder alongside Fabric API.
2. **Launch** Minecraft 1.20.4 with the Fabric loader.
3. **Press `P`** to open the Macro Hotbar Settings GUI.
4. **Select** your desired hotbar slot (1–9).
5. **Toggle** "Enable Macro" to **ON**.
6. Optionally **remap** the GUI Open Key via the Rebind button.
7. **Press "Save Settings"** — your choices are saved to disk.
8. **In combat**, press `Caps Lock` immediately after landing a hit to switch to the configured slot.

> **Note:** The macro only executes if a hit is registered *first*. Pressing the macro key without landing a hit does nothing.

---

## ⚙️ Configuration File

Location: `.minecraft/config/macrohotbar.json`

```json
{
  "hotbarSlot": 1,
  "macroEnabled": true,
  "guiKeyCode": 80,
  "macroKeyCode": 280
}
```

| Field | Description | Default |
|---|---|---|
| `hotbarSlot` | Active hotbar slot (1–9) | `1` |
| `macroEnabled` | Whether the macro fires | `false` |
| `guiKeyCode` | GLFW key code for GUI open | `80` (P) |
| `macroKeyCode` | GLFW key code for macro | `280` (Caps Lock) |

---

## 🔧 Building from Source

**Requirements:** Java 21, Gradle 8+

```bash
git clone https://github.com/DarkBlade_XDD/macro-hotbar
cd macro-hotbar
./gradlew build
# Output: build/libs/macrohotbar-1.0.0.jar
```

---

## 📁 Project Structure

```
src/main/java/com/darkblade/macrohotbar/
├── client/
│   └── MacroHotbarClient.java     ← Fabric entrypoint, tick loop, macro logic
├── config/
│   └── MacroConfig.java           ← Persistent JSON config manager
├── gui/
│   └── MacroHotbarScreen.java     ← Full settings GUI with RGB title
├── keybind/
│   └── KeybindManager.java        ← Keybind registration & dynamic rebinding
└── mixin/
    └── PlayerAttackMixin.java     ← Intercepts attack events for hit detection
```

---

## ⚠️ Edge Cases Handled

- **Duplicate key guard:** GUI key and Macro key cannot share the same keycode.
- **Key listening mode:** GUI safely captures a new key without closing the screen.
- **Config sanitisation:** Out-of-range values are clamped/reset on load.
- **Macro without hit:** Pressing the macro key without a confirmed hit is silently ignored.
- **GUI open while in another screen:** The GUI only opens when no other screen is active.
- **Slot out of range:** Slot values are always clamped to 1–9 before saving and use.

---

## 📜 Credits & License

> **Developer:** DarkBlade_XDD  
> **All design, logic, and implementation:** DarkBlade_XDD  
> **Do not redistribute without crediting DarkBlade_XDD.**

Licensed under the MIT License. See `LICENSE` for details.
