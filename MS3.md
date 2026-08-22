<body>
<!--StartFragment--><html><head></head><body><h1>MS3 Activity - Ideation, Empathy Maps, Personas and Solution</h1>

## SELECTED IDEA

**Idea selected for the semester:** University Gastronomic offer
---

## BRAINSTORMING PROCESS & SOLUTIONS

**Facilitators:** Esteban Alvarado, Camilo Linares
**Technique:** Divergence with "Yes, and..."

| # | Step | Technique used | Description |
|---|---|---|---|
| 1 | Reviewing the Define stage | — | The four situations and the two journey maps from MS2 were reviewed to ground the session in real user evidence, following the persona and problem hypotheses framework from class. |
| 2 | Structuring each idea with the PAS List | The PAS List | For each of the four candidate ideas we wrote out the Problem, the Alternative , and a Solution, following the format taught in class. |
| 3 | Divergence | "Yes, and..." exercise | Each member wrote as many ideas as possible on post-its, quantity over quality, without judging. Ideas were shared out loud and every comment had to build on the previous one ("Yes, and..."); "Yes, but" was forbidden. |
| 4 | Grouping and consolidating | — | Duplicate ideas were merged and grouped into the four candidate solutions. |
| 5 | Smart features | — | For each solution the team defined its Sensors, Storage and Processing layers. |

### Solutions and Smart Features

| # | Solution | Comes from | Sensors | Storage | Processing | Smart feature |
|---|---|---|---|---|---|---|
| 1 | **University Gastronomic offer** — food discovery feed filtered by budget, time and taste | Interview 4, Situations 4.1–4.4, Journey Map 1 | GPS for position and walking distance to each place | User taste profile, visit history, and the reviews, prices and photos submitted by students | Collaborative filtering over the ratings, plus meal price estimation from the reported prices | The feed reorders itself by where the user is, how much time is left and how much can be spent, with no manual filtering |
| 2 | **Free time matching at u** — matches students with overlapping free gaps | Interviews 1 and 3, Situations 3.1–3.4 | GPS and geofencing to confirm presence on campus | Imported class schedule, interests and match history | Schedule intersection to detect gaps, matching weighted by interests and proximity | Notification fired when the gap starts and a compatible match is nearby, with no need to declare availability |
| 3 | **Parking lots** — predictive parking availability | Interviews 2 and 6, Situations 2.1–2.4 | GPS and accelerometer to infer arrival and departure | Historical occupancy per lot, time slot and weekday | Occupancy prediction over the historical patterns plus user reports | Availability forecast before the driver leaves home |
| 4 | **Content centralization** — cross-platform link organizer | Interview 5, Situations 5.1–5.4, Journey Map 2 | None. The context is digital consumption, not physical | Unified repository of saved links with source platform and date | Automatic classification by topic and detection of content never revisited | Organization without manual curation and reminders for pending content |


---

## DECISION PROCESS: DIVERGENCE & CONVERGENCE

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

### Empathy Map 4: Student with limited time

<img width="758" height="829" alt="image" src="https://github.com/user-attachments/assets/de762af5-0af5-451d-8c82-6dbdca8d309f" />
 
This is a students who have limited time cause the lunch time is between classes, he would like to know new places which could be practical and easy to get close to his classes.


### Empathy Map 5: the student who wants to socialize while eat


<img width="776" height="802" alt="image" src="https://github.com/user-attachments/assets/8f9316e3-f074-4882-9ad7-3a2920a023ae" />

this is the case of a person who likes to socialized while eating cause he believes ist a great time to have a conversation and to get to know them.


## PERSONAS

### Persona 1: Daniel Hernandez
**Interviewer/Source:** [Empathy Map 1 clustered from Interview 4](https://github.com/ISIS3510-grupo26/BACKEND/wiki/MS3#empathy-map-1-student-who-wants-to-try-new-things-but-does-not-want-to-take-a-risk)

<img width="700" height="750" alt="DanielHernandez drawio" src="https://github.com/user-attachments/assets/3db281c1-0402-49af-8413-1404fc566b10" />

_**Credits:** The photograph of the fictional person was generated using artificial intelligence with ChatGPT. The rest of the content was created by the team._

As seen before in the empathy map, this student is someone who wants to break out of his routine and discover new food options, but struggles with the fear of wasting money on a disappointing experience. In this case, the person is an adventurous but cautious eater who relies heavily on trustworthy visual reviews and specific recommendations from people with similar tastes to feel confident enough to try unfamiliar restaurants near campus.

### Persona 2: Santiago Lievano

<img width="1522" height="1637" alt="persona" src="https://github.com/user-attachments/assets/d045edeb-d9e4-4dd9-b7d3-ecabbf2a7110" />

As seen before in the empathy map, this student is someone who struggles with finding reliable sources on the restaurants near university and also someone who wants to dig deeper on the gastronomic offerings to find hidden gems that he can recomend to friends and keep on going back.

### Persona 3: Valentina Ruiz
**Interviewer/Source:** [Empathy Map 2 clustered from Interview 4](https://github.com/ISIS3510-grupo26/BACKEND/wiki/MS3#empathy-map-2-Student-with-dietary-restrictions-looking-for-somewhere-to-eat)

<img width="828" height="883" alt="image" src="https://github.com/user-attachments/assets/c84239af-d8d6-48b4-8ba0-e7942e70877d" />

### As seen before in the empathy map, this student is someone who struggles with finding places to eat based their dietary restrictions. In this case the person is a vegeterarian who tries to find restaurants with a good selection of meals they can enjoy.
---

## SOLUTION DESCRIPTION

### Problem Selected
University Gastronomic Offer: students struggle to discover and explore different gastronomic offers near the university. This barrier comes not from a lack of options but a lack of trust, and a fear of unknown. Students usually don't know whether a place is worth their money, their time, or (for some) whether it fits their dietary needs, and google reviews don't resolve that uncertainty.

### General Description of the Solution
Gastro Match is a feed that recommends nearby restaurants based on the taste profile and choices of other students with similar preferences, instead of generic star ratings or influencer content. Each recommendation gives the student enough context, price range, cuisine, distance, and dietary compatibility for a student to decide in seconds whether it's worth trying, replacing the current word of mouth/TikTok search with a more systematic and personalized one.

| # | Aspect | Description |
|---|---|---|
| 1 | **Core value proposition** | Instead of anonymous stars or outdated reviews, Gastro Match surfaces places validated by students with a similar taste profile and, when relevant, the same dietary restrictions. It turns a seemingly uncomfortable choice into a new adventure. |
| 2 | **Main flow** | 1) User sets basic preferences once (cuisine likes, budget range, dietary restrictions). 2) On open, the app shows a feed ranked by taste match score, filtered automatically by time available and proximity to campus. 3) Each card shows price, distance, cuisine, and dietary tags confirmed by other students. 4) User taps a place to see photos and short reviews from similar taste students, or applies a dietary filter to narrow the feed. 5) User can save a trusted place or rate it after visiting, feeding the recommendation engine. |
| 3 | **Key features** | (a) Smart feature: collaborative filtering over ratings, purchase history and reported prices, so the feed reorders itself by where the user is, time left, and budget, with no manual filters. (b) Dietary restriction tags on menu items, taken from student reports instead of from the restaurant. (c) Taste similarity replacing normal star ratings. (d) Budget and time aware sorting for people with shorter time availability. |
| 4 | **How it solves the problem** | Santiago distrusts generic reviews, so taste matched recommendations build trust with users. Valentina can't tell which places have real vegetarian options, so dietary tags solve that problem directly. Daniel is overwhelmed by unreliable reviews, so a feed full of similar students helps him find more suited reviews. The risk averse student already trusts friends with similar taste, so the app scales that behavior. The dietary restriction student gets menus without clear ingredients, so tags fix that directly. The enthusiast is overwhelmed by choice, so the rankings in the feed would make it easier for him. The time limited student can't waste their gap on long waits, so time aware recommendations would help. |

**Evidence:** [Wireframe / mockup screenshot](#)

---