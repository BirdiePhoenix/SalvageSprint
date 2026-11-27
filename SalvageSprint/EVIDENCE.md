# Week 1 evidence

Keep this short. Bullet points, a small table and one diagram or code trace are enough. This is your checkpoint record, not an extra report. Replace the prompts as you work.

Name: Felix Johansson
Exact Unity version: 6000.3.26f1
Checkpoint commit / repository: https://github.com/BirdiePhoenix/SalvageSprint
Current stage and anything unfinished: Stage 5, everything is finnished

## Initial prediction

Three observations the rival needs, including one it might not have:
1. The location of the nearest scrap
2. Where the obstacles are
3. What to do if a scrap is unavailble

Seeing a pickup across a gap proves / does not prove reachability because:
- It doesn't prove it, since there might be no way across the gap.

One question about NPC behaviour:
- In Shadow of Mordor and Shadow of War, how do they make so the enemies remember if they have encountered or killed
  the player.

## One complete trace

Use one actual situation. Include:
- the observation data,
  - The Rival doesn't always go straight for the closest one, at least not when only one is left.
- derived facts,
  - If a target isn't inside the rivals field of view it doesn't know it exists.
- selected task and reason,
  - It start with Explore, when no scraps are in range
- movement request/result,
  - When exploring it always start by going in the same direction. Everytime it reaches to a new Survey Point it gets
    a new request

- and how feedback affects a later decision.
  - It will keep on exploring until a new target enters its field of view, then it will start collecting

- Identify the responsible code locations. A tiny state diagram can accompany this trace.
  - In the method Choose(AgentFacts facts) inside DecisionPolicy it checks if there's a usable target, else it sets
    TaskKind to Explore.
  - Inside the RivalBrains Update method it checks if it should explore and then decides to wich surveyPoint it should
    go to.
  - The PickupSensor is also responsible since it checks if there is a target in range.

## Scenario record

| Scenario | Predicted result | Observed result and short evidence / remaining issue | Completed behaviour |
|---|---|---|---|
| Normal loop and restart |I predict that the rival will always go for the closest scrap, since we don't have a way to check visibility or if scrap is blocked |The rival does go for the closest scrap. However, sometimes when the rival doesn't have a visible or remembered target its travel status becomes Failed |After implementing that Explore is the default fallback status, the issue doesn't occure |
| Carrying cargo |I predict that the rival will work as intended even if it start as Delivering |It works as predicted, but with the same issu as in previous scenario |Read previous Completed behaviour |
| Hidden / remembered pickup |I predict that the rival will go for the second closest target since it's visible |The rival didn't go for the second closest target as predicted, but instead gets travel status Failed |Since the code only cared about available targets and the range to them it didn't work. After implementing that the rival should ignore blocked targets it works as intended. |
| Target taken |The rival will change target to the second closest scrap |The rival did change to the second closest target |No visible changes after updated code |
| Unreachable target |The rival won't do anything since there is no way to handled blocked targets |As predicted it doesn't do anything even if there's other reachable targets |After implementing the handling of blocked targets the rival ignores the unreachable target and goes for the other |
| No usable pickup |I predict that the rival will explore to try and find an availble target|The rival eplores without any visible issues |No visible changes after updating the code |

Supplied test result, with any added tests identified: No faile tests
Live walkthrough checked by / recording link if used:

## One correction and one independent check

The original weakness and why it happened:
- The rival will always try to go for the nearest scrap, even if it's not reachble. In the Infer method the code 
only cares about if the candidates is available and if it is in reach of the rival.

What I changed and why it addresses the cause:
- I added a check for the visibility of the candidate and if it's blocked or not. This makes the rival ignore 
targets that that it can't see or reach.

My counterexample or experiment: prediction, observed result, and one limitation:

## Collaboration and help

People I discussed or playtested with: 
- Jonas Jonasson, Alexander Formiga Johnsson

Code, sources or substantive tools/AI assistance I used, and how I verified them: 
- I only used the teachers code as assistance

If unfinished: what works, exact reproduction steps, and the help I need:
- All that should work seem to work
