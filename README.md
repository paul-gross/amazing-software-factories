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
_333 repos, last measured 2026-12-02. Sorted by code lines on the median day. The [site](https://paul-gross.github.io/amazing-software-factories/) has the same data and sorts by anything._

### Assembly lines (333)

| Repository | Output · Autonomy · Discipline | Code lines/day | All lines/day | PRs/day | Night utilization | Day utilization | Main CI green | Largest file | Stars (week) |
|---|:-:|--:|--:|--:|--:|--:|--:|--:|--:|
| [GoogleCloudPlatform/scion](https://github.com/GoogleCloudPlatform/scion) | A C B | 121,396 | 148,456 | 52.8 | 84% | 61% | 72% | 5,383 KB | 2,152 (+4) |
| [sjawhar/legion](https://github.com/sjawhar/legion) | A C A | 71,140 | 100,410 | 24.2 | 78% | 60% | 92% | 225 KB | 8 (+0) |
| [jeong-sik/masc](https://github.com/jeong-sik/masc) | A E B | 51,063 | 84,600 | 223 | 49% | 22% | 100% | 2,294 KB | 5 (+0) |
| [cdknorow/coral](https://github.com/cdknorow/coral) | A D B | 45,551 | 51,954 | 0.2 | 60% | 21% | 97% | 140 KB | 81 (+14) |
| [Synapsium-Labs/ccrc-pwa](https://github.com/Synapsium-Labs/ccrc-pwa) | A C B | 45,319 | 55,724 | 39.9 | 86% | 38% | 100% | 901 KB | 5 (+0) |
| [dimipaun/fugaro](https://github.com/dimipaun/fugaro) | A C A | 43,329 | 59,353 | 96.1 | 71% | 16% | 90% | 425 KB | 0 (+0) |
| [compoundingtech/smalltalk](https://github.com/compoundingtech/smalltalk) | B C C | 39,145 | 134,200 | 66.1 | 78% | 50% | 61% | 1,742 KB | 4 (+0) |
| [atomantic/PortOS](https://github.com/atomantic/PortOS) | B F B | 39,034 | 71,608 | 126 | 30% | 13% | 97% | 141 KB | 76 (+0) |
| [michal-ciechan/Antiphon](https://github.com/michal-ciechan/Antiphon) | B D C | 38,475 | 73,681 | 0.1 | 63% | 41% | 50% | 579 KB | 1 (+0) |
| [constellation-works/orbit](https://github.com/constellation-works/orbit) | B F A | 37,945 | 80,744 | 164 | 33% | 31% | 100% | 281 KB | 24 (+0) |
| [volkb79-2/vbpub](https://github.com/volkb79-2/vbpub) | B E D | 33,349 | 40,728 | 0.0 | 60% | 1% | – | 1,263 KB | 0 (+0) |
| [vtmocanu/uzi](https://github.com/vtmocanu/uzi) | B F B | 32,410 | 43,551 | 21.2 | 36% | 42% | 100% | 2,123 KB | 158 (+0) |
| [dmz006/datawatch](https://github.com/dmz006/datawatch) | B B B | 32,204 | 33,325 | 0.0 | 82% | 26% | 100% | 4,282 KB | 7 (+0) |
| [hornjason/pai-harness](https://github.com/hornjason/pai-harness) | B F B | 30,140 | 39,726 | 28.2 | 39% | 5% | 97% | 597 KB | 0 (+0) |
| [ifdotpy/codex-studio](https://github.com/ifdotpy/codex-studio) | B D D | 27,437 | 116,913 | 14.7 | 69% | 49% | 6% | 246 KB | 4 (+0) |
| [bllshttng/fno](https://github.com/bllshttng/fno) | B D C | 26,047 | 37,585 | 41.7 | 66% | 38% | 96% | 546 KB | 2 (+0) |
| [Small-Tale/hotsheet2](https://github.com/Small-Tale/hotsheet2) | B F D | 24,948 | 35,216 | 0.0 | 41% | 18% | 22% | 439 KB | 0 (+0) |
| [BlackBeltTechnology/pi-agent-dashboard](https://github.com/BlackBeltTechnology/pi-agent-dashboard) | B F C | 23,854 | 36,022 | 3.1 | 22% | 0% | 61% | 3,327 KB | 357 (+0) |
| [leodearden/dark-factory](https://github.com/leodearden/dark-factory) | B C D | 23,732 | 37,042 | 0.0 | 78% | 48% | – | 1,028 KB | 2 (+0) |
| [yotamleo-org/Himmel](https://github.com/yotamleo-org/Himmel) | B C C | 23,615 | 28,745 | 0.0 | 76% | 72% | 100% | 4,357 KB | 15 (+0) |
| [preloop/preloop](https://github.com/preloop/preloop) | B F B | 22,874 | 29,500 | 12.1 | 25% | 14% | 100% | 582 KB | 98 (+1) |
| [bllshttng/footnote](https://github.com/bllshttng/footnote) | B C B | 22,596 | 27,897 | 44.1 | 77% | 40% | 97% | 552 KB | 2 (+0) |
| [devbasex/ai-plugins](https://github.com/devbasex/ai-plugins) | B C B | 22,448 | 59,817 | 47.0 | 82% | 17% | 100% | 617 KB | 1 (+0) |
| [natepiano/claude_commands](https://github.com/natepiano/claude_commands) | B E D | 21,905 | 49,365 | 0.0 | 48% | 60% | – | 575 KB | 2 (+0) |
| [alexec/Agents](https://github.com/alexec/Agents) | B E D | 21,849 | 36,813 | 64.4 | 50% | 54% | 81% | 20,146 KB | 1 (+0) |
| [smithersai/smithers](https://github.com/smithersai/smithers) | B F D | 21,777 | 135,162 | 0.1 | 39% | 21% | 44% | 5,368 KB | 452 (+0) |
| [bobmatnyc/trusty-tools](https://github.com/bobmatnyc/trusty-tools) | B E C | 21,002 | 39,047 | 29.6 | 66% | 15% | 99% | 615 KB | 24 (+0) |
| [OmniNode-ai/omnimarket](https://github.com/OmniNode-ai/omnimarket) | B D B | 20,947 | 26,699 | 70.8 | 67% | 40% | 100% | 337 KB | 2 (+0) |
| [FairladyZ625/harness-anything](https://github.com/FairladyZ625/harness-anything) | B E D | 20,330 | 24,058 | 23.2 | 54% | 43% | 0% | 119 KB | 233 (-1) |
| [Volpestyle/clankie](https://github.com/Volpestyle/clankie) | B E C | 20,322 | 73,258 | 19.2 | 57% | 9% | 69% | 318 KB | 1 (+0) |
| [ticoteam/tico](https://github.com/ticoteam/tico) | B E B | 20,140 | 30,355 | 92.1 | 48% | 24% | 93% | 369 KB | 1 (+0) |
| [rrnewton/agent-utils](https://github.com/rrnewton/agent-utils) | B E D | 20,103 | 29,429 | 0.0 | 58% | 66% | 0% | 4,681 KB | 3 (+0) |
| [itismyfield/AgentDesk](https://github.com/itismyfield/AgentDesk) | B E C | 20,079 | 36,049 | 17.3 | 56% | 47% | 94% | 364 KB | 11 (+0) |
| [Latand/delegatus](https://github.com/Latand/delegatus) | C C B | 19,825 | 52,461 | 20.3 | 77% | 65% | 100% | 1,225 KB | 42 (+0) |
| [swarmgraph/yoyodyne](https://github.com/swarmgraph/yoyodyne) | C D B | 19,475 | 22,304 | 54.6 | 64% | 31% | 95% | 682 KB | 1 (+0) |
| [code-yeongyu/oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent) | C E B | 19,072 | 44,988 | 43.8 | 59% | 19% | 90% | 1,600 KB | 71,256 (+26) |
| [ThomasMichon/copilot-extensions](https://github.com/ThomasMichon/copilot-extensions) | C C C | 18,877 | 89,693 | 154 | 79% | 11% | 55% | 316 KB | 4 (+0) |
| [TheCrimsonKing92/mcg-agent-orchestrator](https://github.com/TheCrimsonKing92/mcg-agent-orchestrator) | C B D | 18,738 | 19,738 | 0.0 | 84% | 37% | – | 203 KB | 0 (+0) |
| [tkadauke/syrus](https://github.com/tkadauke/syrus) | C F C | 18,577 | 27,617 | 9.5 | 12% | 46% | 57% | 269 KB | 11 (+0) |
| [rimio-ai/rimz](https://github.com/rimio-ai/rimz) | C E C | 18,270 | 29,178 | 19.5 | 69% | 62% | 99% | 356 KB | 38 (+1) |
| [Consiliency/agent-harness](https://github.com/Consiliency/agent-harness) | C F B | 17,467 | 20,186 | 14.7 | 54% | 22% | 98% | 1,326 KB | 1 (+0) |
| [hivecommons/hive](https://github.com/hivecommons/hive) | C F B | 17,387 | 19,093 | 91.6 | 33% | 25% | 91% | 6,270 KB | 95 (+0) |
| [xianxu/ariadne](https://github.com/xianxu/ariadne) | C B D | 16,324 | 43,706 | 0.0 | 86% | 66% | – | 102 KB | 0 (+0) |
| [favcrm/cadence](https://github.com/favcrm/cadence) | C E C | 16,231 | 28,612 | 26.8 | 42% | 44% | 100% | 581 KB | 0 (+0) |
| [loopx-project/loopx](https://github.com/loopx-project/loopx) | C F B | 16,210 | 31,822 | 54.9 | 24% | 11% | 79% | 505 KB | 6,784 (+3) |
| [rjmurillo/ai-agents](https://github.com/rjmurillo/ai-agents) | C C B | 15,978 | 58,392 | 19.8 | 72% | 0% | 98% | 1,129 KB | 50 (+0) |
| [intellibitz/susi](https://github.com/intellibitz/susi) | C E C | 14,808 | 62,016 | 30.6 | 45% | 12% | 62% | 65 KB | 3 (+0) |
| [sainteye/clawdline](https://github.com/sainteye/clawdline) | C F C | 13,824 | 23,091 | 0.0 | 13% | 27% | 56% | 20,387 KB | 2 (+0) |
| [fmogensen/ASF](https://github.com/fmogensen/ASF) | C E C | 13,417 | 35,815 | 55.1 | 44% | 17% | 98% | 325 KB | 3 (+0) |
| [craigoley/remudero](https://github.com/craigoley/remudero) | C E C | 13,268 | 18,716 | 128 | 56% | 45% | 100% | 5,251 KB | 0 (+0) |
| [yotamleo/Himmel](https://github.com/yotamleo/Himmel) | C C C | 13,125 | 20,524 | 68.5 | 72% | 67% | 100% | 4,357 KB | 15 (+0) |
| [thewoolleyman/livespec-orchestrator-beads-fabro](https://github.com/thewoolleyman/livespec-orchestrator-beads-fabro) | C B A | 12,909 | 217,522 | 61.1 | 90% | 42% | 100% | 158 KB | 0 (+0) |
| [shubhodeep1/coding-workflows](https://github.com/shubhodeep1/coding-workflows) | C D B | 12,693 | 16,476 | 44.5 | 61% | 30% | 100% | 1,623 KB | 2 (+0) |
| [integry/propr](https://github.com/integry/propr) | C E B | 12,345 | 16,900 | 8.6 | 56% | 21% | 100% | 4,314 KB | 45 (+0) |
| [SocialGouv/iterion](https://github.com/SocialGouv/iterion) | C F C | 11,859 | 27,320 | 11.5 | 14% | 0% | 98% | 653 KB | 20 (+1) |
| [subgentic/coral](https://github.com/subgentic/coral) | C C B | 11,396 | 13,825 | 0.0 | 72% | 58% | 88% | 268 KB | 137 (+0) |
| [coleam00/Archon](https://github.com/coleam00/Archon) | C F A | 11,367 | 20,966 | 18.5 | 60% | 0% | 93% | 42 KB | 24,038 (+7) |
| [SimulatorLife/AutoDev](https://github.com/SimulatorLife/AutoDev) | C F D | 11,156 | 23,793 | 0.6 | 0% | 33% | 0% | 262 KB | 1 (+0) |
| [manuel-alvarez-alvarez/ariadne](https://github.com/manuel-alvarez-alvarez/ariadne) | C F A | 11,097 | 17,719 | 9.6 | 5% | 24% | 90% | 343 KB | 2 (+0) |
| [gbvraju/agk](https://github.com/gbvraju/agk) | C F A | 10,777 | 12,432 | 26.8 | 40% | 25% | 94% | 277 KB | 1 (+0) |
| [Kangentic/kangentic](https://github.com/Kangentic/kangentic) | C F B | 10,623 | 16,175 | 9.3 | 15% | 0% | 100% | 567 KB | 155 (+0) |
| [chnlich/charlie-bot](https://github.com/chnlich/charlie-bot) | C D B | 10,532 | 16,453 | 70.7 | 65% | 39% | 99% | 262 KB | 8 (+0) |
| [JosiahAllard/Agentic-Project_Manager-Kit](https://github.com/JosiahAllard/Agentic-Project_Manager-Kit) | C B D | 10,464 | 18,086 | 0.0 | 84% | 11% | – | 443 KB | 0 |
| [bogdan-alexandrescu/SwarmCloud](https://github.com/bogdan-alexandrescu/SwarmCloud) | C F B | 10,428 | 23,612 | 30.7 | 62% | 0% | 100% | 2,702 KB | 0 (+0) |
| [kamilkreiser/Wednesday](https://github.com/kamilkreiser/Wednesday) | C F F | 10,220 | 103,734 | 0.0 | 32% | 0% | – | 8,190 KB | 0 (+0) |
| [manaty/ameesh](https://github.com/manaty/ameesh) | C D B | 10,099 | 12,773 | 32.6 | 65% | 18% | 98% | 1,096 KB | 0 (+0) |
| [developmentconexus-ops/conexus](https://github.com/developmentconexus-ops/conexus) | D E B | 9,800 | 74,656 | 18.6 | 43% | 9% | 78% | 41 KB | 0 (+0) |
| [mobasak/fabrik](https://github.com/mobasak/fabrik) | D F C | 9,648 | 40,290 | 0.0 | 40% | 25% | 100% | 550 KB | 1 (+0) |
| [platform-q-ai/quecto](https://github.com/platform-q-ai/quecto) | D D C | 9,286 | 14,960 | 9.0 | 68% | 5% | 100% | 49 KB | 3 (+0) |
| [mrinaldi2/gravity](https://github.com/mrinaldi2/gravity) | D E D | 9,059 | 11,177 | 0.3 | 68% | 0% | 30% | 17 KB | 0 (+0) |
| [apiad/aegis](https://github.com/apiad/aegis) | D C B | 9,043 | 10,188 | 10.6 | 78% | 4% | 72% | 343 KB | 22 (+0) |
| [diy-agent/diy](https://github.com/diy-agent/diy) | D F C | 8,980 | 15,337 | 10.4 | 23% | 20% | 87% | 378 KB | 0 (+0) |
| [deeeed/farmslot](https://github.com/deeeed/farmslot) | D F C | 8,508 | 14,823 | 30.6 | 44% | 19% | 60% | 3,196 KB | 6 (+0) |
| [paul-gross/blizzard](https://github.com/paul-gross/blizzard) | D E A | 8,214 | 12,714 | 16.8 | 52% | 32% | 95% | 155 KB | 3 (+0) |
| [joemooney/aida](https://github.com/joemooney/aida) | D C B | 7,710 | 10,527 | 26.5 | 70% | 54% | 98% | 600 KB | 8 (+0) |
| [arul28/ADE](https://github.com/arul28/ADE) | D F C | 7,543 | 11,184 | 17.2 | 32% | 14% | 99% | 8,727 KB | 147 (+0) |
| [ottojung/viche](https://github.com/ottojung/viche) | D F D | 7,534 | 20,575 | 0.2 | 33% | 37% | 0% | 236 KB | 0 (+0) |
| [taneliang/farcooler](https://github.com/taneliang/farcooler) | D E B | 7,466 | 15,245 | 0.0 | 68% | 20% | 91% | 590 KB | 1 (+0) |
| [ShiftLead/shiftlead](https://github.com/ShiftLead/shiftlead) | D E B | 7,291 | 11,379 | 0.0 | 42% | 0% | 97% | 720 KB | 0 (+0) |
| [vantt/forgent](https://github.com/vantt/forgent) | D E D | 7,015 | 29,591 | 0.1 | 44% | 26% | 0% | 255 KB | 0 (+0) |
| [CartagoGit/DelendAI](https://github.com/CartagoGit/DelendAI) | D C A | 6,986 | 12,743 | 61.0 | 74% | 0% | 100% | 59 KB | 1 (+0) |
| [tdduydev/xdev-hive](https://github.com/tdduydev/xdev-hive) | D F B | 6,903 | 84,844 | 21.0 | 1% | 0% | 84% | 213 KB | 0 (+0) |
| [dmlguq456/hearting](https://github.com/dmlguq456/hearting) | D F C | 6,866 | 12,193 | 33.5 | 59% | 0% | 100% | 499 KB | 10 (+0) |
| [Sfaiug/agentkit](https://github.com/Sfaiug/agentkit) | D D D | 6,865 | 8,108 | 78.2 | 64% | 24% | – | 509 KB | 3 (+0) |
| [ldecorps/swarmforgevc](https://github.com/ldecorps/swarmforgevc) | D D C | 6,353 | 18,397 | 0.0 | 70% | 13% | 100% | 226 KB | 1 (+0) |
| [agent-sh/tower-crane](https://github.com/agent-sh/tower-crane) | D B B | 6,309 | 8,397 | 16.1 | 83% | 22% | 100% | 151 KB | 0 (+0) |
| [kuhlman-labs/fishhawk](https://github.com/kuhlman-labs/fishhawk) | D F B | 6,083 | 12,463 | 6.6 | 8% | 0% | 93% | 782 KB | 9 (+0) |
| [yukimemi/magi](https://github.com/yukimemi/magi) | D F C | 6,057 | 6,876 | 8.4 | 61% | 15% | 74% | 1,111 KB | 2 (+0) |
| [VargaFoundation/choregos](https://github.com/VargaFoundation/choregos) | D F B | 5,901 | 24,640 | 27.6 | 33% | 0% | 76% | 270 KB | 0 (+0) |
| [Richards-LLC/cassy](https://github.com/Richards-LLC/cassy) | D F C | 5,822 | 9,411 | 6.0 | 35% | 6% | 88% | 2,284 KB | 0 (+0) |
| [charlieanna/autocode](https://github.com/charlieanna/autocode) | D E C | 5,704 | 8,975 | 45.9 | 66% | 47% | 94% | 158 KB | 1 (+0) |
| [hurttlocker/o8](https://github.com/hurttlocker/o8) | D F C | 5,606 | 7,216 | 21.0 | 40% | 24% | 59% | 388 KB | 20 (+0) |
| [daintreehq/daintree](https://github.com/daintreehq/daintree) | D F A | 5,590 | 13,484 | 39.7 | 0% | 0% | 95% | 430 KB | 90 (+0) |
| [passioncode-ai/fabric](https://github.com/passioncode-ai/fabric) | D E C | 5,497 | 15,594 | 0.5 | 46% | 6% | 93% | 5,711 KB | 1 (+0) |
| [8007342/tillandsias](https://github.com/8007342/tillandsias) | D C E | 5,476 | 16,544 | 30.4 | 72% | 18% | 76% | 1,800 KB | 6 (+0) |
| [beadhive/beadhive](https://github.com/beadhive/beadhive) | D F D | 5,354 | 18,849 | 0.0 | 63% | 6% | – | 230 KB | 31 (+0) |
| [laceyenterprises/adversarial-review](https://github.com/laceyenterprises/adversarial-review) | D D B | 5,095 | 9,148 | 15.8 | 66% | 27% | 72% | 460 KB | 1 (+0) |
| [Dicklesworthstone/ntm](https://github.com/Dicklesworthstone/ntm) | D F D | 5,015 | 9,220 | 0.0 | 12% | 10% | 33% | 1,692 KB | 471 (+0) |
| [rxm7706/local-recipes](https://github.com/rxm7706/local-recipes) | E F A | 4,915 | 37,708 | 3.6 | 39% | 0% | 97% | 451 KB | 0 (+0) |
| [fullsend-ai/fullsend](https://github.com/fullsend-ai/fullsend) | E F B | 4,897 | 7,416 | 11.1 | 27% | 0% | 77% | 402 KB | 188 (+0) |
| [Yeachan-Heo/oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode) | E F B | 4,896 | 35,138 | 10.7 | 38% | 0% | 76% | 5,627 KB | 41,146 (+17) |
| [schiste/Aethyme](https://github.com/schiste/Aethyme) | E E C | 4,874 | 9,107 | 25.5 | 50% | 19% | 98% | 1,095 KB | 0 (+0) |
| [yeetsoft/hatch](https://github.com/yeetsoft/hatch) | E F B | 4,556 | 23,910 | 34.6 | 35% | 0% | 97% | 402 KB | 1 (+0) |
| [cryptob1/graphyard](https://github.com/cryptob1/graphyard) | E E C | 4,464 | 7,743 | 0.0 | 57% | 38% | 73% | 138 KB | 1 (+0) |
| [HiromiShikata/npm-cli-github-issue-tower-defence-management](https://github.com/HiromiShikata/npm-cli-github-issue-tower-defence-management) | E F A | 4,449 | 8,162 | 5.2 | 41% | 0% | 93% | 186 KB | 0 (+0) |
| [nedschorus/nedschorus](https://github.com/nedschorus/nedschorus) | E C D | 4,431 | 8,082 | 66.4 | 82% | 20% | – | 294 KB | 3 (+0) |
| [qiangli/yoke](https://github.com/qiangli/yoke) | E E D | 4,391 | 8,889 | 0.1 | 47% | 27% | 0% | 606 KB | 1 (+0) |
| [taskqorg/taskq](https://github.com/taskqorg/taskq) | E C C | 4,306 | 50,938 | 31.0 | 75% | 0% | 95% | 538 KB | 0 (+0) |
| [mixpeek/amux](https://github.com/mixpeek/amux) | E E C | 4,291 | 6,192 | 1.5 | 43% | 39% | 80% | 4,616 KB | 580 (+1) |
| [zajca/pohunek](https://github.com/zajca/pohunek) | E F B | 4,068 | 7,146 | 10.6 | 53% | 5% | 94% | 1,217 KB | 10 (+0) |
| [Jason-Vaughan/TangleClaw](https://github.com/Jason-Vaughan/TangleClaw) | E F B | 4,067 | 7,340 | 11.9 | 8% | 0% | 92% | 752 KB | 15 (+0) |
| [upyoke/yoke](https://github.com/upyoke/yoke) | E E B | 3,943 | 8,199 | 40.8 | 58% | 22% | 100% | 605 KB | 0 (+0) |
| [jikig-ai/soleur](https://github.com/jikig-ai/soleur) | E F C | 3,860 | 11,235 | 14.5 | 0% | 0% | 94% | 527 KB | 21 (+0) |
| [akiojin/gwt](https://github.com/akiojin/gwt) | E C B | 3,828 | 7,547 | 36.2 | 85% | 0% | 100% | 2,612 KB | 5 (+0) |
| [5throck/ai-workspace-standards](https://github.com/5throck/ai-workspace-standards) | E E C | 3,825 | 14,068 | 15.4 | 48% | 7% | 87% | 596 KB | 27 (+0) |
| [stranske/Workflows](https://github.com/stranske/Workflows) | E E C | 3,706 | 7,392 | 34.5 | 69% | 16% | 100% | 393 KB | 1 (+0) |
| [pom11/hscc](https://github.com/pom11/hscc) | E E B | 3,674 | 11,934 | 21.6 | 43% | 0% | 99% | 318 KB | 7 (+0) |
| [picoduck/wollipog](https://github.com/picoduck/wollipog) | E F B | 3,621 | 3,833 | 21.5 | 46% | 34% | 99% | 1,953 KB | 3 (+0) |
| [HarnessDesk/HarnessDesk](https://github.com/HarnessDesk/HarnessDesk) | E F B | 3,550 | 4,130 | 9.6 | 0% | 0% | 88% | 790 KB | 5 (+1) |
| [minhtri2710/munsu](https://github.com/minhtri2710/munsu) | E F A | 3,544 | 7,683 | 5.7 | 23% | 0% | 95% | 102 KB | 1 (+0) |
| [ArcavenAE/marvel](https://github.com/ArcavenAE/marvel) | E F B | 3,497 | 3,693 | 13.0 | 17% | 0% | 90% | 170 KB | 1 (+0) |
| [MoonLadderStudios/MoonMind](https://github.com/MoonLadderStudios/MoonMind) | E F C | 3,402 | 9,678 | 9.1 | 44% | 0% | 64% | 1,266 KB | 13 (+0) |
| [sleep2agi/agent-network](https://github.com/sleep2agi/agent-network) | E D B | 3,264 | 4,109 | 23.0 | 65% | 27% | 99% | 1,015 KB | 127 (+0) |
| [MeloMar-IT/spaghetti-code-foundry](https://github.com/MeloMar-IT/spaghetti-code-foundry) | E F D | 3,148 | 4,449 | 1.0 | 45% | 56% | 46% | 289 KB | 0 (+0) |
| [quadseven/loom](https://github.com/quadseven/loom) | E F C | 3,092 | 3,528 | 20.8 | 30% | 37% | 100% | 1,040 KB | 0 (+0) |
| [jacobhausler/hermes-workflows](https://github.com/jacobhausler/hermes-workflows) | E F C | 3,061 | 6,487 | 4.5 | 28% | 5% | 87% | 777 KB | 11 (+1) |
| [sbluemin/fleet-harness](https://github.com/sbluemin/fleet-harness) | E F C | 3,010 | 4,353 | 18.6 | 10% | 0% | 100% | 370 KB | 18 (+0) |
| [platypeeps/sd-ai-command-pack](https://github.com/platypeeps/sd-ai-command-pack) | E E C | 2,935 | 3,350 | 14.1 | 59% | 41% | 100% | 252 KB | 1 (+0) |
| [scbrown/shantytown](https://github.com/scbrown/shantytown) | E F B | 2,866 | 3,948 | 8.9 | 72% | 0% | 100% | 716 KB | 0 (+0) |
| [jordansmall/spindrift](https://github.com/jordansmall/spindrift) | E F B | 2,824 | 8,464 | 19.6 | 24% | 6% | 92% | 96 KB | 5 (+0) |
| [martinambrus/haive](https://github.com/martinambrus/haive) | E F A | 2,821 | 10,934 | 14.8 | 60% | 0% | 97% | 289 KB | 5 (+0) |
| [mindattic/MindAttic.Orchestrator](https://github.com/mindattic/MindAttic.Orchestrator) | E D C | 2,773 | 12,103 | 0.0 | 66% | 68% | 100% | 3,105 KB | 0 (+0) |
| [l4ci/rota](https://github.com/l4ci/rota) | E F B | 2,668 | 2,964 | 27.2 | 6% | 0% | 98% | 65 KB | 4 (+0) |
| [tale-project/tale](https://github.com/tale-project/tale) | E F B | 2,631 | 3,469 | 4.2 | 44% | 0% | 96% | 2,640 KB | 50 (+1) |
| [knacklabs/symphony-forge](https://github.com/knacklabs/symphony-forge) | E F C | 2,609 | 7,048 | 16.6 | 34% | 53% | 55% | 540 KB | 12 (+0) |
| [medici-finance/assay](https://github.com/medici-finance/assay) | E F B | 2,480 | 7,569 | 38.5 | 2% | 26% | 95% | 238 KB | 7 (+0) |
| [digitaldrywood/detent](https://github.com/digitaldrywood/detent) | E F D | 2,439 | 3,468 | 0.0 | 13% | 11% | 25% | 271 KB | 20 (+0) |
| [Amit-Roy/agent-console](https://github.com/Amit-Roy/agent-console) | E F B | 2,357 | 11,336 | 9.1 | 66% | 0% | 86% | 680 KB | 1 (+0) |
| [wwind123/coding-review-agent-loop](https://github.com/wwind123/coding-review-agent-loop) | E F B | 2,289 | 4,781 | 3.9 | 52% | 8% | 100% | 561 KB | 12 (+0) |
| [zeyxx/CYNIC](https://github.com/zeyxx/CYNIC) | E E C | 2,271 | 3,736 | 1.3 | 41% | 0% | 76% | 83 KB | 1 (+0) |
| [thoerwink8/fleet-dao](https://github.com/thoerwink8/fleet-dao) | E F B | 2,234 | 5,433 | 12.0 | 38% | 0% | 71% | 169 KB | 2 (+0) |
| [nikhilsoman/synlynk](https://github.com/nikhilsoman/synlynk) | E F C | 2,225 | 4,459 | 9.2 | 31% | 0% | 69% | 275 KB | 1 (+0) |
| [Eden-Sun/agents-manager](https://github.com/Eden-Sun/agents-manager) | E F C | 2,112 | 4,142 | 0.0 | 2% | 0% | 86% | 388 KB | 2 (+0) |
| [orbi-build/orbi](https://github.com/orbi-build/orbi) | E F B | 2,024 | 2,585 | 6.0 | 55% | 0% | 99% | 102 KB | 263 (+0) |
| [vilmire/adhdev](https://github.com/vilmire/adhdev) | E F D | 1,995 | 20,001 | 0.0 | 27% | 0% | 35% | 158 KB | 126 (+0) |
| [ztrange/veri](https://github.com/ztrange/veri) | E F B | 1,945 | 5,256 | 33.9 | 19% | 0% | 100% | 76 KB | 0 (+0) |
| [stranske/Orchestrator](https://github.com/stranske/Orchestrator) | E F B | 1,829 | 2,322 | 12.1 | 35% | 0% | 98% | 431 KB | 0 (+0) |
| [thefrederiksen/devthrottle](https://github.com/thefrederiksen/devthrottle) | E F D | 1,789 | 33,186 | 23.4 | 56% | 6% | 50% | 3,082 KB | 110 (+0) |
| [xiechimon/pacman](https://github.com/xiechimon/pacman) | E F A | 1,762 | 7,082 | 24.2 | 27% | 0% | 93% | 121 KB | 3 (+0) |
| [perfectuser21/cecelia](https://github.com/perfectuser21/cecelia) | E E B | 1,752 | 3,192 | 10.2 | 67% | 7% | 92% | 151 KB | 0 (+0) |
| [TrebuchetDynamics/autowork](https://github.com/TrebuchetDynamics/autowork) | E F D | 1,741 | 10,006 | 0.0 | 17% | 7% | 0% | 535 KB | 1 (+0) |
| [repairman29/chump](https://github.com/repairman29/chump) | E F E | 1,702 | 14,940 | 3.1 | 0% | 0% | 99% | 645 KB | 0 (+0) |
| [ptr727/ProjectTemplate](https://github.com/ptr727/ProjectTemplate) | E F B | 1,688 | 3,089 | 14.5 | 46% | 0% | 98% | 124 KB | 1 (+0) |
| [lukemcqueen/hermes-cortex](https://github.com/lukemcqueen/hermes-cortex) | E F D | 1,649 | 4,309 | 0.0 | 47% | 15% | 0% | 474 KB | 4 (+0) |
| [Claudfather/Claudlobby](https://github.com/Claudfather/Claudlobby) | E E B | 1,622 | 5,422 | 12.2 | 70% | 24% | 99% | 383 KB | 0 (+0) |
| [Gharib89/skills](https://github.com/Gharib89/skills) | E F B | 1,619 | 3,912 | 5.6 | 50% | 0% | 100% | 45 KB | 0 (+0) |
| [GCamposGit/DarkFactory](https://github.com/GCamposGit/DarkFactory) | E F B | 1,531 | 2,217 | 5.5 | 0% | 0% | 94% | 1,116 KB | 0 (+0) |
| [BlueTeam-OU/agent-fabric](https://github.com/BlueTeam-OU/agent-fabric) | E F C | 1,516 | 5,766 | 9.9 | 39% | 42% | 96% | 184 KB | 1 (+0) |
| [Round-Block/bisellium](https://github.com/Round-Block/bisellium) | E F A | 1,497 | 17,055 | 21.5 | 29% | 0% | 99% | 363 KB | 0 (+0) |
| [ijun17/centralu](https://github.com/ijun17/centralu) | E F C | 1,489 | 4,215 | 15.0 | 46% | 0% | 99% | 628 KB | 1 (+0) |
| [handline-dev/handline](https://github.com/handline-dev/handline) | E F A | 1,434 | 11,329 | 28.2 | 48% | 5% | 99% | 46 KB | 0 (+0) |
| [Johnprempeh2/gs-agentic-manager](https://github.com/Johnprempeh2/gs-agentic-manager) | E F B | 1,407 | 65,826 | 7.4 | 49% | 31% | 97% | 1,421 KB | 0 (+0) |
| [yogata/agent-dev-flow](https://github.com/yogata/agent-dev-flow) | E F C | 1,290 | 6,234 | 6.8 | 27% | 0% | 100% | 102 KB | 0 (+0) |
| [sourabhJainR/AUREN](https://github.com/sourabhJainR/AUREN) | E F B | 1,271 | 1,149 | 7.2 | 7% | 0% | 100% | 360 KB | 1 (+0) |
| [curie-eng/curie](https://github.com/curie-eng/curie) | E F B | 1,209 | 12,362 | 15.9 | 0% | 30% | 93% | 834 KB | 53 (+0) |
| [genaforvena/mishe-tauftauf](https://github.com/genaforvena/mishe-tauftauf) | E E C | 1,175 | 2,083 | 0.0 | 51% | 32% | 69% | 408 KB | 4 (+0) |
| [takecchi/alteroid](https://github.com/takecchi/alteroid) | E F A | 1,174 | 1,023 | 22.2 | 24% | 0% | 100% | 348 KB | 1 (+0) |
| [syntropic137/syntropic137](https://github.com/syntropic137/syntropic137) | E F A | 1,141 | 3,413 | 5.9 | 46% | 0% | 98% | 236 KB | 6 (+0) |
| [wecreates/Money-factory](https://github.com/wecreates/Money-factory) | E F B | 1,071 | 3,963 | 11.3 | 65% | 0% | 75% | 66 KB | 0 (+0) |
| [AndrewDryga/coop](https://github.com/AndrewDryga/coop) | E E C | 1,067 | 5,961 | 0.0 | 46% | 0% | 87% | 209 KB | 100 (+0) |
| [0xb1ob/picp](https://github.com/0xb1ob/picp) | E F B | 1,036 | 1,800 | 6.6 | 0% | 0% | 98% | 95 KB | 0 (+0) |
| [cLazyZombie/aaa](https://github.com/cLazyZombie/aaa) | E F C | 1,020 | 1,420 | 0.0 | 26% | 0% | 76% | 141 KB | 0 (+0) |
| [asklokesh/loki-mode](https://github.com/asklokesh/loki-mode) | F F C | 993 | 15,021 | 2.2 | 45% | 0% | 97% | 1,468 KB | 1,129 (+1) |
| [a3ka/dev-harness](https://github.com/a3ka/dev-harness) | F F E | 734 | 71,622 | 23.4 | 27% | 0% | 66% | 156 KB | 0 (+0) |
| [teststuffstash/homelab](https://github.com/teststuffstash/homelab) | F F C | 717 | 7,670 | 20.2 | 27% | 0% | 95% | 606 KB | 0 (+0) |
| [kryptobaseddev/cleo](https://github.com/kryptobaseddev/cleo) | F F A | 716 | 3,937 | 13.8 | 24% | 0% | 93% | 317 KB | 159 (+0) |
| [argszero/emrg](https://github.com/argszero/emrg) | F F B | 700 | 1,625 | 10.8 | 8% | 0% | 100% | 503 KB | 15 (+0) |
| [benmarte/talos](https://github.com/benmarte/talos) | F F B | 686 | 2,862 | 5.0 | 13% | 0% | 93% | 683 KB | 4 (+2) |
| [ellmos-ai/bach](https://github.com/ellmos-ai/bach) | F F B | 683 | 1,371 | 4.8 | 19% | 0% | 100% | 6,579 KB | 9 (+0) |
| [pmark/arcadia](https://github.com/pmark/arcadia) | F F B | 667 | 2,500 | 23.1 | 4% | 15% | 98% | 326 KB | 1 (+0) |
| [itsOmidKarami/kraft](https://github.com/itsOmidKarami/kraft) | F F B | 658 | 2,141 | 9.7 | 0% | 0% | 97% | 185 KB | 16 (+0) |
| [AnEntrypoint/gm](https://github.com/AnEntrypoint/gm) | F E E | 639 | 1,148 | 0.0 | 73% | 0% | 49% | 199 KB | 1 (+0) |
| [rjwalters/loom](https://github.com/rjwalters/loom) | F F C | 593 | 1,815 | 23.7 | 48% | 0% | 99% | 705 KB | 13 (+0) |
| [leshchenko1979/opencrabs-dev-factory](https://github.com/leshchenko1979/opencrabs-dev-factory) | F F D | 552 | 6,300 | 0.6 | 14% | 0% | – | 67 KB | 0 (+0) |
| [CodySwannGT/lisa](https://github.com/CodySwannGT/lisa) | F F B | 541 | 4,129 | 9.0 | 0% | 12% | 99% | 339 KB | 6 (+0) |
| [megamen32/agent-herder](https://github.com/megamen32/agent-herder) | F F D | 537 | 2,457 | 4.6 | 26% | 0% | 0% | 6,837 KB | 1 (+0) |
| [djimit/djimitflo](https://github.com/djimit/djimitflo) | F F A | 524 | 817 | 9.8 | 0% | 0% | 100% | 386 KB | 2 (+0) |
| [andromarces/agent-loops](https://github.com/andromarces/agent-loops) | F F D | 491 | 1,774 | 13.8 | 57% | 0% | – | 70 KB | 3 (+0) |
| [maba-pag/owlbear](https://github.com/maba-pag/owlbear) | F F B | 393 | 1,482 | 13.3 | 2% | 0% | 99% | 258 KB | 3 (+0) |
| [kinoko34077/devflow](https://github.com/kinoko34077/devflow) | F F C | 392 | 995 | 7.1 | 23% | 0% | 100% | 119 KB | 0 (+0) |
| [vamseeachanta/workspace-hub](https://github.com/vamseeachanta/workspace-hub) | F F D | 386 | 2,768 | 1.8 | 0% | 0% | 47% | 7,014 KB | 21 (+0) |
| [euron8/ai-dlc](https://github.com/euron8/ai-dlc) | F F E | 372 | 1,961 | 11.6 | 29% | 0% | 100% | 963 KB | 0 (+0) |
| [gilcambe/nexia](https://github.com/gilcambe/nexia) | F E C | 345 | 1,000 | 21.5 | 60% | 16% | 100% | 512 KB | 0 (+0) |
| [david-engelmann/maidan](https://github.com/david-engelmann/maidan) | F F A | 323 | 3,223 | 13.4 | 0% | 0% | 99% | 262 KB | 11 (+0) |
| [AviGopal/substrate](https://github.com/AviGopal/substrate) | F F C | 293 | 885 | 0.0 | 13% | 0% | 100% | 339 KB | 0 (+0) |
| [fpresta0607/code-goblins](https://github.com/fpresta0607/code-goblins) | F F A | 282 | 5,832 | 21.1 | 82% | 0% | 100% | 136 KB | 1 (+0) |
| [JacobStephens2/thirdshift](https://github.com/JacobStephens2/thirdshift) | F F B | 272 | 684 | 11.7 | 0% | 0% | 95% | 644 KB | 4 (+0) |
| [ShiroDoromoto/amenbo](https://github.com/ShiroDoromoto/amenbo) | F F C | 261 | 2,062 | 12.6 | 39% | 0% | 98% | 933 KB | 3 (+0) |
| [serious-alchemy/arbiter](https://github.com/serious-alchemy/arbiter) | F F B | 244 | 895 | 9.4 | 0% | 0% | 90% | 459 KB | 0 (+0) |
| [KelpCoin/DreamLedger](https://github.com/KelpCoin/DreamLedger) | F F E | 238 | 1,363 | 3.8 | 11% | 0% | 21% | 115 KB | 0 (+0) |
| [on-par/software-factory](https://github.com/on-par/software-factory) | F F A | 227 | 914 | 8.0 | 0% | 0% | 100% | 161 KB | 7 (+0) |
| [newsdayads/tigeriq-ai-lab](https://github.com/newsdayads/tigeriq-ai-lab) | F F C | 217 | 1,250 | 7.6 | 46% | 0% | 99% | 578 KB | 2 (+0) |
| [popcre/ai-devops](https://github.com/popcre/ai-devops) | F F B | 197 | 1,974 | 12.9 | 10% | 0% | 100% | 126 KB | 0 (+0) |
| [kurone-kito/idd-skill](https://github.com/kurone-kito/idd-skill) | F F E | 185 | 2,046 | 8.3 | 10% | 0% | 98% | 635 KB | 11 (+0) |
| [JKershaw/LinearViewer](https://github.com/JKershaw/LinearViewer) | F F B | 171 | 7,896 | 11.2 | 77% | 0% | 100% | 1,180 KB | 2 (+0) |
| [gvergnaud/bise](https://github.com/gvergnaud/bise) | F F C | 166 | 365 | 0.0 | 27% | 0% | 76% | 1,175 KB | 55 (+0) |
| [MoRen9527/TriMetaverse](https://github.com/MoRen9527/TriMetaverse) | F F D | 142 | 5,495 | 0.0 | 33% | 0% | 0% | 254 KB | 0 (+0) |
| [razzant/ouroboros](https://github.com/razzant/ouroboros) | F F B | 130 | 1,212 | 35.0 | 40% | 0% | 97% | 527 KB | 1,741 (+3) |
| [stabem/GraphHelm](https://github.com/stabem/GraphHelm) | F F D | 127 | 372 | 11.0 | 33% | 0% | – | 454 KB | 1 (+0) |
| [timerloggedout-spec/termux-monorepo](https://github.com/timerloggedout-spec/termux-monorepo) | F F C | 107 | 292,549 | 65.7 | 0% | 0% | 78% | 378 KB | 3 (+0) |
| [crewship-ai/crewship](https://github.com/crewship-ai/crewship) | F F B | 71 | 14,688 | 15.4 | 24% | 0% | 100% | 158 KB | 5 (+0) |
| [creedants/pstack-t3](https://github.com/creedants/pstack-t3) | F F C | 53 | 4,358 | 0.9 | 0% | 0% | 100% | 57 KB | 21 (+0) |
| [chetwerikoff/orchestrator-pack](https://github.com/chetwerikoff/orchestrator-pack) | F F B | 34 | 1,278 | 2.8 | 0% | 0% | 99% | 653 KB | 1 (+0) |
| [Cheekyfellastef/stephan-os](https://github.com/Cheekyfellastef/stephan-os) | F F B | 25 | 1,066 | 7.6 | 0% | 0% | 97% | 544 KB | 0 (+0) |
| [Minntooos/Compounding-Loop](https://github.com/Minntooos/Compounding-Loop) | F F B | 17 | 3,424 | 0.0 | 54% | 0% | 96% | 70 KB | 0 (+0) |
| [automagik-dev/genie](https://github.com/automagik-dev/genie) | F F A | 15 | 2,553 | 2.4 | 18% | 0% | 88% | 151 KB | 351 (+0) |
| [itkadr-git/myrmidon](https://github.com/itkadr-git/myrmidon) | F F B | 0 | 9,418 | 77.7 | 0% | 0% | 96% | 1,570 KB | 0 (+0) |
| [songsid/AgEnD](https://github.com/songsid/AgEnD) | F F B | – | – | 50.1 | 0% | 0% | 100% | 1,452 KB | 8 (+0) |
| [purlis/purlis](https://github.com/purlis/purlis) | F B B | – | – | 46.6 | 80% | 36% | 98% | 1,029 KB | 12 (+0) |
| [Apeloff1/Skeleton](https://github.com/Apeloff1/Skeleton) | F F D | 0 | 66,463 | 38.4 | 26% | 0% | 26% | 3,975 KB | 1 (+0) |
| [HJewkes/titan-platform](https://github.com/HJewkes/titan-platform) | F F A | 0 | 43 | 33.1 | 0% | 0% | 99% | 29 KB | 0 (+0) |
| [goat-si/goat](https://github.com/goat-si/goat) | F F B | – | – | 30.6 | 45% | 0% | 99% | 3,196 KB | 174 (+1) |
| [modu-ai/moai-adk](https://github.com/modu-ai/moai-adk) | F F C | – | – | 30.0 | – | – | 85% | 263 KB | 1,264 (+0) |
| [giantswarm/beekeeper](https://github.com/giantswarm/beekeeper) | F F B | 0 | 3,365 | 26.6 | 0% | 0% | 100% | 22 KB | 0 (+0) |
| [uw-syfi/vibesys](https://github.com/uw-syfi/vibesys) | F F B | 0 | 1,947 | 21.4 | 0% | 0% | 79% | 242 KB | 144 (+1) |
| [cbusillo/codex-skills](https://github.com/cbusillo/codex-skills) | F F C | 0 | 0 | 20.6 | 0% | 0% | 100% | 598 KB | 5 (+0) |
| [coreplanelabs/switchboard](https://github.com/coreplanelabs/switchboard) | F F B | – | – | 20.6 | – | – | 99% | 884 KB | 5 (+0) |
| [gastownhall/gascity](https://github.com/gastownhall/gascity) | F E B | – | – | 18.9 | 51% | 0% | 91% | 2,290 KB | 1,607 (+3) |
| [nateprich-projects/command-center](https://github.com/nateprich-projects/command-center) | F F B | – | – | 18.2 | 14% | 0% | 99% | 1,120 KB | 0 (+0) |
| [zach-source/claude-factory](https://github.com/zach-source/claude-factory) | F F B | – | – | 18.2 | – | – | 99% | 703 KB | 3 (+0) |
| [kasofsk/chuggy](https://github.com/kasofsk/chuggy) | F F D | 0 | 1,698 | 17.1 | 0% | 0% | – | 124 KB | 2 (+0) |
| [Zennay/zCloud](https://github.com/Zennay/zCloud) | F F D | 0 | 0 | 16.2 | 10% | 0% | 12% | 279 KB | 0 (+0) |
| [griffinwork40/agent-afk](https://github.com/griffinwork40/agent-afk) | F F A | 0 | 199 | 16.1 | 0% | 0% | 86% | 68 KB | 67 (+0) |
| [alexwaumann/code-foundry](https://github.com/alexwaumann/code-foundry) | F F B | 0 | 3,745 | 15.9 | 0% | 0% | 82% | 340 KB | 0 (+0) |
| [Simple-With-Us/BotFleet](https://github.com/Simple-With-Us/BotFleet) | F F B | – | – | 15.7 | 53% | 18% | 97% | 1,050 KB | 4 (+0) |
| [gustavomhss/hugr-orchestra](https://github.com/gustavomhss/hugr-orchestra) | F F B | 0 | 65,900 | 15.2 | 0% | 0% | 98% | 202 KB | 0 (+0) |
| [buildd-ai/buildd](https://github.com/buildd-ai/buildd) | F F B | 0 | 20,717 | 11.0 | 0% | 0% | 98% | 640 KB | 2 (+0) |
| [ToanMobile/agent-workbench](https://github.com/ToanMobile/agent-workbench) | F F C | 0 | 1,221 | 10.0 | 0% | 0% | 88% | 688 KB | 2 (+0) |
| [Sharper-Flow/concord](https://github.com/Sharper-Flow/concord) | F F A | 0 | 963 | 9.8 | 19% | 0% | 97% | 319 KB | 2 (+0) |
| [Gulliby-development/baked](https://github.com/Gulliby-development/baked) | F F B | 0 | 0 | 9.5 | 0% | 0% | 99% | 981 KB | 2 (+0) |
| [obselate/tokate](https://github.com/obselate/tokate) | F F D | – | – | 9.1 | – | – | 98% | 43 KB | 1 (+0) |
| [Egoushka/chargehand](https://github.com/Egoushka/chargehand) | F F A | 0 | 365 | 7.5 | 0% | 0% | 92% | 78 KB | 1 (+0) |
| [shep-pm/shep-kelpie](https://github.com/shep-pm/shep-kelpie) | F F C | 0 | 0 | 7.5 | 0% | 0% | 100% | 42 KB | 0 (+0) |
| [AISquare-Studio/aisquare-cli](https://github.com/AISquare-Studio/aisquare-cli) | F F B | – | – | 6.7 | – | – | 89% | 682 KB | 6 (+0) |
| [G-Eskayo/marvin](https://github.com/G-Eskayo/marvin) | F F B | 0 | 144 | 6.6 | 0% | 0% | 100% | 107 KB | 3 (+0) |
| [cristiangirlea/harness](https://github.com/cristiangirlea/harness) | F F B | 0 | 379 | 6.1 | 0% | 0% | 97% | 53 KB | 3 (+0) |
| [James3014/Nexus-new](https://github.com/James3014/Nexus-new) | F F B | 0 | 0 | 6.0 | 0% | 0% | 100% | 1,060 KB | 0 (+0) |
| [Derek-X-Wang/wefty](https://github.com/Derek-X-Wang/wefty) | F F A | 0 | 0 | 5.6 | 0% | 0% | 100% | 269 KB | 0 (+0) |
| [saymyname-app/agent-factory](https://github.com/saymyname-app/agent-factory) | F F C | 0 | 420 | 5.5 | 0% | 0% | 98% | 485 KB | 0 (+0) |
| [mickeyyaya/evolve-loop](https://github.com/mickeyyaya/evolve-loop) | F E B | – | – | 5.2 | 46% | 48% | 80% | 86 KB | 8 (+0) |
| [dreadnought-foundry/bureau-pipeline](https://github.com/dreadnought-foundry/bureau-pipeline) | F F B | 0 | 12 | 5.1 | 0% | 0% | 98% | 993 KB | 0 (+0) |
| [raiki61/works-factory](https://github.com/raiki61/works-factory) | F F C | 0 | 0 | 5.1 | – | – | 100% | 180 KB | 1 (+0) |
| [fontanierh/atelier](https://github.com/fontanierh/atelier) | F F D | – | – | 5.0 | – | – | 100% | 154 KB | 4 (+0) |
| [beyond10x/conductor](https://github.com/beyond10x/conductor) | F F B | 0 | 0 | 4.7 | 0% | 0% | 100% | 1,536 KB | 0 (+0) |
| [drmoisan/drm-copilot](https://github.com/drmoisan/drm-copilot) | F F B | 0 | 18,996 | 4.5 | 0% | 0% | 98% | 24 KB | 0 (+0) |
| [feigi/fleet-plugin](https://github.com/feigi/fleet-plugin) | F F C | 0 | 0 | 4.5 | – | – | 96% | 215 KB | 1 (+0) |
| [sinsan-develop/Anvil](https://github.com/sinsan-develop/Anvil) | F F D | 0 | 25,013 | 4.5 | 0% | 0% | – | 204 KB | 0 (+0) |
| [marioatcloudvane/litefactory](https://github.com/marioatcloudvane/litefactory) | F F D | 0 | 786 | 4.4 | 0% | 0% | 42% | 146 KB | 17 (+1) |
| [keanji-x/neige-calm](https://github.com/keanji-x/neige-calm) | F F B | – | – | 4.3 | – | – | 79% | 312 KB | 1 (+0) |
| [PASAKON/Agents-Core](https://github.com/PASAKON/Agents-Core) | F F D | – | – | 4.2 | 14% | 0% | 0% | 206 KB | 0 (+0) |
| [verkyyi/claude-fleet](https://github.com/verkyyi/claude-fleet) | F F C | 0 | 322 | 3.9 | 0% | 0% | 84% | 636 KB | 2 (+0) |
| [akmaier/agent-m](https://github.com/akmaier/agent-m) | F F C | – | – | 3.8 | – | – | 100% | 190 KB | 2 (+0) |
| [ShipfoxHQ/shipfox](https://github.com/ShipfoxHQ/shipfox) | F F B | 0 | 26 | 3.3 | 0% | 0% | 89% | 489 KB | 89 (+0) |
| [AutoDevJapan/cc-pc-tools-rs](https://github.com/AutoDevJapan/cc-pc-tools-rs) | F F A | 0 | 288 | 3.2 | 0% | 0% | 100% | 370 KB | 0 (+0) |
| [marcogallotta/switchstand](https://github.com/marcogallotta/switchstand) | F F B | – | – | 3.2 | – | – | 99% | 87 KB | 0 (+0) |
| [Agent-Clubhouse/Goobers](https://github.com/Agent-Clubhouse/Goobers) | F F A | – | – | 3.1 | – | – | 97% | 243 KB | 9 (+0) |
| [rick-dev-creator/avala](https://github.com/rick-dev-creator/avala) | F F B | 0 | 692 | 3.1 | 0% | 0% | 83% | 1,423 KB | 1 (+0) |
| [melvenac/Self-Improving-Agent](https://github.com/melvenac/Self-Improving-Agent) | F F B | 0 | 0 | 3.0 | 0% | 0% | 96% | 127 KB | 0 (+0) |
| [a11ign/agent-org](https://github.com/a11ign/agent-org) | F F C | 0 | 0 | 2.7 | 0% | 0% | 97% | 249 KB | 0 (+0) |
| [Agrim-Intelligence/sigma](https://github.com/Agrim-Intelligence/sigma) | F F B | 0 | 1,486 | 2.6 | 0% | 0% | 96% | 730 KB | 2 (+0) |
| [mssoka/gru-command](https://github.com/mssoka/gru-command) | F F B | 0 | 5,330 | 2.5 | 21% | 0% | 87% | 776 KB | 0 (+0) |
| [noahdgrant/nightshift](https://github.com/noahdgrant/nightshift) | F F C | – | – | 2.5 | – | – | 99% | 50 KB | 1 (+0) |
| [brandonapol/saddle](https://github.com/brandonapol/saddle) | F F B | 0 | 0 | 2.4 | – | – | 99% | 59 KB | 3 (+0) |
| [ElectricJack/agent-queue](https://github.com/ElectricJack/agent-queue) | F F B | – | – | 2.4 | – | – | 79% | 416 KB | 9 (+0) |
| [henningfutrell/hopper](https://github.com/henningfutrell/hopper) | F F B | 0 | 476 | 2.4 | 0% | 0% | 84% | 137 KB | 1 (+0) |
| [turbokast/mythhelm](https://github.com/turbokast/mythhelm) | F F B | – | – | 2.4 | – | – | 98% | 54 KB | 0 (+0) |
| [MattFlower/limitless](https://github.com/MattFlower/limitless) | F F C | – | – | 2.1 | – | – | 98% | 165 KB | 0 (+0) |
| [aphrollo/aphrollo-tools](https://github.com/aphrollo/aphrollo-tools) | F F A | – | – | 1.9 | – | – | 98% | 149 KB | 0 (+0) |
| [HJewkes/agent-chat](https://github.com/HJewkes/agent-chat) | F F C | 0 | 58 | 1.9 | 0% | 0% | 99% | 271 KB | 0 (+0) |
| [handarbeit/fabrik](https://github.com/handarbeit/fabrik) | F F D | 0 | 1,106 | 1.8 | 0% | 0% | 0% | 286 KB | 25 (+0) |
| [Flip-Engineering/baton](https://github.com/Flip-Engineering/baton) | F F D | 0 | 0 | 1.7 | – | – | 0% | 348 KB | 1 (+0) |
| [G-ACE-inc/server-core](https://github.com/G-ACE-inc/server-core) | F F C | 0 | 6,153 | 1.7 | 0% | 0% | 98% | 48 KB | 0 (+0) |
| [rafalpodles/board-planner](https://github.com/rafalpodles/board-planner) | F F C | 0 | 80 | 1.6 | 0% | 0% | 97% | 104 KB | 4 (+0) |
| [myungjoo/HIL-Claw](https://github.com/myungjoo/HIL-Claw) | F F B | 0 | 5 | 1.5 | 0% | 0% | 100% | 101 KB | 0 (+0) |
| [racecraft-lab/racecraft-plugins-public](https://github.com/racecraft-lab/racecraft-plugins-public) | F F A | 0 | 150 | 1.5 | 0% | 0% | 100% | 298 KB | 5 (+0) |
| [sidorenkoalex/artel](https://github.com/sidorenkoalex/artel) | F F B | 0 | 0 | 1.5 | – | – | 96% | 379 KB | 0 (+0) |
| [R4yHarris/github-agent-roster](https://github.com/R4yHarris/github-agent-roster) | F F D | – | – | 1.4 | – | – | – | 710 KB | 1 (+0) |
| [masseater/msa](https://github.com/masseater/msa) | F F D | 0 | 0 | 1.3 | – | – | 48% | 26 KB | 0 (+0) |
| [kodmial/continuum](https://github.com/kodmial/continuum) | F F C | 0 | 625 | 1.2 | 0% | 0% | 86% | 687 KB | 0 (+0) |
| [Userfrom1995/RandomLabs](https://github.com/Userfrom1995/RandomLabs) | F F C | 0 | 545 | 1.1 | 0% | 0% | 91% | 3,845 KB | 1 (+0) |
| [phanlemanh/acceptance-gate-kit](https://github.com/phanlemanh/acceptance-gate-kit) | F F C | – | – | 1.0 | – | – | 94% | 697 KB | 0 (+0) |
| [OpenAgentsInc/openagents](https://github.com/OpenAgentsInc/openagents) | F F D | – | – | 0.9 | 28% | 40% | 0% | 1,166 KB | 470 (+1) |
| [floor/teamcli](https://github.com/floor/teamcli) | F F B | 0 | 121 | 0.7 | 0% | 0% | 74% | 461 KB | 2 (+0) |
| [frontiermaxxing/Nitely](https://github.com/frontiermaxxing/Nitely) | F F E | – | – | 0.7 | – | – | 75% | 336 KB | 1 (+0) |
| [ekayaprod/jules-agent-roster](https://github.com/ekayaprod/jules-agent-roster) | F F B | – | – | 0.6 | – | – | 95% | 66 KB | 4 (+0) |
| [jianghailong-xy/orbit](https://github.com/jianghailong-xy/orbit) | F F B | – | – | 0.6 | 37% | 50% | 78% | 971 KB | 9 (+0) |
| [rahulnakmol/agentic-ayudha](https://github.com/rahulnakmol/agentic-ayudha) | F F A | – | – | 0.6 | – | – | 99% | 98 KB | 0 (+0) |
| [unxed/lunobot](https://github.com/unxed/lunobot) | F F C | 0 | 329 | 0.6 | 0% | 0% | 98% | 156 KB | 2 (+0) |
| [bwsalmon/silo](https://github.com/bwsalmon/silo) | F F A | 0 | 2,172 | 0.5 | 0% | 0% | 100% | 29 KB | 0 (+0) |
| [renatobardi/oute-agent](https://github.com/renatobardi/oute-agent) | F F D | – | – | 0.4 | – | – | – | 56 KB | 0 (+0) |
| [rafarc21/fleetflare](https://github.com/rafarc21/fleetflare) | F F B | 0 | 121 | 0.3 | 0% | 0% | 92% | 504 KB | 0 (+0) |
| [wsp-labs/wsp](https://github.com/wsp-labs/wsp) | F F A | – | – | 0.3 | – | – | 89% | 163 KB | 16 (+0) |
| [illideristudios/chief-of-stuff](https://github.com/illideristudios/chief-of-stuff) | F F C | – | – | 0.2 | – | – | 96% | 99 KB | 1 (+0) |
| [alfianisnan26/claudepilot](https://github.com/alfianisnan26/claudepilot) | F F C | – | – | 0.1 | – | – | 100% | 472 KB | 0 (+0) |
| [ArtVsMark/Engineering-Pipeline-Mechanisms](https://github.com/ArtVsMark/Engineering-Pipeline-Mechanisms) | F F A | – | – | 0.1 | – | – | 100% | 160 KB | 2 (+0) |
| [bajoicheg/g-cdc](https://github.com/bajoicheg/g-cdc) | F F D | – | – | 0.1 | – | – | 20% | 154 KB | 0 (+0) |
| [dronrider/devkit](https://github.com/dronrider/devkit) | F F D | 0 | 30,906 | 0.1 | 0% | 0% | 0% | 1,317 KB | 0 (+0) |
| [marwanvx/dovet](https://github.com/marwanvx/dovet) | F F B | – | – | 0.1 | – | – | 80% | 83 KB | 0 (+0) |
| [nexus-substrate/nexus-agents](https://github.com/nexus-substrate/nexus-agents) | F F A | – | – | 0.1 | – | – | 100% | 127 KB | 26 (+0) |
| [AnEntrypoint/rs-plugkit](https://github.com/AnEntrypoint/rs-plugkit) | F F E | – | – | 0.0 | – | – | 99% | 509 KB | 0 (+0) |
| [boundring/hngh](https://github.com/boundring/hngh) | F F D | – | – | 0.0 | – | – | 0% | 110 KB | 0 (+0) |
| [byronxlg/unattended](https://github.com/byronxlg/unattended) | F F B | – | – | 0.0 | – | – | 91% | 43 KB | 0 (+0) |
| [Disinto/disinto](https://github.com/Disinto/disinto) | F F D | – | – | 0.0 | – | – | – | 80 KB | 0 (+0) |
| [DraconDev/pi-goal-list-loop-audit](https://github.com/DraconDev/pi-goal-list-loop-audit) | F F C | 0 | 66 | 0.0 | 0% | 0% | 65% | 554 KB | 31 (+0) |
| [fabrig-ai/temper](https://github.com/fabrig-ai/temper) | F F D | 0 | 25,282 | 0.0 | 62% | 0% | – | 209 KB | 0 (+0) |
| [hcipengm/cogneva](https://github.com/hcipengm/cogneva) | F F D | 0 | 1,318 | 0.0 | 11% | 0% | 30% | 1,672 KB | 37 (+0) |
| [hisamekms/dagq](https://github.com/hisamekms/dagq) | F F D | – | – | 0.0 | – | – | 4% | 474 KB | 0 (+0) |
| [ihsan-sa/autobox](https://github.com/ihsan-sa/autobox) | F F D | – | – | 0.0 | – | – | 0% | 342 KB | 0 (+0) |
| [janoist1/projectman](https://github.com/janoist1/projectman) | F F D | – | – | 0.0 | – | – | – | 320 KB | 0 (+0) |
| [jonathanbranam/bridle](https://github.com/jonathanbranam/bridle) | F F C | 0 | 279 | 0.0 | 0% | 0% | 96% | 269 KB | 0 (+0) |
| [kriscendobot/garden](https://github.com/kriscendobot/garden) | F F D | – | – | 0.0 | – | – | 0% | 673 KB | 3 (+0) |
| [leshchenko1979/agent-factories](https://github.com/leshchenko1979/agent-factories) | F F D | 0 | 112 | 0.0 | 0% | 0% | – | 1,044 KB | 1 (+0) |
| [marius-patrik/DarkFactory](https://github.com/marius-patrik/DarkFactory) | F F A | – | – | 0.0 | – | – | 99% | 73 KB | 3 (+0) |
| [pullboard-dev/pullboard](https://github.com/pullboard-dev/pullboard) | F F D | 0 | 555 | 0.0 | 0% | 0% | 28% | 308 KB | 854 (+0) |
| [sase-org/sase](https://github.com/sase-org/sase) | F F C | – | – | 0.0 | 34% | 15% | 50% | 88 KB | 6 (+0) |
| [shine2lay/temper-ai](https://github.com/shine2lay/temper-ai) | F F A | 0 | 0 | 0.0 | – | – | 92% | 254 KB | 0 (+0) |
| [Simon-McIntosh/reckon](https://github.com/Simon-McIntosh/reckon) | F F D | 0 | 7,795 | 0.0 | 61% | 0% | 0% | 3,286 KB | 0 (+0) |
| [tamago2022/tamago-shinchoku](https://github.com/tamago2022/tamago-shinchoku) | F C E | – | – | 0.0 | 79% | 95% | 94% | 51,042 KB | 0 (+0) |
| [tampajohn/chug](https://github.com/tampajohn/chug) | F F D | 0 | 2 | 0.0 | 90% | 0% | – | 202 KB | 5 (+0) |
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
