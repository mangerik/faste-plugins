---
description: Generate a standardized 3-panel single-face character reference sheet (headless front body, 180° back full-body, and large 0° frontal ID portrait) via Faste Media MCP
argument-hint: "<reference image URL/path and/or character & outfit details> [optional: style / resolution / project_id]"
---

Generate a standardized **3-panel single-face character reference sheet** using the `faste-media` MCP server based on the user's request: `$ARGUMENTS`

## Patented 3-Panel Single-Face Layout (Non-Negotiable Architecture)

This layout is intentionally engineered so downstream AI video & image reference models (`minimax-h3-ref2v`, `magi-2-ref2v`, `seedance-2.5`, `minimax-h3-image-edit`, `seedream-5.5-i2i`) detect **EXACTLY ONE FACE** across the entire canvas with zero multi-face confusion (avoiding distant full-body face vs close-up portrait face mismatch):

- **Canvas:** Wide `16:9` horizontal 3-column studio grid on a uniform plain light-grey background with crisp thin white vertical dividers.
- **LEFT PANEL (Narrow Left Column — HEADLESS Front Body):** Front view framed **strictly from the lower neck and collarbone down to the shoes** — the top border cuts cleanly across the lower neck so the **head, jaw, chin, and face are 100% cropped outside the top edge**. **NEVER** write `"head to shoes"`, `"head to toe"`, or `"head to feet"` for the left panel!
- **MIDDLE PANEL (Narrow Center Column — Full-Body 180° Back View):** Complete head-to-shoes rear view seen directly from behind (180° away from camera), showing the back of the head/hairstyle and rear outfit details, face completely hidden.
- **RIGHT PANEL (Wider, Larger Right Hero Column — SOLE Visible Face):** Larger chest-up passport-photo style ID portrait squared **dead-straight at 0° frontal bilateral symmetry** (strictly NO head turn, NO three-quarter angle, NO head tilt, NO body rotation, both shoulders & ears equally visible and level, nose & garment center seam vertically centered, eyes straight into the lens).

---

## Safe Execution Workflow

Follow these steps in order:

1. **Gather Character & Reference Inputs:**
   - If `$ARGUMENTS` is empty and no image is attached/referenced in the conversation, ask the user concisely for:
     1. A **reference image** (public HTTPS URL, local workspace path, or existing Faste Creative Project node) **or** a text description of the character (identity, face, hairstyle, build).
     2. **Outfit details** (outerwear, top, collar/zipper/neckline/buttons, trousers/dress, shoes, accessories) — if a reference image is provided, extract these exact details from the image or confirm any desired outfit changes.
     3. Optional: **expression** (default: `gentle slight smile` or `calm neutral expression`), **visual style** (default: `photorealistic studio photography`), and **resolution** (`2K` default or `4K`).
   - If the user references a local workspace file and local `faste-mcp` is active, upload it first with `upload_local_media` (never read or upload dotfiles or secrets). If using Remote MCP only, ask for a public HTTPS URL or reuse an existing `https://obj.faste.dev/...` URL from the session or Creative Project.

2. **Choose Model & Inspect Schema:**
   - Call `list_models(modality="image")` to confirm permitted image models on the current API key.
   - Select the best available model:
     - **With Reference Image (Image-to-Image, preferred):** `minimax-h3-image-edit` (`aspect_ratio: "16:9"`, `resolution: "2K"` or `"4K"`) — or `seedream-5.5-i2i` (`aspect_ratio: "16:9"`, `size: "2K"`) if preferred.
     - **From Text Only (Text-to-Image):** `minimax-h3-t2i` (`aspect_ratio: "16:9"`, `resolution: "2K"` or `"4K"`) — or `seedream-5.5-t2i` (`aspect_ratio: "16:9"`, `size: "2K"`).
   - Call `get_model_schema(model_id=...)` to verify exact required and optional fields before building `input` (never combine `width`/`height` with `resolution` or `aspect_ratio` on `minimax-h3-*`).

3. **Compile the Exact Final Prompt (Replace ALL Placeholders — Zero Drift Allowed):**
   - Never leave any `[PLACEHOLDER]` brackets unreplaced, and **never** weaken the headless left-panel crop or the 0° right-panel symmetry:

   ```text
   Character reference sheet, 3-panel vertical grid on one wide 16:9 horizontal canvas with two narrow vertical body columns on the left and middle and a wider, larger prominent portrait column on the right, [IDENTITY_ANCHOR — I2I: "same person and same outfit as the reference image" | T2I: "<full consistent subject description: age, gender, ethnicity, build, facial features>"]: [OUTFIT_DETAILS — e.g. black bomber jacket with high zip collar, silver zipper, leather sleeves, black trousers, black shoes, orange wristwatch].

   LEFT PANEL (narrow left column — HEADLESS neck-down body view): standing naturally facing straight forward with arms relaxed at sides, framed strictly from the lower neck and collarbone down to the shoes; the top border of the left panel cuts cleanly across the lower neck so the entire head, jaw, chin, and face are completely cropped outside the top edge of the frame, zero facial features and no chin visible.

   MIDDLE PANEL (narrow center column — full back view): full body back view seen directly from behind at 180 degrees facing away from camera, whole body including the entire head fully visible from top of head to soles of feet, back of head showing [HAIR_BACK_VIEW — e.g. short black wavy hair], rear details of the exact same outfit visible, face completely turned away and hidden.

   RIGHT PANEL (wider, larger right hero column — SOLE visible face on the entire canvas): passport-photo style ID portrait, chest up, perfectly frontal and bilaterally symmetrical: face, head, shoulders and torso all squared dead-straight toward the camera at exactly 0 degrees, strictly NO head turn, NO three-quarter angle, NO head tilt, NO body rotation, both shoulders equally visible and level, both ears equally visible, nose centered on the vertical axis of the panel, [CENTER_DETAIL — e.g. jacket zipper / neckline / collar seam running vertically down the exact center of the panel], eyes level looking straight into the lens, [EXPRESSION — e.g. gentle slight smile], [FACE_ANCHOR — I2I: "exact same face as the reference image" | T2I: "consistent distinct facial identity"].

   Plain light grey studio background in all three panels, crisp thin white vertical dividers between panels, soft even shadowless studio lighting, no text, no labels, no watermark, [VISUAL_STYLE — default: "photorealistic, ultra-sharp detail"].
   ```

4. **Pre-Flight Cost Check & Balance Verification:**
   - Call `estimate_cost(model=..., input=...)` and check `get_account_balance` if balance is uncertain.
   - Ask for explicit user confirmation if `estimated_credits > 50` (or if running a batch of multiple characters).

5. **Submit Generation Job (Single Call per Character):**
   - Call `generate_media(model=..., input=..., wait=true, timeout_sec=90, idempotency_key="char-sheet-<character-slug>-v1")` **once** per requested character.
   - If working inside an active Creative Project (`prj_*`), also pass `project_id`, `node_key="char_<character-slug>_sheet"`, and `node_title="Character Sheet — <Name>"` so the sheet is stored **permanently** in the project DAG for downstream video/image reference scenes.
   - If `timed_out_waiting` is true or status is still `queued`/`processing`, poll `get_job_status(job_id=...)` every 5–10 seconds until `succeeded` or `failed`.

6. **Mandatory Visual QA Inspection (Respecting Single-Generation Credit Safety):**
   - Inspect the inline visual preview returned by `generate_media` / `get_job_status` against all 4 strict invariants:
     1. **Left Panel Headless Check:** Confirm the head, jaw, and chin are 100% cropped out above the top edge (zero face visible).
     2. **Middle Panel 180° Back-View Check:** Confirm full head-to-shoes back view with no face peeking.
     3. **Right Panel 0° Hero Portrait Check:** Confirm the right column is wider/larger, squared dead-straight at 0° (no 3/4 turn or head tilt), and is the **only** visible face on the entire canvas.
     4. **Consistency Check:** Confirm outfit, proportions, hairstyle, and neutral light-grey studio background match cleanly across all 3 panels.
   - If any invariant drifts (e.g., head/chin still appeared in the left panel or slight head angle in the right panel), clearly report the exact drift to the user and **ask permission before regenerating** (`idempotency_key="char-sheet-<character-slug>-v2"`) — never silently double-charge credits without user approval.

7. **Deliver Result & Next-Step Guidance:**
   - Share the final white-label CDN URL (`https://obj.faste.dev/...`) and actual credits spent.
   - Remind the user of retention (**30 days** for standalone jobs; **permanent** when linked to an active Creative Project) and offer `download_media` if local MCP is active.
   - Note that the generated sheet is ready to pass directly into `reference_image_urls` for consistent-character image/video models (`minimax-h3-ref2v`, `magi-2-ref2v`, `seedance-2.5`, `minimax-h3-image-edit`).
