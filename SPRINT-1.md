# MS3 — Full Deliverable Structure

## 1. Problem, Solution, Revenue Model & Value Proposition

**Problem.**
University students near Los Andes struggle to discover new places to eat that match their tastes and budget. Most rely on friend recommendations or Google Maps, which limits their exposure to more local places that they have never tried. This leads students to choose the same restaurants often, because trying somewhere unknown can be uncomfortable; the food might be disappointing or not worth the money. There is no reliable way to know whether a new place suits their preferences before experimenting.

**Solution.**
A mobile app that recommends nearby restaurants and food spots based on the tastes of other students with similar preferences. Instead of relying on word of mouth, the app surfaces personalized recommendations with key details (price range, cuisine, distance from campus), reducing the uncertainty that keeps students defaulting to familiar options. By continuously learning from what similar users rate and revisit, the app helps students explore new places with more confidence.

**Revenue model.**
[...]
**Value proposition.**
[...]

---

## 2. PAS Hypotheses
| # | Problem | Alternative (what they do today) | Solution (proposed feature) |
|---|---|---|---|
| 1 | I need a way to quickly find a restaurant near the university that matches my budget, available time, and food preferences without risking money on a place I may not like. | I usually ask my friends for recommendations, search Google Maps, TikTok or Instagram, compare different reviews and menus, or simply return to a restaurant I already know. | A personalized food discovery feed that recommends nearby restaurants based on the student’s location, available time, budget, and taste profile. |
| 2 | I need a way to know which restaurants near the university have good vegetarian meals before I spend time going there or paying for food. | I check restaurant menus, search vegetarian options on Google Maps or social media, read reviews to see if anyone mentions vegetarian dishes, ask friends, or keep returning to the same restaurants that I already know have something I can eat. | Personalized recommendations based on dietary preference, price, distance and reviews |
| 3 | Students don't trust unfamiliar restaurants enough to try them, fearing wasted money on food they won't like . | They ask friends for recommendations or scroll TikTok before deciding | A taste-match feed that surfaces places validated by students with a similar taste, replacing word-of-mouth/TikTok search with systematic, personalized trust signals. |
| 4 | Students know places exist near campus but never visit them because awareness alone doesn't motivate exploration. | They keep returning to the same familiar spots unless a friend explicitly pushes them to try somewhere new. | A "hidden gems near you" ranking that resurfaces unexplored but taste-matched places already known to exist, nudging exploration with low-risk framing. |
| 5 | Students with short class gaps can't afford to spend their limited free time traveling far or waiting long for food. | They default to whatever is closest or fastest, even if it's not what they actually want. | A time-and-proximity-aware sort that reorders the feed automatically by how much time is left and walking distance, with no manual filtering needed. |
| 6 | Students with dietary restrictions can't tell which restaurants genuinely accommodate their needs, since menus rarely list this clearly. | They rely on trial and error or stick to a small set of "safe" restaurants they've already vetted themselves. | Crowdsourced dietary tags (vegetarian, gluten-free, etc.) submitted by other students, shown directly on each recommendation card. |
| 7 | Gastronomic enthusiasts feel overwhelmed by the sheer number of choices and lack a reliable way to filter for genuinely good, personally-relevant options. | They dig manually through reviews and social media, hoping to find "hidden gems" worth recommending to friends. | A ranked discovery feed driven by collaborative filtering on ratings and reported prices, so high-affinity matches rise to the top without manual digging. |
| 8 | Students who want to eat socially have no easy way to know where other students with similar tastes are eating or would want to go together. | They coordinate informally by asking around or defaulting to whoever's already nearby, regardless of taste fit. | Taste-matched place suggestions that double as a shared reference point — surfacing where "students like you" are eating, making it easier to propose a place together. |
| 9 | Students feel their decision is essentially a financial gamble because generic star ratings and Google reviews don't resolve real uncertainty about value for money (Problem Selected, Solution Description). | They stick to known places to avoid the risk of "wasting" a meal's budget on a disappointing new spot. | Replace star ratings with a taste-similarity score plus visual context (photos, price, cuisine, distance) from students with matching preferences, turning an uncertain gamble into an informed choice. |
| 10 |	Students who find a new place they like have no easy way to remember it or return to it later, so the discovery gets lost. | They mentally note the place or take a photo, but often forget the name or location by the time they want to return. |A "save for later" list within the app that lets students bookmark discovered places and revisit them when planning their next meal. |
| 11 |	Students new to the university (freshmen, exchange students) have no basic understanding of what the local restaurants offer and feel lost compared to others who already know the area. They might miss out on more local restaurants and end up going to chains or big restaurants more often | They ask upperclassmen/people from their classes, or wander around campus trying to notice restaurants that seem welcoming based on what they can see. | An onboarding taste quiz that builds an initial preference profile from day one, so new students get relevant recommendations immediately instead of starting from zero. |
| 12 | 	Students can't tell whether a recommended restaurant is currently a good option (crowded, temporarily closed, price changed) versus how it was when others reviewed it. | They walk to the restaurant and find out in person, sometimes wasting a trip or waiting in line and wasting time on a tight time gap. | Real-time or recently-updated status indicators (busy/quiet, open/closed, updated price range) sourced from recent visits by other students. |


---

## 3. Context Canvas
[Fields per MS3-O1 template]

---

## 4. Personas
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
## Persona 4: Mariana Torrez
<img width="1000" height="1074" alt="AnalyticPersona drawio" src="https://github.com/user-attachments/assets/59cb9c0e-a533-41e2-9a09-37f2f2bba6b6" />

**Credits:** The photograph of the fictional person was generated using artificial intelligence with ChatGPT. The rest of the content was created by the team.

---

## 5. Empathy Maps (4 minimum)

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

<img width="470" height="395" alt="image" src="https://github.com/user-attachments/assets/c27352f8-fd3a-4b28-a49a-fdc40e655dd3" />

A student who wants to find new places and have constant assurance that no money will go to waste when looking for them, also someone that wants to find people with similar tastes and interests to be sure they will like it.

### Empathy Map 4: Student with limited time

<img width="758" height="829" alt="image" src="https://github.com/user-attachments/assets/de762af5-0af5-451d-8c82-6dbdca8d309f" />
 
This is a students who have limited time cause the lunch time is between classes, he would like to know new places which could be practical and easy to get close to his classes.


### Empathy Map 5: the student who wants to socialize while eat


<img width="776" height="802" alt="image" src="https://github.com/user-attachments/assets/8f9316e3-f074-4882-9ad7-3a2920a023ae" />

this is the case of a person who likes to socialized while eating cause he believes ist a great time to have a conversation and to get to know them.


## 6. Business Questions (14 total)
---
| # | Problem | Alternative (what they do today) | Solution (proposed feature) |
|---|---|---|---|
| 1 | I need a way to quickly find a restaurant near the university that matches my budget, available time, and food preferences without risking money on a place I may not like. | I usually ask my friends for recommendations, search Google Maps, TikTok or Instagram, compare different reviews and menus, or simply return to a restaurant I already know. | A personalized food discovery feed that recommends nearby restaurants based on the student’s location, available time, budget, and taste profile. |
| 2 | I need a way to know which restaurants near the university have good vegetarian meals before I spend time going there or paying for food. | I check restaurant menus, search vegetarian options on Google Maps or social media, read reviews to see if anyone mentions vegetarian dishes, ask friends, or keep returning to the same restaurants that I already know have something I can eat. | Personalized recommendations based on dietary preference, price, distance and reviews |
| 3 | Students don't trust unfamiliar restaurants enough to try them, fearing wasted money on food they won't like . | They ask friends for recommendations or scroll TikTok before deciding | A taste-match feed that surfaces places validated by students with a similar taste, replacing word-of-mouth/TikTok search with systematic, personalized trust signals. |
| 4 | Students know places exist near campus but never visit them because awareness alone doesn't motivate exploration. | They keep returning to the same familiar spots unless a friend explicitly pushes them to try somewhere new. | A "hidden gems near you" ranking that resurfaces unexplored but taste-matched places already known to exist, nudging exploration with low-risk framing. |
| 5 | Students with short class gaps can't afford to spend their limited free time traveling far or waiting long for food. | They default to whatever is closest or fastest, even if it's not what they actually want. | A time-and-proximity-aware sort that reorders the feed automatically by how much time is left and walking distance, with no manual filtering needed. |
| 6 | Students with dietary restrictions can't tell which restaurants genuinely accommodate their needs, since menus rarely list this clearly. | They rely on trial and error or stick to a small set of "safe" restaurants they've already vetted themselves. | Crowdsourced dietary tags (vegetarian, gluten-free, etc.) submitted by other students, shown directly on each recommendation card. |
| 7 | Gastronomic enthusiasts feel overwhelmed by the sheer number of choices and lack a reliable way to filter for genuinely good, personally-relevant options. | They dig manually through reviews and social media, hoping to find "hidden gems" worth recommending to friends. | A ranked discovery feed driven by collaborative filtering on ratings and reported prices, so high-affinity matches rise to the top without manual digging. |
| 8 | Students who want to eat socially have no easy way to know where other students with similar tastes are eating or would want to go together. | They coordinate informally by asking around or defaulting to whoever's already nearby, regardless of taste fit. | Taste-matched place suggestions that double as a shared reference point — surfacing where "students like you" are eating, making it easier to propose a place together. |
| 9 | Students feel their decision is essentially a financial gamble because generic star ratings and Google reviews don't resolve real uncertainty about value for money (Problem Selected, Solution Description). | They stick to known places to avoid the risk of "wasting" a meal's budget on a disappointing new spot. | Replace star ratings with a taste-similarity score plus visual context (photos, price, cuisine, distance) from students with matching preferences, turning an uncertain gamble into an informed choice. |
| 10 |	Students who find a new place they like have no easy way to remember it or return to it later, so the discovery gets lost. | They mentally note the place or take a photo, but often forget the name or location by the time they want to return. |A "save for later" list within the app that lets students bookmark discovered places and revisit them when planning their next meal. |
| 11 |	Students new to the university (freshmen, exchange students) have no basic understanding of what the local restaurants offer and feel lost compared to others who already know the area. They might miss out on more local restaurants and end up going to chains or big restaurants more often | They ask upperclassmen/people from their classes, or wander around campus trying to notice restaurants that seem welcoming based on what they can see. | An onboarding taste quiz that builds an initial preference profile from day one, so new students get relevant recommendations immediately instead of starting from zero. |
| 12 | 	Students can't tell whether a recommended restaurant is currently a good option (crowded, temporarily closed, price changed) versus how it was when others reviewed it. | They walk to the restaurant and find out in person, sometimes wasting a trip or waiting in line and wasting time on a tight time gap. | Real-time or recently-updated status indicators (busy/quiet, open/closed, updated price range) sourced from recent visits by other students.|
| Type 5 | 13 | |
| Type 5 | 14 | |

---
## 7. VD Map (Value–Data Map)

```mermaid
flowchart LR
  SENS[("Device GPS")]
  DB1[("Users_DB")]
  DB2[("Restaurants_DB")]
  DB3[("Interactions_Logs")]
  EXT[("Public place data")]

  EXT -.-> DB2

  A1(("Load time filter<br>and percentage<br>by device and OS"))
  A2(("Distance, rating<br>and exclusion of<br>visited places"))
  A3(("Latest wait time<br>per restaurant"))
  A4(("Open now and<br>under 15 min walk<br>on favorites"))
  A5(("Compatibility score<br>and wait time<br>ranking"))
  A6(("Monthly count of<br>users adding<br>favorites"))
  A7(("Monthly ratio of<br>visits with comment<br>interaction"))
  A8(("Monthly conversion<br>from recommendation<br>to visit"))
  A9(("Grouping of views<br>and searches<br>by hour"))
  A10(("Correlation of crashes<br>and published reviews<br>by screen state"))

  V1["Stacked bar chart<br>by device and OS"]
  V2["In app ranked list<br>with map pins"]
  V3["Wait time badge on<br>the restaurant card"]
  V4["In app map of open<br>favorites nearby"]
  V5["In app sorted list<br>with a match score"]
  V6["Monthly KPI card<br>and trend line"]
  V7["Monthly percentage<br>line chart"]
  V8["Monthly KPI card<br>and funnel"]
  V9["Heat map of hours<br>against restaurants"]
  V10["Scatter plot plus<br>bar chart of crash<br>screens"]

  Q1(["Type 1<br>Q1 Percentage of restaurant page<br>loads over 3 seconds by device and OS"])
  Q2(["Type 2<br>Q2 Nearest highest rated restaurants<br>the user has not tried"])
  Q3(["Type 2<br>Q3 Last reported waiting time<br>for each restaurant"])
  Q4(["Type 2<br>Q4 Favorites open now within<br>a 15 minute walk"])
  Q5(["Type 2<br>Q5 Lowest waiting times with highest<br>compatibility with preferences"])
  Q6(["Type 3<br>Q6 Active users adding favorites<br>each month"])
  Q7(["Type 3<br>Q7 Percentage of visits with a<br>comment interaction each month"])
  Q8(["Type 3<br>Q8 Rate of visits driven by<br>compatibility recommendations"])
  Q9(["Type 4<br>Q9 Restaurants with most views<br>and searches per hour"])
  Q10(["Type *<br>Q10 Effect of crashes during review<br>submission on published reviews"])

  DB3 --> A1 --> V1 --> Q1
  SENS --> A2
  DB1 --> A2
  DB2 --> A2
  A2 --> V2 --> Q2
  DB3 --> A3 --> V3 --> Q3
  SENS --> A4
  DB1 --> A4
  DB2 --> A4
  A4 --> V4 --> Q4
  DB1 --> A5
  DB2 --> A5
  DB3 --> A5
  A5 --> V5 --> Q5
  DB1 --> A6
  DB3 --> A6
  A6 --> V6 --> Q6
  DB3 --> A7 --> V7 --> Q7
  DB1 --> A8
  DB3 --> A8
  A8 --> V8 --> Q8
  DB2 --> A9
  DB3 --> A9
  A9 --> V9 --> Q9
  DB3 --> A10 --> V10 --> Q10

  classDef data fill:#FFFFFF,stroke:#333,stroke-width:2px,color:#111
  classDef agg fill:#F2F2EE,stroke:#777,color:#111
  classDef viz fill:#FFFFFF,stroke:#555,color:#111
  classDef t1 fill:#FFF3A8,stroke:#D8D08A,color:#111
  classDef t2 fill:#CDE9FF,stroke:#A5CBEA,color:#111
  classDef t3 fill:#CFEBD4,stroke:#A3CDAA,color:#111
  classDef t4 fill:#FFD9C7,stroke:#E5B9A2,color:#111
  classDef ts fill:#DCD4FF,stroke:#B9AEE8,color:#111

  class SENS,DB1,DB2,DB3,EXT data
  class A1,A2,A3,A4,A5,A6,A7,A8,A9,A10 agg
  class V1,V2,V3,V4,V5,V6,V7,V8,V9,V10 viz
  class Q1 t1
  class Q2,Q3,Q4,Q5 t2
  class Q6,Q7,Q8 t3
  class Q9 t4
  class Q10 ts
```

**Legend.** Cylinders are data sources, circles are aggregation nodes, rectangles are visualizations and clouds are business questions, coloured by type. The dotted line marks data the team does not hold yet.



---

## 8. Functional Scenarios (12 minimum)
| # | User Action | System Response | Execution Context |
|---|---|---|---|
| 1 | | | |
...
| 12 | | | |

---

## 9. Quality Scenarios (12 minimum)
| # | Scenario Name | Quality Attribute | App Status & Context | Change in Context | System Reaction |
|---|---|---|---|---|---|
| 1 | | | | | |
...
| 12 | | | | | |