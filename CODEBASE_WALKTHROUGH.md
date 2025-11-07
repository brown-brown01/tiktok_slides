# TikTok Slides Generator - Complete Codebase Walkthrough

## Table of Contents
1. [Overview](#overview)
2. [System Architecture](#system-architecture)
3. [Project Structure](#project-structure)
4. [Core Concepts](#core-concepts)
5. [Data Flow](#data-flow)
6. [Module Breakdown](#module-breakdown)
7. [Usage Guide](#usage-guide)
8. [Configuration & Settings](#configuration--settings)
9. [Extension Guide](#extension-guide)

---

## Overview

**TikTok Slides Generator** is a Python application designed to automatically generate social media content slides (specifically optimized for TikTok format - 1080x1920px). It overlays text on product images with customizable styling, supporting batch generation of multiple variations of posts.

### Key Features
- **Automated slide generation** from CSV-based captions
- **Two text rendering styles**: Highlight (text with colored background boxes) and Plain (text with outline)
- **Product-based organization** with support for multiple content types
- **Interactive Streamlit interface** for visual management
- **Flexible settings hierarchy**: Default → Content-level → Product-level → Image-level
- **Duplicate prevention** for images within the same post
- **Batch generation** with multiple variations

### Technology Stack
- **Python 3.x**
- **PIL/Pillow** - Image processing and text rendering
- **Streamlit** - Interactive web interface
- **Pandas** - CSV data handling
- **Pytest** - Testing framework

---

## System Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     User Interface Layer                     │
│  ┌──────────────────┐              ┌──────────────────────┐ │
│  │  CLI Interface   │              │ Streamlit Interface  │ │
│  │  (main.py)       │              │ (interface/main.py)  │ │
│  └──────────────────┘              └──────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                   Business Logic Layer                       │
│  ┌──────────────────────────────────────────────────────┐   │
│  │         SlideManager (main.py)                       │   │
│  │  - Orchestrates all operations                       │   │
│  │  - Manages validation lifecycle                      │   │
│  └──────────────────────────────────────────────────────┘   │
│         │                 │                   │              │
│         ▼                 ▼                   ▼              │
│  ┌──────────┐    ┌───────────────┐    ┌───────────┐        │
│  │ Content  │    │   Settings    │    │ Generator │        │
│  │ Handler  │    │   Manager     │    │           │        │
│  └──────────┘    └───────────────┘    └───────────┘        │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                      Data Layer                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │ Metadata     │  │ Captions     │  │ Path         │      │
│  │ Manager      │  │ Validator    │  │ Handler      │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                     Rendering Layer                          │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  Text Rendering (text/generate_image.py)            │   │
│  │    ├── Highlight Text (highlight_text.py)           │   │
│  │    └── Plain Text (plain_text.py)                   │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    File System Layer                         │
│  Content Directory Structure                                 │
│  ├── captions.csv                                           │
│  ├── metadata.json                                          │
│  ├── [content_type]/                                        │
│  │   └── images...                                          │
│  └── output/                                                │
│      └── variation[N]/post[M]/[idx].png                     │
└─────────────────────────────────────────────────────────────┘
```

---

## Project Structure

```
tiktok_slides/
│
├── main.py                          # Entry point & SlideManager class
├── requirements.txt                 # Python dependencies
├── README.md                        # Basic project info
├── LICENSE                          # License file
│
├── assets/                          # Static assets
│   ├── fonts/
│   │   ├── tiktokfont.ttf          # Default TikTok-style font
│   │   └── montserratbold.ttf      # Alternative font
│   └── templates/
│       ├── default.json             # Default text style settings
│       ├── quick_highlight.json     # Highlight style preset
│       └── quick_plain.json         # Plain text preset
│
├── config/                          # Configuration utilities
│   ├── logging.py                   # Custom logging setup (TRACE level)
│   ├── settings_manager.py          # Settings coordination
│   ├── apply_settings.py            # Apply settings to metadata
│   └── content_loader.py            # Content loading helpers
│
├── content_manager/                 # Content validation & management
│   ├── __init__.py
│   ├── content_handler.py           # Main content orchestrator
│   ├── path_handler.py              # Validates directory structure
│   ├── captions.py                  # CSV captions handling
│   ├── validate_content.py          # Content validation logic
│   ├── strict_validator.py          # Base strict validation class
│   │
│   ├── metadata/                    # Metadata management subsystem
│   │   ├── __init__.py
│   │   ├── metadata.py              # Main metadata handler
│   │   ├── metadata_generator.py   # Generates new metadata
│   │   ├── metadata_validator.py   # Validates metadata structure
│   │   └── metadata_editor.py      # Edit metadata programmatically
│   │
│   └── settings/                    # Settings management subsystem
│       ├── settings_handler.py      # Settings CRUD operations
│       ├── settings_validator.py    # Validates settings schemas
│       ├── settings_constants.py    # Constants & valid values
│       └── backup_default_settings.json
│
├── generation/                      # Image generation engine
│   ├── __init__.py
│   └── generate.py                  # Generator class (main generation logic)
│
├── text/                            # Text rendering modules
│   ├── __init__.py
│   ├── generate_image.py            # Main image+text compositor
│   ├── highlight_text.py            # Highlight style renderer
│   └── plain_text.py                # Plain text w/ outline renderer
│
├── interface/                       # Streamlit web interface
│   ├── __init__.py
│   ├── main.py                      # Streamlit app entry point
│   ├── video_ideasnotes.py          # Ideas/notes component
│   └── components/
│       ├── __init__.py
│       ├── data_manager.py          # Metadata display component
│       ├── image_manager.py         # Image browsing component
│       ├── interface_settings_manager.py  # Settings editor component
│       └── top_bar_manager.py       # Top bar UI component
│
├── tools/                           # Utility scripts
│   ├── __init__.py
│   ├── tools.py                     # General utilities
│   ├── bulk_rename.py               # Bulk file renaming
│   ├── image_renaming.py            # Image-specific renaming
│   ├── generation_report.py         # Generation reporting decorator
│   ├── metadata_cleaning.py         # Clean/fix metadata
│   ├── product_to_image.py          # Product-image mapping tools
│   ├── slide_to_video.py            # Convert slides to video
│   └── toolsbook.ipynb              # Jupyter notebook for tools
│
├── tests/                           # Test suite
│   ├── __init__.py
│   ├── test_captions_validator.py
│   ├── test_metadata.py
│   ├── test_path_handler.py
│   ├── test_settings_handler.py
│   ├── test_settings_validation.py
│   ├── test_strict_validator.py
│   ├── test_utils.py
│   └── metadata_example.json
│
├── notebook.ipynb                   # Main exploration notebook
└── burner.ipynb                     # Experimental notebook
```

---

## Core Concepts

### 1. Content Types

**Content types** represent different phases or purposes of a slide in a post sequence.

**Examples:**
- `hook` - The attention-grabbing opening slide
- `filler` - Middle slides with supporting content
- `cta` - Call-to-action closing slide
- `product_showcase` - Product-specific slides

**Location:** Each content type has a corresponding folder in the content directory containing its images.

### 2. Products

**Products** are organizational categories for images, allowing you to group related content.

**Examples:**
- `skincare_product_a`
- `makeup_palette_b`
- `generic_background`

**Special Product: `all`**
- Refers to all products in a content type
- Useful in captions.csv for randomization
- Can be restricted with `prevent_duplicates` setting

### 3. Captions CSV

The `captions.csv` file defines the text content for generated slides.

**Structure:**
```csv
product_hook,hook,product_filler,filler,product_cta,cta
product_a,Amazing skin!,product_b,So smooth,all,Buy now!
product_b,Clear skin,all,Glowing results,product_a,Shop here
```

**Format Rules:**
- Headers must follow pattern: `product_[content_type],[content_type],...`
- Even columns specify which product images to use
- Odd columns specify the text to overlay
- Each row generates one "post" (a sequence of slides)

### 4. Metadata (metadata.json)

The `metadata.json` file is auto-generated and stores:
- Image inventory and properties
- Product assignments for each image
- Settings hierarchy (content-level, product-level, image-level)
- Structural metadata about content organization

**Key Sections:**
```json
{
  "content_types": ["hook", "filler", "cta"],
  "products": {
    "hook": [
      {"name": "product_a", "prevent_duplicates": true},
      {"name": "product_b", "prevent_duplicates": false}
    ]
  },
  "images": {
    "image1.png": {
      "product": "product_a",
      "settings_source": "default"  // default | content | product | custom
    }
  },
  "settings": {
    "hook": {
      "content": { /* style settings */ },
      "{product_a,product_b}": { /* shared settings for these products */ }
    }
  },
  "structure": {
    "hook": {
      "images": ["image1.png", "image2.png"]
    }
  }
}
```

### 5. Settings Hierarchy

Settings are resolved in this order (first match wins):

1. **Image-level** (custom) - Specific to one image
2. **Product-level** - Shared by images in a product group
3. **Content-level** - Shared by all images in a content type
4. **Default** - Fallback from `assets/templates/default.json`

**Settings Structure:**
```json
{
  "base_settings": {
    "default_text_type": "highlight"  // or "plain"
  },
  "text_settings": {
    "highlight": {
      "font_size": 70,
      "font": "assets.fonts.tiktokfont.ttf",
      "style_type": "corner_radius",
      "style_value": 20,
      "colors": [
        {"text": "#000000", "background": "#FFFFFF"},
        {"text": "#FFFFFF", "background": "#FF0000"}
      ],
      "position": {
        "vertical": [0.7, 0.8],          // Range for text position
        "horizontal": [0.45, 0.55],
        "vertical_jitter": 0.01,          // Random variation
        "horizontal_jitter": 0.02
      },
      "margins": {
        "top": 0.05,    // As fraction of image dimensions
        "bottom": 0.05,
        "left": 0.05,
        "right": 0.05
      }
    },
    "plain": {
      /* Similar structure with outline_width instead of corner_radius */
    }
  }
}
```

### 6. Text Types

**Highlight Text:**
- Text with a colored background box
- Rounded corners
- TikTok-style appearance
- Settings: `corner_radius`, `text_color`, `background_color`

**Plain Text:**
- Text with an outline/stroke
- No background
- Classic overlay style
- Settings: `outline_width`, `text_color`, `outline_color`

### 7. Duplicate Prevention

Control whether the same image can appear multiple times in one post:

```json
{
  "products": {
    "hook": [
      {
        "name": "product_a",
        "prevent_duplicates": true  // Same image won't repeat in one post
      }
    ]
  }
}
```

**Note:** When using `product="all"` in captions and `prevent_duplicates=true`, use the `allow_all_duplicates` flag in generation.

---

## Data Flow

### Flow 1: Content Loading & Validation

```
User calls load(path)
    │
    ├─> PathValidator.validate(path)
    │   ├─> Check directory exists & readable
    │   ├─> Check captions.csv exists
    │   └─> Return bool
    │
    ├─> CaptionsValidator.validate(captions.csv)
    │   ├─> Parse CSV headers
    │   ├─> Extract content_types and products
    │   ├─> Validate header format (product_X, X pairs)
    │   └─> Return (content_types, products)
    │
    ├─> PathValidator.folder_validation()
    │   ├─> Check folders exist for each content_type
    │   ├─> Warn about unexpected folders
    │   └─> Create missing folders if not strict
    │
    ├─> Metadata.load(content_types, products)
    │   ├─> If metadata.json exists:
    │   │   ├─> Load JSON
    │   │   ├─> MetadataValidator.validate()
    │   │   └─> Return validation result
    │   └─> Else:
    │       ├─> MetadataGenerator.generate()
    │       ├─> Scan images in content folders
    │       ├─> Assign default settings
    │       └─> Save to metadata.json
    │
    └─> CaptionsHelper.get_captions()
        ├─> Parse captions.csv
        └─> Return structured caption data
```

### Flow 2: Image Generation

```
User calls generate(variations=2)
    │
    ├─> Validate content (strict mode)
    │
    ├─> For each variation (1 to N):
    │   │
    │   └─> For each row in captions.csv (Post):
    │       │
    │       ├─> Create output/variation[N]/post[M]/
    │       │
    │       ├─> Initialize used_images tracker {}
    │       │
    │       └─> For each caption column (content piece):
    │           │
    │           ├─> Extract: content_type, product, text
    │           │
    │           ├─> Get available images:
    │           │   ├─> If product == "all":
    │           │   │   ├─> Collect from all products
    │           │   │   └─> Exclude prevent_duplicates products (unless allow_all_duplicates)
    │           │   └─> Else:
    │           │       ├─> Get images for specific product
    │           │       └─> Filter out used images if prevent_duplicates
    │           │
    │           ├─> Randomly select one image
    │           ├─> Track in used_images
    │           │
    │           ├─> Resolve settings hierarchy:
    │           │   └─> Get settings_source from metadata
    │           │       ├─> "custom" → use image's custom settings
    │           │       ├─> "product" → find product group settings
    │           │       ├─> "content" → use content-level settings
    │           │       └─> "default" → load default.json
    │           │
    │           ├─> Select random color scheme from settings
    │           │
    │           ├─> generate_image():
    │           │   ├─> Load base image
    │           │   ├─> Calculate margins & positions
    │           │   ├─> Route to text renderer:
    │           │   │   ├─> draw_highlight_image() OR
    │           │   │   └─> draw_plain_image()
    │           │   └─> Return composed image
    │           │
    │           └─> Save to: output/variation[N]/post[M]/[idx].png
    │
    └─> Return output path
```

### Flow 3: Text Rendering (Highlight Style)

```
generate_image(settings, text_type="highlight", ...)
    │
    ├─> Load base image with PIL
    ├─> Calculate pixel margins from fractional settings
    ├─> Apply position + jitter randomization
    ├─> Extract color scheme by index
    │
    └─> draw_highlight_image():
        │
        ├─> Create transparent RGBA layer
        ├─> Load font at specified size
        │
        ├─> draw_wrapped_text():
        │   ├─> Split text by \n (line breaks)
        │   ├─> For each paragraph:
        │   │   ├─> Split into words
        │   │   └─> Wrap to fit max_width
        │   │
        │   ├─> Calculate line positions (centered)
        │   │
        │   ├─> Draw rounded background boxes (bottom-to-top):
        │   │   └─> draw_rounded_rectangle() for each line
        │   │
        │   └─> Draw text (top-to-bottom)
        │
        └─> Alpha composite text layer onto base image
        └─> Return final image
```

---

## Module Breakdown

### 1. main.py - SlideManager

**Purpose:** Primary API for users. Orchestrates all operations.

**Key Methods:**

```python
class SlideManager:
    def __init__(self, log_level="INFO"):
        # Initializes content handler, settings, logger

    def load(self, path, strict=True, separator=",") -> bool:
        # Load and validate content directory
        # Returns True if valid, False otherwise

    def validate(self, strict=True) -> bool:
        # Re-validate current content
        # Shows all errors/warnings

    def open_interface(self):
        # Launch Streamlit interface via subprocess

    def generate(self, variations=2, allow_all_duplicates=False, output_path=None) -> str:
        # Generate slide images
        # Returns output path

    def print_content_structure(self, format="raw"):
        # Display content types and products
```

**Usage Example:**
```python
from main import SlideManager

manager = SlideManager(log_level="DEBUG")
if manager.load("/path/to/content"):
    manager.generate(variations=5)
```

---

### 2. content_manager/content_handler.py

**Purpose:** Coordinates all validation steps.

**Validation Pipeline:**
1. Path validation (directory exists, readable)
2. Captions validation (CSV format, headers)
3. Folder structure validation (content type folders)
4. Metadata loading/generation
5. Metadata validation

**Key Class:**
```python
class ContentHandler(StrictValidator):
    def validate(self, path, separator=",", strict=True) -> bool:
        # Runs full validation pipeline
        # Collects errors and warnings
        # Returns overall validation result
```

---

### 3. content_manager/captions.py

**Purpose:** Parse and validate captions.csv.

**Key Components:**

```python
class CaptionsValidator:
    def validate(self, path, separator=","):
        # Validates CSV structure
        # Extracts content_types and products
        # Returns (content_types, products)

class CaptionsHelper:
    @staticmethod
    def get_captions(path, content_types, products, separator=","):
        # Parses CSV into structured format
        # Returns: {"headers": [...], "captions": [[...]]}
```

**Validation Rules:**
- Must have even number of columns
- Headers must alternate: `product_[type]`, `[type]`
- Products must match defined products in metadata
- Rows must have correct number of columns

---

### 4. content_manager/metadata/metadata.py

**Purpose:** Main metadata management interface.

**Key Methods:**
```python
class Metadata:
    def load(self, content_types, products, strict=True) -> bool:
        # Load metadata.json or generate if missing

    def generate(self, content_types, products):
        # Create new metadata from scratch
        # Scans images, assigns defaults

    def save(self):
        # Write metadata.json to disk
```

**Related Classes:**
- `MetadataGenerator` - Creates metadata by scanning filesystem
- `MetadataValidator` - Validates metadata structure
- `MetadataEditor` - Provides editing API for metadata

---

### 5. generation/generate.py - Generator

**Purpose:** Core generation engine.

**Key Methods:**

```python
class Generator:
    def __init__(self, base_path, metadata, captions):
        # Initialize with validated data

    def generate(self, variations=2, allow_all_duplicates=False, output_path=None):
        # Main generation loop
        # Creates: output/variation[N]/post[M]/[idx].png

    def _generate_single_image(self, content_type, product, text, used_images, allow_all_duplicates):
        # Generate one slide image
        # Handles image selection, settings resolution, rendering

    def _get_available_images(self, content_type, product, used_images, allow_all_duplicates):
        # Get list of eligible images
        # Respects duplicate prevention

    def _should_prevent_duplicates(self, content_type, product):
        # Check if duplicates should be prevented

    def _get_image_settings(self, content_type, product, image_path):
        # Resolve settings hierarchy for image
```

**Output Structure:**
```
output/
├── variation1/
│   ├── post1/
│   │   ├── 1.png  # First slide
│   │   ├── 2.png  # Second slide
│   │   └── 3.png  # Third slide
│   └── post2/
│       ├── 1.png
│       └── 2.png
└── variation2/
    └── ...
```

---

### 6. text/generate_image.py

**Purpose:** Composite text onto images.

**Flow:**
1. Load base image
2. Calculate pixel margins from fractional settings
3. Apply position randomization (jitter)
4. Select color scheme
5. Route to appropriate text renderer
6. Return composed image

**Key Constants:**
```python
TEXT_RENDERERS = {
    "highlight": draw_highlight_image,
    "plain": draw_plain_image
}

COLOR_PARAM_MAPPING = {
    "highlight": {
        "text": "text_color",
        "background": "background_color"
    },
    "plain": {
        "text": "text_color",
        "outline": "outline_color"
    }
}
```

---

### 7. text/highlight_text.py

**Purpose:** Render highlight-style text.

**Key Functions:**

```python
def draw_highlight_image(image, width, height, text, font_size, font_path,
                        max_width, width_center_position, height_center_position,
                        corner_radius, text_color, background_color, margins):
    # Main entry point
    # Creates transparent layer, draws wrapped text with highlights

def draw_wrapped_text(draw, text, font, max_width, position, width,
                     text_color, background_color, highlight_padding, corner_radius):
    # Wraps text, calculates line positions
    # Draws rounded rectangles then text

def draw_rounded_rectangle(draw, xy, radius, fill):
    # Draws rounded rectangle using pieslices for corners
```

**Features:**
- Respects `\n` as hard line breaks
- Word wrapping within max_width
- Centered horizontally
- Rounded corners on highlight boxes

---

### 8. text/plain_text.py

**Purpose:** Render plain text with outline.

**Key Function:**

```python
def draw_plain_image(image, width, height, text, font_size, font_path,
                    max_width, width_center_position, height_center_position,
                    outline_width, text_color, outline_color, margins):
    # Upscales image 2x for quality
    # Draws outline by rendering text multiple times at offsets
    # Draws main text on top
    # Downscales back to original size
```

**Quality Enhancement:**
- Renders at 2x resolution
- Uses LANCZOS resampling
- Prevents jagged edges on text

---

### 9. interface/main.py

**Purpose:** Streamlit-based visual interface.

**Components:**
- `Interface` - Main app class
- `DataManager` - Display metadata and structure
- `ImageManager` - Browse images, view details
- `InterfaceSettingsManager` - Edit settings visually
- `TopBarManager` - Navigation and controls

**Launch:**
```python
manager = SlideManager()
manager.load("/path/to/content")
manager.open_interface()  # Opens in browser
```

**Interface Layout:**
```
┌──────────────────────────────────────────────────────┐
│              Top Bar (Controls)                      │
├───────────────┬─────────────────┬────────────────────┤
│   Metadata    │   Image View    │   Settings Editor  │
│   Display     │   & Navigation  │                    │
│               │                 │                    │
│ - Products    │  [Image]        │  - Font size       │
│ - Content     │                 │  - Colors          │
│   types       │  ◄ Prev  Next ► │  - Margins         │
│ - Structure   │                 │  - Position        │
└───────────────┴─────────────────┴────────────────────┘
```

---

### 10. tools/ - Utilities

**Key Utilities:**

- `generation_report.py` - Decorator for logging generation stats
- `bulk_rename.py` - Rename multiple files by pattern
- `image_renaming.py` - Rename images systematically
- `metadata_cleaning.py` - Fix/clean metadata issues
- `product_to_image.py` - Reassign products to images
- `slide_to_video.py` - Convert slide sequences to video

**Example Tool:**
```python
from tools.bulk_rename import bulk_rename

bulk_rename(
    directory="/path/to/images",
    pattern="old_name",
    replacement="new_name"
)
```

---

### 11. config/logging.py

**Purpose:** Custom logging configuration.

**Features:**
- Custom `TRACE` level (below DEBUG)
- Colored console output
- Configurable log levels
- Module-specific loggers

**Usage:**
```python
from config.logging import logger, setup_slide_logger

logger = setup_slide_logger("TRACE")
logger.trace("Very detailed debug info")
logger.debug("Debug info")
logger.info("General info")
```

---

## Usage Guide

### Installation

```bash
# Clone repository
git clone <repo-url>
cd tiktok_slides

# Install dependencies
pip install -r requirements.txt
```

### Content Directory Setup

**1. Create directory structure:**
```
my_content/
├── hook/          # Content type folders
├── filler/
└── cta/
```

**2. Add images to folders:**
```
my_content/
├── hook/
│   ├── image1.png
│   ├── image2.png
│   └── image3.png
├── filler/
│   └── filler1.png
└── cta/
    └── cta1.png
```

**3. Create captions.csv:**
```csv
product_hook,hook,product_filler,filler,product_cta,cta
product_a,Amazing!,product_a,So good,product_a,Buy now
product_b,Wow!,all,Great stuff,all,Get yours
```

### Basic Usage

**Script:**
```python
from main import SlideManager

# Initialize
manager = SlideManager(log_level="INFO")

# Load and validate
if manager.load("/path/to/my_content"):
    print("Content loaded successfully!")

    # Generate 3 variations
    output_path = manager.generate(variations=3)
    print(f"Generated slides in: {output_path}")
else:
    print("Validation failed!")
```

**Interactive Notebook:**
```python
from main import SlideManager

manager = SlideManager()
manager.load("/path/to/content")

# Explore structure
manager.print_content_structure()

# Check warnings
manager.metadata.print_warnings()

# Open interface
manager.open_interface()
```

### Validation Modes

**Strict Mode (default):**
```python
# Treats warnings as errors
manager.load("/path/to/content", strict=True)
```

**Permissive Mode:**
```python
# Allows warnings
manager.load("/path/to/content", strict=False)
```

### Custom Output Path

```python
from pathlib import Path

output = Path("/custom/output/path")
manager.generate(variations=5, output_path=output)
```

### Using "all" Products with Duplicate Prevention

```python
# Allow "all" to use images from products with prevent_duplicates=True
manager.generate(
    variations=2,
    allow_all_duplicates=True  # Override duplicate prevention for "all"
)
```

---

## Configuration & Settings

### Settings File Format

**Location:** `assets/templates/default.json` or custom

**Complete Example:**
```json
{
  "base_settings": {
    "default_text_type": "highlight"
  },
  "text_settings": {
    "highlight": {
      "font_size": 70,
      "font": "assets.fonts.tiktokfont.ttf",
      "style_type": "corner_radius",
      "style_value": 20,
      "colors": [
        {"text": "#000000", "background": "#FFFFFF"},
        {"text": "#FFFFFF", "background": "#FF0000"},
        {"text": "#000000", "background": "#FFD700"}
      ],
      "position": {
        "vertical": [0.7, 0.8],
        "horizontal": [0.45, 0.55],
        "vertical_jitter": 0.01,
        "horizontal_jitter": 0.02
      },
      "margins": {
        "top": 0.05,
        "bottom": 0.05,
        "left": 0.05,
        "right": 0.05
      }
    },
    "plain": {
      "font_size": 80,
      "font": "assets.fonts.montserratbold.ttf",
      "style_type": "outline_width",
      "style_value": 5,
      "colors": [
        {"text": "#FFFFFF", "outline": "#000000"}
      ],
      "position": {
        "vertical": [0.75, 0.85],
        "horizontal": [0.5, 0.5],
        "vertical_jitter": 0.02,
        "horizontal_jitter": 0.01
      },
      "margins": {
        "top": 0.1,
        "bottom": 0.1,
        "left": 0.1,
        "right": 0.1
      }
    }
  }
}
```

### Applying Settings

**Content-level (all images in content type):**
```python
from content_manager.settings.settings_handler import Settings

settings = Settings()
settings.set_data(metadata=manager.metadata)

# Load custom settings
settings.load_settings("my_settings.json")

# Apply to all images in "hook"
settings.apply_to_content(
    content_type="hook",
    settings_data=settings.current_settings
)

# Save
manager.metadata.save()
```

**Product-level:**
```python
# Apply to multiple products
settings.apply_to_product_group(
    content_type="hook",
    products=["product_a", "product_b"],
    settings_data=settings.current_settings
)
```

**Image-level:**
```python
# Apply to specific image
settings.apply_to_image(
    image_name="image1.png",
    settings_data=settings.current_settings
)
```

### Custom Fonts

**Add font:**
1. Place `.ttf` file in `assets/fonts/`
2. Reference in settings: `"assets.fonts.myfont.ttf"`

**Example:**
```json
{
  "text_settings": {
    "highlight": {
      "font": "assets.fonts.my_custom_font.ttf"
    }
  }
}
```

---

## Extension Guide

### Adding a New Text Type

**1. Create renderer in `text/`:**
```python
# text/my_style.py
from PIL import Image, ImageDraw, ImageFont

def draw_my_style_image(image, width, height, text, font_size, font_path,
                       max_width, width_center_position, height_center_position,
                       my_param, text_color, accent_color, margins):
    # Your rendering logic
    return modified_image
```

**2. Register in `text/generate_image.py`:**
```python
from text.my_style import draw_my_style_image

TEXT_RENDERERS = {
    "highlight": draw_highlight_image,
    "plain": draw_plain_image,
    "my_style": draw_my_style_image  # Add here
}

COLOR_PARAM_MAPPING = {
    # ...
    "my_style": {
        "text": "text_color",
        "accent": "accent_color"
    }
}
```

**3. Update constants in `content_manager/settings/settings_constants.py`:**
```python
VALID_TEXT_TYPES = {
    # ...
    "my_style": {
        "required_color_keys": ["text", "accent"],
        "style_type": "my_param"
    }
}
```

**4. Create template in `assets/templates/`:**
```json
{
  "base_settings": {
    "default_text_type": "my_style"
  },
  "text_settings": {
    "my_style": {
      "font_size": 70,
      "font": "assets.fonts.tiktokfont.ttf",
      "style_type": "my_param",
      "style_value": 10,
      "colors": [
        {"text": "#FFFFFF", "accent": "#FF0000"}
      ],
      "position": { /* ... */ },
      "margins": { /* ... */ }
    }
  }
}
```

### Adding Custom Validators

**Extend `StrictValidator`:**
```python
from content_manager.strict_validator import StrictValidator

class MyCustomValidator(StrictValidator):
    def __init__(self, strict=False):
        super().__init__(strict)

    def validate_my_thing(self, data):
        if not self.is_valid_thing(data):
            self.add_error("Thing is invalid!")
            return False

        if self.might_have_issue(data):
            self.add_warning("Thing might have issue")

        return self.raise_if_errors()
```

### Adding Interface Components

**Create new component in `interface/components/`:**
```python
# interface/components/my_component.py
import streamlit as st

class MyComponent:
    def __init__(self, base_path, metadata):
        self.base_path = base_path
        self.metadata = metadata

    def render(self):
        st.header("My Component")
        # Your UI code
```

**Register in `interface/main.py`:**
```python
from interface.components.my_component import MyComponent

class Interface:
    def initialize_components(self):
        # ...
        self.my_component = MyComponent(
            base_path=self.base_path,
            metadata=self.metadata
        )

    def display(self):
        # Add to layout
        self.my_component.render()
```

### Adding Utility Tools

**Create in `tools/`:**
```python
# tools/my_tool.py
from pathlib import Path

def my_useful_function(base_path: Path, param: str):
    """Does something useful

    Args:
        base_path: Path to content directory
        param: Some parameter

    Returns:
        Result of operation
    """
    # Implementation
    return result
```

**Use in notebooks or scripts:**
```python
from tools.my_tool import my_useful_function

result = my_useful_function(Path("my_content"), "value")
```

---

## Common Workflows

### Workflow 1: Create New Content from Scratch

```python
from pathlib import Path
from main import SlideManager

# 1. Create directory structure
content_dir = Path("new_content")
content_dir.mkdir()
(content_dir / "hook").mkdir()
(content_dir / "cta").mkdir()

# 2. Copy images into folders
# ... (manually copy images)

# 3. Create captions.csv
captions = """product_hook,hook,product_cta,cta
product_a,Amazing!,product_a,Buy now!
product_b,Incredible!,product_b,Get yours!"""

(content_dir / "captions.csv").write_text(captions)

# 4. Load (generates metadata automatically)
manager = SlideManager()
manager.load(content_dir)

# 5. Generate
manager.generate(variations=2)
```

### Workflow 2: Update Existing Content

```python
from main import SlideManager

manager = SlideManager()
manager.load("existing_content")

# View current structure
manager.print_content_structure()

# Edit captions.csv manually
# ...

# Validate changes
if manager.validate():
    manager.generate(variations=3)
else:
    print("Fix validation errors first")
```

### Workflow 3: Customize Settings via Interface

```python
from main import SlideManager

manager = SlideManager()
manager.load("my_content")

# Open interface
manager.open_interface()

# In browser interface:
# 1. Navigate to image
# 2. Edit settings in right panel
# 3. Changes auto-save to metadata.json
```

### Workflow 4: Batch Apply Settings

```python
from main import SlideManager
from content_manager.settings.settings_handler import Settings

manager = SlideManager()
manager.load("my_content")

settings = Settings()
settings.set_data(metadata=manager.metadata)

# Load template
settings.load_settings("assets/templates/quick_highlight.json")

# Apply to all "hook" images
settings.apply_to_content(
    content_type="hook",
    settings_data=settings.current_settings
)

manager.metadata.save()
```

### Workflow 5: Debug Generation Issues

```python
from main import SlideManager

# Enable trace logging
manager = SlideManager(log_level="TRACE")

# Load
manager.load("problematic_content", strict=False)

# Check warnings
manager.metadata.print_warnings()

# Check products
products = manager.print_content_structure()

# Validate strictly
if not manager.validate(strict=True):
    print("Errors found!")
```

---

## Troubleshooting

### Issue: "No available images for content_type - product"

**Cause:** Either no images exist for that product, or all images are already used (duplicate prevention).

**Solutions:**
1. Check if images exist in the folder
2. Check if product is correctly assigned in metadata
3. Use `allow_all_duplicates=True` if using `product="all"`
4. Set `prevent_duplicates: false` for the product

### Issue: Validation fails with warnings

**Cause:** Running in strict mode.

**Solution:**
```python
# Use permissive mode
manager.load(path, strict=False)
```

### Issue: Text doesn't fit on image

**Cause:** Text too long for max_width or margins too large.

**Solutions:**
1. Reduce font size in settings
2. Increase margins allowance
3. Shorten text in captions
4. Use `\n` to manually break lines

### Issue: Custom font not found

**Cause:** Font path incorrect.

**Solution:**
```json
{
  "font": "assets.fonts.yourfont.ttf"  // Note: dots, not slashes
}
```

### Issue: Interface won't open

**Cause:** Streamlit not installed or validation failed.

**Solutions:**
```bash
pip install streamlit
```

```python
# Check validation first
if not manager.validate(strict=False):
    print("Fix validation errors")
else:
    manager.open_interface()
```

---

## Best Practices

### 1. Content Organization

- Use descriptive content type names (`hook`, `product_demo`, `testimonial`)
- Use descriptive product names (`blue_bottle`, `red_packaging`)
- Keep images organized by product within each content type folder

### 2. Captions

- Keep text concise for readability
- Use `\n` for intentional line breaks
- Test with different length variations
- Use `product="all"` for variety, specific products for consistency

### 3. Settings Management

- Start with default template
- Customize at content-level first (broad changes)
- Use product-level for shared product styling
- Use image-level sparingly (maintenance overhead)
- Keep multiple template presets for different campaigns

### 4. Testing

- Always validate after changes: `manager.validate()`
- Test generation with `variations=1` first
- Use interface to preview changes before batch generation
- Check output images before scaling up variations

### 5. Version Control

- Commit metadata.json
- Track captions.csv
- Version template files
- Gitignore `output/` folder

---

## Performance Notes

### Image Rendering

- Plain text renders at 2x resolution for quality (slower)
- Highlight text renders at 1x (faster)
- Large fonts and many colors increase render time

### Memory Management

- Generator runs garbage collection every 5 images
- Close images after saving: `image.close()`
- For large batches, consider smaller variation counts

### Optimization Tips

- Pre-validate before large generations
- Use specific products instead of "all" when possible
- Limit color variations in settings (faster selection)
- Use SSD storage for faster I/O

---

## Future Enhancement Ideas

1. **Video generation** - Automatically create videos from slide sequences
2. **Animation support** - Animate text appearance
3. **Template marketplace** - Share and download settings templates
4. **Cloud storage integration** - Direct upload to cloud
5. **A/B testing framework** - Track performance of variations
6. **Natural language captions** - Generate captions from prompts
7. **Batch content import** - Import from CSV with images
8. **Advanced analytics** - Track which products/styles perform best

---

## Conclusion

The TikTok Slides Generator is a flexible, extensible system for creating batches of social media content slides. Its modular architecture allows for customization at every level, from text rendering to settings management to validation logic.

**Key Takeaways:**
- Content is organized by **content types** and **products**
- **Captions CSV** defines text and product selection
- **Metadata JSON** stores settings hierarchy and image inventory
- **Validation** ensures consistency before generation
- **Settings hierarchy** (default → content → product → image) provides flexibility
- **Two text types** (highlight and plain) with full customization
- **Streamlit interface** for visual management

**Getting Started:**
1. Set up content directory with folders and images
2. Create captions.csv
3. Load with `SlideManager`
4. Generate slides!

For questions, issues, or contributions, refer to the project repository.

---

**Document Version:** 1.0
**Last Updated:** 2025-11-07
**Author:** Generated for LLM comprehension
