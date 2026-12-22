
# ☕ ChaiVPN by Edicoral

**Your tea. Your VPN.**
[
🇷🇺 Русский](README.md) | [🇬🇧 English](README.en.md)

ChaiVPN is an independent project that brings together VPN configurations from various sources into convenient subscription groups with automatic updates.

The project features its own identity, infrastructure, and tools for managing configuration sources. ChaiVPN is designed to provide convenient access to available configurations through compatible VPN clients.

---

## ✨ Features

- 🔄 **Automatic Updates** — sources are regularly checked and processed using GitHub Actions.
- 🖤 **BLACK** — the primary group of configurations.
- 🤍 **WHITE** — an additional group of configurations for bypassing network restrictions.
- 🔴 **EXTRA** — a separate group containing additional configurations for different use cases.
- 💜 **PULSE** — a subscription parser running on Cloudflare Workers that collects and processes compatible sources.
- 📱 **VPN Client Support** — subscriptions can be used with Happ, Chumpy, and other compatible applications.
- 🌐 **Status Page** — provides information about source availability and the latest check time.
- 🛠️ **GitHub Actions** — automates source retrieval, processing, and subscription updates.

## 🔄 From obxodBS to ChaiVPN

ChaiVPN is the result of a major rework of the original **obxodBS** project.

What started as a smaller project gradually evolved into an independent platform with its own subscription groups, automation, tools, and visual identity.

The transition was more than just a name change — it marked the beginning of a new direction.

The project officially opened on **October 3**, marking the beginning of the ChaiVPN journey.

## 📸 Screenshots

### 🌐 Project Website

![ChaiVPN Website](screenshots/website.png)

### 📱 Subscriptions in VPN Clients

<p align="center">
  <img src="screenshots/happ.jpg" width="250">
  <img src="screenshots/v2.jpg" width="250">
  <img src="screenshots/zed.jpg" width="250">
</p>

## 📂 Project Structure

| File | Description |
|---|---|
| `index.html` | Project website and source status display |
| `status.json` | Source availability and status information |
| `sub-black.txt` | BLACK subscription |
| `sub-white.txt` | WHITE subscription |
| `sub-extra-white.txt` | EXTRA subscription |
| `.github/workflows/` | Automatic update workflows |

## ⚙️ How It Works

ChaiVPN uses GitHub Actions to periodically retrieve source files, process their configurations, and update the resulting subscription files.

After processing, the results are published to the repository and made available for use with compatible VPN applications.

ChaiVPN PULSE operates separately on Cloudflare Workers and is designed to process compatible subscription sources.

Update frequency and configuration availability depend on the condition of the original sources.

## ⚠️ Important Information

ChaiVPN is an independent project and is not an official product of any third-party VPN provider.

Configuration availability, compatibility, and performance depend on the original sources, network conditions, and the VPN client being used.

The project does not guarantee permanent availability, specific connection speeds, or compatibility with every client application.

## 📜 License

ChaiVPN is licensed under the Apache License 2.0.

You are free to use, modify, distribute, and fork the project under the terms of the license.

Original project: ChaiVPN by Edicoral.

See the [LICENSE](LICENSE) file for details.

## 👤 Author

**Edicoral aka OlenniyPenis**

If you find ChaiVPN useful, consider giving the project a ⭐ on GitHub!

---

<p align="center">
  <b>☕ ChaiVPN by Edicoral</b><br>
  <i>Your tea. Your VPN.</i>
</p>
