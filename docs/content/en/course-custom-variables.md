# State Variables

A variable tracks something that **changes during a particular conversation**, such as the lift’s status, the number of clues, or a character’s level of trust. The card defines the starting value, and you can inspect what happened to it after a turn. Variables are useful when the same value matters several times and could be lost among the messages.

Use a [lorebook](#/course-lorebooks) for a standing fact about the setting, and [Soul Memory](#/course-soul-memory) to review retained events or relationships. Here we will define one piece of scene state and test when it changes.

## 1. Make a variable for the damaged lift

Open Mara in **Character Editor → State Variables** and choose **Variable**. Mara and Ivo want to open the lift, but it needs an inspection first.

| Field | What to use in this example |
| --- | --- |
| **Name** | `lift_status`. Choose a short Latin-letter name you can recognize later. |
| **Type** | **Choice (enum)**, with `closed, inspected, open` as its options. |
| **Starting value** | `closed`. Choose the value that fits the opening; put that initial option first when defining the list. |
| **Belongs to** | **Shared**. The lift is part of the scene and matters to both participants. |
| **Category and icon** | Optional ways to find the value in the chat panel. Try category `scene`. |

Add an **English prompt template**, using `{value}` where the current value should appear:

> Cargo lift status: {value}. Change closed to inspected only after a completed inspection. Change inspected to open only after someone opens the lift. Plans and questions do not change the status.

Save the card. Leave the value visible in the panel and prompt for the first test. An empty template does not tell the model the value through this instruction. The `{value}` placeholder makes it available inside the line you write.

## 2. Test two turns in a new chat

Open a fresh conversation so it starts with the value you configured. Find the state panel. The screenshot shows how values can appear next to the conversation.

<figure class="doc-shot"><a href="assets/chat_page_custom_variables.jpg" aria-label="Open full-size screenshot — Story state alongside the chat"><img src="assets/chat_page_custom_variables.jpg" loading="lazy" decoding="async" alt="Story state alongside the chat"></a><figcaption>Story state alongside the chat</figcaption></figure>

1. Write, “Let’s inspect the lift before opening it.” This is a plan, so the expected value is still `closed`.
2. In the next turn, establish the completed action: “Mara and Ivo finish the inspection. The lift is still closed.” The expected state is `inspected`.
3. Compare the panel and the change notice. The notice shows what was recorded even if the model describes it differently in prose.

<figure class="doc-shot"><a href="assets/chat_page_custom_variables_changed.png" aria-label="Open full-size screenshot — Example state change notifications"><img src="assets/chat_page_custom_variables_changed.png" loading="lazy" decoding="async" alt="Example state change notifications"></a><figcaption>Example state change notifications</figcaption></figure>

If a plan triggers the change too soon, make the completion condition more specific. Test both lines again in a fresh conversation. Updates depend on how the model interprets the scene, so compare both the panel and the reply.

## 3. Pick the right type

| Type | When to use it |
| --- | --- |
| **Note (memo)** | Short changing text such as Mara’s mood or the status of communications. The character limit controls how much of the value reaches the model. |
| **Integer (int)** | Whole-number values such as health, credits, or spare parts. You can set minimum and maximum bounds. |
| **Scale (float)** | Values that change in fractional steps, such as anxiety on a 0–10 scale. |
| **Counter** | Repeated events such as inspections, clues found, or days traveled. Specify which action counts. |
| **Choice (enum)** | One value from a fixed list, as with the lift. Separate the available options with commas. |
| **Collection (list)** | Several items, such as clues or inventory. Check the contents after adding or removing an item. |
| **Flag (bool)** | A yes/no state, such as lights on or permission granted. |
| **Date** | A date in `YYYY-MM-DD` format, such as the day the inspectors arrive. |

## 4. Set ownership and visibility separately

Choose **Character** for Mara’s state, **Player** for Ivo’s, and **Shared** for the lift or other scene facts. If the model mixes up who is injured or holding an item, check the owner before rewriting the template.

**Hide from panel** removes the value from the chat display. **Hide from prompt** removes it from the model context through this control. Hiding a variable does not delete it or remove a fact already stated in the conversation. To reuse a tested group of variables in other cards, use **Save set**.

If you cannot see a variable, check that the card was saved, that you opened the intended chat, and that the panel setting does not hide it. If you see the value but the model does not use it, check the template and its `{value}`, the prompt visibility setting, and conflicting instructions in the card. Start with one variable and add others after a successful test.
