# 🛟 Help and Troubleshooting

## ❓ Common questions

**There's no keyboard on the screen when I touch a field.**
The on-screen keyboard is on unless a screen was set otherwise: **Manager → Terminals → the screen → On-screen keyboard**. Phones and tablets use their own keyboard.

**How do I close ViewTouch on a screen?**
**Manager → Close ViewTouch** (touch it twice). A computer set up only for ViewTouch then shows its home screen; **Start ViewTouch** opens it again.

**ViewTouch stopped by itself.**
A computer set up only for ViewTouch starts it again after 5 seconds. If it stops three times in a few minutes, it stays on the home screen and says so: restart the computer, or call for help.

**On a food truck, how do I get to the Manager screens?**
Touch **Orders**, then **Manager**, and enter a manager's PIN. See [Food Trucks and Retail](Food-Trucks-and-Retail).

**What's the maintainer's code?**
The code for the computer's own settings (Network, Date & Time, Updates, Remote Help, Reset), chosen at the first start. Keep it between the owner and the store's technician; it isn't anyone's staff PIN.

**Is everything up to date? Are the printers working?**
**Store Check** says when a new ViewTouch is out and what needs attention; **Manager → Network…** shows the screens, the printers and the standby server.

## 💾 Backups

- Every sale is saved at once, so a power cut loses nothing already on the screen.
- Backups are made when ViewTouch starts, every 24 hours and after every End of Day. The newest 30 are kept.
- **Store Settings → Also copy backups to** keeps a second copy on a USB drive or a network folder.
- **Store Settings → Encrypt backups** locks them with a password. Write the password down: without it nobody can open an encrypted backup.
- To restore (with ViewTouch stopped): `sudo vtmodern --data-dir /var/lib/viewtouch --restore <backup file>`

## 🛠️ For a technician

- **Remote Help** (on the home screen, with the maintainer's code) lets a technician connect over the network while it's on.
- `vtmodern-setup status` shows what the computer is set up as, and the newest backup.
- Logs: `journalctl -u vtmodern` or `journalctl -u vtmodern-kiosk`.

## 📞 Getting help

- The **[user manual (PDF)](https://github.com/ViewTouch/viewtouch/releases/download/modern-manual-0.10/ViewTouch-User-Manual.pdf)** has every screen, step by step.
- Chat on **[Discord](https://discord.com/invite/ySmH2U2Mzb)**, or report a problem on **[GitHub](https://github.com/ViewTouch/viewtouch/issues)**.
- Restaurateurs wishing training and 24/7 support should contact Gene at: **[ViewTouch Contact](http://www.viewtouch.com/contact.html)**.
