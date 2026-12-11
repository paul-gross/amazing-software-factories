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
_321 repos, last measured 2026-12-11. Sorted by code lines on the median day. The [site](https://paul-gross.github.io/amazing-software-factories/) has the same data and sorts by anything._

### Assembly lines (321)

| Repository | Output · Autonomy · Discipline | Code lines/day | All lines/day | PRs/day | Night utilization | Day utilization | Main CI green | Largest file | Stars (week) |
|---|:-:|--:|--:|--:|--:|--:|--:|--:|--:|
| [GoogleCloudPlatform/scion](https://github.com/GoogleCloudPlatform/scion) | A B B | 79,955 | 107,622 | 76.1 | 89% | 48% | 97% | 5,986 KB | 2,177 (+3) |
| [sjawhar/legion](https://github.com/sjawhar/legion) | A C A | 71,140 | 100,410 | 24.2 | 78% | 60% | 92% | 225 KB | 8 (+0) |
| [jeong-sik/masc](https://github.com/jeong-sik/masc) | A E B | 62,089 | 85,489 | 189 | 54% | 24% | 94% | 2,294 KB | 5 (+0) |
| [loopx-project/loopx](https://github.com/loopx-project/loopx) | A E C | 54,503 | 104,999 | 63.2 | 53% | 54% | 62% | 2,374 KB | 6,838 (+7) |
| [deeeed/farmslot](https://github.com/deeeed/farmslot) | A F C | 52,177 | 65,027 | 30.6 | 47% | 31% | 60% | 3,196 KB | 6 (+0) |
| [cdknorow/coral](https://github.com/cdknorow/coral) | A D B | 45,551 | 51,954 | 0.2 | 60% | 21% | 97% | 140 KB | 81 (+14) |
| [sbluemin/fleet-harness](https://github.com/sbluemin/fleet-harness) | A F C | 45,023 | 63,255 | 18.8 | 16% | 11% | 100% | 776 KB | 18 (+0) |
| [bobmatnyc/trusty-tools](https://github.com/bobmatnyc/trusty-tools) | A B C | 40,048 | 55,914 | 36.5 | 81% | 18% | 98% | 637 KB | 24 (+0) |
| [compoundingtech/smalltalk](https://github.com/compoundingtech/smalltalk) | B C C | 39,145 | 134,200 | 66.1 | 78% | 50% | 61% | 1,742 KB | 4 (+0) |
| [hornjason/pai-harness](https://github.com/hornjason/pai-harness) | B F B | 30,140 | 39,726 | 28.2 | 39% | 5% | 97% | 597 KB | 0 (+0) |
| [sainteye/clawdline](https://github.com/sainteye/clawdline) | B F C | 30,118 | 57,341 | 0.0 | 23% | 36% | 56% | 20,387 KB | 2 (+0) |
| [ifdotpy/codex-studio](https://github.com/ifdotpy/codex-studio) | B D D | 27,437 | 116,913 | 14.7 | 69% | 49% | 6% | 246 KB | 4 (+0) |
| [vtmocanu/uzi](https://github.com/vtmocanu/uzi) | B F B | 27,156 | 37,444 | 18.1 | 28% | 25% | 97% | 2,216 KB | 158 (+0) |
| [atomantic/PortOS](https://github.com/atomantic/PortOS) | B F B | 26,988 | 33,506 | 132 | 17% | 7% | 99% | 141 KB | 79 (+0) |
| [bllshttng/fno](https://github.com/bllshttng/fno) | B D C | 26,047 | 37,585 | 41.7 | 66% | 38% | 96% | 546 KB | 2 (+0) |
| [Synapsium-Labs/ccrc-pwa](https://github.com/Synapsium-Labs/ccrc-pwa) | B C B | 25,909 | 44,353 | 37.2 | 79% | 60% | 96% | 904 KB | 6 (+0) |
| [ticoteam/tico](https://github.com/ticoteam/tico) | B E B | 25,402 | 43,640 | 75.8 | 45% | 41% | 100% | 395 KB | 1 (+0) |
| [michal-ciechan/Antiphon](https://github.com/michal-ciechan/Antiphon) | B D C | 24,022 | 120,893 | 0.1 | 66% | 35% | 52% | 625 KB | 1 (+0) |
| [OmniNode-ai/omnimarket](https://github.com/OmniNode-ai/omnimarket) | B C B | 23,154 | 36,849 | 59.1 | 79% | 0% | 91% | 544 KB | 2 (+0) |
| [bllshttng/footnote](https://github.com/bllshttng/footnote) | B C B | 22,596 | 27,897 | 44.1 | 77% | 40% | 97% | 552 KB | 2 (+0) |
| [hivecommons/hive](https://github.com/hivecommons/hive) | B E B | 22,355 | 50,183 | 103 | 40% | 56% | 100% | 7,081 KB | 101 (+0) |
| [natepiano/claude_commands](https://github.com/natepiano/claude_commands) | B E D | 21,905 | 49,365 | 0.0 | 48% | 60% | – | 575 KB | 2 (+0) |
| [alexec/Agents](https://github.com/alexec/Agents) | B E D | 21,849 | 36,813 | 64.4 | 50% | 54% | 81% | 20,146 KB | 1 (+0) |
| [itismyfield/AgentDesk](https://github.com/itismyfield/AgentDesk) | B B C | 21,523 | 41,080 | 14.8 | 80% | 23% | 93% | 278 KB | 11 (+0) |
| [leodearden/dark-factory](https://github.com/leodearden/dark-factory) | B C D | 20,832 | 26,427 | 0.0 | 77% | 38% | – | 1,039 KB | 2 (+0) |
| [preloop/preloop](https://github.com/preloop/preloop) | B F B | 20,459 | 31,575 | 17.1 | 28% | 40% | 99% | 598 KB | 108 (+11) |
| [Volpestyle/clankie](https://github.com/Volpestyle/clankie) | B E C | 20,322 | 73,258 | 19.2 | 57% | 9% | 69% | 318 KB | 1 (+0) |
| [yotamleo-org/Himmel](https://github.com/yotamleo-org/Himmel) | B E C | 20,124 | 25,750 | 0.0 | 66% | 18% | 100% | 369 KB | 15 (+0) |
| [Small-Tale/hotsheet2](https://github.com/Small-Tale/hotsheet2) | C B D | 19,933 | 23,286 | 0.0 | 83% | 49% | 12% | 504 KB | 0 (+0) |
| [constellation-works/orbit](https://github.com/constellation-works/orbit) | C F A | 19,329 | 29,080 | 162 | 55% | 0% | 98% | 330 KB | 24 (+0) |
| [TheCrimsonKing92/mcg-agent-orchestrator](https://github.com/TheCrimsonKing92/mcg-agent-orchestrator) | C B D | 18,738 | 19,738 | 0.0 | 84% | 37% | – | 203 KB | 0 (+0) |
| [jikig-ai/soleur](https://github.com/jikig-ai/soleur) | C F C | 18,680 | 37,550 | 11.2 | 58% | 20% | 98% | 534 KB | 22 (+1) |
| [rimio-ai/rimz](https://github.com/rimio-ai/rimz) | C E C | 17,919 | 30,705 | 20.5 | 76% | 15% | 100% | 470 KB | 39 (+0) |
| [digitaldrywood/detent](https://github.com/digitaldrywood/detent) | C E D | 17,187 | 25,343 | 0.1 | 45% | 39% | 25% | 257 KB | 20 (+0) |
| [xianxu/ariadne](https://github.com/xianxu/ariadne) | C B D | 16,324 | 43,706 | 0.0 | 86% | 66% | – | 102 KB | 0 (+0) |
| [Richards-LLC/cassy](https://github.com/Richards-LLC/cassy) | C F C | 15,194 | 19,890 | 9.6 | 37% | 7% | 93% | 2,284 KB | 0 (+0) |
| [razzant/ouroboros](https://github.com/razzant/ouroboros) | C F B | 14,867 | 15,843 | 39.1 | 82% | 0% | 97% | 587 KB | 1,789 (+4) |
| [intellibitz/susi](https://github.com/intellibitz/susi) | C E C | 14,808 | 62,016 | 30.6 | 45% | 12% | 62% | 65 KB | 3 (+0) |
| [gustavomhss/hugr-orchestra](https://github.com/gustavomhss/hugr-orchestra) | C F B | 14,780 | 251,246 | 19.4 | 18% | 34% | 91% | 187 KB | 0 (+0) |
| [BlackBeltTechnology/pi-agent-dashboard](https://github.com/BlackBeltTechnology/pi-agent-dashboard) | C E C | 14,056 | 42,321 | 3.8 | 51% | 20% | 57% | 3,327 KB | 366 (+1) |
| [fmogensen/ASF](https://github.com/fmogensen/ASF) | C E C | 13,417 | 35,815 | 55.1 | 44% | 17% | 98% | 325 KB | 3 (+0) |
| [coleam00/Archon](https://github.com/coleam00/Archon) | C E B | 13,308 | 27,745 | 29.6 | 66% | 12% | 78% | 46 KB | 24,093 (+2) |
| [yotamleo/Himmel](https://github.com/yotamleo/Himmel) | C C C | 13,125 | 20,524 | 68.5 | 72% | 67% | 100% | 4,357 KB | 15 (+0) |
| [yeetsoft/hatch](https://github.com/yeetsoft/hatch) | C F B | 13,010 | 36,594 | 30.5 | 45% | 3% | 97% | 437 KB | 1 (+0) |
| [thewoolleyman/livespec-orchestrator-beads-fabro](https://github.com/thewoolleyman/livespec-orchestrator-beads-fabro) | C B A | 12,909 | 217,522 | 61.1 | 90% | 42% | 100% | 158 KB | 0 (+0) |
| [shubhodeep1/coding-workflows](https://github.com/shubhodeep1/coding-workflows) | C D B | 12,693 | 16,476 | 44.5 | 61% | 30% | 100% | 1,623 KB | 2 (+0) |
| [Kangentic/kangentic](https://github.com/Kangentic/kangentic) | C F B | 12,318 | 22,718 | 11.1 | 19% | 38% | 98% | 604 KB | 164 (+1) |
| [developmentconexus-ops/conexus](https://github.com/developmentconexus-ops/conexus) | C E B | 11,943 | 83,536 | 19.1 | 42% | 8% | 84% | 41 KB | 0 (+0) |
| [mindattic/MindAttic.Orchestrator](https://github.com/mindattic/MindAttic.Orchestrator) | C F C | 11,611 | 23,171 | 0.0 | 53% | 35% | 100% | 349 KB | 0 (+0) |
| [subgentic/coral](https://github.com/subgentic/coral) | C C B | 11,396 | 13,825 | 0.0 | 72% | 58% | 88% | 268 KB | 137 (+0) |
| [FairladyZ625/harness-anything](https://github.com/FairladyZ625/harness-anything) | C B C | 11,363 | 28,351 | 18.8 | 86% | 42% | 100% | 103 KB | 233 (+0) |
| [Jason-Vaughan/TangleClaw](https://github.com/Jason-Vaughan/TangleClaw) | C F B | 11,191 | 14,710 | 9.5 | 42% | 0% | 76% | 854 KB | 15 (+0) |
| [Eden-Sun/agents-manager](https://github.com/Eden-Sun/agents-manager) | C D B | 11,131 | 35,801 | 0.0 | 68% | 14% | 86% | 401 KB | 2 (+0) |
| [ThomasMichon/copilot-extensions](https://github.com/ThomasMichon/copilot-extensions) | C C D | 11,023 | 552,832 | 119 | 77% | 28% | 56% | 317 KB | 4 (+0) |
| [SimulatorLife/AutoDev](https://github.com/SimulatorLife/AutoDev) | C F D | 10,818 | 68,911 | 0.6 | 14% | 8% | 2% | 281 KB | 1 (+0) |
| [devbasex/ai-plugins](https://github.com/devbasex/ai-plugins) | C C B | 10,733 | 37,173 | 44.2 | 82% | 5% | 100% | 617 KB | 1 (+0) |
| [JosiahAllard/Agentic-Project_Manager-Kit](https://github.com/JosiahAllard/Agentic-Project_Manager-Kit) | C B D | 10,464 | 18,086 | 0.0 | 84% | 11% | – | 443 KB | 0 |
| [kuhlman-labs/fishhawk](https://github.com/kuhlman-labs/fishhawk) | C F B | 10,235 | 18,390 | 10.7 | 27% | 10% | 98% | 801 KB | 9 (+0) |
| [manaty/ameesh](https://github.com/manaty/ameesh) | C D B | 10,228 | 15,741 | 24.8 | 67% | 44% | 99% | 1,142 KB | 0 (+0) |
| [dimipaun/fugaro](https://github.com/dimipaun/fugaro) | C E A | 10,129 | 19,251 | 94.8 | 42% | 45% | 90% | 430 KB | 0 (+0) |
| [rrnewton/agent-utils](https://github.com/rrnewton/agent-utils) | D F D | 9,946 | 16,515 | 0.1 | 48% | 5% | 0% | 4,823 KB | 3 (+0) |
| [mobasak/fabrik](https://github.com/mobasak/fabrik) | D F C | 9,648 | 40,290 | 0.0 | 40% | 25% | 100% | 550 KB | 1 (+0) |
| [crewship-ai/crewship](https://github.com/crewship-ai/crewship) | D F B | 9,395 | 18,325 | 8.8 | 0% | 0% | 98% | 167 KB | 6 (+1) |
| [platform-q-ai/quecto](https://github.com/platform-q-ai/quecto) | D D C | 9,286 | 14,960 | 9.0 | 68% | 5% | 100% | 49 KB | 3 (+0) |
| [favcrm/cadence](https://github.com/favcrm/cadence) | D E C | 9,192 | 9,776 | 26.7 | 47% | 16% | 100% | 654 KB | 1 (+0) |
| [mrinaldi2/gravity](https://github.com/mrinaldi2/gravity) | D E D | 9,059 | 11,177 | 0.3 | 68% | 0% | 30% | 17 KB | 0 (+0) |
| [apiad/aegis](https://github.com/apiad/aegis) | D C B | 9,043 | 10,188 | 10.6 | 78% | 4% | 72% | 343 KB | 22 (+0) |
| [beadhive/beadhive](https://github.com/beadhive/beadhive) | D F C | 8,980 | 29,421 | 0.0 | 12% | 38% | 60% | 250 KB | 33 (+0) |
| [swarmgraph/yoyodyne](https://github.com/swarmgraph/yoyodyne) | D F B | 8,578 | 20,447 | 81.6 | 17% | 0% | 100% | 687 KB | 1 (+0) |
| [craigoley/remudero](https://github.com/craigoley/remudero) | D B C | 8,194 | 19,150 | 116 | 86% | 36% | 100% | 5,251 KB | 0 (+0) |
| [chnlich/charlie-bot](https://github.com/chnlich/charlie-bot) | D B B | 7,790 | 26,449 | 71.8 | 86% | 27% | 100% | 145 KB | 8 (+0) |
| [manuel-alvarez-alvarez/ariadne](https://github.com/manuel-alvarez-alvarez/ariadne) | D F B | 7,624 | 11,285 | 12.8 | 14% | 0% | 74% | 350 KB | 3 (+0) |
| [arul28/ADE](https://github.com/arul28/ADE) | D F C | 7,543 | 11,184 | 17.2 | 32% | 14% | 99% | 8,727 KB | 147 (+0) |
| [Simon-McIntosh/reckon](https://github.com/Simon-McIntosh/reckon) | D D D | 7,525 | 18,245 | 0.0 | 68% | 16% | 0% | 3,286 KB | 0 (+0) |
| [qiangli/yoke](https://github.com/qiangli/yoke) | D E D | 7,205 | 8,509 | 0.0 | 40% | 47% | 0% | 613 KB | 1 (+0) |
| [MeloMar-IT/spaghetti-code-foundry](https://github.com/MeloMar-IT/spaghetti-code-foundry) | D E C | 7,182 | 10,222 | 4.0 | 45% | 21% | 53% | 398 KB | 0 (+0) |
| [CartagoGit/DelendAI](https://github.com/CartagoGit/DelendAI) | D C A | 6,986 | 12,743 | 61.0 | 74% | 0% | 100% | 59 KB | 1 (+0) |
| [tdduydev/xdev-hive](https://github.com/tdduydev/xdev-hive) | D F B | 6,903 | 84,844 | 21.0 | 1% | 0% | 84% | 213 KB | 0 (+0) |
| [Dicklesworthstone/ntm](https://github.com/Dicklesworthstone/ntm) | D F D | 6,775 | 8,489 | 0.0 | 27% | 0% | 33% | 1,692 KB | 474 (+1) |
| [vantt/forgent](https://github.com/vantt/forgent) | D C D | 6,624 | 23,467 | 0.1 | 70% | 20% | 22% | 256 KB | 0 (+0) |
| [ldecorps/swarmforgevc](https://github.com/ldecorps/swarmforgevc) | D D C | 6,353 | 18,397 | 0.0 | 70% | 13% | 100% | 226 KB | 1 (+0) |
| [agent-sh/tower-crane](https://github.com/agent-sh/tower-crane) | D B B | 6,309 | 8,397 | 16.1 | 83% | 22% | 100% | 151 KB | 0 (+0) |
| [integry/propr](https://github.com/integry/propr) | D D B | 6,218 | 9,588 | 12.8 | 62% | 29% | 100% | 4,314 KB | 51 (-1) |
| [verkyyi/claude-fleet](https://github.com/verkyyi/claude-fleet) | D F C | 6,064 | 8,253 | 7.9 | 22% | 0% | 96% | 644 KB | 2 (+0) |
| [Consiliency/agent-harness](https://github.com/Consiliency/agent-harness) | D F B | 6,030 | 12,447 | 17.8 | 44% | 10% | 97% | 1,434 KB | 1 (+0) |
| [VargaFoundation/choregos](https://github.com/VargaFoundation/choregos) | D F B | 5,901 | 24,640 | 27.6 | 33% | 0% | 76% | 270 KB | 0 (+0) |
| [hurttlocker/o8](https://github.com/hurttlocker/o8) | D F C | 5,606 | 7,216 | 21.0 | 40% | 24% | 59% | 388 KB | 20 (+0) |
| [charlieanna/autocode](https://github.com/charlieanna/autocode) | D F C | 5,543 | 10,062 | 36.5 | 44% | 14% | 90% | 158 KB | 1 (+0) |
| [passioncode-ai/fabric](https://github.com/passioncode-ai/fabric) | D E C | 5,497 | 15,594 | 0.5 | 46% | 6% | 93% | 5,711 KB | 1 (+0) |
| [taneliang/farcooler](https://github.com/taneliang/farcooler) | D D C | 5,193 | 13,226 | 0.0 | 60% | 41% | 90% | 590 KB | 1 (+0) |
| [SocialGouv/iterion](https://github.com/SocialGouv/iterion) | D F C | 5,009 | 27,289 | 14.5 | 0% | 6% | 87% | 697 KB | 20 (+0) |
| [zajca/pohunek](https://github.com/zajca/pohunek) | E F B | 4,972 | 9,879 | 10.8 | 47% | 15% | 71% | 1,241 KB | 11 (+0) |
| [8007342/tillandsias](https://github.com/8007342/tillandsias) | E E E | 4,887 | 10,137 | 33.1 | 54% | 0% | 76% | 1,862 KB | 6 (+0) |
| [diy-agent/diy](https://github.com/diy-agent/diy) | E F C | 4,848 | 7,105 | 10.5 | 8% | 16% | 95% | 378 KB | 0 (+0) |
| [HiromiShikata/npm-cli-github-issue-tower-defence-management](https://github.com/HiromiShikata/npm-cli-github-issue-tower-defence-management) | E F A | 4,798 | 6,876 | 8.6 | 34% | 25% | 100% | 194 KB | 0 (+0) |
| [Latand/delegatus](https://github.com/Latand/delegatus) | E F B | 4,781 | 33,951 | 20.0 | 76% | 0% | 83% | 1,272 KB | 44 (+0) |
| [kamilkreiser/Wednesday](https://github.com/kamilkreiser/Wednesday) | E F F | 4,565 | 102,577 | 0.0 | 21% | 0% | – | 8,190 KB | 0 (+0) |
| [cryptob1/graphyard](https://github.com/cryptob1/graphyard) | E E C | 4,464 | 7,743 | 0.0 | 57% | 38% | 73% | 138 KB | 1 (+0) |
| [nedschorus/nedschorus](https://github.com/nedschorus/nedschorus) | E C D | 4,431 | 8,082 | 66.4 | 82% | 20% | – | 294 KB | 3 (+0) |
| [taskqorg/taskq](https://github.com/taskqorg/taskq) | E C C | 4,306 | 50,938 | 31.0 | 75% | 0% | 95% | 538 KB | 0 (+0) |
| [sleep2agi/agent-network](https://github.com/sleep2agi/agent-network) | E F B | 4,015 | 5,230 | 19.4 | 9% | 0% | 90% | 1,022 KB | 128 (+0) |
| [MoonLadderStudios/MoonMind](https://github.com/MoonLadderStudios/MoonMind) | E E C | 4,002 | 4,990 | 7.1 | 59% | 0% | 60% | 1,273 KB | 13 (+0) |
| [mixpeek/amux](https://github.com/mixpeek/amux) | E D C | 3,910 | 5,621 | 1.4 | 62% | 49% | 68% | 4,812 KB | 588 (-1) |
| [schiste/Aethyme](https://github.com/schiste/Aethyme) | E F C | 3,893 | 5,555 | 22.3 | 36% | 35% | 93% | 1,096 KB | 0 (+0) |
| [code-yeongyu/oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent) | E E B | 3,757 | 11,672 | 52.2 | 51% | 5% | 95% | 1,498 KB | 71,452 (+30) |
| [megamen32/agent-herder](https://github.com/megamen32/agent-herder) | E E D | 3,615 | 8,796 | 5.9 | 48% | 9% | 40% | 6,837 KB | 1 (+0) |
| [fullsend-ai/fullsend](https://github.com/fullsend-ai/fullsend) | E F B | 3,581 | 4,030 | 10.2 | 26% | 0% | 84% | 404 KB | 195 (+0) |
| [HarnessDesk/HarnessDesk](https://github.com/HarnessDesk/HarnessDesk) | E F B | 3,550 | 4,130 | 9.6 | 0% | 0% | 88% | 790 KB | 5 (+1) |
| [daintreehq/daintree](https://github.com/daintreehq/daintree) | E F A | 3,515 | 9,245 | 29.5 | 37% | 0% | 95% | 430 KB | 91 (+0) |
| [yukimemi/magi](https://github.com/yukimemi/magi) | E F C | 3,355 | 4,289 | 9.5 | 46% | 16% | 93% | 1,113 KB | 2 (+0) |
| [dmlguq456/hearting](https://github.com/dmlguq456/hearting) | E F C | 3,296 | 4,239 | 25.8 | 38% | 0% | 100% | 537 KB | 10 (+0) |
| [benmarte/talos](https://github.com/benmarte/talos) | E F B | 3,295 | 4,256 | 6.8 | 59% | 0% | 97% | 722 KB | 4 (+0) |
| [5throck/ai-workspace-standards](https://github.com/5throck/ai-workspace-standards) | E E C | 3,277 | 15,795 | 18.2 | 48% | 28% | 100% | 649 KB | 28 (+1) |
| [jordansmall/spindrift](https://github.com/jordansmall/spindrift) | E F B | 3,074 | 7,513 | 18.8 | 39% | 5% | 82% | 100 KB | 5 (+0) |
| [henningfutrell/hopper](https://github.com/henningfutrell/hopper) | E F D | 3,072 | 12,760 | 10.6 | 48% | 0% | 28% | 143 KB | 1 (+0) |
| [jacobhausler/hermes-workflows](https://github.com/jacobhausler/hermes-workflows) | E F C | 3,048 | 6,194 | 7.9 | 27% | 5% | 100% | 1,128 KB | 11 (+0) |
| [upyoke/yoke](https://github.com/upyoke/yoke) | E F B | 3,013 | 3,386 | 30.6 | 37% | 0% | 100% | 605 KB | 0 (+0) |
| [dreadnought-foundry/bureau-pipeline](https://github.com/dreadnought-foundry/bureau-pipeline) | E F B | 2,978 | 11,868 | 4.9 | 20% | 0% | 100% | 1,125 KB | 0 (+0) |
| [platypeeps/sd-ai-command-pack](https://github.com/platypeeps/sd-ai-command-pack) | E E C | 2,935 | 3,350 | 14.1 | 59% | 41% | 100% | 252 KB | 1 (+0) |
| [ztrange/veri](https://github.com/ztrange/veri) | E C B | 2,880 | 14,062 | 31.8 | 71% | 48% | 98% | 50 KB | 0 (+0) |
| [scbrown/shantytown](https://github.com/scbrown/shantytown) | E F B | 2,866 | 3,948 | 8.9 | 72% | 0% | 100% | 716 KB | 0 (+0) |
| [ShiroDoromoto/amenbo](https://github.com/ShiroDoromoto/amenbo) | E F C | 2,821 | 3,925 | 10.4 | 11% | 19% | 97% | 1,018 KB | 3 (+0) |
| [paul-gross/blizzard](https://github.com/paul-gross/blizzard) | E F A | 2,750 | 6,178 | 12.4 | 50% | 0% | 88% | 156 KB | 7 (+0) |
| [JKershaw/LinearViewer](https://github.com/JKershaw/LinearViewer) | E F B | 2,710 | 12,311 | 9.6 | 26% | 0% | 100% | 1,182 KB | 2 (+0) |
| [joemooney/aida](https://github.com/joemooney/aida) | E B B | 2,696 | 11,255 | 31.5 | 83% | 4% | 95% | 637 KB | 8 (+0) |
| [Sfaiug/agentkit](https://github.com/Sfaiug/agentkit) | E E D | 2,679 | 3,907 | 58.1 | 56% | 0% | – | 569 KB | 3 (+0) |
| [sidorenkoalex/artel](https://github.com/sidorenkoalex/artel) | E F B | 2,637 | 5,769 | 2.7 | 39% | 0% | 98% | 394 KB | 0 (+0) |
| [l4ci/rota](https://github.com/l4ci/rota) | E F B | 2,622 | 4,073 | 29.2 | 52% | 0% | 100% | 66 KB | 4 (+0) |
| [knacklabs/symphony-forge](https://github.com/knacklabs/symphony-forge) | E F C | 2,609 | 7,048 | 16.6 | 34% | 53% | 55% | 540 KB | 12 (+0) |
| [Johnprempeh2/gs-agentic-manager](https://github.com/Johnprempeh2/gs-agentic-manager) | E E B | 2,573 | 36,946 | 8.8 | 50% | 0% | 92% | 1,446 KB | 0 (+0) |
| [laceyenterprises/adversarial-review](https://github.com/laceyenterprises/adversarial-review) | E F B | 2,559 | 6,145 | 17.1 | 32% | 0% | 94% | 446 KB | 1 (+0) |
| [andromarces/agent-loops](https://github.com/andromarces/agent-loops) | E F D | 2,403 | 4,298 | 7.5 | 61% | 0% | – | 85 KB | 3 (+0) |
| [tkadauke/syrus](https://github.com/tkadauke/syrus) | E F C | 2,397 | 31,067 | 7.3 | 9% | 8% | 57% | 270 KB | 12 (+0) |
| [Amit-Roy/agent-console](https://github.com/Amit-Roy/agent-console) | E F B | 2,357 | 11,336 | 9.1 | 66% | 0% | 86% | 680 KB | 1 (+0) |
| [griffinwork40/agent-afk](https://github.com/griffinwork40/agent-afk) | E F B | 2,327 | 2,408 | 17.9 | 0% | 0% | 80% | 67 KB | 68 (+0) |
| [zeyxx/CYNIC](https://github.com/zeyxx/CYNIC) | E E C | 2,271 | 3,736 | 1.3 | 41% | 0% | 76% | 83 KB | 1 (+0) |
| [rxm7706/local-recipes](https://github.com/rxm7706/local-recipes) | E E A | 2,245 | 39,935 | 5.6 | 57% | 0% | 98% | 451 KB | 0 (+0) |
| [thoerwink8/fleet-dao](https://github.com/thoerwink8/fleet-dao) | E F B | 2,234 | 5,433 | 12.0 | 38% | 0% | 71% | 169 KB | 2 (+0) |
| [ellmos-ai/bach](https://github.com/ellmos-ai/bach) | E E B | 2,093 | 2,601 | 6.4 | 67% | 0% | 99% | 6,579 KB | 9 (+0) |
| [dmz006/datawatch](https://github.com/dmz006/datawatch) | E F B | 2,075 | 2,631 | 0.0 | 40% | 0% | 100% | 4,286 KB | 7 (+0) |
| [repairman29/chump](https://github.com/repairman29/chump) | E F E | 1,895 | 43,171 | 5.1 | 53% | 0% | 100% | 655 KB | 0 (+0) |
| [Gharib89/skills](https://github.com/Gharib89/skills) | E F B | 1,806 | 3,711 | 7.1 | 42% | 0% | 100% | 45 KB | 0 (+0) |
| [thefrederiksen/devthrottle](https://github.com/thefrederiksen/devthrottle) | E F D | 1,789 | 33,186 | 23.4 | 56% | 6% | 50% | 3,082 KB | 110 (+0) |
| [BlueTeam-OU/agent-fabric](https://github.com/BlueTeam-OU/agent-fabric) | E D C | 1,769 | 6,012 | 9.8 | 63% | 45% | 97% | 195 KB | 1 (+0) |
| [G-Eskayo/marvin](https://github.com/G-Eskayo/marvin) | E F B | 1,769 | 1,949 | 5.4 | 18% | 0% | 97% | 119 KB | 3 (+0) |
| [xiechimon/pacman](https://github.com/xiechimon/pacman) | E F A | 1,762 | 7,082 | 24.2 | 27% | 0% | 93% | 121 KB | 3 (+0) |
| [TrebuchetDynamics/autowork](https://github.com/TrebuchetDynamics/autowork) | E F D | 1,741 | 10,006 | 0.0 | 17% | 7% | 0% | 535 KB | 1 (+0) |
| [nikhilsoman/synlynk](https://github.com/nikhilsoman/synlynk) | E F B | 1,718 | 4,362 | 11.8 | 66% | 29% | 87% | 279 KB | 1 (+0) |
| [fpresta0607/code-goblins](https://github.com/fpresta0607/code-goblins) | E F B | 1,716 | 12,407 | 23.1 | 74% | 0% | 100% | 145 KB | 1 (+0) |
| [pmark/arcadia](https://github.com/pmark/arcadia) | E F B | 1,705 | 1,862 | 17.0 | 27% | 23% | 97% | 330 KB | 1 (+0) |
| [kinoko34077/devflow](https://github.com/kinoko34077/devflow) | E F C | 1,698 | 1,872 | 6.9 | 20% | 18% | 100% | 125 KB | 0 (+0) |
| [lukemcqueen/hermes-cortex](https://github.com/lukemcqueen/hermes-cortex) | E F D | 1,649 | 4,309 | 0.0 | 47% | 15% | 0% | 474 KB | 4 (+0) |
| [picoduck/wollipog](https://github.com/picoduck/wollipog) | E F B | 1,620 | 2,139 | 14.0 | 50% | 15% | 99% | 1,962 KB | 3 (+0) |
| [Round-Block/bisellium](https://github.com/Round-Block/bisellium) | E F A | 1,497 | 17,055 | 21.5 | 29% | 0% | 99% | 363 KB | 0 (+0) |
| [cLazyZombie/aaa](https://github.com/cLazyZombie/aaa) | E F C | 1,454 | 2,454 | 0.0 | 26% | 15% | 86% | 143 KB | 0 (+0) |
| [noahdgrant/nightshift](https://github.com/noahdgrant/nightshift) | E F C | 1,440 | 3,948 | 3.1 | 8% | 0% | 99% | 69 KB | 1 (+0) |
| [handline-dev/handline](https://github.com/handline-dev/handline) | E F A | 1,434 | 11,329 | 28.2 | 48% | 5% | 99% | 46 KB | 0 (+0) |
| [perfectuser21/cecelia](https://github.com/perfectuser21/cecelia) | E F B | 1,344 | 2,763 | 9.9 | 5% | 0% | 94% | 151 KB | 0 (+0) |
| [stranske/Workflows](https://github.com/stranske/Workflows) | E E C | 1,244 | 4,737 | 34.0 | 59% | 12% | 100% | 394 KB | 1 (+0) |
| [stranske/Orchestrator](https://github.com/stranske/Orchestrator) | E F B | 1,159 | 2,291 | 8.5 | 8% | 0% | 70% | 431 KB | 0 (+0) |
| [ShiftLead/shiftlead](https://github.com/ShiftLead/shiftlead) | E F B | 1,153 | 6,457 | 0.0 | 71% | 0% | 97% | 740 KB | 0 (+0) |
| [0xb1ob/picp](https://github.com/0xb1ob/picp) | E F B | 1,044 | 1,529 | 3.7 | 31% | 18% | 97% | 95 KB | 0 (+0) |
| [genaforvena/mishe-tauftauf](https://github.com/genaforvena/mishe-tauftauf) | E C A | 1,021 | 2,152 | 0.0 | 83% | 30% | 86% | 406 KB | 6 (+0) |
| [vilmire/adhdev](https://github.com/vilmire/adhdev) | E F C | 1,012 | 8,102 | 0.0 | 56% | 0% | 54% | 158 KB | 128 (+1) |
| [rjmurillo/ai-agents](https://github.com/rjmurillo/ai-agents) | F F B | 988 | 5,815 | 18.6 | 67% | 0% | 100% | 1,129 KB | 50 (+0) |
| [medici-finance/assay](https://github.com/medici-finance/assay) | F F B | 940 | 6,985 | 33.3 | 61% | 0% | 98% | 238 KB | 7 (+0) |
| [JacobStephens2/thirdshift](https://github.com/JacobStephens2/thirdshift) | F F B | 931 | 3,256 | 9.1 | 6% | 10% | 95% | 649 KB | 5 (+0) |
| [gbvraju/agk](https://github.com/gbvraju/agk) | F F A | 927 | 3,129 | 21.2 | 58% | 0% | 100% | 290 KB | 1 (+0) |
| [orbi-build/orbi](https://github.com/orbi-build/orbi) | F F B | 911 | 1,673 | 6.3 | 0% | 0% | 100% | 104 KB | 267 (+1) |
| [chetwerikoff/orchestrator-pack](https://github.com/chetwerikoff/orchestrator-pack) | F F B | 807 | 1,659 | 2.4 | 11% | 0% | 100% | 731 KB | 1 (+0) |
| [akiojin/gwt](https://github.com/akiojin/gwt) | F F B | 710 | 8,273 | 30.8 | 37% | 0% | 100% | 2,625 KB | 5 (+0) |
| [takecchi/alteroid](https://github.com/takecchi/alteroid) | F F A | 704 | 1,917 | 8.8 | 47% | 0% | 97% | 349 KB | 1 (+0) |
| [teststuffstash/homelab](https://github.com/teststuffstash/homelab) | F F C | 657 | 2,229 | 23.3 | 41% | 18% | 100% | 607 KB | 0 (+0) |
| [Cheekyfellastef/stephan-os](https://github.com/Cheekyfellastef/stephan-os) | F F B | 605 | 7,656 | 5.8 | 53% | 0% | 94% | 641 KB | 0 (+0) |
| [rjwalters/loom](https://github.com/rjwalters/loom) | F F C | 593 | 1,815 | 23.7 | 48% | 0% | 99% | 705 KB | 13 (+0) |
| [wwind123/coding-review-agent-loop](https://github.com/wwind123/coding-review-agent-loop) | F F B | 573 | 2,520 | 2.8 | 0% | 0% | 100% | 563 KB | 12 (+0) |
| [alexwaumann/code-foundry](https://github.com/alexwaumann/code-foundry) | F F B | 554 | 5,849 | 12.2 | 14% | 0% | 78% | 277 KB | 0 (+0) |
| [maba-pag/owlbear](https://github.com/maba-pag/owlbear) | F F B | 461 | 2,270 | 9.1 | 34% | 28% | 100% | 261 KB | 3 (+0) |
| [newsdayads/tigeriq-ai-lab](https://github.com/newsdayads/tigeriq-ai-lab) | F F C | 453 | 973 | 7.9 | 25% | 0% | 99% | 578 KB | 2 (+0) |
| [quadseven/loom](https://github.com/quadseven/loom) | F F C | 363 | 918 | 15.6 | 50% | 0% | 100% | 1,066 KB | 0 (+0) |
| [popcre/ai-devops](https://github.com/popcre/ai-devops) | F F B | 354 | 1,807 | 14.9 | 32% | 6% | 100% | 126 KB | 0 (+0) |
| [leshchenko1979/opencrabs-dev-factory](https://github.com/leshchenko1979/opencrabs-dev-factory) | F F D | 346 | 3,013 | 0.7 | 42% | 0% | – | 181 KB | 0 (+0) |
| [Userfrom1995/RandomLabs](https://github.com/Userfrom1995/RandomLabs) | F F C | 329 | 1,989 | 1.0 | 17% | 0% | 89% | 3,845 KB | 1 (+0) |
| [dronrider/devkit](https://github.com/dronrider/devkit) | F F D | 296 | 41,548 | 0.1 | 0% | 0% | 0% | 1,319 KB | 0 (+0) |
| [ptr727/ProjectTemplate](https://github.com/ptr727/ProjectTemplate) | F F B | 275 | 748 | 13.0 | 21% | 0% | 98% | 125 KB | 1 (+0) |
| [curie-eng/curie](https://github.com/curie-eng/curie) | F F B | 273 | 21,288 | 14.0 | 26% | 5% | 94% | 860 KB | 54 (+0) |
| [Flip-Engineering/baton](https://github.com/Flip-Engineering/baton) | F F C | 254 | 2,059 | 2.2 | 15% | 0% | 89% | 349 KB | 1 (+0) |
| [serious-alchemy/arbiter](https://github.com/serious-alchemy/arbiter) | F F B | 244 | 895 | 9.4 | 0% | 0% | 90% | 459 KB | 0 (+0) |
| [a3ka/dev-harness](https://github.com/a3ka/dev-harness) | F F E | 243 | 14,501 | 23.7 | 33% | 12% | 69% | 192 KB | 0 (+0) |
| [KelpCoin/DreamLedger](https://github.com/KelpCoin/DreamLedger) | F F E | 238 | 1,363 | 3.8 | 11% | 0% | 21% | 115 KB | 0 (+0) |
| [gilcambe/nexia](https://github.com/gilcambe/nexia) | F F C | 232 | 803 | 17.7 | 0% | 0% | 100% | 512 KB | 0 (+0) |
| [R4yHarris/github-agent-roster](https://github.com/R4yHarris/github-agent-roster) | F F D | 222 | 507 | 0.8 | 18% | 0% | – | 711 KB | 1 (+0) |
| [kurone-kito/idd-skill](https://github.com/kurone-kito/idd-skill) | F F E | 203 | 2,948 | 6.9 | 0% | 23% | 96% | 645 KB | 12 (+0) |
| [AnEntrypoint/gm](https://github.com/AnEntrypoint/gm) | F F E | 193 | 283 | 0.0 | 68% | 0% | 91% | 199 KB | 1 (+0) |
| [argszero/emrg](https://github.com/argszero/emrg) | F F B | 187 | 1,290 | 9.9 | 0% | 22% | 99% | 505 KB | 16 (+0) |
| [G-ACE-inc/server-core](https://github.com/G-ACE-inc/server-core) | F F C | 180 | 12,360 | 2.5 | 23% | 0% | 100% | 52 KB | 0 (+0) |
| [hcipengm/cogneva](https://github.com/hcipengm/cogneva) | F F D | 172 | 3,485 | 0.0 | 0% | 0% | 1% | 1,673 KB | 37 (+0) |
| [euron8/ai-dlc](https://github.com/euron8/ai-dlc) | F F E | 161 | 1,716 | 12.1 | 0% | 0% | 100% | 967 KB | 0 (+0) |
| [AndrewDryga/coop](https://github.com/AndrewDryga/coop) | F F C | 143 | 2,997 | 0.1 | 5% | 0% | 80% | 209 KB | 100 (+0) |
| [Claudfather/Claudlobby](https://github.com/Claudfather/Claudlobby) | F F B | 66 | 741 | 10.1 | 25% | 0% | 99% | 383 KB | 0 (+0) |
| [Egoushka/chargehand](https://github.com/Egoushka/chargehand) | F F A | 33 | 944 | 7.4 | 33% | 0% | 97% | 81 KB | 1 (+0) |
| [drmoisan/drm-copilot](https://github.com/drmoisan/drm-copilot) | F F B | 22 | 16,517 | 2.5 | 11% | 0% | 98% | 24 KB | 0 (+0) |
| [MoRen9527/TriMetaverse](https://github.com/MoRen9527/TriMetaverse) | F F D | 20 | 12,640 | 0.0 | 29% | 0% | 0% | 254 KB | 0 (+0) |
| [Minntooos/Compounding-Loop](https://github.com/Minntooos/Compounding-Loop) | F F B | 17 | 3,424 | 0.0 | 54% | 0% | 96% | 70 KB | 0 (+0) |
| [automagik-dev/genie](https://github.com/automagik-dev/genie) | F F A | 15 | 2,553 | 2.4 | 18% | 0% | 88% | 151 KB | 351 (+0) |
| [volkb79-2/vbpub](https://github.com/volkb79-2/vbpub) | F F D | 1 | 5,485 | 0.0 | 42% | 0% | – | 1,263 KB | 0 (+0) |
| [itkadr-git/myrmidon](https://github.com/itkadr-git/myrmidon) | F F B | 0 | 366 | 56.5 | 0% | 0% | 96% | 1,570 KB | 0 (+0) |
| [songsid/AgEnD](https://github.com/songsid/AgEnD) | F F B | – | – | 44.6 | 0% | 0% | 100% | 1,452 KB | 8 (+0) |
| [purlis/purlis](https://github.com/purlis/purlis) | F C B | – | – | 35.1 | 78% | 41% | 95% | 1,039 KB | 12 (+0) |
| [goat-si/goat](https://github.com/goat-si/goat) | F E D | – | – | 34.0 | 50% | 74% | – | 3,196 KB | 207 (+2) |
| [Apeloff1/Skeleton](https://github.com/Apeloff1/Skeleton) | F F D | – | – | 23.3 | – | – | 25% | 3,975 KB | 1 (+0) |
| [modu-ai/moai-adk](https://github.com/modu-ai/moai-adk) | F F C | – | – | 22.4 | – | – | 85% | 263 KB | 1,269 (+1) |
| [coreplanelabs/switchboard](https://github.com/coreplanelabs/switchboard) | F F B | – | – | 20.6 | – | – | 99% | 884 KB | 5 (+0) |
| [HJewkes/titan-platform](https://github.com/HJewkes/titan-platform) | F F A | 0 | 29 | 19.7 | 0% | 0% | 100% | 29 KB | 0 (+0) |
| [pom11/hscc](https://github.com/pom11/hscc) | F F B | 0 | 1,576 | 18.8 | 13% | 0% | 93% | 326 KB | 8 (+0) |
| [nateprich-projects/command-center](https://github.com/nateprich-projects/command-center) | F F B | – | – | 18.2 | 14% | 0% | 99% | 1,120 KB | 0 (+0) |
| [Zennay/zCloud](https://github.com/Zennay/zCloud) | F F D | 0 | 0 | 16.2 | 10% | 0% | 12% | 279 KB | 0 (+0) |
| [gastownhall/gascity](https://github.com/gastownhall/gascity) | F D B | – | – | 13.6 | 64% | 63% | 91% | 2,326 KB | 1,646 (+4) |
| [kasofsk/chuggy](https://github.com/kasofsk/chuggy) | F F D | 0 | 1,270 | 13.4 | 0% | 0% | – | 124 KB | 2 (+0) |
| [martinambrus/haive](https://github.com/martinambrus/haive) | F F A | 0 | 66 | 12.6 | 0% | 0% | 93% | 289 KB | 5 (+0) |
| [Simple-With-Us/BotFleet](https://github.com/Simple-With-Us/BotFleet) | F F B | – | – | 12.1 | 51% | 0% | 98% | 1,076 KB | 4 (+0) |
| [giantswarm/beekeeper](https://github.com/giantswarm/beekeeper) | F F B | 0 | 563 | 9.2 | 0% | 0% | 100% | 22 KB | 0 (+0) |
| [obselate/tokate](https://github.com/obselate/tokate) | F F D | – | – | 9.1 | – | – | 98% | 43 KB | 1 (+0) |
| [ArcavenAE/marvel](https://github.com/ArcavenAE/marvel) | F F B | 0 | 1,371 | 9.0 | 12% | 0% | 93% | 172 KB | 1 (+0) |
| [kryptobaseddev/cleo](https://github.com/kryptobaseddev/cleo) | F F A | 0 | 1,932 | 9.0 | 0% | 0% | 92% | 317 KB | 160 (+0) |
| [ijun17/centralu](https://github.com/ijun17/centralu) | F F C | 0 | 4,114 | 8.9 | 0% | 0% | 99% | 628 KB | 1 (+0) |
| [bogdan-alexandrescu/SwarmCloud](https://github.com/bogdan-alexandrescu/SwarmCloud) | F F B | 0 | 6,461 | 8.4 | 24% | 0% | 73% | 2,702 KB | 0 (+0) |
| [timerloggedout-spec/termux-monorepo](https://github.com/timerloggedout-spec/termux-monorepo) | F F C | 0 | 297,323 | 8.3 | 0% | 0% | 82% | 378 KB | 3 (+0) |
| [itsOmidKarami/kraft](https://github.com/itsOmidKarami/kraft) | F F B | 0 | 4,438 | 7.8 | 23% | 0% | 91% | 207 KB | 16 (+0) |
| [david-engelmann/maidan](https://github.com/david-engelmann/maidan) | F F A | 0 | 255 | 7.7 | 0% | 0% | 97% | 262 KB | 11 (+0) |
| [Yeachan-Heo/oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode) | F F B | 0 | 0 | 7.6 | – | – | 76% | 5,627 KB | 41,302 (+21) |
| [yogata/agent-dev-flow](https://github.com/yogata/agent-dev-flow) | F F C | 0 | 5,397 | 7.5 | 41% | 0% | 100% | 101 KB | 0 (+0) |
| [wecreates/Money-factory](https://github.com/wecreates/Money-factory) | F F B | – | – | 7.1 | – | – | 75% | 66 KB | 0 (+0) |
| [buildd-ai/buildd](https://github.com/buildd-ai/buildd) | F F B | 0 | 67 | 6.9 | 0% | 0% | 99% | 640 KB | 2 (+0) |
| [CodySwannGT/lisa](https://github.com/CodySwannGT/lisa) | F F B | 0 | 137 | 6.8 | 0% | 0% | 99% | 339 KB | 6 (+0) |
| [AISquare-Studio/aisquare-cli](https://github.com/AISquare-Studio/aisquare-cli) | F F B | – | – | 6.7 | – | – | 89% | 682 KB | 6 (+0) |
| [GCamposGit/DarkFactory](https://github.com/GCamposGit/DarkFactory) | F F B | 0 | 2,383 | 6.1 | 0% | 0% | 94% | 1,116 KB | 0 (+0) |
| [a11ign/agent-org](https://github.com/a11ign/agent-org) | F F D | 0 | 24,535 | 5.6 | 18% | 0% | 49% | 249 KB | 0 (+0) |
| [on-par/software-factory](https://github.com/on-par/software-factory) | F F A | 0 | 389 | 5.5 | 0% | 0% | 100% | 161 KB | 7 (+0) |
| [syntropic137/syntropic137](https://github.com/syntropic137/syntropic137) | F F A | 0 | 1,602 | 5.2 | 0% | 0% | 97% | 236 KB | 6 (+0) |
| [ToanMobile/agent-workbench](https://github.com/ToanMobile/agent-workbench) | F F C | – | – | 5.1 | – | – | 88% | 688 KB | 2 (+0) |
| [djimit/djimitflo](https://github.com/djimit/djimitflo) | F F A | 0 | 0 | 5.0 | – | – | 100% | 386 KB | 2 (+0) |
| [zach-source/claude-factory](https://github.com/zach-source/claude-factory) | F F B | – | – | 4.9 | – | – | 99% | 703 KB | 4 (+0) |
| [Agrim-Intelligence/sigma](https://github.com/Agrim-Intelligence/sigma) | F F B | 0 | 1,122 | 4.5 | 0% | 0% | 95% | 750 KB | 2 (+0) |
| [stabem/GraphHelm](https://github.com/stabem/GraphHelm) | F F D | 0 | 29 | 4.5 | 0% | 0% | – | 454 KB | 1 (+0) |
| [uw-syfi/vibesys](https://github.com/uw-syfi/vibesys) | F F B | 0 | 40 | 4.2 | 0% | 0% | 76% | 242 KB | 150 (+0) |
| [PASAKON/Agents-Core](https://github.com/PASAKON/Agents-Core) | F F D | – | – | 4.1 | 6% | 0% | 0% | 206 KB | 0 (+0) |
| [cbusillo/codex-skills](https://github.com/cbusillo/codex-skills) | F F C | 0 | 14 | 3.6 | 0% | 0% | 100% | 598 KB | 5 (+0) |
| [sourabhJainR/AUREN](https://github.com/sourabhJainR/AUREN) | F F B | 0 | 33 | 3.5 | 0% | 0% | 100% | 360 KB | 1 (+0) |
| [tale-project/tale](https://github.com/tale-project/tale) | F F B | 0 | 689 | 3.5 | 0% | 0% | 94% | 2,641 KB | 50 (+0) |
| [saymyname-app/agent-factory](https://github.com/saymyname-app/agent-factory) | F F C | 0 | 0 | 3.4 | – | – | 98% | 485 KB | 0 (+0) |
| [mickeyyaya/evolve-loop](https://github.com/mickeyyaya/evolve-loop) | F F B | – | – | 3.2 | – | – | 80% | 86 KB | 8 (+0) |
| [minhtri2710/munsu](https://github.com/minhtri2710/munsu) | F F D | 0 | 0 | 3.1 | – | – | 0% | 53 KB | 1 (+0) |
| [rick-dev-creator/avala](https://github.com/rick-dev-creator/avala) | F F B | 0 | 692 | 3.1 | 0% | 0% | 83% | 1,423 KB | 1 (+0) |
| [Sharper-Flow/concord](https://github.com/Sharper-Flow/concord) | F F A | 0 | 64 | 3.1 | 0% | 0% | 98% | 222 KB | 2 (+0) |
| [AutoDevJapan/cc-pc-tools-rs](https://github.com/AutoDevJapan/cc-pc-tools-rs) | F F A | 0 | 0 | 3.0 | 0% | 0% | 98% | 370 KB | 0 (+0) |
| [raiki61/works-factory](https://github.com/raiki61/works-factory) | F F C | – | – | 3.0 | – | – | 100% | 180 KB | 1 (+0) |
| [sinsan-develop/Anvil](https://github.com/sinsan-develop/Anvil) | F F D | – | – | 3.0 | – | – | – | 204 KB | 0 (+0) |
| [beyond10x/conductor](https://github.com/beyond10x/conductor) | F F B | – | – | 2.9 | – | – | 100% | 1,536 KB | 0 (+0) |
| [Derek-X-Wang/wefty](https://github.com/Derek-X-Wang/wefty) | F F A | – | – | 2.6 | – | – | 100% | 269 KB | 0 (+0) |
| [cristiangirlea/harness](https://github.com/cristiangirlea/harness) | F F B | 0 | 50 | 2.4 | 0% | 0% | 97% | 53 KB | 3 (+0) |
| [ElectricJack/agent-queue](https://github.com/ElectricJack/agent-queue) | F F B | – | – | 2.4 | – | – | 79% | 416 KB | 9 (+0) |
| [melvenac/Self-Improving-Agent](https://github.com/melvenac/Self-Improving-Agent) | F F B | 0 | 236 | 2.4 | 0% | 0% | 98% | 127 KB | 0 (+0) |
| [asklokesh/loki-mode](https://github.com/asklokesh/loki-mode) | F F C | 0 | 1,513 | 2.2 | 0% | 0% | 98% | 1,461 KB | 1,132 (+1) |
| [fontanierh/atelier](https://github.com/fontanierh/atelier) | F F D | – | – | 2.1 | 0% | 0% | 100% | 154 KB | 4 (+0) |
| [mssoka/gru-command](https://github.com/mssoka/gru-command) | F F B | 0 | 279 | 2.1 | 0% | 0% | 87% | 780 KB | 0 (+0) |
| [aphrollo/aphrollo-tools](https://github.com/aphrollo/aphrollo-tools) | F F A | – | – | 1.9 | – | – | 98% | 149 KB | 0 (+0) |
| [vamseeachanta/workspace-hub](https://github.com/vamseeachanta/workspace-hub) | F F C | 0 | 1,346 | 1.9 | 0% | 0% | 53% | 7,014 KB | 21 (+0) |
| [marioatcloudvane/litefactory](https://github.com/marioatcloudvane/litefactory) | F F D | 0 | 567 | 1.7 | 0% | 0% | 34% | 146 KB | 17 (+0) |
| [akmaier/agent-m](https://github.com/akmaier/agent-m) | F F C | – | – | 1.6 | – | – | 100% | 190 KB | 2 (+0) |
| [brandonapol/saddle](https://github.com/brandonapol/saddle) | F F B | 0 | 2,274 | 1.6 | 0% | 0% | 98% | 23 KB | 3 (+0) |
| [racecraft-lab/racecraft-plugins-public](https://github.com/racecraft-lab/racecraft-plugins-public) | F F A | 0 | 166 | 1.6 | 0% | 0% | 100% | 298 KB | 5 (+0) |
| [keanji-x/neige-calm](https://github.com/keanji-x/neige-calm) | F F B | – | – | 1.5 | – | – | 79% | 312 KB | 1 (+0) |
| [feigi/fleet-plugin](https://github.com/feigi/fleet-plugin) | F F C | 0 | 19 | 1.4 | 0% | 0% | 96% | 215 KB | 1 (+0) |
| [Gulliby-development/baked](https://github.com/Gulliby-development/baked) | F F B | – | – | 1.4 | – | – | 99% | 981 KB | 2 (+0) |
| [handarbeit/fabrik](https://github.com/handarbeit/fabrik) | F F D | 0 | 1,120 | 1.4 | 0% | 0% | 0% | 287 KB | 25 (+0) |
| [HJewkes/agent-chat](https://github.com/HJewkes/agent-chat) | F F C | 0 | 0 | 1.3 | – | – | 99% | 271 KB | 0 (+0) |
| [masseater/msa](https://github.com/masseater/msa) | F F D | 0 | 0 | 1.3 | – | – | 48% | 26 KB | 0 (+0) |
| [creedants/pstack-t3](https://github.com/creedants/pstack-t3) | F F C | 0 | 598 | 1.2 | 0% | 0% | 99% | 57 KB | 22 (+0) |
| [kodmial/continuum](https://github.com/kodmial/continuum) | F F C | 0 | 71 | 1.1 | 0% | 0% | 85% | 687 KB | 0 (+0) |
| [OpenAgentsInc/openagents](https://github.com/OpenAgentsInc/openagents) | F F D | – | – | 1.0 | 33% | 14% | 0% | 784 KB | 477 (+0) |
| [phanlemanh/acceptance-gate-kit](https://github.com/phanlemanh/acceptance-gate-kit) | F F C | – | – | 1.0 | – | – | 94% | 697 KB | 0 (+0) |
| [myungjoo/HIL-Claw](https://github.com/myungjoo/HIL-Claw) | F F B | 0 | 564 | 0.8 | 0% | 0% | 100% | 101 KB | 0 (+0) |
| [James3014/Nexus-new](https://github.com/James3014/Nexus-new) | F F B | 0 | 0 | 0.6 | – | – | 100% | 1,060 KB | 0 (+0) |
| [jianghailong-xy/orbit](https://github.com/jianghailong-xy/orbit) | F D B | – | – | 0.6 | 61% | 83% | 85% | 1,040 KB | 20 (+11) |
| [rafalpodles/board-planner](https://github.com/rafalpodles/board-planner) | F F C | 0 | 173 | 0.6 | 0% | 0% | 95% | 105 KB | 4 (+0) |
| [Agent-Clubhouse/Goobers](https://github.com/Agent-Clubhouse/Goobers) | F F A | – | – | 0.5 | – | – | 97% | 243 KB | 9 (+0) |
| [bwsalmon/silo](https://github.com/bwsalmon/silo) | F F A | – | – | 0.5 | – | – | 100% | 29 KB | 0 (+0) |
| [nexus-substrate/nexus-agents](https://github.com/nexus-substrate/nexus-agents) | F F A | 0 | 1,126 | 0.5 | 44% | 0% | 100% | 127 KB | 26 (+0) |
| [ekayaprod/jules-agent-roster](https://github.com/ekayaprod/jules-agent-roster) | F F B | – | – | 0.4 | – | – | 95% | 66 KB | 4 (+0) |
| [floor/teamcli](https://github.com/floor/teamcli) | F F B | 0 | 13 | 0.4 | 0% | 0% | 76% | 485 KB | 2 (+0) |
| [ShipfoxHQ/shipfox](https://github.com/ShipfoxHQ/shipfox) | F F B | – | – | 0.4 | – | – | 89% | 489 KB | 92 (+2) |
| [rafarc21/fleetflare](https://github.com/rafarc21/fleetflare) | F F B | 0 | 0 | 0.3 | – | – | 91% | 504 KB | 0 (+0) |
| [ottojung/viche](https://github.com/ottojung/viche) | F D D | 0 | 0 | 0.2 | 67% | 13% | 27% | 66 KB | 0 (+0) |
| [shep-pm/shep-kelpie](https://github.com/shep-pm/shep-kelpie) | F F C | – | – | 0.2 | – | – | 100% | 42 KB | 0 (+0) |
| [alfianisnan26/claudepilot](https://github.com/alfianisnan26/claudepilot) | F F C | – | – | 0.1 | – | – | 100% | 472 KB | 0 (+0) |
| [bajoicheg/g-cdc](https://github.com/bajoicheg/g-cdc) | F F D | – | – | 0.1 | – | – | 20% | 154 KB | 0 (+0) |
| [frontiermaxxing/Nitely](https://github.com/frontiermaxxing/Nitely) | F F E | – | – | 0.1 | – | – | 75% | 336 KB | 1 (+0) |
| [smithersai/smithers](https://github.com/smithersai/smithers) | F F C | 0 | 993 | 0.1 | 0% | 0% | 54% | 5,368 KB | 468 (+0) |
| [turbokast/mythhelm](https://github.com/turbokast/mythhelm) | F F B | – | – | 0.1 | – | – | 98% | 54 KB | 0 (+0) |
| [AnEntrypoint/rs-plugkit](https://github.com/AnEntrypoint/rs-plugkit) | F F E | – | – | 0.0 | – | – | 99% | 509 KB | 0 (+0) |
| [AviGopal/substrate](https://github.com/AviGopal/substrate) | F F C | 0 | 76 | 0.0 | 57% | 0% | 90% | 342 KB | 0 (+0) |
| [byronxlg/unattended](https://github.com/byronxlg/unattended) | F F B | – | – | 0.0 | – | – | 91% | 43 KB | 0 (+0) |
| [DraconDev/pi-goal-list-loop-audit](https://github.com/DraconDev/pi-goal-list-loop-audit) | F F D | 0 | 1,173 | 0.0 | 26% | 0% | 33% | 554 KB | 31 (+0) |
| [fabrig-ai/temper](https://github.com/fabrig-ai/temper) | F F D | 0 | 25,282 | 0.0 | 62% | 0% | – | 209 KB | 0 (+0) |
| [gvergnaud/bise](https://github.com/gvergnaud/bise) | F F C | 0 | 149 | 0.0 | 0% | 0% | 77% | 1,175 KB | 56 (+0) |
| [hisamekms/dagq](https://github.com/hisamekms/dagq) | F F D | – | – | 0.0 | – | – | 4% | 474 KB | 0 (+0) |
| [janoist1/projectman](https://github.com/janoist1/projectman) | F F D | – | – | 0.0 | – | – | – | 320 KB | 0 (+0) |
| [jonathanbranam/bridle](https://github.com/jonathanbranam/bridle) | F F C | 0 | 74 | 0.0 | 0% | 0% | 96% | 269 KB | 0 (+0) |
| [leshchenko1979/agent-factories](https://github.com/leshchenko1979/agent-factories) | F F D | 0 | 4 | 0.0 | 0% | 0% | – | 1,044 KB | 1 (+0) |
| [pullboard-dev/pullboard](https://github.com/pullboard-dev/pullboard) | F F D | – | – | 0.0 | – | – | 28% | 308 KB | 859 (+2) |
| [renatobardi/oute-agent](https://github.com/renatobardi/oute-agent) | F F D | – | – | 0.0 | – | – | – | 56 KB | 0 (+0) |
| [sase-org/sase](https://github.com/sase-org/sase) | F F D | – | – | 0.0 | 42% | 11% | 49% | 88 KB | 6 (+0) |
| [shine2lay/temper-ai](https://github.com/shine2lay/temper-ai) | F F A | – | – | 0.0 | – | – | 92% | 254 KB | 0 (+0) |
| [shuhei-suzuki/rururunx](https://github.com/shuhei-suzuki/rururunx) | F F C | – | – | 0.0 | – | – | 69% | 290 KB | 0 (+0) |
| [tamago2022/tamago-shinchoku](https://github.com/tamago2022/tamago-shinchoku) | F C E | – | – | 0.0 | 79% | 95% | 94% | 51,042 KB | 0 (+0) |
| [tampajohn/chug](https://github.com/tampajohn/chug) | F A D | 0 | 2 | 0.0 | 98% | 96% | – | 202 KB | 5 (+0) |
| [Tolkoton/claude-cli-config](https://github.com/Tolkoton/claude-cli-config) | F F D | 0 | 2,785 | 0.0 | 0% | 0% | – | 116 KB | 0 (+0) |
| [UndefinedDatabase/remedy](https://github.com/UndefinedDatabase/remedy) | F F C | – | – | 0.0 | – | – | 90% | 319 KB | 1 (+0) |
| [unxed/lunobot](https://github.com/unxed/lunobot) | F E C | 0 | 176 | 0.0 | 83% | 0% | 89% | 156 KB | 2 (+0) |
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
