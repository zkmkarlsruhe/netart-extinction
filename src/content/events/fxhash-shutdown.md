---
title: "fx(hash) shutdown"
date: "2026-08-17"
dependency: "fxhash.xyz, a generative platform built on top of the Tezos and Ethereum blockchains."
event_type: "platform-shutdown"
severity: "major"
summary: "fxhash.xyz definitively shut down on August 17, 2026, for financial reasons. At the time of shut down, the platform was hosting 28,193 generative art pieces contributed by 5,532 international artists; 2,705,350 unique editions of these pieces were collected over the 2021 - 2026."
links:
  - url: "https://x.com/fx_hash_/status/2089351038390124661?s=20"
    label: "fx(hash)'s creator statement about the shutdown"
  - url: "https://www.rightclicksave.com/article/farewell-to-fxhash-a-heartbreaking-moment-in-the-history-of-digital-art"
    label: "announcement in right click save, a few days after the shutdown, emphasizing the significance of fx(hash) for generative art and the importance of the shutdown for the history of digital art"
affected_artworks:
  - artwork: "All artworks published on fx(hash)"
    severity: total
    status: dead
    note: "The source code of all the generative artworks is on IPFS and is lost if no organization pins an IPFS node for these programs. Collectors own an IPFS address for their specific edition, but cannot generate this edition because the code is not online anymore"
fixes:
  - type: archive
    description: "The source code of all artworks is now archived on Software Heritage and on the Internet Archive."
  - type: recreate
    description: "Setup a new web frontend and an IPFS overlay on top of the code archive to recreate the gallery experience for collectors and visitors."
---

## What changed

fx(hash) was a major platform for generative art. Launched on the Tezos blockchain in November 2021, it attracted thousands of artists over the years, who have published 28,193 generative programs. Collectors have acquired 2,705,350 editions of these programs. On fx(hash), an artist uploaded the source code of a generative program and set the number of editions and their price. As long as the maximum number of editions had not been created, collectors continued to explore the space of possible outcomes of the program and acquired the edition they liked the most. This edition was recorded on the blockchain as a non-fungible token (NFT), which stored the random seed to recreate the exact edition together with the identity of the owner. The blockchain guarantees ownership: the token cannot be forged or altered, and every sale is publicly traceable. However, the link to the source code of the artwork can disappear when the platform shuts down, as it is not stored permanently on the blockchain.

## Notes

More details about the structure of fx(hash) and the fragility of generative NFT art: [fx(hash): Salvaging The Source Code of 28k Generative Artworks](https://arxiv.org/pdf/2611.29604). 

As of December 2026, a few online galleries showcase the fx(hash) generative artworks: [https://killedbyapixel.github.io/fxhashArchive/](https://killedbyapixel.github.io/fxhashArchive/); [https://whitehash.m3000.io/](https://whitehash.m3000.io/)