<p align="center">
  <img src="https://raw.githubusercontent.com/Project-Elixir/docs/json/assets/banners/release_banner_v7_warm_16x9.png" alt="Project Elixir v7.0 Android 17 Cinnamon Bun" />
</p>

<br>

### Project Elixir Jenkins Device Configs — Android 17 (Cinnamon Bun · `cb`) シ

Central Jenkins build parameter registry used by **Elixir Robot** to trigger automated **Android 17 (`cb`)** official ROM builds.

[![Download Project Elixir](https://img.shields.io/sourceforge/dm/project-elixir.svg)](https://projectelixiros.com/download) <img src="https://komarev.com/ghpvc/?username=Project-Elixir&style=flat-square" alt="Project-Elixir" /> [![Download Project Elixir](https://img.shields.io/sourceforge/dt/project-elixir.svg)](https://projectelixiros.com/download)

### Maintainer Instructions

1. Create a JSON file named after your device codename (`<codename>.json`).
2. Populate your Android 17 (`cb`) build configuration:
   ```json
   {
       "DEVICE": "codename",
       "REPO": "https://github.com/ProjectElixir-Devices/android_device_<vendor>_<codename>",
       "DIR": "device/<vendor>/<codename>",
       "BUILD_TYPE": "userdebug",
       "UPLOAD_RECOVERY": true,
       "IS_PIXEL": false,
       "SHOW_STATUS": true
   }
   ```
3. Open a Pull Request to `ProjectElixir-Devices/jenkins_config` and tag a core team member in the Maintainers group.
4. Reference example: [`lynx.json`](https://github.com/ProjectElixir-Devices/jenkins_config/blob/main/lynx.json)

---

### Essential Project Elixir Links

- **Official Website:** [projectelixiros.com](https://projectelixiros.com)
- **Official Downloads:** [projectelixiros.com/download](https://projectelixiros.com/download)
- **Full Changelogs:** [projectelixiros.com/changelog](https://projectelixiros.com/changelog)
- **Maintainers Code & Documentation:** [projectelixiros.com/documentation](https://projectelixiros.com/documentation)
- **Apply for Maintainership:** [Maintainer Application Form](https://docs.google.com/forms/d/1eme8i0nXFNpv2fEfbskoANIwLUGy4KcYXssluWv6obE)
- **Telegram Updates Channel:** [@Elixir_Updates](https://t.me/Elixir_Updates)
- **Telegram Community Group:** [@Elixir_Discussion](https://t.me/Elixir_Discussion)
- **Support / Buy Me a Coffee:** [projectelixiros.com/donate](https://projectelixiros.com/donate)

<p align="center">
  <img src="https://raw.githubusercontent.com/Project-Elixir/docs/json/assets/banners/buymeacoffee_cover_4x1_bmc_light.png" alt="Project Elixir Android 17" />
</p>
