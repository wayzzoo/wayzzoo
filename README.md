<img src="./assets/header.svg" width="100%" alt="wayzzoo — Alex Karpov" />

<p align="center">
  <a href="https://t.me/wayzzoo">Telegram</a>　·　
  <a href="https://wayzzoo.github.io">Website</a>　·　
  <a href="https://www.linkedin.com/in/alex-krasilov-%F0%9F%90%B9-17029b3a8/">LinkedIn</a>　·　
  <a href="https://github.com/wayzzoo?tab=repositories">All repositories ↗</a>
</p>

## Hey, I'm Alex.

I wanted Telegram for macOS on my Windows laptop. A few days later I was changing the way a C++ renderer draws a blurry circle.

<a href="https://github.com/wayzzoo/Loomgram"><img src="./assets/loomgram.svg" width="100%" alt="Loomgram — a native Telegram client for Windows. Open the repository." /></a>

I'm building [Loomgram](https://github.com/wayzzoo/Loomgram), an unofficial Windows client that runs original Telegram for macOS UI components using [Loom](https://github.com/TelegramMessenger/loom-rs). WinUI 3 hosts the app, and TDLib handles Telegram.

That blurry circle was a chat avatar. My first attempt at `.blur()` blurred the initials perfectly, but the photo stayed sharp. Turns out WinUI draws the photo on a separate layer. [I wrote to the Loom developers about it.](https://github.com/TelegramMessenger/loom-rs/issues/3)

## Elsewhere in my repos

| Project | What I'm exploring |
| :--- | :--- |
| **[HorizonVM](https://github.com/wayzzoo/HorizonVM)** | Can the Nintendo Switch's Horizon OS run in a virtual machine on Apple Silicon? |
| **[Vessel](https://github.com/wayzzoo/vessel)** | What would it look like to describe Docker workloads directly in Go? |
| **[Pulsewarden](https://github.com/wayzzoo/pulsewarden)** | How do you keep uptime checks running independently of the API? A self-hosted monitor in Go and PostgreSQL. |

---

Working on a renderer or a native app? [I'd love to see it. ↗](https://t.me/wayzzoo)
