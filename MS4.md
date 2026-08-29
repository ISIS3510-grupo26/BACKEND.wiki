
---

## 1. Problem & Solution Descriptions

**Problem.**
University students near Los Andes struggle to discover new places to eat that match their tastes and budget. Most rely on friend recommendations or Google Maps, which limits their exposure to more local places that they have never tried. This leads students to choose the same restaurants often, because trying somewhere unknown can be uncomfortable; the food might be disappointing or not worth the money. There is no reliable way to know whether a new place suits their preferences before experimenting.

**Solution.**
A mobile app that recommends nearby restaurants and food spots based on the tastes of other students with similar preferences. Instead of relying on word of mouth, the app surfaces personalized recommendations with key details (price range, cuisine, distance from campus), reducing the uncertainty that keeps students defaulting to familiar options. By continuously learning from what similar users rate and revisit, the app helps students explore new places with more confidence.

---

## 2. Analytics Persona

<img width="1000" height="1074" alt="AnalyticPersona drawio" src="https://github.com/user-attachments/assets/59cb9c0e-a533-41e2-9a09-37f2f2bba6b6" />

**Credits:** The photograph of the fictional person was generated using artificial intelligence with ChatGPT. The rest of the content was created by the team.

---

## 3. Problem–Alternative–Solution (PAS) Hypotheses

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

## 4. Context Canvas
<img width="1200" height="706" alt="Conext_Canvas drawio" src="https://github.com/user-attachments/assets/2c71fb81-e9b7-4396-b143-0ef7d54d3606" />


---

## 5. Business Questions

### **Type 1**
1. What is the percentage of restaurant page loads that take more than 3 seconds? By device an OS

### **Type 2**
2. What are the nearest restaurants with the highest average rating that the user hasn't tried yet?
3. What is the last reported waiting time for each restaurant?
4. Which restaurants in the user’s favorite list are open now and within a 15 minute walk?
5. Which restaurants have the lowest waiting times and highest compatibility with the user'spreferences?

### **Type 3**
6. How many active users add one or more restaurants to their favorites each month? 
7. What percentage of restaurant page visits include an interaction with the comments each month?
8. What is the rate of users that visit restaurants based on the app's compatibility recomendations each month?

### **Type 4**
9. Which restaurants receive the highest number of page views and searches during each hour?

### **Type \***
10. How does the number of app crashes during the restaurant review submission affect the number of reviews successfully published and what changes to the review submission feature should be prioritized based on this information?

---

## 6. VD Map (Value–Data Map)

