## Value Proposition


**What is the core value your solution delivers?**

CampusBites helps university students discover restaurants they are genuinely likely to enjoy, instead of simply showing the most popular places nearby.
The application reduces the uncertainty of trying a new restaurant by generating personalized recommendations based on students with similar tastes and characteristics. Factors such as faculty (since students from the same faculty tend to share similar class schedules, campus locations, and budget patterns, making their restaurant preferences more comparable), budget, dietary restrictions, and preferred cuisine are used to identify places that are more relevant to each user.
The core value is therefore not only restaurant discovery, but trusted and personalized discovery: helping students feel confident that a recommended place is worth their time and money because other students with similar preferences have already had positive experiences there.

### What makes it different from existing solutions?
| Existing Solution / Alternative | Limitation | How CampusBites is different |
|---|---|---|
| **Google Maps** | Primarily relies on general popularity, location, and ratings from a broad group of users whose preferences may be very different from those of university students. | CampusBites prioritizes recommendations based on similarity between students, considering factors such as taste, budget, dietary restrictions, preferred cuisine, and university context. |
| **TikTok / Instagram** | Restaurant discovery depends on viral or sponsored content, and users must manually determine whether a place actually matches their preferences, budget, or dietary needs. | CampusBites converts restaurant discovery into a personalized feed where recommendations are selected according to the individual student's profile rather than general popularity or social media trends. |
| **Recommendations from friends** | Recommendations can be trustworthy, but they are limited to the places a student's immediate social circle already knows and may not always match the student's specific preferences. | CampusBites extends the concept of word-of-mouth by using experiences from a broader university community while prioritizing students whose tastes and needs are similar to the user's. |

**One-sentence value proposition statement:**
CampusBites helps university students confidently discover new places to eat by recommending restaurants loved by students with similar tastes, budgets, dietary needs, and food preferences, instead of simply showing what is most popular.

---

## UI/UX Design

### (i) Colour Palette & Rationale

<img width="1024" height="350" alt="campusbites_final_palette" src="https://github.com/user-attachments/assets/050ba38d-017a-43b3-b7f1-078b63f4d611" />

| Color | Hex | Role | Why we chose it |
|---|---|---|---|
| **Soft Tomato** | #DD5E45 | Primary action color buttons, active tab, active filters, match badges, favorite icon | Promote appetite without being aggressive (we iterated away from a saturated pure orange/yellow and from an intense cherry red, since the app is used multiple times a day and needed to feel friendly, not urgent) |
| **Fresh Mint** | #4CAF7D | Confirmation color "saved" state, submitted review, unlocked badges | Used occasionally so confirmation never competes visually with the primary action color |
| **Cream** | #FFF8F0 | App-wide background | Warm, bright background instead of plain white, reinforcing a food/appetite feel rather than a clinical one |
| **Espresso** | #3A2A22 | All text and inactive icons | Warm near black that stays legible on the Cream background without feeling as harsh as pure black |


### (ii) Fonts

| Font | Use (headings / body / UI labels) | Rationale |
|---|---|---|
| **DM Sans** | Headings, screen titles and restaurant names | A geometric sans serif with open shapes and short ascenders, which keeps long restaurant names legible even when they wrap on a narrow card |
| **Work Sans** | Body text and UI labels: price, distance, wait time, match percentage, tab labels and filter chips | Designed for screen reading at small sizes, with wide apertures and clearly distinguishable numerals. Since most of our operational data is numeric, legibility of digits at small sizes was the deciding factor |

Two families, both sans serif. Sans serifs read better than serifs on small screens, where thin serifs break up at low sizes, and this matters for our user: a university student checking the app during a short gap between classes, who scans the interface rather than reads it. Splitting headings and operational data into two families lets the user tell at a glance what is a name and what is a number, without adding a third family and fragmenting the visual identity.

**Type hierarchy**

| Level | Font | Weight | Example in the app |
|---|---|---|---|
| Title | DM Sans | Bold | "Food near campus, matched to you", "Map", "Saved", "Profile" |
| Subtitle | DM Sans | Medium | Restaurant names on the cards, "Your favorite places" |
| Text | Work Sans | Regular | Price, distance, wait time, cuisine and description lines |
| UI label | Work Sans | Medium | Tab bar labels, filter chips, match badges |

Hierarchy is built with weight and size inside the two families, never by adding another typeface, and the same four levels are applied consistently across every screen.

### (iii) Icons & Images

To facilitate clear and consistent navigation we selected simple and recognizable icons that were outlined when inactive and filled in tomato when active. In the case of restaurant images we utilize food-related images that enable users to quickly identify the type of food without only relying on text. This keeps a simple visual interface so that users are able to identify information quickly without distraction of important details like match percentage, price, distance and rating.

### (iv) UI Prototype
This is the first prototype, to see if the colors, fond, icons and images do seem attractive and have a great relationship between them.
<img width="1024" height="512" alt="CampusBites-Sketch" src="https://github.com/user-attachments/assets/d09ba355-546c-4747-8cb5-45ddc97ded0e" />

[Figma](https://www.figma.com/design/2EelCafS7sNLTmTkKJbmDu/CampusBite?node-id=0-1&t=2wcog20p2YfZfZHW-1)

### (v) Navigational Patterns

GastroMatch's navigation patterns were designed around how students actually use their phones between classes; short, rushed sessions with little patience to dig through menus. For that reason, we prioritized flat navigation with direct access to the main sections and the fewest possible steps to reach what actually matters, where to eat, how much it costs, and how long it takes to get there.

We kept a bottom tab bar with four destinations (For You, Map, Saved, Profile), meaning flat navigation between sections of the same level of importance. We chose this pattern because with only four main sections, a side drawer isn't justified (drawers work better starting at five or more options), and because a tab bar keeps the options always visible and reachable with a single tap. This is key for a student who jumps in and out of the app quickly between classes, rather than browsing it leisurely.

Building on that base, the following patterns were defined:

| Pattern | Where it's used | Why |
|---|---|---|
| **Bottom Navigation** | Main navigation between **For You, Map, Saved, and Profile**. | Provides quick and direct access to the four main sections of the app without using a side drawer. |
| **Hierarchical Navigation** | From a restaurant card or map pin to the **Restaurant Details** screen. | Allows users to move from general information to more detailed information about a specific place. |
| **Back Navigation** | When returning from **Restaurant Details** or another secondary screen to the previous screen. | Uses the standard Android back button or gesture, following familiar platform conventions. |
| **Persistent Navigation** | The bottom navigation bar across the main sections of the app. | Allows users to switch between the main destinations without returning to the home screen first. |
| **Horizontal Scrolling** | The filter row in the **For You** screen. | Allows several filters to be displayed without taking too much vertical space, while keeping the user on the same screen. |