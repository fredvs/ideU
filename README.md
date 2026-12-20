<div align="center">

![ideU](https://user-images.githubusercontent.com/3421249/68168599-96e8d100-ff69-11e9-8a79-bc31ceb06d8a.png)

# 🌍 ideU the ide. Universal.

### Multi OS · multi languages · multi compilers · voice assisted 🗣️

[![License](https://img.shields.io/badge/License-GPL-blue)](COPYING.GPL)
[![Based on](https://img.shields.io/badge/Based%20on-MSEide%20%2B%20MSEgui-orange)](https://github.com/mse-org/mseide-msegui)
[![Platforms](https://img.shields.io/badge/Platforms-Linux%20%7C%20Windows%20%7C%20BSD%20%7C%20macOS-lightgrey)](#-supported-systems)
[![Languages](https://img.shields.io/badge/Languages-16-green)](#-add-a-new-language)
[![Download](https://img.shields.io/badge/Download-Releases-brightgreen)](https://github.com/fredvs/ideU/releases)

[⬇️ Download](https://github.com/fredvs/ideU/releases) ·
[🔎 HiDPI](#-hidpi-and-wayland) ·
[♿ Accessibility](#-accessibility) ·
[🛠️ Install](#-install) ·
[⚙️ Compile](#-compile-ideu) ·
[🗣️ Voice assisted](#-voice-assisted) ·
[🌐 Languages](#-add-a-new-language)

</div>

---

ideU is based on [MSEide](https://github.com/mse-org/mseide-msegui) by Martin Schreiber,
the Pascal IDE of the MSEgui widgetset. It adds more languages, more compilers
and a voice assisted mode, and it is delivered with extra plugins.

## ✨ What is ideU?

- 🖥️ **Multi OS:** the same IDE on Linux, Windows, the BSDs and macOS.
- 🌐 **Multi languages:** the IDE speaks 16 languages, and you can add yours
  without recompiling ideU.
- 🧰 **Multi compilers:** not only Free Pascal; other compilers can be
  configured.
- 🗣️ **Voice assisted:** a mode for blind and low-vision developers. The IDE
  speaks, and every form can be reached with the keyboard. It uses **sak**
  (with espeak) or the **screen reader** of your system.
- 🔎 **HiDPI aware** on each backend (X11, Wayland, Windows, SDL).
- 🌊 **Wayland and X11 in one binary:** the Linux release includes a hybrid
  binary.
- ♿ **Screen reader compatible**, like MSEide: AT-SPI (Orca) on Linux and MSAA
  (Narrator) on Windows.
- 🔌 **Plugins included in the release binaries** (see below).

## 🌐 Supported systems

Binaries (executables) for:

| OS | Architectures |
|---|---|
| 🪟 Windows | i386, x86_64 |
| 🐧 Linux | x86_64, i386, Raspberry Pi arm32, Raspberry Pi aarch64 |
| 😈 FreeBSD | x86_64, i386, aarch64 |
| 🚩 NetBSD | x86_64, i386 |
| 🐡 OpenBSD | x86_64, i386 |
| 🐉 DragonFlyBSD | x86_64 |
| 🍎 macOS (Darwin) | x86_64, aarch64 |

⬇️ They are here: https://github.com/fredvs/ideU/releases

## 🔎 HiDPI and Wayland

ideU is compiled with the last MSEgui source (the `use/mseide-msegui`
submodule), so it has all the graphic backends of MSEgui and is HiDPI aware on
each of them: X11, Wayland, Windows and SDL. The Linux release also contains a **hybrid binary**: the same program
runs as a native Wayland client on a Wayland session and on X11 otherwise. You
can force one of them:

```bash
MSEGUIBACKEND=wayland /directory/of/ideU/ideU
MSEGUIBACKEND=x11 /directory/of/ideU/ideU
```

## ♿ Accessibility

ideU is compatible with screen readers, like MSEide:

| OS | Interface | Screen reader | Switch |
|---|---|---|---|
| 🐧 Linux | AT-SPI2 | Orca | `MSEATSPI=1` |
| 🪟 Windows | MSAA (and UI Automation text pattern) | Narrator | on by default, `MSEMSAA=0` switches it off |

You can use them **instead of** the [voice assisted](#-voice-assisted) mode with
sak and espeak, and sak can still be used instead of the screen reader: you
choose what you prefer.

## 🔌 Plugins in the release binaries

- 🎨 **fpGUI uidesigner_ext:** https://github.com/fredvs/uidesigner_ext
- 🗣️ **sak, the voice assisted kit:** https://github.com/fredvs/sak

## 🛠️ Install

1. Download the release asset of your system from
   https://github.com/fredvs/ideU/releases/
2. Unzip it.
3. Run it. The last character of `ideU` is an uppercase **U**.

```bash
# Unix
/directory/of/ideU/ideU

# macOS
/directory/of/ideU/ideU.app
```

```
:: Windows
C:\directory\of\ideU\ideU.exe
```

To start again with the default settings, delete the configuration folders:

- 🪟 Windows: `C:\Users\You_User\AppData\Local\ideU` and
  `C:\Users\You_User\AppData\Roaming\.ideu`

## ⚙️ Compile ideU

Download the last source from
https://github.com/fredvs/ideU/archive/refs/heads/main.zip, unzip it and compile
the project file `ideu/src/ideU.prj` with an ideU release.

Or from the command line, go in the directory `ideu/src/` and use:

🐧 **Linux:**

```bash
fpc -oideU -Fu/directory_of_mseide-msegui/lib/common/kernel/linux -Fu/directory_of_mseide-msegui/lib/common/* -Mobjfpc -Sh -Fcutf8 -dmse_with_zeoslib -gl -B -Xs -CX -XX -O1 -dmse_dynpo -SIcorba -FUunits -vewinhq -dusemo ideU.pas
```

🪟 **Windows:**

```
fpc.exe -oideU.exe -Fu/directory_of_mseide-msegui/lib/common/kernel/windows -Fu/directory_of_mseide-msegui/lib/common/* -Mobjfpc -Sh -Fcutf8 -dmse_with_zeoslib -B -Xs -CX -XX -O1 -WG -dmse_dynpo -SIcorba -FUunits -vewinhq -dusemo ideU.pas
```

> 📦 When ideU is compiled again, copy the new binary into `/src/ideU(.exe)` and
> replace the old binary in the release directory with it. The plugins are only
> in the release, not in the source.

## 🌐 Add a new language

ideU speaks: 🇸🇦 ar · 🇩🇪 de · 🇬🇷 el · 🌍 eo · 🇪🇸 es · 🇫🇷 fr · 🇮🇱 he · 🇮🇩 id ·
🇮🇹 it · 🇳🇱 nl · 🇵🇱 pl · 🇵🇹 pt · 🇷🇴 ro · 🇷🇺 ru · 🇺🇦 uk · 🇨🇳 zh.

To add yours:

1. Copy `/ideu/lang/ideu_empty.po` and fill all the `msgstr ""` with your
   translation.
2. Rename the file with your language code after the `_`, like `ideu_xz.po`.
3. Optionally add the translated name of your language at the end of each
   `.po` file:

```
msgid "Mylanguage [xz]"
msgstr "MyTranslatedLanguage [xz]"
```

4. Put your `.po` file in the `/ideu/lang/` folder.

It is then available in the menu **Settings - Language**. The `.po` file is
loaded each time you choose a language, so you can change it whenever you want,
and there is **no need to recompile ideU**.

## 🗣️ Voice assisted

ideU can speak in two ways, and you may use either of them:

- 🔊 **sak** (the voice assisted kit plugin), which uses **espeak**. It is
  started with the `-va` parameter, see below.
- ♿ **Your screen reader:** Orca through AT-SPI on Linux and Narrator through
  MSAA on Windows (see [Accessibility](#-accessibility)).

Each one can be used in place of the other.

### Voice assisted with sak

Start ideU with the `-va` parameter:

```bash
# Unix
/directory/of/ideU/ideU -va
```

```
:: Windows
C:\directory\of\ideU\ideU.exe -va
```

The first time, the settings form is shown on the path tab. Use the up and down
keys to check the path of the fpc compiler and the debugger.

| Keys | Settings tab |
|---|---|
| Alt+P | Path |
| Alt+M | Macros |
| Alt+S | Shortcut |
| Alt+T | Other |

Alt+O saves and closes the settings form, and Alt+F+X closes ideU. Use Alt+Tab to
move between forms. A voice assisted "Hello World" demo is included:

```bash
/directory/of/ideU/ideU -va /directory/of/ideU/demos/voiceassist/helloworld/helloworld.prj
```

More in [README_voice_assisted.TXT](README_voice_assisted.TXT).

## 📚 More documentation

- 📄 [INSTALL.TXT](INSTALL.TXT): installation, compiling, languages
- 📄 [README_mse.TXT](README_mse.TXT): the MSEide documentation (parameters and macros)
- 📄 [README_voice_assisted.TXT](README_voice_assisted.TXT): the voice assisted mode

---

👤 Fred van Stappen · fiens@hotmail.com
