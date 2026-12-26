# PoE2 Gear Finder

A small Windows app for Path of Exile 2 that floats over the game:

- **Gear finder**: searches the official trade site for cheap items with the stats your build wants, rates each
  one, and compares it with what you are wearing.
- **Currency**: live prices for currency, omens, runes, essences and more, in Divine, Chaos or Exalted Orbs.

It is a fan-made tool and is not affiliated with or endorsed by Grinding Gear Games.

This page holds the installer and update files only.

## Install

1. Download [**PoE2GearFinder-win-Setup.exe**](https://github.com/DEvolve101/poe2-gear-finder-releases/releases/latest/download/PoE2GearFinder-win-Setup.exe).
2. Run it. Windows will probably show a blue "Windows protected your PC" box, because the installer isn't
   signed with a paid certificate. Choose **More info**, then **Run anyway**.
3. The app starts and adds itself to the Start menu and the Desktop. No administrator rights are needed.
4. Paste in your key and press **Unlock**.

Needs Windows 10 or 11 (64-bit). Uninstall it from Settings > Apps like any other app.

## You need a key

The app asks for a key the first time it starts. You get one from the person who shared the app with you.
It is saved on your PC and not asked for again.

- A key is personal: it carries a label saying whose it is, the day it was made and, sometimes, a last day.
  It is checked on your PC. No server is involved and nothing about the key is sent anywhere.
- To see whose key is in use, or to remove it, press **About & updates** at the bottom right of the window.
- If the app says a key has ended or has been turned off, ask for a new one.

## Updates

The app checks for a new version each time it starts (and every few hours while it is open). When one has been
downloaded, a strip appears at the bottom of the window: **Version x.y.z is ready. Restart**.

To check yourself, press **About & updates** at the bottom right of the window, then **Check for updates**. The
same panel shows the version, whose key is in use, and where the app's log file is. The version you
are running is shown in the window's title bar.

If you installed version 1.1.1 or older and it never offers an update, download the installer above and run it
over your copy. Your settings and key are kept.

## Signing in to Path of Exile (optional)

The gear tab has a **Sign in to Path of Exile** button, at the bottom of **Build and guide setup** (press **Change build**). It opens the real pathofexile.com login page in a window
of the app's own built-in browser, with the address shown at the top. You sign in there yourself (email, Steam,
Epic Games, Xbox Live or PlayStation Network), as in a normal browser. The app never sees, fills in or copies your
password, codes or cookies, and uses the signed-in browser only for the same trade-site lookups it makes when
signed out.

The login is kept on your PC in `%APPDATA%\PoE2GearFinder\WebView2`. To remove it, press the same button and use
**Log Out** on the site, or close the app and delete that folder (that also resets the app's saved settings and gear).

## Using it

- **Stay on top** keeps the window above the game. Run the game in windowed or borderless mode for that to work.
- **Alt+Shift+C** shows the window, or hides it when it is already in front.
- **Snap to…** snaps the window to an edge of the screen.
- Your level and character are picked up from the game by themselves.
- **Add gear from the game**: press the button, then in the game hover each item you are wearing and press
  Ctrl+C. Each one drops into its slot.
- **Build guides**: pick your build in the gear tab, or add one yourself with **Add a guide from a saved page…**
  (a guide page from mobalytics.gg or maxroll.gg that you saved from your browser). The fold-out under that button,
  **How to add a guide, and which site to use**, has the steps. The file is read on your PC; no guide site is contacted.
- Buying always happens on the official trade site. The app can open the right page there for you; it never
  buys anything and never messages a seller.

## What the app reads on your PC

- **The game's log file** (`logs\Client.txt` in the game's folder), only for the lines that say a character
  reached a level. That is how it knows your character's name, class and level.
- **The clipboard**, only while "Add gear from the game" is waiting for items (it stops by itself after five minutes
  without a new item), and only text that looks like a copied game item is used.
- **Nothing from the game itself.** It does not read the game's memory, files or network traffic, and it does
  not press keys or click in the game.

It never asks for your Path of Exile account, password or session cookie.

## What it sends over the internet

- Price requests to poe.ninja and poecurrency.com.
- Item searches to the official trade site's public search (pathofexile.com), paced slowly on purpose so the
  site's limits are respected.
- An update check to this page's releases.

Nothing about you or your PC is sent anywhere, and there is no telemetry. Your settings and gear stay on your
PC, in `%APPDATA%\PoE2GearFinder`.
