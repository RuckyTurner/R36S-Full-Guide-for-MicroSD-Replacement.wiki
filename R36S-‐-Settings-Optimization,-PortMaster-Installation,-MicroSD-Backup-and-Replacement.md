The R36S is easily one of the best value-for-money handheld consoles to play retro games out there. It is compact, powerful for the price, and super versatile! It runs everything from Arcade Systems to Gameboys, with pleasant surprises like Dreamcast, N64 and PSP. Even some PC games!

That said, it’s not perfect out of the box. While the hardware itself is surprisingly capable, the included microSD card is a major weak point. It is prone to data corruption, filesystem errors, and sudden failure. 
There’s also some few key configurations that are essential to get the best out of the console.

**So, I'll be covering 3 things here:**
1. We'll prepare your console for backup. You'll tweak some settings and optimize emulators to make everything as good as possible for smooth gaming (this is done first, so your ArkOS keeps these optimizations when you install it on your new MicroSD)
2. Getting ArkOS with your data out of the old microSD card into a new one (if you've played games, their saves will be kept)
3. How to install PortsMaster and get Stardew Valley running (little treat from yours truly)

**I KNOW the order seems weird, but especially if you've already started playing, marked favorites, have game saves, etc, this will keep your data as is. Probably not the most practical guide for someone who just got the console and it's totally fresh.**

**Disclaimer:** I’m not a programmer or an engineer. I’m just someone who bought this console and managed to get things working and optimized with little to no prior knowledge (it turned out to be much simpler than I expected). Given how many confused posts I’ve seen on Reddit, I’m putting this together simply to help others avoid the struggle.


## Before Buying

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

## Performance by Platform

**Excellent:**
* NES / SNES / Mega Drive
* Game Boy / GBA (flawless)
* PlayStation 1 (smooth)
* Dreamcast (surprisingly good)

**Playable, with caveats:**
* Nintendo DS: _Screen switching with L2/R2_ ; _Right analog stick simulates touch_
* PSP: _Light games run well ; Heavy games (e.g., God of War) may not run smoothly_

**Limited:** 
* For Nintendo 64, performance varies by game.

[PSP games and recommended settings](https://github.com/jserodio/rg351p-ppsspp-settings/wiki)

[N64 games and recommended settings](https://docs.google.com/spreadsheets/d/e/2PACX-1vQrnqN-SW5xPtu9Apk9qw5jcROI4f0ibio_KxkwPKk4JK5O_I6qwBbmnxNz7FDNkZ32yplxzJjD8hu8/pubhtml#)

[Dreamcast Hotkeys setup](https://github.com/southoz/dArkOS-G80CA-RE/wiki/Sega-Dreamcast-(dc))


## Essential RetroArch Hotkeys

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

* **Show battery status in the interface**: _Start → Interface Settings → Show Battery Status → Icon and Text_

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

Check [this link](https://github.com/southoz/dArkOS-G80CA-RE/wiki/Nintendo-64-(n64)) for N64 RICE plugin


## PSP Configuration / Optimization

So, for the PSP configs (still using the crappy SD card that comes with the R36S) we’re going to do a bit of a switcharoo frompc to console. This is all a long process but bear with me! you only need to do this once, and it’ll be baked into your backup forever. It's worth it I promise.

**On your PC:**
* Remove the memory card
* Download the cheat.db file [HERE](https://mega.nz/folder/KwcH2LqB#GIGhl4TBq_pe_g4AvUG_Vg)

**Copy it to:** _EASYROOMS/PSP/PPSSPP/PSP/Cheats_

**On the console (inside the PSP Emulator):**
* Press R3 → Settings

**Recommended settings:**
* Render Resolution: 1x PSP
* Frame Skip: 8
* Frame Skipping Type: FPS Percentage
* PSP Clock: 555 (use at your own risk)
* Ignore Bad Memory Access: ON
* Optional: Skip Buffer Effects → improves FPS but reduces graphics quality

## PORTMASTER INSTALLATION

We’ll now install PortMaster so you can eventually play PC games on your console. This is the last step before we move on to actually changing the microSD card.

**DON'T SKIP STEPS!**

1. Connect the MicroSD card to your PC again
2. Download Install.Full.PortMaster.sh + mono-6.12.0.122-aarch64.squashfs [here](https://mega.nz/folder/KwcH2LqB#GIGhl4TBq_pe_g4AvUG_Vg)
3. Go to EASYROOMS → find PORTS folder (if there isn't one, create it) → Paste "Install.Full.PortMaster.sh" there
4. Put the MicroSD back to your console, turn it on, find the "ports" emulator, select it, let it work.
5. Back to your computer, connect the MicroSD back to your pc (never forget to turn off the console safely through the menu)
6. Open EASYROOMS → find TOOLS → PortMaster → libs
7. Paste "mono-6.12.0.122-aarch64.squashfs" there
8. You can put the MicroSD back into the console, let it initialize, do its thing.

## PortMaster Game Installation

We’ll now install a game so you know how the process works. I’ve included Stardew Valley as a little gift, you’re welcome. Other compatible games can be found on the [Ports website](https://portmaster.games)

1. MicroSD back to your PC
2. Download StardewValley.rar [here](https://mega.nz/folder/KwcH2LqB#GIGhl4TBq_pe_g4AvUG_Vg)
3. Unzip it (Left click, extract files here)
4. Paste the .sh file + folder on EASYROMS → ports
5. MicroSD back to console to test if it's working

IT SHOULD WORK AS LONG AS YOU DON'T SKIP STEPS!

**Also, you can backup the whole EASYROMS folder to your PC to save the games, just in case some shit happens.**

and now, FINALLY

## MicroSD Backup and Replacement

Okay, that was a bit hardcore, but we’re done. I just wanted to make sure you get the best possible experience with this console. For the price, it’s honestly one of the best devices out there, and I genuinely love it so I want you to enjoy it as much as I do. This is the setup I ended up with after a some trial and error, and it gave me zero problems. No crashes, no corrupted games, nothing. I hope it works just as well for you.

1. Download [Win32 Disk Imager](https://win32diskimager.org/download/)
2. Insert the old microSD card back into your PC
3. Open Win32 Disk Imager → Click the folder icon → Create a new folder called R36S IMAGE → Before saving, name the file r36sbackup.img (make sure you manually type .img)
4. On the right side, under Device, select the drive letter where your R36S is mounted → It should show something like “R36S OS” (NOT EASYROMS)
5. Click Read

The process takes around 40 minutes to 1 hour. LET IT COOK!

Once that’s done, grab your new microSD card.

1. Plug it into your PC → You can rename it if you want
2. Right-click the Start button → Disk Management → Find your new microSD card → Delete all volumes/partitions on the new card
3. Right-click the unallocated space → New Simple Volume → Next → Next → Assign a drive letter → Do not format the volume → Finish

Your new microSD card is now ready for ArkOS

Back in Win32 Disk Imager:
1. Under the Device option, select the drive letter of your new microSD card
2. Click the folder icon and navigate to your R36S IMAGE folder → Select your backup file (r36sbackup.img)
3. Select READ and let it cook, takes time.



_**You can finally go back to your console. It might take a little longer to start this time since it’s setting everything up, but once it boots, everything should be working perfectly.**_

_I use this method so I always have a backup file that’s fully optimized, with all my settings, PortsMaster, and port games already set up. I do the “read” process in Win32 Disk Imager from time to time to back up my save files, but so far I haven’t had any problems with them._

_I also give this console as a gift sometimes, and having a ready-to-go backup that I can just upload to a microSD card with everything set up is honestly awesome. It's A LOT the first time but it’s an one-time job._

A fellow redditor provided me with his link for [Modified dArkOS firmware with hardware layer compatibility](https://github.com/southoz/dArkOS-G80CA-RE/wiki) , in case you already know how this goes

