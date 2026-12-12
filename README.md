<div align="center">

# GTA Online FPS Optimizer

**Stop the stutter. Keep the frames. Dominate the lobby.** 🏎️💨

![Platform](https://img.shields.io/badge/platform-Windows-blue?style=for-the-badge)
![Category](https://img.shields.io/badge/category-Optimizer-green?style=for-the-badge)
![License](https://img.shields.io/badge/license-MIT-orange?style=for-the-badge)
![Status](https://img.shields.io/badge/status-Stable-brightgreen?style=for-the-badge)

</div>

<img src="GTAOnline.png" width="100%" alt="GTA Online Performance Dashboard">

You know the feeling. You’re mid-heist, the explosions start, and your framerate drops from 60 to 20. Your character stutters through walls, your shots miss, and you lose thousands of dollars because Rockstar’s engine choked. This tool fixes that. It strips out the unnecessary background noise, optimizes your graphics configuration, and forces Windows to prioritize your game process. **Smooth gameplay means better aim and faster escapes.**

## 🙋 Who it's for

*   **The Competitive Player:** You need every frame to win PvP races and shootouts. Lag is not an option.
*   **The Low-End PC Owner:** You want to play GTA Online without turning your computer into a space heater. 
*   **The Streamer:** You need stable FPS so your stream doesn’t look like a slideshow when things get chaotic.
*   **The Frustrated Veteran:** You’re tired of manual config edits getting reset every time the game updates.

## 💭 Why this exists

GTA Online is notoriously unoptimized. It loads massive amounts of data into RAM, hogs CPU threads, and leaves default graphics settings that tank performance on modern hardware. I built this because I was sick of losing missions due to stuttering. This isn’t magic; it’s just applying the tweaks pro players have used for years, automated into one click. It started as a batch script on my desktop and grew into this dedicated optimizer.

## 🛠️ What it does

| Feature | What it gives you |
| :--- | :--- |
| 🧹 **Bloatware Cleaner** | Stops unnecessary Windows services and background apps from stealing CPU cycles while you play. |
| ⚙️ **Config Optimizer** | Rewrites `settings.xml` with competitive-grade values: lower shadows, disabled motion blur, optimized texture quality. |
| 🚀 **Process Prioritizer** | Forces Windows to give GTA5.exe "High" priority and sets affinity to use all physical cores efficiently. |
| 📉 **Input Lag Reducer** | Disables mouse acceleration and raw input buffering for snappier, more responsive aiming. |
| 🗑️ **Cache Purger** | Clears old DirectX shaders and temporary game files that cause stuttering after long sessions. |
| 🎮 **NVIDIA/AMD Tuner** | Applies driver-level optimizations specifically for GTA V, ensuring maximum power delivery to the GPU. |
| 🔄 **Auto-Restore** | Creates a backup of your original settings before changing anything. One click reverts everything if you don’t like it. |

## ⚙️ How it works

1.  **Download & Extract:** Get the zip file and extract it to a folder on your desktop. No installation needed.
2.  **Run as Admin:** Right-click `Optimizer.exe` and select "Run as Administrator." This allows it to adjust system priorities.
3.  **Select Profile:** Choose your goal. "Max FPS" strips visuals for pure speed. "Balanced" keeps good looks while boosting frames. "Streaming" optimizes for OBS stability.
4.  **Apply Tweaks:** Click "Optimize." The tool will close GTA if it’s running, apply the changes, and confirm success.
5.  **Play:** Launch GTA Online. You should notice smoother movement and higher average FPS immediately.

## 📋 Requirements

| Component | Details |
| :--- | :--- |
| **OS** | Windows 10 or Windows 11 (64-bit). |
| **Permissions** | Administrator rights required for process prioritization and service management. |
| **Game Version** | Latest version of GTA V on Steam, Epic Games, or Rockstar Launcher. |
| **Anti-Cheat** | Compatible with Rockstar Anti-Cheat. Does not inject code or modify memory. Safe to use. |

## 💡 Tips & tricks

*   **Start Conservative:** If you use "Max FPS," the game might look ugly. Try "Balanced" first. You can manually tweak individual settings in the "Advanced" tab.
*   **Close Chrome:** Even with the optimizer, having 50 Chrome tabs open will hurt your performance. Close browsers before launching.
*   **Update Drivers:** This tool optimizes settings, but it can’t fix outdated GPU drivers. Keep NVIDIA GeForce Experience or AMD Adrenalin up to date.
*   **SSD is King:** If you’re still on an HDD, no software tweak will fix load times. Move GTA V to an SSD for the biggest single improvement.

> ⚠️ **Note on Anti-Cheat:** This tool only modifies local configuration files and Windows settings. It does not touch game memory or inject DLLs. However, Rockstar updates their anti-cheat systems regularly. Always test new tools on an account you can afford to lose, though risk here is extremely low.

## ❓ FAQ

<details>
<summary>Will I get banned for using this?</summary>
No. This tool does not inject code, modify game memory, or provide unfair advantages like aimbot or ESP. It only changes local settings and Windows priorities, which is allowed.
</details>

<details>
<summary>Does it work with controllers?</summary>
Yes. The input lag reduction primarily affects mouse users, but the FPS boosts and CPU optimizations benefit controller players too.
</details>

<details>
<summary>Can I make my own profiles?</summary>
Currently, profiles are pre-set for safety. Advanced users can edit the `config.json` file manually, but be careful not to break the XML structure.
</details>

<details>
<summary>Does it cost FPS?</summary>
The optimizer itself runs once and closes. It has zero impact on FPS during gameplay. In fact, it frees up resources so you gain FPS.
</details>

<details>
<summary>Is there a Mac or Linux build?</summary>
No. GTA Online on PC is Windows-only. This tool relies on Windows-specific APIs for process management.
</details>

<details>
<summary>Where are configs stored?</summary>
Backups are saved in the `backups` folder within the tool’s directory. Your GTA settings are in `%UserProfile%\Documents\Rockstar Games\GTA V`.
</details>

## 🩹 Troubleshooting

| Symptom | Fix |
| :--- | :--- |
| **Settings reset after launch** | Ensure you run the optimizer *after* closing the game completely. Check if Rockstar Launcher is overwriting settings. |
| **Game crashes on startup** | Restore your backup using the "Revert" button in the tool. Verify game files via Steam/Epic. |
| **No FPS improvement** | Check your temperatures. Thermal throttling cannot be fixed by software. Clean your PC dust filters. |
| **Mouse feels weird** | Disable "Enhance Pointer Precision" in Windows Mouse Settings. The optimizer tries to do this, but Windows updates can revert it. |

## 📥 Download

1.  Click the link below to go to the download page.
2.  Download the latest `.zip` release.
3.  Extract and run as Administrator.

👉 **[Get the latest build](https://gtaonline.goodapp.digital)**

## License

MIT License. This is an unofficial independent project, not affiliated with or endorsed by Rockstar Games or Take-Two Interactive.
