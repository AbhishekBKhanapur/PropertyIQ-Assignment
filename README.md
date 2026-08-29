# Data Visualization Lab & Sprints (UE24CS342AA9)

## Comprehensive Technical Overview, Execution Instructions, Visual Encoding Rules, and Analytical Solutions

This README provides the setup requirements, dataset checklist, sprint summaries, visualization taxonomy, analytical findings, and verification instructions for the five Unit 1 Data Visualization labs.

---

## 1. Environment & Setup

Ensure **Python 3.9+** is installed along with the required analytical and plotting libraries.

### Install Required Libraries

```bash
pip install numpy pandas matplotlib seaborn statsmodels pillow
```

### Dataset Checklist

Place the following CSV files in the working directory alongside the notebooks/scripts:

- `apple_products_pricing_2020_2026.csv`
- `whr2015.csv`
- `melb_data.csv`  
  - Used for both **PropertyWise** and **PropertyIQ** activities.

Synthetic datasets for **QuickCart** and **PropertyIQ fallback** are generated inline within the scripts.

---

# 2. Sprint Index & Technical Summaries

## Module 1: The 20-Minute Apple Pricing Sprint

### Core Focus

- Visual encodings
- Marks and channels
- Bijective scales
- Principle of Proportional Ink

### Key Visualizations

#### 1. Zero-Baseline Horizontal Bar Chart

The x-axis is explicitly anchored at **x = 0** to prevent artificial magnification of price differences between:

- Mac
- iPhone
- iPad
- Watch

**Key rule:** Never truncate bar axes.

#### 2. Continuous Time-Series

Uses unbroken lines over time rather than isolated points. This communicates the rate of change across hardware release cycles.

#### 3. Multi-Variable Bubble Chart

Encodes multiple variables simultaneously:

- **Rating:** x-position, continuous
- **Current Price:** y-position, continuous
- **Reviews Count:** marker area, using square-root scaling
- **Category:** color hue

### Key Rule

Continuous variables should be mapped to continuous channels such as:

- Position
- Area
- Luminance

Avoid mapping continuous variables to discrete channels such as:

- Marker shape
- Line style

---

## Module 2: The Policy Briefing — Color Theory

### Core Focus

- Sequential scales
- Diverging scales
- Qualitative scales
- Accent scales
- Perceptual distortion
- Avoiding rainbow/jet colormaps

### Key Visualizations

#### 1. Sequential Palette

Recommended palettes:

- `Blues`
- `YlGnBu`

Used for:

- GDP per Capita
- Factor heatmaps

These are appropriate when the data is strictly non-negative and has no meaningful zero-centered divergence.

#### 2. Qualitative Palette

Uses `tab10` for global regions.

This provides distinct hues for categorical groups while maintaining reasonably balanced perceptual lightness.

#### 3. Centered Diverging Scale

Uses:

- `TwoSlopeNorm`
- `RdBu_r`

The global mean freedom deviation is anchored at **zero**.

Interpretation:

- Positive deviation → one hue family
- Negative deviation → contrasting hue family
- Zero → neutral midpoint

#### 4. Accent Scale

Baseline categories are muted using:

```text
#d9d9d9
```

Extreme outliers are highlighted using:

```text
#D55E00
#0072B2
```

This creates a visual hierarchy where attention is directed toward unusual observations.

#### 5. Luminance Audit

The perceptual flaws of the `jet` colormap can be demonstrated using ITU-R BT.709 luminance:

```text
Y = 0.2126R + 0.7152G + 0.0722B
```

Because `jet` has non-monotonic lightness, it can create false visual boundaries.

**Recommended replacement:** `viridis`

---

## Module 3: QuickCart Delivery Analytics

### Core Focus

- Histograms
- Bin-width sensitivity
- Kernel Density Estimation (KDE)
- Bandwidth tuning
- Categorical proportion decoding

### Key Visualizations

#### 1. Parametric Histograms & KDE

Compare different histogram bin counts:

- 50 bins
- 20 bins
- 4 bins

Compare KDE bandwidth settings:

- `bw_adjust = 0.2`
- `bw_adjust = 1.0`
- `bw_adjust = 2.5`

### Operational Findings

The delivery-time distribution is **bimodal**.

#### Peak 1: Express Deliveries

Approximately:

```text
~5 hours
```

#### Peak 2: Standard Deliveries

Approximately:

```text
~18–22 hours
```

An excessively large KDE bandwidth such as:

```text
bw_adjust = 2.5
```

over-smooths the distribution and can completely obscure the dual operational structure.

### Proportion Comparisons

Compare:

- Pie charts
- Stacked bars
- Side-by-side bars

The analysis indicates that the **South Region has the highest delay rate**.

For comparison tasks, side-by-side bars generally outperform pie charts because values can be decoded using a common aligned scale.

---

## Module 4: PropertyWise Advisors — Investment Analysis

### Core Focus

- Bivariate associations
- Correlation caveats
- Time-series aggregation
- Trend smoothing
- Moving Average vs. LOESS

### Key Visualizations

#### 1. Faceted Scatter Plot

Plot:

```text
Landsize vs. Price
```

Condition the visualization by property type:

- House
- Unit
- Townhouse

#### 2. Smoothed Trajectory Plot

Plot monthly median prices with:

1. Raw monthly median prices
2. 3-month rolling Moving Average
3. LOESS regression curve

Recommended LOESS parameter:

```text
frac = 0.4
```

### Analytical Takeaways

- Land size strongly influences valuation for freestanding houses.
- Land size shows near-zero correlation with price for units.
- Correlation should not automatically be interpreted as causation.

### Smoothing Caveats

A moving average introduces phase lag.

For a window size `w`, the approximate lag is:

```text
(w - 1) / 2 months
```

LOESS can capture non-linear turning points more effectively, but requires caution near the boundaries because of edge effects.

---

## Module 5: PropertyIQ — 20-Minute Real Estate Sprint

### Core Focus

- Exploratory vs. explanatory workflows
- Chart selection taxonomies
- Graphic raster formats
- Separation of content from styling

### Key Visualizations

#### 1. Categorical Comparison

Horizontal bar chart showing:

```text
Regional Median House Prices
```

#### 2. Bivariate Association

Scatter plot showing:

```text
Land Size vs. Transaction Price
```

#### 3. Univariate Distribution

Histogram showing the distribution of property valuations.

The valuation distribution is **right-skewed**.

### Format & Architecture Rules

#### PNG vs. JPEG

**PNG**

- Lossless compression
- Preserves crisp edges
- Preserves typography well
- Suitable for charts, diagrams, and presentations

**JPEG**

- Lossy compression
- Uses discrete cosine transform (DCT) based compression
- Can introduce ringing and compression artifacts around lines and text

For analytical graphics containing text and sharp lines, PNG is generally preferable.

### Content vs. Design Separation

Themes such as:

- Seaborn themes
- ggplot-style themes

modify visual hierarchy and presentation without changing the underlying data arrays.

This demonstrates the importance of separating:

1. **Data/content**
2. **Visual encoding**
3. **Styling/design**

---

# 3. Visualization Taxonomy & Encoding Reference

| Analytical Task | Recommended Mark & Channel | Colormap / Scale Strategy | Critical Pitfalls to Avoid |
|---|---|---|---|
| Compare Discrete Groups | Bar length / Aligned Position | Single hue or categorical (`tab10`) | Truncated baseline (`x0 ≠ 0`), vertical label clutter |
| Chronological Change | Connected Line / Position | Categorical palette across series | Disconnected scatter points, filled area without zero anchor |
| Continuous Relationships | 2D Scatter / `(x, y)` coordinates | Optional size (`s ∝ √value`), hue | Mapping continuous data to marker shapes or line styles |
| Univariate Distribution | Histogram / KDE Area | Uniform monochromatic fill | Over-smoothing multimodal peaks, inadequate bin counts |
| Divergence from Baseline | Bar / Heatmap Cell | Centered Diverging (`TwoSlopeNorm`) | Uncentered min-to-max scales that skew the neutral zero point |
| Subgroup Proportions | Side-by-side or Stacked Bar | Sequential or distinct categorical | Multi-slice pie charts across multiple comparative panels |

---

# 4. Execution & Verification

Run the test suite across all notebooks.

## Step 1: Kernel Restart

In Jupyter or VS Code:

```text
Kernel → Restart and Run All Cells
```

This ensures that notebooks execute from a clean state without depending on variables created during previous interactive sessions.

## Step 2: Assertion Check

Verify that:

- Figures display correctly.
- Text labels do not overlap.
- Legends are readable.
- Colorbars contain appropriate units.
- Non-zero baseline warnings are eliminated.
- Continuous variables use appropriate continuous visual channels.
- Categorical variables use appropriate categorical encodings.

## Step 3: Export Check

Verify that generated graphic artifacts include:

```text
.png
.svg
```

For executive slide decks and high-quality outputs, use a DPI of at least:

```text
≥ 110 DPI
```

---

# 5. Quick Reference — Core Rules

### Bar Charts

- Always use a zero baseline.
- Do not truncate axes.
- Prefer horizontal bars when category labels are long.

### Line Charts

- Connect observations when showing chronological change.
- Keep time on an ordered continuous axis.
- Avoid disconnected points when the purpose is to show a trajectory.

### Scatter Plots

- Use x/y position for continuous variables.
- Use size and hue carefully for additional variables.
- Avoid shapes or line styles for continuous numerical variables.

### Histograms & KDE

- Test multiple bin counts.
- Check sensitivity to bin width.
- Tune KDE bandwidth.
- Be especially careful when distributions are multimodal.

### Color

- Use sequential palettes for ordered, non-negative values.
- Use diverging palettes when there is a meaningful midpoint.
- Use qualitative palettes for categorical groups.
- Use accent colors to highlight important observations.
- Avoid `jet`/rainbow palettes for quantitative data.
- Prefer perceptually uniform palettes such as `viridis`.

### Smoothing

- Moving averages are simple but introduce lag.
- LOESS can capture non-linear patterns.
- Be cautious about LOESS boundary effects.

### Graphics

- Prefer PNG for crisp analytical graphics.
- Use SVG when vector output is required.
- Export at high enough DPI for presentations.
- Keep data/content separate from styling.

---

# 6. Final Verification Checklist

Before submitting the Unit 1 labs, confirm:

- [x ] Python 3.9+ is installed.
- [x ] All required libraries are installed.
- [x ] All required CSV datasets are available.
- [x ] All notebooks execute successfully after a kernel restart.
- [x ] Bar charts use a zero baseline.
- [x ] Time-series plots use connected lines.
- [x ] Continuous variables use continuous visual channels.
- [x ] Appropriate sequential/diverging/qualitative palettes are used.
- [x ] `jet` is avoided for quantitative data.
- [x ] Histogram bin sensitivity has been examined.
- [x ] KDE bandwidth sensitivity has been examined.
- [x ] Bimodal delivery structure is preserved.
- [x ] Property analysis accounts for property type.
- [x ] Moving-average lag is acknowledged.
- [x ] LOESS edge effects are considered.
- [x ] PNG/SVG exports are generated correctly.
- [x ] Export quality is at least 110 DPI.
- [x ] Labels, legends, and colorbars are readable.
- [x ] No major overlaps or visual encoding warnings remain.

---

## Unit 1 Deliverables

The five sprint modules covered in this README are:

1. **Apple Pricing Sprint**
2. **Policy Briefing — Color Theory**
3. **QuickCart Delivery Analytics**
4. **PropertyWise Advisors Investment Analysis**
5. **PropertyIQ Real Estate Sprint**

Together, these labs cover the core principles of data visualization: visual encoding, scale selection, color theory, distribution analysis, bivariate relationships, smoothing, categorical comparison, graphic formats, and effective analytical communication.

## Assignment Submission
Completed the PropertyIQ Data Visualization assignment.
