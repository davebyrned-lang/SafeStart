### 5 thing(s) need you. About 9 minutes.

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

- [ ] **windows / copilot** — Microsoft's support site now lists a dedicated 'Set up AI controls' page under its Block apps and sites section, suggesting AI/Copilot blocking is now handled through its own dedicated control rather than only the dual app-block-plus-website-block workaround described in the guide.
  - we currently say: _Block Copilot via Apps, features and games, then separately add the Copilot website under Web safety blocked sites, because these are two different controls._
  - the official page now says: _Support navigation lists 'Set up AI controls' as its own topic, separate from 'Filter apps and games' and 'Filter websites and searches'._
  - their words: "Block apps and sites Filter websites and searches Filter apps and games Set up AI controls"
  - check it: https://family.microsoft.com/
- [ ] **firetablet / age** — The current official Parent Dashboard page still calls this setting 'Adjust Age Filter', not 'Content Maturity Filter & Languages' as the guide states, so the claimed rename does not match what Amazon's own (recently updated) documentation says.
  - we currently say: _Content Maturity Filter & Languages_
  - the official page now says: _the gear next to the child's name and then the 'Adjust Age Filter' setting_
  - their words: "click on the gear next to the child's name and then the “Adjust Age Filter” setting"
  - check it: https://www.aboutamazon.com/news/devices/set-up-fire-tablet-kids
- [ ] **iphone** — sources stopped being readable, and this one is not on the known list. Either they changed something or a link is dead.
- [ ] **ipad** — sources stopped being readable, and this one is not on the known list. Either they changed something or a link is dead.
- [ ] **applewatch** — sources stopped being readable, and this one is not on the known list. Either they changed something or a link is dead.

#### Hand-check on rotation: Disney+

help.disneyplus.com serves an app shell with no text in the HTML. That makes it impossible to check automatically, so one of the six comes up by hand each week and each gets looked at about monthly. Last done 2026-09-03.

Open the page and confirm these are still true. If they are, tick the box and merge:

  - Turn on Junior Mode for younger children — menu path: `Edit Profiles → [profile] → Parental Controls → Junior Mode`
  - Set the content rating for an older child — menu path: `Edit Profiles → [profile] → Parental Controls → Content rating`
  - Turn off unrated live content — menu path: `Edit Profiles → [profile] → Parental Controls → allow titles without ratings`

  - Disney+: parental controls (official): https://help.disneyplus.com/article/disneyplus-parental-controls
  - Disney+: Junior Mode (official): https://help.disneyplus.com/article/disneyplus-kids-profiles

- [ ] **Disney+** still matches its official page

---

<sub>9 guides confirmed unchanged and had their date bumped. 13 came back unclear, which nearly always means the official page does not mention the step at all, so no action is expected. Full detail in `safestart/freshness/`. This job never rewrites a guide's instructions.</sub>