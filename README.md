# MIB Addons — World of Warcraft Addons & MIB-Amp Bridge

Egyedi World of Warcraft addon csomag és Winamp stílusú zenelejátszó YouTube Music, Spotify és helyi MP3/OGG/WAV támogatással.

---

## 🇭🇺 Magyar telepítési útmutató

### 1. WoW Addonok telepítése
1. Töltsd le a **`MIB_Addon_Pack`** és a **`MIB_Amp`** `.zip` fájlokat a weboldalról vagy a [Releases](../../releases) oldalról.
2. Csomagold ki mindkettőt a World of Warcraft `Interface\AddOns\` mappájába:
   - `...\World of Warcraft\_forever_\Interface\AddOns\MIB_Keret` *(vagy `MIB_Addon_Pack`)*
   - `...\World of Warcraft\_forever_\Interface\AddOns\MIB_Amp`
3. *(Opcionális)* Saját zenékhez másold az `.mp3`, `.ogg` vagy `.wav` fájlokat a `MIB_Amp\Songs\` mappába (`Előadó\Album\Dal.mp3` szerkezetben is működik).
4. Játékon belüli parancsok: **`/mibamp`**, **`/amp`** vagy **`/zene`**.

### 2. YouTube Music & Spotify Bridge telepítése (`MASetup.exe`)
1. Töltsd le ugyanabba a mappába (pl. *Letöltések*) a **`MIB-Amp-Bridge.exe`** és a **`MASetup.exe`** fájlokat.
2. Indítsd el a **`MASetup.exe`** programot, és kattints a **Telepítés / Frissítés** gombra:
   - Automatikusan leállítja az esetleges régebbi futó Bridge folyamatot.
   - Átmásolja a `MIB-Amp-Bridge.exe` fájlt az **Asztalra** (hogy ne törlődjön ki a Letöltésekből).
   - Bekapcsolja az automatikus indulást a Windowszal, és elindítja a háttérben.
3. Az óra melletti tálcaikonok (System Tray) között jobb klikkel elérhető a **YouTube Music**, a **Spotify**, a **Rescan Songs**, a **Start with Windows** és a **Quit** menü.

---

## 🇬🇧 English Installation Guide

1. Download **`MIB_Addon_Pack`** and **`MIB_Amp`** from [Releases](../../releases) and extract them into your `Interface\AddOns\` folder.
2. Download **`MIB-Amp-Bridge.exe`** and **`MASetup.exe`** into the same folder, then run **`MASetup.exe`** and click **Telepítés / Frissítés** (Install / Update).
3. Use **`/mibamp`**, **`/amp`**, or **`/zene`** in-game to open the player. Switch between **LOCAL**, **YTM** (YouTube Music), and **SPOT** (Spotify) modes directly on the player bar.
