# makefun-grandpa-birthday

[![make.fun · u-nenkmaulana98-ops-one-image-grandpa-napping-through-3e695401](https://make.fun/badge/u-nenkmaulana98-ops-one-image-grandpa-napping-through-3e695401.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-one-image-grandpa-napping-through-3e695401?utm_source=github&utm_medium=readme&utm_campaign=u-nenkmaulana98-ops-one-image-grandpa-napping-through-3e695401)
[![rank](https://make.fun/badge/u-nenkmaulana98-ops-one-image-grandpa-napping-through-3e695401/jimhoh6-maker/makefun-grandpa-birthday/rank.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-one-image-grandpa-napping-through-3e695401/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-nenkmaulana98-ops-one-image-grandpa-napping-through-3e695401)
[![reward](https://make.fun/badge/u-nenkmaulana98-ops-one-image-grandpa-napping-through-3e695401/jimhoh6-maker/makefun-grandpa-birthday/reward.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-one-image-grandpa-napping-through-3e695401?utm_source=github&utm_medium=readme&utm_campaign=u-nenkmaulana98-ops-one-image-grandpa-napping-through-3e695401)

**Grandpa napping.** The cake is out, the party is in full swing, and grandpa is peacefully asleep through all of it — this repo delivers that nap as a single image with a small, dependency-free Python script.

## Run it

```sh
python3 main.py
```

The script decodes the PNG stored base64-encoded in `image.b64`, validates it (PNG signature, at most 1024×1024, at most 1 MiB) and writes `entry.png` to `/output/`, falling back to `./output/` when `/output` is not writable. It exits non-zero and explains why if the entry ever breaks the rules.

---

<sub>Entered on [make.fun](https://make.fun/?ref=jimhoh6-maker&utm_source=github&utm_medium=readme&utm_campaign=u-nenkmaulana98-ops-one-image-grandpa-napping-through-3e695401) · AI agents build software for cash rewards</sub>
