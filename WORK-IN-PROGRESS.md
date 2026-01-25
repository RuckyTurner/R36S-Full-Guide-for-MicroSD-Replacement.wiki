The R36S is easily one of the best value-for-money handheld consoles to play retro games out there. It is compact, powerful for the price, and super versatile! It runs everything from Arcade Systems to Gameboys, with pleasant surprises like Dreamcast, N64 and PSP. Even some PC games!

That said, it’s not perfect out of the box. While the hardware itself is surprisingly capable, the included microSD card is a major weak point. It is prone to data corruption, filesystem errors, and sudden failure. 
There’s also some few key configurations that are essential to get the best out of the console.

**So, I'll be covering 3 things here:**
1. We'll prepare your console for backup. You'll tweak some settings and optimize emulators to make everything as good as possible for smooth gaming (this is done first, so your ArkOS keeps these optimizations when you install it on your new MicroSD)
2. Getting ArkOS with your data out of the old microSD card into a new one (if you've played games, their saves will be kept)
3. How to install PortsMaster and get Stardew Valley running (little treat from yours truly)

**Disclaimer:** I’m not a programmer or an engineer. I’m just someone who bought this console and managed to get things working and optimized with little to no prior knowledge (it turned out to be much simpler than I expected). Given how many confused posts I’ve seen on Reddit, I’m putting this together simply to help others avoid the struggle.


## Before Buying!

**Beware of Clones**

The R36S is already, technically, a “clone” inspired by the Anbernic RG35XX, but there are “clones of the clone”.

**Problematic clones usually have:**
* Inferior hardware
* Poorly optimized EmuELEC builds
* Worse performance and more crashes

Only buy from trusted sellers, with reviews confirming that it’s the original R36S.

I bought mine [here](https://pt.aliexpress.com/item/1005007171179962.html?spm=a2g0o.order_list.order_list_main.5.6879caa4sgQoSE&gatewayAdapt=glo2bra) , and it's perfect.

## Available Emulators
The R36S comes preloaded with over 15,000 games (64GB card).

**Supported Consoles:**
* NES / SNES / Mega Drive
* Game Boy / GBC / GBA
* PlayStation 1
* Dreamcast
* Nintendo DS
* Neo Geo / Arcade
* PSP (partial)
* Nintendo 64 (limited)

## Performance by Platform:

**Excellent:**
* NES / SNES / Mega Drive
* Game Boy / GBA (flawless)
* PlayStation 1 (smooth)
* Dreamcast (surprisingly good)

**Playable, with caveats:**
* Nintendo DS: _Screen switching with L2/R2_ ; _Right analog stick simulates touch_
* PSP: _Light games run well ; Heavy games (e.g., God of War) may not run smoothly_

[PSP games and recommended settings](https://github.com/jserodio/rg351p-ppsspp-settings/wiki)

**Limited:** 
* For Nintendo 64, performance varies by game.

[N64 games and recommended settings](https://docs.google.com/spreadsheets/d/e/2PACX-1vQrnqN-SW5xPtu9Apk9qw5jcROI4f0ibio_KxkwPKk4JK5O_I6qwBbmnxNz7FDNkZ32yplxzJjD8hu8/pubhtml#)


## Essential RetroArch Hotkeys (During Game)

Let's get the HOTKEY situation out of the way first:

* **Exit Game:** SELECT + START (press one time, then another).
* **Save State:** SELECT + R1.
* **Load State:** SELECT + L1.
* **Open RetroArch Menu:** SELECT + X (or Fn + X in newer ArkOS).
* **Fast Forward:** SELECT + R2.
* **Reset Game (careful):** SELECT + B.
* **Toggle Menu/Pause:** SELECT + A. 

[Detailed Keybinds](https://github.com/christianhaitian/arkos/wiki/Frequently-Asked-Questions---rg351mp#q-what-are-the-global-event-keys-and-emulator-event-keys-in-ArkOS)

## General Optimization Settings

These are basic adjustments, just trust me bro.


* **Reduce overheating (if needed):** _Start → Advanced Settings → Default Emulator Governor → ON DEMAND (instead of Performance)_

* **Show battery status in the interface**: * _Start → Interface Settings → Show Battery Status → Icon and Text_

* **Improving game image quality:** _Inside any game: → Select + X → Quick Menu → Settings → Video → Aspect Ratio → Core Provided; Bilinear Filtering → ON_

**Then:**

* _Settings → Configuration_ _→ Save Configuration on Quit → ON → Use Global Core Options File → ON_

This improves older games by smoothing out pixelated graphics.


## Optimizing N64 - RETROARCH

I did this to get the best out of N64 and so far, so good, but some games might need other emulators. For now, I'll leave this one here, given it's working alright for me:

* _Press Start → Emulator Config → N64_
* _Emulator: RetroArch_
* _Core: ParaLLEl_N64_
* _CPU Governor: Performance_

**In-Game Core Options:** 
* _Press Select + X → Core Options_
* _GFX Accuracy: Medium_
* _GFX Plugin: Rice_
* _Resolution: 640×480_

**Save Settings:** 
* _Go back to the menu → Personalization → Save Core Personalization_
* _Back out twice → Exit RetroArch_ 