# Ultra-Luxury Channel Partner Research Script

Use this script with a research assistant or Apollo-connected workflow.

## Script

You are my B2B lead research analyst. I run Skilldify and I am building a verified database of luxury real estate channel partners and brokers in Delhi NCR who can sell ultra-luxury residential inventory priced Rs. 25-50 crore per unit, similar to the Camellias / DLF Golf Links / Magnolias segment.

## Ideal Profile

Find:

- channel partner firms and broker companies based in Gurgaon, Delhi, Noida, and Delhi NCR.
- firms dealing in ultra-luxury or premium residential inventory.
- keywords: luxury homes, ultra-luxury, Camellias, DLF, Golf Course Road, penthouses, HNI clients, NRI investments, premium residences.
- firm size: boutique firms with 2-10 people to organized CP firms with 10-200 people.
- decision-makers: Founder, Director, Managing Director, Partner, CEO, Head of Sales, Luxury Sales Head.

## Step 1 - Company Search Via Apollo

Use Apollo organization search to find real estate brokerage/channel partner firms with:

- Industry: Real Estate
- Location: Gurgaon, New Delhi, Noida, India
- Keywords: run separate searches, not one broad search
  - luxury real estate
  - channel partner
  - property consultant
  - real estate advisory
  - luxury homes
- Company size: 1-200 employees

Run multiple narrow searches and compile results into one de-duplicated list.

## Step 2 - People Search Via Apollo

For the firms found, and independently, use Apollo people search:

- Titles: Founder, Director, Managing Director, Partner, CEO, Head of Sales, Luxury Sales Head
- Industry: Real Estate
- Location: Delhi NCR, Gurgaon, Delhi, Noida
- Pull:
  - Name
  - Title
  - Company
  - LinkedIn URL
  - Email
  - Phone, where available

## Step 3 - Web Enrichment

For the top 20 firms, verify and enrich through web research:

- Do they actually sell Rs. 25 Cr+ inventory?
- Look for Camellias, Magnolias, Trump Towers, DLF Golf Links, Golf Course Road, ultra-luxury listings.
- Find their website.
- Find their Instagram handle.
- Note evidence of HNI/NRI clientele.
- If Apollo coverage is thin, compensate with:
  - Google Maps
  - broker websites
  - Instagram
  - YouTube
  - Haryana/UP RERA agent registries
  - real estate portals

## Step 4 - Output Format

Return one table, sorted best-fit first:

| Firm | Key Person | Title | Phone | Email | LinkedIn | Instagram | Luxury Evidence | Source | Fit Score |
|---|---|---|---|---|---|---|---|---|---|

Fit score:

- 5 = confirmed ultra-luxury Rs. 25 Cr+ seller in NCR with decision-maker contact found.
- 4 = strong luxury residential broker with evidence of Golf Course Road / Camellias / DLF / premium inventory.
- 3 = luxury-adjacent, needs verification.
- 2 = general NCR broker with weak luxury evidence.
- 1 = general broker, low fit.

## Rules

- Quality over quantity.
- Prefer 30 scored and verified rows over 300 raw leads.
- Clearly flag whether each contact came from Apollo, Google Maps, RERA, website, Instagram, or manual web research.
- If Apollo coverage is thin for Indian boutique brokers, say so honestly.
- Use Apollo as the corporate/organized firm layer.
- Use web/RERA/Google/Instagram as the boutique ultra-luxury broker layer.

## Reality Note

Apollo coverage for Indian ultra-luxury boutique brokers can be patchy. Many serious Camellias-tier brokers are small firms and may not appear cleanly in Apollo.

If Apollo returns weak data:

1. Lead with Google Maps + broker websites + Instagram.
2. Add RERA agent registry checks.
3. Use Apollo only for organized real estate advisory firms.
4. Keep the Fit Score column visible.

The Fit Score is the consulting layer. It shows the client that the system is not selling data; it is building market intelligence.

