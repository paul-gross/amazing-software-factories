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
_315 repos, last measured 2026-12-16. Sorted by code lines on the median day. The [site](https://paul-gross.github.io/amazing-software-factories/) has the same data and sorts by anything._

### Assembly lines (315)

| Repository | Output · Autonomy · Discipline | Code lines/day | All lines/day | PRs/day | Night utilization | Day utilization | Main CI green | Largest file | Stars (week) |
|---|:-:|--:|--:|--:|--:|--:|--:|--:|--:|
| [Eden-Sun/agents-manager](https://github.com/Eden-Sun/agents-manager) | A E A | 120,380 | 137,498 | 2.9 | 42% | 24% | 86% | 232 KB | 2 (+0) |
| [sjawhar/legion](https://github.com/sjawhar/legion) | A C A | 71,140 | 100,410 | 24.2 | 78% | 60% | 92% | 225 KB | 8 (+0) |
| [jeong-sik/masc](https://github.com/jeong-sik/masc) | A F B | 61,136 | 100,192 | 192 | 31% | 43% | 100% | 2,294 KB | 5 (+0) |
| [rimio-ai/rimz](https://github.com/rimio-ai/rimz) | A E C | 48,978 | 100,376 | 21.3 | 50% | 4% | 100% | 630 KB | 39 (+0) |
| [GoogleCloudPlatform/scion](https://github.com/GoogleCloudPlatform/scion) | A D B | 48,788 | 51,472 | 81.6 | 63% | 34% | 94% | 6,075 KB | 2,218 (+6) |
| [cdknorow/coral](https://github.com/cdknorow/coral) | A D B | 45,551 | 51,954 | 0.2 | 60% | 21% | 97% | 140 KB | 81 (+14) |
| [michal-ciechan/Antiphon](https://github.com/michal-ciechan/Antiphon) | B E C | 39,629 | 144,914 | 0.1 | 58% | 30% | 50% | 647 KB | 1 (+0) |
| [compoundingtech/smalltalk](https://github.com/compoundingtech/smalltalk) | B C C | 39,145 | 134,200 | 66.1 | 78% | 50% | 61% | 1,742 KB | 4 (+0) |
| [loopx-project/loopx](https://github.com/loopx-project/loopx) | B D B | 37,912 | 47,933 | 71.0 | 62% | 62% | 76% | 2,374 KB | 6,864 (+0) |
| [bobmatnyc/trusty-tools](https://github.com/bobmatnyc/trusty-tools) | B B C | 35,507 | 42,649 | 38.2 | 86% | 29% | 100% | 637 KB | 25 (+0) |
| [hivecommons/hive](https://github.com/hivecommons/hive) | B F B | 32,441 | 46,450 | 111 | 35% | 40% | 92% | 7,561 KB | 104 (+0) |
| [hornjason/pai-harness](https://github.com/hornjason/pai-harness) | B F B | 30,140 | 39,726 | 28.2 | 39% | 5% | 97% | 597 KB | 0 (+0) |
| [rrnewton/agent-utils](https://github.com/rrnewton/agent-utils) | B E D | 28,287 | 57,373 | 0.1 | 45% | 5% | 0% | 5,192 KB | 3 (+0) |
| [ifdotpy/codex-studio](https://github.com/ifdotpy/codex-studio) | B D D | 27,437 | 116,913 | 14.7 | 69% | 49% | 6% | 246 KB | 4 (+0) |
| [bllshttng/fno](https://github.com/bllshttng/fno) | B D C | 26,047 | 37,585 | 41.7 | 66% | 38% | 96% | 546 KB | 2 (+0) |
| [Synapsium-Labs/ccrc-pwa](https://github.com/Synapsium-Labs/ccrc-pwa) | B C B | 25,909 | 44,353 | 37.2 | 79% | 60% | 96% | 904 KB | 6 (+0) |
| [OmniNode-ai/omnimarket](https://github.com/OmniNode-ai/omnimarket) | B B B | 22,698 | 44,925 | 49.4 | 86% | 59% | 89% | 554 KB | 2 (+0) |
| [ThomasMichon/copilot-extensions](https://github.com/ThomasMichon/copilot-extensions) | B C D | 22,673 | 84,765 | 102 | 76% | 60% | 56% | 316 KB | 4 (+0) |
| [bllshttng/footnote](https://github.com/bllshttng/footnote) | B C B | 22,596 | 27,897 | 44.1 | 77% | 40% | 97% | 552 KB | 2 (+0) |
| [yotamleo-org/Himmel](https://github.com/yotamleo-org/Himmel) | B B C | 22,357 | 25,937 | 18.1 | 82% | 39% | 100% | 368 KB | 15 (+0) |
| [natepiano/claude_commands](https://github.com/natepiano/claude_commands) | B E D | 21,905 | 49,365 | 0.0 | 48% | 60% | – | 575 KB | 2 (+0) |
| [alexec/Agents](https://github.com/alexec/Agents) | B E D | 21,849 | 36,813 | 64.4 | 50% | 54% | 81% | 20,146 KB | 1 (+0) |
| [BlackBeltTechnology/pi-agent-dashboard](https://github.com/BlackBeltTechnology/pi-agent-dashboard) | B E C | 21,708 | 55,588 | 4.8 | 53% | 25% | 58% | 3,327 KB | 369 (+1) |
| [constellation-works/orbit](https://github.com/constellation-works/orbit) | B E A | 21,083 | 48,893 | 176 | 43% | 42% | 88% | 362 KB | 25 (+0) |
| [leodearden/dark-factory](https://github.com/leodearden/dark-factory) | B C D | 20,832 | 26,427 | 0.0 | 77% | 38% | – | 1,039 KB | 2 (+0) |
| [Volpestyle/clankie](https://github.com/Volpestyle/clankie) | B E C | 20,322 | 73,258 | 19.2 | 57% | 9% | 69% | 318 KB | 1 (+0) |
| [sbluemin/fleet-harness](https://github.com/sbluemin/fleet-harness) | C F C | 19,574 | 28,002 | 24.6 | 28% | 27% | 100% | 780 KB | 18 (+0) |
| [jikig-ai/soleur](https://github.com/jikig-ai/soleur) | C F C | 18,874 | 50,902 | 14.0 | 33% | 51% | 100% | 544 KB | 23 (+1) |
| [TheCrimsonKing92/mcg-agent-orchestrator](https://github.com/TheCrimsonKing92/mcg-agent-orchestrator) | C B D | 18,738 | 19,738 | 0.0 | 84% | 37% | – | 203 KB | 0 (+0) |
| [itismyfield/AgentDesk](https://github.com/itismyfield/AgentDesk) | C A C | 17,914 | 27,297 | 20.5 | 90% | 34% | 100% | 272 KB | 11 (+0) |
| [alexwaumann/code-foundry](https://github.com/alexwaumann/code-foundry) | C F C | 17,788 | 24,930 | 13.4 | 27% | 0% | 65% | 346 KB | 0 (+0) |
| [FairladyZ625/harness-anything](https://github.com/FairladyZ625/harness-anything) | C C C | 17,601 | 24,542 | 19.2 | 72% | 57% | 100% | 103 KB | 233 (+0) |
| [digitaldrywood/detent](https://github.com/digitaldrywood/detent) | C F D | 16,990 | 20,323 | 1.7 | 15% | 30% | 25% | 277 KB | 20 (+0) |
| [Small-Tale/hotsheet2](https://github.com/Small-Tale/hotsheet2) | C E B | 16,596 | 28,533 | 0.0 | 55% | 26% | 73% | 523 KB | 0 (+0) |
| [modu-ai/moai-adk](https://github.com/modu-ai/moai-adk) | C C C | 16,425 | 22,595 | 5.7 | 79% | 49% | 85% | 331 KB | 1,275 (-1) |
| [dreadnought-foundry/bureau-pipeline](https://github.com/dreadnought-foundry/bureau-pipeline) | C F B | 16,376 | 17,348 | 8.9 | 36% | 5% | 89% | 1,157 KB | 0 (+0) |
| [atomantic/PortOS](https://github.com/atomantic/PortOS) | C F B | 16,330 | 27,370 | 140 | 29% | 11% | 98% | 147 KB | 79 (+0) |
| [xianxu/ariadne](https://github.com/xianxu/ariadne) | C B D | 16,324 | 43,706 | 0.0 | 86% | 66% | – | 102 KB | 0 (+0) |
| [MeloMar-IT/spaghetti-code-foundry](https://github.com/MeloMar-IT/spaghetti-code-foundry) | C E C | 15,299 | 16,389 | 5.0 | 46% | 48% | 56% | 438 KB | 0 (+0) |
| [deeeed/farmslot](https://github.com/deeeed/farmslot) | C D C | 14,975 | 30,704 | 25.6 | 60% | 28% | 95% | 3,196 KB | 6 (+0) |
| [intellibitz/susi](https://github.com/intellibitz/susi) | C E C | 14,808 | 62,016 | 30.6 | 45% | 12% | 62% | 65 KB | 3 (+0) |
| [preloop/preloop](https://github.com/preloop/preloop) | C F B | 13,903 | 18,073 | 19.1 | 13% | 21% | 97% | 609 KB | 103 (+1) |
| [coleam00/Archon](https://github.com/coleam00/Archon) | C F A | 13,542 | 22,886 | 32.1 | 68% | 0% | 99% | 46 KB | 24,126 (+6) |
| [megamen32/agent-herder](https://github.com/megamen32/agent-herder) | C E C | 13,458 | 20,591 | 13.1 | 45% | 25% | 91% | 6,837 KB | 1 (+0) |
| [fmogensen/ASF](https://github.com/fmogensen/ASF) | C E C | 13,417 | 35,815 | 55.1 | 44% | 17% | 98% | 325 KB | 3 (+0) |
| [pmark/arcadia](https://github.com/pmark/arcadia) | C F B | 13,212 | 13,300 | 16.0 | 68% | 4% | 94% | 330 KB | 1 (+0) |
| [joemooney/aida](https://github.com/joemooney/aida) | C B B | 13,150 | 14,473 | 35.6 | 81% | 45% | 94% | 733 KB | 8 (+0) |
| [yotamleo/Himmel](https://github.com/yotamleo/Himmel) | C C C | 13,125 | 20,524 | 68.5 | 72% | 67% | 100% | 4,357 KB | 15 (+0) |
| [dimipaun/fugaro](https://github.com/dimipaun/fugaro) | C E A | 13,122 | 18,602 | 89.2 | 48% | 46% | 90% | 430 KB | 0 (+0) |
| [8007342/tillandsias](https://github.com/8007342/tillandsias) | C C E | 12,965 | 18,622 | 41.7 | 71% | 24% | 76% | 1,903 KB | 6 (+0) |
| [thewoolleyman/livespec-orchestrator-beads-fabro](https://github.com/thewoolleyman/livespec-orchestrator-beads-fabro) | C B A | 12,909 | 217,522 | 61.1 | 90% | 42% | 100% | 158 KB | 0 (+0) |
| [chnlich/charlie-bot](https://github.com/chnlich/charlie-bot) | C D C | 12,866 | 25,944 | 70.8 | 69% | 50% | 66% | 299 KB | 8 (+0) |
| [shubhodeep1/coding-workflows](https://github.com/shubhodeep1/coding-workflows) | C D B | 12,693 | 16,476 | 44.5 | 61% | 30% | 100% | 1,623 KB | 2 (+0) |
| [volkb79-2/vbpub](https://github.com/volkb79-2/vbpub) | C F D | 12,207 | 20,349 | 0.0 | 70% | 0% | – | 1,269 KB | 0 (+0) |
| [developmentconexus-ops/conexus](https://github.com/developmentconexus-ops/conexus) | C E B | 11,943 | 83,536 | 19.1 | 42% | 8% | 84% | 41 KB | 0 (+0) |
| [SimulatorLife/AutoDev](https://github.com/SimulatorLife/AutoDev) | C F D | 11,893 | 24,537 | 0.4 | 24% | 11% | 10% | 1,406 KB | 1 (+0) |
| [jacobhausler/hermes-workflows](https://github.com/jacobhausler/hermes-workflows) | C C C | 11,849 | 14,617 | 11.2 | 80% | 4% | 100% | 1,055 KB | 11 (+0) |
| [vtmocanu/uzi](https://github.com/vtmocanu/uzi) | C F B | 11,688 | 12,739 | 15.1 | 0% | 42% | 98% | 2,221 KB | 165 (+5) |
| [subgentic/coral](https://github.com/subgentic/coral) | C C B | 11,396 | 13,825 | 0.0 | 72% | 58% | 88% | 268 KB | 137 (+0) |
| [ticoteam/tico](https://github.com/ticoteam/tico) | C E B | 11,101 | 16,029 | 63.6 | 42% | 10% | 98% | 422 KB | 1 (+0) |
| [devbasex/ai-plugins](https://github.com/devbasex/ai-plugins) | C C B | 10,906 | 35,114 | 41.2 | 78% | 9% | 96% | 617 KB | 1 (+0) |
| [crewship-ai/crewship](https://github.com/crewship-ai/crewship) | C F B | 10,504 | 19,026 | 8.6 | 45% | 0% | 100% | 168 KB | 6 (+0) |
| [JosiahAllard/Agentic-Project_Manager-Kit](https://github.com/JosiahAllard/Agentic-Project_Manager-Kit) | C B D | 10,464 | 18,086 | 0.0 | 84% | 11% | – | 443 KB | 0 |
| [sleep2agi/agent-network](https://github.com/sleep2agi/agent-network) | C F B | 10,203 | 12,009 | 20.8 | 16% | 42% | 82% | 1,025 KB | 130 (+0) |
| [favcrm/cadence](https://github.com/favcrm/cadence) | D F C | 9,965 | 14,949 | 27.9 | 30% | 0% | 99% | 670 KB | 1 (+0) |
| [mobasak/fabrik](https://github.com/mobasak/fabrik) | D F C | 9,648 | 40,290 | 0.0 | 40% | 25% | 100% | 550 KB | 1 (+0) |
| [platform-q-ai/quecto](https://github.com/platform-q-ai/quecto) | D D C | 9,286 | 14,960 | 9.0 | 68% | 5% | 100% | 49 KB | 3 (+0) |
| [mrinaldi2/gravity](https://github.com/mrinaldi2/gravity) | D E D | 9,059 | 11,177 | 0.3 | 68% | 0% | 30% | 17 KB | 0 (+0) |
| [apiad/aegis](https://github.com/apiad/aegis) | D C B | 9,043 | 10,188 | 10.6 | 78% | 4% | 72% | 343 KB | 22 (+0) |
| [mindattic/MindAttic.Orchestrator](https://github.com/mindattic/MindAttic.Orchestrator) | D E D | 8,982 | 30,398 | 0.0 | 75% | 10% | 0% | 367 KB | 0 (+0) |
| [beadhive/beadhive](https://github.com/beadhive/beadhive) | D F D | 8,970 | 37,050 | 0.0 | 35% | 7% | 44% | 314 KB | 33 (+0) |
| [manaty/ameesh](https://github.com/manaty/ameesh) | D D B | 8,780 | 12,593 | 20.3 | 60% | 41% | 100% | 1,167 KB | 0 (+0) |
| [fullsend-ai/fullsend](https://github.com/fullsend-ai/fullsend) | D F B | 8,765 | 11,865 | 10.6 | 20% | 34% | 86% | 439 KB | 199 (+1) |
| [AndrewDryga/coop](https://github.com/AndrewDryga/coop) | D F C | 8,095 | 21,552 | 0.1 | 25% | 0% | 70% | 755 KB | 100 (+0) |
| [integry/propr](https://github.com/integry/propr) | D F B | 7,782 | 14,063 | 13.1 | 15% | 19% | 100% | 4,314 KB | 58 (+2) |
| [arul28/ADE](https://github.com/arul28/ADE) | D F C | 7,543 | 11,184 | 17.2 | 32% | 14% | 99% | 8,727 KB | 147 (+0) |
| [kamilkreiser/Wednesday](https://github.com/kamilkreiser/Wednesday) | D F F | 7,441 | 144,393 | 0.0 | 55% | 8% | – | 20,740 KB | 0 (+0) |
| [Latand/delegatus](https://github.com/Latand/delegatus) | D E B | 7,408 | 42,460 | 18.0 | 47% | 0% | 95% | 1,272 KB | 46 (+0) |
| [Richards-LLC/cassy](https://github.com/Richards-LLC/cassy) | D F C | 7,306 | 15,853 | 10.0 | 48% | 6% | 100% | 2,284 KB | 0 (+0) |
| [dmlguq456/hearting](https://github.com/dmlguq456/hearting) | D F C | 7,242 | 10,892 | 26.6 | 36% | 0% | 99% | 582 KB | 10 (+0) |
| [verkyyi/claude-fleet](https://github.com/verkyyi/claude-fleet) | D C C | 7,032 | 12,260 | 10.7 | 73% | 35% | 100% | 653 KB | 2 (+0) |
| [CartagoGit/DelendAI](https://github.com/CartagoGit/DelendAI) | D C A | 6,986 | 12,743 | 61.0 | 74% | 0% | 100% | 59 KB | 1 (+0) |
| [tdduydev/xdev-hive](https://github.com/tdduydev/xdev-hive) | D F B | 6,903 | 84,844 | 21.0 | 1% | 0% | 84% | 213 KB | 0 (+0) |
| [qiangli/yoke](https://github.com/qiangli/yoke) | D C D | 6,441 | 12,631 | 0.0 | 72% | 28% | 0% | 621 KB | 1 (+0) |
| [ldecorps/swarmforgevc](https://github.com/ldecorps/swarmforgevc) | D D C | 6,353 | 18,397 | 0.0 | 70% | 13% | 100% | 226 KB | 1 (+0) |
| [mixpeek/amux](https://github.com/mixpeek/amux) | D C D | 6,343 | 9,002 | 1.2 | 70% | 48% | 46% | 5,040 KB | 591 (+1) |
| [agent-sh/tower-crane](https://github.com/agent-sh/tower-crane) | D B B | 6,309 | 8,397 | 16.1 | 83% | 22% | 100% | 151 KB | 0 (+0) |
| [hcipengm/cogneva](https://github.com/hcipengm/cogneva) | D F D | 6,274 | 12,811 | 0.0 | 28% | 0% | 19% | 1,692 KB | 37 (+0) |
| [Kangentic/kangentic](https://github.com/Kangentic/kangentic) | D F B | 6,148 | 18,943 | 12.0 | 6% | 7% | 99% | 632 KB | 166 (+0) |
| [diy-agent/diy](https://github.com/diy-agent/diy) | D F C | 5,999 | 11,394 | 17.2 | 9% | 23% | 100% | 190 KB | 0 (+0) |
| [schiste/Aethyme](https://github.com/schiste/Aethyme) | D F C | 5,995 | 8,684 | 21.8 | 9% | 47% | 93% | 1,100 KB | 0 (+0) |
| [zajca/pohunek](https://github.com/zajca/pohunek) | D D B | 5,963 | 10,891 | 9.5 | 65% | 19% | 85% | 1,236 KB | 11 (+0) |
| [VargaFoundation/choregos](https://github.com/VargaFoundation/choregos) | D F B | 5,901 | 24,640 | 27.6 | 33% | 0% | 76% | 270 KB | 0 (+0) |
| [stranske/Orchestrator](https://github.com/stranske/Orchestrator) | D F B | 5,847 | 9,559 | 13.1 | 69% | 7% | 100% | 448 KB | 0 (+0) |
| [genaforvena/mishe-tauftauf](https://github.com/genaforvena/mishe-tauftauf) | D B C | 5,807 | 9,009 | 0.0 | 86% | 12% | 57% | 422 KB | 6 (+0) |
| [taneliang/farcooler](https://github.com/taneliang/farcooler) | D F C | 5,790 | 11,305 | 0.0 | 34% | 28% | 91% | 590 KB | 1 (+0) |
| [pom11/hscc](https://github.com/pom11/hscc) | D D B | 5,697 | 7,061 | 21.5 | 62% | 0% | 98% | 359 KB | 8 (+0) |
| [craigoley/remudero](https://github.com/craigoley/remudero) | D B C | 5,629 | 11,738 | 99.2 | 83% | 61% | 100% | 5,251 KB | 0 (+0) |
| [hurttlocker/o8](https://github.com/hurttlocker/o8) | D F C | 5,606 | 7,216 | 21.0 | 40% | 24% | 59% | 388 KB | 20 (+0) |
| [vantt/forgent](https://github.com/vantt/forgent) | D F D | 5,538 | 24,433 | 0.0 | 17% | 23% | 26% | 299 KB | 0 (+0) |
| [passioncode-ai/fabric](https://github.com/passioncode-ai/fabric) | D E C | 5,497 | 15,594 | 0.5 | 46% | 6% | 93% | 5,711 KB | 1 (+0) |
| [Jason-Vaughan/TangleClaw](https://github.com/Jason-Vaughan/TangleClaw) | D F B | 5,354 | 5,325 | 9.6 | 27% | 0% | 74% | 939 KB | 15 (+0) |
| [curie-eng/curie](https://github.com/curie-eng/curie) | D F B | 5,339 | 24,253 | 12.5 | 45% | 10% | 100% | 949 KB | 54 (+0) |
| [SocialGouv/iterion](https://github.com/SocialGouv/iterion) | D F C | 5,009 | 27,289 | 14.5 | 0% | 6% | 87% | 697 KB | 20 (+0) |
| [medici-finance/assay](https://github.com/medici-finance/assay) | E F B | 4,906 | 5,828 | 28.5 | 13% | 0% | 94% | 239 KB | 7 (+0) |
| [code-yeongyu/oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent) | E E C | 4,531 | 20,379 | 53.7 | 45% | 27% | 69% | 1,526 KB | 71,531 (+7) |
| [paul-gross/blizzard](https://github.com/paul-gross/blizzard) | E C B | 4,507 | 50,838 | 13.3 | 74% | 23% | 77% | 159 KB | 7 (+0) |
| [Sfaiug/agentkit](https://github.com/Sfaiug/agentkit) | E C D | 4,474 | 6,810 | 48.9 | 78% | 42% | 43% | 578 KB | 3 (+0) |
| [cryptob1/graphyard](https://github.com/cryptob1/graphyard) | E E C | 4,464 | 7,743 | 0.0 | 57% | 38% | 73% | 138 KB | 1 (+0) |
| [nedschorus/nedschorus](https://github.com/nedschorus/nedschorus) | E C D | 4,431 | 8,082 | 66.4 | 82% | 20% | – | 294 KB | 3 (+0) |
| [taskqorg/taskq](https://github.com/taskqorg/taskq) | E C C | 4,306 | 50,938 | 31.0 | 75% | 0% | 95% | 538 KB | 0 (+0) |
| [HiromiShikata/npm-cli-github-issue-tower-defence-management](https://github.com/HiromiShikata/npm-cli-github-issue-tower-defence-management) | E F A | 4,211 | 7,082 | 9.7 | 63% | 12% | 98% | 194 KB | 0 (+0) |
| [daintreehq/daintree](https://github.com/daintreehq/daintree) | E F A | 3,961 | 8,265 | 26.0 | 34% | 0% | 96% | 430 KB | 93 (+1) |
| [Consiliency/agent-harness](https://github.com/Consiliency/agent-harness) | E F B | 3,920 | 4,578 | 19.2 | 86% | 0% | 99% | 1,450 KB | 1 (+0) |
| [repairman29/chump](https://github.com/repairman29/chump) | E E E | 3,728 | 9,102 | 12.9 | 46% | 29% | 97% | 687 KB | 0 (+0) |
| [MoonLadderStudios/MoonMind](https://github.com/MoonLadderStudios/MoonMind) | E F C | 3,611 | 4,836 | 8.4 | 29% | 38% | 70% | 1,273 KB | 13 (+0) |
| [griffinwork40/agent-afk](https://github.com/griffinwork40/agent-afk) | E F A | 3,163 | 3,529 | 18.9 | 0% | 4% | 90% | 67 KB | 70 (+1) |
| [benmarte/talos](https://github.com/benmarte/talos) | E F B | 3,156 | 4,033 | 7.2 | 30% | 21% | 98% | 731 KB | 5 (+1) |
| [swarmgraph/yoyodyne](https://github.com/swarmgraph/yoyodyne) | E F B | 3,054 | 8,610 | 92.1 | 55% | 0% | 100% | 690 KB | 1 (+0) |
| [teststuffstash/homelab](https://github.com/teststuffstash/homelab) | E F C | 3,017 | 4,914 | 24.8 | 22% | 6% | 98% | 616 KB | 0 (+0) |
| [Yeachan-Heo/oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode) | E F B | 2,991 | 3,599 | 7.4 | 48% | 0% | 79% | 4,359 KB | 41,376 (+13) |
| [platypeeps/sd-ai-command-pack](https://github.com/platypeeps/sd-ai-command-pack) | E E C | 2,935 | 3,350 | 14.1 | 59% | 41% | 100% | 252 KB | 1 (+0) |
| [BlueTeam-OU/agent-fabric](https://github.com/BlueTeam-OU/agent-fabric) | E F C | 2,894 | 4,557 | 9.5 | 48% | 50% | 97% | 198 KB | 1 (+0) |
| [scbrown/shantytown](https://github.com/scbrown/shantytown) | E F B | 2,866 | 3,948 | 8.9 | 72% | 0% | 100% | 716 KB | 0 (+0) |
| [asklokesh/loki-mode](https://github.com/asklokesh/loki-mode) | E F C | 2,822 | 20,564 | 1.0 | 59% | 0% | 98% | 282 KB | 1,136 (+0) |
| [JKershaw/LinearViewer](https://github.com/JKershaw/LinearViewer) | E F B | 2,710 | 12,311 | 9.6 | 26% | 0% | 100% | 1,182 KB | 2 (+0) |
| [knacklabs/symphony-forge](https://github.com/knacklabs/symphony-forge) | E F C | 2,609 | 7,048 | 16.6 | 34% | 53% | 55% | 540 KB | 12 (+0) |
| [gbvraju/agk](https://github.com/gbvraju/agk) | E E A | 2,555 | 4,169 | 16.1 | 81% | 12% | 97% | 292 KB | 1 (+0) |
| [Amit-Roy/agent-console](https://github.com/Amit-Roy/agent-console) | E F B | 2,357 | 11,336 | 9.1 | 66% | 0% | 86% | 680 KB | 1 (+0) |
| [l4ci/rota](https://github.com/l4ci/rota) | E F B | 2,339 | 4,361 | 29.4 | 53% | 0% | 96% | 65 KB | 4 (+0) |
| [G-Eskayo/marvin](https://github.com/G-Eskayo/marvin) | E F B | 2,320 | 4,465 | 6.2 | 67% | 0% | 100% | 133 KB | 3 (+0) |
| [zeyxx/CYNIC](https://github.com/zeyxx/CYNIC) | E E C | 2,271 | 3,736 | 1.3 | 41% | 0% | 76% | 83 KB | 1 (+0) |
| [rxm7706/local-recipes](https://github.com/rxm7706/local-recipes) | E E A | 2,245 | 39,935 | 5.6 | 57% | 0% | 98% | 451 KB | 0 (+0) |
| [thoerwink8/fleet-dao](https://github.com/thoerwink8/fleet-dao) | E F B | 2,234 | 5,433 | 12.0 | 38% | 0% | 71% | 169 KB | 2 (+0) |
| [kuhlman-labs/fishhawk](https://github.com/kuhlman-labs/fishhawk) | E F B | 2,225 | 8,790 | 9.4 | 29% | 0% | 99% | 800 KB | 9 (+0) |
| [5throck/ai-workspace-standards](https://github.com/5throck/ai-workspace-standards) | E F B | 2,215 | 12,471 | 17.5 | 38% | 0% | 96% | 649 KB | 28 (+0) |
| [andromarces/agent-loops](https://github.com/andromarces/agent-loops) | E F D | 2,156 | 4,457 | 5.6 | 66% | 0% | – | 92 KB | 3 (+0) |
| [Johnprempeh2/gs-agentic-manager](https://github.com/Johnprempeh2/gs-agentic-manager) | E D B | 2,150 | 69,901 | 10.6 | 70% | 11% | 96% | 1,457 KB | 0 (+0) |
| [ijun17/centralu](https://github.com/ijun17/centralu) | E F C | 2,136 | 10,518 | 9.6 | 11% | 0% | 97% | 628 KB | 1 (+0) |
| [Claudfather/Claudlobby](https://github.com/Claudfather/Claudlobby) | E F B | 2,132 | 6,271 | 11.2 | 8% | 0% | 99% | 384 KB | 0 (+0) |
| [yeetsoft/hatch](https://github.com/yeetsoft/hatch) | E F B | 2,004 | 15,062 | 25.5 | 61% | 0% | 90% | 476 KB | 1 (+0) |
| [jordansmall/spindrift](https://github.com/jordansmall/spindrift) | E F B | 1,935 | 3,997 | 18.4 | 16% | 0% | 76% | 101 KB | 5 (+0) |
| [ShiftLead/shiftlead](https://github.com/ShiftLead/shiftlead) | E F B | 1,807 | 9,615 | 0.0 | 61% | 0% | 97% | 831 KB | 0 (+0) |
| [thefrederiksen/devthrottle](https://github.com/thefrederiksen/devthrottle) | E F D | 1,789 | 33,186 | 23.4 | 56% | 6% | 50% | 3,082 KB | 110 (+0) |
| [xiechimon/pacman](https://github.com/xiechimon/pacman) | E F A | 1,762 | 7,082 | 24.2 | 27% | 0% | 93% | 121 KB | 3 (+0) |
| [TrebuchetDynamics/autowork](https://github.com/TrebuchetDynamics/autowork) | E F D | 1,741 | 10,006 | 0.0 | 17% | 7% | 0% | 535 KB | 1 (+0) |
| [lukemcqueen/hermes-cortex](https://github.com/lukemcqueen/hermes-cortex) | E F D | 1,649 | 4,309 | 0.0 | 47% | 15% | 0% | 474 KB | 4 (+0) |
| [stranske/Workflows](https://github.com/stranske/Workflows) | E F C | 1,519 | 3,338 | 34.5 | 48% | 0% | 100% | 394 KB | 1 (+0) |
| [handline-dev/handline](https://github.com/handline-dev/handline) | E F A | 1,434 | 11,329 | 28.2 | 48% | 5% | 99% | 46 KB | 0 (+0) |
| [0xb1ob/picp](https://github.com/0xb1ob/picp) | E E B | 1,372 | 2,278 | 6.1 | 48% | 0% | 94% | 98 KB | 0 (+0) |
| [Simon-McIntosh/reckon](https://github.com/Simon-McIntosh/reckon) | E F D | 1,145 | 3,081 | 0.0 | 17% | 0% | 0% | 3,286 KB | 0 (+0) |
| [nikhilsoman/synlynk](https://github.com/nikhilsoman/synlynk) | E F B | 1,121 | 3,552 | 11.2 | 38% | 0% | 83% | 291 KB | 1 (+0) |
| [laceyenterprises/adversarial-review](https://github.com/laceyenterprises/adversarial-review) | E F B | 1,094 | 2,220 | 15.3 | 32% | 0% | 91% | 451 KB | 1 (+0) |
| [gilcambe/nexia](https://github.com/gilcambe/nexia) | F F C | 976 | 2,602 | 13.5 | 36% | 0% | 86% | 512 KB | 0 (+0) |
| [rjmurillo/ai-agents](https://github.com/rjmurillo/ai-agents) | F F B | 970 | 17,795 | 16.6 | 28% | 0% | 97% | 1,129 KB | 51 (+0) |
| [cLazyZombie/aaa](https://github.com/cLazyZombie/aaa) | F F C | 960 | 1,334 | 0.0 | 47% | 21% | 83% | 143 KB | 0 (+0) |
| [Dicklesworthstone/ntm](https://github.com/Dicklesworthstone/ntm) | F F D | 833 | 5,315 | 0.0 | 10% | 0% | 33% | 1,692 KB | 476 (+0) |
| [perfectuser21/cecelia](https://github.com/perfectuser21/cecelia) | F F B | 772 | 3,087 | 10.3 | 26% | 0% | 90% | 151 KB | 0 (+0) |
| [HJewkes/titan-platform](https://github.com/HJewkes/titan-platform) | F F A | 769 | 24,366 | 5.7 | 11% | 0% | 100% | 29 KB | 0 (+0) |
| [takecchi/alteroid](https://github.com/takecchi/alteroid) | F F A | 768 | 2,071 | 3.3 | 0% | 0% | 96% | 353 KB | 1 (+0) |
| [mssoka/gru-command](https://github.com/mssoka/gru-command) | F F B | 766 | 1,888 | 2.4 | 16% | 0% | 89% | 829 KB | 0 (+0) |
| [yukimemi/magi](https://github.com/yukimemi/magi) | F F C | 714 | 1,551 | 9.0 | 50% | 0% | 98% | 1,113 KB | 2 (+0) |
| [leshchenko1979/opencrabs-dev-factory](https://github.com/leshchenko1979/opencrabs-dev-factory) | F F D | 682 | 2,287 | 0.9 | 0% | 0% | – | 181 KB | 0 (+0) |
| [ztrange/veri](https://github.com/ztrange/veri) | F F B | 617 | 4,036 | 23.6 | 24% | 0% | 97% | 50 KB | 0 (+0) |
| [rjwalters/loom](https://github.com/rjwalters/loom) | F F C | 593 | 1,815 | 23.7 | 48% | 0% | 99% | 705 KB | 13 (+0) |
| [ptr727/ProjectTemplate](https://github.com/ptr727/ProjectTemplate) | F F B | 589 | 2,358 | 13.7 | 15% | 0% | 98% | 126 KB | 1 (+0) |
| [ShiroDoromoto/amenbo](https://github.com/ShiroDoromoto/amenbo) | F F C | 561 | 3,041 | 9.9 | 56% | 0% | 97% | 1,018 KB | 3 (+0) |
| [popcre/ai-devops](https://github.com/popcre/ai-devops) | F F B | 495 | 1,798 | 18.4 | 41% | 40% | 100% | 126 KB | 0 (+0) |
| [R4yHarris/github-agent-roster](https://github.com/R4yHarris/github-agent-roster) | F F D | 488 | 581 | 1.7 | 14% | 24% | – | 742 KB | 1 (+0) |
| [argszero/emrg](https://github.com/argszero/emrg) | F F B | 455 | 1,426 | 9.0 | 23% | 20% | 98% | 557 KB | 16 (+0) |
| [kryptobaseddev/cleo](https://github.com/kryptobaseddev/cleo) | F F A | 446 | 8,848 | 6.3 | 41% | 0% | 90% | 341 KB | 160 (+0) |
| [sainteye/clawdline](https://github.com/sainteye/clawdline) | F F C | 392 | 25,991 | 0.0 | 70% | 0% | 56% | 20,387 KB | 4 (+0) |
| [maba-pag/owlbear](https://github.com/maba-pag/owlbear) | F F B | 362 | 2,223 | 6.0 | 26% | 12% | 100% | 261 KB | 3 (+0) |
| [JacobStephens2/thirdshift](https://github.com/JacobStephens2/thirdshift) | F F B | 361 | 710 | 4.7 | 0% | 0% | 97% | 655 KB | 5 (+0) |
| [newsdayads/tigeriq-ai-lab](https://github.com/newsdayads/tigeriq-ai-lab) | F F C | 357 | 1,169 | 8.1 | 0% | 0% | 99% | 578 KB | 2 (+0) |
| [Userfrom1995/RandomLabs](https://github.com/Userfrom1995/RandomLabs) | F F C | 329 | 1,280 | 0.9 | 0% | 0% | 90% | 3,845 KB | 1 (+0) |
| [Gharib89/skills](https://github.com/Gharib89/skills) | F F B | 301 | 2,419 | 5.9 | 24% | 0% | 100% | 45 KB | 0 (+0) |
| [Egoushka/chargehand](https://github.com/Egoushka/chargehand) | F F A | 292 | 1,447 | 3.9 | 32% | 0% | 93% | 82 KB | 1 (+0) |
| [jonathanbranam/bridle](https://github.com/jonathanbranam/bridle) | F F C | 284 | 474 | 0.0 | 0% | 0% | 98% | 272 KB | 0 (+0) |
| [picoduck/wollipog](https://github.com/picoduck/wollipog) | F F B | 270 | 1,492 | 11.2 | 0% | 0% | 99% | 1,988 KB | 3 (+0) |
| [serious-alchemy/arbiter](https://github.com/serious-alchemy/arbiter) | F F B | 244 | 895 | 9.4 | 0% | 0% | 90% | 459 KB | 0 (+0) |
| [KelpCoin/DreamLedger](https://github.com/KelpCoin/DreamLedger) | F F E | 238 | 1,363 | 3.8 | 11% | 0% | 21% | 115 KB | 0 (+0) |
| [AnEntrypoint/gm](https://github.com/AnEntrypoint/gm) | F E E | 223 | 280 | 0.0 | 48% | 11% | 83% | 200 KB | 1 (+0) |
| [dronrider/devkit](https://github.com/dronrider/devkit) | F F D | 210 | 22,519 | 0.1 | 0% | 0% | 0% | 1,319 KB | 0 (+0) |
| [noahdgrant/nightshift](https://github.com/noahdgrant/nightshift) | F F C | 202 | 1,195 | 3.4 | 0% | 0% | 99% | 71 KB | 1 (+0) |
| [Cheekyfellastef/stephan-os](https://github.com/Cheekyfellastef/stephan-os) | F F B | 196 | 921 | 5.6 | 73% | 0% | 94% | 643 KB | 0 (+0) |
| [manuel-alvarez-alvarez/ariadne](https://github.com/manuel-alvarez-alvarez/ariadne) | F F B | 184 | 793 | 11.6 | 25% | 0% | 82% | 350 KB | 3 (+0) |
| [quadseven/loom](https://github.com/quadseven/loom) | F F C | 174 | 717 | 16.0 | 15% | 13% | 100% | 1,069 KB | 0 (+0) |
| [cristiangirlea/harness](https://github.com/cristiangirlea/harness) | F F B | 174 | 1,094 | 2.9 | 0% | 0% | 98% | 56 KB | 6 (+0) |
| [minhtri2710/munsu](https://github.com/minhtri2710/munsu) | F F D | 171 | 2,097 | 1.5 | 61% | 0% | 0% | 55 KB | 1 (+0) |
| [a3ka/dev-harness](https://github.com/a3ka/dev-harness) | F F E | 158 | 20,453 | 17.0 | 53% | 0% | 55% | 192 KB | 0 (+0) |
| [ellmos-ai/bach](https://github.com/ellmos-ai/bach) | F F B | 140 | 197 | 6.2 | 38% | 0% | 100% | 6,579 KB | 9 (+0) |
| [chetwerikoff/orchestrator-pack](https://github.com/chetwerikoff/orchestrator-pack) | F F B | 114 | 482 | 2.4 | 23% | 0% | 99% | 755 KB | 1 (+0) |
| [dmz006/datawatch](https://github.com/dmz006/datawatch) | F F B | 53 | 4,221 | 0.0 | 6% | 0% | 98% | 4,287 KB | 7 (+0) |
| [tkadauke/syrus](https://github.com/tkadauke/syrus) | F F B | 44 | 10,988 | 7.4 | 13% | 0% | 74% | 272 KB | 12 (+0) |
| [G-ACE-inc/server-core](https://github.com/G-ACE-inc/server-core) | F F C | 39 | 9,144 | 3.1 | 15% | 0% | 86% | 52 KB | 0 (+0) |
| [vilmire/adhdev](https://github.com/vilmire/adhdev) | F F C | 29 | 3,733 | 0.0 | 0% | 0% | 61% | 158 KB | 128 (+0) |
| [david-engelmann/maidan](https://github.com/david-engelmann/maidan) | F F A | 22 | 503 | 4.4 | 0% | 0% | 97% | 262 KB | 11 (+0) |
| [drmoisan/drm-copilot](https://github.com/drmoisan/drm-copilot) | F F C | 22 | 16,416 | 2.6 | 11% | 0% | 99% | 24 KB | 0 (+0) |
| [Minntooos/Compounding-Loop](https://github.com/Minntooos/Compounding-Loop) | F F B | 17 | 3,424 | 0.0 | 54% | 0% | 96% | 70 KB | 0 (+0) |
| [automagik-dev/genie](https://github.com/automagik-dev/genie) | F F A | 15 | 2,553 | 2.4 | 18% | 0% | 88% | 151 KB | 351 (+0) |
| [feigi/fleet-plugin](https://github.com/feigi/fleet-plugin) | F F C | 6 | 2,422 | 1.8 | 27% | 0% | 98% | 213 KB | 1 (+0) |
| [yogata/agent-dev-flow](https://github.com/yogata/agent-dev-flow) | F F C | 1 | 2,814 | 6.6 | 53% | 0% | 100% | 100 KB | 0 (+0) |
| [goat-si/goat](https://github.com/goat-si/goat) | F E D | – | – | 65.2 | 54% | 58% | – | 3,196 KB | 218 (+1) |
| [itkadr-git/myrmidon](https://github.com/itkadr-git/myrmidon) | F F B | 0 | 0 | 45.3 | – | – | 96% | 1,570 KB | 0 (+0) |
| [songsid/AgEnD](https://github.com/songsid/AgEnD) | F F B | – | – | 40.8 | 0% | 0% | 100% | 1,452 KB | 9 (+0) |
| [razzant/ouroboros](https://github.com/razzant/ouroboros) | F F B | 0 | 242 | 35.7 | 0% | 0% | 97% | 587 KB | 1,815 (+16) |
| [purlis/purlis](https://github.com/purlis/purlis) | F C B | – | – | 30.3 | 76% | 35% | 100% | 1,064 KB | 12 (+0) |
| [akiojin/gwt](https://github.com/akiojin/gwt) | F F B | 0 | 643 | 29.0 | 52% | 0% | 100% | 2,625 KB | 5 (+0) |
| [upyoke/yoke](https://github.com/upyoke/yoke) | F F B | 0 | 948 | 28.0 | 0% | 0% | 100% | 605 KB | 0 (+0) |
| [charlieanna/autocode](https://github.com/charlieanna/autocode) | F F C | 0 | 1,176 | 21.4 | 0% | 0% | 90% | 158 KB | 1 (+0) |
| [coreplanelabs/switchboard](https://github.com/coreplanelabs/switchboard) | F F B | – | – | 20.6 | – | – | 99% | 884 KB | 5 (+0) |
| [nateprich-projects/command-center](https://github.com/nateprich-projects/command-center) | F F B | – | – | 18.2 | 14% | 0% | 99% | 1,120 KB | 0 (+0) |
| [Apeloff1/Skeleton](https://github.com/Apeloff1/Skeleton) | F F D | – | – | 17.9 | – | – | 25% | 3,975 KB | 1 (+0) |
| [fpresta0607/code-goblins](https://github.com/fpresta0607/code-goblins) | F F B | – | – | 17.0 | – | – | 100% | 145 KB | 1 (+0) |
| [Zennay/zCloud](https://github.com/Zennay/zCloud) | F F D | 0 | 0 | 16.2 | 10% | 0% | 12% | 279 KB | 0 (+0) |
| [gastownhall/gascity](https://github.com/gastownhall/gascity) | F D B | – | – | 13.5 | 60% | 12% | 92% | 2,327 KB | 1,668 (+4) |
| [gustavomhss/hugr-orchestra](https://github.com/gustavomhss/hugr-orchestra) | F F B | – | – | 12.7 | 6% | 11% | 96% | 190 KB | 0 (+0) |
| [Simple-With-Us/BotFleet](https://github.com/Simple-With-Us/BotFleet) | F F B | – | – | 11.7 | 56% | 11% | 93% | 1,086 KB | 4 (+0) |
| [henningfutrell/hopper](https://github.com/henningfutrell/hopper) | F F D | 0 | 986 | 10.6 | 0% | 0% | 20% | 143 KB | 1 (+0) |
| [euron8/ai-dlc](https://github.com/euron8/ai-dlc) | F F E | 0 | 5,279 | 9.5 | 0% | 0% | 100% | 967 KB | 0 (+0) |
| [obselate/tokate](https://github.com/obselate/tokate) | F F D | – | – | 9.1 | – | – | 98% | 43 KB | 1 (+0) |
| [bogdan-alexandrescu/SwarmCloud](https://github.com/bogdan-alexandrescu/SwarmCloud) | F F B | 0 | 4,000 | 8.6 | 21% | 0% | 73% | 2,702 KB | 0 (+0) |
| [ArcavenAE/marvel](https://github.com/ArcavenAE/marvel) | F F B | 0 | 1,841 | 7.5 | 0% | 0% | 96% | 172 KB | 1 (+0) |
| [martinambrus/haive](https://github.com/martinambrus/haive) | F F A | 0 | 1,533 | 6.9 | 0% | 0% | 93% | 294 KB | 5 (+0) |
| [AISquare-Studio/aisquare-cli](https://github.com/AISquare-Studio/aisquare-cli) | F F B | – | – | 6.7 | – | – | 89% | 682 KB | 6 (+0) |
| [buildd-ai/buildd](https://github.com/buildd-ai/buildd) | F F B | 0 | 1,510 | 6.7 | 0% | 0% | 99% | 644 KB | 2 (+0) |
| [orbi-build/orbi](https://github.com/orbi-build/orbi) | F F B | 0 | 1,773 | 6.5 | 24% | 0% | 100% | 104 KB | 270 (+0) |
| [kinoko34077/devflow](https://github.com/kinoko34077/devflow) | F F C | 0 | 399 | 6.1 | 0% | 0% | 100% | 125 KB | 0 (+0) |
| [kurone-kito/idd-skill](https://github.com/kurone-kito/idd-skill) | F F E | 0 | 1,854 | 5.9 | 0% | 0% | 96% | 645 KB | 12 (+0) |
| [wecreates/Money-factory](https://github.com/wecreates/Money-factory) | F F B | – | – | 5.7 | – | – | 75% | 66 KB | 0 (+0) |
| [a11ign/agent-org](https://github.com/a11ign/agent-org) | F F D | 0 | 24,535 | 5.6 | 18% | 0% | 49% | 249 KB | 0 (+0) |
| [kasofsk/chuggy](https://github.com/kasofsk/chuggy) | F F D | 0 | 69 | 5.5 | 0% | 0% | – | 124 KB | 2 (+0) |
| [GCamposGit/DarkFactory](https://github.com/GCamposGit/DarkFactory) | F F B | 0 | 2,412 | 5.2 | 0% | 0% | 93% | 1,116 KB | 0 (+0) |
| [itsOmidKarami/kraft](https://github.com/itsOmidKarami/kraft) | F F B | 0 | 1,186 | 5.2 | 0% | 0% | 89% | 207 KB | 16 (+0) |
| [Agrim-Intelligence/sigma](https://github.com/Agrim-Intelligence/sigma) | F F B | 0 | 6,580 | 4.7 | 27% | 0% | 95% | 750 KB | 2 (+0) |
| [timerloggedout-spec/termux-monorepo](https://github.com/timerloggedout-spec/termux-monorepo) | F F C | 0 | 298,520 | 4.4 | 0% | 0% | 86% | 378 KB | 3 (+0) |
| [Sharper-Flow/concord](https://github.com/Sharper-Flow/concord) | F F A | 0 | 1,382 | 4.2 | 0% | 0% | 98% | 225 KB | 2 (+0) |
| [syntropic137/syntropic137](https://github.com/syntropic137/syntropic137) | F F A | 0 | 895 | 4.1 | 0% | 0% | 99% | 236 KB | 6 (+0) |
| [djimit/djimitflo](https://github.com/djimit/djimitflo) | F F A | 0 | 51 | 3.6 | 0% | 0% | 100% | 386 KB | 2 (+0) |
| [PASAKON/Agents-Core](https://github.com/PASAKON/Agents-Core) | F F D | – | – | 3.6 | 0% | 0% | 0% | 206 KB | 0 (+0) |
| [on-par/software-factory](https://github.com/on-par/software-factory) | F F A | 0 | 0 | 3.4 | – | – | 100% | 161 KB | 7 (+0) |
| [CodySwannGT/lisa](https://github.com/CodySwannGT/lisa) | F F B | – | – | 3.3 | – | – | 99% | 339 KB | 6 (+0) |
| [rick-dev-creator/avala](https://github.com/rick-dev-creator/avala) | F F B | 0 | 692 | 3.1 | 0% | 0% | 83% | 1,423 KB | 1 (+0) |
| [ToanMobile/agent-workbench](https://github.com/ToanMobile/agent-workbench) | F F C | – | – | 3.1 | – | – | 88% | 688 KB | 2 (+0) |
| [raiki61/works-factory](https://github.com/raiki61/works-factory) | F F C | – | – | 3.0 | – | – | 100% | 180 KB | 1 (+0) |
| [sidorenkoalex/artel](https://github.com/sidorenkoalex/artel) | F F B | 0 | 199 | 2.8 | 0% | 0% | 100% | 394 KB | 0 (+0) |
| [Flip-Engineering/baton](https://github.com/Flip-Engineering/baton) | F F C | 0 | 716 | 2.6 | 0% | 0% | 97% | 351 KB | 1 (+0) |
| [wwind123/coding-review-agent-loop](https://github.com/wwind123/coding-review-agent-loop) | F F B | 0 | 16 | 2.6 | 0% | 0% | 100% | 563 KB | 13 (+0) |
| [melvenac/Self-Improving-Agent](https://github.com/melvenac/Self-Improving-Agent) | F F B | 0 | 87 | 2.5 | 0% | 0% | 98% | 127 KB | 0 (+0) |
| [ElectricJack/agent-queue](https://github.com/ElectricJack/agent-queue) | F F B | – | – | 2.4 | – | – | 79% | 416 KB | 9 (+0) |
| [mickeyyaya/evolve-loop](https://github.com/mickeyyaya/evolve-loop) | F F B | – | – | 2.4 | 20% | 0% | 78% | 86 KB | 8 (+0) |
| [giantswarm/beekeeper](https://github.com/giantswarm/beekeeper) | F F B | 0 | 135 | 2.3 | 0% | 0% | 100% | 22 KB | 0 (+0) |
| [sourabhJainR/AUREN](https://github.com/sourabhJainR/AUREN) | F F B | 0 | 0 | 2.0 | 0% | 0% | 100% | 360 KB | 1 (+0) |
| [aphrollo/aphrollo-tools](https://github.com/aphrollo/aphrollo-tools) | F F A | – | – | 1.9 | – | – | 98% | 149 KB | 0 (+0) |
| [brandonapol/saddle](https://github.com/brandonapol/saddle) | F F B | 0 | 481 | 1.9 | 0% | 0% | 98% | 23 KB | 3 (+0) |
| [saymyname-app/agent-factory](https://github.com/saymyname-app/agent-factory) | F F C | – | – | 1.9 | – | – | 98% | 485 KB | 0 (+0) |
| [vamseeachanta/workspace-hub](https://github.com/vamseeachanta/workspace-hub) | F F C | 0 | 959 | 1.9 | 0% | 0% | 58% | 7,014 KB | 21 (+0) |
| [creedants/pstack-t3](https://github.com/creedants/pstack-t3) | F F C | 0 | 1,173 | 1.8 | 0% | 0% | 99% | 57 KB | 22 (+0) |
| [uw-syfi/vibesys](https://github.com/uw-syfi/vibesys) | F F B | 0 | 158 | 1.7 | 0% | 0% | 76% | 242 KB | 150 (+0) |
| [beyond10x/conductor](https://github.com/beyond10x/conductor) | F F B | – | – | 1.6 | – | – | 100% | 1,536 KB | 0 (+0) |
| [tale-project/tale](https://github.com/tale-project/tale) | F F B | – | – | 1.5 | – | – | 94% | 2,641 KB | 52 (+0) |
| [marioatcloudvane/litefactory](https://github.com/marioatcloudvane/litefactory) | F F D | 0 | 0 | 1.4 | – | – | 34% | 146 KB | 17 (+0) |
| [masseater/msa](https://github.com/masseater/msa) | F F D | 0 | 0 | 1.3 | – | – | 48% | 26 KB | 0 (+0) |
| [handarbeit/fabrik](https://github.com/handarbeit/fabrik) | F F D | 0 | 484 | 1.1 | 0% | 0% | 0% | 288 KB | 25 (+0) |
| [stabem/GraphHelm](https://github.com/stabem/GraphHelm) | F F D | – | – | 1.1 | – | – | – | 454 KB | 1 (+0) |
| [OpenAgentsInc/openagents](https://github.com/OpenAgentsInc/openagents) | F E D | – | – | 1.0 | 52% | 31% | 0% | 785 KB | 480 (+1) |
| [phanlemanh/acceptance-gate-kit](https://github.com/phanlemanh/acceptance-gate-kit) | F F C | – | – | 1.0 | – | – | 94% | 697 KB | 0 (+0) |
| [AutoDevJapan/cc-pc-tools-rs](https://github.com/AutoDevJapan/cc-pc-tools-rs) | F F A | 0 | 0 | 0.9 | – | – | 97% | 370 KB | 0 (+0) |
| [keanji-x/neige-calm](https://github.com/keanji-x/neige-calm) | F F B | – | – | 0.9 | – | – | 79% | 312 KB | 1 (+0) |
| [kodmial/continuum](https://github.com/kodmial/continuum) | F F C | – | – | 0.9 | – | – | 85% | 687 KB | 0 (+0) |
| [racecraft-lab/racecraft-plugins-public](https://github.com/racecraft-lab/racecraft-plugins-public) | F F A | 0 | 13 | 0.9 | 0% | 0% | 100% | 298 KB | 5 (+0) |
| [HarnessDesk/HarnessDesk](https://github.com/HarnessDesk/HarnessDesk) | F F B | – | – | 0.8 | – | – | 88% | 790 KB | 6 (+0) |
| [nexus-substrate/nexus-agents](https://github.com/nexus-substrate/nexus-agents) | F F A | 0 | 1,317 | 0.8 | 0% | 0% | 100% | 127 KB | 26 (+0) |
| [rafalpodles/board-planner](https://github.com/rafalpodles/board-planner) | F F C | 0 | 1,248 | 0.8 | 0% | 0% | 88% | 106 KB | 4 (+0) |
| [sinsan-develop/Anvil](https://github.com/sinsan-develop/Anvil) | F F D | – | – | 0.8 | – | – | – | 204 KB | 0 (+0) |
| [HJewkes/agent-chat](https://github.com/HJewkes/agent-chat) | F F C | 0 | 0 | 0.7 | 0% | 0% | 99% | 271 KB | 0 (+0) |
| [Gulliby-development/baked](https://github.com/Gulliby-development/baked) | F F B | – | – | 0.6 | – | – | 99% | 981 KB | 2 (+0) |
| [jianghailong-xy/orbit](https://github.com/jianghailong-xy/orbit) | F F B | – | – | 0.6 | 33% | 60% | 84% | 1,082 KB | 22 (+1) |
| [renatobardi/oute-agent](https://github.com/renatobardi/oute-agent) | F F D | 0 | 196 | 0.6 | 0% | 0% | – | 56 KB | 0 (+0) |
| [akmaier/agent-m](https://github.com/akmaier/agent-m) | F F C | – | – | 0.5 | – | – | 100% | 190 KB | 2 (+0) |
| [bwsalmon/silo](https://github.com/bwsalmon/silo) | F F A | 0 | 0 | 0.5 | 0% | 0% | 100% | 28 KB | 0 (+0) |
| [cbusillo/codex-skills](https://github.com/cbusillo/codex-skills) | F F C | 0 | 5 | 0.5 | 0% | 0% | 100% | 598 KB | 5 (+0) |
| [Derek-X-Wang/wefty](https://github.com/Derek-X-Wang/wefty) | F F A | 0 | 7 | 0.4 | 0% | 0% | 100% | 269 KB | 0 (+0) |
| [floor/teamcli](https://github.com/floor/teamcli) | F F B | 0 | 0 | 0.4 | – | – | 76% | 485 KB | 2 (+0) |
| [rafarc21/fleetflare](https://github.com/rafarc21/fleetflare) | F F B | 0 | 0 | 0.2 | 0% | 0% | 91% | 504 KB | 0 (+0) |
| [alfianisnan26/claudepilot](https://github.com/alfianisnan26/claudepilot) | F F C | – | – | 0.1 | – | – | 100% | 472 KB | 0 (+0) |
| [bajoicheg/g-cdc](https://github.com/bajoicheg/g-cdc) | F F D | – | – | 0.1 | – | – | 20% | 154 KB | 0 (+0) |
| [fontanierh/atelier](https://github.com/fontanierh/atelier) | F F D | – | – | 0.1 | – | – | 100% | 154 KB | 4 (+0) |
| [James3014/Nexus-new](https://github.com/James3014/Nexus-new) | F F B | – | – | 0.1 | – | – | 100% | 1,060 KB | 0 (+0) |
| [myungjoo/HIL-Claw](https://github.com/myungjoo/HIL-Claw) | F F B | 0 | 270 | 0.1 | 0% | 0% | 100% | 101 KB | 0 (+0) |
| [ottojung/viche](https://github.com/ottojung/viche) | F F D | 0 | 9,347 | 0.1 | 0% | 0% | 28% | 68 KB | 0 (+0) |
| [ShipfoxHQ/shipfox](https://github.com/ShipfoxHQ/shipfox) | F F B | – | – | 0.1 | – | – | 89% | 489 KB | 92 (+0) |
| [shuhei-suzuki/rururunx](https://github.com/shuhei-suzuki/rururunx) | F F C | 0 | 97 | 0.1 | 0% | 0% | 70% | 290 KB | 0 (+0) |
| [smithersai/smithers](https://github.com/smithersai/smithers) | F F C | 0 | 3,303 | 0.1 | 0% | 0% | 66% | 5,368 KB | 469 (+0) |
| [turbokast/mythhelm](https://github.com/turbokast/mythhelm) | F F B | – | – | 0.1 | – | – | 98% | 54 KB | 0 (+0) |
| [AnEntrypoint/rs-plugkit](https://github.com/AnEntrypoint/rs-plugkit) | F F E | – | – | 0.0 | – | – | 99% | 509 KB | 0 (+0) |
| [AviGopal/substrate](https://github.com/AviGopal/substrate) | F F C | 0 | 69 | 0.0 | 0% | 0% | 85% | 342 KB | 0 (+0) |
| [DraconDev/pi-goal-list-loop-audit](https://github.com/DraconDev/pi-goal-list-loop-audit) | F F C | 0 | 286 | 0.0 | 0% | 0% | 55% | 554 KB | 31 (+0) |
| [fabrig-ai/temper](https://github.com/fabrig-ai/temper) | F F D | 0 | 25,282 | 0.0 | 62% | 0% | – | 209 KB | 0 (+0) |
| [gvergnaud/bise](https://github.com/gvergnaud/bise) | F F C | 0 | 7 | 0.0 | 0% | 0% | 77% | 1,175 KB | 56 (+0) |
| [hisamekms/dagq](https://github.com/hisamekms/dagq) | F F D | – | – | 0.0 | – | – | 4% | 474 KB | 0 (+0) |
| [janoist1/projectman](https://github.com/janoist1/projectman) | F F D | – | – | 0.0 | – | – | – | 320 KB | 0 (+0) |
| [leshchenko1979/agent-factories](https://github.com/leshchenko1979/agent-factories) | F F D | 0 | 4 | 0.0 | 0% | 0% | – | 1,044 KB | 1 (+0) |
| [MoRen9527/TriMetaverse](https://github.com/MoRen9527/TriMetaverse) | F F D | 0 | 6,460 | 0.0 | 0% | 0% | 0% | 254 KB | 0 (+0) |
| [pullboard-dev/pullboard](https://github.com/pullboard-dev/pullboard) | F F D | 0 | 0 | 0.0 | – | – | – | 134 KB | 863 (+0) |
| [Round-Block/bisellium](https://github.com/Round-Block/bisellium) | F F A | – | – | 0.0 | – | – | 99% | 363 KB | 0 (+0) |
| [sase-org/sase](https://github.com/sase-org/sase) | F F C | – | – | 0.0 | 53% | 0% | 50% | 88 KB | 6 (+0) |
| [shep-pm/shep-kelpie](https://github.com/shep-pm/shep-kelpie) | F F C | – | – | 0.0 | – | – | 100% | 42 KB | 0 (+0) |
| [shine2lay/temper-ai](https://github.com/shine2lay/temper-ai) | F F A | – | – | 0.0 | – | – | 92% | 254 KB | 0 (+0) |
| [tamago2022/tamago-shinchoku](https://github.com/tamago2022/tamago-shinchoku) | F C E | – | – | 0.0 | 79% | 95% | 94% | 51,042 KB | 0 (+0) |
| [tampajohn/chug](https://github.com/tampajohn/chug) | F F D | 0 | 2 | 0.0 | 86% | 0% | – | 202 KB | 5 (+0) |
| [Tolkoton/claude-cli-config](https://github.com/Tolkoton/claude-cli-config) | F F D | 0 | 2,785 | 0.0 | 0% | 0% | – | 116 KB | 0 (+0) |
| [unxed/lunobot](https://github.com/unxed/lunobot) | F F C | 0 | 108 | 0.0 | 89% | 0% | 83% | 156 KB | 2 (+0) |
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
