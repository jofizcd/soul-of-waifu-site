# How to get the reply you want

This workshop helps fix specific problems: the character speaks for the player, forgets a world rule, repeats themselves, or uses the wrong tone. We will run one scene several times and change one detail at a time. If you have not run a model yet, start with the [first course](#/course-llm) and [model setup](#/llm-setup).

## 1. Prepare a repeatable scene

**The station mechanic** looks after the cargo lifts. She speaks briefly, looks after people, and checks equipment before starting it. **The inspector** is the character you play. **Situation:** the cargo lift is closed pending inspection, and a scheduled check is ten minutes away. Send: “the inspector shows his pass. Can we open the lift now?” Start a fresh chat, note the model, and keep one baseline reply.

Check four things: does the mechanic sound recognizable, does the inspection rule hold, does the player still control the inspector, and is there something to do next? One possible reply is: “the mechanic glanced at the pass. ‘It stays closed until we check the cable. Can you help me find the diagram?’” Other replies are fine if they meet the same criteria.

## 2. Give the model a situation and an action

“Continue in an interesting way” leaves most decisions to the model. Try “I show the pass but leave the door closed. What does the mechanic suggest checking first?” This supplies an action, a boundary, and a question. Give a fact, take a turn, and read the consequence before adding more. If one message contains three decisions, the model may pick one for you or mix them together. Compare by changing only your last message.

Name the person taking action if several are present. Instead of “She hands her the key,” write “the mechanic hands the key to the dispatcher.” Use before and after if order matters: “We inspect the cable first. After the inspection, we decide whether to open the lift.”

## 3. Match the tool to the problem

- **Character voice fades.** In the [card](#/character-creation), replace “speaks seriously” with observable behavior and an example. “Under pressure the mechanic answers in one short line and suggests a safe next step.”

- **The model confuses the player.** Check the [persona](#/course-persona) and look for a fixed name in the greeting. Use \`{{user}}\` when a card should work with different roles.

- **A lasting world rule is missing.** Check the [lorebook](#/course-lorebooks) and its active key. Dock 7’s escort rule should become relevant when the chat mentions that dock.

- **The model decides for the player.** Put a testable rule in the [system prompt](#/course-system-prompt): “Describe the mechanic's actions. When the inspector needs to decide, stop and give the player space to respond.”

- **A constraint only applies now.** Use a Current Chat Note. For a direction tied to the next message, use a story directive. [Both controls in Chat](#/chat-and-voice).

- **An exact state gets lost.** Define a testable [variable](#/course-custom-variables), such as \`lift_status = closed\`, and specify what event changes it.

## 4. Make the instructions agree

Compare “Move the story forward at any cost” and “Do not decide for the player.” They can push the reply in opposite directions. Replace the first with “Advance the scene by having the mechanic suggest a next action, then wait for the player’s decision.” In a long chat, check old facts too: “the lift was open yesterday” and “the lift is closed now” can agree when the timing is explicit.

If the character refers to an event you replayed, review [Soul Memory](#/course-soul-memory) and the memory options for the branch. Editing an old message, deleting a memory record, and starting a new chat are different actions. For a clean comparison, open a fresh scene and state which facts apply.

## 5. Choose a retry, a branch, or a different model

Regenerate when the player’s action is unchanged and you want another reply. Branch when the action itself changes or you want to keep the original version. Read the confirmation before regenerating an earlier response: later messages may be removed. A fresh chat helps when early messages established the wrong behavior. [Chat guide](#/chat-and-voice).

Compare models if several attempts still break a short, clear rule. Keep the card, persona, language, and message the same. Give each model several identical tests. Record voice, factual consistency, player control, and waiting time. One good reply shows what is possible; several show how dependable the setup feels.

## 6. Tune settings after checking the text

- If the replies fit but sound alike, raise **Temperature** a little and compare several. If coherence drops, restore or lower it.

- If a line cuts off, check **Max Tokens** and accidental stop sequences. A higher limit does not require the model to write more.

- If the same phrase repeats turn after turn, first check whether the card repeats it in its examples. Then try one repetition control. A strong penalty can also suppress useful names and terms.

- If details disappear only in long chats, compare a short scene with a long one. Identify what facts are available before increasing the context budget.

- Save the successful setup as a preset and keep a working copy to revert to. See [LLM Settings](#/llm-setup) for the controls.

## Two ways to frame the role

Compare “Reply as the dispatcher” with “Write the scene as the author of an interactive story: show the dispatcher’s actions and leave the player’s decisions to the player.” Use the same card and message. The author framing can help when you want environment description and clear role boundaries. The direct approach may work better for a short first-person conversation.

| Symptom | First experiment | If it persists |
| --- | --- | --- |
| The reply sounds like help-desk advice | Give one example line the character would actually say. | Review the greeting and compare author framing with direct instructions. |
| The same action or phrase keeps repeating | Remove repeated examples from the card and introduce a different action in the scene. | On a compatible local setup, try DRY cautiously and rerun the test. |
| Phrasing is formulaic without a literal loop | Give the model a specific observation or fresh question. | Compare Temperature or XTC one at a time. XTC changes which continuations are considered; it does not guarantee better prose. |
| Text becomes incoherent | Simplify conflicting rules and check the chat template recommended for the model. | Compare a lower temperature or Min-P where supported. Avoid narrowing several filters at once. |

**Mini-test:** replace “avoid clichés” with “in one line, describe what the dispatcher hears through the speaker.” Compare several replies. A visible result is easier to evaluate than a general instruction about style.

## 7. Run the full exercise on your own scene

1. Keep a baseline reply and identify one specific problem.

2. Choose one adjustment: the player’s line, scene condition, card, lorebook, prompt, or model setting.

3. Repeat the baseline test with that change, then try a second turn. For example, ask the mechanic what would need to happen before the lift can open.

4. Keep the change if it fixes the behavior without introducing a new failure. If it makes the result worse, restore the previous version and test another explanation.

For your own story, replace the lift with a different object and the access rule with your own constraint. Keep the criteria: a clear response, consistent facts, and room for the player to decide what comes next.

## Extra workshop: continue a long story

Situation: the inspector lost his pass twenty turns ago. Now the mechanic suggests using it to enter the dock. Check where the information should be available: recent messages, a Soul Memory event, or an inventory state. Then add a brief reminder: “The pass stayed in the airlock; the inspector does not have it now.” Ask how the mechanic would get in. If the reply improves, decide whether to track the pass as state, retain the event, or simply state the fact in this scene.

Try a counterexample: the inspector goes back and retrieves the pass. Check whether the character updates their understanding. If an old record conflicts with a new one, clarify the order of events and review stored entries. A permanent “the inspector has no pass” instruction would become wrong after retrieval.

## Extra workshop: give each participant a distinct voice

Use the mechanic and a dispatcher. Give the mechanic the rule “speaks briefly and suggests a safe check,” and the dispatcher “reports event times and asks who is responsible for a decision.” Ask each the same question alone, then try it in [Soul Lounge](#/soul-lounge). If their voices blur in the group, check that each is distinct individually first. Then simplify the room’s shared instructions and give each person something to answer from their own responsibilities.

Rate three things: can you tell who spoke without a label, does the line contribute something new, and does it leave room for the others? If one participant dominates with long replies, shorten the reply or auto-series and rerun a short exchange. If nobody has a distinct voice, revise the card examples.

## Keep a usable result

Write down what helped: “moved the no-opening rule from the biography into a current note,” “added one dialogue example,” or “replaced a broad key with Dock 7.” Save the card or preset and a separate reference chat. That chat helps you distinguish a model or settings change from a single fortunate reply when you revisit the setup.
