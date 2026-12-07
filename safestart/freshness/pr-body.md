### 5 thing(s) need you. About 13 minutes.

Tick each box once you have looked. Nothing below has been changed for you.

---

<sub>Run 1 of this check. These instructions appear on the first three, then stop.</sub>

**What this is.** Every Monday at 07:00 UTC a job re-reads the official documentation behind every guide on SafeStart and compares it against what the site publishes. This pull request is the result. It runs on GitHub, not on your machine, so nothing needs to be open.

**What it has already done, on its own.** Moved the `lastVerified` date forward on guides whose sources it could read and where nothing had changed. That is a fact it established, not an opinion it formed. It has not edited a single word of any guide's instructions, and it never will. A model quietly rewriting safety advice is how a wrong menu path reaches every reader at once.

**What to do.**

1. Read the heading above. If it says nothing needs a decision, hit Merge and you are done.
2. If there are checkboxes, work down them. Each one shows what we currently say, what the official page says now, and a link. Open the link and decide who is right.
3. Tick the box for anything you have looked at. The tick is a note to yourself, nothing depends on it.
4. If a guide genuinely needs changing, do not do it here. Say so in a comment, or bring it to Claude, and it gets fixed properly with the source cited.
5. Merge when you are done looking.

**What happens when you merge.** The updated dates go live on the site within a minute or so, and the changelog page publishes what this run found, including anything it flagged. That public record is the point: a verification date nobody can check is just a claim.

**What happens if you ignore it.** Nothing breaks. Next Monday's run replaces this pull request with a fresh one. The only cost is that the dates on the site stay older than they need to be.

**What happens if you close it without merging.** Same thing. The branch is rebuilt next week.

---

- [ ] **snapchat / contact** — Snapchat's own FAQ states that contact settings for teens are already fixed to friends/phone contacts only and cannot be expanded, suggesting 'Contact Me' is no longer a parent/teen-adjustable toggle as the guide describes.
  - we currently say: _Open Contact Me and set it to Friends._
  - the official page now says: _Contact settings for all users are set to friends and phone contacts only, and can't be expanded as a strict default protection._
  - their words: "Contact settings for all users are set to friends and phone contacts only"
  - check it: https://parents.snapchat.com/
- [ ] **switch / comms** — The communication restriction setting appears to have been renamed from 'Communicating with Others' to 'In-Game Communication with Others'.
  - we currently say: _Restrict Communicating with Others._
  - the official page now says: _The In-Game Communication with Others parental control can be used to restrict in-game communication features._
  - their words: "The In-Game Communication with Others parental control can be used"
  - check it: https://www.nintendo.com/switch/parental-controls/
- [ ] **firetablet / age** — The guide names the setting 'Content Maturity Filter & Languages' and claims Amazon renamed it away from 'Adjust Age Filter', but the official Parent Dashboard page (last updated Nov 2025) still refers to this control as 'Adjust Age Filter'.
  - we currently say: _Content Maturity Filter & Languages (renamed from Adjust Age Filter)_
  - the official page now says: _the gear next to the child's name and then the 'Adjust Age Filter' setting_
  - their words: "click on the gear next to the child’s name and then the “Adjust Age Filter” setting"
  - check it: https://www.aboutamazon.com/news/devices/set-up-fire-tablet-kids
- [ ] **hbomax / parentcode** — The Parent Code setup URL's domain differs from what the official page now lists.
  - we currently say: _play.hbomax.com/parent-code_
  - the official page now says: _www.hbomax.com/parent-code_
  - their words: "Go to www.hbomax.com/parent-code and sign in"
  - check it: https://help.hbomax.com/us/answer/detail/000002540
- [ ] **applewatch** — sources stopped being readable, and this one is not on the known list. Either they changed something or a link is dead.

#### Hand-check on rotation: Fortnite

epicgames.com returns 403 to anything automated. That makes it impossible to check automatically, so one of the six comes up by hand each week and each gets looked at about monthly. Last done 2026-08-20.

Open the page and confirm these are still true. If they are, tick the box and merge:

  - Set the parental controls PIN — menu path: `Fortnite main menu → ☰ → ⚙️ → Parental Controls`
  - Set voice and text chat — menu path: `Parental Controls → Voice Chat / Text Chat`
  - Turn on the mature language filter — menu path: `Parental Controls → Filter Mature Language`

  - Epic Games: parental controls (official): https://www.epicgames.com/help/en-US/epic-accounts-c5719348850459/parental-controls-c5719341581595
  - Epic Games: Fortnite parental controls (official): https://www.epicgames.com/site/en-US/parental-controls

- [ ] **Fortnite** still matches its official page

---

<sub>6 guides confirmed unchanged and had their date bumped. 16 came back unclear, which nearly always means the official page does not mention the step at all, so no action is expected. Full detail in `safestart/freshness/`. This job never rewrites a guide's instructions.</sub>