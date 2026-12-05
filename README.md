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
_327 repos, last measured 2026-12-05. Sorted by code lines on the median day. The [site](https://paul-gross.github.io/amazing-software-factories/) has the same data and sorts by anything._

### Assembly lines (327)

| Repository | Output · Autonomy · Discipline | Code lines/day | All lines/day | PRs/day | Night utilization | Day utilization | Main CI green | Largest file | Stars (week) |
|---|:-:|--:|--:|--:|--:|--:|--:|--:|--:|
| [GoogleCloudPlatform/scion](https://github.com/GoogleCloudPlatform/scion) | A A B | 143,805 | 171,105 | 65.2 | 91% | 69% | 94% | 5,772 KB | 2,162 (+1) |
| [sjawhar/legion](https://github.com/sjawhar/legion) | A C A | 71,140 | 100,410 | 24.2 | 78% | 60% | 92% | 225 KB | 8 (+0) |
| [jeong-sik/masc](https://github.com/jeong-sik/masc) | A E B | 51,040 | 84,442 | 228 | 42% | 14% | 100% | 2,294 KB | 5 (+0) |
| [cdknorow/coral](https://github.com/cdknorow/coral) | A D B | 45,551 | 51,954 | 0.2 | 60% | 21% | 97% | 140 KB | 81 (+14) |
| [vtmocanu/uzi](https://github.com/vtmocanu/uzi) | A E B | 43,312 | 56,947 | 19.5 | 56% | 55% | 98% | 2,149 KB | 158 (+0) |
| [Synapsium-Labs/ccrc-pwa](https://github.com/Synapsium-Labs/ccrc-pwa) | A B B | 40,030 | 49,374 | 37.5 | 86% | 58% | 100% | 903 KB | 6 (+1) |
| [compoundingtech/smalltalk](https://github.com/compoundingtech/smalltalk) | B C C | 39,145 | 134,200 | 66.1 | 78% | 50% | 61% | 1,742 KB | 4 (+0) |
| [atomantic/PortOS](https://github.com/atomantic/PortOS) | B F B | 34,791 | 67,148 | 131 | 44% | 11% | 96% | 141 KB | 77 (+0) |
| [rimio-ai/rimz](https://github.com/rimio-ai/rimz) | B C C | 30,505 | 40,513 | 20.6 | 81% | 64% | 100% | 441 KB | 38 (+0) |
| [hornjason/pai-harness](https://github.com/hornjason/pai-harness) | B F B | 30,140 | 39,726 | 28.2 | 39% | 5% | 97% | 597 KB | 0 (+0) |
| [gustavomhss/hugr-orchestra](https://github.com/gustavomhss/hugr-orchestra) | B F A | 27,853 | 129,784 | 16.9 | 7% | 0% | 96% | 187 KB | 0 (+0) |
| [ifdotpy/codex-studio](https://github.com/ifdotpy/codex-studio) | B D D | 27,437 | 116,913 | 14.7 | 69% | 49% | 6% | 246 KB | 4 (+0) |
| [bllshttng/fno](https://github.com/bllshttng/fno) | B D C | 26,047 | 37,585 | 41.7 | 66% | 38% | 96% | 546 KB | 2 (+0) |
| [rrnewton/agent-utils](https://github.com/rrnewton/agent-utils) | B D D | 23,417 | 31,453 | 0.0 | 60% | 26% | 0% | 4,723 KB | 3 (+0) |
| [bobmatnyc/trusty-tools](https://github.com/bobmatnyc/trusty-tools) | B E C | 23,393 | 54,658 | 31.9 | 58% | 9% | 99% | 615 KB | 24 (+0) |
| [deeeed/farmslot](https://github.com/deeeed/farmslot) | B D C | 23,308 | 26,831 | 29.1 | 62% | 23% | 62% | 3,196 KB | 6 (+0) |
| [preloop/preloop](https://github.com/preloop/preloop) | B F B | 22,874 | 32,989 | 13.4 | 24% | 42% | 100% | 589 KB | 98 (+0) |
| [yotamleo-org/Himmel](https://github.com/yotamleo-org/Himmel) | B B C | 22,615 | 26,600 | 21.2 | 90% | 45% | 100% | 4,439 KB | 15 (+0) |
| [bllshttng/footnote](https://github.com/bllshttng/footnote) | B C B | 22,596 | 27,897 | 44.1 | 77% | 40% | 97% | 552 KB | 2 (+0) |
| [Consiliency/agent-harness](https://github.com/Consiliency/agent-harness) | B C B | 22,154 | 27,931 | 20.1 | 72% | 29% | 99% | 1,418 KB | 1 (+0) |
| [natepiano/claude_commands](https://github.com/natepiano/claude_commands) | B E D | 21,905 | 49,365 | 0.0 | 48% | 60% | – | 575 KB | 2 (+0) |
| [alexec/Agents](https://github.com/alexec/Agents) | B E D | 21,849 | 36,813 | 64.4 | 50% | 54% | 81% | 20,146 KB | 1 (+0) |
| [ticoteam/tico](https://github.com/ticoteam/tico) | B E B | 21,499 | 45,681 | 87.4 | 59% | 25% | 100% | 396 KB | 1 (+0) |
| [dimipaun/fugaro](https://github.com/dimipaun/fugaro) | B E A | 21,454 | 34,625 | 98.4 | 49% | 19% | 90% | 435 KB | 0 (+0) |
| [michal-ciechan/Antiphon](https://github.com/michal-ciechan/Antiphon) | B C C | 21,280 | 68,152 | 0.1 | 71% | 47% | 50% | 579 KB | 1 (+0) |
| [hivecommons/hive](https://github.com/hivecommons/hive) | B E B | 21,228 | 43,524 | 99.8 | 42% | 43% | 90% | 6,389 KB | 99 (+1) |
| [itismyfield/AgentDesk](https://github.com/itismyfield/AgentDesk) | B B C | 20,872 | 38,235 | 16.2 | 88% | 67% | 93% | 279 KB | 11 (+0) |
| [devbasex/ai-plugins](https://github.com/devbasex/ai-plugins) | B C B | 20,853 | 50,610 | 49.9 | 73% | 11% | 100% | 617 KB | 1 (+0) |
| [leodearden/dark-factory](https://github.com/leodearden/dark-factory) | B C D | 20,832 | 26,427 | 0.0 | 77% | 38% | – | 1,039 KB | 2 (+0) |
| [Volpestyle/clankie](https://github.com/Volpestyle/clankie) | B E C | 20,322 | 73,258 | 19.2 | 57% | 9% | 69% | 318 KB | 1 (+0) |
| [constellation-works/orbit](https://github.com/constellation-works/orbit) | C E A | 19,958 | 57,074 | 152 | 59% | 0% | 100% | 282 KB | 24 (+0) |
| [Small-Tale/hotsheet2](https://github.com/Small-Tale/hotsheet2) | C C C | 19,952 | 32,963 | 0.0 | 71% | 47% | 58% | 458 KB | 0 (+0) |
| [Latand/delegatus](https://github.com/Latand/delegatus) | C A B | 19,825 | 63,098 | 21.1 | 92% | 46% | 97% | 1,231 KB | 44 (+0) |
| [kuhlman-labs/fishhawk](https://github.com/kuhlman-labs/fishhawk) | C E B | 19,046 | 21,260 | 8.7 | 56% | 0% | 95% | 801 KB | 9 (+0) |
| [code-yeongyu/oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent) | C C C | 18,885 | 41,820 | 53.3 | 71% | 7% | 58% | 1,461 KB | 71,327 (+14) |
| [ThomasMichon/copilot-extensions](https://github.com/ThomasMichon/copilot-extensions) | C C C | 18,877 | 89,693 | 154 | 79% | 11% | 55% | 316 KB | 4 (+0) |
| [loopx-project/loopx](https://github.com/loopx-project/loopx) | C E B | 18,860 | 34,499 | 54.7 | 53% | 13% | 71% | 2,374 KB | 6,799 (-1) |
| [TheCrimsonKing92/mcg-agent-orchestrator](https://github.com/TheCrimsonKing92/mcg-agent-orchestrator) | C B D | 18,738 | 19,738 | 0.0 | 84% | 37% | – | 203 KB | 0 (+0) |
| [BlackBeltTechnology/pi-agent-dashboard](https://github.com/BlackBeltTechnology/pi-agent-dashboard) | C F C | 17,610 | 32,027 | 3.0 | 12% | 0% | 56% | 3,327 KB | 357 (+0) |
| [xianxu/ariadne](https://github.com/xianxu/ariadne) | C B D | 16,324 | 43,706 | 0.0 | 86% | 66% | – | 102 KB | 0 (+0) |
| [volkb79-2/vbpub](https://github.com/volkb79-2/vbpub) | C C D | 16,144 | 29,477 | 0.0 | 78% | 2% | – | 1,263 KB | 0 (+0) |
| [sainteye/clawdline](https://github.com/sainteye/clawdline) | C F C | 15,193 | 22,097 | 0.0 | 18% | 34% | 56% | 20,387 KB | 2 (+0) |
| [intellibitz/susi](https://github.com/intellibitz/susi) | C E C | 14,808 | 62,016 | 30.6 | 45% | 12% | 62% | 65 KB | 3 (+0) |
| [swarmgraph/yoyodyne](https://github.com/swarmgraph/yoyodyne) | C F B | 13,862 | 14,659 | 58.0 | 61% | 0% | 100% | 686 KB | 1 (+0) |
| [favcrm/cadence](https://github.com/favcrm/cadence) | C F C | 13,519 | 17,320 | 24.4 | 28% | 20% | 100% | 620 KB | 0 (+0) |
| [fmogensen/ASF](https://github.com/fmogensen/ASF) | C E C | 13,417 | 35,815 | 55.1 | 44% | 17% | 98% | 325 KB | 3 (+0) |
| [SimulatorLife/AutoDev](https://github.com/SimulatorLife/AutoDev) | C F D | 13,324 | 26,977 | 0.6 | 0% | 28% | 15% | 281 KB | 1 (+0) |
| [craigoley/remudero](https://github.com/craigoley/remudero) | C B C | 13,268 | 19,542 | 121 | 89% | 41% | 100% | 5,251 KB | 0 (+0) |
| [yotamleo/Himmel](https://github.com/yotamleo/Himmel) | C C C | 13,125 | 20,524 | 68.5 | 72% | 67% | 100% | 4,357 KB | 15 (+0) |
| [jikig-ai/soleur](https://github.com/jikig-ai/soleur) | C F C | 13,000 | 23,261 | 13.5 | 39% | 10% | 98% | 530 KB | 21 (+0) |
| [thewoolleyman/livespec-orchestrator-beads-fabro](https://github.com/thewoolleyman/livespec-orchestrator-beads-fabro) | C B A | 12,909 | 217,522 | 61.1 | 90% | 42% | 100% | 158 KB | 0 (+0) |
| [manuel-alvarez-alvarez/ariadne](https://github.com/manuel-alvarez-alvarez/ariadne) | C F C | 12,885 | 20,235 | 11.4 | 2% | 22% | 67% | 350 KB | 2 (+0) |
| [FairladyZ625/harness-anything](https://github.com/FairladyZ625/harness-anything) | C F D | 12,783 | 18,800 | 20.2 | 34% | 30% | 2% | 127 KB | 233 (+0) |
| [shubhodeep1/coding-workflows](https://github.com/shubhodeep1/coding-workflows) | C D B | 12,693 | 16,476 | 44.5 | 61% | 30% | 100% | 1,623 KB | 2 (+0) |
| [OmniNode-ai/omnimarket](https://github.com/OmniNode-ai/omnimarket) | C B B | 12,231 | 18,234 | 66.3 | 88% | 49% | 96% | 338 KB | 2 (+0) |
| [developmentconexus-ops/conexus](https://github.com/developmentconexus-ops/conexus) | C E B | 11,943 | 83,536 | 19.1 | 42% | 8% | 84% | 41 KB | 0 (+0) |
| [subgentic/coral](https://github.com/subgentic/coral) | C C B | 11,396 | 13,825 | 0.0 | 72% | 58% | 88% | 268 KB | 137 (+0) |
| [dmz006/datawatch](https://github.com/dmz006/datawatch) | C B B | 11,197 | 19,665 | 0.0 | 81% | 14% | 100% | 4,285 KB | 7 (+0) |
| [integry/propr](https://github.com/integry/propr) | C E B | 10,754 | 13,757 | 10.4 | 43% | 14% | 100% | 4,314 KB | 46 (+1) |
| [Kangentic/kangentic](https://github.com/Kangentic/kangentic) | C F B | 10,623 | 15,091 | 9.8 | 10% | 0% | 99% | 577 KB | 156 (+0) |
| [JosiahAllard/Agentic-Project_Manager-Kit](https://github.com/JosiahAllard/Agentic-Project_Manager-Kit) | C B D | 10,464 | 18,086 | 0.0 | 84% | 11% | – | 443 KB | 0 |
| [smithersai/smithers](https://github.com/smithersai/smithers) | C F D | 10,349 | 16,915 | 0.1 | 35% | 0% | 44% | 5,368 KB | 455 (+1) |
| [manaty/ameesh](https://github.com/manaty/ameesh) | C D B | 10,099 | 13,654 | 29.1 | 68% | 56% | 98% | 1,120 KB | 0 (+0) |
| [mobasak/fabrik](https://github.com/mobasak/fabrik) | D F C | 9,648 | 40,290 | 0.0 | 40% | 25% | 100% | 550 KB | 1 (+0) |
| [platform-q-ai/quecto](https://github.com/platform-q-ai/quecto) | D D C | 9,286 | 14,960 | 9.0 | 68% | 5% | 100% | 49 KB | 3 (+0) |
| [mrinaldi2/gravity](https://github.com/mrinaldi2/gravity) | D E D | 9,059 | 11,177 | 0.3 | 68% | 0% | 30% | 17 KB | 0 (+0) |
| [yeetsoft/hatch](https://github.com/yeetsoft/hatch) | D F B | 9,043 | 25,348 | 34.9 | 51% | 0% | 94% | 408 KB | 1 (+0) |
| [apiad/aegis](https://github.com/apiad/aegis) | D C B | 9,043 | 10,188 | 10.6 | 78% | 4% | 72% | 343 KB | 22 (+0) |
| [ottojung/viche](https://github.com/ottojung/viche) | D F D | 8,824 | 126,240 | 0.2 | 14% | 22% | 0% | 236 KB | 0 (+0) |
| [kamilkreiser/Wednesday](https://github.com/kamilkreiser/Wednesday) | D F F | 8,803 | 97,219 | 0.0 | 38% | 0% | – | 8,190 KB | 0 (+0) |
| [diy-agent/diy](https://github.com/diy-agent/diy) | D F C | 8,603 | 12,767 | 12.2 | 31% | 0% | 90% | 378 KB | 0 (+0) |
| [rjmurillo/ai-agents](https://github.com/rjmurillo/ai-agents) | D E B | 8,039 | 50,506 | 19.4 | 65% | 12% | 97% | 1,129 KB | 50 (+0) |
| [coleam00/Archon](https://github.com/coleam00/Archon) | D F A | 7,969 | 24,821 | 20.8 | 41% | 0% | 92% | 44 KB | 24,068 (+8) |
| [charlieanna/autocode](https://github.com/charlieanna/autocode) | D E C | 7,767 | 18,621 | 44.6 | 62% | 52% | 95% | 158 KB | 1 (+0) |
| [joemooney/aida](https://github.com/joemooney/aida) | D B B | 7,759 | 10,145 | 27.7 | 82% | 44% | 98% | 600 KB | 8 (+0) |
| [arul28/ADE](https://github.com/arul28/ADE) | D F C | 7,543 | 11,184 | 17.2 | 32% | 14% | 99% | 8,727 KB | 147 (+0) |
| [chnlich/charlie-bot](https://github.com/chnlich/charlie-bot) | D C B | 7,494 | 13,141 | 70.6 | 82% | 0% | 99% | 259 KB | 8 (+0) |
| [dmlguq456/hearting](https://github.com/dmlguq456/hearting) | D E C | 7,426 | 15,393 | 27.9 | 59% | 34% | 100% | 501 KB | 10 (+0) |
| [tkadauke/syrus](https://github.com/tkadauke/syrus) | D F C | 7,413 | 44,844 | 8.3 | 20% | 2% | 58% | 270 KB | 11 (+0) |
| [AndrewDryga/coop](https://github.com/AndrewDryga/coop) | D E C | 7,180 | 12,056 | 0.1 | 46% | 0% | 83% | 209 KB | 100 (+0) |
| [gbvraju/agk](https://github.com/gbvraju/agk) | D E A | 7,034 | 9,659 | 27.6 | 59% | 22% | 98% | 281 KB | 1 (+0) |
| [CartagoGit/DelendAI](https://github.com/CartagoGit/DelendAI) | D C A | 6,986 | 12,743 | 61.0 | 74% | 0% | 100% | 59 KB | 1 (+0) |
| [vantt/forgent](https://github.com/vantt/forgent) | D E D | 6,980 | 22,810 | 0.1 | 45% | 45% | 0% | 255 KB | 0 (+0) |
| [zajca/pohunek](https://github.com/zajca/pohunek) | D E B | 6,953 | 11,352 | 10.0 | 50% | 11% | 82% | 1,242 KB | 10 (+0) |
| [tdduydev/xdev-hive](https://github.com/tdduydev/xdev-hive) | D F B | 6,903 | 84,844 | 21.0 | 1% | 0% | 84% | 213 KB | 0 (+0) |
| [beadhive/beadhive](https://github.com/beadhive/beadhive) | D E D | 6,891 | 23,729 | 0.0 | 70% | 26% | 60% | 231 KB | 31 (+0) |
| [Sfaiug/agentkit](https://github.com/Sfaiug/agentkit) | D E D | 6,779 | 8,400 | 73.0 | 66% | 0% | – | 532 KB | 3 (+0) |
| [HiromiShikata/npm-cli-github-issue-tower-defence-management](https://github.com/HiromiShikata/npm-cli-github-issue-tower-defence-management) | D F A | 6,727 | 11,055 | 6.7 | 37% | 24% | 100% | 186 KB | 0 (+0) |
| [paul-gross/blizzard](https://github.com/paul-gross/blizzard) | D D A | 6,378 | 13,292 | 15.6 | 69% | 33% | 93% | 155 KB | 3 (+0) |
| [ldecorps/swarmforgevc](https://github.com/ldecorps/swarmforgevc) | D D C | 6,353 | 18,397 | 0.0 | 70% | 13% | 100% | 226 KB | 1 (+0) |
| [sidorenkoalex/artel](https://github.com/sidorenkoalex/artel) | D F B | 6,326 | 6,836 | 2.9 | 33% | 0% | 98% | 394 KB | 0 (+0) |
| [agent-sh/tower-crane](https://github.com/agent-sh/tower-crane) | D B B | 6,309 | 8,397 | 16.1 | 83% | 22% | 100% | 151 KB | 0 (+0) |
| [verkyyi/claude-fleet](https://github.com/verkyyi/claude-fleet) | D F C | 6,248 | 8,981 | 6.8 | 32% | 0% | 94% | 637 KB | 2 (+0) |
| [rxm7706/local-recipes](https://github.com/rxm7706/local-recipes) | D E A | 6,059 | 36,428 | 3.9 | 49% | 0% | 98% | 451 KB | 0 (+0) |
| [VargaFoundation/choregos](https://github.com/VargaFoundation/choregos) | D F B | 5,901 | 24,640 | 27.6 | 33% | 0% | 76% | 270 KB | 0 (+0) |
| [fpresta0607/code-goblins](https://github.com/fpresta0607/code-goblins) | D F B | 5,746 | 10,895 | 21.9 | 76% | 0% | 100% | 145 KB | 1 (+0) |
| [hurttlocker/o8](https://github.com/hurttlocker/o8) | D F C | 5,606 | 7,216 | 21.0 | 40% | 24% | 59% | 388 KB | 20 (+0) |
| [Jason-Vaughan/TangleClaw](https://github.com/Jason-Vaughan/TangleClaw) | D F B | 5,528 | 8,552 | 10.9 | 33% | 28% | 93% | 806 KB | 15 (+0) |
| [passioncode-ai/fabric](https://github.com/passioncode-ai/fabric) | D E C | 5,497 | 15,594 | 0.5 | 46% | 6% | 93% | 5,711 KB | 1 (+0) |
| [taneliang/farcooler](https://github.com/taneliang/farcooler) | D D B | 5,191 | 15,364 | 0.0 | 70% | 0% | 90% | 590 KB | 1 (+0) |
| [sleep2agi/agent-network](https://github.com/sleep2agi/agent-network) | D C B | 5,096 | 5,792 | 22.6 | 73% | 0% | 100% | 1,015 KB | 126 (+0) |
| [SocialGouv/iterion](https://github.com/SocialGouv/iterion) | D F C | 5,009 | 19,914 | 12.5 | 4% | 0% | 71% | 687 KB | 20 (+0) |
| [Yeachan-Heo/oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode) | E F B | 4,896 | 25,260 | 10.0 | 31% | 0% | 76% | 5,627 KB | 41,207 (+23) |
| [cryptob1/graphyard](https://github.com/cryptob1/graphyard) | E E C | 4,464 | 7,743 | 0.0 | 57% | 38% | 73% | 138 KB | 1 (+0) |
| [Dicklesworthstone/ntm](https://github.com/Dicklesworthstone/ntm) | E F D | 4,459 | 9,547 | 0.0 | 2% | 13% | 33% | 1,692 KB | 472 (+0) |
| [nedschorus/nedschorus](https://github.com/nedschorus/nedschorus) | E C D | 4,431 | 8,082 | 66.4 | 82% | 20% | – | 294 KB | 3 (+0) |
| [taskqorg/taskq](https://github.com/taskqorg/taskq) | E C C | 4,306 | 50,938 | 31.0 | 75% | 0% | 95% | 538 KB | 0 (+0) |
| [MeloMar-IT/spaghetti-code-foundry](https://github.com/MeloMar-IT/spaghetti-code-foundry) | E E D | 4,248 | 7,311 | 1.1 | 62% | 31% | 48% | 319 KB | 0 (+0) |
| [qiangli/yoke](https://github.com/qiangli/yoke) | E F D | 4,084 | 8,077 | 0.1 | 50% | 0% | 0% | 613 KB | 1 (+0) |
| [ArcavenAE/marvel](https://github.com/ArcavenAE/marvel) | E F B | 4,011 | 4,424 | 12.2 | 5% | 0% | 97% | 172 KB | 1 (+0) |
| [Richards-LLC/cassy](https://github.com/Richards-LLC/cassy) | E F C | 3,956 | 8,433 | 10.5 | 30% | 15% | 94% | 2,284 KB | 0 (+0) |
| [upyoke/yoke](https://github.com/upyoke/yoke) | E F B | 3,943 | 5,338 | 37.7 | 80% | 0% | 100% | 605 KB | 0 (+0) |
| [Eden-Sun/agents-manager](https://github.com/Eden-Sun/agents-manager) | E F C | 3,939 | 5,147 | 0.0 | 2% | 0% | 86% | 394 KB | 2 (+0) |
| [mixpeek/amux](https://github.com/mixpeek/amux) | E E C | 3,790 | 5,671 | 1.6 | 43% | 43% | 82% | 4,653 KB | 582 (-1) |
| [leshchenko1979/opencrabs-dev-factory](https://github.com/leshchenko1979/opencrabs-dev-factory) | E F D | 3,776 | 10,037 | 0.7 | 22% | 0% | – | 181 KB | 0 (+0) |
| [HarnessDesk/HarnessDesk](https://github.com/HarnessDesk/HarnessDesk) | E F B | 3,550 | 4,130 | 9.6 | 0% | 0% | 88% | 790 KB | 5 (+1) |
| [medici-finance/assay](https://github.com/medici-finance/assay) | E F D | 3,471 | 5,566 | 36.0 | 56% | 8% | 47% | 238 KB | 7 (+0) |
| [yukimemi/magi](https://github.com/yukimemi/magi) | E F C | 3,421 | 5,723 | 8.0 | 67% | 0% | 79% | 1,115 KB | 2 (+0) |
| [daintreehq/daintree](https://github.com/daintreehq/daintree) | E F A | 3,413 | 5,275 | 37.0 | 9% | 0% | 95% | 430 KB | 90 (+0) |
| [razzant/ouroboros](https://github.com/razzant/ouroboros) | E C B | 3,388 | 20,393 | 34.9 | 80% | 0% | 97% | 560 KB | 1,759 (+0) |
| [quadseven/loom](https://github.com/quadseven/loom) | E F C | 3,288 | 3,481 | 19.7 | 36% | 53% | 100% | 1,060 KB | 0 (+0) |
| [ShiroDoromoto/amenbo](https://github.com/ShiroDoromoto/amenbo) | E F C | 3,246 | 4,972 | 14.8 | 32% | 0% | 98% | 973 KB | 3 (+0) |
| [8007342/tillandsias](https://github.com/8007342/tillandsias) | E E E | 3,076 | 5,982 | 29.0 | 68% | 26% | 76% | 1,803 KB | 6 (+0) |
| [sbluemin/fleet-harness](https://github.com/sbluemin/fleet-harness) | E F C | 2,945 | 42,419 | 18.0 | 24% | 0% | 100% | 582 KB | 18 (+0) |
| [platypeeps/sd-ai-command-pack](https://github.com/platypeeps/sd-ai-command-pack) | E E C | 2,935 | 3,350 | 14.1 | 59% | 41% | 100% | 252 KB | 1 (+0) |
| [tale-project/tale](https://github.com/tale-project/tale) | E F B | 2,872 | 3,712 | 3.8 | 52% | 0% | 94% | 2,641 KB | 50 (+0) |
| [scbrown/shantytown](https://github.com/scbrown/shantytown) | E F B | 2,866 | 3,948 | 8.9 | 72% | 0% | 100% | 716 KB | 0 (+0) |
| [picoduck/wollipog](https://github.com/picoduck/wollipog) | E E B | 2,836 | 2,760 | 19.1 | 55% | 24% | 98% | 1,960 KB | 3 (+0) |
| [digitaldrywood/detent](https://github.com/digitaldrywood/detent) | E F D | 2,831 | 15,858 | 0.0 | 32% | 5% | 25% | 270 KB | 20 (+0) |
| [schiste/Aethyme](https://github.com/schiste/Aethyme) | E E C | 2,754 | 6,860 | 24.2 | 49% | 0% | 96% | 1,095 KB | 0 (+0) |
| [vilmire/adhdev](https://github.com/vilmire/adhdev) | E E D | 2,727 | 22,129 | 0.0 | 49% | 29% | 42% | 158 KB | 127 (+1) |
| [laceyenterprises/adversarial-review](https://github.com/laceyenterprises/adversarial-review) | E E B | 2,625 | 3,508 | 15.4 | 71% | 0% | 98% | 457 KB | 1 (+0) |
| [knacklabs/symphony-forge](https://github.com/knacklabs/symphony-forge) | E F C | 2,609 | 7,048 | 16.6 | 34% | 53% | 55% | 540 KB | 12 (+0) |
| [5throck/ai-workspace-standards](https://github.com/5throck/ai-workspace-standards) | E E C | 2,462 | 11,473 | 16.0 | 50% | 22% | 87% | 598 KB | 27 (+0) |
| [andromarces/agent-loops](https://github.com/andromarces/agent-loops) | E E D | 2,403 | 2,674 | 12.3 | 65% | 0% | – | 74 KB | 3 (+0) |
| [megamen32/agent-herder](https://github.com/megamen32/agent-herder) | E F D | 2,371 | 6,301 | 5.7 | 14% | 0% | 0% | 6,837 KB | 1 (+0) |
| [Amit-Roy/agent-console](https://github.com/Amit-Roy/agent-console) | E F B | 2,357 | 11,336 | 9.1 | 66% | 0% | 86% | 680 KB | 1 (+0) |
| [jordansmall/spindrift](https://github.com/jordansmall/spindrift) | E F B | 2,288 | 6,560 | 20.2 | 53% | 7% | 83% | 97 KB | 5 (+0) |
| [zeyxx/CYNIC](https://github.com/zeyxx/CYNIC) | E E C | 2,271 | 3,736 | 1.3 | 41% | 0% | 76% | 83 KB | 1 (+0) |
| [thoerwink8/fleet-dao](https://github.com/thoerwink8/fleet-dao) | E F B | 2,234 | 5,433 | 12.0 | 38% | 0% | 71% | 169 KB | 2 (+0) |
| [orbi-build/orbi](https://github.com/orbi-build/orbi) | E E B | 2,136 | 3,375 | 6.4 | 73% | 0% | 99% | 104 KB | 263 (+0) |
| [wwind123/coding-review-agent-loop](https://github.com/wwind123/coding-review-agent-loop) | E F B | 2,056 | 3,404 | 3.9 | 9% | 16% | 100% | 561 KB | 12 (+0) |
| [BlueTeam-OU/agent-fabric](https://github.com/BlueTeam-OU/agent-fabric) | E E C | 1,946 | 6,887 | 10.0 | 46% | 8% | 98% | 193 KB | 1 (+0) |
| [ztrange/veri](https://github.com/ztrange/veri) | E F B | 1,943 | 5,616 | 33.4 | 30% | 0% | 98% | 76 KB | 0 (+0) |
| [stranske/Workflows](https://github.com/stranske/Workflows) | E F C | 1,858 | 6,126 | 34.8 | 64% | 3% | 100% | 393 KB | 1 (+0) |
| [yogata/agent-dev-flow](https://github.com/yogata/agent-dev-flow) | E E C | 1,811 | 10,040 | 7.6 | 47% | 14% | 100% | 102 KB | 0 (+0) |
| [genaforvena/mishe-tauftauf](https://github.com/genaforvena/mishe-tauftauf) | E E A | 1,792 | 3,431 | 0.0 | 55% | 50% | 100% | 408 KB | 4 (+0) |
| [thefrederiksen/devthrottle](https://github.com/thefrederiksen/devthrottle) | E F D | 1,789 | 33,186 | 23.4 | 56% | 6% | 50% | 3,082 KB | 110 (+0) |
| [ellmos-ai/bach](https://github.com/ellmos-ai/bach) | E F B | 1,782 | 1,846 | 5.3 | 30% | 0% | 98% | 6,579 KB | 9 (+0) |
| [xiechimon/pacman](https://github.com/xiechimon/pacman) | E F A | 1,762 | 7,082 | 24.2 | 27% | 0% | 93% | 121 KB | 3 (+0) |
| [TrebuchetDynamics/autowork](https://github.com/TrebuchetDynamics/autowork) | E F D | 1,741 | 10,006 | 0.0 | 17% | 7% | 0% | 535 KB | 1 (+0) |
| [mssoka/gru-command](https://github.com/mssoka/gru-command) | E F B | 1,712 | 6,840 | 2.0 | 55% | 0% | 87% | 776 KB | 0 (+0) |
| [Simon-McIntosh/reckon](https://github.com/Simon-McIntosh/reckon) | E F D | 1,695 | 8,951 | 0.0 | 30% | 0% | 0% | 3,286 KB | 0 (+0) |
| [ptr727/ProjectTemplate](https://github.com/ptr727/ProjectTemplate) | E F B | 1,688 | 2,297 | 13.5 | 10% | 0% | 98% | 124 KB | 1 (+0) |
| [lukemcqueen/hermes-cortex](https://github.com/lukemcqueen/hermes-cortex) | E F D | 1,649 | 4,309 | 0.0 | 47% | 15% | 0% | 474 KB | 4 (+0) |
| [takecchi/alteroid](https://github.com/takecchi/alteroid) | E F A | 1,602 | 2,455 | 16.0 | 43% | 0% | 98% | 349 KB | 1 (+0) |
| [stranske/Orchestrator](https://github.com/stranske/Orchestrator) | E F B | 1,582 | 1,990 | 10.4 | 36% | 0% | 100% | 431 KB | 0 (+0) |
| [Round-Block/bisellium](https://github.com/Round-Block/bisellium) | E F A | 1,497 | 17,055 | 21.5 | 29% | 0% | 99% | 363 KB | 0 (+0) |
| [curie-eng/curie](https://github.com/curie-eng/curie) | E F B | 1,443 | 14,996 | 14.4 | 40% | 4% | 99% | 860 KB | 54 (+0) |
| [handline-dev/handline](https://github.com/handline-dev/handline) | E F A | 1,434 | 11,329 | 28.2 | 48% | 5% | 99% | 46 KB | 0 (+0) |
| [perfectuser21/cecelia](https://github.com/perfectuser21/cecelia) | E E B | 1,379 | 3,484 | 10.2 | 80% | 0% | 95% | 151 KB | 0 (+0) |
| [JKershaw/LinearViewer](https://github.com/JKershaw/LinearViewer) | E F B | 1,283 | 5,940 | 9.3 | 40% | 0% | 100% | 1,182 KB | 2 (+0) |
| [ShiftLead/shiftlead](https://github.com/ShiftLead/shiftlead) | E F B | 1,189 | 3,820 | 0.0 | 30% | 0% | 97% | 722 KB | 0 (+0) |
| [fullsend-ai/fullsend](https://github.com/fullsend-ai/fullsend) | E F B | 1,180 | 4,086 | 11.3 | 54% | 0% | 79% | 402 KB | 192 (+2) |
| [Gharib89/skills](https://github.com/Gharib89/skills) | E F B | 1,144 | 4,148 | 6.2 | 23% | 0% | 100% | 45 KB | 0 (+0) |
| [nikhilsoman/synlynk](https://github.com/nikhilsoman/synlynk) | E F C | 1,128 | 2,491 | 10.6 | 55% | 0% | 68% | 275 KB | 1 (+0) |
| [teststuffstash/homelab](https://github.com/teststuffstash/homelab) | E F C | 1,071 | 7,178 | 21.8 | 31% | 11% | 96% | 606 KB | 0 (+0) |
| [hcipengm/cogneva](https://github.com/hcipengm/cogneva) | E F D | 1,034 | 4,080 | 0.0 | 15% | 0% | 21% | 1,672 KB | 37 (+0) |
| [cLazyZombie/aaa](https://github.com/cLazyZombie/aaa) | E F C | 1,020 | 1,468 | 0.0 | 57% | 0% | 80% | 143 KB | 0 (+0) |
| [0xb1ob/picp](https://github.com/0xb1ob/picp) | F F B | 998 | 1,354 | 5.3 | 32% | 0% | 98% | 95 KB | 0 (+0) |
| [asklokesh/loki-mode](https://github.com/asklokesh/loki-mode) | F F C | 993 | 14,191 | 2.2 | 49% | 0% | 97% | 1,468 KB | 1,129 (-1) |
| [dronrider/devkit](https://github.com/dronrider/devkit) | F F D | 936 | 30,879 | 0.1 | 0% | 0% | 0% | 1,319 KB | 0 (+0) |
| [syntropic137/syntropic137](https://github.com/syntropic137/syntropic137) | F F A | 919 | 1,727 | 5.6 | 49% | 0% | 98% | 236 KB | 6 (+0) |
| [maba-pag/owlbear](https://github.com/maba-pag/owlbear) | F F B | 893 | 2,104 | 11.4 | 32% | 29% | 100% | 258 KB | 3 (+0) |
| [JacobStephens2/thirdshift](https://github.com/JacobStephens2/thirdshift) | F F B | 870 | 2,639 | 12.1 | 14% | 12% | 94% | 644 KB | 4 (+0) |
| [Johnprempeh2/gs-agentic-manager](https://github.com/Johnprempeh2/gs-agentic-manager) | F F B | 856 | 33,172 | 6.3 | 25% | 0% | 98% | 1,421 KB | 0 (+0) |
| [griffinwork40/agent-afk](https://github.com/griffinwork40/agent-afk) | F F A | 829 | 1,683 | 15.5 | 12% | 0% | 89% | 68 KB | 67 (+0) |
| [akiojin/gwt](https://github.com/akiojin/gwt) | F F B | 690 | 3,534 | 34.1 | 44% | 0% | 100% | 2,621 KB | 5 (+0) |
| [pmark/arcadia](https://github.com/pmark/arcadia) | F F B | 639 | 1,755 | 22.0 | 7% | 0% | 98% | 326 KB | 1 (+0) |
| [kinoko34077/devflow](https://github.com/kinoko34077/devflow) | F F C | 638 | 852 | 6.4 | 36% | 0% | 100% | 120 KB | 0 (+0) |
| [newsdayads/tigeriq-ai-lab](https://github.com/newsdayads/tigeriq-ai-lab) | F E C | 621 | 1,826 | 8.5 | 72% | 4% | 99% | 578 KB | 2 (+0) |
| [rjwalters/loom](https://github.com/rjwalters/loom) | F F C | 593 | 1,815 | 23.7 | 48% | 0% | 99% | 705 KB | 13 (+0) |
| [MoonLadderStudios/MoonMind](https://github.com/MoonLadderStudios/MoonMind) | F F C | 589 | 3,481 | 7.9 | 46% | 0% | 56% | 1,264 KB | 13 (+0) |
| [mindattic/MindAttic.Orchestrator](https://github.com/mindattic/MindAttic.Orchestrator) | F F C | 585 | 11,528 | 0.0 | 61% | 41% | 100% | 322 KB | 0 (+0) |
| [CodySwannGT/lisa](https://github.com/CodySwannGT/lisa) | F F B | 541 | 3,967 | 8.7 | 0% | 0% | 99% | 339 KB | 6 (+0) |
| [Claudfather/Claudlobby](https://github.com/Claudfather/Claudlobby) | F F B | 533 | 1,843 | 12.5 | 46% | 0% | 99% | 382 KB | 0 (+0) |
| [jacobhausler/hermes-workflows](https://github.com/jacobhausler/hermes-workflows) | F F C | 533 | 3,167 | 4.9 | 28% | 0% | 85% | 788 KB | 11 (+0) |
| [euron8/ai-dlc](https://github.com/euron8/ai-dlc) | F F E | 524 | 11,091 | 13.3 | 67% | 19% | 100% | 967 KB | 0 (+0) |
| [marioatcloudvane/litefactory](https://github.com/marioatcloudvane/litefactory) | F F D | 510 | 2,744 | 3.2 | 9% | 0% | 36% | 146 KB | 17 (+0) |
| [a3ka/dev-harness](https://github.com/a3ka/dev-harness) | F F E | 501 | 41,300 | 24.8 | 18% | 0% | 77% | 192 KB | 0 (+0) |
| [vamseeachanta/workspace-hub](https://github.com/vamseeachanta/workspace-hub) | F F D | 386 | 2,705 | 1.9 | 27% | 0% | 47% | 7,014 KB | 21 (+0) |
| [ijun17/centralu](https://github.com/ijun17/centralu) | F F C | 356 | 3,532 | 12.2 | 27% | 0% | 99% | 628 KB | 1 (+0) |
| [sourabhJainR/AUREN](https://github.com/sourabhJainR/AUREN) | F F B | 330 | 618 | 4.7 | 0% | 0% | 100% | 360 KB | 1 (+0) |
| [pom11/hscc](https://github.com/pom11/hscc) | F F B | 293 | 1,087 | 20.1 | 44% | 0% | 99% | 318 KB | 7 (+0) |
| [GCamposGit/DarkFactory](https://github.com/GCamposGit/DarkFactory) | F F B | 271 | 1,059 | 5.8 | 0% | 0% | 94% | 1,116 KB | 0 (+0) |
| [benmarte/talos](https://github.com/benmarte/talos) | F F B | 266 | 605 | 5.1 | 0% | 0% | 95% | 686 KB | 4 (+0) |
| [serious-alchemy/arbiter](https://github.com/serious-alchemy/arbiter) | F F B | 244 | 895 | 9.4 | 0% | 0% | 90% | 459 KB | 0 (+0) |
| [KelpCoin/DreamLedger](https://github.com/KelpCoin/DreamLedger) | F F E | 238 | 1,363 | 3.8 | 11% | 0% | 21% | 115 KB | 0 (+0) |
| [AnEntrypoint/gm](https://github.com/AnEntrypoint/gm) | F E E | 217 | 795 | 0.0 | 72% | 0% | 72% | 199 KB | 1 (+0) |
| [popcre/ai-devops](https://github.com/popcre/ai-devops) | F F B | 197 | 7,045 | 13.4 | 9% | 0% | 100% | 126 KB | 0 (+0) |
| [Sharper-Flow/concord](https://github.com/Sharper-Flow/concord) | F F A | 195 | 963 | 6.7 | 0% | 0% | 98% | 319 KB | 2 (+0) |
| [djimit/djimitflo](https://github.com/djimit/djimitflo) | F F A | 185 | 584 | 7.0 | 0% | 0% | 100% | 386 KB | 2 (+0) |
| [MoRen9527/TriMetaverse](https://github.com/MoRen9527/TriMetaverse) | F F D | 177 | 10,178 | 0.0 | 0% | 0% | 0% | 254 KB | 0 (+0) |
| [timerloggedout-spec/termux-monorepo](https://github.com/timerloggedout-spec/termux-monorepo) | F F C | 176 | 285,748 | 8.7 | 0% | 0% | 84% | 378 KB | 3 (+0) |
| [jonathanbranam/bridle](https://github.com/jonathanbranam/bridle) | F F C | 167 | 300 | 0.0 | 0% | 0% | 96% | 269 KB | 0 (+0) |
| [gvergnaud/bise](https://github.com/gvergnaud/bise) | F F C | 166 | 287 | 0.0 | 0% | 0% | 77% | 1,175 KB | 55 (+0) |
| [argszero/emrg](https://github.com/argszero/emrg) | F F B | 157 | 880 | 10.4 | 16% | 0% | 99% | 505 KB | 16 (+0) |
| [Userfrom1995/RandomLabs](https://github.com/Userfrom1995/RandomLabs) | F F C | 132 | 315 | 0.9 | 0% | 0% | 90% | 3,845 KB | 1 (+0) |
| [gilcambe/nexia](https://github.com/gilcambe/nexia) | F F C | 127 | 249 | 20.0 | 72% | 0% | 100% | 512 KB | 0 (+0) |
| [Cheekyfellastef/stephan-os](https://github.com/Cheekyfellastef/stephan-os) | F F B | 121 | 4,440 | 7.5 | 25% | 0% | 94% | 641 KB | 0 (+0) |
| [minhtri2710/munsu](https://github.com/minhtri2710/munsu) | F F D | 86 | 661 | 3.1 | 0% | 0% | 0% | 53 KB | 1 (+0) |
| [AviGopal/substrate](https://github.com/AviGopal/substrate) | F F C | 36 | 610 | 0.0 | 35% | 0% | 91% | 339 KB | 0 (+0) |
| [alexwaumann/code-foundry](https://github.com/alexwaumann/code-foundry) | F F B | 35 | 1,180 | 12.5 | 0% | 0% | 77% | 348 KB | 0 (+0) |
| [Minntooos/Compounding-Loop](https://github.com/Minntooos/Compounding-Loop) | F F B | 17 | 3,424 | 0.0 | 54% | 0% | 96% | 70 KB | 0 (+0) |
| [automagik-dev/genie](https://github.com/automagik-dev/genie) | F F A | 15 | 2,553 | 2.4 | 18% | 0% | 88% | 151 KB | 351 (+0) |
| [itkadr-git/myrmidon](https://github.com/itkadr-git/myrmidon) | F F B | 0 | 9,366 | 70.3 | 0% | 0% | 95% | 1,570 KB | 0 (+0) |
| [songsid/AgEnD](https://github.com/songsid/AgEnD) | F F B | – | – | 51.3 | 0% | 0% | 100% | 1,452 KB | 8 (+0) |
| [purlis/purlis](https://github.com/purlis/purlis) | F D B | – | – | 41.5 | 69% | 80% | 100% | 1,034 KB | 12 (+0) |
| [Apeloff1/Skeleton](https://github.com/Apeloff1/Skeleton) | F F D | 0 | 41,691 | 37.9 | 0% | 0% | 25% | 3,975 KB | 1 (+0) |
| [modu-ai/moai-adk](https://github.com/modu-ai/moai-adk) | F F C | – | – | 30.0 | – | – | 85% | 263 KB | 1,264 (+0) |
| [HJewkes/titan-platform](https://github.com/HJewkes/titan-platform) | F F A | 0 | 43 | 29.7 | 0% | 0% | 99% | 29 KB | 0 (+0) |
| [goat-si/goat](https://github.com/goat-si/goat) | F C B | – | – | 26.3 | 70% | 65% | 95% | 3,196 KB | 197 (+0) |
| [l4ci/rota](https://github.com/l4ci/rota) | F F B | 0 | 2,520 | 26.2 | 5% | 0% | 98% | 64 KB | 4 (+0) |
| [coreplanelabs/switchboard](https://github.com/coreplanelabs/switchboard) | F F B | – | – | 20.6 | – | – | 99% | 884 KB | 5 (+0) |
| [bogdan-alexandrescu/SwarmCloud](https://github.com/bogdan-alexandrescu/SwarmCloud) | F F B | 0 | 251 | 19.1 | 0% | 0% | 100% | 2,702 KB | 0 (+0) |
| [nateprich-projects/command-center](https://github.com/nateprich-projects/command-center) | F F B | – | – | 18.2 | 14% | 0% | 99% | 1,120 KB | 0 (+0) |
| [giantswarm/beekeeper](https://github.com/giantswarm/beekeeper) | F F B | 0 | 3,913 | 16.6 | 0% | 0% | 100% | 22 KB | 0 (+0) |
| [Zennay/zCloud](https://github.com/Zennay/zCloud) | F F D | 0 | 0 | 16.2 | 10% | 0% | 12% | 279 KB | 0 (+0) |
| [kasofsk/chuggy](https://github.com/kasofsk/chuggy) | F F D | 0 | 914 | 16.0 | 0% | 0% | – | 124 KB | 2 (+0) |
| [gastownhall/gascity](https://github.com/gastownhall/gascity) | F F B | – | – | 15.5 | 61% | 0% | 90% | 2,326 KB | 1,621 (+4) |
| [cbusillo/codex-skills](https://github.com/cbusillo/codex-skills) | F F C | 0 | 0 | 14.6 | 0% | 0% | 100% | 598 KB | 5 (+0) |
| [zach-source/claude-factory](https://github.com/zach-source/claude-factory) | F F B | – | – | 14.5 | – | – | 99% | 703 KB | 4 (+0) |
| [martinambrus/haive](https://github.com/martinambrus/haive) | F F A | 0 | 10,026 | 14.4 | 67% | 0% | 97% | 289 KB | 5 (+0) |
| [uw-syfi/vibesys](https://github.com/uw-syfi/vibesys) | F F B | 0 | 1,295 | 13.1 | 0% | 0% | 79% | 242 KB | 149 (+0) |
| [crewship-ai/crewship](https://github.com/crewship-ai/crewship) | F F B | 0 | 14,001 | 12.1 | 0% | 0% | 98% | 166 KB | 5 (+0) |
| [kryptobaseddev/cleo](https://github.com/kryptobaseddev/cleo) | F F A | 0 | 2,019 | 12.0 | 0% | 0% | 93% | 317 KB | 160 (+0) |
| [Simple-With-Us/BotFleet](https://github.com/Simple-With-Us/BotFleet) | F E B | – | – | 12.0 | 69% | 28% | 99% | 1,052 KB | 4 (+0) |
| [david-engelmann/maidan](https://github.com/david-engelmann/maidan) | F F A | 0 | 838 | 11.7 | 0% | 0% | 99% | 262 KB | 11 (+0) |
| [buildd-ai/buildd](https://github.com/buildd-ai/buildd) | F F B | 0 | 95 | 11.1 | 0% | 0% | 100% | 640 KB | 2 (+0) |
| [stabem/GraphHelm](https://github.com/stabem/GraphHelm) | F F D | 0 | 231 | 9.6 | 0% | 0% | – | 454 KB | 1 (+0) |
| [wecreates/Money-factory](https://github.com/wecreates/Money-factory) | F F B | 0 | 160 | 9.3 | 0% | 0% | 75% | 66 KB | 0 (+0) |
| [obselate/tokate](https://github.com/obselate/tokate) | F F D | – | – | 9.1 | – | – | 98% | 43 KB | 1 (+0) |
| [itsOmidKarami/kraft](https://github.com/itsOmidKarami/kraft) | F F B | 0 | 367 | 8.4 | 0% | 0% | 95% | 185 KB | 16 (+0) |
| [Egoushka/chargehand](https://github.com/Egoushka/chargehand) | F F A | 0 | 994 | 8.0 | 0% | 0% | 92% | 78 KB | 1 (+0) |
| [kurone-kito/idd-skill](https://github.com/kurone-kito/idd-skill) | F F E | 0 | 889 | 7.6 | 57% | 0% | 98% | 636 KB | 11 (+0) |
| [AISquare-Studio/aisquare-cli](https://github.com/AISquare-Studio/aisquare-cli) | F F B | – | – | 6.7 | – | – | 89% | 682 KB | 6 (+0) |
| [on-par/software-factory](https://github.com/on-par/software-factory) | F F A | 0 | 2,221 | 6.7 | 0% | 0% | 100% | 161 KB | 7 (+0) |
| [ToanMobile/agent-workbench](https://github.com/ToanMobile/agent-workbench) | F F C | – | – | 6.4 | – | – | 88% | 688 KB | 2 (+0) |
| [shep-pm/shep-kelpie](https://github.com/shep-pm/shep-kelpie) | F F C | 0 | 0 | 5.8 | 0% | 0% | 100% | 42 KB | 0 (+0) |
| [G-Eskayo/marvin](https://github.com/G-Eskayo/marvin) | F F B | 0 | 1,067 | 5.7 | 15% | 0% | 98% | 111 KB | 3 (+0) |
| [fontanierh/atelier](https://github.com/fontanierh/atelier) | F F D | – | – | 5.0 | 0% | 0% | 100% | 154 KB | 4 (+0) |
| [cristiangirlea/harness](https://github.com/cristiangirlea/harness) | F F B | 0 | 2 | 4.8 | 0% | 0% | 97% | 53 KB | 3 (+0) |
| [saymyname-app/agent-factory](https://github.com/saymyname-app/agent-factory) | F F C | 0 | 7 | 4.8 | 0% | 0% | 98% | 485 KB | 0 (+0) |
| [beyond10x/conductor](https://github.com/beyond10x/conductor) | F F B | – | – | 4.7 | – | – | 100% | 1,536 KB | 0 (+0) |
| [Derek-X-Wang/wefty](https://github.com/Derek-X-Wang/wefty) | F F A | – | – | 4.5 | – | – | 100% | 269 KB | 0 (+0) |
| [sinsan-develop/Anvil](https://github.com/sinsan-develop/Anvil) | F F D | 0 | 25,013 | 4.5 | 0% | 0% | – | 204 KB | 0 (+0) |
| [henningfutrell/hopper](https://github.com/henningfutrell/hopper) | F F D | 0 | 4,503 | 4.3 | 0% | 0% | 41% | 142 KB | 1 (+0) |
| [mickeyyaya/evolve-loop](https://github.com/mickeyyaya/evolve-loop) | F E B | – | – | 4.2 | 46% | 0% | 80% | 86 KB | 8 (+0) |
| [raiki61/works-factory](https://github.com/raiki61/works-factory) | F F C | – | – | 4.2 | – | – | 100% | 180 KB | 1 (+0) |
| [drmoisan/drm-copilot](https://github.com/drmoisan/drm-copilot) | F F B | 0 | 11,200 | 4.1 | 0% | 0% | 98% | 24 KB | 0 (+0) |
| [PASAKON/Agents-Core](https://github.com/PASAKON/Agents-Core) | F F D | – | – | 4.1 | 12% | 0% | 0% | 206 KB | 0 (+0) |
| [Gulliby-development/baked](https://github.com/Gulliby-development/baked) | F F B | 0 | 0 | 3.9 | 0% | 0% | 99% | 981 KB | 2 (+0) |
| [brandonapol/saddle](https://github.com/brandonapol/saddle) | F F B | 0 | 6,923 | 3.8 | 20% | 0% | 98% | 21 KB | 3 (+0) |
| [dreadnought-foundry/bureau-pipeline](https://github.com/dreadnought-foundry/bureau-pipeline) | F F B | 0 | 6,574 | 3.8 | 18% | 0% | 97% | 1,028 KB | 0 (+0) |
| [repairman29/chump](https://github.com/repairman29/chump) | F F E | 0 | 6,746 | 3.7 | 0% | 0% | 98% | 645 KB | 0 (+0) |
| [AutoDevJapan/cc-pc-tools-rs](https://github.com/AutoDevJapan/cc-pc-tools-rs) | F F A | 0 | 40 | 3.2 | 0% | 0% | 98% | 370 KB | 0 (+0) |
| [keanji-x/neige-calm](https://github.com/keanji-x/neige-calm) | F F B | – | – | 3.1 | – | – | 79% | 312 KB | 1 (+0) |
| [rick-dev-creator/avala](https://github.com/rick-dev-creator/avala) | F F B | 0 | 692 | 3.1 | 0% | 0% | 83% | 1,423 KB | 1 (+0) |
| [feigi/fleet-plugin](https://github.com/feigi/fleet-plugin) | F F C | 0 | 527 | 2.9 | 0% | 0% | 96% | 215 KB | 1 (+0) |
| [melvenac/Self-Improving-Agent](https://github.com/melvenac/Self-Improving-Agent) | F F B | 0 | 4 | 2.9 | 0% | 0% | 96% | 127 KB | 0 (+0) |
| [noahdgrant/nightshift](https://github.com/noahdgrant/nightshift) | F F C | 0 | 40 | 2.7 | 0% | 0% | 99% | 50 KB | 1 (+0) |
| [a11ign/agent-org](https://github.com/a11ign/agent-org) | F F C | 0 | 0 | 2.6 | 0% | 0% | 97% | 249 KB | 0 (+0) |
| [Agent-Clubhouse/Goobers](https://github.com/Agent-Clubhouse/Goobers) | F F A | – | – | 2.6 | – | – | 97% | 243 KB | 9 (+0) |
| [Agrim-Intelligence/sigma](https://github.com/Agrim-Intelligence/sigma) | F F B | 0 | 1,486 | 2.6 | 0% | 0% | 96% | 734 KB | 2 (+0) |
| [marcogallotta/switchstand](https://github.com/marcogallotta/switchstand) | F F B | – | – | 2.6 | – | – | 99% | 87 KB | 0 (+0) |
| [chetwerikoff/orchestrator-pack](https://github.com/chetwerikoff/orchestrator-pack) | F F B | 0 | 1,080 | 2.4 | 15% | 0% | 99% | 725 KB | 1 (+0) |
| [ElectricJack/agent-queue](https://github.com/ElectricJack/agent-queue) | F F B | – | – | 2.4 | – | – | 79% | 416 KB | 9 (+0) |
| [G-ACE-inc/server-core](https://github.com/G-ACE-inc/server-core) | F F C | 0 | 7,985 | 2.0 | 0% | 0% | 74% | 50 KB | 0 (+0) |
| [aphrollo/aphrollo-tools](https://github.com/aphrollo/aphrollo-tools) | F F A | – | – | 1.9 | – | – | 98% | 149 KB | 0 (+0) |
| [handarbeit/fabrik](https://github.com/handarbeit/fabrik) | F F D | 0 | 945 | 1.9 | 0% | 0% | 0% | 287 KB | 25 (+0) |
| [HJewkes/agent-chat](https://github.com/HJewkes/agent-chat) | F F C | 0 | 58 | 1.8 | 0% | 0% | 99% | 271 KB | 0 (+0) |
| [Flip-Engineering/baton](https://github.com/Flip-Engineering/baton) | F F D | 0 | 1,023 | 1.7 | 0% | 0% | 80% | 348 KB | 1 (+0) |
| [akmaier/agent-m](https://github.com/akmaier/agent-m) | F F C | – | – | 1.6 | – | – | 100% | 190 KB | 2 (+0) |
| [racecraft-lab/racecraft-plugins-public](https://github.com/racecraft-lab/racecraft-plugins-public) | F F A | 0 | 4 | 1.6 | 0% | 0% | 100% | 298 KB | 5 (+0) |
| [masseater/msa](https://github.com/masseater/msa) | F F D | 0 | 0 | 1.3 | – | – | 48% | 26 KB | 0 (+0) |
| [James3014/Nexus-new](https://github.com/James3014/Nexus-new) | F F B | 0 | 0 | 1.2 | 0% | 0% | 100% | 1,060 KB | 0 (+0) |
| [kodmial/continuum](https://github.com/kodmial/continuum) | F F C | 0 | 505 | 1.1 | 0% | 0% | 85% | 687 KB | 0 (+0) |
| [myungjoo/HIL-Claw](https://github.com/myungjoo/HIL-Claw) | F F B | 0 | 5 | 1.0 | 0% | 0% | 100% | 101 KB | 0 (+0) |
| [OpenAgentsInc/openagents](https://github.com/OpenAgentsInc/openagents) | F F D | – | – | 1.0 | 31% | 23% | 0% | 448 KB | 471 (+0) |
| [phanlemanh/acceptance-gate-kit](https://github.com/phanlemanh/acceptance-gate-kit) | F F C | – | – | 1.0 | – | – | 94% | 697 KB | 0 (+0) |
| [rafalpodles/board-planner](https://github.com/rafalpodles/board-planner) | F F C | 0 | 190 | 1.0 | 0% | 0% | 97% | 104 KB | 4 (+0) |
| [R4yHarris/github-agent-roster](https://github.com/R4yHarris/github-agent-roster) | F F D | 0 | 36 | 0.9 | 0% | 0% | – | 710 KB | 1 (+0) |
| [creedants/pstack-t3](https://github.com/creedants/pstack-t3) | F F C | 0 | 4,348 | 0.7 | 0% | 0% | 99% | 57 KB | 21 (-1) |
| [floor/teamcli](https://github.com/floor/teamcli) | F F B | – | – | 0.7 | – | – | 74% | 461 KB | 2 (+0) |
| [jianghailong-xy/orbit](https://github.com/jianghailong-xy/orbit) | F D B | – | – | 0.6 | 62% | 85% | 89% | 996 KB | 9 (+0) |
| [turbokast/mythhelm](https://github.com/turbokast/mythhelm) | F F B | – | – | 0.6 | – | – | 98% | 54 KB | 0 (+0) |
| [bwsalmon/silo](https://github.com/bwsalmon/silo) | F F A | – | – | 0.5 | – | – | 100% | 29 KB | 0 (+0) |
| [MattFlower/limitless](https://github.com/MattFlower/limitless) | F F C | – | – | 0.5 | – | – | 98% | 165 KB | 0 (+0) |
| [ekayaprod/jules-agent-roster](https://github.com/ekayaprod/jules-agent-roster) | F F B | – | – | 0.4 | – | – | 95% | 66 KB | 4 (+0) |
| [frontiermaxxing/Nitely](https://github.com/frontiermaxxing/Nitely) | F F E | – | – | 0.4 | – | – | 75% | 336 KB | 1 (+0) |
| [ShipfoxHQ/shipfox](https://github.com/ShipfoxHQ/shipfox) | F F B | – | – | 0.4 | – | – | 89% | 489 KB | 90 (+0) |
| [rafarc21/fleetflare](https://github.com/rafarc21/fleetflare) | F F B | 0 | 121 | 0.3 | 0% | 0% | 92% | 504 KB | 0 (+0) |
| [unxed/lunobot](https://github.com/unxed/lunobot) | F B C | 0 | 312 | 0.3 | 88% | 36% | 90% | 156 KB | 2 (+0) |
| [wsp-labs/wsp](https://github.com/wsp-labs/wsp) | F F A | – | – | 0.2 | – | – | 89% | 163 KB | 16 (+0) |
| [alfianisnan26/claudepilot](https://github.com/alfianisnan26/claudepilot) | F F C | – | – | 0.1 | – | – | 100% | 472 KB | 0 (+0) |
| [bajoicheg/g-cdc](https://github.com/bajoicheg/g-cdc) | F F D | – | – | 0.1 | – | – | 20% | 154 KB | 0 (+0) |
| [nexus-substrate/nexus-agents](https://github.com/nexus-substrate/nexus-agents) | F F A | – | – | 0.1 | – | – | 100% | 127 KB | 26 (+0) |
| [AnEntrypoint/rs-plugkit](https://github.com/AnEntrypoint/rs-plugkit) | F F E | – | – | 0.0 | – | – | 99% | 509 KB | 0 (+0) |
| [byronxlg/unattended](https://github.com/byronxlg/unattended) | F F B | – | – | 0.0 | – | – | 91% | 43 KB | 0 (+0) |
| [Disinto/disinto](https://github.com/Disinto/disinto) | F F D | – | – | 0.0 | – | – | – | 80 KB | 0 (+0) |
| [DraconDev/pi-goal-list-loop-audit](https://github.com/DraconDev/pi-goal-list-loop-audit) | F F D | 0 | 1,139 | 0.0 | 0% | 0% | 39% | 554 KB | 31 (+0) |
| [fabrig-ai/temper](https://github.com/fabrig-ai/temper) | F F D | 0 | 25,282 | 0.0 | 62% | 0% | – | 209 KB | 0 (+0) |
| [hisamekms/dagq](https://github.com/hisamekms/dagq) | F F D | – | – | 0.0 | – | – | 4% | 474 KB | 0 (+0) |
| [illideristudios/chief-of-stuff](https://github.com/illideristudios/chief-of-stuff) | F F C | – | – | 0.0 | – | – | 96% | 99 KB | 1 (+0) |
| [janoist1/projectman](https://github.com/janoist1/projectman) | F F D | – | – | 0.0 | – | – | – | 320 KB | 0 (+0) |
| [kriscendobot/garden](https://github.com/kriscendobot/garden) | F F D | – | – | 0.0 | – | – | 0% | 673 KB | 3 (+0) |
| [leshchenko1979/agent-factories](https://github.com/leshchenko1979/agent-factories) | F F D | 0 | 0 | 0.0 | 0% | 0% | – | 1,044 KB | 1 (+0) |
| [pullboard-dev/pullboard](https://github.com/pullboard-dev/pullboard) | F F D | – | – | 0.0 | – | – | 28% | 308 KB | 853 (+0) |
| [renatobardi/oute-agent](https://github.com/renatobardi/oute-agent) | F F D | – | – | 0.0 | – | – | – | 56 KB | 0 (+0) |
| [sase-org/sase](https://github.com/sase-org/sase) | F F C | – | – | 0.0 | 33% | 0% | 50% | 88 KB | 6 (+0) |
| [shine2lay/temper-ai](https://github.com/shine2lay/temper-ai) | F F A | – | – | 0.0 | – | – | 92% | 254 KB | 0 (+0) |
| [tamago2022/tamago-shinchoku](https://github.com/tamago2022/tamago-shinchoku) | F C E | – | – | 0.0 | 79% | 95% | 94% | 51,042 KB | 0 (+0) |
| [tampajohn/chug](https://github.com/tampajohn/chug) | F C D | 0 | 2 | 0.0 | 96% | 26% | – | 202 KB | 5 (+0) |
| [Tolkoton/claude-cli-config](https://github.com/Tolkoton/claude-cli-config) | F F D | 0 | 2,785 | 0.0 | 0% | 0% | – | 116 KB | 0 (+0) |
| [UndefinedDatabase/remedy](https://github.com/UndefinedDatabase/remedy) | F F C | – | – | 0.0 | – | – | 90% | 319 KB | 1 (+0) |
| [VeigaPunk/shokunin](https://github.com/VeigaPunk/shokunin) | F F F | – | – | 0.0 | – | – | – | 110 KB | 0 (+0) |
| [widoriezebos/agentic-tools](https://github.com/widoriezebos/agentic-tools) | F F D | 0 | 0 | 0.0 | 0% | 0% | 42% | 268 KB | 0 (+0) |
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
