# Smartphone Launch & Variant Catalog — Agent Memory & Workflow

Use this file as a reusable instruction set whenever you need to generate a complete, verified list of officially launched smartphones and their RAM/storage variants (e.g., `4/64`, `4/128`, `8/256`, `12/1TB`) for a rolling time window (default: last 3 years in India).

## Quick Reuse Prompt

Paste this alongside this file in a future chat:

> Using `SMARTPHONE_LIST_MEMORY.md`, compile a complete, verified list of all smartphones officially launched in `[REGION: India]` from `[START_MONTH YYYY]` to `[END_MONTH YYYY]` across all major brands available on major online retail platforms. Output as `[FORMAT: .txt / .csv]` saved to `[OUTPUT_FILENAME]`. Exclude feature phones, tablets, rumors, and e-commerce company names from the output.

---

## Strict Rules

1. **Smartphones only**: Include consumer smartphones actually launched and released within the target region and date window. Exclude feature phones, hybrid keypad phones, tablets, laptops, and wearables.
2. **No rumors or unlaunched models**: Exclude leaks, certification-only filings, cancelled models, and China/global-only models that never officially launched in the target region.
3. **No e-commerce company names**: Do not hardcode, cite, or output specific e-commerce company or retail-chain names in the catalog or reusable templates. Use neutral labels such as `Online Retail`, `Official Brand Channel`, or omit the channel column if not requested.
4. **No fabricated data**: Every model name, launch month, and RAM/storage variant must be verified from reputable sources (official brand sites/press rooms, established tech news outlets, independent hardware specification databases, and public online retail listings). If a variant has conflicting or single-source data, mark it `[unverified]` instead of guessing.
5. **Physical RAM only**: Record only physical RAM. Never inflate RAM with virtual, extended, dynamic, or software-expanded RAM marketing figures (e.g., `4GB + 4GB virtual` must be written as `4`, not `8`).
6. **Regional SKUs only**: Do not copy global or overseas RAM/storage configurations unless confirmed to be officially sold in the target region.
7. **Post-launch SKUs matter**: Check for extra RAM/storage variants added weeks or months after the initial launch announcement, not just day-one launch SKUs.
8. **Color-only editions**: Do not list color refreshes as separate models. List special/limited editions separately only when they are distinct retail SKUs (e.g., unique bundle, edition name, or exclusive RAM/storage configuration).

---

## RAM / Storage Variant Format

- Standard format: `RAM/Storage` in GB without units, separated by `, ` and sorted ascending by RAM, then storage.
  - Examples: `2/32`, `3/64`, `4/64`, `4/128`, `6/128`, `6/256`, `8/128`, `8/256`, `8/512`, `12/256`, `12/512`, `16/512`, `24/1TB`.
- Storage of 1 TB or more: use `TB` suffix (`12/1TB`, `12/2TB`, `16/1TB`).
- **Brands that do not officially advertise RAM** (such as Apple): verify actual hardware RAM via reliable spec databases/teardowns and note this clearly in the file header. If RAM cannot be verified, list storage only (`128GB, 256GB, 512GB, 1TB`) rather than guessing.
- Append `[unverified]` immediately after any uncertain variant (e.g., `4/64, 4/128 [unverified]`).

---

## Standard Output Format (`.txt`)

Use clean UTF-8 plain text with this structure:

1. **Header block**:
   - Title, compiled date, exact time window, scope, format legend, RAM/virtual-RAM note, and disclaimer on stock/SKU changes.
2. **Brand-wise summary table**:
   - Total model count per brand broken down by year, plus grand total across all active brands.
   - Explicitly record `0` for major brands with no confirmed launches in the window rather than skipping them silently.
3. **Brand sections** (major brands first, numbered sequentially):
   - Sub-grouped by year, newest first (`[YYYY]`), sorted descending by launch month.
   - Standard line template:
     `- Model Name — 4/64, 4/128 | Mon YYYY`
   - Optional extended line template (only when availability channel is requested, kept company-neutral):
     `- Model Name — 4/64, 4/128 | Mon YYYY | Online Retail`
   - Optional minimal line template (copy-paste ready):
     `- Model Name — 4/64, 4/128`
4. **`NOTES & EXCLUSIONS` footer**:
   - Boundary pre-window launches (e.g., late December of the previous year).
   - Upcoming post-window launches already teased/announced (if an announced model has a sale date right after the window closes, label it explicitly).
   - Offline-only / enterprise-only exclusions.
   - Notable global-only / cancelled / skipped model numbers verified as absent.
   - Special/limited edition clarifications (bundled or colorway SKUs).
   - Verification note reminding readers that online stock and variant availability fluctuate over time.

*(Optional `.csv` export columns: `Brand,Year,LaunchMonth,Model,Variants,Notes`.)*

---

## Master Brand & Series Checklist

Organize research into parallel batches so each batch searches thoroughly **per brand, per series, and per year** without missing sub-brands or overflowing context. Always also run a final sweep for newly emerged smartphone brands since the last run.

### Batch 1 — Samsung
- `Galaxy S` (base, `+`, `Ultra`, `Edge`, `FE`)
- `Galaxy Z` (`Fold`, `Flip`, `Flip FE`, `Ultra`, foldables)
- `Galaxy A` (4G & 5G tiers: `A0x` to `A5x`)
- `Galaxy M` (online value series, 4G & 5G)
- `Galaxy F` (online value series, 4G & 5G)

### Batch 2 — Apple, Google Pixel, Nothing, CMF by Nothing
- **Apple**: `iPhone` base, `Plus` / `Air`, `Pro`, `Pro Max`, `e` / budget line, foldables
- **Google Pixel**: `a` series, base, `Pro`, `Pro XL`, `Pro Fold`
- **Nothing**: numbered flagships, `a`, `a Pro`, `a Lite`, `b`, `c`, distinct retail editions
- **CMF by Nothing**: numbered & `Pro` smartphones

### Batch 3 — Xiaomi & Redmi
- **Xiaomi**: flagship numbered, `Ultra`, `T`, `CIVI`, limited editions
- **Redmi**: `Note` series (base, `SE`, `Pro`, `Pro+`, `Pro Max`), numbered series (4G & 5G), `C` series, `A` series (4G & 5G), `Turbo`

### Batch 4 — POCO, Honor, ASUS, HMD / Nokia, Ai+
- **POCO**: `F`, `X` (base, `Neo`, `Power`, `Pro`, `Pro Max`), `M` (base, `x`, `Plus`, `Power`, `Pro`), `C`
- **Honor**: numbered series, `X` series, `Magic` series
- **ASUS**: gaming and compact/Ultra flagships (verify local online release — often absent in some years)
- **HMD / Nokia**: smartphones only (strictly exclude keypad/feature phones and hybrid non-Android phones)
- **Ai+ (NxtQuantum)**: `Pulse`, `Nova`, `NovaFlip` and newer lines

### Batch 5 — OnePlus & Motorola
- **OnePlus**: flagship numbered, `R`, `s` / `T`, foldables (`Open`), `Nord`, `Nord CE` (base, `Lite`), budget `N` series
- **Motorola**: `Signature`, `Razr` (flip & fold), `Edge` (base, `Fusion`, `Neo`, `Stylus`, `Pro`, `Pro+`, `Max`, `Ultra`), `G` series (base, `s`, `Power`, `Max`), `E` series, `ThinkPhone`

### Batch 6 — Realme
- `GT` series (base, `T`, `Pro`, special editions)
- Numbered series (base, `+`, `x`, `T`, `Lite`, `Pro`, `Pro+`, `Pro Lite`, special editions)
- `P` series (base, `x`, `R`, `s`, `Lite`, `Power`, `Pro`, `Ultra`)
- `Narzo` series (numbered, `x`, `Lite`, `Turbo`, `Power`, `N`)
- `C` series (4G & 5G)
- `Note` series (verify whether launched locally — often global-only)

### Batch 7 — Vivo & iQOO
- **Vivo**: `X` (base, `FE`, `T`, `Pro`, `Pro Max`, `Ultra`, `Fold`), `V` (base, `e`, `FE`, `Pro`, `Elite`), `S` series, `T` (base, `x`, `e`, `Lite`, `R`, `Pro`, `Ultra`), `Y` series (4G & 5G, check carefully for offline-only vs online models)
- **iQOO**: flagship numbered (`R`, `Apex`, `Pro`), `Neo` (`R`, base), `Z` (base, `x`, `xa`, `Lite`, `s`, `s Pro`)

### Batch 8 — OPPO, Infinix, Tecno, Lava
- **OPPO**: `Find X` (base, `s`, `Pro`, `Pro Max`, `Ultra`), `Find N`, `Reno` (base, `c`, `Pro`, `Pro Mini`), `F` (base, `Pro`, `Pro+`), `K` (base, `x`, `Lite`, `Plus`, `Turbo`, `Turbo Pro`), `A` (4G & 5G, `x`, `c`, `s`, `Pro`)
- **Infinix**: `GT`, `Zero` (including `Flip`), `Note` (base, `Edge`, `x`, `s`, `Pro`, `Pro+`), `Hot` (base, `i`, `Pro`), `Smart` (base, `Plus`, `HD`)
- **Tecno**: `Phantom` (`V Fold`, `V Flip`), `Camon`, `Pova` (base, `Neo`, `Curve`, `Slim`, `Pro`), `Spark` (base, `C`, `s`, `Pro`, `Go`), `Pop`
- **Lava**: `Agni`, `Blaze` (`Curve`, `X`, `AMOLED`, `Duo`, numbered), `Storm` (`Lite`, `Play`), `Play` (`Ultra`, `Max`), `Bold` (`N` series, `Lite`, `Pro`), `Shark`, `Yuva` (`Smart`, `Star`, numbered), `Virat`, `O` series, `Smart` series

### Batch 9 — Itel, Acer, Alcatel & Emerging Brands
- **Itel**: `Zeno`, `A` series, `S` series, `P` series, `Color`, `Power`, `City` (exclude offline-only launches if requested)
- **Acer**: `Super` series, `Acerone` series
- **Alcatel**: `V` series
- **New brands sweep**: Search web for `"new smartphone brands launched [REGION] [YEAR]"` to catch any newly entered OEMs.

---

## Step-by-Step Execution Workflow

1. **Confirm exact date window**: Record today's date (`YYYY-MM-DD`). For "last 3 years", default to the 3 most recent calendar years (`Y-2`, `Y-1`, `Y`) and explicitly decide how to handle late-December boundary launches from `Y-3` and announced January `Y+1` launches.
2. **Research in parallel batches**: Assign the 9 batches above (in parallel subagents if available, or sequentially). Require every batch to:
   - Search **year by year** and **series by series** (never rely on a single "best phones" roundup).
   - Return structured lines: `- Model Name | Launch: Mon YYYY | Variants: ...`
   - Flag uncertain variants `[unverified]`.
   - Include a short list of checked-and-excluded models (pre-window, upcoming, global-only, offline-only, feature phones/tablets).
3. **Cross-check doubtful models & discrepancies**: For any current-year model or conflicting RAM/storage variant, verify against at least 2 independent reputable sources before finalizing.
4. **Reconcile & deduplicate**: Merge all batches carefully. Remove duplicate entries across batches (for example, if a brand appears in two batches or a limited edition only differs by color).
5. **Write final file**: Save as UTF-8 `.txt` (and optionally `.csv` if requested). Ensure zero e-commerce company names appear anywhere if neutral output is required.
6. **Run automated QA verification**: Execute the Python audit script below before delivering the file.

---

## Automated Verification Script

Save/run this one-liner against the generated `.txt` file to verify declared counts, grand total, duplicate model names, variant syntax, and absence of forbidden terms:

```python
import re

path = "Smartphones_Catalog.txt"
brand = year = None
counts, models, bad_variants = {}, [], []

variant_re = re.compile(r"^\d+/(?:\d+|\d+TB)$")

with open(path, encoding="utf-8") as f:
    for line_no, raw in enumerate(f, 1):
        s = raw.strip()
        m_b = re.match(r"^(\d+)\.\s+(.*?)\s+—\s+(\d+)\s+MODELS", s)
        if m_b:
            brand = m_b.group(2)
            counts[brand] = {"declared": int(m_b.group(3)), "years": {}}
            year = None
            continue
        if s.startswith("NOTES & EXCLUSIONS"):
            brand = year = None
            continue
        m_y = re.match(r"^\[(\d{4})\]", s)
        if m_y and brand:
            year = m_y.group(1)
            counts[brand]["years"].setdefault(year, 0)
            continue
        if brand and year and s.startswith("- "):
            counts[brand]["years"][year] += 1
            body = s[2:].split(" | ")[0]
            parts = body.split(" — ", 1)
            name = parts[0].strip()
            models.append((brand, year, name))
            if len(parts) == 2:
                for token in parts[1].split(","):
                    t = token.replace("[unverified]", "").strip()
                    if not variant_re.match(t):
                        bad_variants.append((line_no, name, token.strip()))

total = mismatches = 0
for b, info in counts.items():
    actual = sum(info["years"].values())
    total += actual
    flag = "  <-- MISMATCH" if actual != info["declared"] else ""
    if flag:
        mismatches += 1
    yr_str = " ".join(f"{y}={n:2d}" for y, n in sorted(info["years"].items(), reverse=True))
    print(f"{b:22s}: total={actual:2d} (decl={info['declared']:2d}) | {yr_str}{flag}")

seen, dups = {}, []
for b, y, n in models:
    key = n.lower()
    if key in seen:
        dups.append((n, seen[key], (b, y)))
    seen[key] = (b, y)

print(f"\nGRAND TOTAL: {total} models | mismatches: {mismatches} | duplicates: {len(dups)} | bad_variants: {len(bad_variants)}")
if dups:
    print("DUPLICATES:", dups)
if bad_variants:
    print("BAD VARIANTS:", bad_variants[:20])
```

---

## Common Pitfalls Checklist

- [ ] **Announcement vs. sale date**: A model announced in late December and sold in January belongs cleanly in one place with an explicit note — never double-count it.
- [ ] **Skipped model numbers**: Manufacturers occasionally skip a generation number; do not invent it or assume it launched.
- [ ] **Rebadged models**: Some budget/mid-range phones launch overseas under one brand name and locally under another; record only the name officially sold in the target region.
- [ ] **Virtual RAM traps**: Always strip expanded/virtual RAM from headline specs before writing `RAM/Storage`.
- [ ] **Aggregator pollution**: Third-party spec trackers sometimes merge overseas SKUs, upcoming leaks, or discontinued entries into the current year — cross-check with launch coverage and official pages.
- [ ] **Single-storage variants**: Some flagship/mid-range phones launch globally with 128 GB / 256 GB / 512 GB / 1 TB tiers but release locally with only one or two tiers. Verify the exact local SKUs.
- [ ] **Offline-only / B2B lines**: Confirm mainstream online retail availability before including rugged corporate phones or strictly offline-tier budget models.
- [ ] **Neutral output check**: Confirm zero e-commerce company names appear in the final `.md` / `.txt` when platform-neutral output is requested.
