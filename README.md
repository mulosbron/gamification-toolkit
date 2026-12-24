# Gamification Toolkit

Helps teachers and course designers build learning games: board games, card games, escape rooms and gamified courses.

It starts from the learning goal and makes the skill part of the play instead of a quiz added at the end. Scripts test rules, decks and reward curves before you print anything or bring it to class.

## Try asking

- "Make a board game that teaches fractions to a class of 24 ten-year-olds in 40 minutes."
- "Design an escape room about photosynthesis with paper puzzles only."
- "Check this card deck for four players: is it balanced, and can I print it?"
- "Plan XP, quests and badges for a four-week coding course without a public ranking."
- "My students lost interest after the second week. What is wrong with the reward system?"

## Install

```bash
git clone https://github.com/mulosbron/gamification-toolkit ~/.claude/skills/gamification-toolkit
```

This is the Claude Code skills folder. For another agent that reads `SKILL.md`, clone into its skills folder instead. Then describe your task in plain language: [SKILL.md](SKILL.md) picks the agents.

## Ways to use it

| Task | Use it when | You get |
|---|---|---|
| **Design** | You need a new game or gamified course | Rules, components, a sample turn or timeline, and a playtest plan |
| **Diagnose** | A game or course loses its players | Likely causes, proposed rule changes and what to measure |

## Agents

| Agent | Use it for |
|---|---|
| [board-game-design-agent](agents/board-game-design-agent.md) | Board, box, path or classroom kit games |
| [card-game-design-agent](agents/card-game-design-agent.md) | Educational decks, flash cards and team card activities |
| [digital-gamification-agent](agents/digital-gamification-agent.md) | XP, levels, quests, badges, course arcs and platforms |
| [escape-game-design-agent](agents/escape-game-design-agent.md) | Escape rooms, puzzle chains, stations and ciphers |
| [game-engineering-agent](agents/game-engineering-agent.md) | Motivation, difficulty, flow, feedback and rewards. Works alongside the others |

## What's inside

| Folder | Contents |
|---|---|
| `agents/` | Five specialist prompts |
| `references/` | Guides for each game format and for motivation |
| `scripts/` | Simulators, generators, checks and tests |
| `tools/` | Example decks, boards, puzzle chains, XP plans and reward ladders |

## References

| Topic | Guides |
|---|---|
| Board and box games | [board-game-design-process](references/board-game-design-process.md), [board-components](references/board-components.md), [box-game-examples](references/box-game-examples.md), [board-game-publishing-and-crowdfunding](references/board-game-publishing-and-crowdfunding.md) |
| Card games | [card-deck-design](references/card-deck-design.md), [card-game-mechanics](references/card-game-mechanics.md), [card-game-playtesting](references/card-game-playtesting.md), [flash-card-activities](references/flash-card-activities.md), [team-card-challenges](references/team-card-challenges.md), [feedback-card-design](references/feedback-card-design.md) |
| Escape games | [escape-game-design-process](references/escape-game-design-process.md), [escape-game-scenarios](references/escape-game-scenarios.md), [escape-game-warmups](references/escape-game-warmups.md), [escape-room-hints-and-debrief](references/escape-room-hints-and-debrief.md), [locks-and-puzzle-design](references/locks-and-puzzle-design.md), [digital-escape-game-design](references/digital-escape-game-design.md) |
| Digital gamification | [digital-game-mechanics](references/digital-game-mechanics.md), [gamification-design-model](references/gamification-design-model.md), [gamification-platforms](references/gamification-platforms.md), [course-progression-arcs](references/course-progression-arcs.md), [hook-model-lesson-plan](references/hook-model-lesson-plan.md), [immersive-learning-technology](references/immersive-learning-technology.md), [reward-design](references/reward-design.md) |
| Motivation and diagnosis | [player-motivation-theory](references/player-motivation-theory.md), [player-types-and-personas](references/player-types-and-personas.md), [octalysis-motivation-drives](references/octalysis-motivation-drives.md), [flow-and-player-journey](references/flow-and-player-journey.md), [feedback-and-core-loops](references/feedback-and-core-loops.md), [storytelling-and-player-journeys](references/storytelling-and-player-journeys.md), [game-design-diagnosis](references/game-design-diagnosis.md) |
| Known games and student work | [adapting-known-games](references/adapting-known-games.md), [familiar-game-formats](references/familiar-game-formats.md), [chess-and-mind-games](references/chess-and-mind-games.md), [student-game-creation](references/student-game-creation.md), [game-clubs-and-student-designers](references/game-clubs-and-student-designers.md) |

## Scripts

Run from the toolkit folder. Files in `tools/` are examples to adapt, and every script has `--help`.

```bash
# board games
python scripts/board_layout.py --length 30 --question 0.4 --chance 0.15 --bonus 0.1 --penalty 0.05 --format svg --seed 3
python scripts/simulate_path.py tools/race_path.json --games 3000 --seed 7

# card games
python scripts/deck_check.py tools/example_deck.csv --players 4 --hand 5
python scripts/deal_sim.py tools/example_deck.csv --players 4 --hand 5 --seed 3 --target type=power --trials 5000
python scripts/print_cards.py tools/example_deck.csv -o ../deck.html --name "Class Deck"

# digital gamification
python scripts/xp_curve.py tools/four-week-xp.json
python scripts/unlock_plan.py tools/four-week-unlocks.json
python scripts/leaderboard_sim.py

# escape games
python scripts/validate_chain.py tools/kindergarten-shapes-chain.json
python scripts/cipher_kit.py caesar "GAME" --shift 3
python scripts/station_cards.py tools/kindergarten-shapes-chain.json

# motivation and rewards
python scripts/audit_design.py tools/design_reading_quest.json
python scripts/reward_ladder.py tools/rewards_balanced.json
python scripts/flow_curve.py tools/curve_healthy.json

# toolkit checks
python scripts/validate_skillset.py
python -m pytest -p no:cacheprovider scripts -q
```

## Requirements

- Python 3.10 or newer, standard library only.
- `pytest` for the test suite.

## Limits

- Simulations test your assumptions. They do not show that a game is fun or that students learn. Try it with a real class.
- Designs include a way to take part without competing and a paper fallback. Public rankings that shame learners are avoided.
- Check safety, accessibility, student privacy and school rules before use.

## Related toolkits

- [card-game-design-toolkit](https://github.com/mulosbron/card-game-design-toolkit): commercial card games and deckbuilders
- [game-experience-engineering-toolkit](https://github.com/mulosbron/game-experience-engineering-toolkit): game feel, visuals, animation, audio and performance
- [writing-and-editorial-toolkit](https://github.com/mulosbron/writing-and-editorial-toolkit): writing, editing and worldbuilding
