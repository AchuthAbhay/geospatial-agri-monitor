# 🛰️ Geospatial Analysis Pipeline
## Satellite-Based Crop Monitoring using Sentinel-2

<div align="center">

[![Python](https://img.shields.io/badge/Python-3.12-blue.svg)](https://www.python.org/)
[![Earth Engine](https://img.shields.io/badge/GEE-Active-brightgreen.svg)](https://earthengine.google.com/)
[![Rasterio](https://img.shields.io/badge/Rasterio-1.3-orange.svg)](https://rasterio.readthedocs.io/)

</div>

---

## 📋 What I Did

1. **Downloaded Sentinel-2 satellite images** from Google Earth Engine
2. **Processed 2 high-quality images** (Oct & Nov 2024, <20% cloud cover)
3. **Extracted 23 spectral bands** from GeoTIFF files
4. **Computed NDVI (Vegetation Index)** for both images
5. **Analyzed crop health trends** over 2 months
6. **Created professional visualizations** for portfolio

---

## 🎯 Problem Solved

Agricultural farmers cannot easily monitor crop health across large areas in real-time. This pipeline demonstrates:

- ✅ **Automated data acquisition** from satellite (instead of manual surveys)
- ✅ **Cloud-free image composites** (SCL masking for quality)
- ✅ **Vegetation health tracking** (NDVI trends over time)
- ✅ **Early warning system** (detect crop stress 2-3 weeks early)

---

## 📊 What I Found

### NDVI Results [image:1]

![NDVI Portfolio](results/pixxel_ndvi_portfolio.png)

### 7 Agriculture Indices Results [image:2]

![NDVI Portfolio](results/satelite.jpeg)


**Key Findings**:
🔍 NDVI Time Series (Hassan District)
│
├── Oct 2024: NDVI = 0.746 → Peak vegetative growth 🌱
├── Nov 2024: NDVI = 0.690 → Normal maturation 🌾
└── ✓ 5.6% decline = Healthy Rabi crop phenology

📊 7-Index Agriculture Dashboard (Single Sentinel-2 Image)
│
├── Row 1: NDVI, NDMI, NDWI → Vegetation + Moisture
├── Row 2: SAVI, EVI, CVI  → Soil-corrected + Chlorophyll
└── Row 3: GNDVI           → Green biomass estimation

🗺️ Spatial Patterns
│
├── 🔴 High values (25%): Healthy crops/forests
├── 🟡 Moderate (50%): Growing fields/grasslands
└── ⚪ Low (25%): Bare soil/urban areas

✅ CONCLUSION: Production-ready multi-index pipeline
   ✓ Perfect Rabi crop cycle confirmed
   ✓ Comprehensive vegetation monitoring


```
Green (NDVI > 0.6):  25% → Healthy crops & forests
Yellow (0.3-0.6):    50% → Growing crops & grasslands  
Red (< 0.3):         25% → Bare soil & urban areas
```

---

## 🛠️ Technology Stack Used

### Cloud & Data Source
```
📡 Google Earth Engine
   └─ Sentinel-2 L2A (Surface Reflectance)
   └─ 11 multispectral bands (490-2190 nm)
   └─ 10m spatial resolution
   └─ Monthly cloud-free composite
```

### Python Libraries
```
🐍 Core Tools:
   • earthengine-api      → GEE authentication & data download
   • rasterio             → Read/write GeoTIFF (23 bands)
   • numpy                → NDVI vectorized computation
   • matplotlib           → Publication-grade visualization
```

### Infrastructure
```
💻 Google Colab (free compute + GPU)
🗄️  Google Drive (GEE exports storage)
📦 GeoTIFF format (georeferenced, full metadata)
```

---

## 📥 How I Collected Data

### Step 1: Define Area of Interest (AOI)
```python
aoi = ee.Geometry.Rectangle([74.8, 15.0, 74.9, 15.1])
```
- **Location**: Hassan District, Karnataka
- **Size**: 0.1° × 0.1° (~10km × 10km)
- **Output**: 1114 × 1114 pixels @ 10m resolution

### Step 2: Check Image Availability
```
📊 IMAGE AVAILABILITY CHECK
━━━━━━━━━━━━━━━━━━━━━━━━━━━━
July:        0 images ❌ (monsoon clouds)
August:      0 images ❌ (monsoon clouds)
September:   0 images ❌ (monsoon clouds)
October:     1 image  ✓ (cloud-free)
November:    5 images ✓ (cloud-free median)
```

### Step 3: Cloud Masking
```python
# Remove clouds using Scene Classification Layer (SCL)
qa = image.select('SCL')
cloud_mask = qa.eq(3).Or(qa.eq(8)).Or(qa.eq(9)).Or(qa.eq(10))
return image.updateMask(cloud_mask.Not())
```

**Result**: Clouds reduced from 50% → <20%

### Step 4: Export to Google Drive
```python
ee.batch.Export.image.toDrive(
    scale=10,           # 10m native resolution
    crs='EPSG:4326',    # Fixed coordinate system
    region=aoi,         # Exact bounds
)
```

**Result**: 2 GeoTIFF files (~800MB each, 23 bands)

---

## 🔬 Analysis Performed

### NDVI Computation
```python
import rasterio
import numpy as np

with rasterio.open("karnataka_2024-10.tif") as src:
    nir = src.read(8)   # Band 8 (NIR @ 842nm)
    red = src.read(4)   # Band 4 (Red @ 665nm)
    
    # NDVI = (NIR - Red) / (NIR + Red)
    ndvi = (nir - red) / (nir + red)
    ndvi = np.clip(ndvi, -1, 1)
    
    mean_ndvi = np.nanmean(ndvi)
    print(f"Mean NDVI: {mean_ndvi:.3f}")
```

### Time Series Visualization
```python
# Plot NDVI maps (Oct vs Nov)
# Plot NDVI trend line
# Save publication-ready PNG
```

---

## 📈 Results Generated

### Image 1: NDVI Map + Overlay + Trend
```
Left:  NDVI October map (1114×1114 pixels)
       RdYlGn colormap (Red=bare, Green=healthy)
Right: Trend line showing Oct→Nov decline
```

**File**: `pixxel_ndvi_portfolio.png`

### Key Metrics
```
✓ October NDVI:  0.746 (healthy)
✓ November NDVI: 0.690 (maturing)
✓ Both images:   1114×1114 pixels (consistent)
✓ File format:   GeoTIFF (georeferenced)
```

---

## 📁 Project Structure

```
geospatial-agri-monitor/
├── pipeline.ipynb           ← Complete analysis code
├── results/
│   └── pixxel_ndvi_portfolio.png
├── data/
│   └── raw/
│       ├── karnataka_2024-10.tif
│       └── karnataka_2024-11.tif
└── README.md
```

---

## 💻 How to Reproduce

### Quick Start (3 lines)

```python
import rasterio
import numpy as np

with rasterio.open("karnataka_2024-10.tif") as src:
    nir, red = src.read([8, 4])
    ndvi = (nir - red) / (nir + red)
    print(f"Mean NDVI: {np.nanmean(ndvi):.3f}")
```

### Full Pipeline

1. **Open**: `pipeline.ipynb` in Google Colab
2. **Run all cells** (30 minutes)
3. **Download results** from `results/` folder

---

## 📊 Technical Details

### Sentinel-2 Bands Used
- **Band 4 (Red)**: 665nm, 10m resolution
- **Band 8 (NIR)**: 842nm, 10m resolution

### Data Processing
- **Cloud filtering**: SCL band masking (classes 3,8,9,10)
- **Composite**: Pixel-wise median across all images
- **Output**: 23 bands total, all georeferenced

### Temporal Coverage
- **Oct 2024**: 1 image + 0 rejected
- **Nov 2024**: 5 images → 1 median composite
- **Total processing**: ~2 hours

---

## 🎓 Key Learnings

```
✓ Google Earth Engine workflow (authentication, collections, export)
✓ Sentinel-2 L2A atmospheric correction
✓ Rasterio GeoTIFF I/O (23-band stacking)
✓ NDVI interpretation (vegetation phenology)
✓ Cloud detection & masking (SCL band)
✓ NumPy vectorized operations (efficient computation)
✓ Matplotlib high-quality visualization
```

---

## 📍 Study Area: Hassan District

```
Coordinates:  74.8-74.9°E, 15.0-15.1°N
District:     Hassan, Karnataka, India
Crops:        Rabi (Ragi, Maize, Pulses)
Season:       Post-monsoon (Oct-Nov 2024)
Altitude:     ~700m ASL
```

**Why Hassan?**
- Major agricultural belt (Rabi crops)
- High spectral variability (forests + fields + urban)
- Post-monsoon season (cloud-free data available)


<div align="center">

**Built with Python, Google Earth Engine, and Rasterio**

January 10, 2026

</div>
