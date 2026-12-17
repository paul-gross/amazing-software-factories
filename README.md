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
_314 repos, last measured 2026-12-17. Sorted by code lines on the median day. The [site](https://paul-gross.github.io/amazing-software-factories/) has the same data and sorts by anything._

### Assembly lines (314)

| Repository | Output · Autonomy · Discipline | Code lines/day | All lines/day | PRs/day | Night utilization | Day utilization | Main CI green | Largest file | Stars (week) |
|---|:-:|--:|--:|--:|--:|--:|--:|--:|--:|
| [Eden-Sun/agents-manager](https://github.com/Eden-Sun/agents-manager) | A F A | 120,380 | 132,495 | 2.9 | 40% | 23% | 86% | 232 KB | 2 (+0) |
| [jeong-sik/masc](https://github.com/jeong-sik/masc) | A E B | 76,525 | 116,495 | 197 | 51% | 39% | 100% | 2,294 KB | 5 (+0) |
| [rimio-ai/rimz](https://github.com/rimio-ai/rimz) | A E C | 74,469 | 113,037 | 21.2 | 50% | 17% | 100% | 644 KB | 39 (+0) |
| [sjawhar/legion](https://github.com/sjawhar/legion) | A C A | 71,140 | 100,410 | 24.2 | 78% | 60% | 92% | 225 KB | 8 (+0) |
| [GoogleCloudPlatform/scion](https://github.com/GoogleCloudPlatform/scion) | A D B | 48,788 | 51,472 | 81.6 | 63% | 34% | 94% | 6,075 KB | 2,218 (+6) |
| [cdknorow/coral](https://github.com/cdknorow/coral) | A D B | 45,551 | 51,954 | 0.2 | 60% | 21% | 97% | 140 KB | 81 (+14) |
| [michal-ciechan/Antiphon](https://github.com/michal-ciechan/Antiphon) | B E C | 39,629 | 144,914 | 0.1 | 58% | 30% | 50% | 647 KB | 1 (+0) |
| [compoundingtech/smalltalk](https://github.com/compoundingtech/smalltalk) | B C C | 39,145 | 134,200 | 66.1 | 78% | 50% | 61% | 1,742 KB | 4 (+0) |
| [loopx-project/loopx](https://github.com/loopx-project/loopx) | B C B | 39,090 | 49,336 | 72.9 | 72% | 53% | 96% | 2,374 KB | 6,872 (+8) |
| [hivecommons/hive](https://github.com/hivecommons/hive) | B E B | 32,691 | 48,371 | 110 | 41% | 40% | 89% | 7,684 KB | 104 (+0) |
| [bobmatnyc/trusty-tools](https://github.com/bobmatnyc/trusty-tools) | B C C | 31,468 | 37,375 | 37.5 | 83% | 21% | 98% | 634 KB | 25 (+0) |
| [hornjason/pai-harness](https://github.com/hornjason/pai-harness) | B F B | 30,140 | 39,726 | 28.2 | 39% | 5% | 97% | 597 KB | 0 (+0) |
| [rrnewton/agent-utils](https://github.com/rrnewton/agent-utils) | B E D | 28,287 | 59,639 | 0.1 | 45% | 10% | 0% | 5,195 KB | 3 (+0) |
| [ifdotpy/codex-studio](https://github.com/ifdotpy/codex-studio) | B D D | 27,437 | 116,913 | 14.7 | 69% | 49% | 6% | 246 KB | 4 (+0) |
| [bllshttng/fno](https://github.com/bllshttng/fno) | B D C | 26,047 | 37,585 | 41.7 | 66% | 38% | 96% | 546 KB | 2 (+0) |
| [Synapsium-Labs/ccrc-pwa](https://github.com/Synapsium-Labs/ccrc-pwa) | B C B | 25,909 | 44,353 | 37.2 | 79% | 60% | 96% | 904 KB | 6 (+0) |
| [constellation-works/orbit](https://github.com/constellation-works/orbit) | B F A | 24,151 | 46,884 | 176 | 37% | 37% | 98% | 362 KB | 25 (+0) |
| [jikig-ai/soleur](https://github.com/jikig-ai/soleur) | B F C | 23,004 | 52,733 | 14.0 | 24% | 48% | 92% | 544 KB | 23 (+0) |
| [bllshttng/footnote](https://github.com/bllshttng/footnote) | B C B | 22,596 | 27,897 | 44.1 | 77% | 40% | 97% | 552 KB | 2 (+0) |
| [natepiano/claude_commands](https://github.com/natepiano/claude_commands) | B E D | 21,905 | 49,365 | 0.0 | 48% | 60% | – | 575 KB | 2 (+0) |
| [alexec/Agents](https://github.com/alexec/Agents) | B E D | 21,849 | 36,813 | 64.4 | 50% | 54% | 81% | 20,146 KB | 1 (+0) |
| [OmniNode-ai/omnimarket](https://github.com/OmniNode-ai/omnimarket) | B C B | 21,305 | 29,270 | 51.1 | 80% | 63% | 91% | 573 KB | 2 (+0) |
| [leodearden/dark-factory](https://github.com/leodearden/dark-factory) | B C D | 20,832 | 26,427 | 0.0 | 77% | 38% | – | 1,039 KB | 2 (+0) |
| [ThomasMichon/copilot-extensions](https://github.com/ThomasMichon/copilot-extensions) | B E D | 20,559 | 87,570 | 98.8 | 63% | 27% | 56% | 316 KB | 4 (+0) |
| [Volpestyle/clankie](https://github.com/Volpestyle/clankie) | B E C | 20,322 | 73,258 | 19.2 | 57% | 9% | 69% | 318 KB | 1 (+0) |
| [BlackBeltTechnology/pi-agent-dashboard](https://github.com/BlackBeltTechnology/pi-agent-dashboard) | B E C | 20,118 | 52,056 | 5.0 | 56% | 19% | 64% | 3,327 KB | 369 (+0) |
| [sbluemin/fleet-harness](https://github.com/sbluemin/fleet-harness) | C F C | 19,574 | 28,002 | 24.6 | 28% | 27% | 100% | 780 KB | 18 (+0) |
| [TheCrimsonKing92/mcg-agent-orchestrator](https://github.com/TheCrimsonKing92/mcg-agent-orchestrator) | C B D | 18,738 | 19,738 | 0.0 | 84% | 37% | – | 203 KB | 0 (+0) |
| [itismyfield/AgentDesk](https://github.com/itismyfield/AgentDesk) | C B C | 17,961 | 37,282 | 11.6 | 88% | 55% | 95% | 272 KB | 11 (+0) |
| [alexwaumann/code-foundry](https://github.com/alexwaumann/code-foundry) | C F C | 17,788 | 28,826 | 13.4 | 30% | 0% | 56% | 347 KB | 0 (+0) |
| [yotamleo-org/Himmel](https://github.com/yotamleo-org/Himmel) | C C C | 17,112 | 20,568 | 16.8 | 79% | 37% | 100% | 368 KB | 15 (+0) |
| [digitaldrywood/detent](https://github.com/digitaldrywood/detent) | C F D | 16,990 | 20,547 | 1.9 | 16% | 33% | 25% | 281 KB | 20 (+0) |
| [Small-Tale/hotsheet2](https://github.com/Small-Tale/hotsheet2) | C E B | 16,596 | 28,533 | 0.0 | 55% | 26% | 73% | 523 KB | 0 (+0) |
| [atomantic/PortOS](https://github.com/atomantic/PortOS) | C F B | 16,330 | 27,588 | 136 | 28% | 12% | 95% | 147 KB | 79 (+0) |
| [xianxu/ariadne](https://github.com/xianxu/ariadne) | C B D | 16,324 | 43,706 | 0.0 | 86% | 66% | – | 102 KB | 0 (+0) |
| [FairladyZ625/harness-anything](https://github.com/FairladyZ625/harness-anything) | C C C | 15,870 | 21,786 | 19.0 | 77% | 9% | 100% | 103 KB | 234 (+1) |
| [chnlich/charlie-bot](https://github.com/chnlich/charlie-bot) | C D B | 15,320 | 27,240 | 69.8 | 70% | 43% | 97% | 338 KB | 8 (+0) |
| [intellibitz/susi](https://github.com/intellibitz/susi) | C E C | 14,808 | 62,016 | 30.6 | 45% | 12% | 62% | 65 KB | 3 (+0) |
| [modu-ai/moai-adk](https://github.com/modu-ai/moai-adk) | C C C | 14,396 | 19,298 | 3.7 | 75% | 13% | 85% | 331 KB | 1,277 (+2) |
| [dimipaun/fugaro](https://github.com/dimipaun/fugaro) | C F A | 14,260 | 17,153 | 85.8 | 45% | 40% | 90% | 430 KB | 0 (+0) |
| [deeeed/farmslot](https://github.com/deeeed/farmslot) | C E C | 13,841 | 22,948 | 24.5 | 49% | 31% | 90% | 3,196 KB | 6 (+0) |
| [coleam00/Archon](https://github.com/coleam00/Archon) | C F A | 13,542 | 21,039 | 31.3 | 22% | 0% | 92% | 48 KB | 24,133 (+7) |
| [megamen32/agent-herder](https://github.com/megamen32/agent-herder) | C E C | 13,458 | 20,591 | 13.1 | 45% | 25% | 91% | 6,837 KB | 1 (+0) |
| [fmogensen/ASF](https://github.com/fmogensen/ASF) | C E C | 13,417 | 35,815 | 55.1 | 44% | 17% | 98% | 325 KB | 3 (+0) |
| [pmark/arcadia](https://github.com/pmark/arcadia) | C F B | 13,212 | 13,300 | 16.0 | 68% | 4% | 94% | 330 KB | 1 (+0) |
| [yotamleo/Himmel](https://github.com/yotamleo/Himmel) | C C C | 13,125 | 20,524 | 68.5 | 72% | 67% | 100% | 4,357 KB | 15 (+0) |
| [SimulatorLife/AutoDev](https://github.com/SimulatorLife/AutoDev) | C F D | 13,104 | 31,614 | 0.2 | 22% | 10% | 18% | 1,405 KB | 1 (+0) |
| [preloop/preloop](https://github.com/preloop/preloop) | C F B | 12,914 | 16,839 | 19.2 | 12% | 25% | 99% | 610 KB | 103 (+0) |
| [thewoolleyman/livespec-orchestrator-beads-fabro](https://github.com/thewoolleyman/livespec-orchestrator-beads-fabro) | C B A | 12,909 | 217,522 | 61.1 | 90% | 42% | 100% | 158 KB | 0 (+0) |
| [shubhodeep1/coding-workflows](https://github.com/shubhodeep1/coding-workflows) | C D B | 12,693 | 16,476 | 44.5 | 61% | 30% | 100% | 1,623 KB | 2 (+0) |
| [joemooney/aida](https://github.com/joemooney/aida) | C B B | 12,673 | 11,733 | 36.1 | 84% | 40% | 97% | 745 KB | 8 (+0) |
| [volkb79-2/vbpub](https://github.com/volkb79-2/vbpub) | C E D | 12,174 | 22,182 | 0.0 | 70% | 0% | – | 1,269 KB | 0 (+0) |
| [developmentconexus-ops/conexus](https://github.com/developmentconexus-ops/conexus) | C E B | 11,943 | 83,536 | 19.1 | 42% | 8% | 84% | 41 KB | 0 (+0) |
| [8007342/tillandsias](https://github.com/8007342/tillandsias) | C C E | 11,928 | 15,637 | 42.1 | 72% | 30% | 76% | 1,905 KB | 6 (+0) |
| [MeloMar-IT/spaghetti-code-foundry](https://github.com/MeloMar-IT/spaghetti-code-foundry) | C F C | 11,754 | 13,083 | 5.1 | 38% | 22% | 57% | 438 KB | 0 (+0) |
| [vtmocanu/uzi](https://github.com/vtmocanu/uzi) | C F B | 11,688 | 11,316 | 14.7 | 0% | 29% | 99% | 2,224 KB | 217 (+52) |
| [subgentic/coral](https://github.com/subgentic/coral) | C C B | 11,396 | 13,825 | 0.0 | 72% | 58% | 88% | 268 KB | 137 (+0) |
| [sleep2agi/agent-network](https://github.com/sleep2agi/agent-network) | C F B | 11,378 | 15,004 | 22.5 | 23% | 45% | 87% | 1,025 KB | 130 (+0) |
| [ticoteam/tico](https://github.com/ticoteam/tico) | C F B | 11,101 | 11,864 | 61.5 | 39% | 3% | 95% | 422 KB | 1 (+0) |
| [devbasex/ai-plugins](https://github.com/devbasex/ai-plugins) | C C B | 10,906 | 31,253 | 45.1 | 74% | 11% | 96% | 617 KB | 1 (+0) |
| [JosiahAllard/Agentic-Project_Manager-Kit](https://github.com/JosiahAllard/Agentic-Project_Manager-Kit) | C B D | 10,464 | 18,086 | 0.0 | 84% | 11% | – | 443 KB | 0 |
| [jacobhausler/hermes-workflows](https://github.com/jacobhausler/hermes-workflows) | C F C | 10,380 | 12,312 | 11.0 | 60% | 5% | 100% | 1,057 KB | 11 (+0) |
| [fullsend-ai/fullsend](https://github.com/fullsend-ai/fullsend) | C F B | 10,043 | 13,716 | 10.9 | 19% | 24% | 93% | 439 KB | 199 (+0) |
| [favcrm/cadence](https://github.com/favcrm/cadence) | D F C | 9,965 | 14,989 | 27.7 | 31% | 0% | 100% | 679 KB | 1 (+0) |
| [mobasak/fabrik](https://github.com/mobasak/fabrik) | D F C | 9,648 | 40,290 | 0.0 | 40% | 25% | 100% | 550 KB | 1 (+0) |
| [platform-q-ai/quecto](https://github.com/platform-q-ai/quecto) | D D C | 9,286 | 14,960 | 9.0 | 68% | 5% | 100% | 49 KB | 3 (+0) |
| [dreadnought-foundry/bureau-pipeline](https://github.com/dreadnought-foundry/bureau-pipeline) | D F B | 9,119 | 14,734 | 9.2 | 38% | 6% | 96% | 1,157 KB | 0 (+0) |
| [mrinaldi2/gravity](https://github.com/mrinaldi2/gravity) | D E D | 9,059 | 11,177 | 0.3 | 68% | 0% | 30% | 17 KB | 0 (+0) |
| [manaty/ameesh](https://github.com/manaty/ameesh) | D D B | 9,052 | 12,587 | 19.5 | 62% | 42% | 100% | 1,167 KB | 0 (+0) |
| [apiad/aegis](https://github.com/apiad/aegis) | D C B | 9,043 | 10,188 | 10.6 | 78% | 4% | 72% | 343 KB | 22 (+0) |
| [mindattic/MindAttic.Orchestrator](https://github.com/mindattic/MindAttic.Orchestrator) | D C D | 8,982 | 24,503 | 0.0 | 79% | 11% | 0% | 375 KB | 0 (+0) |
| [beadhive/beadhive](https://github.com/beadhive/beadhive) | D F D | 8,970 | 40,860 | 0.0 | 24% | 6% | 35% | 315 KB | 34 (+1) |
| [hcipengm/cogneva](https://github.com/hcipengm/cogneva) | D F D | 8,802 | 18,116 | 0.0 | 24% | 8% | 33% | 1,696 KB | 37 (+0) |
| [qiangli/yoke](https://github.com/qiangli/yoke) | D E D | 8,149 | 13,815 | 0.0 | 54% | 23% | 0% | 623 KB | 1 (+0) |
| [AndrewDryga/coop](https://github.com/AndrewDryga/coop) | D F C | 8,095 | 21,552 | 0.1 | 25% | 0% | 70% | 755 KB | 100 (+0) |
| [dmlguq456/hearting](https://github.com/dmlguq456/hearting) | D E C | 7,921 | 12,546 | 27.2 | 48% | 0% | 99% | 582 KB | 10 (+0) |
| [arul28/ADE](https://github.com/arul28/ADE) | D F C | 7,543 | 11,184 | 17.2 | 32% | 14% | 99% | 8,727 KB | 147 (+0) |
| [Richards-LLC/cassy](https://github.com/Richards-LLC/cassy) | D E C | 7,203 | 62,953 | 10.1 | 47% | 6% | 98% | 2,284 KB | 0 (+0) |
| [kamilkreiser/Wednesday](https://github.com/kamilkreiser/Wednesday) | D F F | 7,042 | 144,587 | 0.0 | 75% | 9% | – | 20,740 KB | 0 (+0) |
| [verkyyi/claude-fleet](https://github.com/verkyyi/claude-fleet) | D E C | 7,032 | 11,440 | 11.0 | 69% | 35% | 100% | 653 KB | 2 (+0) |
| [CartagoGit/DelendAI](https://github.com/CartagoGit/DelendAI) | D C A | 6,986 | 12,743 | 61.0 | 74% | 0% | 100% | 59 KB | 1 (+0) |
| [tdduydev/xdev-hive](https://github.com/tdduydev/xdev-hive) | D F B | 6,903 | 84,844 | 21.0 | 1% | 0% | 84% | 213 KB | 0 (+0) |
| [crewship-ai/crewship](https://github.com/crewship-ai/crewship) | D F B | 6,881 | 16,528 | 8.8 | 49% | 0% | 100% | 168 KB | 6 (+0) |
| [genaforvena/mishe-tauftauf](https://github.com/genaforvena/mishe-tauftauf) | D B B | 6,599 | 10,345 | 0.0 | 90% | 68% | 82% | 422 KB | 6 (+0) |
| [craigoley/remudero](https://github.com/craigoley/remudero) | D C C | 6,517 | 12,377 | 94.9 | 70% | 56% | 100% | 5,251 KB | 0 (+0) |
| [ldecorps/swarmforgevc](https://github.com/ldecorps/swarmforgevc) | D D C | 6,353 | 18,397 | 0.0 | 70% | 13% | 100% | 226 KB | 1 (+0) |
| [mixpeek/amux](https://github.com/mixpeek/amux) | D C C | 6,343 | 9,516 | 1.2 | 74% | 63% | 81% | 5,168 KB | 595 (+4) |
| [agent-sh/tower-crane](https://github.com/agent-sh/tower-crane) | D B B | 6,309 | 8,397 | 16.1 | 83% | 22% | 100% | 151 KB | 0 (+0) |
| [integry/propr](https://github.com/integry/propr) | D F B | 6,308 | 11,341 | 13.1 | 15% | 19% | 100% | 4,314 KB | 58 (+0) |
| [Kangentic/kangentic](https://github.com/Kangentic/kangentic) | D F B | 6,148 | 23,860 | 12.2 | 5% | 9% | 100% | 635 KB | 167 (+1) |
| [daintreehq/daintree](https://github.com/daintreehq/daintree) | D F A | 6,026 | 8,449 | 23.4 | 36% | 0% | 96% | 430 KB | 92 (-1) |
| [diy-agent/diy](https://github.com/diy-agent/diy) | D F C | 5,999 | 11,417 | 17.3 | 8% | 33% | 100% | 191 KB | 0 (+0) |
| [VargaFoundation/choregos](https://github.com/VargaFoundation/choregos) | D F B | 5,901 | 24,640 | 27.6 | 33% | 0% | 76% | 270 KB | 0 (+0) |
| [stranske/Orchestrator](https://github.com/stranske/Orchestrator) | D F B | 5,847 | 9,127 | 12.9 | 62% | 0% | 100% | 462 KB | 0 (+0) |
| [taneliang/farcooler](https://github.com/taneliang/farcooler) | D F C | 5,790 | 11,631 | 0.0 | 40% | 29% | 89% | 590 KB | 1 (+0) |
| [paul-gross/blizzard](https://github.com/paul-gross/blizzard) | D C B | 5,748 | 51,887 | 13.8 | 70% | 38% | 79% | 159 KB | 7 (+0) |
| [ijun17/centralu](https://github.com/ijun17/centralu) | D F B | 5,644 | 11,567 | 10.2 | 8% | 0% | 97% | 628 KB | 1 (+0) |
| [hurttlocker/o8](https://github.com/hurttlocker/o8) | D F C | 5,606 | 7,216 | 21.0 | 40% | 24% | 59% | 388 KB | 20 (+0) |
| [vantt/forgent](https://github.com/vantt/forgent) | D F D | 5,538 | 24,621 | 0.0 | 37% | 27% | 27% | 290 KB | 0 (+0) |
| [passioncode-ai/fabric](https://github.com/passioncode-ai/fabric) | D E C | 5,497 | 15,594 | 0.5 | 46% | 6% | 93% | 5,711 KB | 1 (+0) |
| [Jason-Vaughan/TangleClaw](https://github.com/Jason-Vaughan/TangleClaw) | D F B | 5,354 | 5,743 | 9.5 | 25% | 0% | 73% | 966 KB | 15 (+0) |
| [schiste/Aethyme](https://github.com/schiste/Aethyme) | D F C | 5,085 | 8,400 | 21.4 | 11% | 46% | 93% | 1,100 KB | 0 (+0) |
| [SocialGouv/iterion](https://github.com/SocialGouv/iterion) | D F C | 5,009 | 27,289 | 14.5 | 0% | 6% | 87% | 697 KB | 20 (+0) |
| [medici-finance/assay](https://github.com/medici-finance/assay) | E F B | 4,906 | 5,828 | 28.5 | 13% | 0% | 94% | 239 KB | 7 (+0) |
| [kuhlman-labs/fishhawk](https://github.com/kuhlman-labs/fishhawk) | E F B | 4,618 | 10,659 | 9.4 | 46% | 0% | 99% | 801 KB | 9 (+0) |
| [Sfaiug/agentkit](https://github.com/Sfaiug/agentkit) | E C C | 4,474 | 6,701 | 47.6 | 78% | 43% | 64% | 582 KB | 3 (+0) |
| [cryptob1/graphyard](https://github.com/cryptob1/graphyard) | E E C | 4,464 | 7,743 | 0.0 | 57% | 38% | 73% | 138 KB | 1 (+0) |
| [nedschorus/nedschorus](https://github.com/nedschorus/nedschorus) | E C D | 4,431 | 8,082 | 66.4 | 82% | 20% | – | 294 KB | 3 (+0) |
| [Claudfather/Claudlobby](https://github.com/Claudfather/Claudlobby) | E F B | 4,407 | 8,138 | 11.9 | 6% | 0% | 97% | 384 KB | 0 (+0) |
| [Latand/delegatus](https://github.com/Latand/delegatus) | E F B | 4,309 | 33,013 | 17.2 | 56% | 0% | 91% | 1,272 KB | 46 (+0) |
| [taskqorg/taskq](https://github.com/taskqorg/taskq) | E C C | 4,306 | 50,938 | 31.0 | 75% | 0% | 95% | 538 KB | 0 (+0) |
| [curie-eng/curie](https://github.com/curie-eng/curie) | E F B | 4,252 | 30,634 | 13.3 | 35% | 8% | 100% | 949 KB | 54 (+0) |
| [HiromiShikata/npm-cli-github-issue-tower-defence-management](https://github.com/HiromiShikata/npm-cli-github-issue-tower-defence-management) | E F A | 4,211 | 7,352 | 10.3 | 62% | 11% | 99% | 194 KB | 0 (+0) |
| [zajca/pohunek](https://github.com/zajca/pohunek) | E C B | 3,993 | 9,467 | 9.6 | 76% | 4% | 85% | 1,236 KB | 11 (+0) |
| [ShiftLead/shiftlead](https://github.com/ShiftLead/shiftlead) | E F B | 3,886 | 10,177 | 0.0 | 59% | 0% | 97% | 862 KB | 0 (+0) |
| [repairman29/chump](https://github.com/repairman29/chump) | E E E | 3,728 | 9,284 | 13.6 | 44% | 36% | 99% | 687 KB | 0 (+0) |
| [MoonLadderStudios/MoonMind](https://github.com/MoonLadderStudios/MoonMind) | E F C | 3,611 | 4,836 | 8.4 | 29% | 38% | 70% | 1,273 KB | 13 (+0) |
| [andromarces/agent-loops](https://github.com/andromarces/agent-loops) | E F D | 3,348 | 5,815 | 6.2 | 52% | 0% | – | 100 KB | 3 (+0) |
| [dmz006/datawatch](https://github.com/dmz006/datawatch) | E F B | 3,299 | 5,548 | 0.0 | 36% | 0% | 98% | 4,287 KB | 7 (+0) |
| [teststuffstash/homelab](https://github.com/teststuffstash/homelab) | E F C | 3,260 | 6,537 | 25.1 | 28% | 49% | 98% | 616 KB | 0 (+0) |
| [benmarte/talos](https://github.com/benmarte/talos) | E F B | 3,156 | 4,331 | 7.7 | 34% | 20% | 99% | 735 KB | 5 (+0) |
| [Yeachan-Heo/oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode) | E F B | 2,991 | 3,599 | 7.4 | 48% | 0% | 79% | 4,359 KB | 41,376 (+13) |
| [platypeeps/sd-ai-command-pack](https://github.com/platypeeps/sd-ai-command-pack) | E E C | 2,935 | 3,350 | 14.1 | 59% | 41% | 100% | 252 KB | 1 (+0) |
| [scbrown/shantytown](https://github.com/scbrown/shantytown) | E F B | 2,866 | 3,948 | 8.9 | 72% | 0% | 100% | 716 KB | 0 (+0) |
| [asklokesh/loki-mode](https://github.com/asklokesh/loki-mode) | E F C | 2,822 | 20,564 | 0.1 | 59% | 0% | 98% | 282 KB | 1,136 (+0) |
| [griffinwork40/agent-afk](https://github.com/griffinwork40/agent-afk) | E F A | 2,789 | 3,035 | 17.4 | 0% | 6% | 100% | 67 KB | 70 (+0) |
| [Dicklesworthstone/ntm](https://github.com/Dicklesworthstone/ntm) | E F D | 2,752 | 6,921 | 0.0 | 4% | 0% | 33% | 1,692 KB | 477 (+1) |
| [JKershaw/LinearViewer](https://github.com/JKershaw/LinearViewer) | E F B | 2,710 | 12,311 | 9.6 | 26% | 0% | 100% | 1,182 KB | 2 (+0) |
| [BlueTeam-OU/agent-fabric](https://github.com/BlueTeam-OU/agent-fabric) | E E C | 2,631 | 4,189 | 9.2 | 51% | 20% | 97% | 202 KB | 1 (+0) |
| [knacklabs/symphony-forge](https://github.com/knacklabs/symphony-forge) | E F C | 2,609 | 7,048 | 16.6 | 34% | 53% | 55% | 540 KB | 12 (+0) |
| [Amit-Roy/agent-console](https://github.com/Amit-Roy/agent-console) | E F B | 2,357 | 11,336 | 9.1 | 66% | 0% | 86% | 680 KB | 1 (+0) |
| [l4ci/rota](https://github.com/l4ci/rota) | E F B | 2,339 | 4,338 | 28.9 | 61% | 0% | 96% | 65 KB | 4 (+0) |
| [zeyxx/CYNIC](https://github.com/zeyxx/CYNIC) | E E C | 2,271 | 3,736 | 1.3 | 41% | 0% | 76% | 83 KB | 1 (+0) |
| [rxm7706/local-recipes](https://github.com/rxm7706/local-recipes) | E E A | 2,245 | 39,935 | 5.6 | 57% | 0% | 98% | 451 KB | 0 (+0) |
| [thoerwink8/fleet-dao](https://github.com/thoerwink8/fleet-dao) | E F B | 2,234 | 5,433 | 12.0 | 38% | 0% | 71% | 169 KB | 2 (+0) |
| [5throck/ai-workspace-standards](https://github.com/5throck/ai-workspace-standards) | E F B | 2,215 | 12,471 | 17.5 | 38% | 0% | 96% | 649 KB | 28 (+0) |
| [Johnprempeh2/gs-agentic-manager](https://github.com/Johnprempeh2/gs-agentic-manager) | E F B | 2,150 | 79,751 | 10.8 | 47% | 13% | 96% | 1,457 KB | 0 (+0) |
| [pom11/hscc](https://github.com/pom11/hscc) | E F B | 2,139 | 5,881 | 21.5 | 77% | 0% | 98% | 374 KB | 8 (+0) |
| [G-Eskayo/marvin](https://github.com/G-Eskayo/marvin) | E F B | 2,077 | 4,091 | 6.4 | 63% | 0% | 100% | 133 KB | 3 (+0) |
| [yeetsoft/hatch](https://github.com/yeetsoft/hatch) | E F B | 2,004 | 15,062 | 25.5 | 61% | 0% | 90% | 476 KB | 1 (+0) |
| [swarmgraph/yoyodyne](https://github.com/swarmgraph/yoyodyne) | E F B | 1,879 | 5,956 | 92.0 | 18% | 0% | 100% | 690 KB | 1 (+0) |
| [Simon-McIntosh/reckon](https://github.com/Simon-McIntosh/reckon) | E F D | 1,842 | 4,040 | 0.0 | 25% | 0% | 0% | 3,286 KB | 0 (+0) |
| [thefrederiksen/devthrottle](https://github.com/thefrederiksen/devthrottle) | E F D | 1,789 | 33,186 | 23.4 | 56% | 6% | 50% | 3,082 KB | 110 (+0) |
| [xiechimon/pacman](https://github.com/xiechimon/pacman) | E F A | 1,762 | 7,082 | 24.2 | 27% | 0% | 93% | 121 KB | 3 (+0) |
| [gilcambe/nexia](https://github.com/gilcambe/nexia) | E F C | 1,759 | 2,875 | 12.5 | 33% | 0% | 86% | 512 KB | 0 (+0) |
| [TrebuchetDynamics/autowork](https://github.com/TrebuchetDynamics/autowork) | E F D | 1,741 | 10,006 | 0.0 | 17% | 7% | 0% | 535 KB | 1 (+0) |
| [lukemcqueen/hermes-cortex](https://github.com/lukemcqueen/hermes-cortex) | E F D | 1,649 | 4,309 | 0.0 | 47% | 15% | 0% | 474 KB | 4 (+0) |
| [stranske/Workflows](https://github.com/stranske/Workflows) | E F C | 1,519 | 3,213 | 34.2 | 43% | 0% | 100% | 394 KB | 1 (+0) |
| [jordansmall/spindrift](https://github.com/jordansmall/spindrift) | E F B | 1,490 | 3,735 | 18.1 | 17% | 0% | 76% | 101 KB | 5 (+0) |
| [gbvraju/agk](https://github.com/gbvraju/agk) | E F A | 1,458 | 3,486 | 15.9 | 55% | 14% | 96% | 292 KB | 1 (+0) |
| [noahdgrant/nightshift](https://github.com/noahdgrant/nightshift) | E F C | 1,440 | 1,573 | 3.6 | 0% | 0% | 99% | 71 KB | 1 (+0) |
| [handline-dev/handline](https://github.com/handline-dev/handline) | E F A | 1,434 | 11,329 | 28.2 | 48% | 5% | 99% | 46 KB | 0 (+0) |
| [0xb1ob/picp](https://github.com/0xb1ob/picp) | E E B | 1,111 | 2,133 | 6.3 | 51% | 0% | 94% | 98 KB | 0 (+0) |
| [Consiliency/agent-harness](https://github.com/Consiliency/agent-harness) | E F B | 1,073 | 3,525 | 19.1 | 75% | 0% | 99% | 1,450 KB | 1 (+0) |
| [laceyenterprises/adversarial-review](https://github.com/laceyenterprises/adversarial-review) | E F B | 1,061 | 1,864 | 15.2 | 21% | 0% | 91% | 452 KB | 1 (+0) |
| [cLazyZombie/aaa](https://github.com/cLazyZombie/aaa) | F F C | 960 | 1,338 | 0.0 | 48% | 17% | 83% | 143 KB | 0 (+0) |
| [rjmurillo/ai-agents](https://github.com/rjmurillo/ai-agents) | F F B | 822 | 23,593 | 15.9 | 32% | 0% | 96% | 1,129 KB | 51 (+0) |
| [perfectuser21/cecelia](https://github.com/perfectuser21/cecelia) | F F B | 772 | 3,175 | 10.0 | 25% | 0% | 92% | 151 KB | 0 (+0) |
| [HJewkes/titan-platform](https://github.com/HJewkes/titan-platform) | F F A | 769 | 24,366 | 4.3 | 11% | 0% | 100% | 29 KB | 0 (+0) |
| [mssoka/gru-command](https://github.com/mssoka/gru-command) | F F B | 766 | 1,888 | 2.4 | 16% | 0% | 89% | 829 KB | 0 (+0) |
| [feigi/fleet-plugin](https://github.com/feigi/fleet-plugin) | F F C | 762 | 3,238 | 1.9 | 24% | 0% | 98% | 213 KB | 1 (+0) |
| [quadseven/loom](https://github.com/quadseven/loom) | F F C | 693 | 1,474 | 16.1 | 25% | 22% | 100% | 1,069 KB | 0 (+0) |
| [leshchenko1979/opencrabs-dev-factory](https://github.com/leshchenko1979/opencrabs-dev-factory) | F F D | 682 | 3,219 | 0.9 | 26% | 0% | – | 181 KB | 0 (+0) |
| [ztrange/veri](https://github.com/ztrange/veri) | F F B | 617 | 3,622 | 22.6 | 17% | 0% | 97% | 50 KB | 0 (+0) |
| [Cheekyfellastef/stephan-os](https://github.com/Cheekyfellastef/stephan-os) | F F B | 605 | 2,024 | 6.0 | 38% | 0% | 94% | 643 KB | 0 (+0) |
| [rjwalters/loom](https://github.com/rjwalters/loom) | F F C | 593 | 1,815 | 23.7 | 48% | 0% | 99% | 705 KB | 13 (+0) |
| [ptr727/ProjectTemplate](https://github.com/ptr727/ProjectTemplate) | F F B | 589 | 2,358 | 13.7 | 15% | 0% | 98% | 126 KB | 1 (+0) |
| [popcre/ai-devops](https://github.com/popcre/ai-devops) | F F B | 495 | 1,606 | 18.0 | 32% | 46% | 100% | 126 KB | 0 (+0) |
| [R4yHarris/github-agent-roster](https://github.com/R4yHarris/github-agent-roster) | F F D | 488 | 566 | 1.7 | 15% | 0% | – | 742 KB | 1 (+0) |
| [argszero/emrg](https://github.com/argszero/emrg) | F F B | 455 | 2,101 | 9.0 | 21% | 18% | 98% | 571 KB | 16 (+0) |
| [kryptobaseddev/cleo](https://github.com/kryptobaseddev/cleo) | F F A | 446 | 8,848 | 6.3 | 41% | 0% | 90% | 341 KB | 160 (+0) |
| [dronrider/devkit](https://github.com/dronrider/devkit) | F F D | 428 | 22,841 | 0.1 | 0% | 0% | 0% | 1,319 KB | 0 (+0) |
| [takecchi/alteroid](https://github.com/takecchi/alteroid) | F F A | 406 | 1,835 | 3.2 | 0% | 0% | 96% | 360 KB | 1 (+0) |
| [sainteye/clawdline](https://github.com/sainteye/clawdline) | F F C | 392 | 25,991 | 0.0 | 70% | 0% | 56% | 20,387 KB | 4 (+0) |
| [JacobStephens2/thirdshift](https://github.com/JacobStephens2/thirdshift) | F F B | 361 | 710 | 4.7 | 0% | 0% | 97% | 655 KB | 5 (+0) |
| [maba-pag/owlbear](https://github.com/maba-pag/owlbear) | F F B | 359 | 1,540 | 5.9 | 32% | 14% | 100% | 261 KB | 3 (+0) |
| [ShiroDoromoto/amenbo](https://github.com/ShiroDoromoto/amenbo) | F F C | 351 | 2,064 | 9.5 | 0% | 0% | 98% | 1,028 KB | 3 (+0) |
| [henningfutrell/hopper](https://github.com/henningfutrell/hopper) | F F D | 348 | 2,937 | 12.0 | 0% | 0% | 19% | 143 KB | 1 (+0) |
| [nikhilsoman/synlynk](https://github.com/nikhilsoman/synlynk) | F F B | 346 | 2,046 | 11.3 | 38% | 0% | 90% | 294 KB | 1 (+0) |
| [picoduck/wollipog](https://github.com/picoduck/wollipog) | F F B | 327 | 1,563 | 10.9 | 17% | 0% | 100% | 1,992 KB | 3 (+0) |
| [Egoushka/chargehand](https://github.com/Egoushka/chargehand) | F F A | 292 | 2,483 | 5.9 | 67% | 0% | 94% | 82 KB | 1 (+0) |
| [jonathanbranam/bridle](https://github.com/jonathanbranam/bridle) | F F C | 284 | 474 | 0.0 | 0% | 0% | 98% | 272 KB | 0 (+0) |
| [serious-alchemy/arbiter](https://github.com/serious-alchemy/arbiter) | F F B | 244 | 895 | 9.4 | 0% | 0% | 90% | 459 KB | 0 (+0) |
| [Gharib89/skills](https://github.com/Gharib89/skills) | F F B | 238 | 1,513 | 5.6 | 18% | 0% | 100% | 45 KB | 0 (+0) |
| [KelpCoin/DreamLedger](https://github.com/KelpCoin/DreamLedger) | F F E | 238 | 1,363 | 3.8 | 11% | 0% | 21% | 115 KB | 0 (+0) |
| [yukimemi/magi](https://github.com/yukimemi/magi) | F F C | 236 | 979 | 9.1 | 21% | 0% | 97% | 1,113 KB | 2 (+0) |
| [AnEntrypoint/gm](https://github.com/AnEntrypoint/gm) | F E E | 223 | 430 | 0.0 | 42% | 10% | 83% | 200 KB | 1 (+0) |
| [manuel-alvarez-alvarez/ariadne](https://github.com/manuel-alvarez-alvarez/ariadne) | F F B | 184 | 793 | 11.6 | 25% | 0% | 82% | 350 KB | 3 (+0) |
| [cristiangirlea/harness](https://github.com/cristiangirlea/harness) | F F B | 174 | 1,091 | 2.7 | 0% | 0% | 98% | 56 KB | 6 (+0) |
| [minhtri2710/munsu](https://github.com/minhtri2710/munsu) | F F D | 171 | 2,097 | 1.5 | 61% | 0% | 0% | 55 KB | 1 (+0) |
| [smithersai/smithers](https://github.com/smithersai/smithers) | F F C | 163 | 5,578 | 0.1 | 0% | 0% | 69% | 5,368 KB | 469 (+0) |
| [newsdayads/tigeriq-ai-lab](https://github.com/newsdayads/tigeriq-ai-lab) | F F C | 159 | 1,059 | 7.6 | 0% | 0% | 99% | 578 KB | 2 (+0) |
| [a3ka/dev-harness](https://github.com/a3ka/dev-harness) | F F E | 158 | 24,013 | 16.2 | 53% | 0% | 58% | 192 KB | 0 (+0) |
| [Userfrom1995/RandomLabs](https://github.com/Userfrom1995/RandomLabs) | F F C | 132 | 1,220 | 0.9 | 0% | 0% | 90% | 3,845 KB | 1 (+0) |
| [chetwerikoff/orchestrator-pack](https://github.com/chetwerikoff/orchestrator-pack) | F F B | 114 | 1,258 | 2.5 | 9% | 0% | 99% | 755 KB | 1 (+0) |
| [david-engelmann/maidan](https://github.com/david-engelmann/maidan) | F F A | 95 | 673 | 4.3 | 0% | 0% | 96% | 262 KB | 11 (+0) |
| [Sharper-Flow/concord](https://github.com/Sharper-Flow/concord) | F F A | 86 | 2,022 | 3.6 | 0% | 0% | 100% | 226 KB | 2 (+0) |
| [tkadauke/syrus](https://github.com/tkadauke/syrus) | F F B | 50 | 10,976 | 7.3 | 13% | 0% | 78% | 272 KB | 12 (+0) |
| [G-ACE-inc/server-core](https://github.com/G-ACE-inc/server-core) | F F C | 39 | 7,382 | 3.1 | 15% | 0% | 86% | 52 KB | 0 (+0) |
| [drmoisan/drm-copilot](https://github.com/drmoisan/drm-copilot) | F F C | 22 | 16,416 | 2.6 | 11% | 0% | 99% | 24 KB | 0 (+0) |
| [Minntooos/Compounding-Loop](https://github.com/Minntooos/Compounding-Loop) | F F B | 17 | 3,424 | 0.0 | 54% | 0% | 96% | 70 KB | 0 (+0) |
| [automagik-dev/genie](https://github.com/automagik-dev/genie) | F F A | 15 | 2,553 | 2.4 | 18% | 0% | 88% | 151 KB | 351 (+0) |
| [buildd-ai/buildd](https://github.com/buildd-ai/buildd) | F F B | 3 | 1,741 | 7.0 | 0% | 0% | 100% | 644 KB | 2 (+0) |
| [yogata/agent-dev-flow](https://github.com/yogata/agent-dev-flow) | F F C | 1 | 2,540 | 6.4 | 27% | 0% | 100% | 100 KB | 0 (+0) |
| [goat-si/goat](https://github.com/goat-si/goat) | F E D | – | – | 66.4 | 59% | 22% | – | 3,196 KB | 219 (+1) |
| [code-yeongyu/oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent) | F D C | – | – | 49.4 | 68% | 87% | 65% | 1,532 KB | 71,546 (+15) |
| [songsid/AgEnD](https://github.com/songsid/AgEnD) | F F B | – | – | 41.2 | 0% | 0% | 100% | 1,452 KB | 9 (+0) |
| [razzant/ouroboros](https://github.com/razzant/ouroboros) | F F B | 0 | 328 | 36.3 | 0% | 0% | 97% | 587 KB | 1,818 (+3) |
| [itkadr-git/myrmidon](https://github.com/itkadr-git/myrmidon) | F F B | – | – | 31.8 | – | – | 96% | 1,570 KB | 0 (+0) |
| [purlis/purlis](https://github.com/purlis/purlis) | F E B | – | – | 30.5 | 73% | 43% | 100% | 1,065 KB | 12 (+0) |
| [akiojin/gwt](https://github.com/akiojin/gwt) | F F B | 0 | 339 | 28.5 | 57% | 0% | 100% | 2,625 KB | 5 (+0) |
| [upyoke/yoke](https://github.com/upyoke/yoke) | F F B | 0 | 0 | 27.6 | – | – | 100% | 605 KB | 0 (+0) |
| [coreplanelabs/switchboard](https://github.com/coreplanelabs/switchboard) | F F B | – | – | 20.6 | – | – | 99% | 884 KB | 5 (+0) |
| [charlieanna/autocode](https://github.com/charlieanna/autocode) | F F C | 0 | 323 | 19.6 | 0% | 0% | 90% | 168 KB | 1 (+0) |
| [nateprich-projects/command-center](https://github.com/nateprich-projects/command-center) | F F B | – | – | 18.2 | 14% | 0% | 99% | 1,120 KB | 0 (+0) |
| [Apeloff1/Skeleton](https://github.com/Apeloff1/Skeleton) | F F D | – | – | 17.3 | – | – | 25% | 3,975 KB | 1 (+0) |
| [fpresta0607/code-goblins](https://github.com/fpresta0607/code-goblins) | F F B | – | – | 17.0 | – | – | 100% | 145 KB | 1 (+0) |
| [Zennay/zCloud](https://github.com/Zennay/zCloud) | F F D | 0 | 0 | 16.2 | 10% | 0% | 12% | 279 KB | 0 (+0) |
| [gastownhall/gascity](https://github.com/gastownhall/gascity) | F D B | – | – | 13.5 | 60% | 12% | 92% | 2,327 KB | 1,668 (+4) |
| [gustavomhss/hugr-orchestra](https://github.com/gustavomhss/hugr-orchestra) | F F B | – | – | 13.5 | 6% | 14% | 88% | 190 KB | 0 (+0) |
| [Simple-With-Us/BotFleet](https://github.com/Simple-With-Us/BotFleet) | F F B | – | – | 11.0 | 55% | 11% | 87% | 1,097 KB | 4 (+0) |
| [obselate/tokate](https://github.com/obselate/tokate) | F F D | – | – | 9.1 | – | – | 98% | 43 KB | 1 (+0) |
| [bogdan-alexandrescu/SwarmCloud](https://github.com/bogdan-alexandrescu/SwarmCloud) | F F B | 0 | 1,255 | 8.6 | 0% | 0% | 73% | 2,702 KB | 0 (+0) |
| [euron8/ai-dlc](https://github.com/euron8/ai-dlc) | F F E | 0 | 5,279 | 8.6 | 0% | 0% | 100% | 967 KB | 0 (+0) |
| [ArcavenAE/marvel](https://github.com/ArcavenAE/marvel) | F F B | 0 | 1,841 | 7.5 | 0% | 0% | 96% | 172 KB | 1 (+0) |
| [AISquare-Studio/aisquare-cli](https://github.com/AISquare-Studio/aisquare-cli) | F F B | – | – | 6.7 | – | – | 89% | 682 KB | 6 (+0) |
| [orbi-build/orbi](https://github.com/orbi-build/orbi) | F F B | 0 | 1,773 | 6.5 | 24% | 0% | 100% | 104 KB | 270 (+0) |
| [martinambrus/haive](https://github.com/martinambrus/haive) | F F A | 0 | 1,493 | 6.3 | 0% | 0% | 93% | 292 KB | 5 (+0) |
| [kinoko34077/devflow](https://github.com/kinoko34077/devflow) | F F C | 0 | 365 | 6.1 | 0% | 0% | 100% | 126 KB | 0 (+0) |
| [ellmos-ai/bach](https://github.com/ellmos-ai/bach) | F F B | 0 | 295 | 6.0 | 0% | 0% | 100% | 6,579 KB | 9 (+0) |
| [wecreates/Money-factory](https://github.com/wecreates/Money-factory) | F F B | – | – | 5.7 | – | – | 75% | 66 KB | 0 (+0) |
| [a11ign/agent-org](https://github.com/a11ign/agent-org) | F F D | 0 | 24,535 | 5.6 | 18% | 0% | 49% | 249 KB | 0 (+0) |
| [kurone-kito/idd-skill](https://github.com/kurone-kito/idd-skill) | F F E | 0 | 632 | 5.5 | 0% | 0% | 96% | 645 KB | 12 (+0) |
| [GCamposGit/DarkFactory](https://github.com/GCamposGit/DarkFactory) | F F B | 0 | 2,412 | 5.2 | 0% | 0% | 93% | 1,116 KB | 0 (+0) |
| [itsOmidKarami/kraft](https://github.com/itsOmidKarami/kraft) | F F B | 0 | 726 | 5.0 | 0% | 0% | 90% | 208 KB | 16 (+0) |
| [Agrim-Intelligence/sigma](https://github.com/Agrim-Intelligence/sigma) | F F B | 0 | 6,500 | 4.6 | 27% | 0% | 93% | 750 KB | 2 (+0) |
| [timerloggedout-spec/termux-monorepo](https://github.com/timerloggedout-spec/termux-monorepo) | F F C | 0 | 250,930 | 4.2 | 0% | 0% | 84% | 378 KB | 3 (+0) |
| [syntropic137/syntropic137](https://github.com/syntropic137/syntropic137) | F F A | 0 | 895 | 3.9 | 0% | 0% | 99% | 236 KB | 6 (+0) |
| [PASAKON/Agents-Core](https://github.com/PASAKON/Agents-Core) | F F D | – | – | 3.6 | 0% | 0% | 0% | 206 KB | 0 (+0) |
| [kasofsk/chuggy](https://github.com/kasofsk/chuggy) | F F D | 0 | 746 | 3.4 | 0% | 0% | – | 100 KB | 2 (+0) |
| [CodySwannGT/lisa](https://github.com/CodySwannGT/lisa) | F F B | – | – | 3.3 | – | – | 99% | 339 KB | 6 (+0) |
| [rick-dev-creator/avala](https://github.com/rick-dev-creator/avala) | F F B | 0 | 692 | 3.1 | 0% | 0% | 83% | 1,423 KB | 1 (+0) |
| [djimit/djimitflo](https://github.com/djimit/djimitflo) | F F A | 0 | 117 | 3.0 | 0% | 0% | 100% | 386 KB | 2 (+0) |
| [raiki61/works-factory](https://github.com/raiki61/works-factory) | F F C | – | – | 3.0 | – | – | 100% | 180 KB | 1 (+0) |
| [sidorenkoalex/artel](https://github.com/sidorenkoalex/artel) | F F B | 0 | 199 | 2.8 | 0% | 0% | 100% | 394 KB | 0 (+0) |
| [on-par/software-factory](https://github.com/on-par/software-factory) | F F A | – | – | 2.7 | – | – | 100% | 161 KB | 7 (+0) |
| [Flip-Engineering/baton](https://github.com/Flip-Engineering/baton) | F F C | 0 | 716 | 2.6 | 0% | 0% | 97% | 351 KB | 1 (+0) |
| [wwind123/coding-review-agent-loop](https://github.com/wwind123/coding-review-agent-loop) | F F B | 0 | 16 | 2.6 | 0% | 0% | 100% | 563 KB | 13 (+0) |
| [melvenac/Self-Improving-Agent](https://github.com/melvenac/Self-Improving-Agent) | F F B | 0 | 87 | 2.5 | 0% | 0% | 98% | 127 KB | 0 (+0) |
| [ToanMobile/agent-workbench](https://github.com/ToanMobile/agent-workbench) | F F C | – | – | 2.5 | – | – | 88% | 688 KB | 2 (+0) |
| [ElectricJack/agent-queue](https://github.com/ElectricJack/agent-queue) | F F B | – | – | 2.4 | – | – | 79% | 416 KB | 9 (+0) |
| [giantswarm/beekeeper](https://github.com/giantswarm/beekeeper) | F F B | 0 | 134 | 2.3 | 0% | 0% | 100% | 22 KB | 0 (+0) |
| [mickeyyaya/evolve-loop](https://github.com/mickeyyaya/evolve-loop) | F F B | – | – | 2.2 | 40% | 0% | 78% | 86 KB | 8 (+0) |
| [aphrollo/aphrollo-tools](https://github.com/aphrollo/aphrollo-tools) | F F A | – | – | 1.9 | – | – | 98% | 149 KB | 0 (+0) |
| [brandonapol/saddle](https://github.com/brandonapol/saddle) | F F B | 0 | 460 | 1.9 | 0% | 0% | 98% | 23 KB | 3 (+0) |
| [creedants/pstack-t3](https://github.com/creedants/pstack-t3) | F F C | 0 | 1,267 | 1.9 | 0% | 0% | 99% | 57 KB | 22 (+0) |
| [vamseeachanta/workspace-hub](https://github.com/vamseeachanta/workspace-hub) | F F C | 0 | 935 | 1.9 | 0% | 0% | 60% | 7,014 KB | 21 (+0) |
| [sourabhJainR/AUREN](https://github.com/sourabhJainR/AUREN) | F F B | 0 | 24 | 1.7 | 0% | 0% | 100% | 360 KB | 1 (+0) |
| [saymyname-app/agent-factory](https://github.com/saymyname-app/agent-factory) | F F C | – | – | 1.6 | – | – | 98% | 485 KB | 0 (+0) |
| [tale-project/tale](https://github.com/tale-project/tale) | F F B | – | – | 1.5 | – | – | 94% | 2,641 KB | 52 (+0) |
| [uw-syfi/vibesys](https://github.com/uw-syfi/vibesys) | F F B | 0 | 0 | 1.5 | 0% | 0% | 76% | 242 KB | 150 (+0) |
| [marioatcloudvane/litefactory](https://github.com/marioatcloudvane/litefactory) | F F D | – | – | 1.4 | – | – | 34% | 146 KB | 17 (+0) |
| [beyond10x/conductor](https://github.com/beyond10x/conductor) | F F B | – | – | 1.3 | – | – | 100% | 1,536 KB | 0 (+0) |
| [masseater/msa](https://github.com/masseater/msa) | F F D | 0 | 0 | 1.3 | – | – | 48% | 26 KB | 0 (+0) |
| [handarbeit/fabrik](https://github.com/handarbeit/fabrik) | F F D | 0 | 484 | 1.1 | 0% | 0% | 0% | 288 KB | 25 (+0) |
| [stabem/GraphHelm](https://github.com/stabem/GraphHelm) | F F D | – | – | 1.1 | – | – | – | 454 KB | 1 (+0) |
| [OpenAgentsInc/openagents](https://github.com/OpenAgentsInc/openagents) | F D D | – | – | 1.0 | 68% | 46% | 0% | 785 KB | 480 (+0) |
| [phanlemanh/acceptance-gate-kit](https://github.com/phanlemanh/acceptance-gate-kit) | F F C | – | – | 1.0 | – | – | 94% | 697 KB | 0 (+0) |
| [racecraft-lab/racecraft-plugins-public](https://github.com/racecraft-lab/racecraft-plugins-public) | F F A | 0 | 13 | 0.9 | 0% | 0% | 100% | 298 KB | 5 (+0) |
| [renatobardi/oute-agent](https://github.com/renatobardi/oute-agent) | F F D | 0 | 393 | 0.9 | 0% | 0% | – | 56 KB | 0 (+0) |
| [AutoDevJapan/cc-pc-tools-rs](https://github.com/AutoDevJapan/cc-pc-tools-rs) | F F A | 0 | 0 | 0.8 | – | – | 97% | 370 KB | 0 (+0) |
| [HarnessDesk/HarnessDesk](https://github.com/HarnessDesk/HarnessDesk) | F F B | – | – | 0.8 | – | – | 88% | 790 KB | 6 (+0) |
| [kodmial/continuum](https://github.com/kodmial/continuum) | F F C | – | – | 0.8 | – | – | 85% | 687 KB | 0 (+0) |
| [nexus-substrate/nexus-agents](https://github.com/nexus-substrate/nexus-agents) | F F A | 0 | 337 | 0.8 | 0% | 0% | 100% | 127 KB | 26 (+0) |
| [rafalpodles/board-planner](https://github.com/rafalpodles/board-planner) | F F C | 0 | 1,223 | 0.8 | 0% | 0% | 87% | 106 KB | 4 (+0) |
| [HJewkes/agent-chat](https://github.com/HJewkes/agent-chat) | F F C | 0 | 0 | 0.7 | 0% | 0% | 99% | 271 KB | 0 (+0) |
| [jianghailong-xy/orbit](https://github.com/jianghailong-xy/orbit) | F F B | – | – | 0.6 | 34% | 50% | 78% | 1,084 KB | 23 (+1) |
| [keanji-x/neige-calm](https://github.com/keanji-x/neige-calm) | F F B | – | – | 0.6 | – | – | 79% | 312 KB | 1 (+0) |
| [bwsalmon/silo](https://github.com/bwsalmon/silo) | F F A | 0 | 0 | 0.5 | 0% | 0% | 100% | 28 KB | 0 (+0) |
| [cbusillo/codex-skills](https://github.com/cbusillo/codex-skills) | F F C | 0 | 5 | 0.5 | 0% | 0% | 100% | 598 KB | 5 (+0) |
| [akmaier/agent-m](https://github.com/akmaier/agent-m) | F F C | – | – | 0.4 | – | – | 100% | 190 KB | 2 (+0) |
| [Derek-X-Wang/wefty](https://github.com/Derek-X-Wang/wefty) | F F A | 0 | 2,190 | 0.4 | 0% | 0% | 100% | 269 KB | 0 (+0) |
| [floor/teamcli](https://github.com/floor/teamcli) | F F B | – | – | 0.4 | – | – | 76% | 485 KB | 2 (+0) |
| [sinsan-develop/Anvil](https://github.com/sinsan-develop/Anvil) | F F D | – | – | 0.3 | – | – | – | 204 KB | 0 (+0) |
| [rafarc21/fleetflare](https://github.com/rafarc21/fleetflare) | F F B | 0 | 0 | 0.2 | 0% | 0% | 91% | 504 KB | 0 (+0) |
| [alfianisnan26/claudepilot](https://github.com/alfianisnan26/claudepilot) | F F C | – | – | 0.1 | – | – | 100% | 472 KB | 0 (+0) |
| [bajoicheg/g-cdc](https://github.com/bajoicheg/g-cdc) | F F D | – | – | 0.1 | – | – | 20% | 154 KB | 0 (+0) |
| [fontanierh/atelier](https://github.com/fontanierh/atelier) | F F D | – | – | 0.1 | – | – | 100% | 154 KB | 4 (+0) |
| [Gulliby-development/baked](https://github.com/Gulliby-development/baked) | F F B | – | – | 0.1 | – | – | 99% | 981 KB | 2 (+0) |
| [James3014/Nexus-new](https://github.com/James3014/Nexus-new) | F F B | – | – | 0.1 | – | – | 100% | 1,060 KB | 0 (+0) |
| [myungjoo/HIL-Claw](https://github.com/myungjoo/HIL-Claw) | F F B | 0 | 250 | 0.1 | 0% | 0% | 100% | 101 KB | 0 (+0) |
| [ShipfoxHQ/shipfox](https://github.com/ShipfoxHQ/shipfox) | F F B | – | – | 0.1 | – | – | 89% | 489 KB | 92 (+0) |
| [shuhei-suzuki/rururunx](https://github.com/shuhei-suzuki/rururunx) | F F C | 0 | 122 | 0.1 | 0% | 0% | 71% | 290 KB | 0 (+0) |
| [turbokast/mythhelm](https://github.com/turbokast/mythhelm) | F F B | – | – | 0.1 | – | – | 98% | 54 KB | 0 (+0) |
| [AnEntrypoint/rs-plugkit](https://github.com/AnEntrypoint/rs-plugkit) | F F E | – | – | 0.0 | – | – | 99% | 509 KB | 0 (+0) |
| [AviGopal/substrate](https://github.com/AviGopal/substrate) | F F C | 0 | 155 | 0.0 | 0% | 0% | 85% | 342 KB | 0 (+0) |
| [DraconDev/pi-goal-list-loop-audit](https://github.com/DraconDev/pi-goal-list-loop-audit) | F F C | 0 | 286 | 0.0 | 0% | 0% | 55% | 554 KB | 31 (+0) |
| [fabrig-ai/temper](https://github.com/fabrig-ai/temper) | F F D | 0 | 25,282 | 0.0 | 62% | 0% | – | 209 KB | 0 (+0) |
| [gvergnaud/bise](https://github.com/gvergnaud/bise) | F F C | 0 | 7 | 0.0 | 0% | 0% | 77% | 1,175 KB | 56 (+0) |
| [hisamekms/dagq](https://github.com/hisamekms/dagq) | F F D | – | – | 0.0 | – | – | 4% | 474 KB | 0 (+0) |
| [leshchenko1979/agent-factories](https://github.com/leshchenko1979/agent-factories) | F F D | 0 | 0 | 0.0 | – | – | – | 1,044 KB | 1 (+0) |
| [MoRen9527/TriMetaverse](https://github.com/MoRen9527/TriMetaverse) | F F D | 0 | 6,460 | 0.0 | 0% | 0% | 0% | 254 KB | 0 (+0) |
| [ottojung/viche](https://github.com/ottojung/viche) | F F D | 0 | 9,347 | 0.0 | 0% | 0% | 28% | 68 KB | 0 (+0) |
| [pullboard-dev/pullboard](https://github.com/pullboard-dev/pullboard) | F F D | 0 | 0 | 0.0 | 0% | 0% | – | 134 KB | 863 (+0) |
| [Round-Block/bisellium](https://github.com/Round-Block/bisellium) | F F A | – | – | 0.0 | – | – | 99% | 363 KB | 0 (+0) |
| [sase-org/sase](https://github.com/sase-org/sase) | F F C | – | – | 0.0 | 52% | 10% | 59% | 88 KB | 6 (+0) |
| [shep-pm/shep-kelpie](https://github.com/shep-pm/shep-kelpie) | F F C | – | – | 0.0 | – | – | 100% | 42 KB | 0 (+0) |
| [shine2lay/temper-ai](https://github.com/shine2lay/temper-ai) | F F A | – | – | 0.0 | – | – | 92% | 254 KB | 0 (+0) |
| [tamago2022/tamago-shinchoku](https://github.com/tamago2022/tamago-shinchoku) | F C E | – | – | 0.0 | 79% | 95% | 94% | 51,042 KB | 0 (+0) |
| [tampajohn/chug](https://github.com/tampajohn/chug) | F F D | 0 | 2 | 0.0 | 86% | 0% | – | 202 KB | 5 (+0) |
| [Tolkoton/claude-cli-config](https://github.com/Tolkoton/claude-cli-config) | F F D | 0 | 2,785 | 0.0 | 0% | 0% | – | 116 KB | 0 (+0) |
| [unxed/lunobot](https://github.com/unxed/lunobot) | F E C | 0 | 143 | 0.0 | 88% | 0% | 92% | 156 KB | 2 (+0) |
| [vilmire/adhdev](https://github.com/vilmire/adhdev) | F F C | 0 | 49 | 0.0 | 0% | 0% | 61% | 158 KB | 128 (+0) |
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
