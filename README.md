# LinkedIn Post Performance Dashboard

A professional Power BI dashboard displaying real-time LinkedIn post engagement metrics and audience insights.

## 📊 Dashboard Overview

This Power BI dashboard provides comprehensive analytics for LinkedIn post performance, featuring KPI cards, engagement charts, and detailed audience insights.

### Features

- **Header Section** - Branded dashboard header with LinkedIn branding
- **4 KPI Cards** - Key metrics at a glance:
  - Impressions (67,537)
  - Members Reached (32,589)
  - Profile Views (205)
  - Followers Gained (12)
- **Engagement Quality Chart** - Interactive bar chart showing:
  - Reactions (301)
  - Comments (61)
  - Reposts (13)
  - Saves (777)
  - Sends (188)
- **Audience Insights Section** - Key demographic data:
  - Top Job Title: Head of R&D
  - Top Location: Tel Aviv-Yafo
  - Top Industry: Software Development
  - Link Clicks: 6

## 🛠️ Tools & Technologies

### Development Tools
- **VS Code** - Code editor with Power BI MCP extension
- **Power BI MCP** - Model Context Protocol for Power BI Desktop integration
- **Power BI Desktop** - Dashboard creation and measure development
- **DAX** - Data Analysis Expressions for measure calculations
- **HTML/CSS** - Inline styling for visual elements
- **Font Awesome 6.5.0** - Icon library (via CDN)

### Power BI Features Used
- **DAX Measures** - Formula-based calculations
- **HTML Content Visual** - Custom visual for rendering HTML/CSS content
- **CALCULATE & FILTER Functions** - Dynamic data filtering
- **String Formatting** - Formatted numbers and display values

### Color Palette
- Primary Blue: `#0A66C2` (LinkedIn Blue)
- Dark Blue: `#084a94` (Gradient)
- Background: `#f9fafb` (Light Gray)
- Light Blue: `#5B9FD4` (Chart Bars)
- Text: `#1f2937` (Dark Gray)
- Labels: `#6b7280` (Medium Gray)
- Icon Background: `#E8F0F8`

**Typography:**
- Uppercase labels with letter-spacing for professional appearance
- Font weights: 700 (titles), 600 (headers), 500 (labels)
- Consistent sizing across all sections

## 📐 Dashboard Layout

### Exact Dimensions & Positioning

| Component | X | Y | Width | Height |
|-----------|---|---|-------|--------|
| Header_HTML | 5px | 10px | 489px | 110px |
| Impressions_Card_HTML | 5px | 130px | 115px | 110px |
| Members_Reached_Card_HTML | 125px | 130px | 115px | 110px |
| Profile_Views_Card_HTML | 245px | 130px | 115px | 110px |
| Followers_Gained_Card_HTML | 365px | 130px | 115px | 110px |
| Engagement_Section_HTML | 5px | 260px | 489px | 240px |
| Audience_Insights_HTML | 5px | 520px | 489px | 140px |

**Page Settings:**
- Background Color: `#f8fafc`
- Max Width Constraint: 499px

## 🔧 Technical Specifications

### Data Source
- File: `C:\Users\kazor\Downloads\linkedin.pbix`
- Connection: Power BI Desktop (localhost:63961)

### Data Tables
1. **Post Performance (PERFORMANCE)** - Main metrics table
   - Column1: Metric labels
   - Column2: Metric values

2. **Comments Highlights Jan 18, 2026 to Jan 29, 2026**
   - Column2: Audience demographic data

3. **Reactions Highlights Jan 18, 2026 to Jan 29, 2026**
   - Engagement metrics

### DAX Measures

All measures use HTML-formatted strings with inline CSS styling.

#### KPI Cards (4 measures)
- `Impressions_Card_HTML`
- `Members_Reached_Card_HTML`
- `Profile_Views_Card_HTML`
- `Followers_Gained_Card_HTML`

Pattern:
```dax
CALCULATE(SUM('Post Performance (PERFORMANCE)'[Column2]), 
  FILTER('Post Performance (PERFORMANCE)', 
    'Post Performance (PERFORMANCE)'[Column1] = "Metric Name"))
```

#### Section Measures (3 measures)
- `Header_HTML` - Branded header with gradient background
- `Engagement_Section_HTML` - Dynamic bar chart with 5 metrics
- `Audience_Insights_HTML` - 4-column grid with audience data

### Styling Features

**Card Styling:**
- Background: Semi-transparent with light gray
- Border-left: 4px solid LinkedIn blue
- Icon boxes with light blue background (`#E8F0F8`)
- Subtle shadows for depth
- Rounded corners (4px radius)

**Chart Styling:**
- Gradient bars (#5B9FD4 → #4682B4)
- Dynamic height scaling based on max value
- Large bar width (70px) for emphasis
- Values displayed above bars
- Clean baseline without gridlines

**Typography:**
- All-caps labels with 0.4px letter-spacing
- Bold numbers (weight 700)
- Consistent color hierarchy

## 🚀 Implementation Steps

### Creating Measures (Using Power BI MCP in VS Code)

1. **Setup Power BI MCP Connection**
   - Open VS Code with Power BI Desktop running
   - Use Power BI MCP extension to connect to localhost:63961
   - Select the linkedin.pbix file for editing

2. **Create DAX Measures**
   - Used `mcp_powerbi-model_measure_operations` tool
   - Operation: Create/Update
   - All 7 measures created with HTML-formatted DAX expressions
   - Each measure returns a formatted HTML string with inline CSS styling

3. **Measures Created**
   - `Header_HTML` - Branded header with gradient
   - `Impressions_Card_HTML` - KPI card
   - `Members_Reached_Card_HTML` - KPI card
   - `Profile_Views_Card_HTML` - KPI card
   - `Followers_Gained_Card_HTML` - KPI card
   - `Engagement_Section_HTML` - Bar chart with 5 metrics
   - `Audience_Insights_HTML` - 4-column grid

### Adding Visuals to Dashboard

1. **Open Power BI Desktop**
   - File: `linkedin.pbix`
   - Location: `C:\Users\kazor\Downloads\`

2. **Create Page/Canvas**
   - Set background color to `#f8fafc`

3. **Install HTML Content Visual**
   - Click the **"..."** (three dots) at bottom right of Visualizations pane
   - Select **"Get more visuals"**
   - Search for **"HTML content"**
   - Install the HTML content visual from AppSource

4. **Add Header Visual**
   - Insert HTML content visual
   - Select measure: `Header_HTML`
   - Position: 5px, 10px
   - Size: 489×110px

5. **Add KPI Cards**
   - Insert 4 HTML content visuals (one for each KPI card)
   - Select measures: `Impressions_Card_HTML`, `Members_Reached_Card_HTML`, `Profile_Views_Card_HTML`, `Followers_Gained_Card_HTML`
   - Positions and sizes per layout table above

6. **Add Engagement Chart**
   - Insert HTML content visual
   - Select measure: `Engagement_Section_HTML`
   - Position: 5px, 260px
   - Size: 489×240px

7. **Add Audience Insights**
   - Insert HTML content visual
   - Select measure: `Audience_Insights_HTML`
   - Position: 5px, 520px
   - Size: 489×140px

## 📊 Data Notes

- Post Date: Jan 18, 2026
- Time: 18:35
- All metrics are live-calculated via DAX
- Engagement data pulls from multiple highlight tables

## 🎯 Key Metrics

**Impressions:** Total times the post was seen (67,537)

**Members Reached:** Unique profiles that saw the post (32,589)

**Profile Views:** Clicks to profile from post (205)

**Followers Gained:** New followers from this post (12)

**Engagement:**
- Reactions: 301 (46% of top metric)
- Comments: 61 (9%)
- Reposts: 13 (2%)
- Saves: 777 (reflective of value)
- Sends: 188 (27%)

## 🔄 Updates & Maintenance

All measures are formula-based and will update automatically when:
- Post Performance table is refreshed
- Comments/Reactions highlight tables are updated

No manual updates required after initial setup.

## 📝 Notes

- All styling is inline CSS within DAX measures
- Font Awesome 6.5.0 icons via CDN
- HTML rendering in Power BI visual elements
- Responsive bar heights maintain proportional display
- Maximum width constraint: 489px (Power BI limitation)

## 👤 Author

Created: January 30, 2026
Dashboard Style: Professional Corporate (Bass Dohmen inspired)

---

**For updates or modifications, edit the DAX measure expressions directly in Power BI.**
