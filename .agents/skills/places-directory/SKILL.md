---
name: places-directory
description: Manage the nationwide Thailand places directory (backend/app/services/places_directory_service.py + data/*_thailand.csv) and troubleshoot why LINE/Facebook Messenger returns the closed-shop notice instead of place results. Use whenever the user mentions ค้นหาสถานที่, ปั๊มน้ำมัน, ร้านปะยาง, ร้านอาหารอีสาน, ผับบาร์, ตลาดสด, โรงพัก, ที่เที่ยว, Overpass/OpenStreetMap, or places CSV datasets.
---

# Places Directory (ทั่วประเทศไทย)

## System Roles (ตัวไหนทำงานอะไร)
| ระบบ | URL / ไฟล์ | หน้าที่จริง |
|---|---|---|
| **Cloudflare Worker (`pakhem-line-webhook`)** | `pakhem-line-webhook.regency2919.workers.dev` (ตอนนี้ `v3.6`) | **ด่านหน้าตัวจริง** รับ **Facebook Messenger, Feed Comments และ LINE** ตอบภายใน 1–2 วิ — จัดการด้วย `tools/cf_worker_manager.py` |
| **Local Daemon (`fb_comment_responder.py`)** | `tools/fb_comment_responder.py` (`generate_comment_reply`, `generate_private_offer_message`) | บอทในเครื่อง (รันด้วย `pythonw.exe --daemon`) — **ต้องเช็ก `is_places_query()` ก่อน `closed_notice()` และรีสตาร์ต process หลังแก้** |
| **Render Cloud Worker (`fish_cloud_worker.py`)** | `backend/app/services/fish_cloud_worker.py` (`generate_comment_reply`, `generate_private_offer_message`) | บอทเฝ้าเพจบน Render 24/7 — **ต้องเช็ก `is_places_query()` ก่อน `closed_notice()`** |
| **Render Python (FastAPI)** | `backend/app/services/places_directory_service.py` + `data/*_thailand.csv` | ระบบค้นหาสถานที่ฝั่งหลังบ้าน (โหลด CSV 8 หมวด + fallback OpenStreetMap Nominatim) เรียกโดย `line_bot.py` / `fb_chat_only.py` |
| **Google Apps Script (GAS)** | `gas_project/Code.gs` / `tools/shopee_pakhem_bot.gs` (`@164`) | สคริปต์เสริม/สำรอง (หน้าเว็บ `fish.html` / webhook เดิม) มี `tryBuildPlacesReply_` ซิงค์ไว้แล้ว |
| **Removed old worker** | `throbbing-dust-a90b.regency2919.workers.dev` | ถูกลบไปแล้ว **ห้ามใช้** (`FASTAPI_URL` ชี้ไป tunnel `loca.lt` ที่ตาย ทำให้ข้อความ LINE ถูกทิ้งหายเงียบๆ ทั้งที่คืน `200 OK`) |

## Fast Fix Checklist (เวลาเพิ่ม/แก้หมวดสถานที่ ต้องเช็กครบทุกชั้น)
1. `data/*_thailand.csv` — force-add ด้วย `git add -f` ถ้าถูก `.gitignore`
2. `backend/app/services/places_directory_service.py` — triggers + `_LOCAL_CSV_FILES` + `_ALLOWED_OSM_TYPES`
3. `tools/fb_comment_responder.py` — เช็ก `is_places_query()` ก่อน `closed_notice()` แล้วรีสตาร์ต `pythonw.exe --daemon`
4. `backend/app/services/fish_cloud_worker.py` — เช็ก `is_places_query()` ก่อน `closed_notice()`
5. **Cloudflare Worker (`pakhem-line-webhook`)** — backup → patch → deploy ผ่าน `tools/cf_worker_manager.py`
6. `gas_project/Code.gs` & `tools/shopee_pakhem_bot.gs` — ซิงค์ `tryBuildPlacesReply_` แล้ว `clasp push` + `clasp deploy`
7. **Verify Render Deploy (`Live`)** — หลัง push `fish_cloud_worker.py` / `places_directory_service.py` ต้องรอหรือกด Manual Deploy บน Render ให้ commit ล่าสุดขึ้น **`Live`** ก่อนทดสอบ มิฉะนั้น Render เวอร์ชันเก่าจะยังส่ง `closed_notice()` ออกมาแทน
   - เช็กข้อความเฉพาะตัว `กราบขออภัยในความไม่สะดวกเป็นอย่างยิ่ง` (`backend/app/services/sales_status.py:28`) หากเห็นข้อความนี้ใน Messenger แปลว่ามาจาก `closed_notice()` ใน `fb_comment_responder.py` หรือ `fish_cloud_worker.py` (ไม่ใช่ Cloudflare Worker)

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
   - Root cause (verified in `docs/manual/37_FACEBOOK_CHAT_ONLY_MODE_AND_AUTO_DAEMON_SOP.md`): The **actual front-line webhook** for Facebook Messenger, Feed Comments, and LINE is **Cloudflare Worker v3.5 (`pakhem-line-webhook.regency2919.workers.dev`)**, NOT Render Python (`fb_chat_only.py`) and NOT Google Apps Script (`gas_project/Code.gs`).
   - Editing `places_directory_service.py` or `Code.gs` alone will NOT update live Messenger replies.
   - Fix: Always manage and deploy the live Cloudflare Worker via `tools/cf_worker_manager.py`:
     ```powershell
     python tools/cf_worker_manager.py backup
     python tools/cf_worker_manager.py deploy <worker.js>
     ```
     (Check `docs/manual/37_FACEBOOK_CHAT_ONLY_MODE_AND_AUTO_DAEMON_SOP.md` first!)
   - Also keep `gas_project/Code.gs` + `tools/shopee_pakhem_bot.gs` in sync with `tryBuildPlacesReply_` if GAS is ever called directly.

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
