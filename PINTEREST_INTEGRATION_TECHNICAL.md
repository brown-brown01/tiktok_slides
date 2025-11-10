# Pinterest Scraper Integration - Technical Implementation & Considerations

## Table of Contents
1. [Technical Architecture](#technical-architecture)
2. [Module Structure](#module-structure)
3. [Component Implementation](#component-implementation)
4. [APIs and Libraries](#apis-and-libraries)
5. [Algorithms and Techniques](#algorithms-and-techniques)
6. [Data Models](#data-models)
7. [Storage and Caching](#storage-and-caching)
8. [Error Handling and Recovery](#error-handling-and-recovery)
9. [Performance Optimization](#performance-optimization)
10. [Security Considerations](#security-considerations)
11. [Testing Strategy](#testing-strategy)
12. [Deployment Considerations](#deployment-considerations)
13. [Implementation Roadmap](#implementation-roadmap)

---

## Technical Architecture

### System Layers

```
┌─────────────────────────────────────────────────────────────────┐
│                    Presentation Layer                            │
│  - CLI commands (argparse)                                       │
│  - Streamlit UI components                                       │
│  - REST API endpoints (optional)                                 │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Application Layer                             │
│  - PinterestManager (orchestration)                              │
│  - Integration with existing SlideManager                        │
│  - Workflow coordination                                         │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Business Logic Layer                          │
│  ┌──────────────────┬─────────────────┬────────────────────┐    │
│  │ Pinterest        │ Style           │ Settings           │    │
│  │ Scraper          │ Analyzer        │ Generator          │    │
│  │ - HTTP client    │ - Computer      │ - Schema mapping   │    │
│  │ - HTML parsing   │   vision        │ - Validation       │    │
│  │ - Rate limiting  │ - OCR           │ - Templating       │    │
│  │ - Authentication │ - Color analysis│ - Optimization     │    │
│  └──────────────────┴─────────────────┴────────────────────┘    │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Data Access Layer                             │
│  - Cache management (SQLite/JSON)                                │
│  - Image storage (filesystem)                                    │
│  - Settings persistence                                          │
│  - Metadata integration                                          │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    External Services                             │
│  - Pinterest API / Web scraping                                  │
│  - Image CDN                                                     │
│  - OCR services (optional)                                       │
└─────────────────────────────────────────────────────────────────┘
```

### Technology Stack

**Core:**
- Python 3.9+
- PIL/Pillow (existing)
- NumPy, SciPy (for analysis)

**Scraping:**
- `requests` or `httpx` - HTTP client
- `beautifulsoup4` - HTML parsing
- `selenium` (optional) - JavaScript-heavy pages
- `playwright` (alternative) - Modern scraping

**Computer Vision:**
- `opencv-python` - Image processing
- `scikit-image` - Advanced image analysis
- `colorthief` or `colormath` - Color extraction
- `ImageHash` (existing) - Image similarity

**OCR:**
- `pytesseract` - Free OCR
- `easyocr` - Deep learning OCR
- `paddleocr` (alternative) - Chinese text support
- Cloud OCR APIs (optional) - Google Vision, AWS Rekognition

**Storage:**
- `sqlite3` (built-in) - Cache database
- JSON files (existing) - Settings storage
- Filesystem - Image storage

**Testing:**
- `pytest` (existing)
- `pytest-mock` - Mocking
- `responses` - HTTP mocking
- `pytest-cov` - Coverage

---

## Module Structure

### New Directory Structure

```
tiktok_slides/
│
├── pinterest_integration/              # New package
│   ├── __init__.py
│   │
│   ├── core/                          # Core orchestration
│   │   ├── __init__.py
│   │   ├── pinterest_manager.py       # Main orchestrator
│   │   └── config.py                  # Configuration constants
│   │
│   ├── scraper/                       # Scraping modules
│   │   ├── __init__.py
│   │   ├── base_scraper.py            # Abstract base class
│   │   ├── api_scraper.py             # Pinterest API client
│   │   ├── web_scraper.py             # Web scraping fallback
│   │   ├── rate_limiter.py            # Rate limiting logic
│   │   └── image_downloader.py        # Parallel image downloads
│   │
│   ├── analysis/                      # Style analysis modules
│   │   ├── __init__.py
│   │   ├── color_analyzer.py          # Color extraction
│   │   ├── text_detector.py           # Text region detection
│   │   ├── ocr_engine.py              # OCR wrapper
│   │   ├── layout_analyzer.py         # Layout analysis
│   │   ├── font_estimator.py          # Font property estimation
│   │   └── style_classifier.py        # Classify style types
│   │
│   ├── generation/                    # Settings generation
│   │   ├── __init__.py
│   │   ├── settings_generator.py      # Main generator
│   │   ├── schema_mapper.py           # Map to existing schema
│   │   ├── font_matcher.py            # Match available fonts
│   │   └── validator.py               # Settings validation
│   │
│   ├── storage/                       # Data persistence
│   │   ├── __init__.py
│   │   ├── cache_manager.py           # SQLite cache
│   │   ├── pin_repository.py          # Pin data access
│   │   └── style_repository.py        # Style profile access
│   │
│   ├── models/                        # Data models
│   │   ├── __init__.py
│   │   ├── pin.py                     # Pin model
│   │   ├── style_profile.py           # Style profile model
│   │   └── settings.py                # Settings model
│   │
│   └── utils/                         # Utilities
│       ├── __init__.py
│       ├── image_utils.py             # Image helpers
│       ├── color_utils.py             # Color helpers
│       └── validators.py              # Input validation
│
├── interface/                         # Modified
│   ├── components/
│   │   ├── pinterest_search.py        # NEW: Search UI
│   │   ├── pinterest_preview.py       # NEW: Preview UI
│   │   └── pinterest_import.py        # NEW: Import UI
│   └── main.py                        # Modified: Add Pinterest tab
│
├── main.py                            # Modified: Add Pinterest methods
│
├── assets/
│   └── templates/
│       └── pinterest/                 # NEW: Pinterest templates
│           └── .gitkeep
│
└── tests/
    └── pinterest_integration/         # NEW: Integration tests
        ├── test_scraper.py
        ├── test_analyzer.py
        ├── test_generator.py
        └── fixtures/                  # Test data
```

---

## Component Implementation

### 1. Pinterest Manager

**File:** `pinterest_integration/core/pinterest_manager.py`

**Architecture:**
```python
from typing import List, Optional, Union
from pathlib import Path
from pinterest_integration.models.pin import Pin
from pinterest_integration.models.style_profile import StyleProfile
from pinterest_integration.scraper.api_scraper import APIScraper
from pinterest_integration.scraper.web_scraper import WebScraper
from pinterest_integration.analysis.color_analyzer import ColorAnalyzer
from pinterest_integration.analysis.text_detector import TextDetector
from pinterest_integration.analysis.layout_analyzer import LayoutAnalyzer
from pinterest_integration.generation.settings_generator import SettingsGenerator
from pinterest_integration.storage.cache_manager import CacheManager

class PinterestManager:
    """Orchestrates Pinterest scraping, analysis, and settings generation"""

    def __init__(self, cache_path: Optional[Path] = None, use_api: bool = True):
        """
        Args:
            cache_path: Path to cache directory (default: ~/.tiktok_slides/pinterest_cache)
            use_api: Try API first, fall back to web scraping if False or API fails
        """
        self.cache_path = cache_path or Path.home() / ".tiktok_slides" / "pinterest_cache"
        self.cache_path.mkdir(parents=True, exist_ok=True)

        # Initialize components
        self.cache = CacheManager(self.cache_path)
        self.scraper = self._init_scraper(use_api)
        self.color_analyzer = ColorAnalyzer()
        self.text_detector = TextDetector()
        self.layout_analyzer = LayoutAnalyzer()
        self.settings_generator = SettingsGenerator()

    def _init_scraper(self, use_api: bool):
        """Initialize appropriate scraper"""
        if use_api:
            try:
                return APIScraper()
            except Exception:
                logger.warning("API scraper failed, falling back to web scraper")
                return WebScraper()
        return WebScraper()

    def scrape_search(self, query: str, limit: int = 20) -> List[Pin]:
        """
        Scrape pins from search results

        Args:
            query: Search query
            limit: Maximum number of pins

        Returns:
            List of Pin objects
        """
        # Check cache first
        cached = self.cache.get_search_results(query, limit)
        if cached:
            return cached

        # Scrape fresh
        pins = self.scraper.search(query, limit)

        # Download images
        for pin in pins:
            pin.local_image_path = self.scraper.download_image(
                pin.image_url,
                self.cache_path / "images"
            )

        # Cache results
        self.cache.save_search_results(query, pins)

        return pins

    def scrape_pin(self, url: str) -> Pin:
        """Scrape a single pin by URL"""
        # Check cache
        cached = self.cache.get_pin_by_url(url)
        if cached:
            return cached

        # Scrape
        pin = self.scraper.get_pin(url)
        pin.local_image_path = self.scraper.download_image(
            pin.image_url,
            self.cache_path / "images"
        )

        # Cache
        self.cache.save_pin(pin)

        return pin

    def analyze_pin(self, pin: Pin) -> StyleProfile:
        """
        Analyze a pin's visual style

        Args:
            pin: Pin object with local_image_path

        Returns:
            StyleProfile object
        """
        if not pin.local_image_path or not Path(pin.local_image_path).exists():
            raise ValueError("Pin must have valid local image path")

        # Check cache
        cached = self.cache.get_style_profile(pin.pin_id)
        if cached:
            return cached

        # Run analysis
        profile = StyleProfile(pin_id=pin.pin_id, source_url=pin.url)

        # Color analysis
        profile.colors = self.color_analyzer.extract_colors(pin.local_image_path)

        # Text detection and OCR
        text_regions = self.text_detector.detect_text_regions(pin.local_image_path)
        profile.text_content = [r.text for r in text_regions]
        profile.text_properties = self._extract_text_properties(text_regions)

        # Layout analysis
        profile.layout = self.layout_analyzer.analyze(
            pin.local_image_path,
            text_regions
        )

        # Style classification
        profile.style_type = self._classify_style(pin.local_image_path, text_regions)

        # Cache result
        self.cache.save_style_profile(profile)

        return profile

    def analyze_pins(self, pins: List[Pin]) -> List[StyleProfile]:
        """Analyze multiple pins in parallel"""
        from concurrent.futures import ThreadPoolExecutor

        with ThreadPoolExecutor(max_workers=4) as executor:
            profiles = list(executor.map(self.analyze_pin, pins))

        return profiles

    def generate_settings(self, profiles: List[StyleProfile],
                         merge_strategy: str = "average") -> dict:
        """
        Generate settings from style profiles

        Args:
            profiles: List of StyleProfile objects
            merge_strategy: How to merge multiple profiles
                - "average": Average all properties
                - "most_common": Use most common values
                - "first": Use first profile

        Returns:
            Settings dict compatible with existing system
        """
        return self.settings_generator.generate(profiles, merge_strategy)

    def import_and_apply(self, source: Union[str, List[str]],
                        slide_manager, content_type: str):
        """
        Complete workflow: scrape → analyze → generate → apply

        Args:
            source: URL, search query, or list of URLs
            slide_manager: SlideManager instance
            content_type: Content type to apply to
        """
        # Scrape
        if isinstance(source, list):
            pins = [self.scrape_pin(url) for url in source]
        elif source.startswith("http"):
            pins = [self.scrape_pin(source)]
        else:
            pins = self.scrape_search(source, limit=20)

        # Analyze
        profiles = self.analyze_pins(pins)

        # Generate
        settings = self.generate_settings(profiles)

        # Apply
        slide_manager.settings.load_from_dict(settings)
        slide_manager.settings.apply_to_content(content_type, settings)
        slide_manager.metadata.save()

        return settings
```

### 2. Pinterest Scraper

**File:** `pinterest_integration/scraper/base_scraper.py`

```python
from abc import ABC, abstractmethod
from typing import List
from pinterest_integration.models.pin import Pin

class BaseScraper(ABC):
    """Abstract base class for Pinterest scrapers"""

    @abstractmethod
    def search(self, query: str, limit: int) -> List[Pin]:
        """Search for pins"""
        pass

    @abstractmethod
    def get_pin(self, url: str) -> Pin:
        """Get single pin by URL"""
        pass

    @abstractmethod
    def download_image(self, url: str, save_dir: Path) -> Path:
        """Download pin image"""
        pass
```

**File:** `pinterest_integration/scraper/api_scraper.py`

```python
import requests
from typing import List, Optional
from pinterest_integration.scraper.base_scraper import BaseScraper
from pinterest_integration.scraper.rate_limiter import RateLimiter
from pinterest_integration.models.pin import Pin

class APIScraper(BaseScraper):
    """Pinterest API-based scraper (requires API key)"""

    def __init__(self, api_key: Optional[str] = None):
        self.api_key = api_key or os.getenv("PINTEREST_API_KEY")
        if not self.api_key:
            raise ValueError("Pinterest API key required")

        self.base_url = "https://api.pinterest.com/v5"
        self.rate_limiter = RateLimiter(requests_per_minute=200)
        self.session = requests.Session()
        self.session.headers.update({
            "Authorization": f"Bearer {self.api_key}",
            "User-Agent": "TikTokSlidesGenerator/1.0"
        })

    def search(self, query: str, limit: int = 20) -> List[Pin]:
        """Search using Pinterest API"""
        self.rate_limiter.wait_if_needed()

        pins = []
        cursor = None

        while len(pins) < limit:
            params = {
                "query": query,
                "limit": min(50, limit - len(pins))
            }
            if cursor:
                params["cursor"] = cursor

            response = self.session.get(
                f"{self.base_url}/search/pins",
                params=params
            )
            response.raise_for_status()

            data = response.json()

            for item in data.get("items", []):
                pins.append(self._parse_pin(item))

            cursor = data.get("bookmark")
            if not cursor:
                break

        return pins[:limit]

    def get_pin(self, url: str) -> Pin:
        """Get pin details by URL"""
        # Extract pin ID from URL
        pin_id = self._extract_pin_id(url)

        self.rate_limiter.wait_if_needed()

        response = self.session.get(f"{self.base_url}/pins/{pin_id}")
        response.raise_for_status()

        return self._parse_pin(response.json())

    def _parse_pin(self, data: dict) -> Pin:
        """Parse API response to Pin object"""
        return Pin(
            pin_id=data["id"],
            url=f"https://pinterest.com/pin/{data['id']}",
            title=data.get("title", ""),
            description=data.get("description", ""),
            image_url=data["media"]["images"]["originals"]["url"],
            board_id=data.get("board_id"),
            creator_id=data.get("creator", {}).get("id"),
            created_at=data.get("created_at"),
            save_count=data.get("save_count", 0),
            comment_count=data.get("comment_count", 0)
        )

    def download_image(self, url: str, save_dir: Path) -> Path:
        """Download image from URL"""
        from pinterest_integration.scraper.image_downloader import ImageDownloader
        downloader = ImageDownloader()
        return downloader.download(url, save_dir)
```

**File:** `pinterest_integration/scraper/web_scraper.py`

```python
import requests
from bs4 import BeautifulSoup
from typing import List
from pinterest_integration.scraper.base_scraper import BaseScraper
from pinterest_integration.models.pin import Pin

class WebScraper(BaseScraper):
    """Web scraping fallback (no API key needed)"""

    def __init__(self):
        self.session = requests.Session()
        self.session.headers.update({
            "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36"
        })

    def search(self, query: str, limit: int = 20) -> List[Pin]:
        """
        Scrape search results using web scraping

        Note: This is more fragile than API and may break with Pinterest changes
        """
        url = f"https://www.pinterest.com/search/pins/?q={query}"
        response = self.session.get(url)
        response.raise_for_status()

        soup = BeautifulSoup(response.content, "html.parser")

        # Pinterest uses dynamic loading, may need Selenium/Playwright
        # This is a simplified implementation
        pins = []

        # Extract pin data from script tags (Pinterest embeds JSON)
        scripts = soup.find_all("script", {"id": "initial-state"})
        if scripts:
            import json
            data = json.loads(scripts[0].string)
            # Parse the nested structure to extract pins
            # Implementation depends on Pinterest's current structure
            pins = self._parse_search_data(data)

        return pins[:limit]

    def get_pin(self, url: str) -> Pin:
        """Scrape single pin page"""
        response = self.session.get(url)
        response.raise_for_status()

        soup = BeautifulSoup(response.content, "html.parser")

        # Extract pin data
        pin = Pin(url=url)

        # Title
        title_tag = soup.find("h1")
        if title_tag:
            pin.title = title_tag.text.strip()

        # Image
        img_tag = soup.find("img", {"alt": True})
        if img_tag:
            pin.image_url = img_tag.get("src")

        # Description
        desc_tag = soup.find("div", {"data-test-id": "pin-description"})
        if desc_tag:
            pin.description = desc_tag.text.strip()

        return pin

    def download_image(self, url: str, save_dir: Path) -> Path:
        """Download image"""
        from pinterest_integration.scraper.image_downloader import ImageDownloader
        downloader = ImageDownloader()
        return downloader.download(url, save_dir)
```

### 3. Style Analyzer

**File:** `pinterest_integration/analysis/color_analyzer.py`

```python
import cv2
import numpy as np
from pathlib import Path
from typing import List, Dict
from sklearn.cluster import KMeans
from collections import Counter

class ColorAnalyzer:
    """Extract and analyze colors from images"""

    def extract_colors(self, image_path: Path, n_colors: int = 5) -> Dict:
        """
        Extract dominant colors using K-means clustering

        Args:
            image_path: Path to image
            n_colors: Number of colors to extract

        Returns:
            Dict with color information:
            {
                "text_colors": ["#FFFFFF", ...],
                "background_colors": ["#000000", ...],
                "outline_colors": ["#333333", ...],
                "palette": ["#FFFFFF", "#000000", ...]
            }
        """
        # Load image
        img = cv2.imread(str(image_path))
        img = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)

        # Reshape to list of pixels
        pixels = img.reshape(-1, 3)

        # K-means clustering
        kmeans = KMeans(n_clusters=n_colors, random_state=42)
        kmeans.fit(pixels)

        # Get colors sorted by frequency
        labels = kmeans.labels_
        counts = Counter(labels)
        colors = kmeans.cluster_centers_

        # Sort by frequency
        sorted_colors = [colors[i] for i, _ in counts.most_common()]

        # Convert to hex
        hex_colors = [self._rgb_to_hex(color) for color in sorted_colors]

        # Classify colors
        classified = self._classify_colors(hex_colors, img)

        return {
            "palette": hex_colors,
            "text_colors": classified["text_colors"],
            "background_colors": classified["background_colors"],
            "outline_colors": classified["outline_colors"]
        }

    def _classify_colors(self, colors: List[str], image: np.ndarray) -> Dict:
        """
        Classify colors into text, background, outline based on usage

        Uses heuristics:
        - Text colors: High contrast with background
        - Background colors: Large areas
        - Outline colors: Dark colors used around text
        """
        # Simple classification based on brightness
        text_colors = []
        background_colors = []
        outline_colors = []

        for color_hex in colors:
            rgb = self._hex_to_rgb(color_hex)
            brightness = sum(rgb) / 3

            if brightness > 200:  # Light colors → text or background
                text_colors.append(color_hex)
                background_colors.append(color_hex)
            elif brightness < 50:  # Dark colors → outline or text
                outline_colors.append(color_hex)
                text_colors.append(color_hex)
            else:  # Medium → can be any
                background_colors.append(color_hex)

        return {
            "text_colors": text_colors[:3] or ["#FFFFFF"],
            "background_colors": background_colors[:3] or ["#000000"],
            "outline_colors": outline_colors[:2] or ["#000000"]
        }

    def _rgb_to_hex(self, rgb: np.ndarray) -> str:
        """Convert RGB array to hex string"""
        return "#{:02x}{:02x}{:02x}".format(
            int(rgb[0]), int(rgb[1]), int(rgb[2])
        )

    def _hex_to_rgb(self, hex_color: str) -> tuple:
        """Convert hex to RGB tuple"""
        hex_color = hex_color.lstrip("#")
        return tuple(int(hex_color[i:i+2], 16) for i in (0, 2, 4))
```

**File:** `pinterest_integration/analysis/text_detector.py`

```python
import cv2
import numpy as np
from pathlib import Path
from typing import List
from dataclasses import dataclass
import pytesseract
from PIL import Image

@dataclass
class TextRegion:
    """Detected text region"""
    text: str
    bbox: tuple  # (x, y, w, h)
    confidence: float
    font_size_estimate: int
    position_normalized: dict  # {x: 0-1, y: 0-1}

class TextDetector:
    """Detect and extract text from images"""

    def __init__(self, use_easyocr: bool = False):
        """
        Args:
            use_easyocr: Use EasyOCR instead of Tesseract (more accurate but slower)
        """
        self.use_easyocr = use_easyocr
        if use_easyocr:
            import easyocr
            self.reader = easyocr.Reader(['en'])

    def detect_text_regions(self, image_path: Path) -> List[TextRegion]:
        """
        Detect text regions in image

        Returns:
            List of TextRegion objects
        """
        img = cv2.imread(str(image_path))
        height, width = img.shape[:2]

        if self.use_easyocr:
            regions = self._detect_with_easyocr(img, width, height)
        else:
            regions = self._detect_with_tesseract(img, width, height)

        return regions

    def _detect_with_tesseract(self, img: np.ndarray,
                               width: int, height: int) -> List[TextRegion]:
        """Detect using Tesseract OCR"""
        # Convert to PIL Image
        pil_img = Image.fromarray(cv2.cvtColor(img, cv2.COLOR_BGR2RGB))

        # Get detailed OCR data
        data = pytesseract.image_to_data(
            pil_img,
            output_type=pytesseract.Output.DICT
        )

        regions = []
        n_boxes = len(data['text'])

        for i in range(n_boxes):
            text = data['text'][i].strip()
            if not text:
                continue

            conf = int(data['conf'][i])
            if conf < 60:  # Skip low confidence
                continue

            x, y, w, h = (data['left'][i], data['top'][i],
                         data['width'][i], data['height'][i])

            # Estimate font size from box height
            font_size_estimate = int(h * 1.2)

            region = TextRegion(
                text=text,
                bbox=(x, y, w, h),
                confidence=conf / 100.0,
                font_size_estimate=font_size_estimate,
                position_normalized={
                    "x": (x + w/2) / width,
                    "y": (y + h/2) / height
                }
            )
            regions.append(region)

        return regions

    def _detect_with_easyocr(self, img: np.ndarray,
                            width: int, height: int) -> List[TextRegion]:
        """Detect using EasyOCR"""
        results = self.reader.readtext(img)

        regions = []
        for bbox, text, conf in results:
            # bbox is [[x1,y1], [x2,y2], [x3,y3], [x4,y4]]
            x1, y1 = bbox[0]
            x2, y2 = bbox[2]

            x, y, w, h = int(x1), int(y1), int(x2-x1), int(y2-y1)
            font_size_estimate = int(h * 1.2)

            region = TextRegion(
                text=text,
                bbox=(x, y, w, h),
                confidence=conf,
                font_size_estimate=font_size_estimate,
                position_normalized={
                    "x": (x + w/2) / width,
                    "y": (y + h/2) / height
                }
            )
            regions.append(region)

        return regions
```

**File:** `pinterest_integration/analysis/layout_analyzer.py`

```python
import cv2
import numpy as np
from pathlib import Path
from typing import List, Dict
from pinterest_integration.analysis.text_detector import TextRegion

class LayoutAnalyzer:
    """Analyze text layout and positioning"""

    def analyze(self, image_path: Path,
                text_regions: List[TextRegion]) -> Dict:
        """
        Analyze layout from text regions

        Returns:
            Dict with layout information:
            {
                "margins": {"top": 0.05, "bottom": 0.05, ...},
                "position": {"vertical": [0.7, 0.8], "horizontal": [0.45, 0.55]},
                "alignment": "center",
                "text_area_ratio": 0.3
            }
        """
        if not text_regions:
            return self._default_layout()

        img = cv2.imread(str(image_path))
        height, width = img.shape[:2]

        # Calculate margins
        margins = self._calculate_margins(text_regions, width, height)

        # Calculate text position range
        position = self._calculate_position_range(text_regions)

        # Detect alignment
        alignment = self._detect_alignment(text_regions)

        # Calculate text coverage
        text_area_ratio = self._calculate_text_area_ratio(
            text_regions, width, height
        )

        return {
            "margins": margins,
            "position": position,
            "alignment": alignment,
            "text_area_ratio": text_area_ratio
        }

    def _calculate_margins(self, regions: List[TextRegion],
                          width: int, height: int) -> Dict:
        """Calculate margins as fractions"""
        # Find outermost text regions
        min_x = min(r.bbox[0] for r in regions)
        max_x = max(r.bbox[0] + r.bbox[2] for r in regions)
        min_y = min(r.bbox[1] for r in regions)
        max_y = max(r.bbox[1] + r.bbox[3] for r in regions)

        return {
            "left": min_x / width,
            "right": (width - max_x) / width,
            "top": min_y / height,
            "bottom": (height - max_y) / height
        }

    def _calculate_position_range(self, regions: List[TextRegion]) -> Dict:
        """Calculate position range for text"""
        positions = [r.position_normalized for r in regions]

        x_positions = [p["x"] for p in positions]
        y_positions = [p["y"] for p in positions]

        return {
            "horizontal": [min(x_positions), max(x_positions)],
            "vertical": [min(y_positions), max(y_positions)],
            "horizontal_jitter": 0.02,  # Default jitter
            "vertical_jitter": 0.01
        }

    def _detect_alignment(self, regions: List[TextRegion]) -> str:
        """Detect text alignment (left, center, right)"""
        x_positions = [r.position_normalized["x"] for r in regions]
        avg_x = sum(x_positions) / len(x_positions)

        if avg_x < 0.33:
            return "left"
        elif avg_x > 0.66:
            return "right"
        else:
            return "center"

    def _calculate_text_area_ratio(self, regions: List[TextRegion],
                                   width: int, height: int) -> float:
        """Calculate what fraction of image is covered by text"""
        total_area = sum(r.bbox[2] * r.bbox[3] for r in regions)
        image_area = width * height
        return total_area / image_area

    def _default_layout(self) -> Dict:
        """Return default layout when no text detected"""
        return {
            "margins": {"top": 0.05, "bottom": 0.05, "left": 0.05, "right": 0.05},
            "position": {"vertical": [0.7, 0.8], "horizontal": [0.45, 0.55],
                        "vertical_jitter": 0.01, "horizontal_jitter": 0.02},
            "alignment": "center",
            "text_area_ratio": 0.0
        }
```

### 4. Settings Generator

**File:** `pinterest_integration/generation/settings_generator.py`

```python
from typing import List, Dict
from pinterest_integration.models.style_profile import StyleProfile
from pinterest_integration.generation.font_matcher import FontMatcher
from pinterest_integration.generation.schema_mapper import SchemaMapper

class SettingsGenerator:
    """Generate settings JSON from style profiles"""

    def __init__(self):
        self.font_matcher = FontMatcher()
        self.schema_mapper = SchemaMapper()

    def generate(self, profiles: List[StyleProfile],
                 merge_strategy: str = "average") -> Dict:
        """
        Generate settings from one or more style profiles

        Args:
            profiles: List of StyleProfile objects
            merge_strategy: "average", "most_common", or "first"

        Returns:
            Settings dict compatible with existing system
        """
        if not profiles:
            raise ValueError("At least one profile required")

        if len(profiles) == 1:
            return self._generate_from_single(profiles[0])

        # Merge multiple profiles
        merged_profile = self._merge_profiles(profiles, merge_strategy)
        return self._generate_from_single(merged_profile)

    def _generate_from_single(self, profile: StyleProfile) -> Dict:
        """Generate settings from single profile"""

        # Determine text type
        text_type = profile.style_type or "highlight"

        # Match font
        font = self.font_matcher.find_closest_match(
            profile.text_properties.get("font_family", "sans-serif")
        )

        # Build settings
        settings = {
            "base_settings": {
                "default_text_type": text_type
            },
            "text_settings": {}
        }

        # Build text type settings
        if text_type == "highlight":
            settings["text_settings"]["highlight"] = self._build_highlight_settings(
                profile, font
            )
        elif text_type == "plain":
            settings["text_settings"]["plain"] = self._build_plain_settings(
                profile, font
            )

        return settings

    def _build_highlight_settings(self, profile: StyleProfile,
                                  font: str) -> Dict:
        """Build highlight text settings"""
        colors = profile.colors
        layout = profile.layout
        text_props = profile.text_properties

        # Build color combinations
        color_combos = self._generate_color_combinations(
            colors["text_colors"],
            colors["background_colors"]
        )

        return {
            "font_size": text_props.get("font_size", 70),
            "font": font,
            "style_type": "corner_radius",
            "style_value": 20,  # Default corner radius
            "colors": color_combos,
            "position": layout["position"],
            "margins": layout["margins"]
        }

    def _build_plain_settings(self, profile: StyleProfile,
                             font: str) -> Dict:
        """Build plain text settings"""
        colors = profile.colors
        layout = profile.layout
        text_props = profile.text_properties

        # Build color combinations
        color_combos = self._generate_plain_color_combinations(
            colors["text_colors"],
            colors["outline_colors"]
        )

        return {
            "font_size": text_props.get("font_size", 70),
            "font": font,
            "style_type": "outline_width",
            "style_value": 4,  # Default outline width
            "colors": color_combos,
            "position": layout["position"],
            "margins": layout["margins"]
        }

    def _generate_color_combinations(self, text_colors: List[str],
                                     bg_colors: List[str]) -> List[Dict]:
        """Generate all combinations of text and background colors"""
        combos = []
        for text in text_colors[:3]:  # Limit to 3
            for bg in bg_colors[:3]:
                # Ensure sufficient contrast
                if self._has_sufficient_contrast(text, bg):
                    combos.append({
                        "text": text,
                        "background": bg
                    })
        return combos or [{"text": "#FFFFFF", "background": "#000000"}]

    def _generate_plain_color_combinations(self, text_colors: List[str],
                                          outline_colors: List[str]) -> List[Dict]:
        """Generate combinations for plain text"""
        combos = []
        for text in text_colors[:3]:
            for outline in outline_colors[:2]:
                if self._has_sufficient_contrast(text, outline):
                    combos.append({
                        "text": text,
                        "outline": outline
                    })
        return combos or [{"text": "#FFFFFF", "outline": "#000000"}]

    def _has_sufficient_contrast(self, color1: str, color2: str,
                                 min_contrast: float = 3.0) -> bool:
        """Check if two colors have sufficient contrast"""
        from pinterest_integration.utils.color_utils import calculate_contrast
        return calculate_contrast(color1, color2) >= min_contrast

    def _merge_profiles(self, profiles: List[StyleProfile],
                       strategy: str) -> StyleProfile:
        """Merge multiple profiles using strategy"""
        if strategy == "first":
            return profiles[0]
        elif strategy == "average":
            return self._average_profiles(profiles)
        elif strategy == "most_common":
            return self._most_common_profile(profiles)
        else:
            raise ValueError(f"Unknown strategy: {strategy}")

    def _average_profiles(self, profiles: List[StyleProfile]) -> StyleProfile:
        """Average properties across profiles"""
        # Implementation: average colors, positions, sizes, etc.
        # This is complex and depends on specific requirements
        # Simplified version:
        merged = StyleProfile()

        # Average font sizes
        font_sizes = [p.text_properties.get("font_size", 70) for p in profiles]
        merged.text_properties["font_size"] = int(sum(font_sizes) / len(font_sizes))

        # Collect all colors
        all_text_colors = []
        all_bg_colors = []
        for p in profiles:
            all_text_colors.extend(p.colors.get("text_colors", []))
            all_bg_colors.extend(p.colors.get("background_colors", []))

        # Keep unique colors
        merged.colors = {
            "text_colors": list(set(all_text_colors))[:5],
            "background_colors": list(set(all_bg_colors))[:5],
            "outline_colors": list(set(c for p in profiles
                                      for c in p.colors.get("outline_colors", [])))[:3]
        }

        # Average layout properties
        # (Implementation details omitted for brevity)

        return merged
```

---

## APIs and Libraries

### Required Libraries

**Add to `requirements.txt`:**
```txt
# Existing libraries
altair==5.5.0
# ... (existing packages)

# Pinterest Integration - Scraping
requests==2.32.3
beautifulsoup4==4.12.3
selenium==4.15.0  # Optional: for JavaScript-heavy scraping
playwright==1.40.0  # Alternative to Selenium

# Pinterest Integration - Computer Vision
opencv-python==4.8.1.78
scikit-image==0.22.0
scikit-learn==1.3.2  # For K-means clustering
colorthief==0.2.1  # Easy color extraction
colormath==3.0.0  # Color space conversions

# Pinterest Integration - OCR
pytesseract==0.3.10
easyocr==1.7.0  # More accurate but slower
Pillow==11.0.0  # Already included

# Pinterest Integration - Storage
SQLAlchemy==2.0.23  # For cache database (optional)

# Pinterest Integration - Utilities
python-dotenv==1.0.0  # For API keys
tenacity==9.0.0  # Retry logic
aiohttp==3.9.1  # Async HTTP (optional, for performance)
```

### External Dependencies

**System Requirements:**

1. **Tesseract OCR** (for text detection)
   ```bash
   # Ubuntu/Debian
   sudo apt-get install tesseract-ocr

   # macOS
   brew install tesseract

   # Windows
   # Download from: https://github.com/UB-Mannheim/tesseract/wiki
   ```

2. **OpenCV dependencies** (usually auto-installed)
   ```bash
   # Ubuntu/Debian
   sudo apt-get install libgl1-mesa-glx
   ```

### API Considerations

**Pinterest API:**
- **Official API**: Requires developer account and approval
- **Rate Limits**: ~200 requests/minute for search
- **Authentication**: OAuth 2.0
- **Costs**: Free tier available, paid plans for higher limits

**Alternative: Web Scraping:**
- **Pros**: No API key needed, no rate limits
- **Cons**: Fragile (breaks with site changes), slower, may violate ToS
- **Legal**: Check Pinterest's ToS before scraping

**Recommendation**: Start with API, fall back to scraping if unavailable

---

## Algorithms and Techniques

### 1. Color Extraction

**Algorithm: K-Means Clustering**

```python
def extract_colors_kmeans(image_path: Path, n_colors: int = 5) -> List[str]:
    """
    Extract dominant colors using K-means clustering

    Time Complexity: O(n * k * i) where:
    - n = number of pixels
    - k = number of clusters
    - i = iterations

    Typical: 1920*1080 pixels, 5 clusters, 10 iterations = ~10ms
    """
    # Load and reshape image
    img = cv2.imread(str(image_path))
    pixels = img.reshape(-1, 3).astype(float)

    # K-means clustering
    kmeans = KMeans(n_clusters=n_colors, n_init=10, max_iter=100)
    kmeans.fit(pixels)

    # Get cluster centers (dominant colors)
    colors = kmeans.cluster_centers_.astype(int)

    return [rgb_to_hex(c) for c in colors]
```

**Alternative: Color Quantization**

```python
from colorthief import ColorThief

def extract_colors_quantization(image_path: Path, n_colors: int = 5):
    """
    Faster alternative using median cut quantization

    Time Complexity: O(n log n)
    Typical: ~5ms
    """
    ct = ColorThief(str(image_path))
    palette = ct.get_palette(color_count=n_colors, quality=10)
    return [rgb_to_hex(rgb) for rgb in palette]
```

### 2. Text Detection

**Algorithm: EAST Text Detector + Tesseract OCR**

```python
def detect_text_east(image_path: Path) -> List[TextRegion]:
    """
    Use EAST (Efficient and Accurate Scene Text) detector

    Steps:
    1. EAST detects text regions (bounding boxes)
    2. Tesseract/EasyOCR extracts actual text

    Time Complexity: O(n) where n = image size
    Typical: 1920*1080 image = ~100ms (EAST) + ~50ms per region (OCR)
    """
    # Load EAST model
    net = cv2.dnn.readNet("frozen_east_text_detection.pb")

    # Detect regions
    regions = east_detect_regions(image_path, net)

    # OCR each region
    for region in regions:
        region.text = ocr_extract_text(region.crop())

    return regions
```

### 3. Layout Analysis

**Algorithm: Hough Transform for Lines**

```python
def detect_text_alignment(image_path: Path) -> str:
    """
    Use Hough transform to detect text alignment

    Detects vertical lines formed by text edges

    Time Complexity: O(n²)
    Typical: ~50ms
    """
    img = cv2.imread(str(image_path), cv2.IMREAD_GRAYSCALE)

    # Edge detection
    edges = cv2.Canny(img, 50, 150)

    # Hough line detection
    lines = cv2.HoughLinesP(edges, 1, np.pi/180, 100,
                           minLineLength=100, maxLineGap=10)

    # Analyze line positions
    if lines is not None:
        x_positions = [line[0][0] for line in lines]
        avg_x = np.mean(x_positions)

        if avg_x < img.shape[1] * 0.33:
            return "left"
        elif avg_x > img.shape[1] * 0.66:
            return "right"

    return "center"
```

### 4. Font Property Estimation

**Algorithm: Statistical Analysis**

```python
def estimate_font_properties(text_region: TextRegion) -> Dict:
    """
    Estimate font properties from text region

    - Font size: ~1.2x text box height
    - Font weight: Stroke width analysis
    - Font style: Edge density analysis
    """
    bbox = text_region.bbox
    height = bbox[3]

    # Font size estimate
    font_size = int(height * 1.2)

    # Stroke width (for font weight estimation)
    # Use stroke width transform
    stroke_width = estimate_stroke_width(text_region.crop())
    font_weight = "bold" if stroke_width > 3 else "normal"

    return {
        "font_size": font_size,
        "font_weight": font_weight
    }
```

---

## Data Models

### Pin Model

**File:** `pinterest_integration/models/pin.py`

```python
from dataclasses import dataclass, field
from typing import Optional
from datetime import datetime

@dataclass
class Pin:
    """Pinterest pin data model"""
    pin_id: str = ""
    url: str = ""
    title: str = ""
    description: str = ""
    image_url: str = ""
    local_image_path: Optional[str] = None
    board_id: Optional[str] = None
    creator_id: Optional[str] = None
    created_at: Optional[datetime] = None
    save_count: int = 0
    comment_count: int = 0
    tags: list = field(default_factory=list)
    scraped_at: datetime = field(default_factory=datetime.utcnow)

    def to_dict(self) -> dict:
        """Convert to dict for storage"""
        return {
            "pin_id": self.pin_id,
            "url": self.url,
            "title": self.title,
            "description": self.description,
            "image_url": self.image_url,
            "local_image_path": self.local_image_path,
            "save_count": self.save_count,
            "scraped_at": self.scraped_at.isoformat()
        }

    @classmethod
    def from_dict(cls, data: dict) -> 'Pin':
        """Create from dict"""
        return cls(**data)
```

### Style Profile Model

**File:** `pinterest_integration/models/style_profile.py`

```python
from dataclasses import dataclass, field
from typing import Dict, List, Optional

@dataclass
class StyleProfile:
    """Style analysis results"""
    pin_id: str = ""
    source_url: str = ""
    style_type: str = "highlight"  # or "plain"
    colors: Dict[str, List[str]] = field(default_factory=dict)
    text_properties: Dict = field(default_factory=dict)
    layout: Dict = field(default_factory=dict)
    text_content: List[str] = field(default_factory=list)
    confidence: float = 1.0

    def to_dict(self) -> dict:
        """Convert to dict for storage"""
        return {
            "pin_id": self.pin_id,
            "source_url": self.source_url,
            "style_type": self.style_type,
            "colors": self.colors,
            "text_properties": self.text_properties,
            "layout": self.layout,
            "text_content": self.text_content,
            "confidence": self.confidence
        }
```

---

## Storage and Caching

### Cache Database Schema

**SQLite Schema:**

```sql
-- Pins table
CREATE TABLE pins (
    pin_id TEXT PRIMARY KEY,
    url TEXT UNIQUE NOT NULL,
    title TEXT,
    description TEXT,
    image_url TEXT,
    local_image_path TEXT,
    save_count INTEGER DEFAULT 0,
    scraped_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    raw_data JSON  -- Store complete API response
);

CREATE INDEX idx_pins_scraped_at ON pins(scraped_at);

-- Style profiles table
CREATE TABLE style_profiles (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    pin_id TEXT NOT NULL,
    style_type TEXT,
    colors JSON,
    text_properties JSON,
    layout JSON,
    text_content JSON,
    confidence REAL,
    analyzed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (pin_id) REFERENCES pins(pin_id)
);

CREATE INDEX idx_profiles_pin_id ON style_profiles(pin_id);

-- Search cache table
CREATE TABLE search_cache (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    query TEXT NOT NULL,
    results JSON,  -- Array of pin_ids
    scraped_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_search_query ON search_cache(query, scraped_at);

-- Settings cache table
CREATE TABLE generated_settings (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    profile_ids JSON,  -- Array of profile IDs used
    settings JSON,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Cache Manager Implementation

**File:** `pinterest_integration/storage/cache_manager.py`

```python
import sqlite3
import json
from pathlib import Path
from typing import Optional, List
from pinterest_integration.models.pin import Pin
from pinterest_integration.models.style_profile import StyleProfile

class CacheManager:
    """Manage persistent cache of scraped data"""

    def __init__(self, cache_path: Path):
        self.db_path = cache_path / "pinterest_cache.db"
        self.image_path = cache_path / "images"
        self.image_path.mkdir(parents=True, exist_ok=True)
        self._init_db()

    def _init_db(self):
        """Initialize database schema"""
        conn = sqlite3.connect(self.db_path)
        cursor = conn.cursor()

        # Execute schema creation
        # (SQL from above)

        conn.commit()
        conn.close()

    def save_pin(self, pin: Pin):
        """Save pin to cache"""
        conn = sqlite3.connect(self.db_path)
        cursor = conn.cursor()

        cursor.execute("""
            INSERT OR REPLACE INTO pins
            (pin_id, url, title, description, image_url, local_image_path, save_count)
            VALUES (?, ?, ?, ?, ?, ?, ?)
        """, (pin.pin_id, pin.url, pin.title, pin.description,
              pin.image_url, pin.local_image_path, pin.save_count))

        conn.commit()
        conn.close()

    def get_pin_by_url(self, url: str) -> Optional[Pin]:
        """Get cached pin by URL"""
        conn = sqlite3.connect(self.db_path)
        cursor = conn.cursor()

        cursor.execute("SELECT * FROM pins WHERE url = ?", (url,))
        row = cursor.fetchone()
        conn.close()

        if row:
            return self._row_to_pin(row)
        return None

    def save_style_profile(self, profile: StyleProfile):
        """Save style profile to cache"""
        # Implementation
        pass

    def get_style_profile(self, pin_id: str) -> Optional[StyleProfile]:
        """Get cached style profile"""
        # Implementation
        pass

    def save_search_results(self, query: str, pins: List[Pin]):
        """Cache search results"""
        # Implementation
        pass

    def get_search_results(self, query: str, max_age_hours: int = 24) -> Optional[List[Pin]]:
        """Get cached search results if recent enough"""
        # Implementation
        pass
```

---

## Error Handling and Recovery

### Error Handling Strategy

```python
from tenacity import retry, stop_after_attempt, wait_exponential
import logging

class PinterestError(Exception):
    """Base exception for Pinterest integration"""
    pass

class ScrapingError(PinterestError):
    """Scraping failed"""
    pass

class AnalysisError(PinterestError):
    """Analysis failed"""
    pass

class RateLimitError(PinterestError):
    """Rate limit exceeded"""
    pass

# Retry decorator for transient failures
@retry(
    stop=stop_after_attempt(3),
    wait=wait_exponential(multiplier=1, min=2, max=10),
    retry=retry_if_exception_type((RequestException, RateLimitError))
)
def scrape_with_retry(url: str) -> Pin:
    """Scrape with automatic retries"""
    try:
        return scraper.get_pin(url)
    except RateLimitError:
        logger.warning("Rate limit hit, waiting...")
        raise  # Will trigger retry
    except Exception as e:
        logger.error(f"Scraping failed: {e}")
        raise ScrapingError(f"Failed to scrape {url}") from e
```

### Graceful Degradation

```python
def analyze_with_fallback(pin: Pin) -> StyleProfile:
    """Analyze with fallback to defaults if analysis fails"""
    try:
        return analyzer.analyze_pin(pin)
    except OCRError:
        logger.warning("OCR failed, using text from metadata")
        # Use pin.title and pin.description instead
        return StyleProfile(text_content=[pin.title, pin.description])
    except ColorExtractionError:
        logger.warning("Color extraction failed, using defaults")
        # Use default color scheme
        return StyleProfile(colors=DEFAULT_COLORS)
```

---

## Performance Optimization

### 1. Parallel Processing

```python
from concurrent.futures import ThreadPoolExecutor, as_completed

def scrape_pins_parallel(urls: List[str], max_workers: int = 4) -> List[Pin]:
    """Scrape multiple pins in parallel"""
    pins = []

    with ThreadPoolExecutor(max_workers=max_workers) as executor:
        future_to_url = {executor.submit(scrape_pin, url): url
                        for url in urls}

        for future in as_completed(future_to_url):
            url = future_to_url[future]
            try:
                pin = future.result()
                pins.append(pin)
            except Exception as e:
                logger.error(f"Failed to scrape {url}: {e}")

    return pins
```

### 2. Image Processing Optimization

```python
def analyze_image_optimized(image_path: Path) -> StyleProfile:
    """Optimize image analysis with resizing"""
    img = cv2.imread(str(image_path))

    # Resize large images for faster processing
    max_dimension = 1920
    height, width = img.shape[:2]

    if max(height, width) > max_dimension:
        scale = max_dimension / max(height, width)
        new_width = int(width * scale)
        new_height = int(height * scale)
        img = cv2.resize(img, (new_width, new_height),
                        interpolation=cv2.INTER_AREA)

    # Process resized image
    return analyze_image(img)
```

### 3. Caching Strategy

```python
from functools import lru_cache

class StyleAnalyzer:
    @lru_cache(maxsize=128)
    def analyze_cached(self, image_hash: str) -> StyleProfile:
        """Cache analysis results in memory"""
        # Implementation
        pass
```

### 4. Batch Processing

```python
def generate_settings_batch(pin_urls: List[str],
                           batch_size: int = 10) -> Dict:
    """Process pins in batches to manage memory"""
    all_profiles = []

    for i in range(0, len(pin_urls), batch_size):
        batch = pin_urls[i:i+batch_size]

        # Process batch
        pins = scrape_pins_parallel(batch)
        profiles = [analyze_pin(p) for p in pins]
        all_profiles.extend(profiles)

        # Clear memory
        del pins
        gc.collect()

    return generate_settings(all_profiles)
```

---

## Security Considerations

### 1. API Key Protection

```python
from dotenv import load_dotenv
import os

# Store in .env file (never commit)
load_dotenv()
API_KEY = os.getenv("PINTEREST_API_KEY")

# Validate
if not API_KEY:
    raise ValueError("PINTEREST_API_KEY not found in environment")
```

### 2. Input Validation

```python
from pinterest_integration.utils.validators import validate_pinterest_url

def scrape_pin_safe(url: str) -> Pin:
    """Scrape with input validation"""
    # Validate URL
    if not validate_pinterest_url(url):
        raise ValueError(f"Invalid Pinterest URL: {url}")

    # Sanitize
    url = url.strip()

    # Check against blocked patterns
    if is_blocked_url(url):
        raise ValueError("URL is blocked")

    return scraper.get_pin(url)
```

### 3. Rate Limiting

```python
import time
from collections import deque

class RateLimiter:
    """Token bucket rate limiter"""

    def __init__(self, requests_per_minute: int = 200):
        self.requests_per_minute = requests_per_minute
        self.requests = deque()

    def wait_if_needed(self):
        """Wait if rate limit would be exceeded"""
        now = time.time()

        # Remove old requests (>1 minute ago)
        while self.requests and self.requests[0] < now - 60:
            self.requests.popleft()

        # Check if at limit
        if len(self.requests) >= self.requests_per_minute:
            sleep_time = 60 - (now - self.requests[0])
            if sleep_time > 0:
                time.sleep(sleep_time)

        # Record request
        self.requests.append(time.time())
```

### 4. Safe Image Handling

```python
from PIL import Image
import os

def load_image_safe(path: Path) -> Image.Image:
    """Load image with safety checks"""
    # Check file size
    max_size = 50 * 1024 * 1024  # 50MB
    if path.stat().st_size > max_size:
        raise ValueError(f"Image too large: {path}")

    # Verify it's actually an image
    try:
        img = Image.open(path)
        img.verify()  # Verify it's not corrupted
        img = Image.open(path)  # Reopen after verify
        return img
    except Exception as e:
        raise ValueError(f"Invalid image: {path}") from e
```

---

## Testing Strategy

### Unit Tests

```python
# tests/pinterest_integration/test_color_analyzer.py
import pytest
from pinterest_integration.analysis.color_analyzer import ColorAnalyzer

def test_color_extraction():
    analyzer = ColorAnalyzer()
    colors = analyzer.extract_colors("tests/fixtures/test_image.png", n_colors=5)

    assert len(colors["palette"]) == 5
    assert all(c.startswith("#") for c in colors["palette"])
    assert "text_colors" in colors
    assert "background_colors" in colors

def test_color_classification():
    analyzer = ColorAnalyzer()
    colors = ["#FFFFFF", "#000000", "#FF0000"]
    classified = analyzer._classify_colors(colors, None)

    assert "#FFFFFF" in classified["text_colors"]
    assert "#000000" in classified["outline_colors"]
```

### Integration Tests

```python
# tests/pinterest_integration/test_integration.py
import pytest
from pinterest_integration.core.pinterest_manager import PinterestManager

@pytest.mark.integration
def test_full_workflow(tmp_path):
    """Test complete scrape → analyze → generate workflow"""
    manager = PinterestManager(cache_path=tmp_path)

    # Use test fixture URL
    url = "https://pinterest.com/pin/test123"

    # Scrape (mock response)
    pin = manager.scrape_pin(url)
    assert pin.pin_id == "test123"

    # Analyze
    profile = manager.analyze_pin(pin)
    assert profile.colors is not None

    # Generate
    settings = manager.generate_settings([profile])
    assert "base_settings" in settings
    assert "text_settings" in settings
```

### Mocking External Services

```python
# tests/pinterest_integration/conftest.py
import pytest
from unittest.mock import Mock
import responses

@pytest.fixture
def mock_pinterest_api():
    """Mock Pinterest API responses"""
    with responses.RequestsMock() as rsps:
        rsps.add(
            responses.GET,
            "https://api.pinterest.com/v5/pins/test123",
            json={
                "id": "test123",
                "title": "Test Pin",
                "media": {
                    "images": {
                        "originals": {
                            "url": "https://example.com/image.jpg"
                        }
                    }
                }
            },
            status=200
        )
        yield rsps
```

---

## Deployment Considerations

### Configuration Management

```python
# pinterest_integration/config.py
from dataclasses import dataclass
from pathlib import Path
import os

@dataclass
class PinterestConfig:
    """Configuration for Pinterest integration"""

    # API settings
    api_key: str = os.getenv("PINTEREST_API_KEY", "")
    use_api: bool = True

    # Cache settings
    cache_path: Path = Path.home() / ".tiktok_slides" / "pinterest_cache"
    cache_ttl_hours: int = 24
    max_cache_size_mb: int = 1000

    # Scraping settings
    max_concurrent_requests: int = 4
    request_timeout: int = 30
    rate_limit_per_minute: int = 200

    # Analysis settings
    use_easyocr: bool = False  # True for better accuracy, False for speed
    max_image_dimension: int = 1920
    color_count: int = 5

    # Generation settings
    default_merge_strategy: str = "average"
    min_color_contrast: float = 3.0

    @classmethod
    def from_env(cls) -> 'PinterestConfig':
        """Load config from environment variables"""
        return cls(
            api_key=os.getenv("PINTEREST_API_KEY", ""),
            use_api=os.getenv("PINTEREST_USE_API", "true").lower() == "true",
            # ... load other settings
        )
```

### Docker Support

```dockerfile
# Dockerfile
FROM python:3.9-slim

# Install system dependencies
RUN apt-get update && apt-get install -y \
    tesseract-ocr \
    libgl1-mesa-glx \
    && rm -rf /var/lib/apt/lists/*

# Install Python dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application
COPY . /app
WORKDIR /app

# Run
CMD ["python", "main.py"]
```

### Environment Variables

```bash
# .env.example
PINTEREST_API_KEY=your_api_key_here
PINTEREST_USE_API=true
PINTEREST_CACHE_PATH=/var/cache/tiktok_slides/pinterest
PINTEREST_MAX_CONCURRENT=4
TESSERACT_PATH=/usr/bin/tesseract
```

---

## Implementation Roadmap

### Phase 1: Foundation (Week 1-2)
- [ ] Set up module structure
- [ ] Implement data models (Pin, StyleProfile)
- [ ] Implement cache manager
- [ ] Add Pinterest API scraper
- [ ] Add basic tests

### Phase 2: Analysis (Week 3-4)
- [ ] Implement color analyzer
- [ ] Implement text detector (Tesseract)
- [ ] Implement layout analyzer
- [ ] Add analysis tests
- [ ] Optimize performance

### Phase 3: Generation (Week 5)
- [ ] Implement settings generator
- [ ] Implement schema mapper
- [ ] Implement font matcher
- [ ] Add validation
- [ ] Test with real Pinterest data

### Phase 4: Integration (Week 6)
- [ ] Integrate with existing SlideManager
- [ ] Add CLI commands
- [ ] Update main.py
- [ ] Integration tests
- [ ] Documentation

### Phase 5: UI (Week 7-8)
- [ ] Add Streamlit Pinterest tab
- [ ] Implement search interface
- [ ] Implement preview comparison
- [ ] Implement batch processing UI
- [ ] User testing

### Phase 6: Polish (Week 9-10)
- [ ] Error handling improvements
- [ ] Performance optimization
- [ ] Security audit
- [ ] Comprehensive testing
- [ ] User documentation
- [ ] Deployment guide

### Phase 7: Advanced Features (Future)
- [ ] EasyOCR integration for better text detection
- [ ] Web scraper fallback (Selenium/Playwright)
- [ ] Style recommendation engine
- [ ] A/B testing framework
- [ ] Analytics dashboard

---

## Conclusion

This technical document provides a comprehensive implementation plan for integrating Pinterest scraping and style imitation into the TikTok Slides Generator. The architecture is designed to be modular, extensible, and maintainable.

**Key Technical Decisions:**
1. **Modular architecture** - Easy to extend and test
2. **API-first with fallback** - Reliable but flexible
3. **Caching strategy** - Performance and cost optimization
4. **Computer vision techniques** - Accurate style extraction
5. **Settings compatibility** - Seamless integration with existing system

**Next Steps:**
1. Review and approve technical approach
2. Set up development environment
3. Begin Phase 1 implementation
4. Iterate based on testing and feedback

---

**Document Version:** 1.0
**Last Updated:** 2025-11-10
**Related Documents:**
- PINTEREST_INTEGRATION_OVERVIEW.md
- CODEBASE_WALKTHROUGH.md
