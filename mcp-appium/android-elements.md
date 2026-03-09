# ScriptLab Android App - Element Analysis Documentation

## Overview

This document contains a comprehensive analysis of UI elements and selectors for the ScriptLab Android application, captured using Appium MCP Server on March 8, 2026.

**Device Information:**

- Device: sdk_gphone64_arm64
- Android Version: 13.0 (API 33)
- Package Name: com.scriptlab
- Screen Resolution: 1080 x 1920

---

## 1. Login Screen Elements

### Screen Description

The login screen is the initial authentication screen that appears when the app is launched. It features a clean, centered design with credential hints and input fields.

### Element Table

| Element Name           | Selector Type    | Selector Value                 | Element Type | Bounds               | Additional Properties                                                       |
| ---------------------- | ---------------- | ------------------------------ | ------------ | -------------------- | --------------------------------------------------------------------------- |
| Logo Image             | accessibility id | Logo Image                     | ImageView    | [435,216][645,426]   | Displayed at top center                                                     |
| App Title              | resource-id      | testIDUserName                 | TextView     | [334,531][746,660]   | Text: "ScriptLab"                                                           |
| Subtitle               | text             | Mobile Test Automation         | TextView     | [282,675][797,740]   | Descriptive text below title                                                |
| Credentials Label      | text             | Use credentials:               | TextView     | [147,902][933,959]   | Instructions header                                                         |
| Username Hint Text     | text             | Username: scriptlab            | TextView     | [171,971][933,1024]  | Displays example username                                                   |
| Password Hint Text     | text             | Password: scriptlab123         | TextView     | [171,1024][933,1077] | Displays example password                                                   |
| Username Input Field   | accessibility id | User Name Input Field          | EditText     | [105,1224][975,1344] | resource-id: testIDUserName, input-type: 524289, hint: "Username"           |
| Password Input Field   | accessibility id | Password Input Field           | EditText     | [105,1404][975,1524] | resource-id: Password, password: true, input-type: 524417, hint: "Password" |
| Login Button           | accessibility id | Login Button                   | ViewGroup    | [105,1584][975,1704] | resource-id: testIDLoginButton, clickable: true                             |
| Login Button Text      | text             | Login                          | TextView     | [480,1614][600,1674] | Child of Login Button                                                       |
| Sign In Form Container | accessibility id | SignInForm Accessibility Label | ViewGroup    | [0,72][1080,1848]    | resource-id: SignInForm, Main container                                     |

### Observations

- All input fields have proper accessibility labels
- Password field has `password="true"` attribute for secure input
- Login button is a ViewGroup containing a TextView
- Credentials are displayed on screen for user convenience
- Form is scrollable if keyboard is displayed

---

## 2. Home Screen Elements

### Screen Description

The home screen displays a personalized welcome message, app overview, statistics cards showing user progress, and a bottom navigation bar for accessing different sections of the app.

### Element Table

| Element Name         | Selector Type | Selector Value                                                                 | Element Type | Bounds                | Additional Properties    |
| -------------------- | ------------- | ------------------------------------------------------------------------------ | ------------ | --------------------- | ------------------------ |
| Welcome Text         | text          | Welcome Back!                                                                  | TextView     | [60,132][558,229]     | Large title text         |
| Username Display     | text          | scriptlab                                                                      | TextView     | [60,241][558,306]     | Shows logged-in username |
| App Logo             | class         | ImageView                                                                      | ImageView    | [420,489][660,729]    | Centered app icon        |
| App Title            | text          | ScriptLab Mobile                                                               | TextView     | [220,777][859,889]    | Main heading             |
| Subtitle             | text          | Master Mobile Test Automation                                                  | TextView     | [200,901][880,966]    | App tagline              |
| Description          | text          | Practice with real-world scenarios, learn from experts, and challenge yourself | TextView     | [120,1002][960,1122]  | App description          |
| Practice Stat Card   | resource-id   | stat-practice                                                                  | ViewGroup    | [60,1254][364,1635]   | clickable: false         |
| Practice Icon        | text          | 📝                                                                             | TextView     | [167,1305][257,1402]  | Emoji icon               |
| Practice Count       | text          | 6                                                                              | TextView     | [191,1426][232,1523]  | Number of items          |
| Practice Label       | text          | Practice                                                                       | TextView     | [145,1535][278,1584]  | Card label               |
| Challenges Stat Card | resource-id   | stat-challenges                                                                | ViewGroup    | [388,1254][692,1635]  | clickable: false         |
| Challenges Icon      | text          | 🏆                                                                             | TextView     | [495,1305][585,1402]  | Emoji icon               |
| Challenges Count     | text          | 4                                                                              | TextView     | [519,1426][560,1523]  | Number of items          |
| Challenges Label     | text          | Challenges                                                                     | TextView     | [451,1535][629,1584]  | Card label               |
| Courses Stat Card    | resource-id   | stat-courses                                                                   | ViewGroup    | [716,1254][1020,1635] | clickable: false         |
| Courses Icon         | text          | 📚                                                                             | TextView     | [823,1305][913,1402]  | Emoji icon               |
| Courses Count        | text          | 3                                                                              | TextView     | [847,1426][888,1523]  | Number of items          |
| Courses Label        | text          | Courses                                                                        | TextView     | [801,1535][935,1584]  | Card label               |

### Bottom Navigation Bar

| Element Name     | Selector Type    | Selector Value | Element Type | Bounds                | Additional Properties |
| ---------------- | ---------------- | -------------- | ------------ | --------------------- | --------------------- |
| Home Tab         | accessibility id | 🏠, Home       | View         | [0,1704][216,1848]    | selected: true        |
| Home Icon        | text             | 🏠             | TextView     | [63,1707][153,1804]   | Emoji icon            |
| Home Label       | text             | Home           | TextView     | [68,1807][148,1848]   | Tab label             |
| Practice Tab     | accessibility id | 🎯, Practice   | View         | [216,1704][432,1848]  | clickable: true       |
| Practice Icon    | text             | 🎯             | TextView     | [279,1707][369,1804]  | Emoji icon            |
| Practice Label   | text             | Practice       | TextView     | [269,1807][379,1848]  | Tab label             |
| Challenges Tab   | accessibility id | 🏆, Challenges | View         | [432,1704][648,1848]  | clickable: true       |
| Challenges Icon  | text             | 🏆             | TextView     | [495,1707][585,1804]  | Emoji icon            |
| Challenges Label | text             | Challenges     | TextView     | [466,1807][614,1848]  | Tab label             |
| Learn Tab        | accessibility id | 📚, Learn      | View         | [648,1704][864,1848]  | clickable: true       |
| Learn Icon       | text             | 📚             | TextView     | [711,1707][801,1804]  | Emoji icon            |
| Learn Label      | text             | Learn          | TextView     | [718,1807][793,1848]  | Tab label             |
| More Tab         | accessibility id | ⋯, More        | View         | [864,1704][1080,1848] | clickable: true       |
| More Icon        | text             | ⋯              | TextView     | [942,1706][1002,1805] | Three dots icon       |
| More Label       | text             | More           | TextView     | [937,1807][1006,1848] | Tab label             |

### Observations

- Bottom navigation uses emojis for visual appeal
- Statistics cards display user progress
- ScrollView container allows for content expansion
- Navigation tabs have clear accessibility labels

---

## 3. Practice Screen Elements

### Screen Description

The Practice screen displays a list of hands-on automation exercises categorized by topic. Each practice item is a clickable card that navigates to specific practice content.

### Element Table

| Element Name        | Selector Type    | Selector Value                 | Element Type | Bounds               | Additional Properties                        |
| ------------------- | ---------------- | ------------------------------ | ------------ | -------------------- | -------------------------------------------- |
| Screen Title        | text             | Practice                       | TextView     | [60,132][1020,229]   | Page header                                  |
| Screen Subtitle     | text             | Hands-on automation exercises  | TextView     | [60,241][1020,298]   | Description                                  |
| Forms & Inputs Card | accessibility id | Forms & Inputs practice option | ViewGroup    | [60,421][1020,659]   | resource-id: practiceItem-1, clickable: true |
| Forms Icon          | text             | 📝                             | TextView     | [123,491][213,588]   | Emoji icon                                   |
| Forms Title         | text             | Forms & Inputs                 | TextView     | [261,503][932,576]   | Card title                                   |
| Forms Arrow         | text             | ›                              | TextView     | [932,484][957,596]   | Navigation indicator                         |
| Shopping Cart Card  | accessibility id | Shopping Cart practice option  | ViewGroup    | [60,695][1020,933]   | resource-id: practiceItem-2, clickable: true |
| Shopping Icon       | text             | 🛒                             | TextView     | [123,765][213,862]   | Emoji icon                                   |
| Shopping Title      | text             | Shopping Cart                  | TextView     | [261,777][932,850]   | Card title                                   |
| Shopping Arrow      | text             | ›                              | TextView     | [932,758][957,870]   | Navigation indicator                         |
| UI Components Card  | accessibility id | UI Components practice option  | ViewGroup    | [60,969][1020,1207]  | resource-id: practiceItem-3, clickable: true |
| UI Icon             | text             | 🎨                             | TextView     | [123,1039][213,1136] | Emoji icon                                   |
| UI Title            | text             | UI Components                  | TextView     | [261,1051][932,1124] | Card title                                   |
| UI Arrow            | text             | ›                              | TextView     | [932,1032][957,1144] | Navigation indicator                         |
| Swipe Card          | accessibility id | Swipe practice option          | ViewGroup    | [60,1243][1020,1481] | resource-id: practiceItem-4, clickable: true |
| Swipe Icon          | text             | 👆                             | TextView     | [123,1313][213,1410] | Emoji icon                                   |
| Swipe Title         | text             | Swipe                          | TextView     | [261,1325][932,1398] | Card title                                   |
| Swipe Arrow         | text             | ›                              | TextView     | [932,1306][957,1418] | Navigation indicator                         |
| Drag Card           | accessibility id | Drag practice option           | ViewGroup    | [60,1517][1020,1701] | resource-id: practiceItem-5, clickable: true |
| Drag Icon           | text             | ✋                             | TextView     | [123,1587][213,1684] | Emoji icon                                   |
| Drag Title          | text             | Drag                           | TextView     | [261,1599][932,1672] | Card title                                   |
| Drag Arrow          | text             | ›                              | TextView     | [932,1580][957,1692] | Navigation indicator                         |

### Observations

- All practice cards are interactive and clickable
- Each card has unique resource-id for test identification
- Accessibility labels include descriptive text
- ScrollView allows viewing all practice options
- Consistent card design pattern throughout

---

## 4. Navigation Patterns

### Bottom Navigation

The app uses a persistent bottom navigation bar visible across all main screens with 5 tabs:

1. **Home** - Dashboard and overview
2. **Practice** - Hands-on exercises
3. **Challenges** - Competitive challenges
4. **Learn** - Learning materials
5. **More** - Additional options

### Selector Strategies

**Recommended selector strategies in order of preference:**

1. **accessibility id** - Most reliable for test automation
2. **resource-id** - Good for uniquely identified elements
3. **text** - Useful for labels and static content
4. **class/bounds** - Last resort for generic elements

---

## 5. Common Patterns and Best Practices

### Element Identification

- **Input Fields**: Use accessibility id (e.g., "User Name Input Field")
- **Buttons**: Use accessibility id or resource-id (e.g., "Login Button", "testIDLoginButton")
- **Navigation Items**: Use accessibility id with emoji + text pattern (e.g., "🏠, Home")
- **List Items**: Use resource-id with item pattern (e.g., "practiceItem-1")

### Interaction Tips

1. **Text Input**: Target EditText elements by accessibility id
2. **Button Clicks**: Use ViewGroup accessibility id for button containers
3. **Navigation**: Target bottom nav by accessibility id
4. **Scrolling**: Use ScrollView class for scroll actions

### Element Properties to Consider

- **clickable**: Indicates if element accepts tap gestures
- **enabled**: Shows if element is interactive
- **focused**: Current focus state
- **displayed**: Visibility on screen
- **bounds**: Exact pixel coordinates for tap actions
- **password**: Indicates secure input field
- **selected**: Current selection state for navigation tabs

---

## 6. Test Automation Recommendations

### Page Object Model Structure

```
LoginPage
├── usernameField (accessibility id: "User Name Input Field")
├── passwordField (accessibility id: "Password Input Field")
└── loginButton (accessibility id: "Login Button")

HomePage
├── welcomeText (text: "Welcome Back!")
├── practiceCard (resource-id: "stat-practice")
├── challengesCard (resource-id: "stat-challenges")
├── coursesCard (resource-id: "stat-courses")
└── bottomNav
    ├── homeTab (accessibility id: "🏠, Home")
    ├── practiceTab (accessibility id: "🎯, Practice")
    ├── challengesTab (accessibility id: "🏆, Challenges")
    ├── learnTab (accessibility id: "📚, Learn")
    └── moreTab (accessibility id: "⋯, More")

PracticePage
├── formsCard (resource-id: "practiceItem-1")
├── shoppingCard (resource-id: "practiceItem-2")
├── uiCard (resource-id: "practiceItem-3")
├── swipeCard (resource-id: "practiceItem-4")
└── dragCard (resource-id: "practiceItem-5")
```

### Waits and Synchronization

- Use explicit waits for navigation transitions (2-3 seconds)
- Wait for keyboard dismissal before accessing bottom elements
- Verify element visibility before interaction

### Known Issues

1. **Keyboard Overlay**: Login button may be hidden when keyboard is active - dismiss keyboard first
2. **Metro Bundler**: App requires Metro server for development builds
3. **Element IDs**: Some element IDs may change between sessions - use accessibility id when possible

---

## 7. Summary

### Total Elements Analyzed

- **Login Screen**: 11 elements
- **Home Screen**: 24 elements (including navigation)
- **Practice Screen**: 17 elements
- **Navigation Bar**: 10 elements (reused across screens)

### Element Types Distribution

- **TextView**: ~45 elements
- **ViewGroup**: ~15 elements
- **EditText**: 2 elements
- **ImageView**: 2 elements
- **View**: 5 elements (navigation tabs)

### Locator Strategy Recommendations

1. **Primary**: accessibility id (most stable)
2. **Secondary**: resource-id (unique identifiers)
3. **Fallback**: text content (for static elements)
4. **Last Resort**: XPath/bounds (maintenance intensive)

---

**Document Generated**: March 8, 2026  
**Analysis Tool**: Appium MCP Server  
**Test Framework Compatibility**: WebdriverIO, Appium Java Client, Appium Python Client  
**Maintenance**: Update when app UI changes significantly
