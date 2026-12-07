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
_326 repos, last measured 2026-12-07. Sorted by code lines on the median day. The [site](https://paul-gross.github.io/amazing-software-factories/) has the same data and sorts by anything._

### Assembly lines (326)

| Repository | Output · Autonomy · Discipline | Code lines/day | All lines/day | PRs/day | Night utilization | Day utilization | Main CI green | Largest file | Stars (week) |
|---|:-:|--:|--:|--:|--:|--:|--:|--:|--:|
| [GoogleCloudPlatform/scion](https://github.com/GoogleCloudPlatform/scion) | A A B | 143,805 | 165,764 | 66.9 | 92% | 61% | 95% | 5,872 KB | 2,163 (+1) |
| [sjawhar/legion](https://github.com/sjawhar/legion) | A C A | 71,140 | 100,410 | 24.2 | 78% | 60% | 92% | 225 KB | 8 (+0) |
| [cdknorow/coral](https://github.com/cdknorow/coral) | A D B | 45,551 | 51,954 | 0.2 | 60% | 21% | 97% | 140 KB | 81 (+14) |
| [bobmatnyc/trusty-tools](https://github.com/bobmatnyc/trusty-tools) | A D C | 43,112 | 68,660 | 34.4 | 67% | 10% | 98% | 631 KB | 24 (+0) |
| [jeong-sik/masc](https://github.com/jeong-sik/masc) | A E B | 42,708 | 77,586 | 215 | 48% | 14% | 100% | 2,294 KB | 5 (+0) |
| [vtmocanu/uzi](https://github.com/vtmocanu/uzi) | A F B | 41,992 | 45,196 | 19.5 | 35% | 30% | 98% | 2,193 KB | 158 (+0) |
| [rimio-ai/rimz](https://github.com/rimio-ai/rimz) | A B C | 40,506 | 40,517 | 20.7 | 85% | 24% | 100% | 441 KB | 38 (+0) |
| [compoundingtech/smalltalk](https://github.com/compoundingtech/smalltalk) | B C C | 39,145 | 134,200 | 66.1 | 78% | 50% | 61% | 1,742 KB | 4 (+0) |
| [deeeed/farmslot](https://github.com/deeeed/farmslot) | B E C | 34,934 | 40,174 | 29.0 | 56% | 49% | 56% | 3,196 KB | 6 (+0) |
| [hornjason/pai-harness](https://github.com/hornjason/pai-harness) | B F B | 30,140 | 39,726 | 28.2 | 39% | 5% | 97% | 597 KB | 0 (+0) |
| [constellation-works/orbit](https://github.com/constellation-works/orbit) | B F A | 28,156 | 51,730 | 157 | 52% | 0% | 100% | 303 KB | 24 (+0) |
| [gustavomhss/hugr-orchestra](https://github.com/gustavomhss/hugr-orchestra) | B F B | 27,853 | 167,130 | 17.8 | 10% | 7% | 96% | 187 KB | 0 (+0) |
| [ifdotpy/codex-studio](https://github.com/ifdotpy/codex-studio) | B D D | 27,437 | 116,913 | 14.7 | 69% | 49% | 6% | 246 KB | 4 (+0) |
| [atomantic/PortOS](https://github.com/atomantic/PortOS) | B F B | 27,009 | 46,055 | 133 | 22% | 14% | 100% | 141 KB | 77 (+0) |
| [bllshttng/fno](https://github.com/bllshttng/fno) | B D C | 26,047 | 37,585 | 41.7 | 66% | 38% | 96% | 546 KB | 2 (+0) |
| [Synapsium-Labs/ccrc-pwa](https://github.com/Synapsium-Labs/ccrc-pwa) | B C B | 25,909 | 44,353 | 37.2 | 79% | 60% | 96% | 904 KB | 6 (+0) |
| [ticoteam/tico](https://github.com/ticoteam/tico) | B E B | 25,758 | 46,858 | 84.4 | 57% | 25% | 98% | 396 KB | 1 (+0) |
| [razzant/ouroboros](https://github.com/razzant/ouroboros) | B C B | 24,042 | 36,809 | 35.9 | 78% | 44% | 97% | 587 KB | 1,765 (+6) |
| [kuhlman-labs/fishhawk](https://github.com/kuhlman-labs/fishhawk) | B E B | 22,629 | 28,503 | 9.1 | 56% | 30% | 96% | 801 KB | 9 (+0) |
| [bllshttng/footnote](https://github.com/bllshttng/footnote) | B C B | 22,596 | 27,897 | 44.1 | 77% | 40% | 97% | 552 KB | 2 (+0) |
| [Consiliency/agent-harness](https://github.com/Consiliency/agent-harness) | B C B | 22,154 | 27,540 | 20.1 | 72% | 24% | 99% | 1,418 KB | 1 (+0) |
| [natepiano/claude_commands](https://github.com/natepiano/claude_commands) | B E D | 21,905 | 49,365 | 0.0 | 48% | 60% | – | 575 KB | 2 (+0) |
| [michal-ciechan/Antiphon](https://github.com/michal-ciechan/Antiphon) | B C C | 21,864 | 90,259 | 0.1 | 78% | 29% | 50% | 579 KB | 1 (+0) |
| [alexec/Agents](https://github.com/alexec/Agents) | B E D | 21,849 | 36,813 | 64.4 | 50% | 54% | 81% | 20,146 KB | 1 (+0) |
| [hivecommons/hive](https://github.com/hivecommons/hive) | B E B | 21,228 | 42,827 | 99.1 | 48% | 44% | 92% | 6,392 KB | 100 (+1) |
| [leodearden/dark-factory](https://github.com/leodearden/dark-factory) | B C D | 20,832 | 26,427 | 0.0 | 77% | 38% | – | 1,039 KB | 2 (+0) |
| [itismyfield/AgentDesk](https://github.com/itismyfield/AgentDesk) | B B C | 20,495 | 48,580 | 15.6 | 81% | 43% | 99% | 279 KB | 11 (+0) |
| [preloop/preloop](https://github.com/preloop/preloop) | B F B | 20,459 | 27,754 | 14.5 | 26% | 53% | 99% | 589 KB | 98 (+0) |
| [Volpestyle/clankie](https://github.com/Volpestyle/clankie) | B E C | 20,322 | 73,258 | 19.2 | 57% | 9% | 69% | 318 KB | 1 (+0) |
| [yotamleo-org/Himmel](https://github.com/yotamleo-org/Himmel) | B B C | 20,124 | 26,845 | 0.0 | 84% | 14% | 100% | 4,439 KB | 15 (+0) |
| [Latand/delegatus](https://github.com/Latand/delegatus) | C C B | 19,825 | 39,007 | 20.5 | 88% | 5% | 98% | 1,236 KB | 44 (+0) |
| [loopx-project/loopx](https://github.com/loopx-project/loopx) | C E B | 18,860 | 32,728 | 56.3 | 58% | 12% | 98% | 2,374 KB | 6,814 (+15) |
| [TheCrimsonKing92/mcg-agent-orchestrator](https://github.com/TheCrimsonKing92/mcg-agent-orchestrator) | C B D | 18,738 | 19,738 | 0.0 | 84% | 37% | – | 203 KB | 0 (+0) |
| [rrnewton/agent-utils](https://github.com/rrnewton/agent-utils) | C E D | 17,661 | 26,634 | 0.0 | 57% | 17% | 0% | 4,723 KB | 3 (+0) |
| [Small-Tale/hotsheet2](https://github.com/Small-Tale/hotsheet2) | C C B | 16,516 | 23,487 | 0.0 | 73% | 57% | 79% | 459 KB | 0 (+0) |
| [fpresta0607/code-goblins](https://github.com/fpresta0607/code-goblins) | C F B | 16,429 | 14,988 | 26.1 | 74% | 0% | 100% | 145 KB | 1 (+0) |
| [swarmgraph/yoyodyne](https://github.com/swarmgraph/yoyodyne) | C E B | 16,337 | 15,780 | 66.8 | 48% | 0% | 100% | 686 KB | 1 (+0) |
| [xianxu/ariadne](https://github.com/xianxu/ariadne) | C B D | 16,324 | 43,706 | 0.0 | 86% | 66% | – | 102 KB | 0 (+0) |
| [sainteye/clawdline](https://github.com/sainteye/clawdline) | C F C | 16,018 | 27,911 | 0.0 | 18% | 35% | 56% | 20,387 KB | 2 (+0) |
| [jikig-ai/soleur](https://github.com/jikig-ai/soleur) | C F C | 15,941 | 28,438 | 13.0 | 57% | 25% | 98% | 530 KB | 21 (+0) |
| [craigoley/remudero](https://github.com/craigoley/remudero) | C B C | 14,930 | 21,100 | 120 | 89% | 39% | 100% | 5,251 KB | 0 (+0) |
| [intellibitz/susi](https://github.com/intellibitz/susi) | C E C | 14,808 | 62,016 | 30.6 | 45% | 12% | 62% | 65 KB | 3 (+0) |
| [dimipaun/fugaro](https://github.com/dimipaun/fugaro) | C F A | 14,443 | 25,021 | 100 | 30% | 23% | 90% | 430 KB | 0 (+0) |
| [fmogensen/ASF](https://github.com/fmogensen/ASF) | C E C | 13,417 | 35,815 | 55.1 | 44% | 17% | 98% | 325 KB | 3 (+0) |
| [devbasex/ai-plugins](https://github.com/devbasex/ai-plugins) | C C B | 13,193 | 38,842 | 46.4 | 75% | 4% | 100% | 617 KB | 1 (+0) |
| [yotamleo/Himmel](https://github.com/yotamleo/Himmel) | C C C | 13,125 | 20,524 | 68.5 | 72% | 67% | 100% | 4,357 KB | 15 (+0) |
| [thewoolleyman/livespec-orchestrator-beads-fabro](https://github.com/thewoolleyman/livespec-orchestrator-beads-fabro) | C B A | 12,909 | 217,522 | 61.1 | 90% | 42% | 100% | 158 KB | 0 (+0) |
| [charlieanna/autocode](https://github.com/charlieanna/autocode) | C D C | 12,746 | 23,001 | 43.6 | 63% | 43% | 94% | 158 KB | 1 (+0) |
| [SimulatorLife/AutoDev](https://github.com/SimulatorLife/AutoDev) | C F D | 12,701 | 70,517 | 0.6 | 0% | 21% | 33% | 281 KB | 1 (+0) |
| [shubhodeep1/coding-workflows](https://github.com/shubhodeep1/coding-workflows) | C D B | 12,693 | 16,476 | 44.5 | 61% | 30% | 100% | 1,623 KB | 2 (+0) |
| [favcrm/cadence](https://github.com/favcrm/cadence) | C F C | 12,271 | 14,800 | 24.7 | 40% | 20% | 100% | 621 KB | 0 (+0) |
| [OmniNode-ai/omnimarket](https://github.com/OmniNode-ai/omnimarket) | C B B | 12,231 | 18,307 | 66.4 | 85% | 49% | 90% | 338 KB | 2 (+0) |
| [manuel-alvarez-alvarez/ariadne](https://github.com/manuel-alvarez-alvarez/ariadne) | C F C | 12,033 | 16,711 | 11.7 | 3% | 24% | 70% | 350 KB | 2 (+0) |
| [developmentconexus-ops/conexus](https://github.com/developmentconexus-ops/conexus) | C E B | 11,943 | 83,536 | 19.1 | 42% | 8% | 84% | 41 KB | 0 (+0) |
| [subgentic/coral](https://github.com/subgentic/coral) | C C B | 11,396 | 13,825 | 0.0 | 72% | 58% | 88% | 268 KB | 137 (+0) |
| [ThomasMichon/copilot-extensions](https://github.com/ThomasMichon/copilot-extensions) | C E C | 11,350 | 29,155 | 120 | 85% | 14% | 56% | 317 KB | 4 (+0) |
| [code-yeongyu/oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent) | C D B | 11,302 | 30,692 | 51.4 | 64% | 2% | 78% | 1,483 KB | 71,340 (+8) |
| [Jason-Vaughan/TangleClaw](https://github.com/Jason-Vaughan/TangleClaw) | C F B | 11,191 | 12,273 | 10.1 | 37% | 23% | 76% | 806 KB | 15 (+0) |
| [Kangentic/kangentic](https://github.com/Kangentic/kangentic) | C F B | 10,609 | 16,219 | 10.0 | 9% | 43% | 100% | 585 KB | 158 (+2) |
| [JosiahAllard/Agentic-Project_Manager-Kit](https://github.com/JosiahAllard/Agentic-Project_Manager-Kit) | C B D | 10,464 | 18,086 | 0.0 | 84% | 11% | – | 443 KB | 0 |
| [manaty/ameesh](https://github.com/manaty/ameesh) | C E B | 10,099 | 13,530 | 28.0 | 60% | 50% | 98% | 1,123 KB | 0 (+0) |
| [BlackBeltTechnology/pi-agent-dashboard](https://github.com/BlackBeltTechnology/pi-agent-dashboard) | D F D | 9,846 | 19,459 | 2.9 | 31% | 0% | 50% | 3,327 KB | 361 (+4) |
| [ottojung/viche](https://github.com/ottojung/viche) | D F D | 9,791 | 164,375 | 0.2 | 10% | 22% | 0% | 236 KB | 0 (+0) |
| [mobasak/fabrik](https://github.com/mobasak/fabrik) | D F C | 9,648 | 40,290 | 0.0 | 40% | 25% | 100% | 550 KB | 1 (+0) |
| [FairladyZ625/harness-anything](https://github.com/FairladyZ625/harness-anything) | D F C | 9,418 | 15,796 | 19.8 | 66% | 18% | 55% | 128 KB | 233 (+0) |
| [verkyyi/claude-fleet](https://github.com/verkyyi/claude-fleet) | D F C | 9,310 | 11,078 | 7.6 | 49% | 0% | 94% | 637 KB | 2 (+0) |
| [platform-q-ai/quecto](https://github.com/platform-q-ai/quecto) | D D C | 9,286 | 14,960 | 9.0 | 68% | 5% | 100% | 49 KB | 3 (+0) |
| [dmz006/datawatch](https://github.com/dmz006/datawatch) | D D B | 9,176 | 9,925 | 0.0 | 69% | 19% | 100% | 4,285 KB | 7 (+0) |
| [mrinaldi2/gravity](https://github.com/mrinaldi2/gravity) | D E D | 9,059 | 11,177 | 0.3 | 68% | 0% | 30% | 17 KB | 0 (+0) |
| [yeetsoft/hatch](https://github.com/yeetsoft/hatch) | D E B | 9,043 | 26,787 | 33.4 | 59% | 0% | 99% | 419 KB | 1 (+0) |
| [apiad/aegis](https://github.com/apiad/aegis) | D C B | 9,043 | 10,188 | 10.6 | 78% | 4% | 72% | 343 KB | 22 (+0) |
| [smithersai/smithers](https://github.com/smithersai/smithers) | D F C | 8,186 | 11,275 | 0.1 | 26% | 0% | 53% | 5,368 KB | 465 (+10) |
| [digitaldrywood/detent](https://github.com/digitaldrywood/detent) | D E D | 8,141 | 19,736 | 0.0 | 49% | 10% | 25% | 261 KB | 20 (+0) |
| [sbluemin/fleet-harness](https://github.com/sbluemin/fleet-harness) | D F C | 7,970 | 46,223 | 18.4 | 18% | 0% | 98% | 693 KB | 18 (+0) |
| [coleam00/Archon](https://github.com/coleam00/Archon) | D F A | 7,572 | 22,836 | 21.1 | 26% | 0% | 97% | 44 KB | 24,070 (+2) |
| [arul28/ADE](https://github.com/arul28/ADE) | D F C | 7,543 | 11,184 | 17.2 | 32% | 14% | 99% | 8,727 KB | 147 (+0) |
| [chnlich/charlie-bot](https://github.com/chnlich/charlie-bot) | D C B | 7,494 | 11,849 | 71.8 | 82% | 0% | 99% | 260 KB | 8 (+0) |
| [beadhive/beadhive](https://github.com/beadhive/beadhive) | D C D | 7,426 | 23,751 | 0.0 | 76% | 25% | 60% | 231 KB | 32 (+1) |
| [AndrewDryga/coop](https://github.com/AndrewDryga/coop) | D E C | 7,180 | 11,890 | 0.1 | 48% | 8% | 82% | 209 KB | 100 (-1) |
| [dmlguq456/hearting](https://github.com/dmlguq456/hearting) | D E C | 7,080 | 13,413 | 27.1 | 58% | 0% | 100% | 501 KB | 10 (+0) |
| [CartagoGit/DelendAI](https://github.com/CartagoGit/DelendAI) | D C A | 6,986 | 12,743 | 61.0 | 74% | 0% | 100% | 59 KB | 1 (+0) |
| [zajca/pohunek](https://github.com/zajca/pohunek) | D E B | 6,953 | 12,039 | 9.9 | 52% | 9% | 76% | 1,242 KB | 10 (+0) |
| [tdduydev/xdev-hive](https://github.com/tdduydev/xdev-hive) | D F B | 6,903 | 84,844 | 21.0 | 1% | 0% | 84% | 213 KB | 0 (+0) |
| [kamilkreiser/Wednesday](https://github.com/kamilkreiser/Wednesday) | D F F | 6,800 | 93,984 | 0.0 | 43% | 0% | – | 8,190 KB | 0 (+0) |
| [Dicklesworthstone/ntm](https://github.com/Dicklesworthstone/ntm) | D F D | 6,775 | 10,363 | 0.0 | 2% | 16% | 33% | 1,692 KB | 473 (+1) |
| [gbvraju/agk](https://github.com/gbvraju/agk) | D E A | 6,766 | 8,279 | 26.4 | 66% | 6% | 98% | 281 KB | 1 (+0) |
| [vantt/forgent](https://github.com/vantt/forgent) | D E D | 6,730 | 17,688 | 0.1 | 56% | 40% | 0% | 255 KB | 0 (+0) |
| [HiromiShikata/npm-cli-github-issue-tower-defence-management](https://github.com/HiromiShikata/npm-cli-github-issue-tower-defence-management) | D E A | 6,727 | 11,278 | 6.9 | 51% | 22% | 100% | 187 KB | 0 (+0) |
| [diy-agent/diy](https://github.com/diy-agent/diy) | D F C | 6,666 | 9,975 | 11.6 | 15% | 17% | 90% | 378 KB | 0 (+0) |
| [rjmurillo/ai-agents](https://github.com/rjmurillo/ai-agents) | D E B | 6,560 | 30,428 | 19.2 | 70% | 8% | 99% | 1,129 KB | 50 (+0) |
| [ldecorps/swarmforgevc](https://github.com/ldecorps/swarmforgevc) | D D C | 6,353 | 18,397 | 0.0 | 70% | 13% | 100% | 226 KB | 1 (+0) |
| [sidorenkoalex/artel](https://github.com/sidorenkoalex/artel) | D F B | 6,326 | 7,437 | 2.8 | 51% | 0% | 98% | 394 KB | 0 (+0) |
| [agent-sh/tower-crane](https://github.com/agent-sh/tower-crane) | D B B | 6,309 | 8,397 | 16.1 | 83% | 22% | 100% | 151 KB | 0 (+0) |
| [upyoke/yoke](https://github.com/upyoke/yoke) | D F B | 6,073 | 5,284 | 32.2 | 54% | 0% | 97% | 605 KB | 0 (+0) |
| [rxm7706/local-recipes](https://github.com/rxm7706/local-recipes) | D E A | 6,059 | 34,573 | 4.0 | 56% | 0% | 100% | 451 KB | 0 (+0) |
| [paul-gross/blizzard](https://github.com/paul-gross/blizzard) | D E A | 5,979 | 12,155 | 15.1 | 58% | 7% | 90% | 155 KB | 7 (+2) |
| [VargaFoundation/choregos](https://github.com/VargaFoundation/choregos) | D F B | 5,901 | 24,640 | 27.6 | 33% | 0% | 76% | 270 KB | 0 (+0) |
| [qiangli/yoke](https://github.com/qiangli/yoke) | D F D | 5,871 | 6,333 | 0.0 | 59% | 0% | 0% | 613 KB | 1 (+0) |
| [MeloMar-IT/spaghetti-code-foundry](https://github.com/MeloMar-IT/spaghetti-code-foundry) | D C D | 5,839 | 8,658 | 1.2 | 71% | 28% | 49% | 323 KB | 0 (+0) |
| [Richards-LLC/cassy](https://github.com/Richards-LLC/cassy) | D F C | 5,766 | 9,550 | 9.4 | 30% | 12% | 96% | 2,284 KB | 0 (+0) |
| [Cheekyfellastef/stephan-os](https://github.com/Cheekyfellastef/stephan-os) | D F B | 5,658 | 9,057 | 7.4 | 50% | 0% | 94% | 641 KB | 0 (+0) |
| [hurttlocker/o8](https://github.com/hurttlocker/o8) | D F C | 5,606 | 7,216 | 21.0 | 40% | 24% | 59% | 388 KB | 20 (+0) |
| [passioncode-ai/fabric](https://github.com/passioncode-ai/fabric) | D E C | 5,497 | 15,594 | 0.5 | 46% | 6% | 93% | 5,711 KB | 1 (+0) |
| [taneliang/farcooler](https://github.com/taneliang/farcooler) | D E B | 5,148 | 12,220 | 0.0 | 76% | 0% | 94% | 590 KB | 1 (+0) |
| [volkb79-2/vbpub](https://github.com/volkb79-2/vbpub) | E E D | 4,966 | 16,118 | 0.0 | 78% | 0% | – | 1,263 KB | 0 (+0) |
| [Sfaiug/agentkit](https://github.com/Sfaiug/agentkit) | E F D | 4,644 | 5,968 | 67.2 | 48% | 0% | – | 540 KB | 3 (+0) |
| [integry/propr](https://github.com/integry/propr) | E F B | 4,564 | 8,863 | 10.5 | 42% | 22% | 100% | 4,314 KB | 49 (+3) |
| [cryptob1/graphyard](https://github.com/cryptob1/graphyard) | E E C | 4,464 | 7,743 | 0.0 | 57% | 38% | 73% | 138 KB | 1 (+0) |
| [nedschorus/nedschorus](https://github.com/nedschorus/nedschorus) | E C D | 4,431 | 8,082 | 66.4 | 82% | 20% | – | 294 KB | 3 (+0) |
| [taskqorg/taskq](https://github.com/taskqorg/taskq) | E C C | 4,306 | 50,938 | 31.0 | 75% | 0% | 95% | 538 KB | 0 (+0) |
| [SocialGouv/iterion](https://github.com/SocialGouv/iterion) | E F C | 4,219 | 25,876 | 13.7 | 0% | 0% | 88% | 697 KB | 20 (+0) |
| [sleep2agi/agent-network](https://github.com/sleep2agi/agent-network) | E F B | 4,055 | 5,648 | 21.6 | 56% | 0% | 100% | 1,022 KB | 127 (+0) |
| [ArcavenAE/marvel](https://github.com/ArcavenAE/marvel) | E F B | 4,011 | 4,583 | 10.9 | 19% | 8% | 97% | 172 KB | 1 (+0) |
| [Eden-Sun/agents-manager](https://github.com/Eden-Sun/agents-manager) | E F C | 3,939 | 6,112 | 0.0 | 30% | 0% | 86% | 400 KB | 2 (+0) |
| [Simon-McIntosh/reckon](https://github.com/Simon-McIntosh/reckon) | E F D | 3,910 | 14,023 | 0.0 | 33% | 0% | 0% | 3,286 KB | 0 (+0) |
| [schiste/Aethyme](https://github.com/schiste/Aethyme) | E F C | 3,849 | 5,979 | 23.2 | 46% | 0% | 94% | 1,095 KB | 0 (+0) |
| [mixpeek/amux](https://github.com/mixpeek/amux) | E E C | 3,797 | 5,296 | 1.5 | 50% | 48% | 76% | 4,674 KB | 588 (+3) |
| [leshchenko1979/opencrabs-dev-factory](https://github.com/leshchenko1979/opencrabs-dev-factory) | E F D | 3,776 | 8,915 | 0.7 | 25% | 4% | – | 181 KB | 0 (+0) |
| [joemooney/aida](https://github.com/joemooney/aida) | E C B | 3,682 | 6,255 | 26.3 | 81% | 5% | 98% | 600 KB | 8 (+0) |
| [HarnessDesk/HarnessDesk](https://github.com/HarnessDesk/HarnessDesk) | E F B | 3,550 | 4,130 | 9.6 | 0% | 0% | 88% | 790 KB | 5 (+1) |
| [medici-finance/assay](https://github.com/medici-finance/assay) | E D B | 3,471 | 7,669 | 37.8 | 63% | 6% | 80% | 238 KB | 7 (+0) |
| [ShiroDoromoto/amenbo](https://github.com/ShiroDoromoto/amenbo) | E F C | 3,246 | 4,852 | 15.7 | 36% | 8% | 98% | 1,002 KB | 3 (+0) |
| [tkadauke/syrus](https://github.com/tkadauke/syrus) | E F C | 3,235 | 41,171 | 8.4 | 9% | 3% | 53% | 270 KB | 12 (+1) |
| [megamen32/agent-herder](https://github.com/megamen32/agent-herder) | E E D | 3,167 | 7,042 | 5.7 | 56% | 29% | 10% | 6,837 KB | 1 (+0) |
| [yukimemi/magi](https://github.com/yukimemi/magi) | E F C | 3,075 | 5,400 | 8.6 | 54% | 0% | 84% | 1,117 KB | 2 (+0) |
| [platypeeps/sd-ai-command-pack](https://github.com/platypeeps/sd-ai-command-pack) | E E C | 2,935 | 3,350 | 14.1 | 59% | 41% | 100% | 252 KB | 1 (+0) |
| [tale-project/tale](https://github.com/tale-project/tale) | E F B | 2,872 | 3,682 | 3.7 | 36% | 0% | 94% | 2,641 KB | 50 (+0) |
| [scbrown/shantytown](https://github.com/scbrown/shantytown) | E F B | 2,866 | 3,948 | 8.9 | 72% | 0% | 100% | 716 KB | 0 (+0) |
| [8007342/tillandsias](https://github.com/8007342/tillandsias) | E F E | 2,778 | 4,410 | 28.3 | 62% | 0% | 76% | 1,803 KB | 6 (+0) |
| [vilmire/adhdev](https://github.com/vilmire/adhdev) | E E D | 2,727 | 10,519 | 0.0 | 56% | 0% | 47% | 158 KB | 127 (+0) |
| [laceyenterprises/adversarial-review](https://github.com/laceyenterprises/adversarial-review) | E E B | 2,625 | 4,604 | 16.9 | 71% | 0% | 99% | 442 KB | 1 (+0) |
| [picoduck/wollipog](https://github.com/picoduck/wollipog) | E E B | 2,611 | 2,617 | 16.3 | 63% | 25% | 99% | 1,962 KB | 3 (+0) |
| [knacklabs/symphony-forge](https://github.com/knacklabs/symphony-forge) | E F C | 2,609 | 7,048 | 16.6 | 34% | 53% | 55% | 540 KB | 12 (+0) |
| [5throck/ai-workspace-standards](https://github.com/5throck/ai-workspace-standards) | E F C | 2,462 | 11,137 | 15.8 | 48% | 25% | 93% | 624 KB | 27 (+0) |
| [andromarces/agent-loops](https://github.com/andromarces/agent-loops) | E F D | 2,430 | 3,518 | 10.8 | 64% | 0% | – | 74 KB | 3 (+0) |
| [Amit-Roy/agent-console](https://github.com/Amit-Roy/agent-console) | E F B | 2,357 | 11,336 | 9.1 | 66% | 0% | 86% | 680 KB | 1 (+0) |
| [jordansmall/spindrift](https://github.com/jordansmall/spindrift) | E F B | 2,288 | 6,973 | 21.8 | 49% | 20% | 76% | 97 KB | 5 (+0) |
| [zeyxx/CYNIC](https://github.com/zeyxx/CYNIC) | E E C | 2,271 | 3,736 | 1.3 | 41% | 0% | 76% | 83 KB | 1 (+0) |
| [thoerwink8/fleet-dao](https://github.com/thoerwink8/fleet-dao) | E F B | 2,234 | 5,433 | 12.0 | 38% | 0% | 71% | 169 KB | 2 (+0) |
| [l4ci/rota](https://github.com/l4ci/rota) | E F B | 1,995 | 2,198 | 26.6 | 0% | 0% | 100% | 66 KB | 4 (+0) |
| [JKershaw/LinearViewer](https://github.com/JKershaw/LinearViewer) | E F B | 1,988 | 8,548 | 9.0 | 25% | 0% | 100% | 1,182 KB | 2 (+0) |
| [ShiftLead/shiftlead](https://github.com/ShiftLead/shiftlead) | E F B | 1,972 | 7,235 | 0.0 | 54% | 3% | 97% | 722 KB | 0 (+0) |
| [argszero/emrg](https://github.com/argszero/emrg) | E F B | 1,965 | 1,755 | 10.5 | 0% | 0% | 99% | 505 KB | 16 (+0) |
| [ztrange/veri](https://github.com/ztrange/veri) | E F B | 1,938 | 6,637 | 33.2 | 29% | 0% | 100% | 78 KB | 0 (+0) |
| [stranske/Workflows](https://github.com/stranske/Workflows) | E F C | 1,858 | 7,911 | 36.0 | 66% | 3% | 100% | 394 KB | 1 (+0) |
| [yogata/agent-dev-flow](https://github.com/yogata/agent-dev-flow) | E F C | 1,811 | 10,104 | 7.5 | 45% | 13% | 100% | 102 KB | 0 (+0) |
| [Gharib89/skills](https://github.com/Gharib89/skills) | E F B | 1,806 | 4,803 | 6.5 | 57% | 14% | 100% | 45 KB | 0 (+0) |
| [thefrederiksen/devthrottle](https://github.com/thefrederiksen/devthrottle) | E F D | 1,789 | 33,186 | 23.4 | 56% | 6% | 50% | 3,082 KB | 110 (+0) |
| [genaforvena/mishe-tauftauf](https://github.com/genaforvena/mishe-tauftauf) | E E A | 1,783 | 3,122 | 0.0 | 51% | 26% | 89% | 406 KB | 4 (+0) |
| [daintreehq/daintree](https://github.com/daintreehq/daintree) | E F A | 1,775 | 3,027 | 35.9 | 10% | 6% | 95% | 430 KB | 90 (+0) |
| [xiechimon/pacman](https://github.com/xiechimon/pacman) | E F A | 1,762 | 7,082 | 24.2 | 27% | 0% | 93% | 121 KB | 3 (+0) |
| [TrebuchetDynamics/autowork](https://github.com/TrebuchetDynamics/autowork) | E F D | 1,741 | 10,006 | 0.0 | 17% | 7% | 0% | 535 KB | 1 (+0) |
| [ptr727/ProjectTemplate](https://github.com/ptr727/ProjectTemplate) | E F B | 1,688 | 2,200 | 13.4 | 10% | 0% | 98% | 124 KB | 1 (+0) |
| [mssoka/gru-command](https://github.com/mssoka/gru-command) | E F B | 1,681 | 6,435 | 2.1 | 57% | 0% | 87% | 776 KB | 0 (+0) |
| [lukemcqueen/hermes-cortex](https://github.com/lukemcqueen/hermes-cortex) | E F D | 1,649 | 4,309 | 0.0 | 47% | 15% | 0% | 474 KB | 4 (+0) |
| [stranske/Orchestrator](https://github.com/stranske/Orchestrator) | E F B | 1,582 | 1,942 | 9.8 | 20% | 0% | 100% | 431 KB | 0 (+0) |
| [BlueTeam-OU/agent-fabric](https://github.com/BlueTeam-OU/agent-fabric) | E E C | 1,546 | 6,634 | 10.0 | 55% | 8% | 96% | 193 KB | 1 (+0) |
| [wwind123/coding-review-agent-loop](https://github.com/wwind123/coding-review-agent-loop) | E F B | 1,508 | 3,131 | 3.9 | 11% | 0% | 100% | 561 KB | 12 (+0) |
| [Round-Block/bisellium](https://github.com/Round-Block/bisellium) | E F A | 1,497 | 17,055 | 21.5 | 29% | 0% | 99% | 363 KB | 0 (+0) |
| [takecchi/alteroid](https://github.com/takecchi/alteroid) | E F A | 1,472 | 2,444 | 12.9 | 42% | 0% | 98% | 349 KB | 1 (+0) |
| [handline-dev/handline](https://github.com/handline-dev/handline) | E F A | 1,434 | 11,329 | 28.2 | 48% | 5% | 99% | 46 KB | 0 (+0) |
| [quadseven/loom](https://github.com/quadseven/loom) | E E C | 1,429 | 2,577 | 19.1 | 42% | 53% | 100% | 1,060 KB | 0 (+0) |
| [perfectuser21/cecelia](https://github.com/perfectuser21/cecelia) | E F B | 1,379 | 2,800 | 10.2 | 22% | 0% | 95% | 151 KB | 0 (+0) |
| [fullsend-ai/fullsend](https://github.com/fullsend-ai/fullsend) | E F B | 1,293 | 2,329 | 10.7 | 24% | 0% | 80% | 402 KB | 193 (+1) |
| [maba-pag/owlbear](https://github.com/maba-pag/owlbear) | E E B | 1,242 | 2,187 | 10.6 | 48% | 32% | 100% | 258 KB | 3 (+0) |
| [curie-eng/curie](https://github.com/curie-eng/curie) | E F B | 1,210 | 25,567 | 14.6 | 55% | 4% | 93% | 860 KB | 54 (+0) |
| [orbi-build/orbi](https://github.com/orbi-build/orbi) | E F B | 1,143 | 2,727 | 6.5 | 83% | 0% | 99% | 104 KB | 264 (+1) |
| [dronrider/devkit](https://github.com/dronrider/devkit) | E F D | 1,140 | 44,509 | 0.1 | 0% | 0% | 0% | 1,319 KB | 0 (+0) |
| [nikhilsoman/synlynk](https://github.com/nikhilsoman/synlynk) | E F B | 1,128 | 2,421 | 10.2 | 47% | 0% | 75% | 275 KB | 1 (+0) |
| [cLazyZombie/aaa](https://github.com/cLazyZombie/aaa) | E F C | 1,078 | 1,682 | 0.0 | 64% | 0% | 81% | 143 KB | 0 (+0) |
| [teststuffstash/homelab](https://github.com/teststuffstash/homelab) | E F C | 1,071 | 7,299 | 21.9 | 29% | 21% | 97% | 607 KB | 0 (+0) |
| [hcipengm/cogneva](https://github.com/hcipengm/cogneva) | E F D | 1,034 | 4,080 | 0.0 | 15% | 0% | 7% | 1,672 KB | 37 (+0) |
| [Johnprempeh2/gs-agentic-manager](https://github.com/Johnprempeh2/gs-agentic-manager) | F F B | 947 | 66,372 | 7.4 | 34% | 0% | 97% | 1,430 KB | 0 (+0) |
| [JacobStephens2/thirdshift](https://github.com/JacobStephens2/thirdshift) | F F B | 931 | 2,917 | 10.8 | 6% | 11% | 94% | 647 KB | 4 (+0) |
| [griffinwork40/agent-afk](https://github.com/griffinwork40/agent-afk) | F F A | 829 | 1,379 | 15.6 | 16% | 0% | 95% | 68 KB | 68 (+1) |
| [chetwerikoff/orchestrator-pack](https://github.com/chetwerikoff/orchestrator-pack) | F F B | 807 | 1,559 | 2.5 | 10% | 0% | 99% | 725 KB | 1 (+0) |
| [G-Eskayo/marvin](https://github.com/G-Eskayo/marvin) | F F B | 771 | 1,544 | 5.9 | 12% | 0% | 98% | 111 KB | 3 (+0) |
| [a3ka/dev-harness](https://github.com/a3ka/dev-harness) | F F E | 734 | 38,366 | 25.1 | 28% | 0% | 88% | 192 KB | 0 (+0) |
| [syntropic137/syntropic137](https://github.com/syntropic137/syntropic137) | F F A | 716 | 1,183 | 5.7 | 49% | 0% | 97% | 236 KB | 6 (+0) |
| [akiojin/gwt](https://github.com/akiojin/gwt) | F F B | 690 | 6,089 | 33.2 | 44% | 0% | 100% | 2,621 KB | 5 (+0) |
| [ellmos-ai/bach](https://github.com/ellmos-ai/bach) | F F B | 683 | 1,658 | 5.4 | 33% | 0% | 99% | 6,579 KB | 9 (+0) |
| [pmark/arcadia](https://github.com/pmark/arcadia) | F F B | 639 | 1,608 | 21.5 | 8% | 0% | 98% | 326 KB | 1 (+0) |
| [kinoko34077/devflow](https://github.com/kinoko34077/devflow) | F F C | 638 | 1,005 | 6.6 | 62% | 0% | 100% | 120 KB | 0 (+0) |
| [rjwalters/loom](https://github.com/rjwalters/loom) | F F C | 593 | 1,815 | 23.7 | 48% | 0% | 99% | 705 KB | 13 (+0) |
| [MoonLadderStudios/MoonMind](https://github.com/MoonLadderStudios/MoonMind) | F F C | 589 | 4,093 | 8.4 | 70% | 0% | 59% | 1,277 KB | 13 (+0) |
| [mindattic/MindAttic.Orchestrator](https://github.com/mindattic/MindAttic.Orchestrator) | F F C | 585 | 10,403 | 0.0 | 47% | 45% | 100% | 334 KB | 0 (+0) |
| [popcre/ai-devops](https://github.com/popcre/ai-devops) | F F B | 573 | 7,075 | 13.0 | 22% | 0% | 100% | 126 KB | 0 (+0) |
| [0xb1ob/picp](https://github.com/0xb1ob/picp) | F F B | 543 | 1,039 | 4.4 | 27% | 0% | 97% | 95 KB | 0 (+0) |
| [newsdayads/tigeriq-ai-lab](https://github.com/newsdayads/tigeriq-ai-lab) | F F C | 525 | 1,651 | 8.1 | 29% | 0% | 99% | 578 KB | 2 (+0) |
| [marioatcloudvane/litefactory](https://github.com/marioatcloudvane/litefactory) | F F D | 510 | 2,744 | 2.6 | 9% | 0% | 36% | 146 KB | 17 (+0) |
| [jacobhausler/hermes-workflows](https://github.com/jacobhausler/hermes-workflows) | F F C | 413 | 1,377 | 4.9 | 27% | 0% | 82% | 845 KB | 11 (+0) |
| [vamseeachanta/workspace-hub](https://github.com/vamseeachanta/workspace-hub) | F F D | 386 | 2,562 | 1.8 | 33% | 0% | 50% | 7,014 KB | 21 (+0) |
| [CodySwannGT/lisa](https://github.com/CodySwannGT/lisa) | F F B | 374 | 2,961 | 8.6 | 0% | 0% | 99% | 339 KB | 6 (+0) |
| [ijun17/centralu](https://github.com/ijun17/centralu) | F F C | 356 | 3,160 | 10.4 | 6% | 0% | 99% | 628 KB | 1 (+0) |
| [sourabhJainR/AUREN](https://github.com/sourabhJainR/AUREN) | F F B | 323 | 582 | 4.7 | 0% | 0% | 100% | 360 KB | 1 (+0) |
| [Claudfather/Claudlobby](https://github.com/Claudfather/Claudlobby) | F F B | 316 | 1,135 | 12.4 | 61% | 0% | 99% | 382 KB | 0 (+0) |
| [benmarte/talos](https://github.com/benmarte/talos) | F F B | 266 | 563 | 5.1 | 0% | 0% | 99% | 717 KB | 4 (+0) |
| [GCamposGit/DarkFactory](https://github.com/GCamposGit/DarkFactory) | F F B | 250 | 659 | 5.8 | 0% | 0% | 94% | 1,116 KB | 0 (+0) |
| [serious-alchemy/arbiter](https://github.com/serious-alchemy/arbiter) | F F B | 244 | 895 | 9.4 | 0% | 0% | 90% | 459 KB | 0 (+0) |
| [KelpCoin/DreamLedger](https://github.com/KelpCoin/DreamLedger) | F F E | 238 | 1,363 | 3.8 | 11% | 0% | 21% | 115 KB | 0 (+0) |
| [euron8/ai-dlc](https://github.com/euron8/ai-dlc) | F F E | 231 | 10,699 | 12.5 | 55% | 0% | 100% | 967 KB | 0 (+0) |
| [Sharper-Flow/concord](https://github.com/Sharper-Flow/concord) | F F A | 195 | 963 | 5.5 | 0% | 0% | 98% | 319 KB | 2 (+0) |
| [AnEntrypoint/gm](https://github.com/AnEntrypoint/gm) | F E E | 193 | 672 | 0.0 | 78% | 0% | 74% | 199 KB | 1 (+0) |
| [MoRen9527/TriMetaverse](https://github.com/MoRen9527/TriMetaverse) | F F D | 177 | 10,146 | 0.0 | 0% | 0% | 0% | 254 KB | 0 (+0) |
| [timerloggedout-spec/termux-monorepo](https://github.com/timerloggedout-spec/termux-monorepo) | F F C | 176 | 271,343 | 9.0 | 0% | 0% | 84% | 378 KB | 3 (+0) |
| [gvergnaud/bise](https://github.com/gvergnaud/bise) | F F C | 166 | 277 | 0.0 | 0% | 0% | 77% | 1,175 KB | 55 (+0) |
| [gilcambe/nexia](https://github.com/gilcambe/nexia) | F F C | 155 | 587 | 20.0 | 68% | 0% | 100% | 512 KB | 0 (+0) |
| [kurone-kito/idd-skill](https://github.com/kurone-kito/idd-skill) | F F E | 50 | 1,582 | 7.6 | 46% | 0% | 98% | 636 KB | 12 (+1) |
| [giantswarm/beekeeper](https://github.com/giantswarm/beekeeper) | F F B | 43 | 3,921 | 14.4 | 0% | 0% | 100% | 22 KB | 0 (+0) |
| [alexwaumann/code-foundry](https://github.com/alexwaumann/code-foundry) | F F B | 35 | 4,063 | 12.6 | 26% | 0% | 77% | 348 KB | 0 (+0) |
| [Egoushka/chargehand](https://github.com/Egoushka/chargehand) | F F A | 33 | 1,000 | 7.9 | 0% | 0% | 92% | 78 KB | 1 (+0) |
| [AviGopal/substrate](https://github.com/AviGopal/substrate) | F F C | 20 | 485 | 0.0 | 67% | 0% | 91% | 339 KB | 0 (+0) |
| [Minntooos/Compounding-Loop](https://github.com/Minntooos/Compounding-Loop) | F F B | 17 | 3,424 | 0.0 | 54% | 0% | 96% | 70 KB | 0 (+0) |
| [automagik-dev/genie](https://github.com/automagik-dev/genie) | F F A | 15 | 2,553 | 2.4 | 18% | 0% | 88% | 151 KB | 351 (+0) |
| [djimit/djimitflo](https://github.com/djimit/djimitflo) | F F A | 11 | 256 | 6.3 | 0% | 0% | 100% | 386 KB | 2 (+0) |
| [itkadr-git/myrmidon](https://github.com/itkadr-git/myrmidon) | F F B | 0 | 9,506 | 68.0 | 0% | 0% | 96% | 1,570 KB | 0 (+0) |
| [songsid/AgEnD](https://github.com/songsid/AgEnD) | F F B | – | – | 49.6 | 0% | 0% | 100% | 1,452 KB | 8 (+0) |
| [purlis/purlis](https://github.com/purlis/purlis) | F C B | – | – | 40.0 | 71% | 73% | 97% | 1,039 KB | 12 (+0) |
| [modu-ai/moai-adk](https://github.com/modu-ai/moai-adk) | F F C | – | – | 30.0 | – | – | 85% | 263 KB | 1,264 (+0) |
| [HJewkes/titan-platform](https://github.com/HJewkes/titan-platform) | F F A | 0 | 39 | 28.4 | 0% | 0% | 99% | 29 KB | 0 (+0) |
| [Apeloff1/Skeleton](https://github.com/Apeloff1/Skeleton) | F F D | 0 | 0 | 28.3 | – | – | 25% | 3,975 KB | 1 (+0) |
| [goat-si/goat](https://github.com/goat-si/goat) | F C B | – | – | 26.2 | 72% | 72% | 84% | 3,196 KB | 199 (+2) |
| [coreplanelabs/switchboard](https://github.com/coreplanelabs/switchboard) | F F B | – | – | 20.6 | – | – | 99% | 884 KB | 5 (+0) |
| [pom11/hscc](https://github.com/pom11/hscc) | F F B | 0 | 1,017 | 19.7 | 50% | 0% | 99% | 318 KB | 7 (+0) |
| [nateprich-projects/command-center](https://github.com/nateprich-projects/command-center) | F F B | – | – | 18.2 | 14% | 0% | 99% | 1,120 KB | 0 (+0) |
| [bogdan-alexandrescu/SwarmCloud](https://github.com/bogdan-alexandrescu/SwarmCloud) | F F B | 0 | 172 | 17.4 | 0% | 0% | 100% | 2,702 KB | 0 (+0) |
| [Zennay/zCloud](https://github.com/Zennay/zCloud) | F F D | 0 | 0 | 16.2 | 10% | 0% | 12% | 279 KB | 0 (+0) |
| [kasofsk/chuggy](https://github.com/kasofsk/chuggy) | F F D | 0 | 914 | 15.6 | 0% | 0% | – | 124 KB | 2 (+0) |
| [gastownhall/gascity](https://github.com/gastownhall/gascity) | F E B | – | – | 15.3 | 58% | 8% | 91% | 2,326 KB | 1,630 (+9) |
| [martinambrus/haive](https://github.com/martinambrus/haive) | F F A | 0 | 8,228 | 14.1 | 50% | 0% | 97% | 289 KB | 5 (+0) |
| [cbusillo/codex-skills](https://github.com/cbusillo/codex-skills) | F F C | 0 | 0 | 12.4 | 0% | 0% | 100% | 598 KB | 5 (+0) |
| [Simple-With-Us/BotFleet](https://github.com/Simple-With-Us/BotFleet) | F F B | – | – | 11.8 | 52% | 23% | 100% | 1,056 KB | 4 (+0) |
| [uw-syfi/vibesys](https://github.com/uw-syfi/vibesys) | F F B | 0 | 1,295 | 11.7 | 0% | 0% | 79% | 242 KB | 149 (+0) |
| [zach-source/claude-factory](https://github.com/zach-source/claude-factory) | F F B | – | – | 11.3 | – | – | 99% | 703 KB | 4 (+0) |
| [kryptobaseddev/cleo](https://github.com/kryptobaseddev/cleo) | F F A | 0 | 2,093 | 10.8 | 0% | 0% | 92% | 317 KB | 160 (+0) |
| [crewship-ai/crewship](https://github.com/crewship-ai/crewship) | F F B | 0 | 12,325 | 10.6 | 0% | 0% | 99% | 167 KB | 5 (+0) |
| [david-engelmann/maidan](https://github.com/david-engelmann/maidan) | F F A | 0 | 71 | 10.5 | 0% | 0% | 97% | 262 KB | 11 (+0) |
| [Yeachan-Heo/oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode) | F F B | 0 | 8 | 10.0 | 12% | 0% | 76% | 5,627 KB | 41,232 (+17) |
| [obselate/tokate](https://github.com/obselate/tokate) | F F D | – | – | 9.1 | – | – | 98% | 43 KB | 1 (+0) |
| [buildd-ai/buildd](https://github.com/buildd-ai/buildd) | F F B | 0 | 109 | 8.9 | 0% | 0% | 100% | 640 KB | 2 (+0) |
| [stabem/GraphHelm](https://github.com/stabem/GraphHelm) | F F D | 0 | 231 | 8.8 | 0% | 0% | – | 454 KB | 1 (+0) |
| [henningfutrell/hopper](https://github.com/henningfutrell/hopper) | F F D | 0 | 10,454 | 8.5 | 26% | 0% | 35% | 142 KB | 1 (+0) |
| [wecreates/Money-factory](https://github.com/wecreates/Money-factory) | F F B | 0 | 0 | 8.5 | – | – | 75% | 66 KB | 0 (+0) |
| [itsOmidKarami/kraft](https://github.com/itsOmidKarami/kraft) | F F B | 0 | 343 | 8.3 | 0% | 0% | 95% | 185 KB | 16 (+0) |
| [AISquare-Studio/aisquare-cli](https://github.com/AISquare-Studio/aisquare-cli) | F F B | – | – | 6.7 | – | – | 89% | 682 KB | 6 (+0) |
| [ToanMobile/agent-workbench](https://github.com/ToanMobile/agent-workbench) | F F C | – | – | 6.2 | – | – | 88% | 688 KB | 2 (+0) |
| [on-par/software-factory](https://github.com/on-par/software-factory) | F F A | 0 | 1,773 | 5.9 | 0% | 0% | 100% | 161 KB | 7 (+0) |
| [fontanierh/atelier](https://github.com/fontanierh/atelier) | F F D | – | – | 4.9 | 0% | 0% | 100% | 154 KB | 4 (+0) |
| [beyond10x/conductor](https://github.com/beyond10x/conductor) | F F B | – | – | 4.7 | – | – | 100% | 1,536 KB | 0 (+0) |
| [shep-pm/shep-kelpie](https://github.com/shep-pm/shep-kelpie) | F F C | 0 | 0 | 4.7 | – | – | 100% | 42 KB | 0 (+0) |
| [saymyname-app/agent-factory](https://github.com/saymyname-app/agent-factory) | F F C | 0 | 0 | 4.6 | 0% | 0% | 98% | 485 KB | 0 (+0) |
| [cristiangirlea/harness](https://github.com/cristiangirlea/harness) | F F B | 0 | 2 | 4.5 | 0% | 0% | 97% | 53 KB | 3 (+0) |
| [sinsan-develop/Anvil](https://github.com/sinsan-develop/Anvil) | F F D | 0 | 25,013 | 4.5 | 0% | 0% | – | 204 KB | 0 (+0) |
| [drmoisan/drm-copilot](https://github.com/drmoisan/drm-copilot) | F F B | 0 | 11,793 | 4.1 | 0% | 0% | 98% | 24 KB | 0 (+0) |
| [PASAKON/Agents-Core](https://github.com/PASAKON/Agents-Core) | F F D | – | – | 4.1 | 0% | 0% | 0% | 206 KB | 0 (+0) |
| [Derek-X-Wang/wefty](https://github.com/Derek-X-Wang/wefty) | F F A | – | – | 4.0 | – | – | 100% | 269 KB | 0 (+0) |
| [repairman29/chump](https://github.com/repairman29/chump) | F F E | 0 | 3,043 | 3.9 | 0% | 0% | 98% | 645 KB | 0 (+0) |
| [mickeyyaya/evolve-loop](https://github.com/mickeyyaya/evolve-loop) | F F B | – | – | 3.7 | 34% | 0% | 80% | 86 KB | 8 (+0) |
| [dreadnought-foundry/bureau-pipeline](https://github.com/dreadnought-foundry/bureau-pipeline) | F F B | 0 | 6,714 | 3.4 | 18% | 0% | 97% | 1,029 KB | 0 (+0) |
| [Agrim-Intelligence/sigma](https://github.com/Agrim-Intelligence/sigma) | F F B | 0 | 2,291 | 3.2 | 0% | 0% | 96% | 734 KB | 2 (+0) |
| [AutoDevJapan/cc-pc-tools-rs](https://github.com/AutoDevJapan/cc-pc-tools-rs) | F F A | 0 | 0 | 3.2 | 0% | 0% | 98% | 370 KB | 0 (+0) |
| [minhtri2710/munsu](https://github.com/minhtri2710/munsu) | F F D | 0 | 267 | 3.1 | 0% | 0% | 0% | 53 KB | 1 (+0) |
| [rick-dev-creator/avala](https://github.com/rick-dev-creator/avala) | F F B | 0 | 692 | 3.1 | 0% | 0% | 83% | 1,423 KB | 1 (+0) |
| [raiki61/works-factory](https://github.com/raiki61/works-factory) | F F C | – | – | 3.0 | – | – | 100% | 180 KB | 1 (+0) |
| [a11ign/agent-org](https://github.com/a11ign/agent-org) | F F C | 0 | 857 | 2.9 | 0% | 0% | 76% | 249 KB | 0 (+0) |
| [noahdgrant/nightshift](https://github.com/noahdgrant/nightshift) | F F C | 0 | 302 | 2.9 | 0% | 0% | 99% | 64 KB | 1 (+0) |
| [brandonapol/saddle](https://github.com/brandonapol/saddle) | F F B | 0 | 6,923 | 2.7 | 20% | 0% | 98% | 22 KB | 3 (+0) |
| [keanji-x/neige-calm](https://github.com/keanji-x/neige-calm) | F F B | – | – | 2.7 | – | – | 79% | 312 KB | 1 (+0) |
| [melvenac/Self-Improving-Agent](https://github.com/melvenac/Self-Improving-Agent) | F F B | 0 | 11 | 2.7 | 0% | 0% | 97% | 127 KB | 0 (+0) |
| [ElectricJack/agent-queue](https://github.com/ElectricJack/agent-queue) | F F B | – | – | 2.4 | – | – | 79% | 416 KB | 9 (+0) |
| [asklokesh/loki-mode](https://github.com/asklokesh/loki-mode) | F F C | 0 | 8,329 | 2.2 | 18% | 0% | 96% | 1,470 KB | 1,129 (+0) |
| [feigi/fleet-plugin](https://github.com/feigi/fleet-plugin) | F F C | 0 | 527 | 2.0 | 0% | 0% | 96% | 215 KB | 1 (+0) |
| [G-ACE-inc/server-core](https://github.com/G-ACE-inc/server-core) | F F C | 0 | 10,795 | 2.0 | 0% | 0% | 98% | 50 KB | 0 (+0) |
| [aphrollo/aphrollo-tools](https://github.com/aphrollo/aphrollo-tools) | F F A | – | – | 1.9 | – | – | 98% | 149 KB | 0 (+0) |
| [Agent-Clubhouse/Goobers](https://github.com/Agent-Clubhouse/Goobers) | F F A | – | – | 1.8 | – | – | 97% | 243 KB | 9 (+0) |
| [Gulliby-development/baked](https://github.com/Gulliby-development/baked) | F F B | 0 | 0 | 1.8 | 0% | 0% | 99% | 981 KB | 2 (+0) |
| [akmaier/agent-m](https://github.com/akmaier/agent-m) | F F C | – | – | 1.6 | – | – | 100% | 190 KB | 2 (+0) |
| [handarbeit/fabrik](https://github.com/handarbeit/fabrik) | F F D | 0 | 1,125 | 1.6 | 0% | 0% | 0% | 287 KB | 25 (+0) |
| [HJewkes/agent-chat](https://github.com/HJewkes/agent-chat) | F F C | – | – | 1.6 | – | – | 99% | 271 KB | 0 (+0) |
| [racecraft-lab/racecraft-plugins-public](https://github.com/racecraft-lab/racecraft-plugins-public) | F F A | 0 | 0 | 1.6 | 0% | 0% | 100% | 298 KB | 5 (+0) |
| [Flip-Engineering/baton](https://github.com/Flip-Engineering/baton) | F F D | 0 | 1,122 | 1.5 | 0% | 0% | 83% | 348 KB | 1 (+0) |
| [masseater/msa](https://github.com/masseater/msa) | F F D | 0 | 0 | 1.3 | – | – | 48% | 26 KB | 0 (+0) |
| [creedants/pstack-t3](https://github.com/creedants/pstack-t3) | F F C | 0 | 4,891 | 1.2 | 27% | 0% | 99% | 57 KB | 22 (+0) |
| [James3014/Nexus-new](https://github.com/James3014/Nexus-new) | F F B | 0 | 0 | 1.1 | 0% | 0% | 100% | 1,060 KB | 0 (+0) |
| [kodmial/continuum](https://github.com/kodmial/continuum) | F F C | 0 | 71 | 1.1 | 0% | 0% | 85% | 687 KB | 0 (+0) |
| [OpenAgentsInc/openagents](https://github.com/OpenAgentsInc/openagents) | F F D | – | – | 1.0 | 25% | 23% | 0% | 448 KB | 474 (+2) |
| [phanlemanh/acceptance-gate-kit](https://github.com/phanlemanh/acceptance-gate-kit) | F F C | – | – | 1.0 | – | – | 94% | 697 KB | 0 (+0) |
| [rafalpodles/board-planner](https://github.com/rafalpodles/board-planner) | F F C | 0 | 210 | 1.0 | 0% | 0% | 96% | 104 KB | 4 (+0) |
| [Userfrom1995/RandomLabs](https://github.com/Userfrom1995/RandomLabs) | F F C | 0 | 149 | 0.9 | 0% | 0% | 90% | 3,845 KB | 1 (+0) |
| [R4yHarris/github-agent-roster](https://github.com/R4yHarris/github-agent-roster) | F F D | 0 | 266 | 0.8 | 0% | 0% | – | 710 KB | 1 (+0) |
| [myungjoo/HIL-Claw](https://github.com/myungjoo/HIL-Claw) | F F B | 0 | 0 | 0.7 | – | – | 100% | 101 KB | 0 (+0) |
| [jianghailong-xy/orbit](https://github.com/jianghailong-xy/orbit) | F E C | – | – | 0.6 | 59% | 75% | 68% | 1,006 KB | 9 (+0) |
| [bwsalmon/silo](https://github.com/bwsalmon/silo) | F F A | – | – | 0.5 | – | – | 100% | 29 KB | 0 (+0) |
| [floor/teamcli](https://github.com/floor/teamcli) | F E B | 0 | 0 | 0.5 | 56% | 20% | 76% | 485 KB | 2 (+0) |
| [marcogallotta/switchstand](https://github.com/marcogallotta/switchstand) | F F B | – | – | 0.5 | – | – | 99% | 87 KB | 0 (+0) |
| [ekayaprod/jules-agent-roster](https://github.com/ekayaprod/jules-agent-roster) | F F B | – | – | 0.4 | – | – | 95% | 66 KB | 4 (+0) |
| [frontiermaxxing/Nitely](https://github.com/frontiermaxxing/Nitely) | F F E | – | – | 0.4 | – | – | 75% | 336 KB | 1 (+0) |
| [ShipfoxHQ/shipfox](https://github.com/ShipfoxHQ/shipfox) | F F B | – | – | 0.4 | – | – | 89% | 489 KB | 90 (+0) |
| [rafarc21/fleetflare](https://github.com/rafarc21/fleetflare) | F F B | 0 | 121 | 0.3 | 0% | 0% | 92% | 504 KB | 0 (+0) |
| [MattFlower/limitless](https://github.com/MattFlower/limitless) | F F C | 0 | 0 | 0.2 | – | – | 98% | 165 KB | 0 (+0) |
| [alfianisnan26/claudepilot](https://github.com/alfianisnan26/claudepilot) | F F C | – | – | 0.1 | – | – | 100% | 472 KB | 0 (+0) |
| [bajoicheg/g-cdc](https://github.com/bajoicheg/g-cdc) | F F D | – | – | 0.1 | – | – | 20% | 154 KB | 0 (+0) |
| [nexus-substrate/nexus-agents](https://github.com/nexus-substrate/nexus-agents) | F F A | – | – | 0.1 | – | – | 100% | 127 KB | 26 (+0) |
| [turbokast/mythhelm](https://github.com/turbokast/mythhelm) | F F B | – | – | 0.1 | – | – | 98% | 54 KB | 0 (+0) |
| [AnEntrypoint/rs-plugkit](https://github.com/AnEntrypoint/rs-plugkit) | F F E | – | – | 0.0 | – | – | 99% | 509 KB | 0 (+0) |
| [byronxlg/unattended](https://github.com/byronxlg/unattended) | F F B | – | – | 0.0 | – | – | 91% | 43 KB | 0 (+0) |
| [Disinto/disinto](https://github.com/Disinto/disinto) | F F D | – | – | 0.0 | – | – | – | 80 KB | 0 (+0) |
| [DraconDev/pi-goal-list-loop-audit](https://github.com/DraconDev/pi-goal-list-loop-audit) | F F D | 0 | 1,121 | 0.0 | 0% | 0% | 39% | 554 KB | 31 (+0) |
| [fabrig-ai/temper](https://github.com/fabrig-ai/temper) | F F D | 0 | 25,282 | 0.0 | 62% | 0% | – | 209 KB | 0 (+0) |
| [hisamekms/dagq](https://github.com/hisamekms/dagq) | F F D | – | – | 0.0 | – | – | 4% | 474 KB | 0 (+0) |
| [illideristudios/chief-of-stuff](https://github.com/illideristudios/chief-of-stuff) | F F C | – | – | 0.0 | – | – | 96% | 99 KB | 1 (+0) |
| [janoist1/projectman](https://github.com/janoist1/projectman) | F F D | – | – | 0.0 | – | – | – | 320 KB | 0 (+0) |
| [jonathanbranam/bridle](https://github.com/jonathanbranam/bridle) | F F C | 0 | 115 | 0.0 | 0% | 0% | 96% | 269 KB | 0 (+0) |
| [kriscendobot/garden](https://github.com/kriscendobot/garden) | F F D | – | – | 0.0 | – | – | 0% | 673 KB | 3 (+0) |
| [leshchenko1979/agent-factories](https://github.com/leshchenko1979/agent-factories) | F F D | 0 | 0 | 0.0 | 0% | 0% | – | 1,044 KB | 1 (+0) |
| [pullboard-dev/pullboard](https://github.com/pullboard-dev/pullboard) | F F D | – | – | 0.0 | – | – | 28% | 308 KB | 857 (+1) |
| [renatobardi/oute-agent](https://github.com/renatobardi/oute-agent) | F F D | – | – | 0.0 | – | – | – | 56 KB | 0 (+0) |
| [sase-org/sase](https://github.com/sase-org/sase) | F F C | – | – | 0.0 | 41% | 0% | 50% | 88 KB | 6 (+0) |
| [shine2lay/temper-ai](https://github.com/shine2lay/temper-ai) | F F A | – | – | 0.0 | – | – | 92% | 254 KB | 0 (+0) |
| [tamago2022/tamago-shinchoku](https://github.com/tamago2022/tamago-shinchoku) | F C E | – | – | 0.0 | 79% | 95% | 94% | 51,042 KB | 0 (+0) |
| [tampajohn/chug](https://github.com/tampajohn/chug) | F E D | 0 | 2 | 0.0 | 96% | 0% | – | 202 KB | 5 (+0) |
| [Tolkoton/claude-cli-config](https://github.com/Tolkoton/claude-cli-config) | F F D | 0 | 2,785 | 0.0 | 0% | 0% | – | 116 KB | 0 (+0) |
| [UndefinedDatabase/remedy](https://github.com/UndefinedDatabase/remedy) | F F C | – | – | 0.0 | – | – | 90% | 319 KB | 1 (+0) |
| [unxed/lunobot](https://github.com/unxed/lunobot) | F B C | 0 | 279 | 0.0 | 84% | 38% | 86% | 156 KB | 2 (+0) |
| [VeigaPunk/shokunin](https://github.com/VeigaPunk/shokunin) | F F F | – | – | 0.0 | – | – | – | 110 KB | 0 (+0) |
| [widoriezebos/agentic-tools](https://github.com/widoriezebos/agentic-tools) | F F D | – | – | 0.0 | – | – | 42% | 268 KB | 0 (+0) |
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
