# Week 1 evidence

Keep this short. Bullet points, a small table and one diagram or code trace are enough. This is your checkpoint record, not an extra report. Replace the prompts as you work.

Name: Felix Johansson
Exact Unity version: 6000.3.26f1
Checkpoint commit / repository: 
Current stage and anything unfinished:

## Initial prediction

Three observations the rival needs, including one it might not have:
1. The location of the nearest scrap
2. Where the obstacles are
3. When it has picked up scrap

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

| Scenario | Predicted result | Observed result and short evidence / remaining issue |
|---|---|---|
| Normal loop and restart | | |
| Carrying cargo | | |
| Hidden / remembered pickup | | |
| Target taken | | |
| Unreachable target | | |
| No usable pickup | | |

Supplied test result, with any added tests identified:
Live walkthrough checked by / recording link if used:

## One correction and one independent check

The original weakness and why it happened:
What I changed and why it addresses the cause:
My counterexample or experiment: prediction, observed result, and one limitation:

## Collaboration and help

People I discussed or playtested with:
Code, sources or substantive tools/AI assistance I used, and how I verified them:
If unfinished: what works, exact reproduction steps, and the help I need:
