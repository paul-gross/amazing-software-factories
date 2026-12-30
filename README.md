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
_295 repos, last measured 2026-12-30. Sorted by code lines on the median day. The [site](https://paul-gross.github.io/amazing-software-factories/) has the same data and sorts by anything._

### Assembly lines (295)

| Repository | Output · Autonomy · Discipline | Code lines/day | All lines/day | PRs/day | Night utilization | Day utilization | Main CI green | Largest file | Stars (week) |
|---|:-:|--:|--:|--:|--:|--:|--:|--:|--:|
| [jeong-sik/masc](https://github.com/jeong-sik/masc) | A B B | 217,180 | 314,291 | 260 | 87% | 54% | 100% | 2,294 KB | 5 (+0) |
| [GoogleCloudPlatform/scion](https://github.com/GoogleCloudPlatform/scion) | A D B | 96,354 | 100,996 | 72.1 | 65% | 56% | 94% | 7,294 KB | 2,265 (+1) |
| [sjawhar/legion](https://github.com/sjawhar/legion) | A C A | 71,140 | 100,410 | 24.2 | 78% | 60% | 92% | 225 KB | 8 (+0) |
| [OmniNode-ai/omnimarket](https://github.com/OmniNode-ai/omnimarket) | A C B | 60,358 | 65,288 | 72.7 | 73% | 21% | 90% | 377 KB | 2 (+0) |
| [rrnewton/agent-utils](https://github.com/rrnewton/agent-utils) | A E C | 54,347 | 83,697 | 1.2 | 58% | 4% | 65% | 5,798 KB | 3 (+0) |
| [atomantic/PortOS](https://github.com/atomantic/PortOS) | A F B | 52,916 | 74,084 | 127 | 41% | 15% | 98% | 149 KB | 80 (+1) |
| [cdknorow/coral](https://github.com/cdknorow/coral) | A D B | 45,551 | 51,954 | 0.2 | 60% | 21% | 97% | 140 KB | 81 (+14) |
| [itismyfield/AgentDesk](https://github.com/itismyfield/AgentDesk) | A C C | 42,674 | 83,176 | 68.4 | 77% | 36% | 97% | 218 KB | 11 (+0) |
| [sbluemin/fleet-harness](https://github.com/sbluemin/fleet-harness) | B F C | 39,879 | 71,193 | 49.0 | 28% | 12% | 100% | 810 KB | 18 (+0) |
| [michal-ciechan/Antiphon](https://github.com/michal-ciechan/Antiphon) | B E C | 39,629 | 144,914 | 0.1 | 58% | 30% | 50% | 647 KB | 1 (+0) |
| [compoundingtech/smalltalk](https://github.com/compoundingtech/smalltalk) | B C C | 39,145 | 134,200 | 66.1 | 78% | 50% | 61% | 1,742 KB | 4 (+0) |
| [craigoley/remudero](https://github.com/craigoley/remudero) | B B C | 35,974 | 46,318 | 126 | 82% | 28% | 100% | 5,251 KB | 0 (+0) |
| [mixpeek/amux](https://github.com/mixpeek/amux) | B E C | 32,072 | 47,692 | 0.7 | 57% | 15% | 75% | 6,401 KB | 603 (+0) |
| [hornjason/pai-harness](https://github.com/hornjason/pai-harness) | B F B | 30,140 | 39,726 | 28.2 | 39% | 5% | 97% | 597 KB | 0 (+0) |
| [deeeed/farmslot](https://github.com/deeeed/farmslot) | B E C | 29,472 | 38,780 | 26.2 | 47% | 32% | 88% | 3,196 KB | 6 (+0) |
| [hivecommons/hive](https://github.com/hivecommons/hive) | B D B | 29,467 | 42,513 | 142 | 64% | 57% | 92% | 8,689 KB | 110 (+0) |
| [chnlich/charlie-bot](https://github.com/chnlich/charlie-bot) | B B B | 27,541 | 50,580 | 75.4 | 82% | 14% | 91% | 358 KB | 9 (+0) |
| [ifdotpy/codex-studio](https://github.com/ifdotpy/codex-studio) | B D D | 27,437 | 116,913 | 14.7 | 69% | 49% | 6% | 246 KB | 4 (+0) |
| [yotamleo-org/Himmel](https://github.com/yotamleo-org/Himmel) | B E C | 27,267 | 33,172 | 0.0 | 40% | 49% | 95% | 391 KB | 16 (+0) |
| [bllshttng/fno](https://github.com/bllshttng/fno) | B D C | 26,047 | 37,585 | 41.7 | 66% | 38% | 96% | 546 KB | 2 (+0) |
| [Synapsium-Labs/ccrc-pwa](https://github.com/Synapsium-Labs/ccrc-pwa) | B C B | 25,909 | 44,353 | 37.2 | 79% | 60% | 96% | 904 KB | 6 (+0) |
| [jikig-ai/soleur](https://github.com/jikig-ai/soleur) | B F C | 25,385 | 49,191 | 18.5 | 29% | 29% | 96% | 561 KB | 23 (+0) |
| [preloop/preloop](https://github.com/preloop/preloop) | B D B | 24,939 | 42,263 | 21.9 | 67% | 8% | 99% | 681 KB | 106 (+0) |
| [bobmatnyc/trusty-tools](https://github.com/bobmatnyc/trusty-tools) | B D C | 24,736 | 37,994 | 36.5 | 65% | 23% | 100% | 629 KB | 24 (+0) |
| [kryptobaseddev/cleo](https://github.com/kryptobaseddev/cleo) | B B A | 23,278 | 34,920 | 20.3 | 85% | 56% | 99% | 363 KB | 161 (+0) |
| [bllshttng/footnote](https://github.com/bllshttng/footnote) | B C B | 22,596 | 27,897 | 44.1 | 77% | 40% | 97% | 552 KB | 2 (+0) |
| [Claudfather/Claudlobby](https://github.com/Claudfather/Claudlobby) | B D B | 22,568 | 33,532 | 24.9 | 68% | 2% | 100% | 441 KB | 0 (+0) |
| [natepiano/claude_commands](https://github.com/natepiano/claude_commands) | B E D | 21,905 | 49,365 | 0.0 | 48% | 60% | – | 575 KB | 2 (+0) |
| [alexec/Agents](https://github.com/alexec/Agents) | B E D | 21,849 | 36,813 | 64.4 | 50% | 54% | 81% | 20,146 KB | 1 (+0) |
| [alexwaumann/code-foundry](https://github.com/alexwaumann/code-foundry) | B E C | 21,790 | 50,906 | 23.8 | 69% | 0% | 65% | 358 KB | 0 (+0) |
| [loopx-project/loopx](https://github.com/loopx-project/loopx) | B F B | 21,280 | 36,740 | 90.3 | 37% | 28% | 94% | 2,374 KB | 6,909 (-1) |
| [leodearden/dark-factory](https://github.com/leodearden/dark-factory) | B C D | 20,832 | 26,427 | 0.0 | 77% | 38% | – | 1,039 KB | 2 (+0) |
| [zajca/pohunek](https://github.com/zajca/pohunek) | B E B | 20,443 | 23,084 | 7.0 | 61% | 0% | 91% | 1,236 KB | 11 (+0) |
| [Volpestyle/clankie](https://github.com/Volpestyle/clankie) | B E C | 20,322 | 73,258 | 19.2 | 57% | 9% | 69% | 318 KB | 1 (+0) |
| [MeloMar-IT/spaghetti-code-foundry](https://github.com/MeloMar-IT/spaghetti-code-foundry) | C B B | 19,439 | 24,644 | 7.0 | 81% | 56% | 73% | 611 KB | 0 (+0) |
| [TheCrimsonKing92/mcg-agent-orchestrator](https://github.com/TheCrimsonKing92/mcg-agent-orchestrator) | C B D | 18,738 | 19,738 | 0.0 | 84% | 37% | – | 203 KB | 0 (+0) |
| [martinambrus/haive](https://github.com/martinambrus/haive) | C C A | 18,299 | 25,322 | 13.4 | 90% | 0% | 95% | 298 KB | 5 (+0) |
| [HiromiShikata/npm-cli-github-issue-tower-defence-management](https://github.com/HiromiShikata/npm-cli-github-issue-tower-defence-management) | C C A | 17,134 | 22,859 | 17.0 | 78% | 44% | 94% | 207 KB | 0 (+0) |
| [Latand/delegatus](https://github.com/Latand/delegatus) | C D B | 16,877 | 57,444 | 15.9 | 61% | 23% | 98% | 1,486 KB | 46 (+0) |
| [smithersai/smithers](https://github.com/smithersai/smithers) | C E B | 16,809 | 23,611 | 1.2 | 55% | 42% | 86% | 5,368 KB | 472 (+0) |
| [swarmgraph/yoyodyne](https://github.com/swarmgraph/yoyodyne) | C E B | 16,750 | 22,216 | 93.7 | 88% | 20% | 99% | 715 KB | 1 (+0) |
| [megamen32/agent-herder](https://github.com/megamen32/agent-herder) | C B C | 16,460 | 20,625 | 46.5 | 81% | 5% | 96% | 6,837 KB | 1 (+0) |
| [xianxu/ariadne](https://github.com/xianxu/ariadne) | C B D | 16,324 | 43,706 | 0.0 | 86% | 66% | – | 102 KB | 0 (+0) |
| [vantt/forgent](https://github.com/vantt/forgent) | C F D | 16,020 | 49,680 | 0.0 | 39% | 44% | 22% | 449 KB | 0 (+0) |
| [intellibitz/susi](https://github.com/intellibitz/susi) | C E C | 14,808 | 62,016 | 30.6 | 45% | 12% | 62% | 65 KB | 3 (+0) |
| [Eden-Sun/agents-manager](https://github.com/Eden-Sun/agents-manager) | C C A | 14,721 | 22,209 | 2.9 | 76% | 11% | 86% | 253 KB | 2 (+0) |
| [BlackBeltTechnology/pi-agent-dashboard](https://github.com/BlackBeltTechnology/pi-agent-dashboard) | C E B | 14,556 | 30,491 | 6.1 | 42% | 30% | 89% | 3,327 KB | 374 (+2) |
| [crewship-ai/crewship](https://github.com/crewship-ai/crewship) | C F B | 14,486 | 81,154 | 8.2 | 60% | 12% | 98% | 329 KB | 7 (+0) |
| [dmlguq456/hearting](https://github.com/dmlguq456/hearting) | C E C | 14,251 | 20,544 | 32.7 | 51% | 10% | 99% | 640 KB | 10 (+0) |
| [tkadauke/syrus](https://github.com/tkadauke/syrus) | C C A | 14,230 | 28,163 | 6.6 | 79% | 28% | 85% | 298 KB | 12 (+0) |
| [rjmurillo/ai-agents](https://github.com/rjmurillo/ai-agents) | C F B | 13,473 | 53,378 | 15.5 | 86% | 0% | 98% | 1,129 KB | 53 (+1) |
| [fmogensen/ASF](https://github.com/fmogensen/ASF) | C E C | 13,417 | 35,815 | 55.1 | 44% | 17% | 98% | 325 KB | 3 (+0) |
| [ticoteam/tico](https://github.com/ticoteam/tico) | C E B | 13,349 | 22,517 | 51.6 | 42% | 6% | 99% | 428 KB | 1 (+0) |
| [euron8/ai-dlc](https://github.com/euron8/ai-dlc) | C D D | 13,169 | 84,749 | 8.1 | 63% | 0% | 100% | 90 KB | 0 (+0) |
| [yotamleo/Himmel](https://github.com/yotamleo/Himmel) | C C C | 13,125 | 20,524 | 68.5 | 72% | 67% | 100% | 4,357 KB | 15 (+0) |
| [AndrewDryga/coop](https://github.com/AndrewDryga/coop) | C E B | 13,117 | 26,179 | 0.1 | 41% | 35% | 90% | 870 KB | 101 (+0) |
| [thewoolleyman/livespec-orchestrator-beads-fabro](https://github.com/thewoolleyman/livespec-orchestrator-beads-fabro) | C B A | 12,909 | 217,522 | 61.1 | 90% | 42% | 100% | 158 KB | 0 (+0) |
| [shubhodeep1/coding-workflows](https://github.com/shubhodeep1/coding-workflows) | C D B | 12,693 | 16,476 | 44.5 | 61% | 30% | 100% | 1,623 KB | 2 (+0) |
| [kuhlman-labs/fishhawk](https://github.com/kuhlman-labs/fishhawk) | C F B | 11,948 | 14,508 | 8.8 | 29% | 0% | 91% | 807 KB | 9 (+0) |
| [developmentconexus-ops/conexus](https://github.com/developmentconexus-ops/conexus) | C E B | 11,943 | 83,536 | 19.1 | 42% | 8% | 84% | 41 KB | 0 (+0) |
| [dimipaun/fugaro](https://github.com/dimipaun/fugaro) | C F A | 11,856 | 17,331 | 78.8 | 60% | 24% | 90% | 430 KB | 1 (+0) |
| [ShiftLead/shiftlead](https://github.com/ShiftLead/shiftlead) | C F B | 11,756 | 20,096 | 0.0 | 67% | 12% | 97% | 1,046 KB | 0 (+0) |
| [ThomasMichon/copilot-extensions](https://github.com/ThomasMichon/copilot-extensions) | C C D | 11,678 | 53,518 | 70.4 | 77% | 55% | 58% | 318 KB | 4 (+0) |
| [subgentic/coral](https://github.com/subgentic/coral) | C C B | 11,396 | 13,825 | 0.0 | 72% | 58% | 88% | 268 KB | 137 (+0) |
| [Richards-LLC/cassy](https://github.com/Richards-LLC/cassy) | C F C | 11,280 | 24,516 | 10.8 | 52% | 0% | 95% | 2,284 KB | 0 (+0) |
| [Yeachan-Heo/oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode) | C F B | 11,192 | 54,690 | 32.9 | 36% | 2% | 93% | 14,065 KB | 41,466 (+16) |
| [rimio-ai/rimz](https://github.com/rimio-ai/rimz) | C F C | 10,876 | 21,962 | 15.1 | 43% | 0% | 96% | 644 KB | 39 (+0) |
| [Jason-Vaughan/TangleClaw](https://github.com/Jason-Vaughan/TangleClaw) | C E B | 10,722 | 19,428 | 14.8 | 72% | 32% | 100% | 1,113 KB | 15 (+0) |
| [JosiahAllard/Agentic-Project_Manager-Kit](https://github.com/JosiahAllard/Agentic-Project_Manager-Kit) | C B D | 10,464 | 18,086 | 0.0 | 84% | 11% | – | 443 KB | 0 |
| [schiste/Aethyme](https://github.com/schiste/Aethyme) | C E C | 10,457 | 98,734 | 21.0 | 56% | 0% | 97% | 307 KB | 0 (+0) |
| [mobasak/fabrik](https://github.com/mobasak/fabrik) | D F C | 9,648 | 40,290 | 0.0 | 40% | 25% | 100% | 550 KB | 1 (+0) |
| [yeetsoft/hatch](https://github.com/yeetsoft/hatch) | D F B | 9,333 | 76,350 | 33.5 | 48% | 0% | 91% | 649 KB | 1 (+0) |
| [platform-q-ai/quecto](https://github.com/platform-q-ai/quecto) | D D C | 9,286 | 14,960 | 9.0 | 68% | 5% | 100% | 49 KB | 3 (+0) |
| [diy-agent/diy](https://github.com/diy-agent/diy) | D F C | 9,111 | 14,749 | 22.1 | 18% | 37% | 97% | 361 KB | 0 (+0) |
| [mrinaldi2/gravity](https://github.com/mrinaldi2/gravity) | D E D | 9,059 | 11,177 | 0.3 | 68% | 0% | 30% | 17 KB | 0 (+0) |
| [apiad/aegis](https://github.com/apiad/aegis) | D C B | 9,043 | 10,188 | 10.6 | 78% | 4% | 72% | 343 KB | 22 (+0) |
| [Small-Tale/hotsheet2](https://github.com/Small-Tale/hotsheet2) | D F B | 8,780 | 58,820 | 0.0 | 63% | 0% | 79% | 572 KB | 0 (+0) |
| [medici-finance/assay](https://github.com/medici-finance/assay) | D F A | 8,042 | 41,157 | 22.8 | 41% | 10% | 100% | 243 KB | 7 (+0) |
| [Sfaiug/agentkit](https://github.com/Sfaiug/agentkit) | D C C | 7,924 | 10,715 | 64.4 | 87% | 5% | 100% | 677 KB | 3 (+0) |
| [ztrange/veri](https://github.com/ztrange/veri) | D B B | 7,891 | 21,665 | 26.8 | 86% | 12% | 97% | 41 KB | 0 (+0) |
| [taneliang/farcooler](https://github.com/taneliang/farcooler) | D F C | 7,867 | 18,725 | 0.0 | 76% | 0% | 72% | 590 KB | 1 (+0) |
| [arul28/ADE](https://github.com/arul28/ADE) | D F C | 7,543 | 11,184 | 17.2 | 32% | 14% | 99% | 8,727 KB | 147 (+0) |
| [beadhive/beadhive](https://github.com/beadhive/beadhive) | D E D | 7,439 | 35,051 | 0.0 | 50% | 8% | 37% | 1,804 KB | 35 (+0) |
| [asklokesh/loki-mode](https://github.com/asklokesh/loki-mode) | D F C | 7,063 | 43,386 | 0.0 | 26% | 0% | 98% | 341 KB | 1,141 (+0) |
| [kamilkreiser/Wednesday](https://github.com/kamilkreiser/Wednesday) | D F F | 7,042 | 144,587 | 0.0 | 75% | 9% | – | 20,740 KB | 0 (+0) |
| [CartagoGit/DelendAI](https://github.com/CartagoGit/DelendAI) | D C A | 6,986 | 12,743 | 61.0 | 74% | 0% | 100% | 59 KB | 1 (+0) |
| [tdduydev/xdev-hive](https://github.com/tdduydev/xdev-hive) | D F B | 6,903 | 84,844 | 21.0 | 1% | 0% | 84% | 213 KB | 0 (+0) |
| [ijun17/centralu](https://github.com/ijun17/centralu) | D E B | 6,735 | 14,066 | 10.9 | 83% | 4% | 97% | 753 KB | 1 (+0) |
| [devbasex/ai-plugins](https://github.com/devbasex/ai-plugins) | D C B | 6,538 | 15,542 | 48.5 | 92% | 16% | 100% | 99 KB | 1 (+0) |
| [mindattic/MindAttic.Orchestrator](https://github.com/mindattic/MindAttic.Orchestrator) | D F D | 6,487 | 12,073 | 0.0 | 56% | 0% | 0% | 403 KB | 0 (+0) |
| [minhtri2710/munsu](https://github.com/minhtri2710/munsu) | D E D | 6,378 | 18,466 | 0.0 | 42% | 19% | 0% | 267 KB | 1 (+0) |
| [ldecorps/swarmforgevc](https://github.com/ldecorps/swarmforgevc) | D D C | 6,353 | 18,397 | 0.0 | 70% | 13% | 100% | 226 KB | 1 (+0) |
| [agent-sh/tower-crane](https://github.com/agent-sh/tower-crane) | D B B | 6,309 | 8,397 | 16.1 | 83% | 22% | 100% | 151 KB | 0 (+0) |
| [Johnprempeh2/gs-agentic-manager](https://github.com/Johnprempeh2/gs-agentic-manager) | D E B | 6,117 | 8,670 | 17.9 | 44% | 12% | 96% | 1,457 KB | 0 (+0) |
| [VargaFoundation/choregos](https://github.com/VargaFoundation/choregos) | D F B | 5,901 | 24,640 | 27.6 | 33% | 0% | 76% | 270 KB | 0 (+0) |
| [hurttlocker/o8](https://github.com/hurttlocker/o8) | D F C | 5,606 | 7,216 | 21.0 | 40% | 24% | 59% | 388 KB | 20 (+0) |
| [picoduck/wollipog](https://github.com/picoduck/wollipog) | D E B | 5,436 | 9,246 | 11.7 | 57% | 8% | 100% | 2,070 KB | 3 (+0) |
| [SocialGouv/iterion](https://github.com/SocialGouv/iterion) | D F C | 5,009 | 27,289 | 14.5 | 0% | 6% | 87% | 697 KB | 20 (+0) |
| [genaforvena/mishe-tauftauf](https://github.com/genaforvena/mishe-tauftauf) | E B A | 4,998 | 7,276 | 0.0 | 85% | 72% | 100% | 467 KB | 6 (+0) |
| [stranske/Workflows](https://github.com/stranske/Workflows) | E E B | 4,938 | 8,891 | 13.4 | 64% | 0% | 100% | 395 KB | 1 (+0) |
| [volkb79-2/vbpub](https://github.com/volkb79-2/vbpub) | E F D | 4,812 | 11,485 | 0.0 | 30% | 0% | – | 1,269 KB | 0 (+0) |
| [teststuffstash/homelab](https://github.com/teststuffstash/homelab) | E C C | 4,792 | 17,723 | 37.0 | 73% | 10% | 98% | 614 KB | 0 (+0) |
| [Kangentic/kangentic](https://github.com/Kangentic/kangentic) | E F B | 4,767 | 5,958 | 9.5 | 30% | 0% | 100% | 649 KB | 174 (+1) |
| [sleep2agi/agent-network](https://github.com/sleep2agi/agent-network) | E F B | 4,529 | 9,791 | 22.7 | 62% | 5% | 92% | 1,033 KB | 137 (+0) |
| [cryptob1/graphyard](https://github.com/cryptob1/graphyard) | E E C | 4,464 | 7,743 | 0.0 | 57% | 38% | 73% | 138 KB | 1 (+0) |
| [paul-gross/blizzard](https://github.com/paul-gross/blizzard) | E F C | 4,435 | 16,462 | 13.5 | 54% | 5% | 60% | 159 KB | 7 (+0) |
| [nedschorus/nedschorus](https://github.com/nedschorus/nedschorus) | E C D | 4,431 | 8,082 | 66.4 | 82% | 20% | – | 294 KB | 3 (+0) |
| [pmark/arcadia](https://github.com/pmark/arcadia) | E F A | 4,394 | 6,946 | 16.3 | 29% | 0% | 95% | 337 KB | 1 (+0) |
| [taskqorg/taskq](https://github.com/taskqorg/taskq) | E C C | 4,306 | 50,938 | 31.0 | 75% | 0% | 95% | 538 KB | 0 (+0) |
| [stranske/Orchestrator](https://github.com/stranske/Orchestrator) | E C B | 4,077 | 6,158 | 15.5 | 73% | 6% | 100% | 513 KB | 0 (+0) |
| [joemooney/aida](https://github.com/joemooney/aida) | E B B | 3,953 | 4,103 | 34.9 | 89% | 33% | 99% | 646 KB | 8 (+0) |
| [qiangli/yoke](https://github.com/qiangli/yoke) | E F D | 3,822 | 10,018 | 0.1 | 26% | 2% | 0% | 623 KB | 1 (+0) |
| [pom11/hscc](https://github.com/pom11/hscc) | E F C | 3,757 | 5,378 | 7.9 | 38% | 10% | 63% | 424 KB | 8 (+0) |
| [hcipengm/cogneva](https://github.com/hcipengm/cogneva) | E F D | 3,746 | 8,949 | 0.0 | 25% | 54% | 21% | 1,657 KB | 39 (+0) |
| [digitaldrywood/detent](https://github.com/digitaldrywood/detent) | E F D | 3,348 | 2,875 | 3.5 | 33% | 12% | 25% | 312 KB | 20 (+0) |
| [dronrider/devkit](https://github.com/dronrider/devkit) | E F D | 3,302 | 58,955 | 0.0 | 0% | 3% | 0% | 1,322 KB | 0 (+0) |
| [jacobhausler/hermes-workflows](https://github.com/jacobhausler/hermes-workflows) | E E C | 3,170 | 4,817 | 8.0 | 55% | 9% | 100% | 1,169 KB | 12 (+0) |
| [integry/propr](https://github.com/integry/propr) | E F B | 3,077 | 8,387 | 15.4 | 27% | 0% | 100% | 4,314 KB | 64 (+2) |
| [rxm7706/local-recipes](https://github.com/rxm7706/local-recipes) | E F B | 2,991 | 63,604 | 1.9 | 70% | 0% | 99% | 907 KB | 0 (+0) |
| [platypeeps/sd-ai-command-pack](https://github.com/platypeeps/sd-ai-command-pack) | E E C | 2,935 | 3,350 | 14.1 | 59% | 41% | 100% | 252 KB | 1 (+0) |
| [scbrown/shantytown](https://github.com/scbrown/shantytown) | E F B | 2,866 | 3,948 | 8.9 | 72% | 0% | 100% | 716 KB | 0 (+0) |
| [JKershaw/LinearViewer](https://github.com/JKershaw/LinearViewer) | E F B | 2,710 | 12,311 | 9.6 | 26% | 0% | 100% | 1,182 KB | 2 (+0) |
| [andromarces/agent-loops](https://github.com/andromarces/agent-loops) | E E D | 2,698 | 12,927 | 12.6 | 69% | 0% | – | 143 KB | 3 (+0) |
| [knacklabs/symphony-forge](https://github.com/knacklabs/symphony-forge) | E F C | 2,609 | 7,048 | 16.6 | 34% | 53% | 55% | 540 KB | 12 (+0) |
| [perfectuser21/cecelia](https://github.com/perfectuser21/cecelia) | E E B | 2,605 | 6,261 | 13.5 | 55% | 14% | 94% | 151 KB | 0 (+0) |
| [manaty/ameesh](https://github.com/manaty/ameesh) | E E B | 2,576 | 4,491 | 16.6 | 47% | 19% | 96% | 1,230 KB | 0 (+0) |
| [noahdgrant/nightshift](https://github.com/noahdgrant/nightshift) | E F C | 2,519 | 9,656 | 6.9 | 50% | 0% | 99% | 132 KB | 1 (+0) |
| [cLazyZombie/aaa](https://github.com/cLazyZombie/aaa) | E F C | 2,456 | 2,800 | 0.0 | 43% | 0% | 65% | 159 KB | 0 (+0) |
| [SimulatorLife/AutoDev](https://github.com/SimulatorLife/AutoDev) | E F D | 2,385 | 12,703 | 0.2 | 62% | 0% | 29% | 1,262 KB | 1 (+0) |
| [Amit-Roy/agent-console](https://github.com/Amit-Roy/agent-console) | E F B | 2,357 | 11,336 | 9.1 | 66% | 0% | 86% | 680 KB | 1 (+0) |
| [zeyxx/CYNIC](https://github.com/zeyxx/CYNIC) | E E C | 2,271 | 3,736 | 1.3 | 41% | 0% | 76% | 83 KB | 1 (+0) |
| [thoerwink8/fleet-dao](https://github.com/thoerwink8/fleet-dao) | E F B | 2,234 | 5,433 | 12.0 | 38% | 0% | 71% | 169 KB | 2 (+0) |
| [Egoushka/chargehand](https://github.com/Egoushka/chargehand) | E F A | 2,095 | 2,817 | 9.9 | 38% | 0% | 94% | 83 KB | 1 (+0) |
| [ArcavenAE/marvel](https://github.com/ArcavenAE/marvel) | E F B | 1,936 | 3,604 | 5.7 | 43% | 0% | 99% | 175 KB | 1 (+0) |
| [sinsan-develop/Anvil](https://github.com/sinsan-develop/Anvil) | E F D | 1,933 | 26,316 | 0.0 | 71% | 0% | – | 222 KB | 0 (+0) |
| [5throck/ai-workspace-standards](https://github.com/5throck/ai-workspace-standards) | E C B | 1,872 | 152,948 | 16.6 | 76% | 33% | 81% | 2,794 KB | 30 (+0) |
| [thefrederiksen/devthrottle](https://github.com/thefrederiksen/devthrottle) | E F D | 1,789 | 33,186 | 23.4 | 56% | 6% | 50% | 3,082 KB | 110 (+0) |
| [Cheekyfellastef/stephan-os](https://github.com/Cheekyfellastef/stephan-os) | E F B | 1,764 | 9,508 | 6.2 | 6% | 0% | 98% | 660 KB | 0 (+0) |
| [xiechimon/pacman](https://github.com/xiechimon/pacman) | E F A | 1,762 | 7,082 | 24.2 | 27% | 0% | 93% | 121 KB | 3 (+0) |
| [TrebuchetDynamics/autowork](https://github.com/TrebuchetDynamics/autowork) | E F D | 1,741 | 10,006 | 0.0 | 17% | 7% | 0% | 535 KB | 1 (+0) |
| [lukemcqueen/hermes-cortex](https://github.com/lukemcqueen/hermes-cortex) | E F D | 1,649 | 4,309 | 0.0 | 47% | 15% | 0% | 474 KB | 4 (+0) |
| [8007342/tillandsias](https://github.com/8007342/tillandsias) | E F E | 1,624 | 4,620 | 35.3 | 67% | 8% | 76% | 1,934 KB | 6 (+0) |
| [griffinwork40/agent-afk](https://github.com/griffinwork40/agent-afk) | E F A | 1,561 | 2,044 | 16.7 | 0% | 0% | 100% | 67 KB | 71 (+0) |
| [verkyyi/claude-fleet](https://github.com/verkyyi/claude-fleet) | E F C | 1,553 | 3,654 | 13.5 | 21% | 0% | 98% | 660 KB | 2 (+0) |
| [jordansmall/spindrift](https://github.com/jordansmall/spindrift) | E F B | 1,469 | 3,852 | 14.8 | 65% | 0% | 76% | 104 KB | 5 (+0) |
| [modu-ai/moai-adk](https://github.com/modu-ai/moai-adk) | E F C | 1,468 | 2,910 | 0.4 | 25% | 0% | 85% | 401 KB | 1,285 (+0) |
| [gilcambe/nexia](https://github.com/gilcambe/nexia) | E F C | 1,439 | 1,746 | 6.7 | 46% | 16% | 100% | 512 KB | 0 (+0) |
| [handline-dev/handline](https://github.com/handline-dev/handline) | E F A | 1,434 | 11,329 | 28.2 | 48% | 5% | 99% | 46 KB | 0 (+0) |
| [argszero/emrg](https://github.com/argszero/emrg) | E F B | 1,377 | 2,335 | 5.8 | 0% | 0% | 97% | 641 KB | 16 (+0) |
| [gbvraju/agk](https://github.com/gbvraju/agk) | E C A | 1,333 | 2,782 | 6.9 | 73% | 32% | 97% | 302 KB | 1 (+0) |
| [laceyenterprises/adversarial-review](https://github.com/laceyenterprises/adversarial-review) | E E B | 1,257 | 2,486 | 10.7 | 71% | 25% | 90% | 457 KB | 1 (+0) |
| [stabem/GraphHelm](https://github.com/stabem/GraphHelm) | E F D | 1,235 | 2,955 | 3.4 | 37% | 0% | – | 455 KB | 1 (+0) |
| [wwind123/coding-review-agent-loop](https://github.com/wwind123/coding-review-agent-loop) | E F B | 1,204 | 1,053 | 1.1 | 0% | 0% | 100% | 570 KB | 13 (+0) |
| [dreadnought-foundry/bureau-pipeline](https://github.com/dreadnought-foundry/bureau-pipeline) | E F B | 1,186 | 6,493 | 13.3 | 36% | 0% | 100% | 1,280 KB | 0 (+0) |
| [daintreehq/daintree](https://github.com/daintreehq/daintree) | E F A | 1,041 | 3,179 | 5.1 | 61% | 0% | 97% | 437 KB | 94 (+0) |
| [BlueTeam-OU/agent-fabric](https://github.com/BlueTeam-OU/agent-fabric) | E F C | 1,034 | 1,929 | 7.7 | 37% | 20% | 98% | 228 KB | 1 (+0) |
| [fullsend-ai/fullsend](https://github.com/fullsend-ai/fullsend) | E F B | 1,029 | 1,679 | 10.2 | 26% | 0% | 93% | 446 KB | 201 (+2) |
| [martin-beck/agent-workflow-coordinator](https://github.com/martin-beck/agent-workflow-coordinator) | F F C | 889 | 1,966 | 1.1 | 43% | 0% | 94% | 194 KB | 0 (+0) |
| [ptr727/ProjectTemplate](https://github.com/ptr727/ProjectTemplate) | F F B | 884 | 2,114 | 13.5 | 0% | 12% | 100% | 134 KB | 1 (+0) |
| [popcre/ai-devops](https://github.com/popcre/ai-devops) | F F B | 800 | 2,740 | 22.6 | 25% | 7% | 100% | 126 KB | 0 (+0) |
| [cristiangirlea/harness](https://github.com/cristiangirlea/harness) | F F B | 770 | 1,710 | 3.4 | 34% | 0% | 97% | 59 KB | 7 (+0) |
| [vtmocanu/uzi](https://github.com/vtmocanu/uzi) | F F B | 758 | 1,986 | 9.0 | 0% | 18% | 97% | 2,296 KB | 264 (+1) |
| [takecchi/alteroid](https://github.com/takecchi/alteroid) | F F A | 690 | 3,189 | 4.1 | 50% | 0% | 98% | 383 KB | 1 (+0) |
| [charlieanna/autocode](https://github.com/charlieanna/autocode) | F F C | 676 | 680 | 9.7 | 61% | 0% | 97% | 169 KB | 1 (+0) |
| [rjwalters/loom](https://github.com/rjwalters/loom) | F F C | 593 | 1,815 | 23.7 | 48% | 0% | 99% | 705 KB | 13 (+0) |
| [Sharper-Flow/concord](https://github.com/Sharper-Flow/concord) | F F A | 522 | 2,497 | 5.2 | 18% | 0% | 100% | 227 KB | 2 (+0) |
| [nikhilsoman/synlynk](https://github.com/nikhilsoman/synlynk) | F F B | 520 | 2,969 | 13.8 | 67% | 0% | 89% | 306 KB | 1 (+0) |
| [repairman29/chump](https://github.com/repairman29/chump) | F F E | 482 | 3,337 | 13.9 | 0% | 0% | 100% | 722 KB | 0 (+0) |
| [yogata/agent-dev-flow](https://github.com/yogata/agent-dev-flow) | F F C | 434 | 4,080 | 5.6 | 0% | 0% | 100% | 100 KB | 0 (+0) |
| [JacobStephens2/thirdshift](https://github.com/JacobStephens2/thirdshift) | F F B | 399 | 2,148 | 5.5 | 10% | 18% | 100% | 688 KB | 6 (+0) |
| [nexus-substrate/nexus-agents](https://github.com/nexus-substrate/nexus-agents) | F F A | 344 | 1,975 | 1.7 | 17% | 0% | 100% | 127 KB | 27 (+0) |
| [a3ka/dev-harness](https://github.com/a3ka/dev-harness) | F F E | 326 | 38,861 | 10.4 | 61% | 0% | 58% | 192 KB | 0 (+0) |
| [serious-alchemy/arbiter](https://github.com/serious-alchemy/arbiter) | F F B | 244 | 895 | 9.4 | 0% | 0% | 90% | 459 KB | 0 (+0) |
| [KelpCoin/DreamLedger](https://github.com/KelpCoin/DreamLedger) | F F E | 238 | 1,363 | 3.8 | 11% | 0% | 21% | 115 KB | 0 (+0) |
| [kurone-kito/idd-skill](https://github.com/kurone-kito/idd-skill) | F F E | 222 | 2,214 | 5.8 | 51% | 0% | 85% | 657 KB | 12 (+0) |
| [Userfrom1995/RandomLabs](https://github.com/Userfrom1995/RandomLabs) | F F C | 216 | 465 | 0.6 | 0% | 47% | 90% | 3,845 KB | 1 (+0) |
| [ShiroDoromoto/amenbo](https://github.com/ShiroDoromoto/amenbo) | F F C | 207 | 2,978 | 9.2 | 22% | 0% | 99% | 1,043 KB | 3 (+0) |
| [rafalpodles/board-planner](https://github.com/rafalpodles/board-planner) | F F C | 200 | 2,500 | 2.6 | 0% | 0% | 74% | 106 KB | 4 (+0) |
| [mssoka/gru-command](https://github.com/mssoka/gru-command) | F F B | 187 | 3,370 | 4.4 | 7% | 0% | 82% | 1,042 KB | 0 (+0) |
| [shuhei-suzuki/rururunx](https://github.com/shuhei-suzuki/rururunx) | F F C | 167 | 605 | 0.6 | 15% | 0% | 78% | 290 KB | 0 (+0) |
| [AnEntrypoint/gm](https://github.com/AnEntrypoint/gm) | F F E | 103 | 596 | 0.0 | 62% | 0% | 88% | 209 KB | 2 (+0) |
| [djimit/djimitflo](https://github.com/djimit/djimitflo) | F F A | 61 | 607 | 3.0 | 0% | 0% | 100% | 386 KB | 2 (+0) |
| [leshchenko1979/opencrabs-dev-factory](https://github.com/leshchenko1979/opencrabs-dev-factory) | F F D | 42 | 797 | 0.3 | 0% | 0% | – | 181 KB | 0 (+0) |
| [cbusillo/codex-skills](https://github.com/cbusillo/codex-skills) | F F C | 34 | 93 | 0.8 | 0% | 0% | 100% | 598 KB | 5 (+0) |
| [curie-eng/curie](https://github.com/curie-eng/curie) | F F B | 26 | 16,876 | 10.0 | 38% | 0% | 99% | 951 KB | 54 (+0) |
| [drmoisan/drm-copilot](https://github.com/drmoisan/drm-copilot) | F F C | 22 | 16,416 | 2.6 | 11% | 0% | 99% | 24 KB | 0 (+0) |
| [Minntooos/Compounding-Loop](https://github.com/Minntooos/Compounding-Loop) | F F B | 17 | 3,424 | 0.0 | 54% | 0% | 96% | 70 KB | 0 (+0) |
| [automagik-dev/genie](https://github.com/automagik-dev/genie) | F F A | 15 | 2,553 | 2.4 | 18% | 0% | 88% | 151 KB | 351 (+0) |
| [dmz006/datawatch](https://github.com/dmz006/datawatch) | F F B | 5 | 3,451 | 0.0 | 45% | 0% | 88% | 4,297 KB | 7 (+0) |
| [Agrim-Intelligence/sigma](https://github.com/Agrim-Intelligence/sigma) | F F B | 1 | 8,989 | 4.5 | 31% | 0% | 96% | 790 KB | 2 (+0) |
| [GCamposGit/DarkFactory](https://github.com/GCamposGit/DarkFactory) | F F B | 1 | 3,288 | 1.6 | 0% | 0% | 93% | 1,116 KB | 0 (+0) |
| [constellation-works/orbit](https://github.com/constellation-works/orbit) | F E A | – | – | 149 | 49% | 33% | 100% | 419 KB | 25 (+0) |
| [goat-si/goat](https://github.com/goat-si/goat) | F D D | – | – | 105 | 63% | 54% | – | 3,196 KB | 227 (+2) |
| [code-yeongyu/oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent) | F C B | – | – | 52.2 | 74% | 51% | 100% | 1,566 KB | 71,673 (+9) |
| [razzant/ouroboros](https://github.com/razzant/ouroboros) | F F B | 0 | 3,648 | 50.9 | 0% | 0% | 100% | 655 KB | 1,861 (+4) |
| [songsid/AgEnD](https://github.com/songsid/AgEnD) | F F B | – | – | 47.1 | 0% | 0% | 100% | 1,452 KB | 9 (+0) |
| [akiojin/gwt](https://github.com/akiojin/gwt) | F F B | 0 | 0 | 44.6 | 25% | 77% | 100% | 2,888 KB | 5 (+0) |
| [coleam00/Archon](https://github.com/coleam00/Archon) | F F A | 0 | 11,354 | 35.5 | 47% | 0% | 100% | 51 KB | 24,232 (+6) |
| [purlis/purlis](https://github.com/purlis/purlis) | F D B | – | – | 27.2 | 67% | 60% | 95% | 1,141 KB | 12 (+0) |
| [coreplanelabs/switchboard](https://github.com/coreplanelabs/switchboard) | F F B | – | – | 20.6 | – | – | 99% | 884 KB | 5 (+0) |
| [l4ci/rota](https://github.com/l4ci/rota) | F F B | 0 | 2,164 | 20.4 | 0% | 0% | 74% | 68 KB | 4 (+0) |
| [favcrm/cadence](https://github.com/favcrm/cadence) | F F C | 0 | 4,220 | 18.8 | 6% | 0% | 100% | 562 KB | 1 (+0) |
| [nateprich-projects/command-center](https://github.com/nateprich-projects/command-center) | F F B | – | – | 18.2 | 14% | 0% | 99% | 1,120 KB | 0 (+0) |
| [Zennay/zCloud](https://github.com/Zennay/zCloud) | F F D | 0 | 0 | 16.2 | 10% | 0% | 12% | 279 KB | 0 (+0) |
| [PASAKON/Agents-Core](https://github.com/PASAKON/Agents-Core) | F D D | – | – | 13.9 | 61% | 1% | 0% | 321 KB | 0 (+0) |
| [FairladyZ625/harness-anything](https://github.com/FairladyZ625/harness-anything) | F F C | 0 | 515 | 13.8 | 0% | 0% | 100% | 103 KB | 236 (+0) |
| [henningfutrell/hopper](https://github.com/henningfutrell/hopper) | F F D | 0 | 760 | 12.1 | 0% | 0% | 16% | 144 KB | 1 (+0) |
| [gastownhall/gascity](https://github.com/gastownhall/gascity) | F E B | – | – | 11.7 | 53% | 8% | 91% | 2,329 KB | 1,734 (+8) |
| [Consiliency/agent-harness](https://github.com/Consiliency/agent-harness) | F F B | 0 | 3,607 | 11.0 | 36% | 0% | 98% | 1,510 KB | 1 (+0) |
| [Simple-With-Us/BotFleet](https://github.com/Simple-With-Us/BotFleet) | F F B | – | – | 10.2 | 0% | 0% | 95% | 1,135 KB | 4 (+0) |
| [benmarte/talos](https://github.com/benmarte/talos) | F F B | 0 | 7,127 | 9.9 | 44% | 0% | 100% | 882 KB | 6 (+0) |
| [gustavomhss/hugr-orchestra](https://github.com/gustavomhss/hugr-orchestra) | F F B | – | – | 9.9 | 0% | 0% | 99% | 207 KB | 0 (+0) |
| [obselate/tokate](https://github.com/obselate/tokate) | F F D | – | – | 9.1 | – | – | 98% | 43 KB | 1 (+0) |
| [fpresta0607/code-goblins](https://github.com/fpresta0607/code-goblins) | F F B | – | – | 8.8 | – | – | 100% | 145 KB | 1 (+0) |
| [AISquare-Studio/aisquare-cli](https://github.com/AISquare-Studio/aisquare-cli) | F F B | – | – | 6.7 | – | – | 89% | 682 KB | 6 (+0) |
| [G-Eskayo/marvin](https://github.com/G-Eskayo/marvin) | F F B | 0 | 2,223 | 6.5 | 22% | 0% | 97% | 140 KB | 3 (+0) |
| [MoonLadderStudios/MoonMind](https://github.com/MoonLadderStudios/MoonMind) | F F B | 0 | 0 | 6.3 | 0% | 0% | 76% | 1,276 KB | 13 (+0) |
| [itsOmidKarami/kraft](https://github.com/itsOmidKarami/kraft) | F F B | – | – | 6.0 | 0% | 0% | 88% | 208 KB | 17 (+0) |
| [quadseven/loom](https://github.com/quadseven/loom) | F F C | 0 | 135 | 5.8 | 0% | 0% | 100% | 1,079 KB | 0 (+0) |
| [0xb1ob/picp](https://github.com/0xb1ob/picp) | F F B | – | – | 5.6 | – | – | 94% | 98 KB | 0 (+0) |
| [a11ign/agent-org](https://github.com/a11ign/agent-org) | F F D | 0 | 24,535 | 5.6 | 18% | 0% | 49% | 249 KB | 0 (+0) |
| [yukimemi/magi](https://github.com/yukimemi/magi) | F F C | 0 | 132 | 5.2 | 0% | 0% | 97% | 1,157 KB | 2 (+0) |
| [newsdayads/tigeriq-ai-lab](https://github.com/newsdayads/tigeriq-ai-lab) | F F C | 0 | 8 | 5.0 | 0% | 0% | 99% | 578 KB | 2 (+0) |
| [kinoko34077/devflow](https://github.com/kinoko34077/devflow) | F F C | 0 | 442 | 4.9 | 0% | 0% | 100% | 127 KB | 0 (+0) |
| [manuel-alvarez-alvarez/ariadne](https://github.com/manuel-alvarez-alvarez/ariadne) | F F A | 0 | 0 | 4.9 | – | – | 88% | 404 KB | 3 (+0) |
| [Gharib89/skills](https://github.com/Gharib89/skills) | F F B | 0 | 1,451 | 4.8 | 22% | 0% | 100% | 45 KB | 0 (+0) |
| [ellmos-ai/bach](https://github.com/ellmos-ai/bach) | F F B | 0 | 247 | 4.7 | 0% | 0% | 99% | 6,579 KB | 9 (+0) |
| [orbi-build/orbi](https://github.com/orbi-build/orbi) | F F B | 0 | 463 | 4.3 | 29% | 0% | 100% | 103 KB | 276 (+0) |
| [sidorenkoalex/artel](https://github.com/sidorenkoalex/artel) | F F B | 0 | 33 | 3.9 | 0% | 0% | 100% | 394 KB | 0 (+0) |
| [buildd-ai/buildd](https://github.com/buildd-ai/buildd) | F F B | 0 | 38 | 3.7 | 0% | 0% | 98% | 644 KB | 2 (+0) |
| [maba-pag/owlbear](https://github.com/maba-pag/owlbear) | F F B | 0 | 0 | 3.4 | 0% | 0% | 100% | 261 KB | 3 (+0) |
| [rick-dev-creator/avala](https://github.com/rick-dev-creator/avala) | F F B | 0 | 692 | 3.1 | 0% | 0% | 83% | 1,423 KB | 1 (+0) |
| [raiki61/works-factory](https://github.com/raiki61/works-factory) | F F C | – | – | 3.0 | – | – | 100% | 180 KB | 1 (+0) |
| [G-ACE-inc/server-core](https://github.com/G-ACE-inc/server-core) | F F C | 0 | 1,081 | 2.8 | 3% | 0% | 98% | 52 KB | 0 (+0) |
| [ElectricJack/agent-queue](https://github.com/ElectricJack/agent-queue) | F F B | – | – | 2.4 | – | – | 79% | 416 KB | 9 (+0) |
| [giantswarm/beekeeper](https://github.com/giantswarm/beekeeper) | F F B | 0 | 9 | 2.4 | 44% | 0% | 100% | 22 KB | 0 (+0) |
| [upyoke/yoke](https://github.com/upyoke/yoke) | F F B | 0 | 35 | 2.4 | 0% | 0% | 100% | 605 KB | 0 (+0) |
| [Flip-Engineering/baton](https://github.com/Flip-Engineering/baton) | F F C | 0 | 0 | 2.3 | 0% | 0% | 97% | 353 KB | 1 (+0) |
| [bogdan-alexandrescu/SwarmCloud](https://github.com/bogdan-alexandrescu/SwarmCloud) | F F B | 0 | 716 | 2.2 | 0% | 0% | 79% | 2,702 KB | 0 (+0) |
| [brandonapol/saddle](https://github.com/brandonapol/saddle) | F F B | 0 | 2 | 2.1 | 0% | 0% | 98% | 23 KB | 3 (+0) |
| [vamseeachanta/workspace-hub](https://github.com/vamseeachanta/workspace-hub) | F F B | 0 | 1,173 | 2.1 | 0% | 0% | 96% | 1,142 KB | 21 (+0) |
| [feigi/fleet-plugin](https://github.com/feigi/fleet-plugin) | F F C | 0 | 470 | 2.0 | 0% | 0% | 98% | 223 KB | 1 (+0) |
| [R4yHarris/github-agent-roster](https://github.com/R4yHarris/github-agent-roster) | F F D | 0 | 1,788 | 2.0 | 0% | 0% | – | 333 KB | 1 (+0) |
| [aphrollo/aphrollo-tools](https://github.com/aphrollo/aphrollo-tools) | F F A | – | – | 1.9 | – | – | 98% | 149 KB | 0 (+0) |
| [kasofsk/chuggy](https://github.com/kasofsk/chuggy) | F F D | 0 | 465 | 1.9 | 0% | 0% | – | 101 KB | 2 (+0) |
| [renatobardi/oute-agent](https://github.com/renatobardi/oute-agent) | F F D | 0 | 102 | 1.8 | 0% | 0% | – | 56 KB | 0 (+0) |
| [timerloggedout-spec/termux-monorepo](https://github.com/timerloggedout-spec/termux-monorepo) | F F C | 0 | 164,127 | 1.8 | 0% | 0% | 84% | 378 KB | 3 (+0) |
| [chetwerikoff/orchestrator-pack](https://github.com/chetwerikoff/orchestrator-pack) | F F B | – | – | 1.6 | – | – | 99% | 755 KB | 1 (+0) |
| [HJewkes/titan-platform](https://github.com/HJewkes/titan-platform) | F F A | 0 | 45 | 1.5 | 0% | 0% | 96% | 29 KB | 0 (+0) |
| [creedants/pstack-t3](https://github.com/creedants/pstack-t3) | F F C | – | – | 1.4 | – | – | 99% | 57 KB | 26 (+1) |
| [syntropic137/syntropic137](https://github.com/syntropic137/syntropic137) | F F A | 0 | 1,066 | 1.4 | 0% | 0% | 100% | 236 KB | 6 (+0) |
| [masseater/msa](https://github.com/masseater/msa) | F F D | 0 | 0 | 1.3 | – | – | 48% | 26 KB | 0 (+0) |
| [david-engelmann/maidan](https://github.com/david-engelmann/maidan) | F F A | 0 | 98 | 1.0 | 0% | 0% | 95% | 262 KB | 11 (+0) |
| [marioatcloudvane/litefactory](https://github.com/marioatcloudvane/litefactory) | F F D | – | – | 1.0 | – | – | 34% | 146 KB | 17 (+0) |
| [phanlemanh/acceptance-gate-kit](https://github.com/phanlemanh/acceptance-gate-kit) | F F C | – | – | 1.0 | – | – | 94% | 697 KB | 0 (+0) |
| [tale-project/tale](https://github.com/tale-project/tale) | F F B | – | – | 0.9 | – | – | 94% | 2,641 KB | 55 (+0) |
| [handarbeit/fabrik](https://github.com/handarbeit/fabrik) | F F D | – | – | 0.7 | – | – | – | 288 KB | 25 (+0) |
| [itkadr-git/myrmidon](https://github.com/itkadr-git/myrmidon) | F F B | – | – | 0.7 | – | – | 96% | 1,570 KB | 0 (+0) |
| [melvenac/Self-Improving-Agent](https://github.com/melvenac/Self-Improving-Agent) | F F B | 0 | 0 | 0.6 | 0% | 0% | 98% | 127 KB | 0 (+0) |
| [Derek-X-Wang/wefty](https://github.com/Derek-X-Wang/wefty) | F F A | 0 | 332 | 0.5 | 33% | 0% | 96% | 269 KB | 0 (+0) |
| [HJewkes/agent-chat](https://github.com/HJewkes/agent-chat) | F F C | 0 | 784 | 0.5 | 0% | 0% | 98% | 278 KB | 0 (+0) |
| [on-par/software-factory](https://github.com/on-par/software-factory) | F F A | – | – | 0.5 | – | – | 100% | 161 KB | 7 (+0) |
| [sourabhJainR/AUREN](https://github.com/sourabhJainR/AUREN) | F F B | – | – | 0.5 | – | – | 100% | 360 KB | 1 (+0) |
| [CodySwannGT/lisa](https://github.com/CodySwannGT/lisa) | F F B | – | – | 0.4 | – | – | 99% | 339 KB | 6 (+0) |
| [jianghailong-xy/orbit](https://github.com/jianghailong-xy/orbit) | F D B | – | – | 0.4 | 61% | 23% | 82% | 1,453 KB | 24 (+0) |
| [AutoDevJapan/cc-pc-tools-rs](https://github.com/AutoDevJapan/cc-pc-tools-rs) | F F A | – | – | 0.3 | – | – | 97% | 370 KB | 0 (+0) |
| [rafarc21/fleetflare](https://github.com/rafarc21/fleetflare) | F F B | – | – | 0.2 | – | – | 91% | 504 KB | 0 (+0) |
| [bajoicheg/g-cdc](https://github.com/bajoicheg/g-cdc) | F F D | – | – | 0.1 | – | – | 20% | 154 KB | 0 (+0) |
| [bwsalmon/silo](https://github.com/bwsalmon/silo) | F F A | – | – | 0.1 | – | – | 100% | 28 KB | 0 (+0) |
| [floor/teamcli](https://github.com/floor/teamcli) | F F B | 0 | 0 | 0.1 | – | – | 76% | 485 KB | 2 (+0) |
| [kodmial/continuum](https://github.com/kodmial/continuum) | F F C | – | – | 0.1 | – | – | 85% | 687 KB | 0 (+0) |
| [mickeyyaya/evolve-loop](https://github.com/mickeyyaya/evolve-loop) | F F B | – | – | 0.1 | – | – | 78% | 86 KB | 8 (+0) |
| [myungjoo/HIL-Claw](https://github.com/myungjoo/HIL-Claw) | F F B | – | – | 0.1 | – | – | 100% | 101 KB | 0 (+0) |
| [racecraft-lab/racecraft-plugins-public](https://github.com/racecraft-lab/racecraft-plugins-public) | F F A | – | – | 0.1 | – | – | 100% | 298 KB | 5 (+0) |
| [uw-syfi/vibesys](https://github.com/uw-syfi/vibesys) | F F B | – | – | 0.1 | – | – | 76% | 242 KB | 155 (+1) |
| [AviGopal/substrate](https://github.com/AviGopal/substrate) | F F C | 0 | 9 | 0.0 | 0% | 0% | 85% | 342 KB | 0 (+0) |
| [Dicklesworthstone/ntm](https://github.com/Dicklesworthstone/ntm) | F F D | 0 | 1 | 0.0 | 0% | 0% | 33% | 1,692 KB | 484 (+0) |
| [DraconDev/pi-goal-list-loop-audit](https://github.com/DraconDev/pi-goal-list-loop-audit) | F F C | 0 | 0 | 0.0 | – | – | 52% | 554 KB | 30 (+0) |
| [fabrig-ai/temper](https://github.com/fabrig-ai/temper) | F F D | 0 | 25,282 | 0.0 | 62% | 0% | – | 209 KB | 0 (+0) |
| [gvergnaud/bise](https://github.com/gvergnaud/bise) | F F C | 0 | 0 | 0.0 | – | – | 76% | 1,175 KB | 56 (+0) |
| [jonathanbranam/bridle](https://github.com/jonathanbranam/bridle) | F F C | 0 | 599 | 0.0 | 0% | 0% | 92% | 276 KB | 0 (+0) |
| [Khyretos/kreative-kompanion](https://github.com/Khyretos/kreative-kompanion) | F F D | 0 | 2,818 | 0.0 | 21% | 0% | – | 184 KB | 0 (+0) |
| [leshchenko1979/agent-factories](https://github.com/leshchenko1979/agent-factories) | F F D | – | – | 0.0 | – | – | – | 1,044 KB | 1 (+0) |
| [MoRen9527/TriMetaverse](https://github.com/MoRen9527/TriMetaverse) | F F E | 0 | 5,157 | 0.0 | 0% | 0% | 0% | 254 KB | 0 (+0) |
| [OpenAgentsInc/openagents](https://github.com/OpenAgentsInc/openagents) | F F D | – | – | 0.0 | 34% | 52% | 0% | 820 KB | 519 (+0) |
| [ottojung/viche](https://github.com/ottojung/viche) | F F D | – | – | 0.0 | – | – | 28% | 68 KB | 0 (+0) |
| [sainteye/clawdline](https://github.com/sainteye/clawdline) | F F C | 0 | 263 | 0.0 | 0% | 0% | 56% | 20,387 KB | 4 (+0) |
| [sase-org/sase](https://github.com/sase-org/sase) | F C B | – | – | 0.0 | 84% | 32% | 71% | 89 KB | 6 (+0) |
| [shine2lay/temper-ai](https://github.com/shine2lay/temper-ai) | F F A | 0 | 36 | 0.0 | 0% | 0% | 92% | 275 KB | 0 (+0) |
| [Simon-McIntosh/reckon](https://github.com/Simon-McIntosh/reckon) | F F D | – | – | 0.0 | – | – | 0% | 3,286 KB | 0 (+0) |
| [tamago2022/tamago-shinchoku](https://github.com/tamago2022/tamago-shinchoku) | F C E | – | – | 0.0 | 79% | 95% | 94% | 51,042 KB | 0 (+0) |
| [tampajohn/chug](https://github.com/tampajohn/chug) | F F D | 0 | 0 | 0.0 | 92% | 0% | – | 202 KB | 5 (+0) |
| [Tolkoton/claude-cli-config](https://github.com/Tolkoton/claude-cli-config) | F F D | 0 | 2,785 | 0.0 | 0% | 0% | – | 116 KB | 0 (+0) |
| [unxed/lunobot](https://github.com/unxed/lunobot) | F F C | 0 | 73 | 0.0 | 62% | 17% | 99% | 156 KB | 2 (+0) |
| [vilmire/adhdev](https://github.com/vilmire/adhdev) | F F C | 0 | 0 | 0.0 | 0% | 0% | 63% | 158 KB | 130 (+0) |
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
