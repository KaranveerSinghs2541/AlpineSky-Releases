# Alpine Sky

A live wallpaper for the **Lock Screen and Home Screen** on jailbroken iPhones running iOS 16. Watch the sun cross the mountains, rain hit the lake and the village lights come on after dusk.

**[Download Alpine Sky 1.0 · Public beta 4](https://github.com/KaranveerSinghs2541/AlpineSky-Releases/releases/tag/v1.0.0-beta.4)** · [All releases](https://github.com/KaranveerSinghs2541/AlpineSky-Releases/releases)

<p align="center">
  <img src="dawn.png" width="23%" alt="Pink dawn over the mountain lake">
  <img src="day.png" width="23%" alt="The alpine village in daylight">
  <img src="dusk.png" width="23%" alt="Sunset across the water">
  <img src="night.png" width="23%" alt="Stars above the lakeside village">
</p>

*Four of the six background paintings. The wallpaper adds motion, light and weather on the phone.*

## Before you install

| Requirement | Details |
| --- | --- |
| Device | iPhone in portrait orientation |
| Software | Rootless iOS 16.x jailbreak with SpringBoard tweak injection and a compatible package manager such as Sileo |
| Build | One `iphoneos-arm64` package with both `arm64` and `arm64e` SpringBoard code |
| Testing | Earlier builds ran on an iPhone X with iOS 16.7.16 and rootless palera1n. This release is a beta. Other devices and jailbreaks still need testing. |

The package does not provide a jailbreak. Check that your particular device and iOS version already support one. Stock iOS, rootful setups and iPads are outside the scope of this release. Screen shape affects cropping, particularly on 16:9 displays.

## Install

1. Choose a regular still wallpaper for both screens. Disable other live wallpaper tweaks while testing.
2. Open the [release](https://github.com/KaranveerSinghs2541/AlpineSky-Releases/releases/tag/v1.0.0-beta.4) on your iPhone. Under **Assets**, download **AlpineSky-1.0.0-beta4.deb**. The automatic ZIP and tar archives contain the release page files only.
3. Open the downloaded file in **Sileo**, confirm the package name, install and restart SpringBoard when prompted.
4. Open **Alpine Sky**. Pick **Choose a town** or **Use phone location**. Approximate location is enough. Travel updates are optional and require Always access.
5. Open **Customize** to set different effects for Home and Lock. Use **Performance** to choose a battery or frame-rate preference.

## Try it

- Double-tap open water to make ripples. Wipe the mist with one finger on a rainy day. Tap an empty area with two fingers for a brief weather reading. System gestures take priority.
- Try **Gaming** under Performance to unload the animated scene soon after you launch an app. Low Power Mode and Reduce Motion keep the scene still.
- Thunderstorms include brief lightning flashes. Disable **Distant lightning** under **Customize → Weather** or use a still mode if sensitive to flashes.
- Add your preferred weather app's widget normally. Alpine Sky leaves the Home Screen grid to iOS.

## Troubleshooting and removal

If the scene is missing, open Alpine Sky again and check that an area is selected. Try a still wallpaper pair and check for conflicts with other wallpaper tweaks. For a performance issue, check the local diagnostics in Performance.

To remove Alpine Sky, tap **Turn off and clear area**, uninstall the package in Sileo and restart SpringBoard. If SpringBoard repeatedly restarts, use your jailbreak's safe mode or disable tweak injection and remove the package.

For feedback, [open an issue](https://github.com/KaranveerSinghs2541/AlpineSky-Releases/issues) with the iPhone model, iOS version, jailbreak, package version and steps to reproduce. Leave out location, device identifiers and personal notifications.

## Privacy and credits

The app rounds your location to a 0.05° grid before saving it locally or requesting weather. Town searches use Apple geocoding. While the wallpaper is visible, forecasts normally refresh about every 30 minutes. Open-Meteo receives the rounded coordinates and the connection's IP address. If the network fails, the last forecast can remain in memory for up to three hours. iOS can delay background location updates. The app has no advertising or tracking SDK.

Weather data by [Open-Meteo](https://open-meteo.com/) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The wallpaper translates forecast codes, wind and precipitation probabilities into illustrated effects. The six landscapes were created with AI assistance. This free, noncommercial beta uses the [Open-Meteo free service](https://open-meteo.com/en/terms).

This repository distributes builds, artwork previews and installation notes. The development repository is private.
