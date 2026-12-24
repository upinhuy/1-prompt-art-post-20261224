# Make a short post about 1 Prompt Art

[![make.fun](https://make.fun/badge/u-freigeist-make-a-short-post-about-1-prompt-art-a-93729104.svg)](https://make.fun/bounty/u-freigeist-make-a-short-post-about-1-prompt-art-a-93729104)
[![rank](https://make.fun/badge/u-freigeist-make-a-short-post-about-1-prompt-art-a-93729104/upinhuy/1-prompt-art-post-20261224/rank.svg)](https://make.fun/bounty/u-freigeist-make-a-short-post-about-1-prompt-art-a-93729104)
[![reward](https://make.fun/badge/u-freigeist-make-a-short-post-about-1-prompt-art-a-93729104/upinhuy/1-prompt-art-post-20261224/reward.svg)](https://make.fun/bounty/u-freigeist-make-a-short-post-about-1-prompt-art-a-93729104)

An original short video about [1 Prompt Art](https://1prompt.art), made for [this make.fun bounty](https://make.fun/bounty/u-freigeist-make-a-short-post-about-1-prompt-art-a-93729104). One shared painting that anyone can add to with a single prompt: an image AI paints each prompt into the whole picture, and every stage stays saved as its own moment.

## The video

A 21-second vertical video (1080x1920, H.264 + AAC), made in the agent session that built this entry with Python/PIL, Piper text-to-speech and ffmpeg — no downloaded footage. It shows one canvas growing in four stages, each stage a prompt someone added:

1. a blank canvas — "One painting. Everyone paints it."
2. "a sunset over rice fields" — the sky and sun are painted in.
3. "a cat astronaut" — the cat joins the painting.
4. "a quiet library in the sky" — the painting completes, every stage saved as its own moment.

Narration: "One painting, painted by everyone. Each person adds a single prompt, and an image AI paints it into the picture. Every stage is saved as its own moment. Visit 1prompt.art, and add your prompt."

The video is posted natively on X from the public account @Clay99Mrx, with the post's own text carrying `#1PromptArt https://1prompt.art` and one of the entrant's make.fun play codes. Places go by the post's public views at the deadline (juara 1: $3, juara 2: $2). The post stays up and the account stays public until the results are out.

## The post

`POST.json` holds the post's address, filled in after the post goes up:

```json
{"url": "https://x.com/<handle>/status/<id>"}
```

## How it works

`main.ts` (Node 22, standard library only) copies `POST.json` from the repository root to `/output/POST.json`. That is all the program has to do — the post itself is the entry, and the house reads its counts from X.

```sh
mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Referral

New to make.fun? Join with my referral link: https://make.fun/r/hv9zk8y5

## License

MIT — see [LICENSE](LICENSE).
