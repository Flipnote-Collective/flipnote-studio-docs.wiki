## Overview

Over the years, using a proxy has been the main method of connecting to unsecured Flipnote Hatena clone services (such as Sudomemo, Freenote, and Ugonote just to name a few). However, on January 17th(?), 2018, the authentication endpoint of Flipnote Hatena was shutdown permanently following the closing of various other Nintendo services. The only known Flipnote Hatena clone that utilized a work-around was Sudomemo, which used proxy authentication to verify a connecting user and based session tokens on the proxy session. Soon following on April 2nd, 2018, NAS (Nintendo Authentication Server) connections from Flipnote Studio (and Flipnote Studio 3D) were shutdown, preventing even proxy authentication from working.

Following these services shutting down, no users could access any Flipnote Hatena clones without special patching of their Flipnote Studio application. Sudomemo (status as of 5/29/2018: maintenance) took the route of developing Sudopatch, which is still in development status and not yet ready for public consumption. IPGFlip (status as of 5/29/2018: online, closed beta) took the route of developing [FlipnotePatcher](https://gitlab.com/InvoxiPlayGames/FlipnotePatcher), which is available in source code format and ready for usage with unsecured Flipnote Hatena clone services.

Below, we at Flipnote Collective aim to provide instructions on utilizing both Sudopatch and FlipnotePatcher, along with other alternative patching methods as they come.

***

## Sudopatch

Sudopatch is not yet available for use at this time. It intends to be a just-in-time patcher that is executed from within Flipnote Studio itself using the same exploitation methods as [ugopwn](http://gbatemp.net/threads/release-ugopwn.488702/). It should sport patching Flipnote Hatena connection URLs and replace the SSL certificates embedded in Flipnote Studio's ARM9 binary.

## [FlipnotePatcher](https://gitlab.com/InvoxiPlayGames/FlipnotePatcher)

FlipnotePatcher (based on the [WfcPatcher](https://github.com/AdmiralCurtiss/WfcPatcher) project) has been released by [InvoxiPlayGames](https://invoxiplaygames.uk) and is confirmed working by various members of the Flipnote Collective and deemed safe to use. It sports one-time patching of Flipnote Hatena connection URLs and Nintendo WFC URLs in a given Flipnote Studio SRL and requires a CFW on the target DSi system. It also includes the ability to specify which URLs to replace the default ones with, defaulting to IPGFlip and [Wiimmfi](https://wiimmfi.de/).

Instructions on how to use FlipnotePatcher will be included here at a later date.