# FixThinkpadHotkeysSleep
Do you have a Hackintosh Thinkpad E-series or L-series? There's a solution for your hotkeys after sleep.

## Is it your problem?

Let's assume that you made a EFI for your Thinkpad and your hackintosh process went all well, but... your hotkeys doesn't work after sleep and/or your cpu fan goes super duper loud. If this your problem, let's fix it.

## Why this happens?

"The Hackintoshes' sleep is quite problematic". Everyone says this, but everything is possible.

For some reason, when the Thinkpad wakes from sleep on MacOS come together various problems like I said before. To fix this we need to enable Hibernation. Because when hibernation (S4) isn't on, comes the sleep (S3) and his various problems. But when the laptop goes to hibernation, turn off a lot of things and when you press the power button goes to a full wake with the hotkeys working and cpu fan stays normal.

## List of Thinkpads that we already did the process

- Thinkpad E14 Gen 1 (i5-10210u)

> If your thinkpad isn't here, feel free to do the whole process and make a PR (Pull Request) to add your Thinkpad to this list.

## What to do?

First you need to set the `hibernatemode` to 25, to enable the True Hibernation. Just put this in Terminal and press enter.

```bash
  sudo pmset -a hibernatemode 25
```
> It'll request your password.

Second you need to see if the hibernation is working. Press the sleep option in MacOS sidebar. Just leave until the power button's led goes pulsing...
Is it not pulsing? Is it still on? More things to do:

Now you need to see if you really need DevirtualiseMMIO quirk. Let's get some things:

- Do you have DevirtualiseMMIO enabled in Booter -> Quirks (in your config.plist)? Leave enabled.
- Download [MmioDevirt](https://github.com/corpnewt/MmioDevirt) from CorpNewt
- Set up your EFI to Opencore Debug Version ([a little explanation about this](https://dortania.github.io/OpenCore-Install-Guide/troubleshooting/debug.html))
- Reboot and get the Opencore Log in your EFI partition
- Now open the MmioDevirt and press `A` then press `L` and drag/put your last Opencore Log to Terminal
- Press `P` to get the result.

- If the message is "No MMIO devirt entries found!", you're fine! Just disable the DevirtualiseMMIO quirk and try hibernation again.
- If not, you need to set up your MMIO whitelist ([More information](https://dortania.github.io/OpenCore-Install-Guide/extras/kaslr-fix.html#using-devirtualisemmio))

Ok, now the led of power button is pulsing or completely off. You will wake the laptop pressing the power button and... black screen, or a login screen just a bit strange...
You'll need to enable the "Fix black screen on wake from hibernation for Lenovo Thinkpad T490" in UEFI -> ReservedMemory to fix that!

**Observation: Every time you change something in your config.plist, reboot the system to see the effects!**

Okay, is it working? No? Oh, dude... Somethings that can helps (one for attempt to sleep/hibernate):

- Add [HibernationFixup](https://github.com/acidanthera/HibernationFixup) and this `hbfx-ahbm=55` to your boot-args
- Set **HibernateMode** in Misc -> Boot to `NVRAM`

And if it's still not working, still get into S3 state (sleep) instead of S4 state (hibernation), try this (one command at time):

```
sudo rm /var/vm/sleepimage
sudo touch /var/vm/sleepimage
sudo chflags uchg /var/vm/sleepimage
```

If it's showing a "CMOS Checksum Bad" or something like that, you'll need to play with the RTC ranges (I'm working in a helper cli for that): [Dortania Guide for that](https://dortania.github.io/OpenCore-Post-Install/misc/rtc.html).

And if you getting the Menu Boot Picker from Opencore, you can skip it enabling it the quirk HibernationSkipsPicker in Misc -> Boot in your config.plist.

## Need a help?

The issues section can be used for that, but please provide a lot of details of your issue and try things looking for on the internet. And you aware that I'll close issues due inactivity.

## Thanks for helping

- @mrzeitgeist (folk, argentina bird, turkey bird, etc...)
- @corpnewt (it was crucial your help)
- This [guide](https://github.com/5T33Z0/OC-Little-Translated/tree/main/Content/04_Fixing_Sleep_and_Wake_Issues/Changing_Hibernation_Modes) from 5T33Z0
- [Dortania Guide](https://dortania.github.io/OpenCore-Install-Guide/) (of course!)
