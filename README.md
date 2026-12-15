# ⚔️ Shonen Clash

> A 2D mobile fighting game featuring a crossover of shonen anime characters, built with ActionScript 3 (Adobe AIR) for Android.

![Platform](https://img.shields.io/badge/platform-Android-3DDC84?logo=android&logoColor=white)
![Engine](https://img.shields.io/badge/engine-ActionScript%203%20%2F%20AIR-red)
![Status](https://img.shields.io/badge/status-in%20development-orange)

<!-- Add gameplay screenshots / GIFs here -->
<img width="1520" height="720" alt="image" src="https://github.com/user-attachments/assets/6ab86766-45fe-4117-bba6-544d99e3f641" />
<img width="1520" height="720" alt="image" src="https://github.com/user-attachments/assets/5db493f0-9067-4a68-82e4-6f9763b29f8d" />

<!-- ![Gameplay](docs/screenshot-gameplay.png) -->
<img width="1520" height="720" alt="image" src="https://github.com/user-attachments/assets/c1df8a9e-bdaa-44b8-96f5-daa5ae58f576" />

## 📖 About

**Shonen Clash** is a 2D fighting game that brings characters from many shonen anime together in one arena. It is built for mobile devices with touch controls, a UI inspired by *Bleach: Rebirth of Souls*, and support for MUGEN stages.

## ✨ Features

### Game Modes
- **Tag Mode**: build a team of several fighters with *assist* and *switch* mechanics, complete with cut-ins and entrance effects. HP, ki, reverse action, and spirit drive are shared across the team.
- **Mosou Mode**: a wave-based horde mode with a dedicated HUD (player panel, HP, Qi, and energy meters).
- **LAN Multiplayer** *(in development)*: play together over a local network.

### UI & Controls
- **Main menu and sub-menus** styled after Bleach: Rebirth of Souls, with animated footer buttons.
- **ScreenPad** (on-screen touch buttons), fully remade: drawn entirely in code, with press effects, haptic feedback, and PlayStation-style icons.
- **Battle HUD** in a Bleach-inspired style (Spirit Drive, Assist bar, and more).
- **Loading screen** and **Victory screen** with character portraits.

### Stages
- Supports **MUGEN stages** through conversion to a `stage.json` + PNG format (parallax, effects, and floor reflections).
- Converted stages are placed in `maps/<id>/`.

### Online Updates
- In-game update checks straight from GitHub, with dialogs styled after Bleach: Rebirth of Souls.
- **Fighter** assets are downloaded online from GitHub on first launch, which keeps the APK size small.

## 📲 Installation (Android)

1. Go to the [Releases](https://github.com/RizkyRaya/Shonen-Clash/releases) page and download the latest APK.
2. Allow **installation from unknown sources** in your device settings.
3. Install the APK and launch the game.
4. On first launch, the game will download the fighter assets. The download is large, so a **Wi-Fi** connection and enough free storage are recommended.

## 🛠️ Development

This project does not use a Flash Builder project. ActionScript code is edited directly in **[JPEXS Free Flash Decompiler](https://github.com/jindrapetrik/jpexs-decompiler)** on `Final Flash.swf`, then packaged as an AIR application for Android.

### Code structure (overview)

```
net/play5d/game/bvn/
├── ui/            # menus, HUD, victory, loading
├── state/         # game screens/states (fighter select, etc.)
├── ctrl/          # game controllers (tag, mosou, camera)
├── fighter/       # fighter logic
├── map/           # stage loaders, including MUGEN stages
├── mob/           # mobile-specific features
│   └── screenpad/ # touch buttons
├── data/          # data/VO classes
└── utils/         # utilities (updater, etc.)
```

### Adding MUGEN stages

MUGEN stages are converted into a `maps/<id>/` folder containing `stage.json`, PNG layers, and a preview image. That folder is read by `JsonMapMain` / `JsonMapLoader` when the stage loads.

## 🗺️ Roadmap

- [ ] LAN Multiplayer
- [ ] Performance optimization for MUGEN stages (RAM/CPU)
- [ ] More characters and stages
- [ ] UI and animation polish

## 🤝 Contributing

Suggestions, bug reports, and pull requests are welcome.
1. Fork this repository
2. Create a new branch (`git checkout -b new-feature`)
3. Commit your changes
4. Open a Pull Request

For bugs, please open an [issue](https://github.com/RizkyRaya/Shonen-Clash/issues) and include your device model, Android version, and steps to reproduce the problem.

## 🙏 Credits

- Base engine: the `net.play5d` package (Bleach vs Naruto), credit to the original creators
- MUGEN stages: credit to each stage's author (e.g. Vogel)
- UI design reference: *Bleach: Rebirth of Souls*
- Developer: [@RizkyRaya](https://github.com/RizkyRaya)

## ⚠️ Disclaimer

Shonen Clash is a **non-commercial fan-made project**. All characters, names, and assets belong to their respective copyright holders. This project is not affiliated with or endorsed by any of them.

## 📄 License

The code written for this project is released under the [GNU General Public License v3.0](LICENSE).
Characters, names, and third-party assets remain the property of their respective owners.
