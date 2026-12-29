# APF Blog - Content Plan & Automation (canonical)

This file lives **inside the APF site repo** so the weekly cloud routine is fully
self-contained. The Sutera-Sites CRM keeps a pointer copy for visibility, but THIS is
the operational source of truth for the backlog and published log.

**Cadence:** one new post auto-published every **Wednesday** (Melbourne time).
**Mode:** auto-write + auto-publish, no review gate (chosen 2026-07-22).
**Goal:** SEO + lead-gen for Melbourne football coaching (APF is presented as Melbourne
based). Every post routes to a service and the Book a Session CTA.

## How it works (do not improvise)

1. Post source = one JSON file in `blog/_posts/YYYY-MM-DD-slug.json` (schema in `blog/_posts/README.md`).
2. From the site root run `python3 .build/blog_render.py` - it renders `blog/<slug>.html`,
   rebuilds `blog.html`, and refreshes the `/blog` entries in `sitemap.xml`.
3. `git add blog blog.html sitemap.xml && git commit && git push` -> Cloudflare Pages auto-deploys.
4. The renderer strips em/en dashes and reuses the verified sitewide nav/footer chrome, so
   auto-published pages never drift structurally.

## Writing rules

- 700-1100 words. Useful, specific, APF voice: precise, results-focused, no fluff, no consultant-speak.
- No em dashes (hard rule, also auto-enforced by the renderer).
- Location: APF is Melbourne based. Say "Melbourne" or "West Melbourne" - never name a training venue or club,
  and never list other suburbs (removed 2026-10-28 at the client's request).
- Pricing: never quote prices, per-session rates or package names (Tune Up, Game Changer, Total 90)
  and never link to /pricing - pricing is not published (2026-10-28). Send cost questions to the contact page.
- Never fabricate results, testimonials, athlete names, stats beyond the site's own
  (125+ athletes, 4+ years), or club affiliations.
- One in-body link to the routing service page + the `cta` object. Use `../` paths in post links.
- Meta `description` <=160 chars, keyword-rich. Byline `author`: "APF Coaching Team".
- Take the top unstarted backlog topic (or a clearly better timely one), then move it to the Published log.

## Published log

| Date | Title | Slug | Category | Routes to |
|------|-------|------|----------|-----------|
| 2026-07-22 | From Junior to Senior Football: What Changes and How to Prepare | junior-to-senior-football | Junior Development | Junior Prep |
| 2026-07-29 | 5 First-Touch Drills You Can Practise at Home | 5-first-touch-drills-at-home | Skills & Drills | Junior Prep |
| 2026-08-05 | Why Private Coaching Beats Group Training for Fast Improvement | why-private-coaching-beats-group-training | Senior Performance | Senior Refinement |
| 2026-08-12 | How to Prepare for Football Preseason in Melbourne | how-to-prepare-football-preseason-melbourne | Conditioning & Fitness | Off-Season Conditioning |
| 2026-08-19 | Coming Back From a Football Injury: A Player's Return Roadmap | coming-back-from-football-injury | Injury & Recovery | Injury Return |
| 2026-08-26 | What to Look for in a Football Coach in the Western Suburbs | what-to-look-for-in-a-football-coach-western-suburbs | Local Football | Contact |
| 2026-09-02 | Scanning: The Habit That Separates Good Players From Great Ones | scanning-habit-separates-good-players-from-great | Senior Performance | Senior Refinement |
| 2026-09-09 | Off-Season Is Where Next Season Is Won | off-season-is-where-next-season-is-won | Conditioning & Fitness | Off-Season Conditioning |
| 2026-09-16 | A Parent's Guide to Supporting a Young Footballer | parents-guide-supporting-young-footballer | Junior Development | Junior Prep |
| 2026-09-23 | Weak Foot Training: How to Become Genuinely Two-Footed | weak-foot-training-two-footed | Skills & Drills | Junior Prep |
| 2026-09-30 | Speed and Agility for Footballers: Training the First Two Steps | speed-agility-footballers-first-two-steps | Conditioning & Fitness | Off-Season Conditioning |
| 2026-10-07 | How Many Sessions Does It Take to See Improvement? | how-many-sessions-to-see-improvement | Senior Performance | Contact |
| 2026-10-14 | Position-Specific Training: Why a Striker and a Defender Train Differently | position-specific-training-striker-defender | Senior Performance | Senior Refinement |
| 2026-10-21 | Football training in Point Cook: your local options (retired 2026-10-28, 301 to /blog) | football-training-point-cook | Local Football | - |
| 2026-10-28 | Building match fitness that lasts 90 minutes | building-match-fitness-90-minutes | Conditioning & Fitness | Off-Season Conditioning |
| 2026-11-04 | Confidence on the ball: coaching the mental side of football | confidence-on-the-ball-mental-side-football | Junior Development | Junior Prep |
| 2026-11-11 | Passing under pressure: drills to keep the ball moving | passing-under-pressure-drills | Skills & Drills | Senior Refinement |
| 2026-11-18 | Small-group vs 1-on-1 coaching: which is right for your player? | small-group-vs-1-on-1-coaching | Senior Performance | Contact |
| 2026-11-25 | Getting scouted: what selectors actually look for | getting-scouted-what-selectors-look-for | Senior Performance | Senior Refinement |
| 2026-12-02 | How to stay sharp during the off-season without overdoing it | how-to-stay-sharp-off-season | Conditioning & Fitness | Off-Season Conditioning |
| 2026-12-09 | What a football warm-up should actually achieve | what-a-football-warm-up-should-actually-achieve | Skills & Drills | Senior Refinement |
| 2026-12-16 | Reading the game: how to improve your football IQ | reading-the-game-football-iq | Senior Performance | Senior Refinement |
| 2026-12-23 | Preseason vs off-season training: what's the difference? | preseason-vs-off-season-training-difference | Conditioning & Fitness | Off-Season Conditioning |
| 2026-12-30 | How to choose the right football program for your child | how-to-choose-football-program-for-your-child | Junior Development | Junior Prep |

## Topic backlog (pick the top unstarted one each week)

| # | Working title | Category | Target search intent | Routes to |
|---|---------------|----------|----------------------|-----------|
| 9 | Five Signs Your Football Training Isn't Working | Senior Performance | "why am i not improving at football" | Senior Refinement |
| 10 | How to Set Goals for the Football Season Ahead | Junior Development | "football season goals young players" | Junior Prep |
| 11 | The Role of Nutrition in Football Performance | Conditioning & Fitness | "football nutrition tips" | Off-Season Conditioning |
| 12 | How to Build a Weekly Training Routine Around Club Sessions | Conditioning & Fitness | "football training schedule weekly" | Off-Season Conditioning |
| 13 | Turning Setbacks Into Progress: How Good Players Handle a Bad Season | Junior Development | "how to bounce back bad football season" | Junior Prep |
| 14 | The Difference Between Training Hard and Training Smart | Senior Performance | "train smarter football" | Senior Refinement |
| 15 | Why Consistency Beats Intensity in Youth Football Development | Junior Development | "youth football development tips melbourne" | Junior Prep |
| 16 | Improving Your Throw-In: The Set Piece Most Players Ignore | Skills & Drills | "football throw-in technique" | Senior Refinement |
| 17 | How to Read a Defensive Block and Find Space | Senior Performance | "how to beat a low block football" | Senior Refinement |
| 18 | What Parents Should Expect From Junior Football Coaching in the First Month | Junior Development | football coaching for kids what to expect | Junior Prep |
| 19 | How to Practise Football Alone Without a Wall or a Partner | Skills & Drills | football drills at home alone | Senior Refinement |
| 20 | Recovery Between Matches: What Actually Helps Footballers Bounce Back | Conditioning & Fitness | football recovery tips | Off-Season Conditioning |
| 21 | Why Your Weak Side Matters More Than Your Best Skill | Skills & Drills | improve weak foot football | Senior Refinement |
| 22 | Body Shape on Receiving: The Small Change That Buys You Time | Senior Performance | football body shape receiving | Senior Refinement |
| 23 | How to Return to Football Training After a Long Break | Injury & Recovery | return to football after break | Injury Return |

Keep at least ~8 topics here. When it runs low, append a fresh batch before the next Wednesday.
