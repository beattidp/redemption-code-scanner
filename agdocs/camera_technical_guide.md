# Technical Guide: USB Camera 1e45:0209 (UVC) for Close-Range Code Reading

Applies to the generic "USB Camera" module (USB ID `1e45:0209`) used by this project. Values marked **[queried]** came from `v4l2-ctl` on the project machine (Linux 6.8, `uvcvideo`); items marked **[measured]** come from this project's own tests; items marked **[unverified]** are common UVC practice that has not been tested on this unit.

---

## 1. Device identity

| Item | Value |
|---|---|
| USB ID | `1e45:0209` **[queried]** |
| Driver | `uvcvideo` (standard UVC, no vendor driver needed) |
| Device nodes | Two per camera: `/dev/video2` = video capture, `/dev/video3` = metadata only. **Always open the lower (capture) node.** Node numbers can change after re-plug or reboot; match by USB ID, not number (see `camera_scanner/device.py`). |
| Permissions | `root:video`, mode `0660`. User must be in the `video` group. |

---

## 2. Capture formats **[queried]**

| Format | Resolutions | Frame rate |
|---|---|---|
| **MJPG** | 1920x1080, 1280x1024, 1280x800, 1280x720, 1024x768, 800x600, 640x480, 640x360, 352x288, 320x240, 160x120 | up to 30 fps (also 25/20/15/10/5) |
| **YUYV** (uncompressed) | same list, but large sizes are limited: 1920x1080 and 1280x1024 at **5 fps only**; 1280x720 and 1280x800 at **10 fps max** | low at high res (USB 2.0 bandwidth) |

Practical guidance:
- **Use MJPG** for anything above 640x480. YUYV at 1280x720 is capped at 10 fps.
- **The project currently requests 1280x720.** The sensor also offers **1920x1080 MJPG at 30 fps**. For text this small, more pixels per character is the cheapest accuracy gain, at the cost of more decode and OCR time. Test it before adopting (OCR latency is currently ~420-770 ms and the target is <1.5 s).
- Request the format in this order, then **read back** what you got, because drivers silently substitute:
  ```python
  cap = cv2.VideoCapture(idx, cv2.CAP_V4L2)
  cap.set(cv2.CAP_PROP_FOURCC, cv2.VideoWriter_fourcc(*'MJPG'))   # before size
  cap.set(cv2.CAP_PROP_FRAME_WIDTH, 1280)
  cap.set(cv2.CAP_PROP_FRAME_HEIGHT, 720)
  w = cap.get(cv2.CAP_PROP_FRAME_WIDTH); h = cap.get(cv2.CAP_PROP_FRAME_HEIGHT)
  ```
- MJPG is lossy. JPEG ringing around thin characters is real; a light median blur before OCR (already used) helps.
- Rotation (this fixture needs 90 deg CCW) is done in software after capture. The sensor has no rotation control.

---

## 3. Controls **[queried]**

Query any time with `v4l2-ctl -d /dev/video2 -L` (list with menus) or `--all`.

| Control | Range / default | Notes |
|---|---|---|
| `focus_automatic_continuous` | bool, **default 1** | Hardware AF loop. **Turn off for fixed-range work.** |
| `focus_absolute` | 0-1023, step 1, default 68 | Lens actuator position. **Inactive (writes ignored) while AF is on.** |
| `auto_exposure` | 1 = Manual, 3 = Aperture Priority (default) | |
| `exposure_time_absolute` | 50-10000, default 83 (units of 100 us) | Inactive unless `auto_exposure=1`. |
| `exposure_dynamic_framerate` | bool, **currently 1** | Lets the camera lower fps in dim light. Set to 0 for steady frame timing. |
| `white_balance_automatic` / `white_balance_temperature` | 2800-6500 K | Temperature inactive while auto is on. |
| `brightness` | -64..64 | |
| `contrast` | 0..100, default 50 | |
| `saturation` | 0..100, default 70 | Irrelevant for grayscale OCR. |
| `gamma` | 100..500, default 300 | |
| `sharpness` | 0..100, default 60 | In-camera sharpening. High values add halos on thin strokes; see tips. |
| `backlight_compensation` | 0..2 | Currently 1. |
| `power_line_frequency` | 0 off / 1 = 50 Hz / 2 = 60 Hz, **currently 50 Hz** | See flicker tip. |
| `zoom_absolute` | 0..3 | Coarse digital steps. |
| `pan_absolute` / `tilt_absolute` | +/-57600 / +/-43200, step 3600 | Digital pan/tilt within the frame; not a motor. |

---

## 4. Focus

### 4.1 How this camera behaves

- It has a **voice-coil lens actuator** driven by `focus_absolute` (0-1023). Higher values usually focus closer for this class of module; confirm on your unit by watching the sharpness score.
- On every open/re-plug the camera **resets to AF on, focus 68** **[measured]**. At 68 the scene was out of focus (Laplacian sharpness **8.2**). AF then hunts for ~0.5 s. Frames in that window cause misreads (this produced the `9D4M7` vs `5D4M7` startup error).
- Setting `focus_absolute` while AF is on does nothing (control is `inactive`).

### 4.2 Fixed-range focus (recommended for a fixture)

Order matters: **disable AF first, then set the position.**

```bash
v4l2-ctl -d /dev/video2 -c focus_automatic_continuous=0
v4l2-ctl -d /dev/video2 -c focus_absolute=316
v4l2-ctl -d /dev/video2 --get-ctrl=focus_absolute
```

Python (what `camera_scanner/focus.py` does): run the same two `v4l2-ctl` commands via `subprocess` before or right after `cv2.VideoCapture(...)`. Then **discard ~15 frames** (the app uses 15) so the lens has settled and exposure has converged before any OCR.

Calibration found for this fixture (~35-40 mm working distance):
- Sharpness peak near **`focus_absolute` 313-319** **[measured]**. The best value shifts a few steps if the camera height changes; re-run Optimize Focus after any mechanical change.
- Store the value in `camera_config.json` (`focus_absolute`, `autofocus_disabled`). The app re-applies it on every start.

How to find the best value for a new fixture:
1. Place a package with a sharp, high-contrast code under the camera.
2. Sweep (say 250-400 in steps of 3), wait ~80 ms after each set, grab a frame, score it.
3. Pick the peak and confirm by eye; verify it with several packages, not one.

Focus score used here: variance of the Laplacian on the grayscale frame (`cv2.Laplacian(gray, cv2.CV_64F).var()`).
- Compare scores only for the **same scene and ROI**. The value changes with lighting, content, and resolution. Observed: ~8 (blurred), ~1500-3000 (in focus) on this setup.

### 4.3 Real-time / adaptive focus

Options, from least to most effort:
1. **Hardware AF** (`focus_automatic_continuous=1`). Zero code, but it hunts when the package is swapped, and a "focus pulse" mid-read can blur a frame. Not recommended when the working distance is fixed.
2. **Software closed-loop refocus** (implemented as "Optimize Focus"): expanding search around the current value, `+/- step*2` first to find the uphill direction, then walk until the score drops. Typical cost: 5-10 samples x ~0.1 s.
   - Trigger it **only on a condition**, e.g. sharpness has fallen >40% below the stored reference for several consecutive frames, not on a timer.
   - Don't run it while a package is being swapped (the score drops because the scene changed, not because of focus). Require a stable, code-bearing frame first.
3. **Per-frame quality gating (cheap and effective):** compute sharpness on every frame and only send frames above a threshold to OCR. This avoids blurred-frame misreads without moving the lens.

Tips:
- **Flush the buffer** after moving the lens: V4L2 buffers queue 2-4 frames, so the first frame read after `set_focus` may predate the move. Read and discard 2 frames (the optimizer does this) in addition to a ~80 ms actuator delay.
- Don't write `focus_absolute` every frame. Each `v4l2-ctl` call is a process launch (~10-30 ms) and the actuator can audibly click.
- Mounting stability matters: tiny vibration changes the optimum by a few steps.

---

## 5. Exposure, lighting, and image quality for OCR

- **Flicker banding.** The camera is set to **50 Hz** but US mains is **60 Hz** **[queried]**. Under fluorescent/LED lighting this can cause horizontal bands that vary frame to frame. Set `power_line_frequency=2`:
  ```bash
  v4l2-ctl -d /dev/video2 -c power_line_frequency=2
  ```
  **[unverified]** effect on this fixture; check it if reads vary between frames.
- **Fixed exposure beats auto for repeatability.** Aperture-priority auto-exposure re-meters every time a bright white label enters the frame, which can wash out thin strokes. To lock:
  ```bash
  v4l2-ctl -d /dev/video2 -c auto_exposure=1 -c exposure_time_absolute=120 -c exposure_dynamic_framerate=0
  ```
  (`exposure_time_absolute` is in 100 us units; tune by looking at the label: aim for the white label near, but not at, 255.) **[unverified]** on this unit.
- **Sharpness control.** The default of 60 adds edge enhancement. If characters look haloed, try 30-40, then re-evaluate the OCR result. Do not judge by eye alone.
- **White balance:** irrelevant for grayscale OCR; leave auto, or lock to avoid brightness drift between frames.
- **Even, diffuse light** (no glare on glossy packaging) matters more than any setting.
- Dot-matrix/halftone print: median blur (3x3) before OCR bridges the gaps; see `ocr_engine.py`.

---

## 6. Startup checklist for an application

1. Find the device by USB ID `1e45:0209`; choose the **capture** node (lowest index).
2. `focus_automatic_continuous=0`, then `focus_absolute=<stored value>` (via `v4l2-ctl` or UVC ioctl).
3. Open with `CAP_V4L2`, set MJPG, set resolution, read back the actual values.
4. **Discard the first ~15 frames** (lens settling, exposure convergence).
5. Optionally lock exposure and set `power_line_frequency=2`.
6. Gate OCR on a sharpness threshold.
7. On exit nothing needs restoring, since the camera resets itself on re-open.

---

## 7. Troubleshooting

| Symptom | Likely cause / action |
|---|---|
| `can't open camera by index` | Another process (e.g. the app) holds the device. Only one opener at a time. Close the app first. |
| `focus_absolute` writes have no effect | AF still on. Disable `focus_automatic_continuous` first. |
| Blurry first frames after launch | AF hunting from default 68. Disable AF at open and discard warmup frames. |
| Reads vary frame to frame on a still package | Flicker (set 60 Hz), auto-exposure hunting (lock it), or focus too far off peak. |
| Frame rate lower than 30 fps | `exposure_dynamic_framerate=1` in dim light, YUYV at high res, or USB hub contention. |
| Index changes after re-plug | Match by `1e45:0209`, not `/dev/videoN`. |
| `Permission denied` on `/dev/video*` | Add the user to the `video` group and log in again. |

Useful commands:
```bash
v4l2-ctl --list-devices
v4l2-ctl -d /dev/video2 --list-formats-ext
v4l2-ctl -d /dev/video2 -L                    # all controls with menus
v4l2-ctl -d /dev/video2 --get-ctrl=focus_absolute
v4l2-ctl -d /dev/video2 --stream-mmap --stream-count=1 --stream-to=/tmp/f.jpg
```

---

## 8. Project references

- Focus logic: `camera_scanner/focus.py` (`FocusController`: `apply_configured_focus`, `set_focus`, `calculate_sharpness`, `optimize_focus`)
- Stored settings: `camera_config.json`
- Device discovery: `camera_scanner/device.py`
- OCR pipeline and ROI: `camera_scanner/ocr_engine.py`

## 9. Open items worth testing

- 1920x1080 MJPG vs the current 1280x720 for OCR accuracy and latency.
- Locked exposure + 60 Hz power-line setting vs current auto settings.
- Lower in-camera `sharpness` value.
- Whether the sharpness-gating idea (4.3, item 3) removes the remaining first-character misreads.
