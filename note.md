# 📝 Note: Multi-Store Retail Analytics with Holiday and External Factor Impact

## Methodology

### 1. Data Preparation
- `Walmart.csv` containing 6435 rows (45 Stores over 143 weeks).
- Evaluated performance tiers and macro-economic factors.

## Key Findings
| Metric | Value |
|--------|-------|
| Top Store | Store 20 ($301M Total Sales) |
| Holiday Uplift | +6.7% average over normal weeks |
| Top Holiday | Thanksgiving (+24.3% uplift) |
| Macro Impact | Very weak correlation with Unemployment (-0.11) and CPI (0.07) |

## 💡 5 Operational Insights
1. **Thanksgiving Dominance:** Thanksgiving (and Black Friday) is the single most critical week for revenue generation.
2. **Christmas Lull:** The week of Christmas actually underperforms normal weeks, likely because purchasing is front-loaded into early December.
3. **Macro Resilience:** Retail sales in this dataset show surprising resilience to external factors like unemployment and fuel price fluctuations.
4. **Store Segmentation:** The gap between the Top 10 and Bottom 10 stores is massive (e.g. Store 20 vs Store 33), indicating vastly different target markets or foot traffic.
5. **YoY Growth Focus:** Store tiering allows managers to identify which mid-tier stores have the highest YoY growth and allocate marketing budget efficiently.

## Technical Stack
- **Python 3.13**: pandas, matplotlib, seaborn
*Analysis completed June 2026*
