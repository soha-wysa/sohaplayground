# Onboarding Implementation — Claude Code Prompts
# Paste one at a time. Complete and verify each before moving to the next.

---

## PROMPT 1 — Read phase

```
Read the following files in full before doing anything else. Do not write any code yet.

1. src/bot/handler.js
   — Find: getContextualGreeting(), handleMessage(), and any block where user.is_onboarded is checked.
   — Note: how new users are currently handled, what sendMessage/sendBlock signatures look like.

2. src/bot/index.js
   — Find: every app.action() registration.
   — Note: the pattern used (async ({body, ack, client}) => {}), and any existing action IDs that start with "flow_", "pattern_", "voice_", or "logout_".

3. src/utils/send.js (or wherever sendMessage, sendBlock, buildReplyBlocks live)
   — Note: exact function signatures and what parameters they accept.

4. The User mongoose schema (find the file that defines it)
   — Note: every field currently on the schema, especially: name, is_onboarded, reminder_prefs, and any voice or language fields.

5. src/bot/freeChatDispatcher.js
   — Note: how it is called, what it expects, whether it can send an opening message before user input.

6. docs/flows/onboarding-config.md
   — Read in full. This is the source of truth for all stage logic, strings, and rules.

When done, output:
- The current new-user handling code from handler.js (the exact block)
- The sendBlock signature
- Every field on the User schema
- The freeChatDispatcher entry point signature
- Any action IDs that conflict with: onboarding_start, logout_1800, logout_1900, logout_2000, logout_2100, logout_2200, pattern_deep_morning, pattern_slow_start, pattern_reactive, pattern_variable, voice_warm, voice_direct, voice_quirky, flow_plan_day, flow_overwhelm, flow_coach, flow_free

Do not write any code until asked.
```

---

## PROMPT 2 — Build onboarding.js

```
Create src/bot/onboarding.js. This is a standalone module — do not modify any existing files yet.

Source of truth for all stage logic, strings, and rules: docs/flows/onboarding-config.md. Read it if you haven't.

---

EXPORTS

module.exports = {
  handleOnboardingMessage,   // (slackUserId, text, client, channelId) → Promise<void>
  isInOnboarding,            // (user) → bool
  sendOnboardingEntry,       // (client, channelId) → Promise<void>
};

---

isInOnboarding(user)
Returns true if user.is_onboarded === false OR user.onboarding_stage is set and not 'done'.

---

sendOnboardingEntry(client, channelId)
Sends a single Slack block: no text, one button.
Button: label "Say hello", action_id "onboarding_start".

---

handleOnboardingMessage(slackUserId, text, client, channelId)
Reads user.onboarding_stage to route. Advances stage after each valid input.

Stage routing:

'entry' or undefined
  → matchGreeting(text) to get opening word
  → send Stage 1 intro (variable version) + log off time prompt + buttons
  → set onboarding_stage = 'name'

'name'
  → save first word of text as user.name
  → send Stage 3 prompt + log off buttons (no ack message)
  → set onboarding_stage = 'logout'

'logout'
  → parseLogoffTime(text)
  → if null: send "What time do you usually finish up?" stay in 'logout'
  → if valid: save to user.reminder_prefs.logout_time, send "Got it, {time}. I'll work backwards from there." + pattern buttons
  → set onboarding_stage = 'pattern'

'language'
  → save text as user.preferred_language (capitalised first letter)
  → generate summary via generateOnboardingMessage('summary', user)
  → send summary + capability buttons (labels translated to user's language)
  → set onboarding_stage = 'summary'

'capability_exchange'
  → check user.onboarding_goal to know which flow
  → plan_day: save text as seed task to DailyPlan, send Turn 2, set is_onboarded=true, stage='done', session mode = plan_warmup
  → coach: save text as context to DailyPlan, send Turn 2, set is_onboarded=true, stage='done', session mode = jocoach
  → overwhelm: user's text is already in the overwhelm flow — this stage should not fire for overwhelm (overwhelm sets done on button tap)
  → free: should not reach here (free sets done on button tap)
  → vague input fallbacks per config

Note: 'pattern', 'voice', 'summary', 'capability' stages are advanced by button
taps handled in index.js, not by handleOnboardingMessage. This function handles
free text turns only.

---

HELPERS TO IMPLEMENT

matchGreeting(text) → string
  yo → 'Yo!'
  hey / hey friday → 'Hey!'
  hi / hiya → 'Hi!'
  hello → 'Hello!'
  anything else → 'Hey!'

parseLogoffTime(text) → { time24: string, displayTime: string } | null
  - Default all inputs to PM
  - Range input ("6-7", "6 to 7", "6 or 7"): extract both numbers, take the later one
  - "6" → { time24: "18:00", displayTime: "6 PM" }
  - "ten" → { time24: "22:00", displayTime: "10 PM" }
  - "8:30" → { time24: "20:30", displayTime: "8:30 PM" }
  - "20:00" → { time24: "20:00", displayTime: "8 PM" }
  - Returns null if unparseable

generateOnboardingMessage(template, user) → Promise<string | { text, buttons }>
  Calls the existing Claude/OpenAI client (use whichever is used elsewhere in the codebase).

  System prompt for all calls:
  "You are Friday, a work friend assistant.
  Respond only in {user.preferred_language}.
  Tone: {voiceDescription}.
  No em-dashes. No exclamation marks except on a greeting opening word. Max 3 lines."

  Voice descriptions:
    warm   → "gentle, encouraging, takes things at the user's pace"
    direct → "honest, clear, skips the fluff"
    quirky → "light, uses humor and unexpected analogies"

  Templates:

  'summary'
    User message: "Write a 2-line summary.
    Line 1: '{name}, {displayTime}, {patternLabel}, {voice}, {language}.' — flat list, one sentence.
    Line 2: one insight about their work pattern. Not a confirmation — a read on them.
    Pattern: {pattern}. Pattern insight seed: {patternInsight}.
    Return only the 2 lines. Nothing else."

    patternInsight seeds (pass these as seeds, not as final text):
      deep_morning → "protect mornings, plan around them"
      slow_start   → "save hard tasks for peak hours"
      reactive     → "protect time rather than just filling it"
      variable     → "stay flexible, work with the day"

  'capability_prompt'
    User message: "Write one line: 'Got it. Want to pick something to start with, or just talk?'
    Return only that line, in {language}."

  'capability_buttons'
    User message: "Translate these button labels into {language}. Keep each under 4 words.
    Preserve the leading emoji. Return only a JSON array of 4 strings, in this order:
    ['☀️ Plan my day', '🌊 Clear some headspace', '🎯 Coach me', '💬 Just talk']"

  'stage9_turn1' (plan_day)
    User message: "Write 2 lines:
    Line 1: signal start (e.g. 'Let's go.')
    Line 2: ask for one thing on their plate today. Flat, not emotional.
    Return only the 2 lines."

  'stage9_turn1_coach'
    User message: "Write 2 lines:
    Line 1: signal start
    Line 2: ask for one thing that keeps not moving. Flat, not emotional.
    Return only the 2 lines."

  'stage9_turn2'
    User message: "Write 2 lines:
    Line 1: acknowledge the task was saved (e.g. 'Got it.')
    Line 2: the specific promise — tomorrow you'll know whether that moved. That's where we'll start.
    Return only the 2 lines."

  'stage9_turn2_coach'
    User message: same structure as turn2 but 'shifted' instead of 'moved'.

  'stage9_free'
    User message: "Write 1 line: open invitation to talk. Casual. Return only the line."

---

SLACK BLOCKS

Use sendBlock(client, channelId, blocks) from send.js for all block messages.
Use sendMessage(client, channelId, text) for plain text messages.

Entry button block:
{
  blocks: [{
    type: 'actions',
    elements: [{
      type: 'button',
      text: { type: 'plain_text', text: 'Say hello' },
      action_id: 'onboarding_start',
    }],
  }],
  text: '',
}

Log off time buttons: (after the "What time do you usually wrap up?" prompt)
action_ids: logout_1800, logout_1900, logout_2000, logout_2100, logout_2200
labels: '6 PM', '7 PM', '8 PM', '9 PM', 'Later'
values: '18:00', '19:00', '20:00', '21:00', '22:00'

Pattern buttons:
action_ids: pattern_deep_morning, pattern_slow_start, pattern_reactive, pattern_variable
labels: '🧠 Deep work in the morning', '🌅 Slow start, peak afternoon', '⚡ Reactive by nature', '🎲 Varies a lot'

Voice block (two blocks: section with descriptions, then actions):
Section text (mrkdwn):
  "How do you want me to talk to you?\n\n*Warm* — I'll be gentle, encouraging and take things at your pace\n*Direct* — I'll keep it honest, clear and skip the fluff\n*Quirky* — I'll keep things light, with humor and unexpected analogies"
Action buttons:
  action_ids: voice_warm, voice_direct, voice_quirky
  labels: 'Warm', 'Direct', 'Quirky'

Capability block:
  Text from generateOnboardingMessage('capability_prompt', user)
  Button labels from generateOnboardingMessage('capability_buttons', user) — parse the JSON array
  action_ids (hardcoded regardless of language): flow_plan_day, flow_overwhelm, flow_coach, flow_free

---

Do not call handleOnboardingMessage from index.js yet — that wiring comes in a later step.
Write the module, export the three functions, and confirm it compiles without errors.
```

---

## PROMPT 3 — Wire handler.js

```
Make two surgical changes to src/bot/handler.js. Do not rewrite the file.
Import from src/bot/onboarding.js at the top:
  const { isInOnboarding, handleOnboardingMessage, sendOnboardingEntry } = require('./onboarding');

CHANGE 1 — Add onboarding guard in handleMessage
Find the section in handleMessage where incoming messages are routed (where session mode
or dispatcher is checked). Add this block BEFORE any existing routing:

  if (isInOnboarding(user)) {
    await handleOnboardingMessage(slackUserId, text, client, channelId);
    return;
  }

Also handle the case where a new user types before tapping "Say hello":
If !user.is_onboarded AND (!user.onboarding_stage || user.onboarding_stage === 'entry'),
call handleOnboardingMessage — their typed text is treated as a Stage 0 free text entry.

CHANGE 2 — Replace the new-user branch in getContextualGreeting (or wherever is_onboarded is false triggers a first-time message)
Find the block that sends a welcome/intro message to new users.
Replace it with:
  await sendOnboardingEntry(client, channelId);
  return;

This block must NOT set user.is_onboarded = true. That now happens at the end of Stage 9.

Show the before and after for both changes. Do not touch anything else in the file.
```

---

## PROMPT 4 — Wire index.js

```
Register the following action handlers in src/bot/index.js.
Import at the top: const { handleOnboardingMessage } = require('./bot/onboarding');
Use the same handler pattern already in the file.

All handlers follow this structure:
  app.action('action_id', async ({ body, ack, client }) => {
    await ack();
    const slackUserId = body.user.id;
    const channelId = body.channel?.id || body.user.id;
    // set field on user, advance stage, send next message
  });

Register these action IDs:

onboarding_start
  → set onboarding_stage = 'name'
  → send Stage 1 intro (fixed version, uses user.name from Slack profile)
    + "What do I call you?" as the last line
  → (intro string is hardcoded English — language not known yet)

logout_1800, logout_1900, logout_2000, logout_2100, logout_2200
  → value is the action_id suffix converted to HH:MM (e.g. logout_2000 → "20:00")
  → save to user.reminder_prefs.logout_time
  → format for display (e.g. "8 PM")
  → send "Got it, {time}. I'll work backwards from there." + pattern buttons
  → set onboarding_stage = 'pattern'

pattern_deep_morning, pattern_slow_start, pattern_reactive, pattern_variable
  → save value to user.work_pattern (strip "pattern_" prefix)
  → send voice block (two-block structure from onboarding.js)
  → set onboarding_stage = 'voice'

voice_warm, voice_direct, voice_quirky
  → save value to user.voice_preference (strip "voice_" prefix)
  → send "And what language do you think in?"
  → set onboarding_stage = 'language'

flow_plan_day
  → save 'plan_day' to user.onboarding_goal
  → generate Stage 9 Turn 1 via generateOnboardingMessage('stage9_turn1', user)
  → send it
  → set onboarding_stage = 'capability_exchange'

flow_overwhelm
  → save 'overwhelm' to user.onboarding_goal
  → set is_onboarded = true, onboarding_stage = 'done'
  → generate Turn 1 via generateOnboardingMessage with overwhelm prompt
    ("Let's start there. What's piling up right now?" — in user's language)
  → send it
  → set session mode to overwhelm

flow_coach
  → save 'coach' to user.onboarding_goal
  → generate Stage 9 Turn 1 via generateOnboardingMessage('stage9_turn1_coach', user)
  → send it
  → set onboarding_stage = 'capability_exchange'

flow_free
  → save 'free' to user.onboarding_goal
  → set is_onboarded = true, onboarding_stage = 'done'
  → generate opening via generateOnboardingMessage('stage9_free', user)
  → send it
  → clear session mode, route to freeChatDispatcher

Verify none of these action_ids already exist in the file before adding.
Show the full list of new app.action() registrations added. Do not modify existing handlers.
```

---

## PROMPT 5 — Schema + devreset

```
Two changes. Both are small.

CHANGE 1 — User schema
Find the Mongoose User schema definition.
Add these fields if they do not already exist (check before adding each one):

  onboarding_stage:   { type: String, default: 'entry' },
  work_pattern:       { type: String },
  voice_preference:   { type: String, default: 'warm' },
  preferred_language: { type: String },
  onboarding_goal:    { type: String },

For reminder_prefs.logout_time: check if reminder_prefs already has a logout_time field.
If not, add it: logout_time: { type: String }
Do not touch morning_time, friday_time, or any other existing reminder_prefs fields.

CHANGE 2 — /devreset
Find the /devreset command handler in src/bot/index.js (search for 'devreset').
Add these fields to the reset operation (the object passed to the User update call):

  onboarding_stage:   'entry',
  work_pattern:       undefined,
  voice_preference:   'warm',
  preferred_language: undefined,
  onboarding_goal:    undefined,
  is_onboarded:       false,
  'reminder_prefs.logout_time': undefined,

Show the before and after of the devreset reset object only.

---

After both changes, run the test checklist:

1. /devreset → DM the bot → "Say hello" button appears, no text above it
2. Tap "Say hello" → intro fires with Slack first name, ends with "What do I call you?"
3. Type a nickname → log off time prompt + buttons appear
4. Type "ten" → saves as 22:00, "Got it, 10 PM. I'll work backwards from there."
5. Type "6 to 8" → saves as 20:00 (later of the range), "Got it, 8 PM."
6. Select a pattern → voice block fires with descriptions above buttons
7. Select a voice → "And what language do you think in?"
8. Type "Marathi" → summary and capability buttons appear in Marathi
9. Tap a capability button → Stage 9 Turn 1 fires in Marathi
10. Type a task → Turn 2 fires, seed saved, is_onboarded = true in DB
11. /devreset → re-entry → returning user sees mode menu, not "Say hello" button
12. Check MongoDB: confirm all fields saved correctly after step 10
```

---

# Notes for pasting into Claude Code

- Paste Prompt 1 first. Wait for Claude to output the read summary before continuing.
- Only move to Prompt 2 after Prompt 1 is done — Prompt 2 references patterns Claude discovered in Prompt 1.
- Prompts 3 and 4 can be run in either order — they touch different files.
- Prompt 5 is always last.
- If Claude makes an error in any step, fix it before moving to the next prompt.
