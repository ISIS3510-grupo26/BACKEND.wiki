<body>
<!--StartFragment--><html><head></head><body><h1>MS3 Activity - Ideation, Empathy Maps, Personas and Solution</h1>

## SELECTED IDEA

**Idea selected for the semester:** University Gastronomic offer
---

## [1 POINT] BRAINSTORMING PROCESS & SOLUTIONS

**Facilitators:** Esteban Alvarado, Camilo Linares
**Technique:** Divergence with "Yes, and..."

### Procedure

| # | Step | Description |
|---|---|---|
| 1 | Reviewing the Define stage | The four situations and the two journey maps from MS2 were reviewed to ground the session in real evidence |
| 2 | Divergence | Each member wrote as many ideas as possible on post-its, quantity over quality, without judging |
| 3 | "Yes, and..." | Ideas were shared out loud and every comment had to build on the previous one. "Yes, but" was forbidden |
| 4 | Grouping and consolidating candidate solutions | Duplicates were merged and ideas grouped into four candidate solutions |
| 5 | Smart features | For each solution the team defined its Sensors, Storage and Processing layers |

### Solutions and Smart Features

| # | Solution | Comes from | Sensors | Storage | Processing | Smart feature |
|---|---|---|---|---|---|---|
| 1 | **University Gastronomic offer** — food discovery feed filtered by budget, time and taste | Interview 4, Situations 4.1–4.4, Journey Map 1 | GPS for position and walking distance to each place | User taste profile, visit history, and the reviews, prices and photos submitted by students | Collaborative filtering over the ratings, plus meal price estimation from the reported prices | The feed reorders itself by where the user is, how much time is left and how much can be spent, with no manual filtering |
| 2 | **Free time matching at u** — matches students with overlapping free gaps | Interviews 1 and 3, Situations 3.1–3.4 | GPS and geofencing to confirm presence on campus | Imported class schedule, interests and match history | Schedule intersection to detect gaps, matching weighted by interests and proximity | Notification fired when the gap starts and a compatible match is nearby, with no need to declare availability |
| 3 | **Parking lots** — predictive parking availability | Interviews 2 and 6, Situations 2.1–2.4 | GPS and accelerometer to infer arrival and departure | Historical occupancy per lot, time slot and weekday | Occupancy prediction over the historical patterns plus user reports | Availability forecast before the driver leaves home |
| 4 | **Content centralization** — cross-platform link organizer | Interview 5, Situations 5.1–5.4, Journey Map 2 | None. The context is digital consumption, not physical | Unified repository of saved links with source platform and date | Automatic classification by topic and detection of content never revisited | Organization without manual curation and reminders for pending content |

```mermaid
flowchart LR
  subgraph A["Free time ideas"]
    direction TB
    A1["Map of who is free now"]
    A2["Study buddy finder"]
    A3["Groups by building"]
    A4["Filter by major"]
    A5["See profile before accepting"]
    A6["Alert when the gap starts"]
  end

  subgraph B["Parking ideas"]
    direction TB
    B1["Live map of free spots"]
    B2["Book a spot ahead"]
    B3["Compare prices"]
    B4["Alert when one frees up"]
    B5["Carpool by schedule"]
    B6["Predict busy hours"]
  end

  subgraph C["Food ideas"]
    direction TB
    C1["Reviews with dish photos"]
    C2["Filter by budget"]
    C3["Feed of similar tastes"]
    C4["Friends reviews first"]
    C5["See menu and prices before"]
    C6["Only places that fit the gap"]
  end

  subgraph D["Content ideas"]
    direction TB
    D1["One save button"]
    D2["Search across apps"]
    D3["Remind me what I saved"]
    D4["Auto folders by topic"]
  end

  A --> S1["Free time matching at U"]
  B --> S2["Parking lots"]
  C --> S3["University Gastronomic offer"]
  D --> S4["Content centralization"]

  S1 --> L1["Sensors: GPS and geofencing<br>Storage: schedule and interests<br>Processing: match by gap and proximity"]
  S2 --> L2["Sensors: GPS and accelerometer<br>Storage: past occupancy<br>Processing: predict free spots"]
  S3 --> L3["Sensors: GPS<br>Storage: reviews prices and photos<br>Processing: rank by similar taste"]
  S4 --> L4["Sensors: none<br>Storage: saved links<br>Processing: sort by topic"]

  classDef a fill:#FFD9C7,stroke:#E5B9A2,color:#1A1A1A
  classDef b fill:#CDE9FF,stroke:#A5CBEA,color:#1A1A1A
  classDef c fill:#FFF3A8,stroke:#D8D08A,color:#1A1A1A
  classDef d fill:#DCD4FF,stroke:#B9AEE8,color:#1A1A1A
  classDef sol fill:#FFFFFF,stroke:#888,stroke-width:2px,color:#1A1A1A
  classDef lay fill:#F2F2EE,stroke:#CCC,color:#333

  class A1,A2,A3,A4,A5,A6 a
  class B1,B2,B3,B4,B5,B6 b
  class C1,C2,C3,C4,C5,C6 c
  class D1,D2,D3,D4 d
  class S1,S2,S3,S4 sol
  class L1,L2,L3,L4 lay
```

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



### Empathy Map 2: [Prospective User Type]
**Based on:** [Interview # / persona source]

| Quadrant | Answer |
|---|---|
| **Says** | [...] |
| **Thinks** | [...] |
| **Does** | [...] |
| **Feels** | [...] |
| **Pains** | [...] |
| **Gains** | [...] |

**Evidence:** [Empathy map screenshot](#)

### Empathy Map 3: [Prospective User Type, e.g. "Student with gaps between classes"]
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




### Persona 2: [Fictional name]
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