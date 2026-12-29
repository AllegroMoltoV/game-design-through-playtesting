---
name: game-design-through-playtesting
description: Design and test how players change their next action in response to a game. Use for inventing mechanics, designing encounters or levels, reviewing existing gameplay, building small prototypes, and interpreting playtests.
metadata:
  version: "0.7.0"
---

# Design and test changes in player behavior

Make games more engaging by designing a cycle in which a player tries something of their own accord, the game responds, and that response changes what the player does next. Test the conditions that make this cycle possible.

Players can miss opportunities the designer expected them to notice. Too much guidance or convenience can take away the pleasure of figuring things out. No model can anticipate everything a player knows or might try.

Treat the player's train of thought as a hypothesis. Translate it into observable actions and check which paths the game supports. Use playtests and conversation to find gaps in the predictions, then iterate quickly on both the game and the model.

Give players room to follow their curiosity, experiment, learn from mistakes, and develop their own ways to play.

## 1. Establish scope and roles

Read the agreed setting, concept, production constraints, and earlier playtest findings. The agent generates ideas, builds prototypes, checks behavior, and recommends changes. The designer sets creative direction, evaluates the experience, and decides what to adopt. Start and stop at the steps covered by the request. Leave the game untouched for a proposal or review.

## 2. Predict what players might try

Reconstruct what a player has experienced and what they can see and hear now. Infer possible goals, knowledge, questions, and expectations, then translate them into actions. Include experiments and decisions to pass something by. Model just enough to examine the current question.

See [Player behavior and discovery](references/player-behavior.md).

## 3. Design a change in behavior

Compare predicted actions with existing responses to find opportunities for new play. Trace prior experience → expectation → action → response → change in knowledge → next action. Allow a playful reaction to stand on its own. Choose a hypothesis worth trying and specify observations that would support or contradict it before building.

See [Generating ideas for play](references/ideation.md).

## 4. Build a small prototype

Implement the smallest change that lets you evaluate the hypothesis. Keep the original available for comparison, make retries quick, expose the values you need to tune, and capture inputs and outcomes. Prioritize the feel and presentation needed to judge the change. Keep the time to the next playtest short.

## 5. Check actions and responses

Before human play, check that players can encounter a clue, act on it, observe a response, and apply what they learn. Compare effort, expectations, and rewards on a first attempt and after practice. Identify opportunities lost by removing friction. Separate observed facts, results that depend on assumptions, and judgments that require a person.

See [Knowledge model](references/knowledge-model.md), [Effort and rewards](references/reward.md), and [Playtest checks](references/playtest.md).

## 6. Find gaps through play and conversation

Save your predictions. Let a person play without revealing the trick or solution. Compare their actions and comments with the predictions. Investigate the earliest divergence using the implementation and input history. Ask an open question only when the player's experience could change the decision and the evidence cannot resolve it. Keep personal reactions separate from design intentions.

## 7. Choose the next iteration

Update the player model and repeat the relevant checks. Compare changing the game, keeping it as it is, and developing an unexpected way to play. Identify what each option gives up. Treat feedback as evidence before turning it into a change. Bring creative decisions to the designer, then repeat within the agreed scope. Keep game-specific findings and reusable checks in the project.
