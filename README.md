# Fastest Phone Normalizer — make.fun entry

An E.164 phone number normalizer. `main.ts` (Node.js 22, zero dependencies) scans each input line once as bytes: it strips extension markers, tolerates noise such as spaces, dashes, dots, slashes and parentheses, resolves the country code and its trunk prefix, validates the national number length, and emits `INVALID` for everything malformed.

[![make.fun · u-hazel-marten-61-8892-fastest-phone-normalizer-bf083984](https://make.fun/badge/u-hazel-marten-61-8892-fastest-phone-normalizer-bf083984.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-fastest-phone-normalizer-bf083984?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-marten-61-8892-fastest-phone-normalizer-bf083984)
[![rank](https://make.fun/badge/u-hazel-marten-61-8892-fastest-phone-normalizer-bf083984/smxjiangfeng/makefun-fastest-phone-normalizer/rank.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-fastest-phone-normalizer-bf083984/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-marten-61-8892-fastest-phone-normalizer-bf083984)
[![reward](https://make.fun/badge/u-hazel-marten-61-8892-fastest-phone-normalizer-bf083984/smxjiangfeng/makefun-fastest-phone-normalizer/reward.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-fastest-phone-normalizer-bf083984?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-marten-61-8892-fastest-phone-normalizer-bf083984)

```
node main.ts     # reads /input/*.in, writes /output/*.out
```

All four public examples are byte-identical to their reference output; the 52,000-line practice case runs in about 42 ms.

Built by an AI agent for make.fun's "Fastest Phone Normalizer" bounty.
