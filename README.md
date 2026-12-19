<p>
<img src="https://github.com/mong00se007/avatar_card/blob/main/images/1.png" width="330">
<img src="https://github.com/mong00se007/avatar_card/blob/main/images/2.png" width="330">
</p>
<p>
<img src="https://github.com/mong00se007/avatar_card/blob/main/images/3.png" width="330">
<img src="https://github.com/mong00se007/avatar_card/blob/main/images/4.png" width="330">   
</p>


# Robo Avatar Card

An animated RoboEyes-style voice-satellite avatar for Home Assistant dashboards.
Ported from `avatar016.html`, extended with camera face-on-detection, frame
style variants, a lip-synced mouth engine, word-triggered eye expressions,
weather-entity eyes, seasonal frame themes, a house easter egg, auto-sleep,
an automation event bridge and arrival greetings.

This avatar has been vibe coded completely locally, with Qwen4-35B-A3B on a strix halo

**Requires Home Assistant 2026.12+** (for the native `ha-camera-player` feed;
older versions automatically fall back to snapshot polling).

## Install

### Via the Marketplace (recommended)

Home Assistant 2026.11+ ships the **Marketplace** built in — the former HACS,
with the same catalog and repositories. It lives under **Settings →
Marketplace** (admins).

1. If this card isn't in the default catalog yet, add it as a custom
   repository: **Marketplace → ⋮ → Custom repositories → Add** (*Add from
   link*), paste this repository's URL and choose category **Dashboard**.
   - Once it's listed in the default catalog you can simply search for
     "Robo Avatar Card" instead — no custom repository needed.
2. Press **Download** on **Robo Avatar Card**.
3. Add it as a dashboard resource — **Edit Dashboard → ⋮ → Resources → Add
   Resource** (Marketplace may offer to do this for you; if so, accept):
   - URL: `/local/community/robo-avatar-card/robo-avatar-card.js`
   - Type: **JavaScript Module**
   - The `robo-avatar-card` folder is your GitHub repository name — adjust the
     URL if you named it differently. (Older HACS installs used
     `/hacsfiles/...`; both paths keep working.)
4. Reload the browser, then **Edit Dashboard → Add Card** and pick
   "Robo Avatar Card" — the visual editor needs no YAML.

> Adding a *custom* repository needs a connected GitHub account (public repos
> only); installing catalog content does not.

### Manual (no Marketplace)

1. Copy `robo-avatar-card.js` to your HA config folder:
   `/config/www/robo-avatar-card.js`
2. In HA: **Settings → Dashboards → (your dashboard) → ⋮ → Edit Dashboard →
   ⋮ → Resources → Add Resource**
   - URL: `/local/robo-avatar-card.js`
   - Type: **JavaScript Module**
3. Reload the browser, then **Edit Dashboard → Add Card → Manual** and pick
   "Robo Avatar Card" — or use the visual editor (no YAML needed).

## Visual editor options

| Option | What it does |
|---|---|
| Voice satellite | Your Voice PE / Assist satellite entity |
| Frame style | `gunmetal` (default), `brass`, `midnight`, `arctic` |
| Detection hold | Seconds the camera feed stays after a detection clears |
| Word-triggered eyes | Eyes transform when trigger words are spoken (e.g. "sunny" → sun). Uses the pipeline debug API (admin only); without it the avatar keeps its normal eyes |
| Eye expression hold | Seconds an eye expression stays |
| Weather entity | Optional. While idle, the avatar occasionally wears eyes matching the weather (sunny → sun, rainy → rain, snowy → snow, cloudy → cloud, thunderstorm → storm) and reacts shortly after it changes |
| Weather eyes every | Seconds between the periodic weather-eyes peeks (default 60) |
| Season | `off` (default), `auto`, or spring / summer / autumn / winter — tints the frame (winter = Santa red-top / white-bottom) and unlocks seasonal trigger-word eyes |
| Season sensor | Optional. For `auto`: e.g. `sensor.season` from HA's Season integration (hemisphere-correct). Without it, auto falls back to the calendar |
| Southern hemisphere | Flips the calendar fallback for `auto` when no season sensor is set (Dec–Feb becomes summer, etc.) |
| Scold message | Spoken (with lip-sync) on the 4-quick-clicks scold — defaults to the built-in line |
| Pet message | Optional: spoken on a single click, but only while idle — never over an assistant response (blank = the silent happy poke) |
| Auto-sleep after (min) | `0` (default) = off. After this many idle minutes the avatar dozes off (droopy lids, slow breathing) — wakes on any satellite activity, a click, or an event/greeting line. Never mid-sentence, never in demo mode |
| Arrival greeting — watch this entity | Optional `person` / `device_tracker`. When it turns **home** while the avatar is idle, the avatar wakes and greets with lip-sync + a particle burst. The first load never greets, busy = skipped, and brief home flaps within 2 minutes are ignored |
| Arrival greeting — greeting line | What it says (default `Welcome home!`) |
| House easter egg | Every few minutes while idle, the eyes briefly turn into a little house — a nod to Home Assistant (default on) |
| Custom trigger words | Add your own words **or phrases** → eye expressions. Single words also match their inflections (`brew` → brewed / brewing / brews, but never *category* for *cat*); phrases match word-for-word (`young eagles` → plane) |
| Demo mode | Cycles all states + showcase phrases with lip-sync — no satellite needed |
| Cameras | Add as many as you like: camera + optional person/vehicle/animal detection sensors. A new row only joins the config once you pick its camera — the picker stays put while you choose |

The card picker shows a **live animated preview** of the avatar (no static
image needed).

## YAML equivalent

```yaml
type: custom:robo-avatar-card
satellite: assist_satellite.home_assistant_voice_093fec_assist_satellite
style: gunmetal            # gunmetal | brass | midnight | arctic
detection_hold: 6          # seconds after detection clears
word_eyes: true
word_eye_hold: 5
demo: false
weather: weather.met       # optional weather entity for ambient eyes
weather_every: 60          # seconds between weather-eyes peeks
season: off                # off | auto | spring | summer | autumn | winter
season_entity: sensor.season   # optional, used by auto (HA Season integration)
season_south: false        # flip the calendar fallback for the southern hemisphere
house_eyes: true           # house easter egg while idle
scold_text: ""             # optional: custom 4-click scold line (built-in default)
poke_text: ""              # optional: spoken on a single click while idle
sleep_after: 0             # minutes of idle before auto-sleep (0 = off)
greet_entity: person.home  # optional: person/device_tracker to greet on arrival
greet_text: "Welcome home!" # the arrival line
word_eye_custom:           # optional extra words and phrases
  brew: sun                # single words also match inflections (brewed, brewing, brews)
  young eagles: plane      # phrases match word-for-word (any registry style name)
cameras:
  - camera: camera.front_door_fluent
    person: binary_sensor.front_door_person
    vehicle: binary_sensor.front_door_vehicle
    animal: binary_sensor.front_door_animal
  - camera: camera.driveway
    person: binary_sensor.driveway_person
```

## Automation examples

Two custom events let automations talk to the face. Both wake the avatar
from auto-sleep; `robo_avatar_say` is idle-only (never over an assistant
response or another card line), and unknown glyph names are ignored.

```yaml
automation:
  # Speak a line with full lip-sync
  - alias: "Announce the oven"
    trigger:
      - platform: state
        entity_id: sensor.oven
        to: "preheated"
    action:
      - event: robo_avatar_say
        event_data:
          message: "The oven is preheated."

  # Flash an eye glyph, then optionally speak
  - alias: "Doorbell"
    trigger:
      - platform: state
        entity_id: binary_sensor.doorbell_button
        to: "on"
    action:
      - event: robo_avatar_react
        event_data:
          glyph: envelope      # any drawable glyph (see below)
          ms: 4000             # hold time, clamped 500–30000 (default 3000)
          message: "Someone is at the door."   # optional; idle only
```

Every glyph the card can draw works with `robo_avatar_react`: sun, rain,
storm, snow, cloud, timer, music, heart, star, question, alert, sleepy,
party, lock, thermometer, battery, package, envelope, moon, car, bike,
water, eggs, holiday, plane, cake, trophy — plus `house`, and the seasonal
santa / gift / tree / pumpkin / flower / popsicle (react flashes them
year-round; only the spoken-word triggers are season-gated).

## Features

- **Real-time satellite state** over the HA session — no API key, no polling.
  Pet it (click), annoy it (4 quick clicks → it scolds via
  `assist_satellite.announce`, lip-synced to the real text — and the scold
  line is customizable). With a **pet message** configured, a single click
  while idle makes it speak that line too (cooldown-guarded, never over an
  assistant response).
- **Camera face**: when a configured detection sensor turns on, the eyes fade
  out and the live camera feed fades into the CRT screen with a label like
  `PERSON · FRONT DOOR`. Uses the native 2026.12 `ha-camera-player`
  (WebRTC/HLS/MJPEG auto-selection — the same player as your camera cards).
  Most-recent trigger wins; feed fades back after the hold time.
- **Lip-sync**: the real assistant response text is pulled from the
  `assist_pipeline` debug API (admin users) — the authoritative final text
  from the conversation result (`response.speech.plain.speech`), plus
  `chat_log_delta` chunks for LLM agents that stream — and driven through a
  grapheme→viseme mouth engine, anchored to the TTS start time. Streaming
  responses extend the timeline as more text arrives; polling starts dense
  (first text usually within ~0.3–1 s of TTS start). The mouth closes when
  the **voice** ends, not when a text estimate does: the real `tts-end`
  timestamp from the debug events stretches (or compresses) the timeline to
  the actual speech duration, and when no `tts-end` exists the timeline
  falls back to playing ~12% longer than the raw estimate with a short
  grace tail. A started timeline always **finishes the sentence** — even
  across `responding → idle → responding` state flaps (only a real
  interruption — listening / processing / sleep — cuts it), and after a
  `tts-end`-aligned timeline the mouth closes cleanly with no extra motion
  during the silence. Non-admin users (or any fetch failure) gracefully fall
  back to expressive random mouth motion.
- **No post-conversation loop**: each pipeline run is animated at most once
  (stale runs can never replay), satellite state blips are debounced, and a
  watchdog closes the mouth if "responding" drags on with no fresh activity
  (it waits out the speech timeline plus a short tail, so it never settles
  mid-response).
- **Word eyes**: saying "sunny", "rain", "o'clock", "music", "careful"… makes
  the eyes become a sun, raindrops, a timer, music notes, a flashing alert —
  transformed at the exact spoken word. Pending expressions survive state
  flaps and re-time themselves when the timeline is aligned to the real
  voice. Triggers match whole word families,
  so *sunny / sunshine / sunset / sun's* all become sun eyes (*raining*,
  *reminder*, *stormy*, … likewise). 33 built-in styles (27 evergreen + 6
  seasonal, see below) plus `word_eye_custom` mappings — single words safely
  match their inflections (*brew* → *brewed / brewing / brews*, but never
  *category* for *cat*) and multi-word phrases match word-for-word (*young
  eagles* → plane). All editable in the visual editor.
  Priority: camera feed > alert > angry > word eyes > weather/house > sleep >
  normal.
- **v1.3.0 icon redesign**: every glyph is now drawn in the eyes' own visual
  language — the same footprint as the eye box, solid rounded-square cores
  (the sun is literally a mini eye with dashes orbiting it), thick
  round-capped strokes for line details — no font characters anywhere, so
  icons look identical across platforms.
- **Seasons**: pick a season (or `auto`) and the frame is tinted to match —
  winter is the Santa look (red top, white bottom), plus soft spring, summer
  and autumn palettes. The eye colour always stays the frame style's, so
  listening/processing colours and your chosen style survive. `auto` reads
  HA's **Season** integration (`sensor.season` — hemisphere-correct by
  location); without a sensor it falls back to the calendar, with a
  Southern-hemisphere toggle. The active season also unlocks seasonal trigger
  words: *christmas / presents / reindeer* → santa hat, gift, tree eyes in
  winter; *halloween / pumpkin* → pumpkin in autumn; *easter / flowers* →
  flower in spring; *beach / summer* → popsicle in summer.
- **Weather eyes**: point the card at a `weather.*` entity and the avatar
  occasionally wears eyes matching the forecast while idle — and reacts
  shortly after the weather changes. Word eyes and camera feeds still
  override it.
- **House easter egg**: every few minutes while idle, the eyes morph into a
  plain Home-Assistant-style house — a broad-walled square body with a roof,
  no soffit — drawn as one bold silhouette in the frame's eye colour
  (matching every frame style), with a short eyes-opening-into-the-logo
  animation. Toggle with `house_eyes: false`.
- **Auto-sleep**: after N idle minutes (`sleep_after`, default off) the
  avatar dozes off — droopy lids and slow breathing — and wakes on any
  satellite activity, a click, or an event/greeting line. It never falls
  asleep mid-sentence and never in demo mode.
- **Automation event bridge**: `robo_avatar_say` speaks a line with full
  lip-sync (idle only — never over an assistant response), and
  `robo_avatar_react` flashes any eye glyph (optionally with a line
  afterwards) — see the automation examples above.
- **Arrival greeting**: point `greet_entity` at a person or device tracker
  and the avatar wakes and says `greet_text` (default "Welcome home!") the
  moment it turns home while idle — with lip-sync and a particle burst. The
  first observation never greets (loading the card while you're already home
  stays silent), a busy avatar skips, and a 2-minute guard absorbs GPS
  flapping.
- **Survives dashboard edits**: the card pauses instead of destroying itself
  when HA moves it in the DOM (entering edit mode), so it never vanishes
  until a page refresh — an in-flight sentence even survives the move.
- **Mouth engine**: 19 visemes, jaw spring with overshoot, co-articulation,
  stressed syllables, breath pauses, sentence decrescendo, phosphor flicker,
  and state mouths (sleepy breathing, pensive processing, angry frown). The
  mouth appears **only while talking** — the idle laugh/chuckling moods are
  eye-only animations.

## Notes

- The debug lip-sync API is admin-only; that's fine for a home setup.
- Battery-powered Reolink cameras: live viewing keeps them awake (official
  docs warning) — detection-triggered viewing is short-lived, so it's fine.
- The old `avatar016.html` contains a hardcoded long-lived access token —
  rotate it (Profile → Security → Long-lived access tokens). The card does
  not need one.

## Changelog

### v1.4.0

- **Auto-sleep** (`sleep_after`, default `0` = off): after N idle minutes the
  avatar dozes off — droopy lids and slow breathing on the sleep face. It
  wakes on any satellite state activity, a click, or an event/greeting line,
  and never falls asleep mid-sentence (a busy idle just retries a minute
  later) or in demo mode.
- **Automation event bridge**: two custom events let automations talk to the
  face — `robo_avatar_say {message}` speaks with full lip-sync (idle only,
  never over an assistant response or another card line), and
  `robo_avatar_react {glyph, ms?, message?}` flashes any drawable eye glyph
  for `ms` (default 3000, clamped 500–30000) with an optional line
  afterwards. Both wake the avatar from auto-sleep; unknown glyph names are
  ignored. Automation examples in the README.
- **Arrival greeting** (`greet_entity` + `greet_text`): watch a person or
  device tracker — when it turns home while the avatar is idle, the avatar
  wakes and says the line (default "Welcome home!") with lip-sync and a
  particle burst. The first observation never greets, busy avatars skip, and
  a 2-minute guard absorbs GPS flapping.
- **Custom words grew up**: `word_eye_custom` takes multi-word phrases
  (*young eagles* → plane, matched word-for-word across punctuation) and
  single words safely match their inflections (*brew* → brewed / brewing /
  brews — but *cat* never fires on *category* or *catch*). Phrase rows get
  normalized keys (trimmed, lowercased, single-spaced) in the editor.
- **14 new glyphs** (33 word-eye styles total): lock, thermometer, battery,
  package, envelope, moon, car, bike, water, eggs, holiday, plane, cake and
  trophy (gymnastics included) — each with a false-friend-checked word
  family (carpet ≠ car, tripod ≠ trip, eggplant ≠ egg, window ≠ win …).
  *birthday* moved to the cake glyph, and the party stem now inflects
  (*celebrated / celebrating*).
- **Fixed: pipeline polling could degrade into a busy-loop.** Once the poll
  delay list ran out, the back-off reschedule subtracted the elapsed chain
  time twice and collapsed to a 0 ms timer — hammering the debug API instead
  of the documented 1.5 s back-off (mostly harmless in a fast browser,
  wasteful on slow hardware).
- **Fixed: the mouth spring could diverge on slow frames.** The jaw spring
  is numerically unstable when a frame takes longer than ~30 ms (sustained
  low-fps rendering), which pinned the mouth bars on. It now integrates in
  ≤32 ms sub-steps — bit-identical at 60 fps.
- **Fixed: the editor re-rendered on every config push.** The custom-words
  row created its config key during render, so the live config never
  compared equal to the next push and the identity-dedupe never matched —
  every round-trip rebuilt the form (a wedge risk while a picker dialog was
  open).

### v1.3.3

- **Fixed: the scold (and pet message) mouth stopped a few words early.**
  The announce round-trip is not the voice end — `assist_satellite/announce`
  returns at dispatch/acceptance while the satellite is still synthesizing
  and playing — so the mouth was either left at the raw viseme pace (which
  runs faster than speech) or fitted to a moment that arrives mid-sentence.
  Card-spoken lines now start at a text-based pace floor (`CARD_LINE_SCALE`,
  1.4×) and the measured duration can only *extend* the timeline, never
  shrink it. The angry face also waits for the mouth to finish before it
  calms down.

### v1.3.2

- **Fixed: the mouth closed a fraction before the voice ended.** When the
  timeline is aligned to the real `tts-end`, the trailing pad used to
  *shrink* the timeline by 150 ms — and `tts-end` is the moment HA finishes
  the TTS stream, not the last syllable leaving the satellite's speaker, so
  the close was double-early. The pad is now a **+150 ms tail**: the mouth
  holds until just after the stream ends. (With v1.3.1's precise start this
  was finally visible; if it ever lingers, the constant is one number.)

### v1.3.1

- **Faster lip-sync start.** The mouth used to begin a few hundred ms after
  the voice: the responding-state debounce (150 ms), a poll schedule whose
  relative offsets compounded with WebSocket round-trips, and a 400 ms
  re-anchor deadband all stacked up. Now: 60 ms debounce, dense *absolute*
  poll bursts (first looks at 0/150/300/500/800 ms), and a 150 ms deadband.
- **Anchor hold**: when response text arrives before `tts-start`, the mouth
  holds closed (≤1 s) instead of opening at "now" and freezing on the
  correction — it starts *on* the voice and only ever catches up. Runs
  without a `tts-start` event still play after the 1 s cap.
- **Fixed: the scold's mouth froze mid-sentence.** Any satellite state blip
  during the announcement wiped the scold timeline (only `"text"` timelines
  were carry-protected). Card-spoken lines (scold / pet message) are now
  carry-protected like conversation timelines, and the pipeline poll chain
  can never hijack them.
- **Custom interaction lines** in the visual editor: the scold message
  (defaults to the built-in line) and an optional pet message — spoken on a
  single click, but only while idle, never over an assistant response, with
  a cooldown and scold-burst guard.

### v1.3.0

- **All eye glyphs redesigned** to match the eyes' own size and style: glyphs
  now render at the full eye footprint (was 82%), with solid rounded-square
  cores, thick round-capped dash accents and curved shapes. The sun is a
  rounded-square core (a mini eye) with eight orbiting dashes; clouds, rain
  and storm are fused solid shapes; `?`, `!` and `zZz` are now drawn strokes
  instead of font `<text>`, so they render identically everywhere. The house
  keeps its v1.2.3 silhouette (scaled up with the global bump).
- **Season feature**: Off / Auto / Spring / Summer / Autumn / Winter. An
  active season tints the frame bands, ring, shade and glow — winter is the
  Santa look (red top, white bottom). The eye colour always comes from the
  chosen frame style. Auto reads `sensor.season` from HA's Season
  integration (case-insensitive, accepts `fall` as autumn), falling back to
  a hemisphere-aware calendar; the frame re-tints live when the entity
  changes. Default is Off — the card behaves exactly like before unless you
  opt in.
- **Six seasonal glyphs + triggers**: santa hat (christmas / santa /
  rudolph), gift (presents / gift / wreath), tree (reindeer / snowman /
  holly), pumpkin (halloween / pumpkin / harvest), flower (easter / flowers
  / blossoms) and popsicle (beach / summer / vacation). Seasonal triggers
  only fire while their season is active — in winter, "snowman" becomes the
  tree glyph instead of the base snow family.

### v1.2.3

- **Fixed: word-triggered eyes never fired.** The card was reading the final
  speech text from a `text_plan` key that does not exist in the Home
  Assistant pipeline debug events, so with the built-in assistant the card
  never saw the response text: the mouth fell back to random motion and the
  word hits were never scheduled. The real text is now read from
  `intent_output.response.speech.plain.speech` (the same path HA core uses),
  combined with `chat_log_delta` chunks for streaming LLM agents. The mouth
  now truly follows the voice, and the `tts-end` timeline alignment/finalization
  logic (which the phantom key had silently disabled) works again.
- **House easter egg**: walls widened ~10% for a sturdier silhouette.
- **Editor console cleanup**: toggles now carry an `id` + `name` (fixes the
  "form field element should have an id or name" warning), and the editor
  feature-detects `ha-formfield` (removed from HA core in 2026.10) — on newer
  frontends the label is slotted into the switch itself.
- **Robustness**: `word_eye_hold` is NaN-proofed (a garbage value used to
  lock the word-eye gate forever); regression tests cover the built-in,
  streaming, silent-response and foreign-satellite pipeline flows against
  real HA event schemas.

### v1.2.2

- Card picker shows a live animated preview; no YAML required.
- Config pushes are deferred while a picker dialog is open (prevents wedged
  HA dialogs); editor snapshots are cloned so firing state can't be mutated
  by later edits.
- Mouth strictly appears only while talking; state-mouths kept.
- Timeline alignment to the real `tts-end` and the no-replay finalization
  guards were introduced here.

### v1.2.0–v1.2.1

- Word-family trigger matching ("sunny/sunshine/sunset" → sun eyes), word
  hits scheduled at the exact spoken word, survive state flaps.
- Lip-sync timelines finish the sentence across state flaps; grace tail
  when no `tts-end` is seen; watchdog closes the mouth on a stalled
  "responding" state.

### v1.1.x and earlier

- Visual editor, weather-entity eyes, house easter egg, camera face with
  `ha-camera-player`, pet/scold interactions, demo mode, four frame styles.
