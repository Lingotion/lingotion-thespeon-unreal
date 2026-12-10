# lingotion-thespeon-unreal
<div align="center">

![](./Docs/data/lingotion_icon_ios_01_small.png)

[![Latest release](https://img.shields.io/github/v/release/Lingotion/lingotion-thespeon-unreal?sort=semver&style=flat)](https://github.com/Lingotion/lingotion-thespeon-unreal/releases/latest)
<a target="_blank" href="https://discord.gg/9f2HFyu5gF"><img src="https://dcbadge.limes.pink/api/server/https://discord.gg/9f2HFyu5gF?style=flat" alt="Join our Discord server" /></a>

</div>

**Capture the Art of Acting!**

**Lingotion Thespeon** is an acting engine that puts real actors in your game, using licensed clones. It captures how a line is performed, not just the sound of a voice, and performs it in real time on the player's device.

This plugin brings Thespeon to Unreal Engine 5.5 and later. Your characters deliver their lines with emotion while the game runs, fully offline on GPU or CPU, with no cloud costs or per-line fees.

Every character is a licensed clone of a real actor's performance. Our actors keep control of their performances and earn royalties when their characters are used. Thespeon is built on derivative machine learning, not generative AI: it does not invent a new voice, it derives each line from the actor's licensed performances.

Please report any encountered [issues to the Issues page](https://github.com/Lingotion/lingotion-thespeon-unreal/issues) or in the Support section of the [Lingotion Discord](https://discord.gg/9f2HFyu5gF).

Also available on [FAB](https://www.fab.com/listings/7eed6434-a9f6-4598-94ed-52d7a9666f9e).


# Features
* Runs on the player's device, fully offline: no servers, no cloud costs, no per-line fees
* Real-time performances on GPU or CPU
* Real actors who are licensed, keep control of their performances, and earn royalties when their characters are used
* Syncing in-game events with the performance
* Support for 33 emotions, with more on the way
* Custom pronunciation support with IPA notation
* Number and ordinal pronunciation
* PC and Mac platforms supported, with more coming soon
* Can be used both in Blueprint and C++

# Getting started

The process of getting started with Lingotion Thespeon consist of four main parts:
- Sign up in the Lingotion Developer Portal
- Download _.lingotion_ file(s) related to your chosen Character(s)
- Import the Thespeon Plugin to your Unreal Engine project
- Import _.lingotion_ file(s) into your Unreal Engine project

## **Developer Portal Setup**  
The _.lingotion_ file(s) are downloaded from the Lingotion developer portal. Before getting started with the plugin, we need to set up an account to download these files.
The following guide will step you through the process of creating an account at the Lingotion developer portal: 
[Get Started - Webportal](https://github.com/Lingotion/.github/blob/main/profile/portal-docs/get-started-webportal.md)  

## **Unreal Plugin Setup**  
Lingotion Thespeon is an Unreal Plugin, and easily integrated into an Unreal Engine project. The following guide will step you through the process of installing the plugin and importing the _.lingotion_ file(s) into your Unreal Project:
[Get Started - Unreal](./Docs/get-started-unreal.md)  

---

# Changelog
See [CHANGELOG.md](./CHANGELOG.md) for changes.


# Known Issues
See [known-issues.md](./Docs/known-issues.md) for a list of known issues.


# How this repository is made
This repository is published from Lingotion's internal development repository by our release pipeline. Each release lands here as one commit with its own tag, and documentation fixes can land between releases. Anything changed here directly is replaced by the next release, so we can't accept pull requests in this repository. Please report issues on the [Issues page](https://github.com/Lingotion/lingotion-thespeon-unreal/issues) or in the Support section of the [Lingotion Discord](https://discord.gg/9f2HFyu5gF) instead.


# License
![License](https://img.shields.io/badge/license-Custom-blue.svg)

This project is licensed according to the Terms of Service found at [lingotion.com/terms-of-service/](https://lingotion.com/terms-of-service/).

The package distributed on Fab is provided under the [Fab Standard License (Fab EULA)](https://www.fab.com/eula).

# Uninstalling Lingotion Thespeon 
Simply uninstalling the plugin using the Plugin Manager will not remove all Thespeon related files. To completely remove Thespeon from your project you will also have to remove the following in the content browser: 

```
Folder: All > Content > LingotionThespeon
File: ProjectSettings > Lingotion.Thespeon.license
```
