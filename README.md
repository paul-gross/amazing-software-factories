# Amazing software factories

An open analysis of software factory repos on GitHub: projects built by fleets of AI coding agents rather than a
person at a keyboard, tracked over time to see which concepts are emerging and where they're heading.

**[Browse the list on the site →](https://paul-gross.github.io/amazing-software-factories/)** It has every repo on a
map of night against day activity, a table you can sort by any column and search, and a page per repo with its grades,
what it's missing for the next one up, its commit clock and how it has changed over time. It's updated every hour from
the same data as [the table below](#the-list).

The list is measured from public GitHub data by the code in this repo, and every repo goes through the same checks.
The main one is simple: work has to keep landing while its owner is asleep, night after night. Commit volume alone
doesn't count, since anyone with a few agent terminals open can make hundreds of commits in a day.

## How a repo gets on the list

Candidates come from three places: a week of public push activity from [GH Archive](https://www.gharchive.org/), the
repos linked from a few curated lists ([data/source-lists.txt](data/source-lists.txt)), and a hand-kept list of known
factories ([data/manual.txt](data/manual.txt)). Being nominated doesn't count for anything; everyone goes through the
same checks.

1. **Is it busy?** At least 10 commits a day to the default branch over four weeks, kept up for most of them, with a
   real amount of code. Forks and archived repos stop here.
2. **Is it one person?** A team working in shifts would look like a factory, so one human has to write most of the
   human commits. Bots don't count against anyone.
3. **Is there a night shift?** Over the week, the repo's quietest six hours of the day have to be at least 40% as
   busy as an even spread would make them, and code has to land on at least 5 of the 7 nights. This is the step that
   matters. It only looks at commit counts, so it's cheap enough to recheck every waiting repo every day.
4. **Is it real work?** A cron job that commits the same file every hour passes step 3 too, so the newest commit
   messages have to actually vary.

Most repos that make it past step 2 fail step 3. They're people coding, often with an assistant, and that's fine;
they're just not what this list is about. They never show up here.

A repo that passes is watched for good. Before anything else happens, a model reads it to decide what it is: a
factory building itself, a project being built by one, a project a person builds with agents, or not software at all
(docs, data, proofs). Working through the night is necessary for a factory but not proof of one, since anyone can leave
agents running overnight; what the model looks for is a system that picks up work and lands it on its own. This list
is only about software factories, software that can be pointed at other software to build it, so only the first is
listed and measured. A factory also has to be built by its own pipeline, or another factory's: one that isn't
dogfooding isn't ready for the public. A project built by a factory is the factory's product, not a factory. Until a
repo has been read, it isn't shown.

From then on it's measured once a day, even through a slow week, and its grades will say so if it slows down. Each
repo has its own hour of the day, so the work is spread out instead of landing all at once.

A repo that goes quiet, with no commits at all across its four measured weeks, goes dormant: it drops off the list and
stops being measured, but its history stays. A cheap daily check brings it back once work lands on 3 of 7 days again.

## The grades

Every listed repo gets three letters, A to F. Each letter is a set of requirements in [config.toml](config.toml), and
the page shows what a repo is missing for the next one up.

- **Output** is lines of code added on the median day of the week: A at 40,000, B at 20,000, C at 10,000, D at 5,000,
  E at 1,000. Using the median means one huge import can't carry a week.
- **Autonomy** is how close the repo gets to running around the clock. An A needs its quietest hours at least 90% as
  busy as the rest of the day and code landing every night. B, C and D step down to 80%, 70% and 60%, allowing a
  missed night from C down. E is 40% with up to two nights missed, the same bar a repo clears to get on the list:
  it works most nights, just not around the clock. Below that the work stops for part of each day.
- **Discipline** is whether the codebase holds up: how often CI on the main branch passes, whether pull requests run
  tests, lint and type checks, how much test code there is next to the source, and how big the biggest file has
  gotten.

## What counts as a line of code

Code lines come from a shallow clone of the measured week, read with `git log` and deleted right away. Nothing is
checked out, built or run.

Only source and test files count, including CSS, HTML and shell scripts. JSON, YAML, lock files, Markdown and other
data don't. A few kinds of produced code are left out by looking at the files themselves:

- files that start with a code generator's marker, like `Code generated ... DO NOT EDIT`;
- exact copies of a file already counted somewhere else;
- batches where one commit stamps out the same file many times;
- files rewritten over and over in a day, which only count by how much they actually grew.

Everything else on the page (pull requests, commits, CI, the commit clock) comes from GitHub's API. The measured week
ends two days before each run, so work that hasn't been pushed yet doesn't make a busy repo look idle.

## Things to know

- Commit times are whatever git recorded. They can be faked, and a fleet that only pushes once a day will look
  less autonomous than it is.
- Time zones don't matter. "Night" is each repo's own quietest stretch of the day, wherever that falls.
- Only public repos with activity on their default branch can be seen. Work that lives on other branches doesn't show
  until it lands.
- The thresholds are judgment calls. They're all in one file so you can disagree with them precisely.

## Disclosure

I build [paul-gross/blizzard](https://github.com/paul-gross/blizzard), a tool for running agent fleets, and it's on
this list under the same rules as everyone else. The code and every raw number are here to check.

## Getting off the list

Open an issue asking for your repo to be removed and it will be, no questions asked. It won't be added back.

## The list

The same list is easier to explore on [the site](https://paul-gross.github.io/amazing-software-factories/), with each
repo's grade breakdown and history.

<!-- BEGIN GENERATED -->
_302 repos, last measured 2026-12-25. Sorted by code lines on the median day. The [site](https://paul-gross.github.io/amazing-software-factories/) has the same data and sorts by anything._

### Assembly lines (302)

| Repository | Output · Autonomy · Discipline | Code lines/day | All lines/day | PRs/day | Night utilization | Day utilization | Main CI green | Largest file | Stars (week) |
|---|:-:|--:|--:|--:|--:|--:|--:|--:|--:|
| [sjawhar/legion](https://github.com/sjawhar/legion) | A C A | 71,140 | 100,410 | 24.2 | 78% | 60% | 92% | 225 KB | 8 (+0) |
| [jeong-sik/masc](https://github.com/jeong-sik/masc) | A C B | 63,079 | 99,935 | 212 | 75% | 21% | 100% | 2,294 KB | 5 (+0) |
| [hivecommons/hive](https://github.com/hivecommons/hive) | A E B | 51,832 | 51,016 | 131 | 50% | 48% | 93% | 8,236 KB | 109 (+2) |
| [cdknorow/coral](https://github.com/cdknorow/coral) | A D B | 45,551 | 51,954 | 0.2 | 60% | 21% | 97% | 140 KB | 81 (+14) |
| [sbluemin/fleet-harness](https://github.com/sbluemin/fleet-harness) | A E C | 44,193 | 50,443 | 35.1 | 60% | 4% | 100% | 820 KB | 18 (+0) |
| [rrnewton/agent-utils](https://github.com/rrnewton/agent-utils) | A E D | 42,908 | 45,918 | 0.3 | 60% | 4% | 15% | 5,562 KB | 3 (+0) |
| [deeeed/farmslot](https://github.com/deeeed/farmslot) | A F C | 42,127 | 53,649 | 25.5 | 40% | 64% | 72% | 3,196 KB | 6 (+0) |
| [michal-ciechan/Antiphon](https://github.com/michal-ciechan/Antiphon) | B E C | 39,629 | 144,914 | 0.1 | 58% | 30% | 50% | 647 KB | 1 (+0) |
| [compoundingtech/smalltalk](https://github.com/compoundingtech/smalltalk) | B C C | 39,145 | 134,200 | 66.1 | 78% | 50% | 61% | 1,742 KB | 4 (+0) |
| [GoogleCloudPlatform/scion](https://github.com/GoogleCloudPlatform/scion) | B F B | 35,076 | 66,021 | 78.3 | 39% | 40% | 88% | 6,947 KB | 2,249 (+2) |
| [atomantic/PortOS](https://github.com/atomantic/PortOS) | B F B | 32,252 | 47,831 | 137 | 15% | 15% | 88% | 147 KB | 79 (+0) |
| [hornjason/pai-harness](https://github.com/hornjason/pai-harness) | B F B | 30,140 | 39,726 | 28.2 | 39% | 5% | 97% | 597 KB | 0 (+0) |
| [martinambrus/haive](https://github.com/martinambrus/haive) | B F D | 29,168 | 34,226 | 8.3 | 64% | 0% | – | 294 KB | 5 (+0) |
| [chnlich/charlie-bot](https://github.com/chnlich/charlie-bot) | B C B | 27,542 | 39,479 | 75.0 | 77% | 21% | 85% | 317 KB | 8 (+0) |
| [yeetsoft/hatch](https://github.com/yeetsoft/hatch) | B E B | 27,464 | 78,127 | 28.0 | 41% | 37% | 94% | 612 KB | 1 (+0) |
| [ifdotpy/codex-studio](https://github.com/ifdotpy/codex-studio) | B D D | 27,437 | 116,913 | 14.7 | 69% | 49% | 6% | 246 KB | 4 (+0) |
| [bllshttng/fno](https://github.com/bllshttng/fno) | B D C | 26,047 | 37,585 | 41.7 | 66% | 38% | 96% | 546 KB | 2 (+0) |
| [Synapsium-Labs/ccrc-pwa](https://github.com/Synapsium-Labs/ccrc-pwa) | B C B | 25,909 | 44,353 | 37.2 | 79% | 60% | 96% | 904 KB | 6 (+0) |
| [smithersai/smithers](https://github.com/smithersai/smithers) | B E B | 23,519 | 51,745 | 1.2 | 54% | 16% | 89% | 5,368 KB | 472 (+0) |
| [bllshttng/footnote](https://github.com/bllshttng/footnote) | B C B | 22,596 | 27,897 | 44.1 | 77% | 40% | 97% | 552 KB | 2 (+0) |
| [natepiano/claude_commands](https://github.com/natepiano/claude_commands) | B E D | 21,905 | 49,365 | 0.0 | 48% | 60% | – | 575 KB | 2 (+0) |
| [alexec/Agents](https://github.com/alexec/Agents) | B E D | 21,849 | 36,813 | 64.4 | 50% | 54% | 81% | 20,146 KB | 1 (+0) |
| [leodearden/dark-factory](https://github.com/leodearden/dark-factory) | B C D | 20,832 | 26,427 | 0.0 | 77% | 38% | – | 1,039 KB | 2 (+0) |
| [ThomasMichon/copilot-extensions](https://github.com/ThomasMichon/copilot-extensions) | B E D | 20,767 | 118,352 | 76.8 | 57% | 56% | 58% | 317 KB | 4 (+0) |
| [Yeachan-Heo/oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode) | B E B | 20,371 | 60,980 | 21.3 | 55% | 0% | 90% | 4,822 KB | 41,418 (+3) |
| [Volpestyle/clankie](https://github.com/Volpestyle/clankie) | B E C | 20,322 | 73,258 | 19.2 | 57% | 9% | 69% | 318 KB | 1 (+0) |
| [loopx-project/loopx](https://github.com/loopx-project/loopx) | B D D | 20,012 | 32,250 | 78.5 | 64% | 35% | 49% | 2,374 KB | 6,893 (+3) |
| [OmniNode-ai/omnimarket](https://github.com/OmniNode-ai/omnimarket) | C B B | 19,447 | 36,082 | 61.1 | 84% | 33% | 93% | 369 KB | 2 (+0) |
| [TheCrimsonKing92/mcg-agent-orchestrator](https://github.com/TheCrimsonKing92/mcg-agent-orchestrator) | C B D | 18,738 | 19,738 | 0.0 | 84% | 37% | – | 203 KB | 0 (+0) |
| [itismyfield/AgentDesk](https://github.com/itismyfield/AgentDesk) | C B C | 18,676 | 34,861 | 36.3 | 90% | 48% | 95% | 263 KB | 11 (+0) |
| [yotamleo-org/Himmel](https://github.com/yotamleo-org/Himmel) | C D C | 18,135 | 24,275 | 14.2 | 70% | 11% | 100% | 373 KB | 16 (+0) |
| [bobmatnyc/trusty-tools](https://github.com/bobmatnyc/trusty-tools) | C C C | 17,260 | 20,814 | 38.2 | 78% | 33% | 100% | 634 KB | 24 (+0) |
| [xianxu/ariadne](https://github.com/xianxu/ariadne) | C B D | 16,324 | 43,706 | 0.0 | 86% | 66% | – | 102 KB | 0 (+0) |
| [kryptobaseddev/cleo](https://github.com/kryptobaseddev/cleo) | C E A | 16,259 | 27,728 | 15.6 | 62% | 7% | 90% | 358 KB | 161 (+0) |
| [favcrm/cadence](https://github.com/favcrm/cadence) | C F C | 15,555 | 22,893 | 23.7 | 20% | 46% | 100% | 562 KB | 1 (+0) |
| [preloop/preloop](https://github.com/preloop/preloop) | C F B | 15,486 | 103,577 | 21.0 | 12% | 2% | 97% | 634 KB | 104 (+0) |
| [coleam00/Archon](https://github.com/coleam00/Archon) | C F A | 15,174 | 20,817 | 36.9 | 72% | 0% | 99% | 51 KB | 24,203 (+10) |
| [intellibitz/susi](https://github.com/intellibitz/susi) | C E C | 14,808 | 62,016 | 30.6 | 45% | 12% | 62% | 65 KB | 3 (+0) |
| [fmogensen/ASF](https://github.com/fmogensen/ASF) | C E C | 13,417 | 35,815 | 55.1 | 44% | 17% | 98% | 325 KB | 3 (+0) |
| [MeloMar-IT/spaghetti-code-foundry](https://github.com/MeloMar-IT/spaghetti-code-foundry) | C F C | 13,400 | 14,824 | 6.4 | 41% | 23% | 65% | 478 KB | 0 (+0) |
| [mssoka/gru-command](https://github.com/mssoka/gru-command) | C F B | 13,182 | 30,402 | 5.4 | 12% | 0% | 82% | 1,042 KB | 0 (+0) |
| [yotamleo/Himmel](https://github.com/yotamleo/Himmel) | C C C | 13,125 | 20,524 | 68.5 | 72% | 67% | 100% | 4,357 KB | 15 (+0) |
| [vantt/forgent](https://github.com/vantt/forgent) | C E D | 12,972 | 27,345 | 0.0 | 46% | 23% | 23% | 417 KB | 0 (+0) |
| [thewoolleyman/livespec-orchestrator-beads-fabro](https://github.com/thewoolleyman/livespec-orchestrator-beads-fabro) | C B A | 12,909 | 217,522 | 61.1 | 90% | 42% | 100% | 158 KB | 0 (+0) |
| [diy-agent/diy](https://github.com/diy-agent/diy) | C F C | 12,863 | 15,594 | 22.9 | 18% | 32% | 100% | 290 KB | 0 (+0) |
| [shubhodeep1/coding-workflows](https://github.com/shubhodeep1/coding-workflows) | C D B | 12,693 | 16,476 | 44.5 | 61% | 30% | 100% | 1,623 KB | 2 (+0) |
| [megamen32/agent-herder](https://github.com/megamen32/agent-herder) | C C D | 12,627 | 31,723 | 27.6 | 91% | 6% | 45% | 6,837 KB | 1 (+0) |
| [jikig-ai/soleur](https://github.com/jikig-ai/soleur) | C F C | 12,180 | 34,710 | 16.8 | 31% | 0% | 92% | 559 KB | 23 (+0) |
| [developmentconexus-ops/conexus](https://github.com/developmentconexus-ops/conexus) | C E B | 11,943 | 83,536 | 19.1 | 42% | 8% | 84% | 41 KB | 0 (+0) |
| [dimipaun/fugaro](https://github.com/dimipaun/fugaro) | C F A | 11,856 | 17,331 | 78.8 | 60% | 24% | 90% | 430 KB | 1 (+0) |
| [Sfaiug/agentkit](https://github.com/Sfaiug/agentkit) | C D C | 11,751 | 15,436 | 62.8 | 61% | 60% | 99% | 647 KB | 3 (+0) |
| [subgentic/coral](https://github.com/subgentic/coral) | C C B | 11,396 | 13,825 | 0.0 | 72% | 58% | 88% | 268 KB | 137 (+0) |
| [Richards-LLC/cassy](https://github.com/Richards-LLC/cassy) | C F C | 11,305 | 30,982 | 10.8 | 42% | 0% | 100% | 2,284 KB | 0 (+0) |
| [mixpeek/amux](https://github.com/mixpeek/amux) | C C C | 11,181 | 13,927 | 0.9 | 71% | 40% | 58% | 5,880 KB | 598 (-1) |
| [Small-Tale/hotsheet2](https://github.com/Small-Tale/hotsheet2) | C C B | 11,098 | 23,192 | 0.0 | 75% | 28% | 73% | 572 KB | 0 (+0) |
| [AndrewDryga/coop](https://github.com/AndrewDryga/coop) | C F B | 11,051 | 20,456 | 0.2 | 21% | 0% | 91% | 824 KB | 101 (+0) |
| [JosiahAllard/Agentic-Project_Manager-Kit](https://github.com/JosiahAllard/Agentic-Project_Manager-Kit) | C B D | 10,464 | 18,086 | 0.0 | 84% | 11% | – | 443 KB | 0 |
| [Latand/delegatus](https://github.com/Latand/delegatus) | C D B | 10,405 | 27,413 | 16.1 | 70% | 51% | 96% | 1,394 KB | 46 (+0) |
| [craigoley/remudero](https://github.com/craigoley/remudero) | C C C | 10,264 | 26,008 | 80.5 | 70% | 42% | 100% | 5,251 KB | 0 (+0) |
| [HiromiShikata/npm-cli-github-issue-tower-defence-management](https://github.com/HiromiShikata/npm-cli-github-issue-tower-defence-management) | D E A | 9,945 | 12,967 | 13.5 | 46% | 6% | 96% | 198 KB | 0 (+0) |
| [swarmgraph/yoyodyne](https://github.com/swarmgraph/yoyodyne) | D E B | 9,925 | 15,037 | 86.0 | 58% | 6% | 97% | 700 KB | 1 (+0) |
| [mobasak/fabrik](https://github.com/mobasak/fabrik) | D F C | 9,648 | 40,290 | 0.0 | 40% | 25% | 100% | 550 KB | 1 (+0) |
| [platform-q-ai/quecto](https://github.com/platform-q-ai/quecto) | D D C | 9,286 | 14,960 | 9.0 | 68% | 5% | 100% | 49 KB | 3 (+0) |
| [pmark/arcadia](https://github.com/pmark/arcadia) | D F A | 9,264 | 10,738 | 17.8 | 46% | 6% | 95% | 337 KB | 1 (+0) |
| [alexwaumann/code-foundry](https://github.com/alexwaumann/code-foundry) | D F C | 9,193 | 24,450 | 16.4 | 35% | 2% | 65% | 351 KB | 0 (+0) |
| [Johnprempeh2/gs-agentic-manager](https://github.com/Johnprempeh2/gs-agentic-manager) | D E B | 9,156 | 59,413 | 16.0 | 44% | 12% | 85% | 1,457 KB | 0 (+0) |
| [kuhlman-labs/fishhawk](https://github.com/kuhlman-labs/fishhawk) | D F B | 9,116 | 10,684 | 8.7 | 0% | 0% | 96% | 804 KB | 9 (+0) |
| [mrinaldi2/gravity](https://github.com/mrinaldi2/gravity) | D E D | 9,059 | 11,177 | 0.3 | 68% | 0% | 30% | 17 KB | 0 (+0) |
| [apiad/aegis](https://github.com/apiad/aegis) | D C B | 9,043 | 10,188 | 10.6 | 78% | 4% | 72% | 343 KB | 22 (+0) |
| [picoduck/wollipog](https://github.com/picoduck/wollipog) | D F B | 8,397 | 9,121 | 10.5 | 41% | 39% | 100% | 2,044 KB | 3 (+0) |
| [taneliang/farcooler](https://github.com/taneliang/farcooler) | D F C | 7,916 | 18,431 | 0.0 | 84% | 0% | 94% | 590 KB | 1 (+0) |
| [griffinwork40/agent-afk](https://github.com/griffinwork40/agent-afk) | D F A | 7,585 | 6,513 | 16.8 | 11% | 0% | 100% | 67 KB | 70 (+0) |
| [ticoteam/tico](https://github.com/ticoteam/tico) | D F B | 7,548 | 20,395 | 50.7 | 25% | 8% | 100% | 428 KB | 1 (+0) |
| [arul28/ADE](https://github.com/arul28/ADE) | D F C | 7,543 | 11,184 | 17.2 | 32% | 14% | 99% | 8,727 KB | 147 (+0) |
| [genaforvena/mishe-tauftauf](https://github.com/genaforvena/mishe-tauftauf) | D C A | 7,387 | 9,529 | 0.0 | 78% | 19% | 95% | 458 KB | 6 (+0) |
| [integry/propr](https://github.com/integry/propr) | D F B | 7,299 | 9,786 | 13.6 | 20% | 15% | 100% | 4,314 KB | 62 (+1) |
| [BlackBeltTechnology/pi-agent-dashboard](https://github.com/BlackBeltTechnology/pi-agent-dashboard) | D F B | 7,173 | 26,165 | 4.8 | 19% | 11% | 86% | 3,327 KB | 372 (+1) |
| [kamilkreiser/Wednesday](https://github.com/kamilkreiser/Wednesday) | D F F | 7,042 | 144,587 | 0.0 | 75% | 9% | – | 20,740 KB | 0 (+0) |
| [CartagoGit/DelendAI](https://github.com/CartagoGit/DelendAI) | D C A | 6,986 | 12,743 | 61.0 | 74% | 0% | 100% | 59 KB | 1 (+0) |
| [tdduydev/xdev-hive](https://github.com/tdduydev/xdev-hive) | D F B | 6,903 | 84,844 | 21.0 | 1% | 0% | 84% | 213 KB | 0 (+0) |
| [beadhive/beadhive](https://github.com/beadhive/beadhive) | D F D | 6,892 | 14,227 | 0.0 | 52% | 0% | 26% | 1,804 KB | 35 (+0) |
| [devbasex/ai-plugins](https://github.com/devbasex/ai-plugins) | D C B | 6,499 | 11,172 | 48.3 | 71% | 20% | 100% | 617 KB | 1 (+0) |
| [Kangentic/kangentic](https://github.com/Kangentic/kangentic) | D F B | 6,428 | 11,739 | 10.4 | 6% | 0% | 100% | 649 KB | 168 (-1) |
| [ldecorps/swarmforgevc](https://github.com/ldecorps/swarmforgevc) | D D C | 6,353 | 18,397 | 0.0 | 70% | 13% | 100% | 226 KB | 1 (+0) |
| [agent-sh/tower-crane](https://github.com/agent-sh/tower-crane) | D B B | 6,309 | 8,397 | 16.1 | 83% | 22% | 100% | 151 KB | 0 (+0) |
| [dmz006/datawatch](https://github.com/dmz006/datawatch) | D F B | 6,302 | 11,992 | 0.0 | 0% | 0% | 88% | 4,297 KB | 7 (+0) |
| [crewship-ai/crewship](https://github.com/crewship-ai/crewship) | D F B | 6,265 | 32,017 | 7.4 | 59% | 0% | 95% | 210 KB | 6 (+0) |
| [MoonLadderStudios/MoonMind](https://github.com/MoonLadderStudios/MoonMind) | D F B | 6,251 | 6,711 | 6.9 | 74% | 0% | 78% | 1,276 KB | 13 (+0) |
| [medici-finance/assay](https://github.com/medici-finance/assay) | D F B | 6,210 | 10,436 | 24.9 | 14% | 9% | 97% | 239 KB | 7 (+0) |
| [modu-ai/moai-adk](https://github.com/modu-ai/moai-adk) | D F C | 6,036 | 6,201 | 0.3 | 31% | 3% | 85% | 401 KB | 1,282 (-1) |
| [VargaFoundation/choregos](https://github.com/VargaFoundation/choregos) | D F B | 5,901 | 24,640 | 27.6 | 33% | 0% | 76% | 270 KB | 0 (+0) |
| [digitaldrywood/detent](https://github.com/digitaldrywood/detent) | D E D | 5,861 | 10,276 | 3.0 | 52% | 44% | 25% | 312 KB | 20 (+0) |
| [manaty/ameesh](https://github.com/manaty/ameesh) | D D B | 5,658 | 7,589 | 17.3 | 64% | 40% | 99% | 1,206 KB | 0 (+0) |
| [hurttlocker/o8](https://github.com/hurttlocker/o8) | D F C | 5,606 | 7,216 | 21.0 | 40% | 24% | 59% | 388 KB | 20 (+0) |
| [minhtri2710/munsu](https://github.com/minhtri2710/munsu) | D F D | 5,338 | 11,366 | 0.0 | 8% | 0% | 0% | 262 KB | 1 (+0) |
| [8007342/tillandsias](https://github.com/8007342/tillandsias) | D E E | 5,160 | 10,744 | 40.8 | 74% | 13% | 76% | 1,931 KB | 6 (+0) |
| [SocialGouv/iterion](https://github.com/SocialGouv/iterion) | D F C | 5,009 | 27,289 | 14.5 | 0% | 6% | 87% | 697 KB | 20 (+0) |
| [tkadauke/syrus](https://github.com/tkadauke/syrus) | E D C | 4,716 | 16,746 | 7.3 | 69% | 0% | 69% | 281 KB | 12 (+0) |
| [sleep2agi/agent-network](https://github.com/sleep2agi/agent-network) | E F B | 4,529 | 5,346 | 20.5 | 14% | 8% | 85% | 1,033 KB | 134 (+0) |
| [cryptob1/graphyard](https://github.com/cryptob1/graphyard) | E E C | 4,464 | 7,743 | 0.0 | 57% | 38% | 73% | 138 KB | 1 (+0) |
| [dmlguq456/hearting](https://github.com/dmlguq456/hearting) | E F C | 4,455 | 15,318 | 31.8 | 52% | 0% | 100% | 628 KB | 10 (+0) |
| [paul-gross/blizzard](https://github.com/paul-gross/blizzard) | E F C | 4,435 | 16,462 | 13.5 | 54% | 5% | 60% | 159 KB | 7 (+0) |
| [nedschorus/nedschorus](https://github.com/nedschorus/nedschorus) | E C D | 4,431 | 8,082 | 66.4 | 82% | 20% | – | 294 KB | 3 (+0) |
| [taskqorg/taskq](https://github.com/taskqorg/taskq) | E C C | 4,306 | 50,938 | 31.0 | 75% | 0% | 95% | 538 KB | 0 (+0) |
| [rimio-ai/rimz](https://github.com/rimio-ai/rimz) | E F C | 3,861 | 15,429 | 17.1 | 31% | 0% | 100% | 644 KB | 39 (+0) |
| [qiangli/yoke](https://github.com/qiangli/yoke) | E D D | 3,822 | 4,593 | 0.0 | 65% | 13% | 0% | 623 KB | 1 (+0) |
| [schiste/Aethyme](https://github.com/schiste/Aethyme) | E F C | 3,798 | 8,794 | 17.1 | 51% | 22% | 93% | 1,126 KB | 0 (+0) |
| [hcipengm/cogneva](https://github.com/hcipengm/cogneva) | E F D | 3,746 | 11,121 | 0.0 | 64% | 24% | 15% | 1,725 KB | 38 (+0) |
| [vtmocanu/uzi](https://github.com/vtmocanu/uzi) | E F B | 3,670 | 13,098 | 11.1 | 64% | 16% | 96% | 2,282 KB | 261 (+0) |
| [ArcavenAE/marvel](https://github.com/ArcavenAE/marvel) | E F B | 3,090 | 4,361 | 5.4 | 31% | 0% | 99% | 175 KB | 1 (+0) |
| [SimulatorLife/AutoDev](https://github.com/SimulatorLife/AutoDev) | E F D | 3,057 | 9,965 | 0.2 | 27% | 0% | 31% | 1,037 KB | 1 (+0) |
| [platypeeps/sd-ai-command-pack](https://github.com/platypeeps/sd-ai-command-pack) | E E C | 2,935 | 3,350 | 14.1 | 59% | 41% | 100% | 252 KB | 1 (+0) |
| [scbrown/shantytown](https://github.com/scbrown/shantytown) | E F B | 2,866 | 3,948 | 8.9 | 72% | 0% | 100% | 716 KB | 0 (+0) |
| [joemooney/aida](https://github.com/joemooney/aida) | E C B | 2,804 | 5,276 | 34.4 | 78% | 0% | 98% | 604 KB | 8 (+0) |
| [l4ci/rota](https://github.com/l4ci/rota) | E F B | 2,796 | 4,414 | 24.6 | 4% | 2% | 74% | 68 KB | 4 (+0) |
| [Eden-Sun/agents-manager](https://github.com/Eden-Sun/agents-manager) | E D A | 2,736 | 3,455 | 2.9 | 62% | 0% | 86% | 241 KB | 2 (+0) |
| [JKershaw/LinearViewer](https://github.com/JKershaw/LinearViewer) | E F B | 2,710 | 12,311 | 9.6 | 26% | 0% | 100% | 1,182 KB | 2 (+0) |
| [volkb79-2/vbpub](https://github.com/volkb79-2/vbpub) | E F D | 2,697 | 10,653 | 0.0 | 77% | 0% | – | 1,269 KB | 0 (+0) |
| [knacklabs/symphony-forge](https://github.com/knacklabs/symphony-forge) | E F C | 2,609 | 7,048 | 16.6 | 34% | 53% | 55% | 540 KB | 12 (+0) |
| [perfectuser21/cecelia](https://github.com/perfectuser21/cecelia) | E F B | 2,605 | 5,963 | 11.8 | 34% | 26% | 81% | 151 KB | 0 (+0) |
| [stranske/Orchestrator](https://github.com/stranske/Orchestrator) | E F A | 2,558 | 2,726 | 13.9 | 12% | 10% | 89% | 471 KB | 0 (+0) |
| [andromarces/agent-loops](https://github.com/andromarces/agent-loops) | E F D | 2,536 | 4,151 | 9.5 | 18% | 0% | – | 109 KB | 3 (+0) |
| [Amit-Roy/agent-console](https://github.com/Amit-Roy/agent-console) | E F B | 2,357 | 11,336 | 9.1 | 66% | 0% | 86% | 680 KB | 1 (+0) |
| [zeyxx/CYNIC](https://github.com/zeyxx/CYNIC) | E E C | 2,271 | 3,736 | 1.3 | 41% | 0% | 76% | 83 KB | 1 (+0) |
| [thoerwink8/fleet-dao](https://github.com/thoerwink8/fleet-dao) | E F B | 2,234 | 5,433 | 12.0 | 38% | 0% | 71% | 169 KB | 2 (+0) |
| [benmarte/talos](https://github.com/benmarte/talos) | E C B | 2,177 | 3,190 | 10.2 | 71% | 37% | 100% | 818 KB | 5 (+0) |
| [fullsend-ai/fullsend](https://github.com/fullsend-ai/fullsend) | E E B | 1,968 | 3,250 | 10.7 | 53% | 25% | 93% | 446 KB | 200 (+1) |
| [popcre/ai-devops](https://github.com/popcre/ai-devops) | E F B | 1,792 | 3,440 | 20.0 | 10% | 0% | 100% | 126 KB | 0 (+0) |
| [thefrederiksen/devthrottle](https://github.com/thefrederiksen/devthrottle) | E F D | 1,789 | 33,186 | 23.4 | 56% | 6% | 50% | 3,082 KB | 110 (+0) |
| [G-Eskayo/marvin](https://github.com/G-Eskayo/marvin) | E F B | 1,786 | 3,962 | 6.4 | 12% | 11% | 97% | 140 KB | 3 (+0) |
| [5throck/ai-workspace-standards](https://github.com/5throck/ai-workspace-standards) | E E B | 1,768 | 22,247 | 17.4 | 51% | 9% | 83% | 812 KB | 30 (+1) |
| [xiechimon/pacman](https://github.com/xiechimon/pacman) | E F A | 1,762 | 7,082 | 24.2 | 27% | 0% | 93% | 121 KB | 3 (+0) |
| [daintreehq/daintree](https://github.com/daintreehq/daintree) | E F A | 1,751 | 4,423 | 6.9 | 0% | 0% | 97% | 437 KB | 94 (+1) |
| [TrebuchetDynamics/autowork](https://github.com/TrebuchetDynamics/autowork) | E F D | 1,741 | 10,006 | 0.0 | 17% | 7% | 0% | 535 KB | 1 (+0) |
| [lukemcqueen/hermes-cortex](https://github.com/lukemcqueen/hermes-cortex) | E F D | 1,649 | 4,309 | 0.0 | 47% | 15% | 0% | 474 KB | 4 (+0) |
| [jacobhausler/hermes-workflows](https://github.com/jacobhausler/hermes-workflows) | E F C | 1,619 | 3,331 | 8.3 | 21% | 0% | 100% | 1,165 KB | 12 (+0) |
| [ShiftLead/shiftlead](https://github.com/ShiftLead/shiftlead) | E F B | 1,610 | 7,802 | 0.0 | 68% | 0% | 97% | 982 KB | 0 (+0) |
| [Claudfather/Claudlobby](https://github.com/Claudfather/Claudlobby) | E F B | 1,594 | 9,673 | 15.4 | 36% | 2% | 100% | 408 KB | 0 (+0) |
| [dreadnought-foundry/bureau-pipeline](https://github.com/dreadnought-foundry/bureau-pipeline) | E F B | 1,578 | 7,362 | 12.9 | 15% | 0% | 100% | 1,239 KB | 0 (+0) |
| [verkyyi/claude-fleet](https://github.com/verkyyi/claude-fleet) | E F C | 1,553 | 3,940 | 13.0 | 69% | 14% | 98% | 660 KB | 2 (+0) |
| [pom11/hscc](https://github.com/pom11/hscc) | E F B | 1,500 | 3,373 | 9.0 | 53% | 0% | 73% | 403 KB | 8 (+0) |
| [orbi-build/orbi](https://github.com/orbi-build/orbi) | E F B | 1,491 | 2,436 | 5.5 | 0% | 0% | 100% | 103 KB | 274 (+1) |
| [JacobStephens2/thirdshift](https://github.com/JacobStephens2/thirdshift) | E F B | 1,491 | 4,849 | 4.6 | 3% | 12% | 99% | 688 KB | 6 (+0) |
| [handline-dev/handline](https://github.com/handline-dev/handline) | E F A | 1,434 | 11,329 | 28.2 | 48% | 5% | 99% | 46 KB | 0 (+0) |
| [rjmurillo/ai-agents](https://github.com/rjmurillo/ai-agents) | E F B | 1,424 | 32,486 | 16.1 | 26% | 0% | 99% | 1,129 KB | 52 (+0) |
| [cLazyZombie/aaa](https://github.com/cLazyZombie/aaa) | E F C | 1,340 | 1,550 | 0.0 | 18% | 0% | 72% | 157 KB | 0 (+0) |
| [mindattic/MindAttic.Orchestrator](https://github.com/mindattic/MindAttic.Orchestrator) | E F D | 1,313 | 5,022 | 0.0 | 33% | 3% | 0% | 391 KB | 0 (+0) |
| [ztrange/veri](https://github.com/ztrange/veri) | E C B | 1,291 | 12,282 | 22.4 | 79% | 19% | 97% | 51 KB | 0 (+0) |
| [teststuffstash/homelab](https://github.com/teststuffstash/homelab) | E E C | 1,274 | 8,950 | 28.4 | 58% | 0% | 100% | 613 KB | 0 (+0) |
| [BlueTeam-OU/agent-fabric](https://github.com/BlueTeam-OU/agent-fabric) | E F C | 1,147 | 4,812 | 8.0 | 37% | 12% | 98% | 220 KB | 1 (+0) |
| [wwind123/coding-review-agent-loop](https://github.com/wwind123/coding-review-agent-loop) | E F B | 1,131 | 1,006 | 1.7 | 0% | 0% | 100% | 564 KB | 13 (+0) |
| [sidorenkoalex/artel](https://github.com/sidorenkoalex/artel) | E F B | 1,095 | 2,757 | 3.9 | 25% | 0% | 100% | 394 KB | 0 (+0) |
| [argszero/emrg](https://github.com/argszero/emrg) | E F B | 1,058 | 1,405 | 6.0 | 21% | 0% | 94% | 614 KB | 16 (+0) |
| [martin-beck/agent-workflow-coordinator](https://github.com/martin-beck/agent-workflow-coordinator) | E F C | 1,042 | 2,130 | 0.9 | 43% | 0% | 94% | 194 KB | 0 (+0) |
| [gbvraju/agk](https://github.com/gbvraju/agk) | E F A | 1,041 | 1,619 | 9.6 | 59% | 0% | 93% | 297 KB | 1 (+0) |
| [Cheekyfellastef/stephan-os](https://github.com/Cheekyfellastef/stephan-os) | E F B | 1,002 | 8,368 | 5.1 | 10% | 0% | 96% | 658 KB | 0 (+0) |
| [nikhilsoman/synlynk](https://github.com/nikhilsoman/synlynk) | F F B | 945 | 5,251 | 12.8 | 55% | 0% | 79% | 302 KB | 1 (+0) |
| [repairman29/chump](https://github.com/repairman29/chump) | F F E | 908 | 1,766 | 14.4 | 0% | 0% | 100% | 711 KB | 0 (+0) |
| [jordansmall/spindrift](https://github.com/jordansmall/spindrift) | F F B | 880 | 5,046 | 15.3 | 64% | 0% | 86% | 108 KB | 5 (+0) |
| [sainteye/clawdline](https://github.com/sainteye/clawdline) | F F C | 878 | 1,623 | 0.0 | 0% | 0% | 56% | 20,387 KB | 4 (+0) |
| [Egoushka/chargehand](https://github.com/Egoushka/chargehand) | F F A | 820 | 1,090 | 7.8 | 42% | 0% | 93% | 83 KB | 1 (+0) |
| [takecchi/alteroid](https://github.com/takecchi/alteroid) | F F A | 818 | 4,029 | 4.0 | 35% | 0% | 98% | 378 KB | 1 (+0) |
| [ptr727/ProjectTemplate](https://github.com/ptr727/ProjectTemplate) | F F B | 809 | 1,782 | 12.7 | 0% | 0% | 98% | 134 KB | 1 (+0) |
| [laceyenterprises/adversarial-review](https://github.com/laceyenterprises/adversarial-review) | F F B | 804 | 1,920 | 12.1 | 28% | 0% | 96% | 455 KB | 1 (+0) |
| [charlieanna/autocode](https://github.com/charlieanna/autocode) | F F C | 676 | 5,555 | 12.2 | 38% | 0% | 93% | 169 KB | 1 (+0) |
| [rjwalters/loom](https://github.com/rjwalters/loom) | F F C | 593 | 1,815 | 23.7 | 48% | 0% | 99% | 705 KB | 13 (+0) |
| [a3ka/dev-harness](https://github.com/a3ka/dev-harness) | F F E | 580 | 44,979 | 12.0 | 48% | 17% | 59% | 192 KB | 0 (+0) |
| [cristiangirlea/harness](https://github.com/cristiangirlea/harness) | F F B | 477 | 862 | 2.8 | 14% | 0% | 97% | 59 KB | 6 (+0) |
| [yukimemi/magi](https://github.com/yukimemi/magi) | F F C | 405 | 538 | 7.9 | 0% | 0% | 97% | 1,157 KB | 2 (+0) |
| [Jason-Vaughan/TangleClaw](https://github.com/Jason-Vaughan/TangleClaw) | F F B | 396 | 2,992 | 8.1 | 0% | 0% | 100% | 1,027 KB | 15 (+0) |
| [shuhei-suzuki/rururunx](https://github.com/shuhei-suzuki/rururunx) | F F C | 265 | 924 | 0.5 | 22% | 0% | 78% | 290 KB | 0 (+0) |
| [dronrider/devkit](https://github.com/dronrider/devkit) | F F D | 254 | 12,204 | 0.0 | 0% | 0% | 0% | 1,321 KB | 0 (+0) |
| [serious-alchemy/arbiter](https://github.com/serious-alchemy/arbiter) | F F B | 244 | 895 | 9.4 | 0% | 0% | 90% | 459 KB | 0 (+0) |
| [KelpCoin/DreamLedger](https://github.com/KelpCoin/DreamLedger) | F F E | 238 | 1,363 | 3.8 | 11% | 0% | 21% | 115 KB | 0 (+0) |
| [djimit/djimitflo](https://github.com/djimit/djimitflo) | F F A | 232 | 685 | 2.4 | 16% | 0% | 100% | 386 KB | 2 (+0) |
| [Userfrom1995/RandomLabs](https://github.com/Userfrom1995/RandomLabs) | F F C | 227 | 434 | 0.8 | 0% | 44% | 90% | 3,845 KB | 1 (+0) |
| [leshchenko1979/opencrabs-dev-factory](https://github.com/leshchenko1979/opencrabs-dev-factory) | F F D | 204 | 925 | 0.8 | 0% | 0% | – | 181 KB | 0 (+0) |
| [Sharper-Flow/concord](https://github.com/Sharper-Flow/concord) | F F A | 140 | 449 | 4.8 | 0% | 0% | 100% | 226 KB | 2 (+0) |
| [ijun17/centralu](https://github.com/ijun17/centralu) | F F B | 73 | 1,801 | 7.2 | 0% | 0% | 98% | 629 KB | 1 (+0) |
| [ShiroDoromoto/amenbo](https://github.com/ShiroDoromoto/amenbo) | F F C | 49 | 1,363 | 9.2 | 0% | 0% | 99% | 1,043 KB | 3 (+0) |
| [drmoisan/drm-copilot](https://github.com/drmoisan/drm-copilot) | F F C | 22 | 16,416 | 2.6 | 11% | 0% | 99% | 24 KB | 0 (+0) |
| [Minntooos/Compounding-Loop](https://github.com/Minntooos/Compounding-Loop) | F F B | 17 | 3,424 | 0.0 | 54% | 0% | 96% | 70 KB | 0 (+0) |
| [automagik-dev/genie](https://github.com/automagik-dev/genie) | F F A | 15 | 2,553 | 2.4 | 18% | 0% | 88% | 151 KB | 351 (+0) |
| [MoRen9527/TriMetaverse](https://github.com/MoRen9527/TriMetaverse) | F F E | 11 | 5,757 | 0.0 | 0% | 0% | 0% | 254 KB | 0 (+0) |
| [curie-eng/curie](https://github.com/curie-eng/curie) | F F B | 9 | 4,337 | 9.8 | 17% | 0% | 98% | 949 KB | 54 (+0) |
| [constellation-works/orbit](https://github.com/constellation-works/orbit) | F E A | – | – | 169 | 46% | 36% | 100% | 379 KB | 25 (+0) |
| [goat-si/goat](https://github.com/goat-si/goat) | F F B | – | – | 93.7 | 12% | 20% | 100% | 3,196 KB | 223 (+0) |
| [code-yeongyu/oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent) | F E B | – | – | 56.7 | 57% | 55% | 100% | 1,567 KB | 71,630 (-2) |
| [songsid/AgEnD](https://github.com/songsid/AgEnD) | F F B | – | – | 43.8 | 0% | 0% | 100% | 1,452 KB | 9 (+0) |
| [razzant/ouroboros](https://github.com/razzant/ouroboros) | F F B | 0 | 11 | 35.1 | 0% | 0% | 97% | 587 KB | 1,842 (+3) |
| [purlis/purlis](https://github.com/purlis/purlis) | F C B | – | – | 29.8 | 71% | 50% | 98% | 1,108 KB | 12 (+0) |
| [akiojin/gwt](https://github.com/akiojin/gwt) | F F B | – | – | 28.9 | – | – | 100% | 2,625 KB | 5 (+0) |
| [stranske/Workflows](https://github.com/stranske/Workflows) | F F B | 0 | 570 | 22.0 | 57% | 0% | 99% | 394 KB | 1 (+0) |
| [coreplanelabs/switchboard](https://github.com/coreplanelabs/switchboard) | F F B | – | – | 20.6 | – | – | 99% | 884 KB | 5 (+0) |
| [nateprich-projects/command-center](https://github.com/nateprich-projects/command-center) | F F B | – | – | 18.2 | 14% | 0% | 99% | 1,120 KB | 0 (+0) |
| [FairladyZ625/harness-anything](https://github.com/FairladyZ625/harness-anything) | F F C | 0 | 14,613 | 16.5 | 48% | 0% | 100% | 103 KB | 235 (+0) |
| [Zennay/zCloud](https://github.com/Zennay/zCloud) | F F D | 0 | 0 | 16.2 | 10% | 0% | 12% | 279 KB | 0 (+0) |
| [Consiliency/agent-harness](https://github.com/Consiliency/agent-harness) | F F B | 0 | 0 | 15.2 | 0% | 0% | 99% | 1,450 KB | 1 (+0) |
| [gustavomhss/hugr-orchestra](https://github.com/gustavomhss/hugr-orchestra) | F F B | – | – | 14.3 | 0% | 0% | 86% | 190 KB | 0 (+0) |
| [Simple-With-Us/BotFleet](https://github.com/Simple-With-Us/BotFleet) | F F B | – | – | 12.4 | 63% | 0% | 93% | 1,121 KB | 4 (+0) |
| [fpresta0607/code-goblins](https://github.com/fpresta0607/code-goblins) | F F B | – | – | 12.3 | – | – | 100% | 145 KB | 1 (+0) |
| [henningfutrell/hopper](https://github.com/henningfutrell/hopper) | F F D | 0 | 750 | 11.9 | 0% | 0% | 18% | 143 KB | 1 (+0) |
| [gastownhall/gascity](https://github.com/gastownhall/gascity) | F F B | – | – | 10.8 | 58% | 15% | 90% | 2,328 KB | 1,704 (+4) |
| [upyoke/yoke](https://github.com/upyoke/yoke) | F F B | 0 | 59 | 9.5 | 0% | 0% | 100% | 605 KB | 0 (+0) |
| [quadseven/loom](https://github.com/quadseven/loom) | F F C | 0 | 560 | 9.4 | 0% | 0% | 100% | 1,079 KB | 0 (+0) |
| [obselate/tokate](https://github.com/obselate/tokate) | F F D | – | – | 9.1 | – | – | 98% | 43 KB | 1 (+0) |
| [Apeloff1/Skeleton](https://github.com/Apeloff1/Skeleton) | F F D | – | – | 9.0 | – | – | 25% | 3,975 KB | 1 (+0) |
| [manuel-alvarez-alvarez/ariadne](https://github.com/manuel-alvarez-alvarez/ariadne) | F F B | – | – | 8.9 | – | – | 82% | 350 KB | 3 (+0) |
| [zajca/pohunek](https://github.com/zajca/pohunek) | F F B | 0 | 2,996 | 7.7 | 0% | 0% | 86% | 1,237 KB | 11 (+0) |
| [PASAKON/Agents-Core](https://github.com/PASAKON/Agents-Core) | F F D | – | – | 7.6 | 38% | 0% | 0% | 319 KB | 0 (+0) |
| [newsdayads/tigeriq-ai-lab](https://github.com/newsdayads/tigeriq-ai-lab) | F F C | 0 | 408 | 6.8 | 0% | 0% | 99% | 578 KB | 2 (+0) |
| [AISquare-Studio/aisquare-cli](https://github.com/AISquare-Studio/aisquare-cli) | F F B | – | – | 6.7 | – | – | 89% | 682 KB | 6 (+0) |
| [gilcambe/nexia](https://github.com/gilcambe/nexia) | F F C | 0 | 542 | 6.3 | 17% | 0% | 100% | 512 KB | 0 (+0) |
| [itsOmidKarami/kraft](https://github.com/itsOmidKarami/kraft) | F F B | – | – | 6.2 | 6% | 0% | 88% | 208 KB | 17 (+0) |
| [0xb1ob/picp](https://github.com/0xb1ob/picp) | F F B | 0 | 0 | 6.1 | – | – | 94% | 98 KB | 0 (+0) |
| [euron8/ai-dlc](https://github.com/euron8/ai-dlc) | F F E | 0 | 1,485 | 5.8 | 0% | 0% | 100% | 1,039 KB | 0 (+0) |
| [a11ign/agent-org](https://github.com/a11ign/agent-org) | F F D | 0 | 24,535 | 5.6 | 18% | 0% | 49% | 249 KB | 0 (+0) |
| [kinoko34077/devflow](https://github.com/kinoko34077/devflow) | F F C | 0 | 597 | 5.4 | 0% | 0% | 100% | 126 KB | 0 (+0) |
| [Gharib89/skills](https://github.com/Gharib89/skills) | F F B | 0 | 945 | 5.2 | 31% | 0% | 100% | 45 KB | 0 (+0) |
| [yogata/agent-dev-flow](https://github.com/yogata/agent-dev-flow) | F F C | 0 | 2,793 | 5.1 | 0% | 0% | 100% | 100 KB | 0 (+0) |
| [ellmos-ai/bach](https://github.com/ellmos-ai/bach) | F F B | 0 | 379 | 5.0 | 48% | 0% | 100% | 6,579 KB | 9 (+0) |
| [buildd-ai/buildd](https://github.com/buildd-ai/buildd) | F F B | 0 | 36 | 4.4 | 0% | 0% | 96% | 644 KB | 2 (+0) |
| [HarnessDesk/HarnessDesk](https://github.com/HarnessDesk/HarnessDesk) | F F B | – | – | 4.4 | – | – | 88% | 790 KB | 6 (+0) |
| [maba-pag/owlbear](https://github.com/maba-pag/owlbear) | F F B | 0 | 267 | 4.4 | 12% | 0% | 100% | 261 KB | 3 (+0) |
| [kurone-kito/idd-skill](https://github.com/kurone-kito/idd-skill) | F F E | 0 | 891 | 4.2 | 0% | 0% | 86% | 657 KB | 12 (+0) |
| [Agrim-Intelligence/sigma](https://github.com/Agrim-Intelligence/sigma) | F F B | 0 | 486 | 4.0 | 0% | 0% | 96% | 781 KB | 2 (+0) |
| [bogdan-alexandrescu/SwarmCloud](https://github.com/bogdan-alexandrescu/SwarmCloud) | F F B | – | – | 3.5 | – | – | 73% | 2,702 KB | 0 (+0) |
| [noahdgrant/nightshift](https://github.com/noahdgrant/nightshift) | F F C | 0 | 724 | 3.4 | 0% | 0% | 100% | 103 KB | 1 (+0) |
| [G-ACE-inc/server-core](https://github.com/G-ACE-inc/server-core) | F F C | 0 | 58 | 3.2 | 0% | 0% | 87% | 52 KB | 0 (+0) |
| [GCamposGit/DarkFactory](https://github.com/GCamposGit/DarkFactory) | F F B | 0 | 155 | 3.1 | 0% | 0% | 93% | 1,116 KB | 0 (+0) |
| [rick-dev-creator/avala](https://github.com/rick-dev-creator/avala) | F F B | 0 | 692 | 3.1 | 0% | 0% | 83% | 1,423 KB | 1 (+0) |
| [raiki61/works-factory](https://github.com/raiki61/works-factory) | F F C | – | – | 3.0 | – | – | 100% | 180 KB | 1 (+0) |
| [giantswarm/beekeeper](https://github.com/giantswarm/beekeeper) | F F B | 0 | 10 | 2.5 | 36% | 0% | 100% | 22 KB | 0 (+0) |
| [ElectricJack/agent-queue](https://github.com/ElectricJack/agent-queue) | F F B | – | – | 2.4 | – | – | 79% | 416 KB | 9 (+0) |
| [syntropic137/syntropic137](https://github.com/syntropic137/syntropic137) | F F A | – | – | 2.4 | – | – | 99% | 236 KB | 6 (+0) |
| [timerloggedout-spec/termux-monorepo](https://github.com/timerloggedout-spec/termux-monorepo) | F F C | 0 | 193,264 | 2.3 | 4% | – | 81% | 378 KB | 3 (+0) |
| [brandonapol/saddle](https://github.com/brandonapol/saddle) | F F B | 0 | 239 | 2.1 | 0% | 0% | 98% | 23 KB | 3 (+0) |
| [Flip-Engineering/baton](https://github.com/Flip-Engineering/baton) | F F C | – | – | 2.1 | – | – | 97% | 351 KB | 1 (+0) |
| [kasofsk/chuggy](https://github.com/kasofsk/chuggy) | F F D | 0 | 2,701 | 2.1 | 13% | 0% | – | 100 KB | 2 (+0) |
| [vamseeachanta/workspace-hub](https://github.com/vamseeachanta/workspace-hub) | F F B | 0 | 1,173 | 2.1 | 0% | 0% | 96% | 1,142 KB | 21 (+0) |
| [aphrollo/aphrollo-tools](https://github.com/aphrollo/aphrollo-tools) | F F A | – | – | 1.9 | – | – | 98% | 149 KB | 0 (+0) |
| [feigi/fleet-plugin](https://github.com/feigi/fleet-plugin) | F F C | 0 | 250 | 1.9 | 0% | 0% | 98% | 222 KB | 1 (+0) |
| [chetwerikoff/orchestrator-pack](https://github.com/chetwerikoff/orchestrator-pack) | F F B | 0 | 0 | 1.8 | – | – | 99% | 755 KB | 1 (+0) |
| [creedants/pstack-t3](https://github.com/creedants/pstack-t3) | F F C | 0 | 19 | 1.7 | 0% | 0% | 99% | 57 KB | 25 (+0) |
| [R4yHarris/github-agent-roster](https://github.com/R4yHarris/github-agent-roster) | F F D | 0 | 0 | 1.7 | – | – | – | 333 KB | 1 (+0) |
| [david-engelmann/maidan](https://github.com/david-engelmann/maidan) | F F A | 0 | 98 | 1.6 | 0% | 0% | 96% | 262 KB | 11 (+0) |
| [HJewkes/titan-platform](https://github.com/HJewkes/titan-platform) | F F A | – | – | 1.6 | – | – | 100% | 29 KB | 0 (+0) |
| [rafalpodles/board-planner](https://github.com/rafalpodles/board-planner) | F F C | 0 | 1,525 | 1.6 | 53% | 0% | 74% | 106 KB | 4 (+0) |
| [renatobardi/oute-agent](https://github.com/renatobardi/oute-agent) | F F D | 0 | 168 | 1.6 | 0% | 0% | – | 56 KB | 0 (+0) |
| [marioatcloudvane/litefactory](https://github.com/marioatcloudvane/litefactory) | F F D | – | – | 1.3 | – | – | 34% | 146 KB | 17 (+0) |
| [masseater/msa](https://github.com/masseater/msa) | F F D | 0 | 0 | 1.3 | – | – | 48% | 26 KB | 0 (+0) |
| [stabem/GraphHelm](https://github.com/stabem/GraphHelm) | F F D | 0 | 510 | 1.3 | 0% | 0% | – | 454 KB | 1 (+0) |
| [handarbeit/fabrik](https://github.com/handarbeit/fabrik) | F F D | 0 | 181 | 1.2 | 0% | 0% | 0% | 288 KB | 25 (+0) |
| [tale-project/tale](https://github.com/tale-project/tale) | F F B | – | – | 1.2 | – | – | 94% | 2,641 KB | 54 (+0) |
| [on-par/software-factory](https://github.com/on-par/software-factory) | F F A | 0 | 0 | 1.0 | 0% | 0% | 100% | 161 KB | 7 (+0) |
| [phanlemanh/acceptance-gate-kit](https://github.com/phanlemanh/acceptance-gate-kit) | F F C | – | – | 1.0 | – | – | 94% | 697 KB | 0 (+0) |
| [sourabhJainR/AUREN](https://github.com/sourabhJainR/AUREN) | F F B | 0 | 0 | 1.0 | 0% | 0% | 100% | 360 KB | 1 (+0) |
| [CodySwannGT/lisa](https://github.com/CodySwannGT/lisa) | F F B | – | – | 0.9 | – | – | 99% | 339 KB | 6 (+0) |
| [itkadr-git/myrmidon](https://github.com/itkadr-git/myrmidon) | F F B | – | – | 0.9 | – | – | 96% | 1,570 KB | 0 (+0) |
| [nexus-substrate/nexus-agents](https://github.com/nexus-substrate/nexus-agents) | F F A | 0 | 674 | 0.9 | 0% | 0% | 100% | 127 KB | 27 (+0) |
| [cbusillo/codex-skills](https://github.com/cbusillo/codex-skills) | F F C | 0 | 109 | 0.8 | 0% | 0% | 100% | 598 KB | 5 (+0) |
| [jianghailong-xy/orbit](https://github.com/jianghailong-xy/orbit) | F E B | – | – | 0.8 | 44% | 41% | 74% | 1,169 KB | 24 (+0) |
| [mickeyyaya/evolve-loop](https://github.com/mickeyyaya/evolve-loop) | F F B | – | – | 0.7 | – | – | 78% | 86 KB | 8 (+0) |
| [melvenac/Self-Improving-Agent](https://github.com/melvenac/Self-Improving-Agent) | F F B | 0 | 0 | 0.6 | 0% | 0% | 98% | 127 KB | 0 (+0) |
| [wecreates/Money-factory](https://github.com/wecreates/Money-factory) | F F B | – | – | 0.6 | – | – | 75% | 66 KB | 0 (+0) |
| [AutoDevJapan/cc-pc-tools-rs](https://github.com/AutoDevJapan/cc-pc-tools-rs) | F F A | 0 | 278 | 0.4 | 0% | 0% | 97% | 370 KB | 0 (+0) |
| [kodmial/continuum](https://github.com/kodmial/continuum) | F F C | – | – | 0.3 | – | – | 85% | 687 KB | 0 (+0) |
| [racecraft-lab/racecraft-plugins-public](https://github.com/racecraft-lab/racecraft-plugins-public) | F F A | – | – | 0.3 | – | – | 100% | 298 KB | 5 (+0) |
| [sinsan-develop/Anvil](https://github.com/sinsan-develop/Anvil) | F F D | – | – | 0.3 | – | – | – | 204 KB | 0 (+0) |
| [uw-syfi/vibesys](https://github.com/uw-syfi/vibesys) | F F B | – | – | 0.3 | – | – | 76% | 242 KB | 154 (+0) |
| [Derek-X-Wang/wefty](https://github.com/Derek-X-Wang/wefty) | F F A | 0 | 0 | 0.2 | – | – | 100% | 269 KB | 0 (+0) |
| [HJewkes/agent-chat](https://github.com/HJewkes/agent-chat) | F F C | – | – | 0.2 | – | – | 99% | 271 KB | 0 (+0) |
| [rafarc21/fleetflare](https://github.com/rafarc21/fleetflare) | F F B | – | – | 0.2 | – | – | 91% | 504 KB | 0 (+0) |
| [rxm7706/local-recipes](https://github.com/rxm7706/local-recipes) | F F B | 0 | 2,272 | 0.2 | 0% | 0% | 100% | 888 KB | 0 (+0) |
| [asklokesh/loki-mode](https://github.com/asklokesh/loki-mode) | F F C | 0 | 35,392 | 0.1 | 48% | 0% | 98% | 305 KB | 1,141 (+0) |
| [bajoicheg/g-cdc](https://github.com/bajoicheg/g-cdc) | F F D | – | – | 0.1 | – | – | 20% | 154 KB | 0 (+0) |
| [bwsalmon/silo](https://github.com/bwsalmon/silo) | F F A | – | – | 0.1 | – | – | 100% | 28 KB | 0 (+0) |
| [floor/teamcli](https://github.com/floor/teamcli) | F F B | – | – | 0.1 | – | – | 76% | 485 KB | 2 (+0) |
| [Gulliby-development/baked](https://github.com/Gulliby-development/baked) | F F B | – | – | 0.1 | – | – | 99% | 981 KB | 2 (+0) |
| [myungjoo/HIL-Claw](https://github.com/myungjoo/HIL-Claw) | F F B | – | – | 0.1 | – | – | 100% | 101 KB | 0 (+0) |
| [OpenAgentsInc/openagents](https://github.com/OpenAgentsInc/openagents) | F F D | – | – | 0.1 | 32% | 37% | 0% | 806 KB | 516 (+0) |
| [saymyname-app/agent-factory](https://github.com/saymyname-app/agent-factory) | F F C | – | – | 0.1 | – | – | 98% | 485 KB | 0 (+0) |
| [ShipfoxHQ/shipfox](https://github.com/ShipfoxHQ/shipfox) | F F B | – | – | 0.1 | – | – | 89% | 489 KB | 93 (+0) |
| [AnEntrypoint/gm](https://github.com/AnEntrypoint/gm) | F F E | 0 | 385 | 0.0 | 0% | 0% | 86% | 207 KB | 1 (+0) |
| [AviGopal/substrate](https://github.com/AviGopal/substrate) | F E C | 0 | 9 | 0.0 | 64% | 28% | 85% | 342 KB | 0 (+0) |
| [Dicklesworthstone/ntm](https://github.com/Dicklesworthstone/ntm) | F F D | 0 | 159 | 0.0 | 0% | 0% | 33% | 1,692 KB | 482 (+0) |
| [DraconDev/pi-goal-list-loop-audit](https://github.com/DraconDev/pi-goal-list-loop-audit) | F F C | 0 | 67 | 0.0 | 0% | 0% | 52% | 554 KB | 30 (+0) |
| [fabrig-ai/temper](https://github.com/fabrig-ai/temper) | F F D | 0 | 25,282 | 0.0 | 62% | 0% | – | 209 KB | 0 (+0) |
| [gvergnaud/bise](https://github.com/gvergnaud/bise) | F F C | – | – | 0.0 | – | – | 77% | 1,175 KB | 56 (+0) |
| [jonathanbranam/bridle](https://github.com/jonathanbranam/bridle) | F F C | 0 | 396 | 0.0 | 0% | 0% | 95% | 276 KB | 0 (+0) |
| [Khyretos/kreative-kompanion](https://github.com/Khyretos/kreative-kompanion) | F F D | 0 | 2,041 | 0.0 | 35% | 0% | – | 183 KB | 0 (+0) |
| [leshchenko1979/agent-factories](https://github.com/leshchenko1979/agent-factories) | F F D | – | – | 0.0 | – | – | – | 1,044 KB | 1 (+0) |
| [ottojung/viche](https://github.com/ottojung/viche) | F F D | 0 | 0 | 0.0 | 0% | 0% | 28% | 68 KB | 0 (+0) |
| [Round-Block/bisellium](https://github.com/Round-Block/bisellium) | F F A | – | – | 0.0 | – | – | 99% | 363 KB | 0 (+0) |
| [sase-org/sase](https://github.com/sase-org/sase) | F E B | – | – | 0.0 | 50% | 45% | 75% | 89 KB | 6 (+0) |
| [shep-pm/shep-kelpie](https://github.com/shep-pm/shep-kelpie) | F F C | – | – | 0.0 | – | – | 100% | 42 KB | 0 (+0) |
| [Simon-McIntosh/reckon](https://github.com/Simon-McIntosh/reckon) | F F D | 0 | 1,329 | 0.0 | 0% | 0% | 0% | 3,286 KB | 0 (+0) |
| [tamago2022/tamago-shinchoku](https://github.com/tamago2022/tamago-shinchoku) | F C E | – | – | 0.0 | 79% | 95% | 94% | 51,042 KB | 0 (+0) |
| [tampajohn/chug](https://github.com/tampajohn/chug) | F A D | 0 | 0 | 0.0 | 98% | 98% | – | 202 KB | 5 (+0) |
| [Tolkoton/claude-cli-config](https://github.com/Tolkoton/claude-cli-config) | F F D | 0 | 2,785 | 0.0 | 0% | 0% | – | 116 KB | 0 (+0) |
| [unxed/lunobot](https://github.com/unxed/lunobot) | F F C | 0 | 212 | 0.0 | 0% | 0% | 98% | 156 KB | 2 (+0) |
| [vilmire/adhdev](https://github.com/vilmire/adhdev) | F F C | 0 | 0 | 0.0 | 0% | 0% | 63% | 158 KB | 129 (+0) |
<!-- END GENERATED -->

## Running it

The list is kept up to date by two scripts, each of which pulls, runs, commits and pushes:

```sh
scripts/daily.sh      # find new candidates and screen them (steps 1 and 2)
scripts/hourly.sh     # recheck waiting repos (steps 3 and 4) and measure the listed ones
```

Classifying newly watched repos is run by hand with `python -m asf classify`, which needs the `claude` CLI signed in;
[context/classify-workflow.md](context/classify-workflow.md) has the steps.

You need Python 3.11 or newer, git, and a GitHub token (`GH_TOKEN`, or a signed-in `gh`). There are no other
dependencies. [context/](context/index.md) has the details for running and maintaining it, written for people and
coding agents alike.

## License

The code is [MIT](LICENSE). The data and reports are [CC BY 4.0](LICENSE-DATA).
