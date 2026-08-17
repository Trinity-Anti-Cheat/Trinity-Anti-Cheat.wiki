# Introduction

These are some commonly asked questions, if your question isn't here then you can ask on the [issues](https://github.com/Trinity-Anti-Cheat/Trinity-Anti-Cheat/issues) page of the GitHub or the [Discord](https://discord.gg/Brdm4tFG9K).

## Table Of Contents
* [Why is "x" cheat not detected by Trinity?](#why-is-x-cheat-not-detected-by-trinity)
* [Is it recommended to ban based on alerts?](#is-it-recommended-to-ban-based-on-alerts)
* [Does this support DarkRP, TTT, and other gamemodes?](#does-this-support-darkrp-ttt-and-other-gamemodes)
* [Any incompatibilities with various hosts?](#any-incompatibilities-with-various-hosts)
* [I would like contribute, how?](#i-would-like-to-contribute-how)

## Why is "x" cheat not detected by Trinity?

We offer lots of detections and lots of configuration options. If something isn't detected, then it likely can be prevented using the various breaker systems we've implemented.

Some cheats can, under some circumstances, bypass. Ones that come to mind are C++ wallhacks or external wallhacks; these cheats aren't very detectable, so we've implemented a breaker (PVS server-side, Render Targets client-side) to prevent them from functioning.

If you have a cheat or script that you'd like to be reverse engineered and detected, you can contact one of the developers on our [Discord](https://discord.gg/Brdm4tFG9K) with a copy of said cheat.

## Is it recommended to ban based on alerts?

Generally not; you should look into the player manually using a spectate addon to see if they are actually cheating. Some alerts are known as "audit" alerts, and if you see those, then they are likely (but not guaranteed) to be cheating.

## Does this support DarkRP, TTT, and other gamemodes?

Yes, we support generally all main stream popular gamemodes. Various issues can occur with addons or compatibility issues so if you find any, report them.

## Any incompatibilities with various hosts?

We shouldn't have any issues with hosts, even those that modify the server with modules (like Physgun).

## I would like to contribute, how?

Read the [contributing](https://github.com/Trinity-Anti-Cheat/Trinity-Anti-Cheat/blob/main/CONTRIBUTING.md) documentation.