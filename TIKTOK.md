# TikTok posting kit (manual uploads by MG)

- TikTok versions: spec "platform": "tiktok", 4-5 slides, ~20 s. Follow arrow points at the profile picture.
- One video per story; log every video in tiktok_posted.json (MG uploads by hand; never send the same video twice).
- Captions: start with searchable words ("Ethiopia news today", "Tigray news", "Ethiopia Eritrea"), then 1-2 sentences, source + date, 5 hashtags.

## Hook experiment (started Oct 20, 2026, MG approved; keep brand, map, colours, arrow)
Rotate the opening slide style and record it as "hook" in tiktok_posted.json so views can be compared:
- "number": slide 1 = {"stat": <number exactly as in the source>, "title": <what it means, max ~8 words>}
- "question": slide 1 = {"title": <a factual question the video answers, max ~8 words>} (no body)
- "headline": slide 1 = the usual headline + short body (control group)
Never use a question that implies blame or an unproven claim; the answer must be in the sourced slides.

## Content limits on TikTok (added Oct 23, 2026)
- MG confirmed (Oct 23): avoid anything that could break TikTok Community Guidelines. TikTok REJECTED the Dera school drone strike video (2026-10-22_tt_deraschool_en), and the Finarwa drone strike
  video (children killed) got 0 views. Do not make TikTok versions of stories whose main point is people,
  especially children, killed or wounded in strikes or attacks. Keep those on Facebook only.
- Good TikTok topics: aid and health access, displacement and refugees, daily life, travel and security alerts,
  diplomacy and official statements, claims and denials.
- MG must leave at least 2 hours between TikTok uploads, with no more than 3 a day. Suggest times spaced that way.

## Focus (agreed with MG Oct 23, 2026)
- TikTok niche: Ethiopia at the center, plus Horn of Africa issues as they relate to Ethiopia: Ethiopia–Eritrea
  (border, Assab, Red Sea access), Tigray politics and the Pretoria deal, Egypt and the Nile/GERD, the
  Alamein Declaration (Egypt, Eritrea, Somalia, Sudan), Sudan and Somalia where Ethiopia is involved.
- Prefer explainers ("Why does Assab matter?") and both-sides official statements. Always give each side's
  position together. Label state media (Shabait, ENA) as state media and blogs/op-eds as opinion.
- Why: the Aksum video (well-known heritage place, big stakes, nothing graphic) is the best performer by
  views, likes and saves; official-statement videos (UN, Eritrea denial, US Embassy) are next.
- Facebook stays as is: broad human-rights coverage across the country.
- Oct 23: the English Alamein video, posted 3h20m after the Amharic version of the same story, had 0 views after
  3 hours while the Amharic one had 208. Never post two language versions of one story on TikTok on the same
  day; put them at least a day apart.
- Precaution (Oct 24): keep words like "war", "killed", "attack" out of the slide-1 title and the first line of the
  caption; TikTok seems to review conflict-heavy wording more slowly. Use neutral verbs ("trade words", "tensions").
- Oct 24 evening: three new uploads in a row at 0 views (Alamein-en, war of words, jobs visa) while older videos keep
  growing. The jobs video was calm (uploaded via web Studio, not the app), and TikTok offered to boost it (so it passed the policy
  check). Treated as a temporary hold on new uploads: MG confirmed ALL uploads (including the good ones) were via web Studio, so the upload method is not the cause. Plan: pause TikTok uploads 48 h, then ONE test upload through the phone app on Oct 26 afternoon. Meanwhile no deleting,
  no privacy toggles, no engagement from MG's second account. Facebook continues as normal.
- Oct 24 9:30 PM: web Studio shows "Not eligible for For You feed - violates Community Guidelines" on Finarwa
  (drone strike, children killed), "war of words" (Abiy/Shabait/UN envoy quotes, "war" in the opening), and the
  English Alamein (twin of the Amharic one, which is fine: likely treated as unoriginal/duplicate). The calm jobs
  video has no notice but 0 views (likely knock-on from the earlier flags). Lessons: no casualty stories, no
  "war" wording, no second-language copies of a story, and quote-heavy Eritrea/Ethiopia rhetoric is risky;
  explainers that give background (Assab, Alamein-am) and humanitarian stories (Moyale, clinics) pass.
  Check web Studio after every upload for a "Not eligible" notice.
- Oct 24 10:20 PM: the calm jobs/forged-visa video is ALSO "Not eligible". Every upload since Oct 23 8 PM has
  been flagged, while Moyale/Assab/Alamein-am (posted Oct 23 1-5 PM) passed. Either the account is under tighter
  automatic review, or each video tripped its own filter (duplicate; "war"; forged visas / migrant workers may hit
  the human-exploitation policy). Monday test must be the safest possible: humanitarian/aid or cultural story,
  no claims of crimes, no migration-fraud angle, short caption. If that is flagged too, treat it as
  account-level: post on TikTok at most once every 2-3 days for 1-2 weeks and file "Report a problem".
- Oct 25 test RESULT: the WFP food-aid video got 83 views within ~1 hour, so the account is NOT blocked. The flags
  were topic/wording filters on individual videos. Resume: max 2 TikToks a day, 2+ hours apart, calm openings,
  topics from the "passes" list; check web Studio for a "Not eligible" notice after each upload.
  Passes: humanitarian/aid/health numbers, displacement, background explainers, official denials.
  Flagged: casualties, "war" wording, heated government-vs-government quotes, second-language duplicates,
  migration fraud/trafficking angles.

## Timeliness (MG, Oct 25, 2026)
- Fresh news first: send each clean story as soon as it is ready and let MG post right away; do not hold stories
  back for a schedule, and do not use stale stories just to fill a slot. Only timing rule: never two uploads
  within about an hour of each other. Content rules (what gets flagged) matter more than timing.

## Daily TikTok schedule (agreed with MG Oct 25, 2026)
MG posts 5 TikToks a day by hand at 6:00 AM, 10:00 AM, 2:00 PM, 6:00 PM and 11:00 PM ET. The scheduled task
"TikTok prep for MG" runs about 30 minutes before each slot, picks the freshest clean story, renders the video
into media/tiktok/, logs it in tiktok_posted.json and sends MG a push notification with the video link and caption.
- 6 PM slot = Amharic. All others English (switch if the day's freshest story clearly suits the other language).
- Hot news is NOT skipped. Cover it with careful language (below) instead.

### Careful language for hot news (TikTok only; Facebook keeps its own rules)
- Slide 1 title and the first line of the caption: no "war", "killed", "dead", "massacre", "attack", "drone strike",
  "bomb", "fighting", "clashes". Use neutral framing: "What we know about...", "Tensions in...", "Thousands
  displaced from...", "Residents report...", "Officials respond to...", "UN calls for...".
- No death or injury counts anywhere in the video or caption, and never mention harm to children. If an event
  involved deaths, say it once in a middle slide in plain words ("lives were reported lost"; "civilians were
  reported harmed"), with attribution, and focus the rest on displacement, aid, official reactions,
  investigations and what is still unknown.
- No graphic words (burned, bodies, blood, slaughtered), no ethnic or religious targeting language on slide 1
  (say "residents" or "farmers"; name a community only in a middle slide if the source does).
- Government-vs-government rhetoric: give each side's position in neutral reported speech; at most one short
  quote per side; never a heated quote on slide 1.
- No migration-fraud/trafficking framing; no story told twice in two languages; no re-upload of a flagged story.
- 4-5 slides, last slide = neutral call (protect civilians, aid access, dialogue, investigations) + follow line.

### Upload method and armed-group topics (Oct 25, 2026)
- MG uploads every TikTok through the phone app (not web Studio). Every app upload so far passed (WFP, National
  Dialogue). Push notifications should remind: "Upload in the TikTok app."
- Precaution until proven otherwise: do not make TikToks whose subject is armed groups, fighters, commanders,
  troop movements, weapons or disarmament, and never quote an armed group or military commander (the Amharic
  Tigray "fighters asked to disarm" video, uploaded via web, was flagged). Cover such news through its civilian
  side (displacement, services, aid, schools, travel, civilian bodies, dialogue, elections), or leave it to Facebook.

### What performs best (views snapshot Oct 26, 2026; use this to choose stories)
1. People on the move + a named place (Moyale families flee 834; Moyale-Kenya update 418).
2. Ethiopia–Eritrea / Red Sea explainers and official denials (Assab 507; Eritrea denial Amharic 428; Alamein Amharic 334).
3. Big aid/health numbers on slide 1 (WFP 2.1 million 490; WHO 71 tonnes 322).
4. Middle: regional politics with a place (Tigray local elections 245 in hours), clinics 274, National Dialogue 233.
5. Weakest: abstract policy questions (transitional justice 149, drought explainer 185).
Amharic videos perform as well as English. When choosing between clean stories, prefer 1 > 2 > 3, put a place
name or a big number on slide 1, and keep abstract policy for slow news days.
- Update Oct 27 (12 videos, all distributed, none flagged): opening style averages: headline ~500 views,
  number ~325, question ~315. Prefer a plain headline that names the place and the people ("About 40,000 from
  Ethiopia now in Moyale, Kenya" 634). Hot news told through its civilian angle works (Arsi: "what are church
  leaders asking for?" 445, no flag). Geopolitics tied to Ethiopia works (Russia–Africa summit 415).
  Weakest: farming/agriculture data (Raya Azebo 209, drought 196) and abstract policy (transitional justice 237).

### Search matters (analytics of the 908-view Moyale video, Oct 28, 2026)
- 65% of its views came from TikTok SEARCH, 34% from For You. People look up news by place and topic.
- So the caption's first line must contain the key search words people would type: place names (town, region,
  country), the topic and "Ethiopia" (e.g. "Moyale Kenya Ethiopia: about 40,000 people now in Moyale, Kenya").
  Slide 1 should use the same words. Hashtags: #Ethiopia + each place (#Moyale #Kenya #Tigray ...) + topic.
- Retention is the weak point: average watch 6.3 s of 22 s, half of viewers gone by 0:03, 3% watch to the end.
  Put the single most important fact on slide 1 in plain words; keep to 4 slides.

### No near-duplicate follow-ups (MG, Oct 28, 2026)
- The 6am Oct 28 Moyale video (UN: 36,000) looked the same as the Oct 27 one (About 40,000): same map, kicker
  and slide-1 template, only the number changed. It reads as milking the story, and a lower number next to a
  higher one looks like a contradiction.
- A new count of the same thing (displaced, arrivals, aid) from a different agency is NOT a new story. Fold it
  into the next real update instead.
- Follow up a story already on TikTok in the last 3 days only for a real new development (new event, new place,
  official decision or response, aid arriving, returns). The new video must look different: a different angle
  and slide-1 wording, and when the first was a headline, use a question or explainer.
- At most one video per story every 2 days. When the freshest news is a re-count, pick another story.

## Topic scope (MG, Oct 29, 2026) — stay on theme
- Be-Aware is about Ethiopia's POLITICAL, HUMAN-RIGHTS and HUMANITARIAN situation. Every TikTok must fit one of:
  human rights (arrests, detentions, press freedom, rights reports), civilians affected by conflict (told through
  displacement, aid, services, investigations), humanitarian needs, governance and politics (elections, dialogue,
  transitional justice, regional administrations), Ethiopia's relations with neighbours and big powers as they
  affect peace and civilians, travel/security alerts for Ethiopians.
- Do NOT make business, finance, banking-product, investment, trade, corporate, tech, sports or culture videos
  (the Kacha–Mastercard fintech video and the foreign-investment-award video were off theme). Economy stories
  only when they hit civilians in crisis (e.g. salaries unpaid in Tigray, banking/communications blackouts,
  food prices in a conflict area).
- "Careful language" means telling hot political/human-rights news safely, NOT swapping it for safe off-topic
  news. On a slow day use a background explainer on a political/humanitarian topic, never a business story.

## HOT-NEWS TEST (agreed with MG, Nov 2, 2026) — overrides older "calm topics" guidance where they conflict
Why: MG uploads only in the TikTok app now (most earlier flags happened on web Studio uploads), and the calm
aid/policy videos settled at ~200 views. The hot videos (Aksum 669, Moyale 908) grew the account.
- 3 of the 5 daily slots (6 AM, 2 PM, 11 PM) = the HOTTEST Ethiopia story of the last 24 h: who did what, where,
  in plain words. Federal/regional forces, Tigray, Eritrea tensions, Fano/OLA areas, Moyale, Arsi, Sudan claims
  are all allowed as subjects again. The other 2 slots (10 AM, 6 PM Amharic) stay on human-rights/humanitarian.
- Raw and fast: 3 fact slides + the follow slide, very short lines (max ~12 words per slide body), so the video is
  ~12 s. Slide 1 = the raw news in 6-9 words with a place name ("Federal forces enter Adwa, Tigray",
  "Eritrea calls Ethiopia's claims lies", "Thousands flee Moyale overnight"). No soft "explainer" openers.
- Still banned on TikTok (slides and caption): war, killed/dead/death toll numbers, massacre, drone strike,
  bomb, attack, slaughter, burned, bodies, blood, children harmed, and any graphic detail. Say "lives were
  reported lost" at most once, in a middle slide. Never quote an armed group's call to fight.
- Neutral and sourced as always: attribute every claim, "not independently verified" where single-source.
- Caption first line = search words (place + topic + Ethiopia). Record "hot": true in tiktok_posted.json.
- MG reports any "Not eligible" notice; after one flag, the next run picks a calmer angle on that topic type.
- Nov 3: the 11 PM "Ethiopia-Eritrea ties cut" video had 0 views after 34 min. Its content was clean, but it was
  month-old background in a HOT slot, and it reused the same Eritrea UN envoy "no crisis" quote and framing as the
  flagged "war of words" video. Rules: a hot slot must carry news from the last 24-48 h, never background; never
  reuse quotes, facts or framing from a video that was flagged "Not eligible".

### Snapshot Nov 6, 2026 (MG's Studio screenshots)
- Account: 43 followers; last 7 days 10K views (-14% vs prior week), 114 likes, 27 comments, 107 shares (+55%);
  last 28 days 26.1K views. Daily views ~1-1.7K since Oct 31 (peak ~3K on Oct 27, the 908-view Moyale video).
- Nov 2-6: no flags, no dead videos; typical 200-435 views. The 11 PM Eritrea-ties video that sat at 0 for 34 min
  reached 384 (slow start, not a flag).
- Best: WHO emergency medical teams 435, Eritrea ties 384, ex-US contractor plea 361, Reporter newspaper suspended
  359, US Embassy Tigray travel alert 345, Ethiopia-China defense 313. Pattern: a named outside actor (US, China,
  Eritrea, WHO) or press freedom.
- Weakest: Sudan angles (consulate 55, UN complaint 223, diplomats 239), African parties summit 182, navy port 216.
- Follow conversion is low (44 profile views/week from 10K views).

## Changes agreed with MG, Nov 6, 2026
### 11 PM slot = daily series "Ethiopia today in 15 seconds"
- Every 11 PM video is the recap: slide 1 title "Ethiopia today in 15 seconds", body = the date (e.g. "Nov 6, 2026").
  Then exactly 3 slides, one headline each (max ~10 words title + one short attributed line), then the follow slide
  with title "Back tomorrow at 11 PM." and body "Follow for sourced updates from across Ethiopia."
- The 3 headlines = the day's 3 most important Ethiopia stories (last 24 h). At least one must not have been in a
  TikTok earlier that day. Same careful-language rules; no death counts; one attributed source per headline.
- kicker "DAILY RECAP · ETHIOPIA", places [] , source line lists the outlets. id: <date>_tt_today15_en, hook "series".
- Caption first line: "Ethiopia news today, <Month Day>: <the 3 topics in a few words>". Hashtags #Ethiopia
  #EthiopiaNews #EthiopiaToday + 2 topic/place tags.
### Story choice for the other slots
- Skip stories whose main angle is Sudan (Sudan-only angles average far below the rest). Sudan may appear only when
  the story is mainly about Ethiopia.
- Prefer stories with a named big player acting on Ethiopia (US, China, Russia, EU, UN agencies, Eritrea, Egypt) and
  press-freedom / human-rights actions, which perform best.
### Voice line for MG (all English videos)
- After the caption, in the push notification and in the final chat reply, add one line:
  "Voice line: <slide-1 text, max ~12 words>" so MG can add TikTok text-to-speech. For Amharic videos write
  "Voice line: none (Amharic)".

## Slide format change (MG, Nov 16, 2026) — one complete sentence per slide
- MG: a bold title plus a separate lighter line often did not make full sense on its own. Keep slide 1 exactly as
  before (the hook: question / number / headline title; MG likes these, they are the main part).
- Slides 2 to the second-last: NO title+body pairs. Use ONE complete, self-contained sentence per slide:
  {"text": "In a statement dated **Oct 5**, the EU calls for **immediate de-escalation on all fronts**."}
  Wrap the key facts (numbers, place names, who/what) in **double asterisks** (bold, bright); the rest renders
  lighter. Each sentence must make sense alone and carry who + what + where/when, with attribution
  ("Al Jazeera reports...", "the UN says..."). Max ~22 words, 2-3 bolded phrases, not the whole sentence.
- Last slide: {"text": "**Protect civilians, choose dialogue.** Follow for sourced updates from across Ethiopia."}
  (Amharic: same pattern in Amharic). Hot-news slide-length rule (~12 words) still applies where it is stricter.
- Renderer: tools/render_media.py supports the "text" key (works for en and am). 11 PM recap slides may keep
  title + one line, but write each headline as a full sentence with bold key facts too.

## NEW DAILY SCHEDULE (MG, Nov 19, 2026) — overrides all earlier slot plans
MG now has ~700 followers, most of them Amharic readers, and the 15-second daily recap is the favourite format.
Ethiopia is 8 hours ahead of US Eastern (EST). Slots (MG posts at these ET times; prep runs ~40 min before):
| ET | Ethiopia | Language | Content |
| 6:00 AM | 2 PM | AMHARIC | the hottest Ethiopia story of the last 24 h (hot-news rules) |
| 10:00 AM | 6 PM | English | human-rights / humanitarian story |
| 12:00 PM (noon) | 8 PM | AMHARIC | "ኢትዮጵያ ዛሬ በ15 ሰከንድ" — Amharic daily recap of the past 24 h |
| 2:00 PM | 10 PM | AMHARIC | an ADDITIONAL single story (new story, not one already in today's videos or the noon recap's lead) |
| 6:00 PM | 2 AM | English | hot story for the US/diaspora evening |
| 11:00 PM | 7 AM | English | "Ethiopia today in 15 seconds" recap |
The 2 PM slot stays (MG, Nov 19): 6 videos a day, 3 Amharic (6 AM, noon recap, 2 PM) and 3 English (10 AM, 6 PM, 11 PM recap).

### Amharic recap (noon) — id <date>_tt_today15_am, hook "series", lang "am"
- Slide 1 title "ኢትዮጵያ ዛሬ በ15 ሰከንድ", body = the date in Amharic-Gregorian form (e.g. "ኖቬምበር 19, 2026").
- Then exactly 3 slides: the 3 most important Ethiopia stories of the past 24 hours, each ONE complete Amharic
  sentence with **bold** key facts and attribution (per the Nov 16 slide format), max ~18 words.
- Last slide: {"text": "**ነገ ቀትር ላይ እንገናኛለን።** ከመላው ኢትዮጵያ ምንጩ የተጠቀሰ መረጃ ለማግኘት ይከተሉን።"}
- kicker "የዕለቱ ማጠቃለያ · ኢትዮጵያ", places [], source line lists the outlets (Latin script is fine).
- Caption first line: "የኢትዮጵያ ዜና ዛሬ፣ <date>: <the 3 topics in a few words>"; then the 3 headlines as short lines;
  "ምንጭ፦ <outlets>"; hashtags #ኢትዮጵያ #Ethiopia #EthiopiaNews #ዜና + one place tag. Voice line: none (Amharic).
### Recaps vs single videos
- A recap may include stories that already had their own video that day (that is what a recap is); the
  "no second-language version" rule applies to single-story videos only.
- The 11 PM English recap must not repeat more than ONE of the noon Amharic recap's 3 headlines: lead with what
  happened after noon ET, so the two recaps never look like copies.
### Amharic quality
- Natural, correct Amharic as a native newsreader would write it (not word-for-word translation). Keep names,
  numbers and quotes exact; Gregorian dates; same careful-language and neutrality rules. The Amharic banned-word
  list in spirit: no ጦርነት/ተገደሉ/ጭፍጨፋ/ድሮን ጥቃት/የሟቾች ቁጥር on slide 1 or the caption's first line, no death counts.

## Voice + sharper hooks (MG, Nov 30, 2026) — overrides older hook and voice-line rules
Why: only a few videos get past TikTok's first test audience (100-300 viewers). TikTok widens reach on watch time
and deep engagement; our viewers leave in the first 1-3 seconds.
### Sharper hooks (slide 1 AND the first spoken words)
- Lead with the single most surprising, specific fact or the stakes, in max 8 words, with a place name. Open a
  curiosity gap the video then closes. Good: "Why did 40,000 people cross into Kenya this week?",
  "Ethiopia says yes. Eritrea says lies.", "Tigray's schools reopen after 3 years", "US tells citizens: don't go".
- Never open with: "What we know about", "Update", "Statement", "Report", an outlet or org name, a date, or a
  generic topic label. The number or the action comes first.
- Recaps: keep the series name as the small kicker ("ETHIOPIA TODAY · 15 SEC" / "ኢትዮጵያ ዛሬ · 15 ሰከንድ"), but
  slide 1's big title is the day's biggest headline, not the series name.
- Slide 2 must pay off the hook immediately (the answer / the key number). Keep every slide short.
- End: one neutral question for comments on the last slide AND as the caption's last line (e.g. "What are you
  hearing from family in Moyale?" / "ከሞያሌ ቤተሰብ ምን ሰማችሁ?"). Never a question that invites taking sides.
### Voice script (every video)
- In the push notification and the final chat reply, after the caption, add "Voice script:" = 1-2 short spoken
  sentences (max ~25 words, ~8-10 s) that read the hook and its payoff in natural spoken language.
- English: MG adds it with TikTok text-to-speech. Amharic: MG records it himself with TikTok's Voiceover tool
  (AI Amharic voices sound unnatural), so write natural, easy-to-read spoken Amharic, no hard abbreviations,
  numbers written the way they are said.

### Snapshot Dec 2, 2026 (11:34 PM)
- Breakouts (now pinned): constitution change "11 Ethiopian regions back constitution change. Tigray absent."
  3,991 (Dec 1, English); Amharic "Gemhalo: Eritrean soldiers allegedly involved" claim 2,068 (Dec 2 6 AM);
  Amharic Amhara mobile health teams hit by funding gap 1,541 (Nov 13).
- Same day, lower: Amharic recap Dec 2 325; Eritreans-in-Addis 141; English 11 PM recap 109 (just posted).
- Pattern: big national/political stakes in a sharp one-line fact ("X regions back Y. Z absent.") and Amharic
  hot claims break out; recaps hold steady but rarely break out.

## Viral hashtags (MG, Dec 8, 2026) — standing rule, applies to every caption
MG: hashtag reach matters a lot. Do not use only story-related tags; also add broad, high-reach tags that pull big
audiences from wherever they are, so more people see the story. Every caption now carries two groups:
- Story tags (as before): #Ethiopia plus topic/region (and #ኢትዮጵያ on Amharic posts).
- Reach tags (always add 5-6): pick from #fyp #foryou #foryoupage #viral #news #worldnews #breakingnews #africa
  #trending #fypシ #explore, and add any broad tag that is clearly trending that day when a quick search shows one.
  Rotate the mix a little between videos. Reach tags must be general and honest: never tags that falsely describe
  the content (no celebrity, disaster or unrelated-event tags). Total hashtags per caption: about 10-12.
- This overrides the older "4-5 hashtags" limit. The last line stays the neutral comment question.
