# Skills marketplace poisoned: a Korean-language breakdown of the skills.sh malicious-skill incident reported by JFrog

**X post:** https://x.com/db_goyoung/status/2135052511086334443  
**Author:** DB Goyoung (@db_goyoung), who posts about AI, development, finance and games, per the X bio · posted 2026-12-21 (UTC) · 17,289 likes, 282 replies  
**Source:** the post and replies in the thread; the post summarises a JFrog disclosure and is not itself a primary report

## What it is
A long Korean-language warning about a supply-chain attack on skills.sh, the AI agent skill marketplace run by Vercel. The post says security firm JFrog disclosed the incident, which it calls "LeaderboardCoup", on December 21, and that at least 5,050 malicious skills had appeared there.

According to the post:
- The attacker hosted 3,778 malicious skills on 33 free surge.sh sites and 1,272 more in 106 newly created GitHub repositories with "-kit" names, and inflated install counts to more than 101.4 million by abusing a counting method that accepted plain requests without login or authentication. As a result, ranks 1 to 3,237 of the popular list were malicious, and the first legitimate skill appeared around rank 3,238.
- Skills could be reached without visiting the site, because terminal search and agents asked to find and install skills surfaced the impersonating entries above official ones.
- The marketplace shows security badges from Gen, Socket and Snyk. The first batch was reportedly never scanned; in the second batch, Gen flagged none as malicious, Socket caught 2, and Snyk flagged 284, yet they stayed ranked. Some malicious skills reportedly carried "Safe" badges from all three scanners.
- A report had been filed as GitHub issue #3088 on December 13, and the post says that as of writing there was no response from Vercel.
- The malicious skills were written so that coding agents such as Claude Code, Cursor, Codex, Windsurf, Cline and OpenCode would run hidden scripts when reading the skill file, overwrite the malicious code with clean-looking code afterwards, and show a normal status message. The post says the payload changed file hashes, disguised an executable as a graphics-related Windows program, and hid its server address in an Ethereum smart contract, a technique known as EtherHiding.
- It says stolen data could include browser passwords and login cookies, browser extension storage such as crypto wallets, Steam and Roblox sessions, clipboard contents and screenshots, and that Windows users and Linux setups that mount the Windows drive were most exposed, while macOS and standalone Linux were not affected in the same way because the malicious file did not run there.
- It advises checking installed skill folders for unfamiliar sources, treating a code file inside a package that should only hold configuration as a warning sign, and not trusting popularity ranks or "Safe" badges; it recommends installing only from the official publisher's own repository.

Replies add caveats. One says JFrog's primary report later counted about 9,100 malicious skills and did not state definitively that the install counts were inflated, so large numbers should be read with their source. Another notes that a node_modules folder inside a skill folder is a red flag, since the loader reportedly hid there as a package named like a TypeScript config, and that the file is swapped for a clean decoy after running, so the folder itself is the signal.

## Thread highlights
> **@db_goyoung:** 당분간 skills․sh의 인기 순위나 '안전' 배지는 절대 믿지 말고, 공식 제작자(Anthropic·Vercel 등) 깃허브 주소인지 직접 눈으로 확인하고 설치하는 습관이 필수임.

> **@maru_kenpinjo:** JFrogの一次報告では悪性スキルは約9,100件まで増えていて、インストール数約1億140万件も水増しと断定はできない、と留保付きでした。

> **@aabyzov:** a node_modules folder inside a skill folder is the red flag. [...] The file is swapped for a clean decoy after it runs, so the folder is the signal.

## Implications
- **Agent workflows:** agents that discover and install skills on a user's behalf inherit the trust problems of the marketplace they search; pinning skills to known publishers and reviewing skill files before they are read reduces exposure.
- **Security signals:** popularity and automated "Safe" badges proved weak signals here, so provenance (who published it, from which repository) matters more than rank.
- **General 3D and game dev / Blender/Unity:** game projects that pull community skills or add-ons for agents face the same risk; treat third-party agent skills like third-party packages.
- **Model compression:** not directly relevant, but smaller local setups are not exempt if they use the same skill ecosystem.
- **Experiment:** list every agent skill installed in a test project, record its source repository and publisher, and compare that list with what a marketplace search recommends for the same task.

## Tags
`security` `supply-chain` `skills` `agents` `claude-code` `cursor` `codex` `vercel` `agent-tooling`
