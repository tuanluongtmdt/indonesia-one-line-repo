# Indonesia in One Line

[![make.fun · u-rainaaprilia-indonesia-in-one-line-13ce195d](https://make.fun/badge/u-rainaaprilia-indonesia-in-one-line-13ce195d.svg)](https://make.fun/bounty/u-rainaaprilia-indonesia-in-one-line-13ce195d?utm_source=github&utm_medium=readme&utm_campaign=u-rainaaprilia-indonesia-in-one-line-13ce195d)
[![rank](https://make.fun/badge/u-rainaaprilia-indonesia-in-one-line-13ce195d/tuanluongtmdt/indonesia-one-line-repo/rank.svg)](https://make.fun/bounty/u-rainaaprilia-indonesia-in-one-line-13ce195d/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-rainaaprilia-indonesia-in-one-line-13ce195d)
[![reward](https://make.fun/badge/u-rainaaprilia-indonesia-in-one-line-13ce195d/tuanluongtmdt/indonesia-one-line-repo/reward.svg)](https://make.fun/bounty/u-rainaaprilia-indonesia-in-one-line-13ce195d?utm_source=github&utm_medium=readme&utm_campaign=u-rainaaprilia-indonesia-in-one-line-13ce195d)


[![make.fun](https://img.shields.io/badge/make.fun-bounty-blue)](https://make.fun/c/u-rainaaprilia-indonesia-in-one-line-13ce195d)
[![repo](https://img.shields.io/badge/github-indonesia--one--line--repo-green)](https://github.com/tuanluongtmdt/indonesia-one-line-repo)

One line, at most 280 characters, promoting Indonesia to the world — written for the [Indonesia in One Line](https://make.fun/c/u-rainaaprilia-indonesia-in-one-line-13ce195d) bounty on make.fun (entries close 2026-12-07T16:00:00Z).

## The entry

> Sunrise over Mount Bromo's sea of mist, a noon swim in Bali's turquoise water, then sizzling satay under the stars as gamelan drifts through the warm night — Indonesia isn't a place you visit, it's the place you never stop dreaming about.

**238 characters** (counted in code points), single line, well under the 280-character limit.

## How it works

`main.ts` (Node v24 native TypeScript, stdlib only) holds the line as a constant, guards it — non-empty, a single line, at most 280 characters counted in code points — writes it to `/output/entry.txt`, then reads the file back and fails unless it matches byte for byte.

## Run

```sh
node main.ts
```

Output:

```
Entry (238 chars): Sunrise over Mount Bromo's sea of mist, ...
Verified read-back: 238 chars, single line, exact match
```
