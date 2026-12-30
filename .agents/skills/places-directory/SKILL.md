---
name: places-directory
description: Manage the nationwide Thailand places directory (backend/app/services/places_directory_service.py + data/*_thailand.csv) and troubleshoot why LINE/Facebook Messenger returns the closed-shop notice instead of place results. Use whenever the user mentions ค้นหาสถานที่, ปั๊มน้ำมัน, ร้านปะยาง, ร้านอาหารอีสาน, ผับบาร์, ตลาดสด, โรงพัก, ที่เที่ยว, Overpass/OpenStreetMap, or places CSV datasets.
---

# Places Directory (ทั่วประเทศไทย)

## Ground-Truth Files
- Service: `backend/app/services/places_directory_service.py`
- Wired callers:
  - LINE: `backend/app/api/line_bot.py` (`is_places_query` -> `format_places_directory_reply`)
  - Facebook Python: `backend/app/services/fb_chat_only.py` (`is_places_query` -> `format_places_directory_reply`)
- Local nationwide CSV datasets (`data/`, force-added past `.gitignore` when deploying to Render):
  - `gas_ev_thailand.csv` (3,177)
  - `government_thailand.csv` (1,139)
  - `markets_thailand.csv` (471)
  - `garages_thailand.csv` (707)
  - `tyre_shops_thailand.csv` (208)
  - `attractions_thailand.csv` (3,058)
  - `nightlife_thailand.csv` (3,532)
  - `isan_restaurants_thailand.csv` (496)

## Critical Pitfalls & Fixes

1. **Messenger returns `closed_notice()` for place queries (e.g. `ปั๊มน้ำมัน`)**
   - Root cause: **Google Apps Script** (`gas_project/Code.gs`, `tools/shopee_pakhem_bot.gs`) sits in front of Messenger and intercepts messages before Render Python (`fb_chat_only.py`).
   - Fix: Add place-query routing in GAS (or forward matching queries to Render) and re-deploy the GAS Web App version.

2. **New `data/*.csv` files missing on Render after `git push`**
   - Root cause: `.gitignore` ignores `data/*.csv`.
   - Fix: Explicitly stage with `git add -f data/<file>.csv` before committing and pushing.

3. **Too few rows from OpenStreetMap Overpass API**
   - Never cap nationwide queries with `out 500;`; use `out;`.
   - For sparse categories (e.g. garages/tyre shops), query `nwr` with `out center;` plus Thai name regexes and related tags (`motorcycle_repair`, `service:vehicle:tyres=yes`).
   - Always keep a fallback to live Nominatim + Google Maps Search links because OSM tags omit `addr:province` on some rows.

4. **Mixing unrelated categories**
   - Keep specialized categories split in both CSV and `detect_place_category()`:
     - `tyre_shop` -> `tyre_shops_thailand.csv`
     - `garage` -> `garages_thailand.csv`
     - `isan_restaurant` -> `isan_restaurants_thailand.csv`

5. **No fabricated data**
   - Never invent addresses, coordinates, or phone numbers. Leave missing OSM fields blank.
