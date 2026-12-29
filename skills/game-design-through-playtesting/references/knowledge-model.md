# Testing with a player knowledge model

## 1. Choose a method

Define the states, comparisons, counterexamples, and stopping condition needed to test the hypothesis. Inspect existing tools. Choose the simplest adequate method among direct input, replay, knowledge-dependent action selection, and state exploration. Use the game's own technology where practical and leave unrelated state out.

## 2. Model the player as a state machine

Separate game state (G), observable information (O), player knowledge (K), and the policy for choosing actions (P). Base decisions only on information the player can access. Distinguish presentation from understanding, knowing a control from executing it, and resetting the game from retaining knowledge. Allow missed cues, misinterpretation, and spontaneous experiments.

Use the following transitions. The action is a. A prime marks an updated value.

```text
a  = Select(P, K, O)
G' = Transition(G, a)
O' = Observe(G, a, G')
K' = Learn(K, a, O')
```

## 3. Build a repeatable check

Prefer the actual game logic or direct inputs. If you need a separate simulation, compare it with the game on representative runs. Make setup, action selection, state updates, and recording repeatable without requiring an agent to guess during execution.

## 4. Compare conditions

Replay identical inputs to isolate changes in the game. Let actions vary with observed information to test how choices might change. Vary knowledge, cues, restrictions, or rewards. Locate the first divergence and its cause, changes in effort, and opportunities gained or lost. Remove assumptions to seek counterexamples. State the limits of the search. A possible route alone cannot establish that a human will choose it.

## 5. Update and retest

Keep the original predictions. Add the smallest state or branch needed to represent what the conversation revealed. Preserve valid alternatives and rerun earlier checks. Reproduce the observed behavior, then make a fresh prediction about behavior outside the evidence used for the update. Test it in the next session. Keep game-specific findings in the project and change the skill only for problems with the method itself.
