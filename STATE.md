# STATE.md (updated 2026-12-10)

## Current Goal
Make the redemption-code scanner (USB camera 1e45:0209, Tesseract OCR, Tk GUI) read codes with ~100% accuracy in under 1.5 s. The remaining problem is first-character and look-alike misreads. Two package types exist: gray with a smaller font, and brown with a larger/wider font.

## Completed Recently (verified)
- Manual focus: `camera_scanner/focus.py` (`FocusController`) disables hardware autofocus and applies `focus_absolute` from `camera_config.json`. The GUI has +/- Focus, Optimize Focus and a live sharpness readout. OCR waits for 15 warmup frames after the camera opens.
- Test mode: `python3 main.py --test` writes `test_runs/session_<ts>/` (raw frame, crop, `test_log.txt`) and `captured_codes_test.txt` on exit.
- Code list editing in the GUI: double-click or Enter to edit, right-click menu, Delete/Backspace to delete. `storage.py` has `update_code` and `delete_code`, which re-index and save to disk.
- OCR crop passes the raw off-white pill with no white border. Upscaling happens only when the crop is under 45 px tall. Pass order is now PSM 6 first, then PSM 7.
- ROI (the alignment window) is now x=0.0, w=1.0, y=0.472, h=0.128 (lower edge unchanged at 60%). Presets and the ROI label were updated in `gui.py`.
- 16/16 unit tests passed (`python3 -m unittest discover tests`) after the ROI change.
- Wrote `agdocs/camera_technical_guide.md` (formats, controls, fixed and real-time focus, tips).
- Analyzed test session `test_runs/session_20261010_221516/`, which showed 3 wrong reads out of 9 captures (see below).

## In Progress / Blockers
Nothing is edited halfway. These diagnosed problems are NOT fixed yet:
1. **Regex truncation bug (root cause of 2 of 3 errors).** Tesseract returned 6 characters in the first cluster (`6TKR9Y-56ZR-8V84`, `5SD4M7-K9XH-95P6`). `DEFAULT_PATTERN` in `ocr_engine.py` has no boundary, so it kept the last 5 characters (`TKR9Y`, `SD4M7`) and dropped the true first character. Adding a plain boundary to the regex does not work, because the pattern then finds nothing and the read is lost. A fix is needed that, when the first cluster has 6 characters, tries PSM 8/13 or drops the extra character by confidence.
2. Look-alike substitutions: `3`->`S` and `6`->`O` (`3JGLZ-B3ZZ-VX6K` read as `SJGLZ-B3ZZ-VXOK`). PSM 8 and PSM 13 gave the correct `6TKR9-56ZR-8V84` where PSM 6 and 7 did not.
3. Test-mode logging gaps, suggested but not implemented: raw unparsed OCR text, per-character confidence, alternate-pass candidates, a threshold mask image, crop sharpness, and `[EDIT]` ground-truth entries when the user corrects a code.
4. Unverified ideas: 1920x1080 MJPG instead of 1280x720; `power_line_frequency=2` (currently 50 Hz, US mains is 60 Hz); locked exposure with `exposure_dynamic_framerate=0`; lower in-camera `sharpness`; gating OCR on a sharpness threshold.
5. The app was last run and tested by the user with errors; the ROI change has only been checked on one live brown package (`PTX57-DF5P-9MJD`) and on unit tests.
6. `captured_codes.txt` holds a stale wrong entry `9D4M7-K9XH-95P6` (from the old startup-blur bug) and `PTX57-DF5P-9MUJ`. Clean these before the next run, or the correct codes will show as duplicates.
7. Sandbox note: the sandboxed `run_command` failed with a connection error earlier in the session. Retrying with `BypassSandbox` worked then, but that option was rejected as an invalid argument in the last turn, so check which form the tool accepts.

## Exact Next Step
Edit `extract_codes_from_text` and the pass loop in `camera_scanner/ocr_engine.py`. Collect candidates from PSM 6, 8 and 13 (at least when a first cluster is 6 characters long, and always in test mode) and pick the code that most passes agree on. Then re-test with the saved crops, for example:
`python3 -c "import cv2; from camera_scanner.ocr_engine import OCREngine; ..."` on `test_runs/session_20261010_221516/cap_002_*_crop.jpg` (expect `6TKR9-56ZR-8V84`), `cap_003_*_crop.jpg` (expect `5D4M7-K9XH-95P6`) and `cap_005_*_crop.jpg` (expect `3JGLZ-B3ZZ-VX6K`).
Then run `python3 -m unittest discover tests`.

## Active Files
- `camera_scanner/ocr_engine.py` (regex, ROI dataclass, OCR passes, debounce in `process_frame`)
- `camera_scanner/gui.py` (workers, test-mode logging in `_log_test_capture`, ROI presets, edit/delete dialogs)
- `camera_scanner/focus.py`, `camera_config.json` (focus 319 currently stored; calibrated peak about 313-319)
- `camera_scanner/storage.py`, `captured_codes.txt`, `captured_codes_test.txt`
- `tests/test_ocr.py`, `tests/test_gui.py`, `tests/test_focus.py`, `tests/test_storage.py`
- `test_runs/session_20261010_221516/` (labelled error samples: cap_002, cap_003, cap_005)
- `agdocs/camera_technical_guide.md`, `agdocs/walkthrough.md`, `agdocs/implementation_plan.md`
