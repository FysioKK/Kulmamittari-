# Nivelkulmamittari

A browser-based, real-time joint angle meter in a single file: `kulmamittari.html`.
It uses MediaPipe Pose Landmarker (Tasks Vision 0.10.14, `pose_landmarker_full`, VIDEO mode, GPU with CPU fallback).

## Usage

1. Open `kulmamittari.html` over https, or on a computer by opening the file directly in Chrome. The camera does not work on plain http.
2. Choose a source: front camera, back camera or a video file. For video files, "Kehys kerrallaan (tarkin)" analyses every frame
   (1/30 s) even on a slow device.
3. Joint: "Automaattinen" picks the joint and side whose angle varies most (p95–p5 over a 5 s window).
   A switch requires a 10° larger range that lasts at least 1 s. If nothing moves enough, the most visible joint is chosen.
4. Download the results as CSV: "Ääriasennot" (extreme positions, one row per turning point) or "Jatkuva loki" (one row per frame).

## Filter mode (phone)

The "Suodintila" button, or the address ending `#suodin`, opens a full-screen camera view. The angle, the direction of
movement, the rep count and the extreme positions are drawn on top of the picture. Buttons: switch camera,
record video with the overlays (mp4/webm), download the CSV, close. Fullscreen and keeping the screen awake are
switched on where the browser supports them.

Film the limb straight from the side. The 2D measurement is indicative, roughly ±5–10°.

## Measurement logic

- Flexion = 180° − interior angle (knee, hip, elbow). For the shoulder, the interior angle hip–shoulder–elbow is used as is,
  so 0° means the arm is at the side.
- Smoothing: EMA 0.6 / 0.4. If any of the three points has visibility below the threshold (default 0.5), the value is shown
  in orange and is not counted towards min/max or rep detection.
- **Extreme positions:** a turning point is confirmed once the angle has come back at least the hysteresis amount
  (default 8°) from the extreme. The recorded value is the actual peak.
  The rep number increases at each maximum flexion. The extension that follows belongs to the same rep, and the
  starting position before the first flexion is rep 0.
- **Direction of movement:** flexion or extension from the rate of angle change (about 0.3 s window, threshold 8°/s).
  On extreme-position rows, max = reached by flexing and min = reached by extending.

## CSV files

Default format is Excel (fi): `;` as the separator and a decimal comma, UTF-8 with a BOM.
The settings also offer the standard format (`,` and a decimal point).

**Ääriasennot** (extreme positions):
`aikaleima; aika_s; lähde; toisto_nro; nivel; puoli; liikesuunta; ääriasento (min/max); kulma_aste; liikelaajuus_aste; näkyvyys`

**Jatkuva loki** (continuous log):
`aikaleima; aika_s; lähde; henkilö_havaittu; nivel; puoli; kulma_aste; kulma_raaka_aste; liikesuunta; näkyvyys; kelvollinen; toisto_nro`
plus each joint's smoothed angle in its own column (`polvi_oikea`, `polvi_vasen`, …).

`aika_s` is the time from the start for the camera, and the video's own time for a video file.
