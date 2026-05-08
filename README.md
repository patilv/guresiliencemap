# Higher-Ed Resilience Map

A researcher's read of Kyle Saunders' (2026) *Mapping the Structural Divide* framework, with a five-archetype cluster analysis layered on top.

**Live site:** https://patilv.github.io/guresiliencemap/

## What this is

A single-page interactive analysis of 1,556 U.S. four-year nonprofit institutions, plotted on Kyle Saunders' two composite axes — **Institutional Resilience** and **Post-College Market Position** — and re-grouped via k-means clustering into five interpretable archetypes. Gonzaga University is highlighted as a reference point.

The page is intended for collegial conversation among faculty and program leaders. It is written from a researcher's perspective, not as institutional advocacy.

## Acknowledgement

Everything substantive on this page comes from the work of **Kyle Saunders** (Department of Political Science, Colorado State University). The two-axis framework, the eight component indicators, the AI exposure pipeline (CIP–SOC crosswalk weighted by O*NET task structure and entry-level job zones), the GASB/FASB finance correction, the 18-specification sensitivity analysis, and the public dataset are all his.

The only original contributions of this page are:
1. K-means clustering (k=5) on the eight standardized component scores
2. A 2-D PCA projection for visualization
3. A Gonzaga radar profile against cluster mean and national median

If you find this useful, please send people to the original work:
- **Working paper & interactive tool:** https://kylesaunders.com/university-map
- **Substack essay:** https://kylesaunders.substack.com/p/the-bifurcation-of-higher-education

## Public data sources

IPEDS (HD2024, F1A/F2 finance, EFFY, C2024_A), College Scorecard, 2025 Carnegie Classification (IC2025, RAD, SAEC), WICHE *Knocking at the College Door* 11th edition, U.S. Census PSEO, O*NET v29, NCES CIP–SOC crosswalk (2020), Anthropic Economic Index (Aug 2025).

## Caveats

- Cross-sectional analysis; not a closure prediction model.
- The AI exposure component captures structural task susceptibility, not curricular adaptation.
- Quadrant placement is one analytical lens, not a comprehensive assessment of institutional value or mission quality.
- Saunders' supplementary materials list a longer set of caveats; please read them.

## License / use

This page redistributes Saunders' publicly released dataset under his stated terms. Original cluster labels and visualization code in this repository are released under MIT for reuse with attribution.
