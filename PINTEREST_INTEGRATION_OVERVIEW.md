# Pinterest Scraper Integration - Overview & Data Flow

## Table of Contents
1. [Integration Overview](#integration-overview)
2. [High-Level Architecture](#high-level-architecture)
3. [Data Flow](#data-flow)
4. [System Components](#system-components)
5. [Integration Points](#integration-points)
6. [Use Cases](#use-cases)
7. [Workflow Examples](#workflow-examples)
8. [User Experience](#user-experience)

---

## Integration Overview

### What This Integration Does

The Pinterest Scraper integration extends the TikTok Slides Generator to automatically create slides that **imitate visual styles** found on Pinterest. Instead of manually designing slide styles, users can:

1. **Scrape Pinterest pins** matching their aesthetic preferences
2. **Analyze visual styles** (colors, fonts, text positioning, layouts)
3. **Extract text content** from pins to use as captions
4. **Generate custom settings** that replicate Pinterest styles
5. **Create slides** that match the scraped aesthetic

### Why This Matters

**Problem Solved:**
- Manual style configuration is time-consuming
- Finding the right color schemes and layouts requires design expertise
- Keeping up with trending visual styles is difficult

**Value Proposition:**
- **Automated style discovery** - Find trending styles automatically
- **Competitive analysis** - Imitate successful competitor content
- **Brand consistency** - Maintain consistent aesthetics across campaigns
- **Speed** - Generate styled content in minutes, not hours

### Key Capabilities

1. **Style Imitation**
   - Color palette extraction
   - Font style approximation
   - Text positioning replication
   - Layout pattern matching

2. **Content Extraction**
   - Text overlay extraction from pins
   - Caption/description harvesting
   - Hashtag collection

3. **Automated Settings Generation**
   - Convert Pinterest styles to generator settings
   - Create custom templates from scraped data
   - Apply styles to existing content

---

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    User Interface Layer                          │
│                                                                   │
│  ┌──────────────────┐              ┌──────────────────────────┐ │
│  │  CLI Interface   │              │  Enhanced Streamlit UI   │ │
│  │  - Scrape        │              │  - Pinterest Search      │ │
│  │  - Analyze       │              │  - Style Preview         │ │
│  │  - Generate      │              │  - Import Styles         │ │
│  └──────────────────┘              └──────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│               Pinterest Integration Layer (NEW)                  │
│                                                                   │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │  Pinterest Manager (Orchestrator)                        │   │
│  │  - Coordinate scraping, analysis, style application      │   │
│  └──────────────────────────────────────────────────────────┘   │
│         │                 │                   │                  │
│         ▼                 ▼                   ▼                  │
│  ┌──────────┐    ┌───────────────┐    ┌────────────────┐      │
│  │ Pinterest│    │ Style         │    │ Settings       │      │
│  │ Scraper  │───▶│ Analyzer      │───▶│ Generator      │      │
│  │          │    │               │    │                │      │
│  │ - Fetch  │    │ - Colors      │    │ - Create JSON  │      │
│  │ - Parse  │    │ - Text props  │    │ - Validate     │      │
│  │ - Store  │    │ - Layout      │    │ - Apply        │      │
│  └──────────┘    └───────────────┘    └────────────────┘      │
│         │                                       │                │
│         ▼                                       ▼                │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │  Pinterest Cache (SQLite/JSON)                           │   │
│  │  - Raw pin data                                          │   │
│  │  - Analyzed styles                                       │   │
│  │  - Generated settings                                    │   │
│  └──────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│              Existing Slides Generator System                    │
│                                                                   │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │  SlideManager (Enhanced)                                 │   │
│  │  - Now accepts Pinterest-generated settings              │   │
│  └──────────────────────────────────────────────────────────┘   │
│         │                 │                   │                  │
│         ▼                 ▼                   ▼                  │
│  ┌──────────┐    ┌───────────────┐    ┌───────────┐           │
│  │ Content  │    │   Settings    │    │ Generator │           │
│  │ Handler  │    │   Manager     │    │           │           │
│  └──────────┘    └───────────────┘    └───────────┘           │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                     Rendering Layer                              │
│  Text Rendering with Pinterest-inspired styles                   │
└─────────────────────────────────────────────────────────────────┘
```

---

## Data Flow

### Complete Integration Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                    PHASE 1: DISCOVERY                            │
└─────────────────────────────────────────────────────────────────┘

User Input: Pinterest URL or Search Query
    │
    ▼
┌─────────────────────────────────────────┐
│ Pinterest Scraper                        │
│ - Fetch pins via API or web scraping    │
│ - Download images                        │
│ - Extract metadata (title, description)  │
│ - Collect engagement metrics             │
└─────────────────────────────────────────┘
    │
    ▼
Scraped Data:
├── Images (downloaded)
├── Metadata (JSON)
│   ├── pin_id
│   ├── title
│   ├── description
│   ├── image_url
│   ├── text_overlays
│   └── engagement_stats
└── Stored in cache


┌─────────────────────────────────────────────────────────────────┐
│                    PHASE 2: ANALYSIS                             │
└─────────────────────────────────────────────────────────────────┘

Scraped Images + Metadata
    │
    ▼
┌─────────────────────────────────────────┐
│ Style Analyzer                           │
│                                          │
│ 1. Color Analysis                        │
│    ├─> Extract dominant colors          │
│    ├─> Build color palettes             │
│    └─> Detect color relationships       │
│                                          │
│ 2. Text Detection & OCR                  │
│    ├─> Detect text regions              │
│    ├─> Extract text content             │
│    ├─> Analyze text positioning         │
│    └─> Estimate font properties         │
│                                          │
│ 3. Layout Analysis                       │
│    ├─> Detect text placement patterns   │
│    ├─> Calculate margins                │
│    ├─> Identify alignment               │
│    └─> Measure spacing                  │
│                                          │
│ 4. Style Classification                  │
│    ├─> Detect highlight boxes           │
│    ├─> Detect text outlines             │
│    └─> Classify text style type         │
└─────────────────────────────────────────┘
    │
    ▼
Style Profile (JSON):
├── colors:
│   ├── text_colors: ["#FFFFFF", "#000000"]
│   ├── background_colors: ["#FF5733", "#33FF57"]
│   └── outline_colors: ["#000000"]
├── text_properties:
│   ├── estimated_font_size: 72
│   ├── position: {"vertical": 0.75, "horizontal": 0.5}
│   ├── margins: {"top": 0.1, "bottom": 0.1, ...}
│   └── alignment: "center"
├── style_type: "highlight" or "plain"
└── text_content: ["Extracted text 1", "Extracted text 2"]


┌─────────────────────────────────────────────────────────────────┐
│                    PHASE 3: CONVERSION                           │
└─────────────────────────────────────────────────────────────────┘

Style Profile
    │
    ▼
┌─────────────────────────────────────────┐
│ Settings Generator                       │
│                                          │
│ 1. Map to existing settings schema       │
│    ├─> Convert colors to settings format│
│    ├─> Map positions to jitter ranges   │
│    └─> Convert margins to fractions     │
│                                          │
│ 2. Handle font mapping                   │
│    ├─> Match closest available font     │
│    └─> Adjust size for compatibility    │
│                                          │
│ 3. Generate multiple variations          │
│    ├─> Create color combinations        │
│    └─> Generate position variants       │
│                                          │
│ 4. Validate settings                     │
│    └─> Ensure schema compliance         │
└─────────────────────────────────────────┘
    │
    ▼
Generated Settings (settings.json):
{
  "base_settings": {
    "default_text_type": "highlight"
  },
  "text_settings": {
    "highlight": {
      "font_size": 72,
      "colors": [
        {"text": "#FFFFFF", "background": "#FF5733"},
        {"text": "#000000", "background": "#33FF57"}
      ],
      "position": {...},
      "margins": {...}
    }
  }
}


┌─────────────────────────────────────────────────────────────────┐
│                    PHASE 4: APPLICATION                          │
└─────────────────────────────────────────────────────────────────┘

Generated Settings + User Content
    │
    ▼
┌─────────────────────────────────────────┐
│ Settings Applicator                      │
│                                          │
│ Options:                                 │
│ 1. Apply to specific content type       │
│ 2. Apply to specific product group      │
│ 3. Apply to specific images             │
│ 4. Create new template                   │
│ 5. Merge with existing settings         │
└─────────────────────────────────────────┘
    │
    ▼
Updated metadata.json
    │
    ▼
┌─────────────────────────────────────────┐
│ Existing SlideManager.generate()        │
│ - Uses Pinterest-inspired settings      │
│ - Generates slides with scraped styles  │
└─────────────────────────────────────────┘
    │
    ▼
Output: Slides with Pinterest-inspired styling


┌─────────────────────────────────────────────────────────────────┐
│                    PHASE 5: REFINEMENT (Optional)                │
└─────────────────────────────────────────────────────────────────┘

Generated Slides
    │
    ▼
┌─────────────────────────────────────────┐
│ User Review via Interface                │
│ - Preview generated slides               │
│ - Compare to Pinterest pins              │
│ - Adjust settings if needed              │
│ - Regenerate with tweaks                 │
└─────────────────────────────────────────┘
    │
    ▼
Final Slides Ready for Upload
```

---

## System Components

### 1. Pinterest Manager (New)

**Purpose:** Orchestrates the entire Pinterest integration workflow.

**Responsibilities:**
- Coordinate scraping, analysis, and generation
- Manage Pinterest cache
- Handle error recovery and retries
- Provide unified API for Pinterest operations

**Key Methods:**
```python
class PinterestManager:
    def scrape(self, query: str, limit: int) -> List[Pin]
    def analyze_pins(self, pins: List[Pin]) -> List[StyleProfile]
    def generate_settings(self, profiles: List[StyleProfile]) -> Settings
    def apply_to_content(self, settings: Settings, content_type: str)
    def import_from_url(self, url: str) -> StyleProfile
```

### 2. Pinterest Scraper (New)

**Purpose:** Fetch pins from Pinterest.

**Methods:**
- API-based scraping (if available)
- Web scraping (if API unavailable)
- Image downloading
- Metadata extraction

**Output:** Raw pin data

### 3. Style Analyzer (New)

**Purpose:** Extract visual style properties from pins.

**Techniques:**
- Color extraction (color quantization, clustering)
- OCR for text detection (Tesseract, EasyOCR)
- Layout analysis (OpenCV, segmentation)
- Font property estimation

**Output:** Style profiles

### 4. Settings Generator (New)

**Purpose:** Convert style profiles to generator settings.

**Responsibilities:**
- Map Pinterest styles to settings schema
- Handle missing data with intelligent defaults
- Generate multiple color variations
- Validate output

**Output:** settings.json compatible with existing system

### 5. Enhanced Streamlit Interface (Modified)

**New Features:**
- Pinterest search panel
- Pin browsing and selection
- Side-by-side comparison (pin vs. generated slide)
- One-click style import
- Batch processing UI

### 6. Extended SlideManager (Modified)

**New Methods:**
```python
def import_pinterest_style(self, url: str, apply_to: str)
def scrape_and_generate(self, query: str, limit: int, apply_to: str)
def preview_pinterest_style(self, url: str) -> PreviewImage
```

---

## Integration Points

### Where Pinterest Integration Touches Existing System

#### 1. Settings Layer
**Integration Point:** `content_manager/settings/settings_handler.py`

**What Changes:**
- New method: `import_from_pinterest(style_profile)`
- New validation for auto-generated settings
- Support for multiple style profiles

**Data Flow:**
```
Pinterest Style Profile → Settings Generator → Settings Handler → metadata.json
```

#### 2. Content Loading
**Integration Point:** `main.py - SlideManager`

**What Changes:**
- New initialization option: `load_with_pinterest(path, pinterest_query)`
- Alternative workflow: scrape → analyze → apply → generate

**Data Flow:**
```
User Query → Pinterest Manager → Settings Application → Content Validation → Generation
```

#### 3. Template Management
**Integration Point:** `assets/templates/`

**What Changes:**
- New folder: `assets/templates/pinterest/`
- Auto-saved Pinterest-inspired templates
- Template metadata includes Pinterest source URL

**Data Flow:**
```
Analyzed Style → Generate Template → Save to pinterest/ → Available for reuse
```

#### 4. Streamlit Interface
**Integration Point:** `interface/main.py`

**What Changes:**
- New tab: "Pinterest Import"
- Enhanced settings editor with "Import from Pinterest" button
- Preview comparison view

**Data Flow:**
```
User Input → Pinterest Scraper → Style Display → User Selection → Apply to Content
```

#### 5. Metadata
**Integration Point:** `content_manager/metadata/metadata.py`

**What Changes:**
- New metadata field: `pinterest_source`
- Track which settings came from Pinterest
- Store original pin URL for reference

**Example:**
```json
{
  "images": {
    "image1.png": {
      "settings_source": "pinterest",
      "pinterest_source": {
        "url": "https://pinterest.com/pin/123456",
        "scraped_at": "2025-11-10T12:00:00Z",
        "style_profile_id": "abc123"
      }
    }
  }
}
```

---

## Use Cases

### Use Case 1: Competitor Analysis

**Scenario:** User wants to create slides similar to a competitor's successful Pinterest campaign.

**Workflow:**
1. User finds competitor's Pinterest board
2. User provides board URL to system
3. System scrapes top-performing pins
4. System analyzes styles (colors, layouts, text)
5. System generates settings matching the aesthetic
6. User applies to their content
7. System generates slides with similar look and feel

**Result:** Slides that match competitor's style but with user's own content and branding.

### Use Case 2: Trend Discovery

**Scenario:** User wants to use currently trending visual styles.

**Workflow:**
1. User searches: "beauty product slides 2025"
2. System scrapes top 50 recent pins
3. System identifies common style patterns
4. System generates "trending style" settings
5. User previews styles on their images
6. User selects favorite and generates

**Result:** On-trend slides without manual design work.

### Use Case 3: Brand Aesthetic Matching

**Scenario:** User has a Pinterest board representing their brand aesthetic.

**Workflow:**
1. User provides their own Pinterest board URL
2. System scrapes all pins from board
3. System extracts common color palette
4. System identifies consistent text positioning
5. System generates brand-consistent settings
6. User saves as brand template
7. User applies to all future content

**Result:** Consistent brand aesthetic across all generated slides.

### Use Case 4: A/B Testing Styles

**Scenario:** User wants to test multiple visual styles.

**Workflow:**
1. User scrapes 5 different pins with different styles
2. System generates 5 different settings profiles
3. User generates slide variations with each style
4. User posts all variations
5. User tracks performance
6. User identifies winning style

**Result:** Data-driven style selection.

### Use Case 5: Bulk Content Creation

**Scenario:** User needs 100 slides across multiple campaigns.

**Workflow:**
1. User scrapes Pinterest boards for different niches
2. System generates niche-specific styles
3. User assigns styles to content types
4. User runs bulk generation
5. System creates slides with appropriate niche styles

**Result:** Niche-appropriate slides at scale.

---

## Workflow Examples

### Workflow 1: Simple Import (Command Line)

```python
from main import SlideManager
from pinterest_integration.pinterest_manager import PinterestManager

# Initialize
manager = SlideManager()
manager.load("/path/to/content")

pinterest = PinterestManager()

# Import style from single pin
style = pinterest.import_from_url("https://pinterest.com/pin/123456")

# Apply to hook content type
pinterest.apply_style(
    style_profile=style,
    slide_manager=manager,
    content_type="hook"
)

# Generate
manager.generate(variations=3)
```

### Workflow 2: Search and Apply (Command Line)

```python
from main import SlideManager
from pinterest_integration.pinterest_manager import PinterestManager

manager = SlideManager()
manager.load("/path/to/content")

pinterest = PinterestManager()

# Search and scrape
pins = pinterest.scrape_search(
    query="minimalist product slides",
    limit=20
)

# Analyze all pins and get average style
style = pinterest.analyze_and_average(pins)

# Apply to all content types
pinterest.apply_style(
    style_profile=style,
    slide_manager=manager,
    content_type="all"
)

# Generate
manager.generate(variations=5)
```

### Workflow 3: Interactive (Streamlit Interface)

**User Experience:**
1. Open interface: `manager.open_interface()`
2. Navigate to "Pinterest Import" tab
3. Enter search query: "beauty product ads"
4. Browser displays grid of scraped pins
5. User selects 3 favorite pins
6. Click "Analyze Selected"
7. System shows extracted style properties
8. User adjusts if needed
9. Click "Apply to Content Type: hook"
10. Navigate to generation tab
11. Click "Generate"
12. View results

### Workflow 4: Batch Processing (Multiple Styles)

```python
from pinterest_integration.batch_processor import BatchProcessor

processor = BatchProcessor()

# Define multiple Pinterest sources
sources = [
    {"query": "minimalist ads", "content_type": "hook"},
    {"query": "bold colorful ads", "content_type": "filler"},
    {"query": "call to action buttons", "content_type": "cta"}
]

# Process all
processor.process_batch(
    sources=sources,
    content_path="/path/to/content",
    output_path="/path/to/output"
)

# Result: Each content type styled appropriately
```

### Workflow 5: Style Library Creation

```python
from pinterest_integration.pinterest_manager import PinterestManager

pinterest = PinterestManager()

# Scrape different aesthetic boards
minimalist = pinterest.scrape_board("https://pinterest.com/board/minimalist")
bold = pinterest.scrape_board("https://pinterest.com/board/bold")
vintage = pinterest.scrape_board("https://pinterest.com/board/vintage")

# Generate and save templates
pinterest.create_template_library([
    ("minimalist", minimalist),
    ("bold", bold),
    ("vintage", vintage)
])

# Result: Saved in assets/templates/pinterest/
# Can be reused without re-scraping
```

---

## User Experience

### Before Pinterest Integration

**Old Workflow:**
1. User manually browses Pinterest for inspiration
2. User manually notes colors, layouts, fonts
3. User manually creates settings JSON
4. User manually tests and adjusts
5. User generates slides
6. User repeats for each style

**Time:** Hours per style

**Skill Required:** Design knowledge, JSON editing, trial and error

### After Pinterest Integration

**New Workflow:**
1. User provides Pinterest URL or search query
2. System scrapes and analyzes automatically
3. System generates settings automatically
4. User previews and approves
5. System generates slides
6. Done

**Time:** Minutes per style

**Skill Required:** None - fully automated

### UI Mockup (Streamlit Interface)

```
┌────────────────────────────────────────────────────────────────┐
│  TikTok Slides Generator - Pinterest Integration               │
├────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Tabs: [Content] [Pinterest Import] [Settings] [Generate]      │
│                                                                 │
├────────────────────────────────────────────────────────────────┤
│  Pinterest Import Tab                                           │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐ │
│  │ Search Pinterest                                          │ │
│  │ [Search: "beauty product slides"          ] [Search]      │ │
│  │                                                            │ │
│  │ Or enter Pinterest URL:                                   │ │
│  │ [URL: https://pinterest.com/pin/...       ] [Import]      │ │
│  └──────────────────────────────────────────────────────────┘ │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐ │
│  │ Search Results (20 pins found)              [☑ Select All]│ │
│  │                                                            │ │
│  │  [✓] Pin 1        [✓] Pin 2        [ ] Pin 3             │ │
│  │  [Image]          [Image]          [Image]                │ │
│  │  Colors: ●●●      Colors: ●●●      Colors: ●●●           │ │
│  │  Style: Highlight Style: Plain     Style: Highlight       │ │
│  │                                                            │ │
│  │  [ ] Pin 4        [✓] Pin 5        [ ] Pin 6             │ │
│  │  [Image]          [Image]          [Image]                │ │
│  └──────────────────────────────────────────────────────────┘ │
│                                                                 │
│  [Analyze Selected (3 pins)]                                   │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐ │
│  │ Analyzed Style                                            │ │
│  │                                                            │ │
│  │ Color Palette:    ● ● ● ● ●                              │ │
│  │ Text Style:       Highlight with rounded corners          │ │
│  │ Font Size:        ~72px                                   │ │
│  │ Position:         Bottom center                           │ │
│  │ Margins:          5% all sides                            │ │
│  │                                                            │ │
│  │ Extracted Text:                                           │ │
│  │ - "Amazing Results"                                       │ │
│  │ - "Shop Now"                                              │ │
│  │ - "Limited Offer"                                         │ │
│  └──────────────────────────────────────────────────────────┘ │
│                                                                 │
│  Apply to: [Dropdown: hook ▼]  [Apply Style]                  │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐ │
│  │ Preview                                                   │ │
│  │                                                            │ │
│  │  Pinterest Pin          Your Slide                        │ │
│  │  [Original Image]       [Preview with your content]       │ │
│  │                                                            │ │
│  └──────────────────────────────────────────────────────────┘ │
│                                                                 │
│  [✓ Style applied successfully!]                               │
│  [Generate Slides →]                                           │
│                                                                 │
└────────────────────────────────────────────────────────────────┘
```

---

## Benefits Summary

### For Content Creators
✅ **Speed**: Minutes instead of hours for style design
✅ **Quality**: Professional-looking slides from proven Pinterest designs
✅ **Variety**: Easy access to unlimited style variations
✅ **Trends**: Stay current with trending visual styles

### For Marketers
✅ **Competitive Analysis**: Easily imitate successful competitor styles
✅ **A/B Testing**: Generate multiple style variations for testing
✅ **Scale**: Style hundreds of products consistently
✅ **ROI**: Reduce design costs while maintaining quality

### For Agencies
✅ **Client Matching**: Quickly match client brand aesthetics
✅ **Efficiency**: Service more clients in less time
✅ **Consistency**: Maintain visual consistency across campaigns
✅ **Flexibility**: Easy style switching between clients

---

## Next Steps

After understanding this overview, proceed to:
- **Technical Implementation Document** - For implementation details
- **API Documentation** - For developer integration
- **User Guide** - For end-user instructions

---

**Document Version:** 1.0
**Last Updated:** 2025-11-10
**Related Document:** PINTEREST_INTEGRATION_TECHNICAL.md
