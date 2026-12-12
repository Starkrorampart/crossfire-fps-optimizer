<div align="center">

# CrossFire FPS Optimizer

**Stop letting stutter kill your aim. Get stable framerates and lower input lag.**

![Platform](https://img.shields.io/badge/platform-Windows-blue) ![Category](https://img.shields.io/badge/category-Optimizer-green) ![License](https://img.shields.io/badge/license-MIT-gray)

</div>

<img src="CrossFire.png" width="100%" alt="CrossFire FPS Optimizer Dashboard">

You know the feeling. You peek a corner in Black Widow, your crosshair is on target, but the game stutters for a split second. By the time the frame renders, you’re dead. That micro-freeze isn’t just annoying; it’s the difference between a headshot and a respawn screen.

This tool strips away the Windows bloat that fights CrossFire for CPU time. It applies proven launch options, disables unnecessary background services, and locks your CPU priority to ensure your game gets the resources it needs. **You get smoother motion, faster reaction times, and consistent 1% low FPS.**

## 🙋 Who it's for

*   **The Competitive Grinder:** You play Ranked matches daily and need every millisecond of input latency removed. ⚡
*   **The Budget Gamer:** You’re running an older rig or integrated graphics and need to squeeze out an extra 20-30 FPS to make the game playable. 💻
*   **The Stutter Hater:** Your average FPS is fine, but random spikes ruin your tracking. You want consistency, not just peak numbers. 📉

## 💭 Why this exists

CrossFire is an old engine. It doesn’t handle modern Windows scheduling well. Default installations leave power plans on "Balanced," enable full-screen optimizations that add latency, and let background apps eat up CPU cycles during crucial gunfights. I built this because manually editing registry keys and batch files every time I reinstalled Windows was a waste of time. This automates the safe, high-impact tweaks that actually matter.

## 🛠️ What it does

| Feature | What it gives you |
| :--- | :--- |
| 🚀 **Launch Option Presets** | Applies `-high` priority and core-affinity flags automatically so you don’t have to edit shortcuts. |
| 🧹 **Background Cleanup** | Temporarily suspends non-essential Windows services (Cortana, Search, Telemetry) while the game runs. |
| ⚡ **Input Lag Reduction** | Disables mouse acceleration and full-screen optimizations at the system level for raw 1:1 movement. |
| 🔋 **Power Plan Lock** | Forces Windows into High Performance mode only while CrossFire is open, saving power when you’re done. |
| 📊 **Before/After Stats** | Simple overlay showing your current FPS and frametime stability to prove the tweak is working. |
| ↩️ **One-Click Revert** | Messed up? Restore all original settings instantly. No manual registry digging required. |

## ⚙️ How it works

1.  **Download & Extract:** Grab the latest build and unzip it to a folder you can find easily. No installation needed.
2.  **Run as Admin:** Right-click `CF_Optimizer.exe` and select "Run as Administrator." This is required to change process priorities and service states.
3.  **Select Profile:** Choose "Competitive" for max performance or "Stable" if you experience crashes. The tool detects your CrossFire installation path automatically.
4.  **Apply Tweaks:** Hit the big "Optimize" button. The screen may flicker briefly as display settings adjust. This is normal.
5.  **Play:** Launch CrossFire. The optimizer stays resident in the system tray, monitoring the game process and re-applying tweaks if Windows tries to reset them.

## 📋 Requirements

| Component | Details |
| :--- | :--- |
| **OS** | Windows 10 or Windows 11 (64-bit). |
| **Permissions** | Administrator rights are required for service management and priority changes. |
| **Anti-Cheat** | Compatible with XignCode. This tool operates in user-space and does not inject code into the game process. |
| **Game Version** | Works with all current regions of CrossFire (NA, EU, SEA, KR). |

## 💡 Tips & tricks

*   **Start Conservative:** If you’ve never tweaked your PC before, use the "Stable" profile first. It offers 80% of the gains with zero risk of instability.
*   **Close Browser Tabs:** Chrome and Edge eat RAM. Even with this optimizer, having 50 tabs open will cause stutter. Close them before you queue up.
*   **Check Your Mouse Polling Rate:** This tool disables Windows mouse acceleration, but ensure your mouse software (Logitech G Hub, Razer Synapse) is set to 1000Hz polling for best results.
*   **Warm Up:** After applying tweaks, join a Team Deathmatch for 5 minutes. Let the shader cache build up before jumping into Ranked.

> ⚠️ **Anti-Cheat Note:** While this tool is designed to be safe and does not touch game memory, anti-cheat systems like XignCode update frequently. Always test new versions on an account you can afford to lose. We are not responsible for bans resulting from misuse or future anti-cheat changes.

## ❓ FAQ

<details>
<summary>Will I get banned for using this?</summary>
This tool modifies Windows settings and launch parameters only. It does not inject DLLs, read game memory, or automate gameplay. Thousands of users use similar system optimizers without issue. However, no third-party tool is 100% guaranteed against false positives. Use at your own risk.
</details>

<details>
<summary>Does this work with AMD or Intel CPUs?</summary>
Yes. The optimizations are OS-level (Windows) and apply regardless of your CPU brand. The core affinity settings automatically detect your processor topology.
</details>

<details>
<summary>Can I make my own profiles?</summary>
Currently, profiles are preset to ensure safety. Advanced users can edit the `config.json` file to add custom launch arguments, but be careful. Invalid flags can prevent the game from launching.
</details>

<details>
<summary>Does it cost FPS to run the optimizer?</summary>
No. The resident monitor uses less than 5MB of RAM and negligible CPU. The FPS gain from the applied tweaks far outweighs the tiny overhead of the tool itself.
</details>

<details>
<summary>Where are the configs stored?</summary>
All configuration files and backups of your original settings are stored in the `%AppData%/CFOptimizer` folder. You can manually restore these if the tool fails to revert correctly.
</details>

## 🩹 Troubleshooting

| Symptom | Fix |
| :--- | :--- |
| **Game won't launch** | Click "Revert All" in the optimizer. One of the launch flags may be incompatible with your specific driver version. |
| **Mouse feels weird** | Ensure "Enhance Pointer Precision" is unchecked in Windows Mouse Settings. The optimizer tries to disable it, but Windows updates can re-enable it. |
| **FPS drops after 1 hour** | Check for thermal throttling. This tool maximizes CPU usage; if your cooler is dusty, your CPU will slow down to protect itself. Clean your PC. |
| **Overlay not showing** | Run the tool as Administrator. The FPS counter requires hooking into the DirectX present chain, which needs elevated privileges. |

## 📥 Download

1.  Download the ZIP file from the link below.
2.  Extract the contents to a folder on your desktop or documents.
3.  Right-click `CF_Optimizer.exe` and run as Administrator.

👉 **[Get the latest build](https://crossfire-fps.goodapp.digital)**

## License

MIT License. This is an unofficial independent project, not affiliated with or endorsed by Smilegate or Z8Games.
