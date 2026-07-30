# Rideshare Pricing & Weather Analysis (Boston, MA)

## Overview
Analysis of Uber and Lyft ride data from Boston, MA (Nov-Dec 2018) to explore pricing patterns across service tiers and test whether adverse weather correlates with surge pricing — a hypothesis based on firsthand experience as a rideshare/delivery driver (Uber, 8+ years; GrubHub, ~5 years).

## Business Questions
1. How does price vary by service tier and distance?
2. How does average pricing compare between Uber and Lyft overall?
3. Does surge pricing increase during adverse weather conditions?

## Data Source
Kaggle: [Uber and Lyft Dataset, Boston MA](https://www.kaggle.com/datasets/brllrb/uber-and-lyft-dataset-boston-ma)
- Original size: 693,071 rows, 57 columns
- Cleaned size: 637,976 rows, 20 columns

## Data Cleaning Process
- Reduced from 57 to 20 relevant columns (removed redundant weather sub-metrics)
- Removed 55,095 rows missing `price` — all belonged to the "Taxi" product type, which doesn't report upfront pricing (explainable, not an error)
- Verified zero duplicate rows
- Verified no impossible values (price, distance, and surge multiplier all fell within realistic ranges)

## Data Integrity Check
Ride-type counts (e.g., UberX, Lyft, Black SUV) were suspiciously uniform (~55K per Uber tier, ~51K per Lyft tier), suggesting the dataset was built using **controlled/balanced sampling** rather than organic ride volume. To verify the underlying price data was still trustworthy, I spot-checked prices at minimum distance (~0.02 mi) and maximum distance (~7.86 mi) across tiers — in both cases, prices scaled logically by vehicle tier (Pool/Shared cheapest, Black SUV most expensive), consistent with real-world rideshare pricing. **Conclusion: category counts were artificially balanced during collection, but price values themselves are real and internally consistent.**

## Findings

### 1. Price by Service Tier
Pricing follows a clear, logical hierarchy: premium tiers (Lux Black XL, Black SUV) average $30+, while budget/shared tiers (UberPool, Shared, Lyft) average $5-10.

### 2. Uber vs. Lyft
On average, **Lyft rides were more expensive than Uber** ($17.50 vs. $15.50) across this dataset.

### 3. Weather and Surge Pricing
**Hypothesis:** Based on firsthand experience watching real-time surge maps light up during bad weather and events, I expected adverse weather (rain, fog, drizzle) to correlate with higher surge multipliers.

**Result:** No meaningful pattern was found — average surge multiplier across all weather conditions clustered tightly between 1.013 and 1.016, with Foggy conditions showing the *highest* average surge and Rain/Drizzle among the *lowest* — the opposite of the expected direction.

**Why this dataset likely couldn't confirm it:**
- The dataset only spans ~6 weeks in Boston (Nov-Dec 2018), missing the seasonal extremes (e.g., major snowstorms) that would more strongly test the hypothesis
- Averaging surge across all rides in a weather category may smooth out short, localized surge spikes that are more visible in real-time (e.g., a 10-minute spike near a stadium during a storm)
- There may be a gap between the surge visualization drivers see on the app (which may partly function as a driver-attraction incentive) and the `surge_multiplier` actually charged to riders

## Conclusion
This project demonstrates a full data cleaning and verification workflow, including catching and explaining an artificially balanced sampling pattern before trusting the data. While the price/tier findings are solid and verified, the weather/surge hypothesis — grounded in real field experience — was not confirmed by this specific dataset, likely due to its limited time span and geographic scope. Future work should test this hypothesis using a longer-duration, multi-season dataset (e.g., NYC FHV trip data, 2019-2022) with real seasonal weather extremes.

## Tools Used
Python (Pandas, Matplotlib), Google Colab
