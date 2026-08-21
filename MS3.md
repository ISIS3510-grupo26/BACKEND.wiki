<body>
<!--StartFragment--><html><head></head><body><h1>MS3 Activity - Ideation, Empathy Maps, Personas and Solution</h1>

## SELECTED IDEA

**Idea selected for the semester:** University Gastronomic offer
---

## [1 POINT] BRAINSTORMING PROCESS & SOLUTIONS

**Facilitators:** Esteban Alvarado, Camilo Linares
**Technique:** Divergence with "Yes, and..."

<table> <thead> <tr><th>#</th><th>Step</th><th>Technique used</th><th>Description</th></tr> </thead> <tbody> <tr><td>1</td><td>Reviewing the Define stage</td><td>-</td><td>The four situations and the two journey maps from MS2 were reviewed to ground the session in real user evidence, following the persona and problem hypotheses framework from class.</td></tr> <tr><td>2</td><td>Structuring each idea with the PAS List</td><td><b>The PAS List (Problems, Alternatives, Solutions)</b></td><td>For each of the four candidate ideas we wrote out the Problem, the Alternative, and a first-pass Solution, following the format taught in class. Detailed below.</td></tr> <tr><td>3</td><td>Divergence</td><td><b>"Yes, and..." exercise</b></td><td>Each member wrote as many ideas as possible on post-its, quantity over quality, without judging. Ideas were shared out loud and every comment had to build on the previous one ("Yes, and..."); "Yes, but" was forbidden. This produced the four candidate solutions below.</td></tr> <tr><td>4</td><td>Grouping and consolidating</td><td>-</td><td>Duplicate ideas were merged and grouped into the four candidate solutions shown below.</td></tr> <tr><td>5</td><td>Smart features</td><td>-</td><td>For each solution the team defined its Sensors, Storage and Processing layers.</td></tr> <tr><td>6</td><td>Convergence, Stage 1: Dot voting</td><td><b>Post-it dot voting</b></td><td>Each of the six members had three votes to distribute freely (18 votes total), based on strength of MS2 evidence, frequency of the problem, and technical viability within the semester.</td></tr> <tr><td>7</td><td>Convergence, Stage 2: Four categories</td><td><b>The 4-category selection technique</b> (The Rational Choice, The Most Likely to Delight, The Darling, The Long Shot)</td><td>The remaining ideas were placed on a 2x2 map to weigh feasibility against team excitement/impact, exactly as taught in class.</td></tr> </tbody> </table>


### Solutions and Smart Features

| # | Solution | Comes from | Sensors | Storage | Processing | Smart feature |
|---|---|---|---|---|---|---|
| 1 | **University Gastronomic offer** — food discovery feed filtered by budget, time and taste | Interview 4, Situations 4.1–4.4, Journey Map 1 | GPS for position and walking distance to each place | User taste profile, visit history, and the reviews, prices and photos submitted by students | Collaborative filtering over the ratings, plus meal price estimation from the reported prices | The feed reorders itself by where the user is, how much time is left and how much can be spent, with no manual filtering |
| 2 | **Free time matching at u** — matches students with overlapping free gaps | Interviews 1 and 3, Situations 3.1–3.4 | GPS and geofencing to confirm presence on campus | Imported class schedule, interests and match history | Schedule intersection to detect gaps, matching weighted by interests and proximity | Notification fired when the gap starts and a compatible match is nearby, with no need to declare availability |
| 3 | **Parking lots** — predictive parking availability | Interviews 2 and 6, Situations 2.1–2.4 | GPS and accelerometer to infer arrival and departure | Historical occupancy per lot, time slot and weekday | Occupancy prediction over the historical patterns plus user reports | Availability forecast before the driver leaves home |
| 4 | **Content centralization** — cross-platform link organizer | Interview 5, Situations 5.1–5.4, Journey Map 2 | None. The context is digital consumption, not physical | Unified repository of saved links with source platform and date | Automatic classification by topic and detection of content never revisited | Organization without manual curation and reminders for pending content |


---

## [1 POINT] DECISION PROCESS: DIVERGENCE & CONVERGENCE

### Divergence

Ideas were generated without filtering, favouring quantity over quality, using the "Yes, and..." rule so that no idea was blocked while it was being created. This produced the four candidate solutions above.

### Convergence — Stage 1: Post-It Voting

Each of the six members had three votes to distribute freely, eighteen votes in total. Criteria agreed beforehand: strength of the MS2 evidence, how often the problem occurs, and technical viability within the semester.

| Solution | Votes |
|---|---|
| University Gastronomic offer | 6 |
| FRee time matching at U | 5 |
| Parking lots | 3 |
| Content centralization | 4 |

Parking lots was discarted

<img width="1200" height="1008" alt="image" src="https://github.com/user-attachments/assets/5b9c28df-e2c3-4c26-add0-39fdec444b92" />


### Convergence — Stage 2: Four Categories

| Category | Solution | Why |
|---|---|---|
| **The Rational Choice** | University Gastronomic offer | Buildable this semester with no external sensors or specialized hardware dependencies. It runs on the standard native resources of the smartphone, such as the built-in GPS, and on user-generated content. It does not require installing physical sensors in the restaurants, integrating external hardware, signing institutional agreements or accessing restricted APIs |
| **The Most Likely to Delight** |FRee time matching at U | Strongest social appeal, but needs critical mass to work and raises safety concerns since it mediates meetings between strangers |
| **The Darling** | University Gastronomic offer | The team's favourite. All six members face this pain daily near campus, so the prototype can be tested on ourselves |
| **The Long Shot** | Content centralization | High value, but depends on closed APIs. |


### Final Decision

**Idea selected for the semester: University Gastronomic offer.**

It was the only solution to land in both The Rational Choice and The Darling, meaning the most feasible option is also the one the team is motivated to build. It has no external dependencies, students eat near campus several times a week so the recommendation engine gets enough data, and it depends on where the user is and how much time is left, which makes it genuinely mobile.

It also addresses the root cause found in Situations 4.1, 4.2 and 4.4: the barrier is not lack of options but lack of trust, since trying a new place risks money the user cannot afford to waste. University Gastronomic offer transfers that trust through taste similarity, social proximity and photos of the actual dish.


---

## EMPATHY MAPS

### Empathy Map 1: Student who wants to try new things but does not want to take a risk
**Based on:** [Interview 4](https://github.com/ISIS3510-grupo26/BACKEND/wiki/Interview-4:-University-Gastronomic-Offer)

<img width="600" height="808" alt="Empathy_Map" src="https://github.com/user-attachments/assets/1d7b184d-6085-4c4c-a15d-e8017a1e4511" />

_**Credits:** The photograph of the fictional person was generated using artificial intelligence with ChatGPT. The rest of the content was created by the team._

A student who wants to explore new food options, but he does not want to take a completely blind risk. Having reliable information or a recommendation from someone with similar tastes makes him more willing to try an unfamiliar place.



### Empathy Map 2: Student with dietary restrictions looking for somewhere to eat 
**Based on:** [Interview 4](https://github.com/ISIS3510-grupo26/BACKEND/wiki/Interview-4:-University-Gastronomic-Offer)

<img width="916" height="824" alt="image" src="https://github.com/user-attachments/assets/73c8a129-fa0d-4895-91ed-8232c5f6bc69" />

_**Credits:** The photograph of the fictional person was generated using artificial intelligence with ChatGPT. The rest of the content was created by the team._

A student who wants to eat at campus but they feel that most restaurants don't feel their dietary needs. Having additional and clear information about
the ingredients and options offered at campus allows them to find a place to eat more easily

**Evidence:** [Empathy map screenshot](#)

### Empathy Map 3: Student who is a gastronomic enthusiast and is constantly looking for new restaurants

<img width="540" height="491" alt="map" src="https://github.com/user-attachments/assets/0c5050d3-aeeb-47ac-8220-886a6f390a85" />

A student who wants to find new places and have constant assurance that no money will go to waste when looking for them, also someone that wants to find people with similar tastes and interests to be sure they will like it.

### Empathy Map 4: [Prospective User Type, e.g. "Student with gaps between classes"]
**Based on:** [Interview # / persona source]

| Quadrant | Answer |
|---|---|
| **Says** | [What they explicitly said] |
| **Thinks** | [What they think but may not say] |
| **Does** | [Observed or reported behaviors] |
| **Feels** | [Emotions expressed] |
| **Pains** | [Frustrations, fears, obstacles] |
| **Gains** | [Wants, needs, measures of success] |

**Evidence:** [Empathy map screenshot / template link](#)

### Empathy Map 5: [Prospective User Type, e.g. "Student with gaps between classes"]
**Based on:** [Interview # / persona source]

| Quadrant | Answer |
|---|---|
| **Says** | [What they explicitly said] |
| **Thinks** | [What they think but may not say] |
| **Does** | [Observed or reported behaviors] |
| **Feels** | [Emotions expressed] |
| **Pains** | [Frustrations, fears, obstacles] |
| **Gains** | [Wants, needs, measures of success] |

**Evidence:** [Empathy map screenshot / template link](#)

---

## [3 POINTS] PERSONAS

Teams of 6 will submit at least 3 personas; teams of 5, 4, and 3 will submit at least 2 personas.

### Persona 1: Daniel Hernandez
**Interviewer/Source:** [Empathy Map 1 clustered from Interview 4](https://github.com/ISIS3510-grupo26/BACKEND/wiki/MS3#empathy-map-1-student-who-wants-to-try-new-things-but-does-not-want-to-take-a-risk)




### Persona 2: Santiago Lievano

<img width="1522" height="1637" alt="persona" src="https://github.com/user-attachments/assets/d045edeb-d9e4-4dd9-b7d3-ecabbf2a7110" />

As seen before in the empathy map, this student is someone who struggles with finding reliable sources on the restaurants near university and also someone who wants to dig deeper on the gastronomic offerings to find hidden gems that he can recomend to friends and keep on going back.

### Persona 3: [Fictional name]
**Interviewer/Source:** [Empathy maps clustered from Interview #s]

| Attribute | Description |
|---|---|
| **Age / Occupation** | [...] |
| **Background** | [...] |
| **Goals** | [...] |
| **Frustrations** | [...] |
| **Motivations** | [...] |
| **Key behaviors** | [...] |
| **Representative quote** | "[...]" |

**Evidence:** [Persona card screenshot](#)

---

## [3 POINTS] SOLUTION DESCRIPTION

### Problem Selected
[Problem X: short restatement of the chosen problem]

### General Description of the Solution
[High-level description of how the app/solution addresses the problem end-to-end — the core flow, the main features, and how it resolves the pains identified in the empathy maps and personas above.]

| # | Aspect | Description |
|---|---|---|
| 1 | **Core value proposition** | [What the solution offers and to whom] |
| 2 | **Main flow** | [Step-by-step of how a user experiences the solution] |
| 3 | **Key features** | [List of the main features, including the smart feature(s) from Section 1] |
| 4 | **How it solves the problem** | [Direct link back to the pains/gains from the empathy maps and personas] |

**Evidence:** [Wireframe / mockup screenshot](#)

---