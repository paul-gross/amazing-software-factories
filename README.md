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
_318 repos, last measured 2026-12-13. Sorted by code lines on the median day. The [site](https://paul-gross.github.io/amazing-software-factories/) has the same data and sorts by anything._

### Assembly lines (318)

| Repository | Output · Autonomy · Discipline | Code lines/day | All lines/day | PRs/day | Night utilization | Day utilization | Main CI green | Largest file | Stars (week) |
|---|:-:|--:|--:|--:|--:|--:|--:|--:|--:|
| [sjawhar/legion](https://github.com/sjawhar/legion) | A C A | 71,140 | 100,410 | 24.2 | 78% | 60% | 92% | 225 KB | 8 (+0) |
| [loopx-project/loopx](https://github.com/loopx-project/loopx) | A E B | 54,198 | 97,109 | 67.5 | 59% | 56% | 75% | 2,374 KB | 6,857 (+7) |
| [Eden-Sun/agents-manager](https://github.com/Eden-Sun/agents-manager) | A D B | 49,851 | 68,090 | 0.0 | 62% | 10% | 86% | 401 KB | 2 (+0) |
| [GoogleCloudPlatform/scion](https://github.com/GoogleCloudPlatform/scion) | A C B | 49,275 | 61,432 | 79.9 | 78% | 29% | 98% | 6,002 KB | 2,197 (+5) |
| [cdknorow/coral](https://github.com/cdknorow/coral) | A D B | 45,551 | 51,954 | 0.2 | 60% | 21% | 97% | 140 KB | 81 (+14) |
| [jeong-sik/masc](https://github.com/jeong-sik/masc) | A E B | 41,864 | 68,340 | 180 | 40% | 32% | 91% | 2,294 KB | 5 (+0) |
| [michal-ciechan/Antiphon](https://github.com/michal-ciechan/Antiphon) | B E C | 39,629 | 144,914 | 0.1 | 58% | 30% | 50% | 647 KB | 1 (+0) |
| [bobmatnyc/trusty-tools](https://github.com/bobmatnyc/trusty-tools) | B B C | 39,211 | 51,848 | 38.7 | 87% | 53% | 100% | 637 KB | 25 (+1) |
| [compoundingtech/smalltalk](https://github.com/compoundingtech/smalltalk) | B C C | 39,145 | 134,200 | 66.1 | 78% | 50% | 61% | 1,742 KB | 4 (+0) |
| [deeeed/farmslot](https://github.com/deeeed/farmslot) | B E C | 33,599 | 55,984 | 29.1 | 55% | 35% | 83% | 3,196 KB | 6 (+0) |
| [hornjason/pai-harness](https://github.com/hornjason/pai-harness) | B F B | 30,140 | 39,726 | 28.2 | 39% | 5% | 97% | 597 KB | 0 (+0) |
| [Small-Tale/hotsheet2](https://github.com/Small-Tale/hotsheet2) | B E B | 27,467 | 32,146 | 0.0 | 60% | 43% | 81% | 512 KB | 0 (+0) |
| [ifdotpy/codex-studio](https://github.com/ifdotpy/codex-studio) | B D D | 27,437 | 116,913 | 14.7 | 69% | 49% | 6% | 246 KB | 4 (+0) |
| [bllshttng/fno](https://github.com/bllshttng/fno) | B D C | 26,047 | 37,585 | 41.7 | 66% | 38% | 96% | 546 KB | 2 (+0) |
| [Synapsium-Labs/ccrc-pwa](https://github.com/Synapsium-Labs/ccrc-pwa) | B C B | 25,909 | 44,353 | 37.2 | 79% | 60% | 96% | 904 KB | 6 (+0) |
| [OmniNode-ai/omnimarket](https://github.com/OmniNode-ai/omnimarket) | B D B | 25,789 | 46,272 | 54.6 | 69% | 0% | 90% | 548 KB | 2 (+0) |
| [hivecommons/hive](https://github.com/hivecommons/hive) | B F B | 25,549 | 31,362 | 103 | 36% | 45% | 91% | 7,443 KB | 102 (+0) |
| [ThomasMichon/copilot-extensions](https://github.com/ThomasMichon/copilot-extensions) | B B D | 25,475 | 594,617 | 103 | 86% | 27% | 56% | 317 KB | 4 (+0) |
| [BlackBeltTechnology/pi-agent-dashboard](https://github.com/BlackBeltTechnology/pi-agent-dashboard) | B E C | 25,130 | 60,578 | 4.4 | 41% | 16% | 62% | 3,327 KB | 367 (+0) |
| [sbluemin/fleet-harness](https://github.com/sbluemin/fleet-harness) | B F C | 23,292 | 41,362 | 22.6 | 31% | 32% | 100% | 790 KB | 18 (+0) |
| [bllshttng/footnote](https://github.com/bllshttng/footnote) | B C B | 22,596 | 27,897 | 44.1 | 77% | 40% | 97% | 552 KB | 2 (+0) |
| [natepiano/claude_commands](https://github.com/natepiano/claude_commands) | B E D | 21,905 | 49,365 | 0.0 | 48% | 60% | – | 575 KB | 2 (+0) |
| [alexec/Agents](https://github.com/alexec/Agents) | B E D | 21,849 | 36,813 | 64.4 | 50% | 54% | 81% | 20,146 KB | 1 (+0) |
| [chnlich/charlie-bot](https://github.com/chnlich/charlie-bot) | B C B | 21,758 | 33,784 | 73.3 | 76% | 31% | 95% | 248 KB | 8 (+0) |
| [leodearden/dark-factory](https://github.com/leodearden/dark-factory) | B C D | 20,832 | 26,427 | 0.0 | 77% | 38% | – | 1,039 KB | 2 (+0) |
| [constellation-works/orbit](https://github.com/constellation-works/orbit) | B E B | 20,813 | 49,829 | 179 | 57% | 52% | 82% | 348 KB | 24 (+0) |
| [mindattic/MindAttic.Orchestrator](https://github.com/mindattic/MindAttic.Orchestrator) | B D D | 20,558 | 35,175 | 0.0 | 70% | 29% | 24% | 353 KB | 0 (+0) |
| [jikig-ai/soleur](https://github.com/jikig-ai/soleur) | B F C | 20,421 | 42,854 | 12.1 | 34% | 22% | 95% | 541 KB | 22 (+0) |
| [Volpestyle/clankie](https://github.com/Volpestyle/clankie) | B E C | 20,322 | 73,258 | 19.2 | 57% | 9% | 69% | 318 KB | 1 (+0) |
| [TheCrimsonKing92/mcg-agent-orchestrator](https://github.com/TheCrimsonKing92/mcg-agent-orchestrator) | C B D | 18,738 | 19,738 | 0.0 | 84% | 37% | – | 203 KB | 0 (+0) |
| [itismyfield/AgentDesk](https://github.com/itismyfield/AgentDesk) | C B C | 17,966 | 29,201 | 18.5 | 88% | 21% | 100% | 272 KB | 11 (+0) |
| [rimio-ai/rimz](https://github.com/rimio-ai/rimz) | C E C | 17,919 | 32,106 | 20.6 | 48% | 14% | 100% | 574 KB | 39 (+0) |
| [sainteye/clawdline](https://github.com/sainteye/clawdline) | C F C | 17,723 | 47,889 | 0.0 | 29% | 10% | 56% | 20,387 KB | 2 (+0) |
| [digitaldrywood/detent](https://github.com/digitaldrywood/detent) | C F D | 17,187 | 20,071 | 1.6 | 26% | 40% | 25% | 276 KB | 20 (+0) |
| [yotamleo-org/Himmel](https://github.com/yotamleo-org/Himmel) | C C C | 17,112 | 28,344 | 19.2 | 73% | 63% | 100% | 368 KB | 15 (+0) |
| [modu-ai/moai-adk](https://github.com/modu-ai/moai-adk) | C C C | 16,425 | 22,032 | 13.4 | 77% | 47% | 85% | 331 KB | 1,273 (+3) |
| [xianxu/ariadne](https://github.com/xianxu/ariadne) | C B D | 16,324 | 43,706 | 0.0 | 86% | 66% | – | 102 KB | 0 (+0) |
| [Richards-LLC/cassy](https://github.com/Richards-LLC/cassy) | C E C | 15,826 | 25,817 | 9.9 | 47% | 32% | 98% | 2,284 KB | 0 (+0) |
| [preloop/preloop](https://github.com/preloop/preloop) | C F B | 15,373 | 28,487 | 18.3 | 18% | 17% | 99% | 605 KB | 105 (-2) |
| [ticoteam/tico](https://github.com/ticoteam/tico) | C F B | 14,922 | 35,223 | 68.8 | 35% | 38% | 100% | 398 KB | 1 (+0) |
| [intellibitz/susi](https://github.com/intellibitz/susi) | C E C | 14,808 | 62,016 | 30.6 | 45% | 12% | 62% | 65 KB | 3 (+0) |
| [atomantic/PortOS](https://github.com/atomantic/PortOS) | C F B | 14,700 | 24,978 | 130 | 13% | 11% | 95% | 147 KB | 79 (+0) |
| [vtmocanu/uzi](https://github.com/vtmocanu/uzi) | C F B | 14,521 | 22,700 | 16.8 | 30% | 26% | 98% | 2,219 KB | 159 (+0) |
| [dimipaun/fugaro](https://github.com/dimipaun/fugaro) | C E A | 14,461 | 19,954 | 90.7 | 41% | 40% | 90% | 430 KB | 0 (+0) |
| [coleam00/Archon](https://github.com/coleam00/Archon) | C D A | 14,207 | 28,747 | 33.0 | 66% | 9% | 97% | 46 KB | 24,107 (+5) |
| [Kangentic/kangentic](https://github.com/Kangentic/kangentic) | C F B | 14,135 | 28,223 | 11.8 | 14% | 25% | 97% | 606 KB | 166 (+1) |
| [fmogensen/ASF](https://github.com/fmogensen/ASF) | C E C | 13,417 | 35,815 | 55.1 | 44% | 17% | 98% | 325 KB | 3 (+0) |
| [yotamleo/Himmel](https://github.com/yotamleo/Himmel) | C C C | 13,125 | 20,524 | 68.5 | 72% | 67% | 100% | 4,357 KB | 15 (+0) |
| [yeetsoft/hatch](https://github.com/yeetsoft/hatch) | C F B | 12,952 | 29,685 | 25.1 | 43% | 0% | 95% | 439 KB | 1 (+0) |
| [thewoolleyman/livespec-orchestrator-beads-fabro](https://github.com/thewoolleyman/livespec-orchestrator-beads-fabro) | C B A | 12,909 | 217,522 | 61.1 | 90% | 42% | 100% | 158 KB | 0 (+0) |
| [shubhodeep1/coding-workflows](https://github.com/shubhodeep1/coding-workflows) | C D B | 12,693 | 16,476 | 44.5 | 61% | 30% | 100% | 1,623 KB | 2 (+0) |
| [joemooney/aida](https://github.com/joemooney/aida) | C B B | 12,673 | 13,980 | 34.6 | 88% | 12% | 92% | 699 KB | 8 (+0) |
| [developmentconexus-ops/conexus](https://github.com/developmentconexus-ops/conexus) | C E B | 11,943 | 83,536 | 19.1 | 42% | 8% | 84% | 41 KB | 0 (+0) |
| [8007342/tillandsias](https://github.com/8007342/tillandsias) | C D E | 11,928 | 17,786 | 38.8 | 70% | 50% | 76% | 1,889 KB | 6 (+0) |
| [volkb79-2/vbpub](https://github.com/volkb79-2/vbpub) | C F D | 11,904 | 14,779 | 0.0 | 60% | 0% | – | 1,263 KB | 0 (+0) |
| [rrnewton/agent-utils](https://github.com/rrnewton/agent-utils) | C F D | 11,792 | 30,221 | 0.1 | 45% | 4% | 0% | 5,032 KB | 3 (+0) |
| [gustavomhss/hugr-orchestra](https://github.com/gustavomhss/hugr-orchestra) | C F B | 11,628 | 186,868 | 12.0 | 10% | 18% | 93% | 190 KB | 0 (+0) |
| [subgentic/coral](https://github.com/subgentic/coral) | C C B | 11,396 | 13,825 | 0.0 | 72% | 58% | 88% | 268 KB | 137 (+0) |
| [FairladyZ625/harness-anything](https://github.com/FairladyZ625/harness-anything) | C B C | 11,334 | 25,779 | 18.1 | 80% | 52% | 100% | 103 KB | 233 (+1) |
| [devbasex/ai-plugins](https://github.com/devbasex/ai-plugins) | C C B | 10,924 | 36,448 | 44.2 | 73% | 6% | 100% | 617 KB | 1 (+0) |
| [JosiahAllard/Agentic-Project_Manager-Kit](https://github.com/JosiahAllard/Agentic-Project_Manager-Kit) | C B D | 10,464 | 18,086 | 0.0 | 84% | 11% | – | 443 KB | 0 |
| [jacobhausler/hermes-workflows](https://github.com/jacobhausler/hermes-workflows) | C F C | 10,380 | 13,368 | 11.4 | 78% | 16% | 100% | 1,166 KB | 11 (+0) |
| [integry/propr](https://github.com/integry/propr) | C C B | 10,218 | 13,312 | 12.4 | 79% | 36% | 100% | 4,314 KB | 53 (+0) |
| [manaty/ameesh](https://github.com/manaty/ameesh) | C C B | 10,193 | 15,728 | 22.6 | 79% | 35% | 99% | 1,164 KB | 0 (+0) |
| [favcrm/cadence](https://github.com/favcrm/cadence) | C E C | 10,105 | 17,240 | 28.8 | 41% | 15% | 99% | 665 KB | 1 (+0) |
| [mobasak/fabrik](https://github.com/mobasak/fabrik) | D F C | 9,648 | 40,290 | 0.0 | 40% | 25% | 100% | 550 KB | 1 (+0) |
| [megamen32/agent-herder](https://github.com/megamen32/agent-herder) | D E C | 9,585 | 14,513 | 7.9 | 59% | 20% | 68% | 6,837 KB | 1 (+0) |
| [crewship-ai/crewship](https://github.com/crewship-ai/crewship) | D F B | 9,395 | 16,776 | 9.1 | 0% | 0% | 97% | 168 KB | 6 (+0) |
| [platform-q-ai/quecto](https://github.com/platform-q-ai/quecto) | D D C | 9,286 | 14,960 | 9.0 | 68% | 5% | 100% | 49 KB | 3 (+0) |
| [mrinaldi2/gravity](https://github.com/mrinaldi2/gravity) | D E D | 9,059 | 11,177 | 0.3 | 68% | 0% | 30% | 17 KB | 0 (+0) |
| [apiad/aegis](https://github.com/apiad/aegis) | D C B | 9,043 | 10,188 | 10.6 | 78% | 4% | 72% | 343 KB | 22 (+0) |
| [beadhive/beadhive](https://github.com/beadhive/beadhive) | D F C | 8,980 | 39,102 | 0.0 | 29% | 36% | 58% | 257 KB | 33 (+0) |
| [SimulatorLife/AutoDev](https://github.com/SimulatorLife/AutoDev) | D F D | 8,156 | 15,946 | 0.5 | 16% | 8% | 0% | 1,086 KB | 1 (+0) |
| [taneliang/farcooler](https://github.com/taneliang/farcooler) | D E C | 7,826 | 13,831 | 0.0 | 47% | 40% | 86% | 590 KB | 1 (+0) |
| [Dicklesworthstone/ntm](https://github.com/Dicklesworthstone/ntm) | D F D | 7,643 | 9,920 | 0.0 | 26% | 0% | 33% | 1,692 KB | 474 (+0) |
| [sleep2agi/agent-network](https://github.com/sleep2agi/agent-network) | D F B | 7,592 | 8,283 | 19.2 | 5% | 18% | 92% | 1,024 KB | 129 (+0) |
| [arul28/ADE](https://github.com/arul28/ADE) | D F C | 7,543 | 11,184 | 17.2 | 32% | 14% | 99% | 8,727 KB | 147 (+0) |
| [kamilkreiser/Wednesday](https://github.com/kamilkreiser/Wednesday) | D F F | 7,441 | 105,626 | 0.0 | 14% | 12% | – | 8,190 KB | 0 (+0) |
| [zajca/pohunek](https://github.com/zajca/pohunek) | D E B | 7,409 | 10,476 | 9.2 | 73% | 20% | 84% | 1,241 KB | 11 (+0) |
| [CartagoGit/DelendAI](https://github.com/CartagoGit/DelendAI) | D C A | 6,986 | 12,743 | 61.0 | 74% | 0% | 100% | 59 KB | 1 (+0) |
| [tdduydev/xdev-hive](https://github.com/tdduydev/xdev-hive) | D F B | 6,903 | 84,844 | 21.0 | 1% | 0% | 84% | 213 KB | 0 (+0) |
| [ldecorps/swarmforgevc](https://github.com/ldecorps/swarmforgevc) | D D C | 6,353 | 18,397 | 0.0 | 70% | 13% | 100% | 226 KB | 1 (+0) |
| [qiangli/yoke](https://github.com/qiangli/yoke) | D F D | 6,327 | 13,212 | 0.0 | 39% | 25% | 0% | 613 KB | 1 (+0) |
| [craigoley/remudero](https://github.com/craigoley/remudero) | D D C | 6,315 | 13,672 | 105 | 68% | 58% | 100% | 5,251 KB | 0 (+0) |
| [agent-sh/tower-crane](https://github.com/agent-sh/tower-crane) | D B B | 6,309 | 8,397 | 16.1 | 83% | 22% | 100% | 151 KB | 0 (+0) |
| [verkyyi/claude-fleet](https://github.com/verkyyi/claude-fleet) | D F C | 6,064 | 9,384 | 9.3 | 53% | 0% | 100% | 646 KB | 2 (+0) |
| [VargaFoundation/choregos](https://github.com/VargaFoundation/choregos) | D F B | 5,901 | 24,640 | 27.6 | 33% | 0% | 76% | 270 KB | 0 (+0) |
| [mixpeek/amux](https://github.com/mixpeek/amux) | D D C | 5,790 | 6,922 | 1.4 | 69% | 43% | 66% | 4,950 KB | 590 (+0) |
| [hurttlocker/o8](https://github.com/hurttlocker/o8) | D F C | 5,606 | 7,216 | 21.0 | 40% | 24% | 59% | 388 KB | 20 (+0) |
| [vantt/forgent](https://github.com/vantt/forgent) | D E D | 5,599 | 24,118 | 0.0 | 51% | 27% | 24% | 268 KB | 0 (+0) |
| [passioncode-ai/fabric](https://github.com/passioncode-ai/fabric) | D E C | 5,497 | 15,594 | 0.5 | 46% | 6% | 93% | 5,711 KB | 1 (+0) |
| [hcipengm/cogneva](https://github.com/hcipengm/cogneva) | D F D | 5,389 | 10,928 | 0.0 | 32% | 0% | 18% | 1,681 KB | 37 (+0) |
| [Consiliency/agent-harness](https://github.com/Consiliency/agent-harness) | D E B | 5,296 | 6,680 | 18.5 | 71% | 31% | 99% | 1,450 KB | 1 (+0) |
| [diy-agent/diy](https://github.com/diy-agent/diy) | D F C | 5,257 | 8,441 | 12.6 | 9% | 19% | 100% | 379 KB | 0 (+0) |
| [SocialGouv/iterion](https://github.com/SocialGouv/iterion) | D F C | 5,009 | 27,289 | 14.5 | 0% | 6% | 87% | 697 KB | 20 (+0) |
| [MeloMar-IT/spaghetti-code-foundry](https://github.com/MeloMar-IT/spaghetti-code-foundry) | D F C | 5,007 | 8,464 | 4.6 | 28% | 4% | 54% | 412 KB | 0 (+0) |
| [schiste/Aethyme](https://github.com/schiste/Aethyme) | E F C | 4,934 | 7,903 | 21.0 | 28% | 27% | 93% | 1,099 KB | 0 (+0) |
| [Latand/delegatus](https://github.com/Latand/delegatus) | E D B | 4,781 | 32,371 | 18.3 | 64% | 28% | 99% | 1,272 KB | 46 (+2) |
| [fullsend-ai/fullsend](https://github.com/fullsend-ai/fullsend) | E F B | 4,735 | 7,890 | 9.9 | 18% | 0% | 86% | 437 KB | 196 (+0) |
| [stranske/Orchestrator](https://github.com/stranske/Orchestrator) | E F B | 4,692 | 5,419 | 9.4 | 35% | 0% | 100% | 443 KB | 0 (+0) |
| [HiromiShikata/npm-cli-github-issue-tower-defence-management](https://github.com/HiromiShikata/npm-cli-github-issue-tower-defence-management) | E F A | 4,633 | 6,334 | 8.8 | 34% | 39% | 100% | 194 KB | 0 (+0) |
| [dreadnought-foundry/bureau-pipeline](https://github.com/dreadnought-foundry/bureau-pipeline) | E F B | 4,627 | 13,929 | 7.8 | 45% | 0% | 99% | 1,136 KB | 0 (+0) |
| [genaforvena/mishe-tauftauf](https://github.com/genaforvena/mishe-tauftauf) | E B C | 4,620 | 5,085 | 0.0 | 90% | 19% | 67% | 408 KB | 6 (+0) |
| [cryptob1/graphyard](https://github.com/cryptob1/graphyard) | E E C | 4,464 | 7,743 | 0.0 | 57% | 38% | 73% | 138 KB | 1 (+0) |
| [Jason-Vaughan/TangleClaw](https://github.com/Jason-Vaughan/TangleClaw) | E F B | 4,463 | 12,389 | 9.3 | 19% | 0% | 78% | 897 KB | 15 (+0) |
| [Johnprempeh2/gs-agentic-manager](https://github.com/Johnprempeh2/gs-agentic-manager) | E D B | 4,444 | 70,907 | 10.1 | 68% | 16% | 92% | 1,454 KB | 0 (+0) |
| [nedschorus/nedschorus](https://github.com/nedschorus/nedschorus) | E C D | 4,431 | 8,082 | 66.4 | 82% | 20% | – | 294 KB | 3 (+0) |
| [Sfaiug/agentkit](https://github.com/Sfaiug/agentkit) | E E D | 4,337 | 5,497 | 56.2 | 72% | 0% | – | 578 KB | 3 (+0) |
| [taskqorg/taskq](https://github.com/taskqorg/taskq) | E C C | 4,306 | 50,938 | 31.0 | 75% | 0% | 95% | 538 KB | 0 (+0) |
| [benmarte/talos](https://github.com/benmarte/talos) | E F B | 4,167 | 5,821 | 7.1 | 61% | 14% | 98% | 728 KB | 4 (+0) |
| [MoonLadderStudios/MoonMind](https://github.com/MoonLadderStudios/MoonMind) | E F C | 4,002 | 4,543 | 7.7 | 33% | 0% | 62% | 1,272 KB | 13 (+0) |
| [dmlguq456/hearting](https://github.com/dmlguq456/hearting) | E F C | 3,989 | 5,259 | 23.0 | 4% | 0% | 100% | 552 KB | 10 (+0) |
| [code-yeongyu/oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent) | E E B | 3,757 | 12,224 | 53.2 | 40% | 0% | 79% | 1,500 KB | 71,499 (+16) |
| [daintreehq/daintree](https://github.com/daintreehq/daintree) | E F A | 3,515 | 10,307 | 27.5 | 32% | 0% | 96% | 430 KB | 92 (+1) |
| [l4ci/rota](https://github.com/l4ci/rota) | E F B | 3,466 | 5,296 | 28.5 | 74% | 0% | 98% | 65 KB | 4 (+0) |
| [curie-eng/curie](https://github.com/curie-eng/curie) | E F B | 3,451 | 16,528 | 13.0 | 54% | 3% | 99% | 905 KB | 54 (+0) |
| [perfectuser21/cecelia](https://github.com/perfectuser21/cecelia) | E F B | 3,443 | 4,247 | 11.0 | 15% | 0% | 90% | 151 KB | 0 (+0) |
| [5throck/ai-workspace-standards](https://github.com/5throck/ai-workspace-standards) | E F B | 3,277 | 17,279 | 17.1 | 21% | 0% | 100% | 649 KB | 28 (+0) |
| [jordansmall/spindrift](https://github.com/jordansmall/spindrift) | E F B | 3,074 | 6,782 | 19.8 | 17% | 6% | 78% | 101 KB | 5 (+0) |
| [repairman29/chump](https://github.com/repairman29/chump) | E E E | 2,938 | 46,185 | 7.3 | 58% | 0% | 94% | 662 KB | 0 (+0) |
| [platypeeps/sd-ai-command-pack](https://github.com/platypeeps/sd-ai-command-pack) | E E C | 2,935 | 3,350 | 14.1 | 59% | 41% | 100% | 252 KB | 1 (+0) |
| [asklokesh/loki-mode](https://github.com/asklokesh/loki-mode) | E F C | 2,885 | 18,974 | 1.9 | 63% | 0% | 98% | 282 KB | 1,136 (+2) |
| [scbrown/shantytown](https://github.com/scbrown/shantytown) | E F B | 2,866 | 3,948 | 8.9 | 72% | 0% | 100% | 716 KB | 0 (+0) |
| [ShiroDoromoto/amenbo](https://github.com/ShiroDoromoto/amenbo) | E F C | 2,821 | 4,099 | 10.1 | 46% | 23% | 97% | 1,018 KB | 3 (+0) |
| [JKershaw/LinearViewer](https://github.com/JKershaw/LinearViewer) | E F B | 2,710 | 12,311 | 9.6 | 26% | 0% | 100% | 1,182 KB | 2 (+0) |
| [BlueTeam-OU/agent-fabric](https://github.com/BlueTeam-OU/agent-fabric) | E F C | 2,631 | 6,477 | 9.9 | 42% | 53% | 97% | 198 KB | 1 (+0) |
| [knacklabs/symphony-forge](https://github.com/knacklabs/symphony-forge) | E F C | 2,609 | 7,048 | 16.6 | 34% | 53% | 55% | 540 KB | 12 (+0) |
| [griffinwork40/agent-afk](https://github.com/griffinwork40/agent-afk) | E F A | 2,607 | 3,633 | 18.1 | 0% | 54% | 97% | 67 KB | 68 (+0) |
| [swarmgraph/yoyodyne](https://github.com/swarmgraph/yoyodyne) | E F B | 2,576 | 14,321 | 86.8 | 36% | 0% | 100% | 687 KB | 1 (+0) |
| [paul-gross/blizzard](https://github.com/paul-gross/blizzard) | E F A | 2,570 | 38,557 | 12.6 | 59% | 0% | 85% | 156 KB | 7 (+0) |
| [gbvraju/agk](https://github.com/gbvraju/agk) | E F A | 2,555 | 3,684 | 19.1 | 66% | 0% | 100% | 292 KB | 1 (+0) |
| [G-Eskayo/marvin](https://github.com/G-Eskayo/marvin) | E F B | 2,429 | 2,874 | 5.7 | 46% | 0% | 99% | 123 KB | 3 (+0) |
| [Amit-Roy/agent-console](https://github.com/Amit-Roy/agent-console) | E F B | 2,357 | 11,336 | 9.1 | 66% | 0% | 86% | 680 KB | 1 (+0) |
| [zeyxx/CYNIC](https://github.com/zeyxx/CYNIC) | E E C | 2,271 | 3,736 | 1.3 | 41% | 0% | 76% | 83 KB | 1 (+0) |
| [rxm7706/local-recipes](https://github.com/rxm7706/local-recipes) | E E A | 2,245 | 39,935 | 5.6 | 57% | 0% | 98% | 451 KB | 0 (+0) |
| [ztrange/veri](https://github.com/ztrange/veri) | E E B | 2,238 | 11,172 | 28.5 | 72% | 14% | 98% | 50 KB | 0 (+0) |
| [thoerwink8/fleet-dao](https://github.com/thoerwink8/fleet-dao) | E F B | 2,234 | 5,433 | 12.0 | 38% | 0% | 71% | 169 KB | 2 (+0) |
| [kuhlman-labs/fishhawk](https://github.com/kuhlman-labs/fishhawk) | E F B | 2,225 | 7,870 | 9.6 | 0% | 0% | 99% | 801 KB | 9 (+0) |
| [noahdgrant/nightshift](https://github.com/noahdgrant/nightshift) | E F C | 2,211 | 4,543 | 3.4 | 7% | 0% | 99% | 69 KB | 1 (+0) |
| [teststuffstash/homelab](https://github.com/teststuffstash/homelab) | E F C | 2,036 | 3,618 | 23.5 | 32% | 10% | 95% | 610 KB | 0 (+0) |
| [laceyenterprises/adversarial-review](https://github.com/laceyenterprises/adversarial-review) | E F B | 1,946 | 4,479 | 16.3 | 32% | 0% | 93% | 449 KB | 1 (+0) |
| [andromarces/agent-loops](https://github.com/andromarces/agent-loops) | E F D | 1,920 | 4,523 | 6.6 | 53% | 0% | – | 85 KB | 3 (+0) |
| [Simon-McIntosh/reckon](https://github.com/Simon-McIntosh/reckon) | E E D | 1,842 | 14,359 | 0.0 | 75% | 0% | 0% | 3,286 KB | 0 (+0) |
| [thefrederiksen/devthrottle](https://github.com/thefrederiksen/devthrottle) | E F D | 1,789 | 33,186 | 23.4 | 56% | 6% | 50% | 3,082 KB | 110 (+0) |
| [xiechimon/pacman](https://github.com/xiechimon/pacman) | E F A | 1,762 | 7,082 | 24.2 | 27% | 0% | 93% | 121 KB | 3 (+0) |
| [TrebuchetDynamics/autowork](https://github.com/TrebuchetDynamics/autowork) | E F D | 1,741 | 10,006 | 0.0 | 17% | 7% | 0% | 535 KB | 1 (+0) |
| [Gharib89/skills](https://github.com/Gharib89/skills) | E F B | 1,712 | 3,319 | 6.4 | 50% | 0% | 100% | 45 KB | 0 (+0) |
| [pmark/arcadia](https://github.com/pmark/arcadia) | E F B | 1,705 | 5,531 | 16.1 | 24% | 8% | 99% | 330 KB | 1 (+0) |
| [charlieanna/autocode](https://github.com/charlieanna/autocode) | E F C | 1,651 | 2,279 | 27.4 | 23% | 0% | 90% | 158 KB | 1 (+0) |
| [lukemcqueen/hermes-cortex](https://github.com/lukemcqueen/hermes-cortex) | E F D | 1,649 | 4,309 | 0.0 | 47% | 15% | 0% | 474 KB | 4 (+0) |
| [stranske/Workflows](https://github.com/stranske/Workflows) | E E C | 1,576 | 3,206 | 33.6 | 48% | 17% | 100% | 394 KB | 1 (+0) |
| [Round-Block/bisellium](https://github.com/Round-Block/bisellium) | E F A | 1,497 | 17,055 | 21.5 | 29% | 0% | 99% | 363 KB | 0 (+0) |
| [handline-dev/handline](https://github.com/handline-dev/handline) | E F A | 1,434 | 11,329 | 28.2 | 48% | 5% | 99% | 46 KB | 0 (+0) |
| [tkadauke/syrus](https://github.com/tkadauke/syrus) | E F C | 1,344 | 13,257 | 7.9 | 14% | 7% | 69% | 272 KB | 12 (+0) |
| [pom11/hscc](https://github.com/pom11/hscc) | E F B | 1,289 | 4,189 | 19.6 | 62% | 0% | 100% | 343 KB | 8 (+0) |
| [henningfutrell/hopper](https://github.com/henningfutrell/hopper) | E F D | 1,201 | 3,314 | 10.5 | 0% | 0% | 28% | 143 KB | 1 (+0) |
| [nikhilsoman/synlynk](https://github.com/nikhilsoman/synlynk) | E F B | 1,121 | 3,230 | 11.5 | 13% | 0% | 95% | 290 KB | 1 (+0) |
| [0xb1ob/picp](https://github.com/0xb1ob/picp) | E F B | 1,111 | 1,539 | 3.9 | 19% | 0% | 94% | 95 KB | 0 (+0) |
| [cLazyZombie/aaa](https://github.com/cLazyZombie/aaa) | E F C | 1,093 | 2,029 | 0.0 | 39% | 17% | 88% | 143 KB | 0 (+0) |
| [Userfrom1995/RandomLabs](https://github.com/Userfrom1995/RandomLabs) | E F C | 1,083 | 2,152 | 1.0 | 14% | 0% | 90% | 3,845 KB | 1 (+0) |
| [rjmurillo/ai-agents](https://github.com/rjmurillo/ai-agents) | E F B | 1,009 | 12,293 | 17.1 | 65% | 0% | 96% | 1,129 KB | 51 (+0) |
| [ijun17/centralu](https://github.com/ijun17/centralu) | F F C | 974 | 11,968 | 9.1 | 11% | 0% | 99% | 628 KB | 1 (+0) |
| [orbi-build/orbi](https://github.com/orbi-build/orbi) | F F B | 911 | 2,000 | 7.0 | 24% | 0% | 100% | 104 KB | 270 (+0) |
| [medici-finance/assay](https://github.com/medici-finance/assay) | F F B | 900 | 2,774 | 29.1 | 8% | 0% | 86% | 238 KB | 7 (+0) |
| [yukimemi/magi](https://github.com/yukimemi/magi) | F F C | 849 | 2,286 | 9.1 | 29% | 0% | 97% | 1,113 KB | 2 (+0) |
| [leshchenko1979/opencrabs-dev-factory](https://github.com/leshchenko1979/opencrabs-dev-factory) | F F D | 741 | 2,225 | 0.8 | 10% | 0% | – | 181 KB | 0 (+0) |
| [Agrim-Intelligence/sigma](https://github.com/Agrim-Intelligence/sigma) | F F B | 715 | 6,879 | 5.4 | 25% | 0% | 95% | 750 KB | 2 (+0) |
| [akiojin/gwt](https://github.com/akiojin/gwt) | F F B | 710 | 7,323 | 33.6 | 66% | 0% | 100% | 2,625 KB | 5 (+0) |
| [takecchi/alteroid](https://github.com/takecchi/alteroid) | F F A | 704 | 1,188 | 5.5 | 0% | 0% | 97% | 350 KB | 1 (+0) |
| [alexwaumann/code-foundry](https://github.com/alexwaumann/code-foundry) | F F A | 647 | 12,499 | 11.4 | 12% | 0% | 88% | 344 KB | 0 (+0) |
| [JacobStephens2/thirdshift](https://github.com/JacobStephens2/thirdshift) | F F B | 629 | 1,378 | 6.2 | 0% | 25% | 95% | 649 KB | 5 (+0) |
| [kinoko34077/devflow](https://github.com/kinoko34077/devflow) | F F C | 617 | 1,439 | 6.9 | 41% | 0% | 100% | 125 KB | 0 (+0) |
| [rjwalters/loom](https://github.com/rjwalters/loom) | F F C | 593 | 1,815 | 23.7 | 48% | 0% | 99% | 705 KB | 13 (+0) |
| [G-ACE-inc/server-core](https://github.com/G-ACE-inc/server-core) | F F C | 549 | 12,589 | 2.9 | 32% | 0% | 97% | 52 KB | 0 (+0) |
| [gilcambe/nexia](https://github.com/gilcambe/nexia) | F F C | 512 | 1,634 | 13.6 | 0% | 0% | 80% | 512 KB | 0 (+0) |
| [vilmire/adhdev](https://github.com/vilmire/adhdev) | F F C | 499 | 5,637 | 0.0 | 17% | 0% | 61% | 158 KB | 128 (+0) |
| [newsdayads/tigeriq-ai-lab](https://github.com/newsdayads/tigeriq-ai-lab) | F F C | 497 | 1,128 | 7.7 | 17% | 0% | 99% | 578 KB | 2 (+0) |
| [manuel-alvarez-alvarez/ariadne](https://github.com/manuel-alvarez-alvarez/ariadne) | F F B | 456 | 5,377 | 12.9 | 20% | 0% | 82% | 350 KB | 3 (+0) |
| [maba-pag/owlbear](https://github.com/maba-pag/owlbear) | F F B | 391 | 2,171 | 8.1 | 30% | 11% | 100% | 261 KB | 3 (+0) |
| [R4yHarris/github-agent-roster](https://github.com/R4yHarris/github-agent-roster) | F F D | 369 | 473 | 1.1 | 0% | 0% | – | 713 KB | 1 (+0) |
| [ShiftLead/shiftlead](https://github.com/ShiftLead/shiftlead) | F F B | 358 | 9,710 | 0.0 | 73% | 0% | 97% | 747 KB | 0 (+0) |
| [popcre/ai-devops](https://github.com/popcre/ai-devops) | F F B | 290 | 1,697 | 16.8 | 44% | 23% | 100% | 126 KB | 0 (+0) |
| [Flip-Engineering/baton](https://github.com/Flip-Engineering/baton) | F F C | 254 | 2,467 | 3.0 | 42% | 0% | 97% | 351 KB | 1 (+0) |
| [chetwerikoff/orchestrator-pack](https://github.com/chetwerikoff/orchestrator-pack) | F F B | 254 | 860 | 2.4 | 0% | 0% | 100% | 731 KB | 1 (+0) |
| [serious-alchemy/arbiter](https://github.com/serious-alchemy/arbiter) | F F B | 244 | 895 | 9.4 | 0% | 0% | 90% | 459 KB | 0 (+0) |
| [KelpCoin/DreamLedger](https://github.com/KelpCoin/DreamLedger) | F F E | 238 | 1,363 | 3.8 | 11% | 0% | 21% | 115 KB | 0 (+0) |
| [picoduck/wollipog](https://github.com/picoduck/wollipog) | F F B | 234 | 1,252 | 12.2 | 43% | 0% | 99% | 1,962 KB | 3 (+0) |
| [AnEntrypoint/gm](https://github.com/AnEntrypoint/gm) | F F E | 223 | 268 | 0.0 | 62% | 0% | 88% | 200 KB | 1 (+0) |
| [a3ka/dev-harness](https://github.com/a3ka/dev-harness) | F E E | 219 | 18,263 | 17.0 | 53% | 23% | 55% | 192 KB | 0 (+0) |
| [argszero/emrg](https://github.com/argszero/emrg) | F F B | 187 | 853 | 8.6 | 0% | 30% | 99% | 505 KB | 16 (+0) |
| [quadseven/loom](https://github.com/quadseven/loom) | F F C | 174 | 701 | 15.0 | 41% | 0% | 100% | 1,066 KB | 0 (+0) |
| [ellmos-ai/bach](https://github.com/ellmos-ai/bach) | F F B | 164 | 1,859 | 6.3 | 47% | 0% | 99% | 6,579 KB | 9 (+0) |
| [smithersai/smithers](https://github.com/smithersai/smithers) | F F C | 163 | 2,534 | 0.1 | 0% | 0% | 57% | 5,368 KB | 469 (+0) |
| [kurone-kito/idd-skill](https://github.com/kurone-kito/idd-skill) | F F E | 151 | 2,290 | 7.0 | 0% | 0% | 96% | 645 KB | 12 (+0) |
| [AndrewDryga/coop](https://github.com/AndrewDryga/coop) | F F C | 143 | 2,822 | 0.1 | 0% | 0% | 73% | 531 KB | 100 (+0) |
| [dmz006/datawatch](https://github.com/dmz006/datawatch) | F F B | 104 | 1,105 | 0.0 | 0% | 0% | 100% | 4,286 KB | 7 (+0) |
| [ptr727/ProjectTemplate](https://github.com/ptr727/ProjectTemplate) | F F B | 84 | 432 | 11.4 | 0% | 0% | 98% | 125 KB | 1 (+0) |
| [Claudfather/Claudlobby](https://github.com/Claudfather/Claudlobby) | F F B | 66 | 956 | 9.1 | 31% | 0% | 95% | 377 KB | 0 (+0) |
| [jonathanbranam/bridle](https://github.com/jonathanbranam/bridle) | F F C | 64 | 249 | 0.0 | 0% | 0% | 96% | 269 KB | 0 (+0) |
| [Cheekyfellastef/stephan-os](https://github.com/Cheekyfellastef/stephan-os) | F F B | 36 | 472 | 5.5 | 29% | 0% | 94% | 641 KB | 0 (+0) |
| [drmoisan/drm-copilot](https://github.com/drmoisan/drm-copilot) | F F C | 22 | 16,416 | 2.6 | 11% | 0% | 99% | 24 KB | 0 (+0) |
| [Minntooos/Compounding-Loop](https://github.com/Minntooos/Compounding-Loop) | F F B | 17 | 3,424 | 0.0 | 54% | 0% | 96% | 70 KB | 0 (+0) |
| [automagik-dev/genie](https://github.com/automagik-dev/genie) | F F A | 15 | 2,553 | 2.4 | 18% | 0% | 88% | 151 KB | 351 (+0) |
| [itkadr-git/myrmidon](https://github.com/itkadr-git/myrmidon) | F F B | 0 | 298 | 51.0 | 0% | 0% | 96% | 1,570 KB | 0 (+0) |
| [goat-si/goat](https://github.com/goat-si/goat) | F C D | – | – | 50.1 | 75% | 67% | – | 3,196 KB | 211 (+3) |
| [songsid/AgEnD](https://github.com/songsid/AgEnD) | F F B | – | – | 43.9 | 0% | 0% | 100% | 1,452 KB | 9 (+0) |
| [razzant/ouroboros](https://github.com/razzant/ouroboros) | F F B | 0 | 7,114 | 36.5 | 64% | 0% | 97% | 587 KB | 1,792 (+2) |
| [purlis/purlis](https://github.com/purlis/purlis) | F C B | – | – | 33.3 | 85% | 50% | 100% | 1,062 KB | 12 (+0) |
| [upyoke/yoke](https://github.com/upyoke/yoke) | F F B | 0 | 2,345 | 28.6 | 42% | 0% | 100% | 605 KB | 0 (+0) |
| [Apeloff1/Skeleton](https://github.com/Apeloff1/Skeleton) | F F D | – | – | 21.3 | – | – | 25% | 3,975 KB | 1 (+0) |
| [fpresta0607/code-goblins](https://github.com/fpresta0607/code-goblins) | F F B | 0 | 3,331 | 20.8 | 0% | 0% | 100% | 145 KB | 1 (+0) |
| [coreplanelabs/switchboard](https://github.com/coreplanelabs/switchboard) | F F B | – | – | 20.6 | – | – | 99% | 884 KB | 5 (+0) |
| [nateprich-projects/command-center](https://github.com/nateprich-projects/command-center) | F F B | – | – | 18.2 | 14% | 0% | 99% | 1,120 KB | 0 (+0) |
| [Zennay/zCloud](https://github.com/Zennay/zCloud) | F F D | 0 | 0 | 16.2 | 10% | 0% | 12% | 279 KB | 0 (+0) |
| [HJewkes/titan-platform](https://github.com/HJewkes/titan-platform) | F F A | 0 | 188 | 16.1 | 0% | 0% | 100% | 29 KB | 0 (+0) |
| [gastownhall/gascity](https://github.com/gastownhall/gascity) | F C B | – | – | 14.4 | 71% | 33% | 79% | 2,327 KB | 1,656 (+6) |
| [Simple-With-Us/BotFleet](https://github.com/Simple-With-Us/BotFleet) | F F B | – | – | 11.8 | 79% | 0% | 94% | 1,086 KB | 4 (+0) |
| [euron8/ai-dlc](https://github.com/euron8/ai-dlc) | F F E | 0 | 1,385 | 10.3 | 0% | 0% | 100% | 967 KB | 0 (+0) |
| [martinambrus/haive](https://github.com/martinambrus/haive) | F F A | 0 | 66 | 10.1 | 0% | 0% | 93% | 289 KB | 5 (+0) |
| [kasofsk/chuggy](https://github.com/kasofsk/chuggy) | F F D | 0 | 1,532 | 9.6 | 0% | 0% | – | 124 KB | 2 (+0) |
| [obselate/tokate](https://github.com/obselate/tokate) | F F D | – | – | 9.1 | – | – | 98% | 43 KB | 1 (+0) |
| [bogdan-alexandrescu/SwarmCloud](https://github.com/bogdan-alexandrescu/SwarmCloud) | F F B | 0 | 7,716 | 8.6 | 32% | 0% | 73% | 2,702 KB | 0 (+0) |
| [ArcavenAE/marvel](https://github.com/ArcavenAE/marvel) | F F B | 0 | 1,849 | 8.5 | 0% | 0% | 97% | 172 KB | 1 (+0) |
| [kryptobaseddev/cleo](https://github.com/kryptobaseddev/cleo) | F F A | 0 | 3,248 | 7.1 | 15% | 0% | 94% | 324 KB | 160 (+0) |
| [yogata/agent-dev-flow](https://github.com/yogata/agent-dev-flow) | F F C | 0 | 2,003 | 7.1 | 53% | 0% | 100% | 114 KB | 0 (+0) |
| [AISquare-Studio/aisquare-cli](https://github.com/AISquare-Studio/aisquare-cli) | F F B | – | – | 6.7 | – | – | 89% | 682 KB | 6 (+0) |
| [buildd-ai/buildd](https://github.com/buildd-ai/buildd) | F F B | 0 | 32 | 6.6 | 0% | 0% | 100% | 643 KB | 2 (+0) |
| [Yeachan-Heo/oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode) | F F B | – | – | 6.2 | – | – | 76% | 5,627 KB | 41,344 (+11) |
| [wecreates/Money-factory](https://github.com/wecreates/Money-factory) | F F B | – | – | 5.7 | – | – | 75% | 66 KB | 0 (+0) |
| [a11ign/agent-org](https://github.com/a11ign/agent-org) | F F D | 0 | 24,535 | 5.6 | 18% | 0% | 49% | 249 KB | 0 (+0) |
| [GCamposGit/DarkFactory](https://github.com/GCamposGit/DarkFactory) | F F B | 0 | 2,388 | 5.6 | 0% | 0% | 91% | 1,116 KB | 0 (+0) |
| [david-engelmann/maidan](https://github.com/david-engelmann/maidan) | F F A | 0 | 275 | 5.4 | 0% | 0% | 96% | 262 KB | 11 (+0) |
| [itsOmidKarami/kraft](https://github.com/itsOmidKarami/kraft) | F F B | 0 | 4,256 | 5.4 | 27% | 0% | 92% | 207 KB | 16 (+0) |
| [timerloggedout-spec/termux-monorepo](https://github.com/timerloggedout-spec/termux-monorepo) | F F C | 0 | 300,599 | 5.4 | 0% | 0% | 86% | 378 KB | 3 (+0) |
| [on-par/software-factory](https://github.com/on-par/software-factory) | F F A | 0 | 385 | 5.3 | 0% | 0% | 100% | 161 KB | 7 (+0) |
| [djimit/djimitflo](https://github.com/djimit/djimitflo) | F F A | 0 | 0 | 4.8 | – | – | 100% | 386 KB | 2 (+0) |
| [Egoushka/chargehand](https://github.com/Egoushka/chargehand) | F F A | 0 | 1,368 | 4.7 | 35% | 0% | 97% | 81 KB | 1 (+0) |
| [CodySwannGT/lisa](https://github.com/CodySwannGT/lisa) | F F B | 0 | 11 | 4.6 | 0% | 0% | 99% | 339 KB | 6 (+0) |
| [Sharper-Flow/concord](https://github.com/Sharper-Flow/concord) | F F A | 0 | 1,382 | 4.5 | 0% | 0% | 98% | 222 KB | 2 (+0) |
| [syntropic137/syntropic137](https://github.com/syntropic137/syntropic137) | F F A | 0 | 1,394 | 4.1 | 0% | 0% | 99% | 236 KB | 6 (+0) |
| [giantswarm/beekeeper](https://github.com/giantswarm/beekeeper) | F F B | 0 | 64 | 3.9 | 0% | 0% | 100% | 22 KB | 0 (+0) |
| [ToanMobile/agent-workbench](https://github.com/ToanMobile/agent-workbench) | F F C | – | – | 3.9 | – | – | 88% | 688 KB | 2 (+0) |
| [PASAKON/Agents-Core](https://github.com/PASAKON/Agents-Core) | F F D | – | – | 3.7 | 0% | 0% | 0% | 206 KB | 0 (+0) |
| [stabem/GraphHelm](https://github.com/stabem/GraphHelm) | F F D | – | – | 3.4 | – | – | – | 454 KB | 1 (+0) |
| [tale-project/tale](https://github.com/tale-project/tale) | F F B | – | – | 3.4 | – | – | 94% | 2,641 KB | 52 (+0) |
| [rick-dev-creator/avala](https://github.com/rick-dev-creator/avala) | F F B | 0 | 692 | 3.1 | 0% | 0% | 83% | 1,423 KB | 1 (+0) |
| [raiki61/works-factory](https://github.com/raiki61/works-factory) | F F C | – | – | 3.0 | – | – | 100% | 180 KB | 1 (+0) |
| [sourabhJainR/AUREN](https://github.com/sourabhJainR/AUREN) | F F B | 0 | 1 | 2.9 | 0% | 0% | 100% | 360 KB | 1 (+0) |
| [mickeyyaya/evolve-loop](https://github.com/mickeyyaya/evolve-loop) | F F B | – | – | 2.8 | 29% | 10% | 78% | 86 KB | 8 (+0) |
| [wwind123/coding-review-agent-loop](https://github.com/wwind123/coding-review-agent-loop) | F F B | 0 | 817 | 2.8 | 0% | 0% | 100% | 563 KB | 13 (+0) |
| [cristiangirlea/harness](https://github.com/cristiangirlea/harness) | F F B | 0 | 680 | 2.7 | 0% | 0% | 98% | 56 KB | 5 (+1) |
| [sidorenkoalex/artel](https://github.com/sidorenkoalex/artel) | F F B | 0 | 1,818 | 2.7 | 55% | 0% | 98% | 394 KB | 0 (+0) |
| [mssoka/gru-command](https://github.com/mssoka/gru-command) | F F B | 0 | 1,515 | 2.6 | 0% | 0% | 88% | 801 KB | 0 (+0) |
| [melvenac/Self-Improving-Agent](https://github.com/melvenac/Self-Improving-Agent) | F F B | 0 | 320 | 2.5 | 0% | 0% | 98% | 127 KB | 0 (+0) |
| [sinsan-develop/Anvil](https://github.com/sinsan-develop/Anvil) | F F D | – | – | 2.5 | – | – | – | 204 KB | 0 (+0) |
| [uw-syfi/vibesys](https://github.com/uw-syfi/vibesys) | F F B | 0 | 198 | 2.5 | 0% | 0% | 76% | 242 KB | 150 (+0) |
| [ElectricJack/agent-queue](https://github.com/ElectricJack/agent-queue) | F F B | – | – | 2.4 | – | – | 79% | 416 KB | 9 (+0) |
| [minhtri2710/munsu](https://github.com/minhtri2710/munsu) | F F D | 0 | 236 | 2.4 | 0% | 0% | 0% | 55 KB | 1 (+0) |
| [beyond10x/conductor](https://github.com/beyond10x/conductor) | F F B | – | – | 2.3 | – | – | 100% | 1,536 KB | 0 (+0) |
| [saymyname-app/agent-factory](https://github.com/saymyname-app/agent-factory) | F F C | – | – | 2.2 | – | – | 98% | 485 KB | 0 (+0) |
| [aphrollo/aphrollo-tools](https://github.com/aphrollo/aphrollo-tools) | F F A | – | – | 1.9 | – | – | 98% | 149 KB | 0 (+0) |
| [brandonapol/saddle](https://github.com/brandonapol/saddle) | F F B | 0 | 228 | 1.9 | 0% | 0% | 98% | 23 KB | 3 (+0) |
| [vamseeachanta/workspace-hub](https://github.com/vamseeachanta/workspace-hub) | F F C | 0 | 1,322 | 1.9 | 0% | 0% | 53% | 7,014 KB | 21 (+0) |
| [AutoDevJapan/cc-pc-tools-rs](https://github.com/AutoDevJapan/cc-pc-tools-rs) | F F A | – | – | 1.8 | – | – | 98% | 370 KB | 0 (+0) |
| [racecraft-lab/racecraft-plugins-public](https://github.com/racecraft-lab/racecraft-plugins-public) | F F A | 0 | 13 | 1.6 | 0% | 0% | 100% | 298 KB | 5 (+0) |
| [feigi/fleet-plugin](https://github.com/feigi/fleet-plugin) | F F C | 0 | 1,460 | 1.5 | 15% | 0% | 98% | 215 KB | 1 (+0) |
| [handarbeit/fabrik](https://github.com/handarbeit/fabrik) | F F D | 0 | 655 | 1.5 | 0% | 0% | 0% | 288 KB | 25 (+0) |
| [marioatcloudvane/litefactory](https://github.com/marioatcloudvane/litefactory) | F F D | 0 | 0 | 1.4 | 0% | 0% | 34% | 146 KB | 17 (+0) |
| [Gulliby-development/baked](https://github.com/Gulliby-development/baked) | F F B | – | – | 1.3 | – | – | 99% | 981 KB | 2 (+0) |
| [masseater/msa](https://github.com/masseater/msa) | F F D | 0 | 0 | 1.3 | – | – | 48% | 26 KB | 0 (+0) |
| [creedants/pstack-t3](https://github.com/creedants/pstack-t3) | F F C | 0 | 597 | 1.2 | 0% | 0% | 99% | 57 KB | 22 (+0) |
| [Derek-X-Wang/wefty](https://github.com/Derek-X-Wang/wefty) | F F A | – | – | 1.2 | – | – | 100% | 269 KB | 0 (+0) |
| [HJewkes/agent-chat](https://github.com/HJewkes/agent-chat) | F F C | 0 | 0 | 1.2 | 0% | 0% | 99% | 271 KB | 0 (+0) |
| [keanji-x/neige-calm](https://github.com/keanji-x/neige-calm) | F F B | – | – | 1.2 | – | – | 79% | 312 KB | 1 (+0) |
| [kodmial/continuum](https://github.com/kodmial/continuum) | F F C | 0 | 0 | 1.0 | – | – | 85% | 687 KB | 0 (+0) |
| [OpenAgentsInc/openagents](https://github.com/OpenAgentsInc/openagents) | F F D | – | – | 1.0 | 34% | 15% | 0% | 784 KB | 477 (+0) |
| [phanlemanh/acceptance-gate-kit](https://github.com/phanlemanh/acceptance-gate-kit) | F F C | – | – | 1.0 | – | – | 94% | 697 KB | 0 (+0) |
| [nexus-substrate/nexus-agents](https://github.com/nexus-substrate/nexus-agents) | F F A | 0 | 1,463 | 0.8 | 29% | 0% | 100% | 127 KB | 26 (+0) |
| [jianghailong-xy/orbit](https://github.com/jianghailong-xy/orbit) | F D C | – | – | 0.6 | 60% | 64% | 68% | 1,059 KB | 20 (+0) |
| [rafalpodles/board-planner](https://github.com/rafalpodles/board-planner) | F F C | 0 | 1,131 | 0.6 | 0% | 0% | 95% | 105 KB | 4 (+0) |
| [akmaier/agent-m](https://github.com/akmaier/agent-m) | F F C | – | – | 0.5 | – | – | 100% | 190 KB | 2 (+0) |
| [bwsalmon/silo](https://github.com/bwsalmon/silo) | F F A | 0 | 0 | 0.5 | 0% | 0% | 100% | 28 KB | 0 (+0) |
| [fontanierh/atelier](https://github.com/fontanierh/atelier) | F F D | – | – | 0.5 | – | – | 100% | 154 KB | 4 (+0) |
| [James3014/Nexus-new](https://github.com/James3014/Nexus-new) | F F B | – | – | 0.5 | – | – | 100% | 1,060 KB | 0 (+0) |
| [myungjoo/HIL-Claw](https://github.com/myungjoo/HIL-Claw) | F F B | 0 | 564 | 0.5 | 0% | 0% | 100% | 101 KB | 0 (+0) |
| [cbusillo/codex-skills](https://github.com/cbusillo/codex-skills) | F F C | 0 | 17 | 0.4 | 0% | 0% | 100% | 598 KB | 5 (+0) |
| [floor/teamcli](https://github.com/floor/teamcli) | F F B | 0 | 13 | 0.4 | 0% | 0% | 76% | 485 KB | 2 (+0) |
| [rafarc21/fleetflare](https://github.com/rafarc21/fleetflare) | F F B | 0 | 0 | 0.3 | 0% | 0% | 91% | 504 KB | 0 (+0) |
| [ottojung/viche](https://github.com/ottojung/viche) | F F D | 0 | 9,347 | 0.2 | 0% | 0% | 27% | 66 KB | 0 (+0) |
| [alfianisnan26/claudepilot](https://github.com/alfianisnan26/claudepilot) | F F C | – | – | 0.1 | – | – | 100% | 472 KB | 0 (+0) |
| [bajoicheg/g-cdc](https://github.com/bajoicheg/g-cdc) | F F D | – | – | 0.1 | – | – | 20% | 154 KB | 0 (+0) |
| [dronrider/devkit](https://github.com/dronrider/devkit) | F F D | 0 | 20,741 | 0.1 | 0% | 0% | 0% | 1,319 KB | 0 (+0) |
| [ShipfoxHQ/shipfox](https://github.com/ShipfoxHQ/shipfox) | F F B | – | – | 0.1 | – | – | 89% | 489 KB | 92 (+0) |
| [turbokast/mythhelm](https://github.com/turbokast/mythhelm) | F F B | – | – | 0.1 | – | – | 98% | 54 KB | 0 (+0) |
| [AnEntrypoint/rs-plugkit](https://github.com/AnEntrypoint/rs-plugkit) | F F E | – | – | 0.0 | – | – | 99% | 509 KB | 0 (+0) |
| [AviGopal/substrate](https://github.com/AviGopal/substrate) | F F C | 0 | 34 | 0.0 | 0% | 0% | 85% | 342 KB | 0 (+0) |
| [byronxlg/unattended](https://github.com/byronxlg/unattended) | F F B | – | – | 0.0 | – | – | 91% | 43 KB | 0 (+0) |
| [DraconDev/pi-goal-list-loop-audit](https://github.com/DraconDev/pi-goal-list-loop-audit) | F F C | 0 | 227 | 0.0 | 0% | 0% | 55% | 554 KB | 31 (+0) |
| [ekayaprod/jules-agent-roster](https://github.com/ekayaprod/jules-agent-roster) | F F B | – | – | 0.0 | – | – | 95% | 66 KB | 4 (+0) |
| [fabrig-ai/temper](https://github.com/fabrig-ai/temper) | F F D | 0 | 25,282 | 0.0 | 62% | 0% | – | 209 KB | 0 (+0) |
| [gvergnaud/bise](https://github.com/gvergnaud/bise) | F F C | 0 | 64 | 0.0 | 0% | 0% | 77% | 1,175 KB | 56 (+0) |
| [HarnessDesk/HarnessDesk](https://github.com/HarnessDesk/HarnessDesk) | F F B | – | – | 0.0 | – | – | 88% | 790 KB | 5 (+0) |
| [hisamekms/dagq](https://github.com/hisamekms/dagq) | F F D | – | – | 0.0 | – | – | 4% | 474 KB | 0 (+0) |
| [janoist1/projectman](https://github.com/janoist1/projectman) | F F D | – | – | 0.0 | – | – | – | 320 KB | 0 (+0) |
| [leshchenko1979/agent-factories](https://github.com/leshchenko1979/agent-factories) | F F D | 0 | 4 | 0.0 | 0% | 0% | – | 1,044 KB | 1 (+0) |
| [MoRen9527/TriMetaverse](https://github.com/MoRen9527/TriMetaverse) | F F D | 0 | 10,570 | 0.0 | 0% | 0% | 0% | 254 KB | 0 (+0) |
| [pullboard-dev/pullboard](https://github.com/pullboard-dev/pullboard) | F F D | – | – | 0.0 | – | – | 28% | 308 KB | 863 (+3) |
| [renatobardi/oute-agent](https://github.com/renatobardi/oute-agent) | F F D | 0 | 0 | 0.0 | – | – | – | 56 KB | 0 (+0) |
| [sase-org/sase](https://github.com/sase-org/sase) | F F C | – | – | 0.0 | 46% | 0% | 50% | 88 KB | 6 (+0) |
| [shep-pm/shep-kelpie](https://github.com/shep-pm/shep-kelpie) | F F C | – | – | 0.0 | – | – | 100% | 42 KB | 0 (+0) |
| [shine2lay/temper-ai](https://github.com/shine2lay/temper-ai) | F F A | – | – | 0.0 | – | – | 92% | 254 KB | 0 (+0) |
| [shuhei-suzuki/rururunx](https://github.com/shuhei-suzuki/rururunx) | F F C | 0 | 0 | 0.0 | 0% | 0% | 70% | 290 KB | 0 (+0) |
| [tamago2022/tamago-shinchoku](https://github.com/tamago2022/tamago-shinchoku) | F C E | – | – | 0.0 | 79% | 95% | 94% | 51,042 KB | 0 (+0) |
| [tampajohn/chug](https://github.com/tampajohn/chug) | F E D | 0 | 2 | 0.0 | 94% | 0% | – | 202 KB | 5 (+0) |
| [Tolkoton/claude-cli-config](https://github.com/Tolkoton/claude-cli-config) | F F D | 0 | 2,785 | 0.0 | 0% | 0% | – | 116 KB | 0 (+0) |
| [UndefinedDatabase/remedy](https://github.com/UndefinedDatabase/remedy) | F F C | – | – | 0.0 | – | – | 90% | 319 KB | 1 (+0) |
| [unxed/lunobot](https://github.com/unxed/lunobot) | F F C | 0 | 108 | 0.0 | 73% | 0% | 99% | 156 KB | 2 (+0) |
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
