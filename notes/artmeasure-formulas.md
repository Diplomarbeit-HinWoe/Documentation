# ArtMeasure – Formulas for Object Size Calculation

Notes for thesis section 4.5 (*Depth Camera and 3D Measurement*).
Source code: `ArtAdmin/ArtAdmin.ArtMeasure/artmeasure/services/camera/`
(`measurement.py`, `imu.py`, `accumulator.py`, `keypoints.py`) and `artmeasure/services/camera_service.py`.
Detailed derivations: `ArtAdmin.ArtMeasure/docs/PROJECT_OVERVIEW.md` §3.

## Pipeline Overview

1. Depth from stereo disparity (inside the camera)
2. Deprojection pixel → 3D point (pinhole model)
3. Camera tilt from the IMU accelerometer
4. Rotation into world coordinates
5. Distance / height between points
6. Uncertainty estimate

---

## 1. Depth from Stereo Disparity (camera firmware)

The D456 computes depth itself; the application only reads it.

$$
z = \frac{f \cdot b}{\delta}
$$

| Symbol   | Meaning                               |
| -------- | ------------------------------------- |
| $z$      | depth along the optical axis (m)      |
| $f$      | focal length (px)                     |
| $b$      | stereo baseline (m), D455/D456: 0.095 |
| $\delta$ | disparity (px)                        |

Source: `PROJECT_OVERVIEW.md` §3.1.

## 2. Pixel → 3D Point (pinhole model)

Code: `measurement.py:108`, `camera_service.py:755`, `keypoints.py:313`

$$
x = \frac{(u - c_x)\, z}{f_x}, \qquad y = -\frac{(v - c_y)\, z}{f_y}
$$

- $(u, v)$: pixel coordinates; $z$: depth at that pixel
- $f_x, f_y, c_x, c_y$: camera intrinsics from librealsense
- Minus sign: image Y points down, so it is flipped to make Y point up.

Depth robustness:

- Invalid pixel (depth 0) → median of the valid depths in a 7×7 neighbourhood (`get_depth_at_pixel`, `measurement.py:37`).
- Temporal averaging over 60 frames (≈ 2 s at 30 fps, `accumulator.py`).

## 3. Camera Tilt from the Accelerometer

Code: `imu.py:62`, averaged over 50 samples of the gravity vector $(a_x, a_y, a_z)$.

$$
\text{roll} = \operatorname{atan2}(a_y, a_z), \qquad
\text{pitch} = \operatorname{atan2}\!\left(-a_x,\ \sqrt{a_y^2 + a_z^2}\right)
$$

Mounting offset (`imu.py:40`), for a top-down mount the raw roll is ≈ −90°:

$$
\varphi = -(\text{roll} + 90^\circ)
$$

Source: NXP AN3461 *Tilt Sensing Using a Three-Axis Accelerometer*.

## 4. Camera → World Coordinates

Code: `measurement.py:218–260`

Rotation by roll $\varphi$ (about the camera X axis, Y–Z plane):

$$
y_w = y\cos\varphi - z\sin\varphi, \qquad z' = y\sin\varphi + z\cos\varphi
$$

Rotation by pitch $\theta$ (about the camera Y axis, X–Z plane):

$$
x_w = x\cos\theta + z'\sin\theta, \qquad z_w = -x\sin\theta + z'\cos\theta
$$

Result: $y_w$ is the true vertical axis, $x_w$ and $z_w$ lie in the floor plane.

## 5. Distances and Height

Code: `compute_distance`, `measurement.py:307`. With $\Delta = B_w - A_w$:

| Mode                     | Formula                                        |
| ------------------------ | ---------------------------------------------- |
| `DISTANCE_X`             | $\lvert\Delta x\rvert$                         |
| `DISTANCE_Y` (height)    | $\Delta y$                                     |
| `DISTANCE_Z`             | $\Delta z$                                     |
| `DISTANCE_2D_XZ` (floor) | $\sqrt{\Delta x^2 + \Delta z^2}$               |
| `DISTANCE_2D_XY`         | $\sqrt{\Delta x^2 + \Delta y^2}$               |
| `DISTANCE_3D`            | $\sqrt{\Delta x^2 + \Delta y^2 + \Delta z^2}$  |

Height of a single point above the floor (`calc_height`, `measurement.py:30`):

$$
h = h_\text{cam} + y\cos\varphi - z\sin\varphi
$$

$h_\text{cam}$: camera height above the floor (default 1.11 m, `camera_service.py:47`, adjustable in the UI).

## 6. Measurement Uncertainty

Code: `measurement.py:119–153`. Derived from formula 1:

$$
\sigma_z = \frac{z^2 \, \sigma_\delta}{f \, b}, \qquad \sigma_\delta = 0.08\ \text{px}
$$

Distance between two points (independent errors):

$$
\sigma_d = \sqrt{\sigma_{z_A}^2 + \sigma_{z_B}^2}
$$

Key point for 4.5.2: the depth error grows with the **square** of the distance.

---

## Open Issues

1. **Wrong baseline default:** `stereo_baseline_m = 0.05` (`app/config.py:45`, env `ARTMEASURE_STEREO_BASELINE_M`) is the D435 value. The D455/D456 has 0.095 m. Unless the environment variable is set, the reported uncertainty is ≈ 1.9× too large. Fix before using uncertainty values in chapter 5.
2. `PROJECT_OVERVIEW.md` §3.1 states a baseline of "typically 20–70 mm", which does not match the D456.
3. `compute_h` / `compute_d` (`measurement.py:181`, `:191`) are legacy formulas from `scripts/calc_h.py` / `calc_d.py` and are **not** called by the app. Do not describe them as the method in use.
4. $\sigma_\delta = 0.08$ px: in Keselman et al. (2017) this is a measured **R200** value (Table 5, Sec. 4.2.9). For the D456, cite a D400 source instead (Intel tuning white paper, see below) and verify the value there.

## Sources to Check and Cite

From `PROJECT_OVERVIEW.md` §5 and earlier research (read them yourself; take BibTeX from the publisher pages):

| Topic                              | Source                                                                                                                        |
| ---------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| Stereo principle (general only: Sec. 2, Eq. 1–2; measurements are R200, D400 only in Sec. 5) | Keselman et al., *Intel RealSense Stereoscopic Depth Cameras*, CVPR Workshops 2017, DOI 10.1109/CVPRW.2017.167 |
| D400 depth RMS formula, subpixel 0.08 | Intel white paper *Best-Known-Methods for Tuning Intel RealSense D400 Depth Cameras for Best Performance* (verify formula and value in the PDF) |
| Baseline, streams, D456 = D455 module | Intel RealSense D400 Series Datasheet                                                                                       |
| $z = fb/\delta$, $\sigma_z \propto z^2$, subpixel | RealSense white paper *Subpixel Linearity Improvement for RealSense Depth Cameras D400 Series*                  |
| Intrinsics, (de)projection         | RealSense docs *Projection, Texture-Mapping and Occlusion with RealSense Depth Cameras*                                       |
| Pinhole model                      | OpenCV docs *Camera Calibration and 3D Reconstruction*                                                                        |
| Tilt from accelerometer            | NXP AN3461 *Tilt Sensing Using a Three-Axis Accelerometer*                                                                    |
| D455 accuracy (measured)           | Hübner, Hou, Iwaszczuk, ISPRS Archives 2023, DOI 10.5194/isprs-archives-XLVIII-1-W2-2023-1207-2023                            |
| D455 accuracy (ISO 10360-13)       | *Metrological Characterization and Comparison of D415, D455, L515 RealSense Devices in the Close Range*, Sensors 21 (2021)    |

## Where It Goes in the Thesis

- Formulas 1–5 → **4.5.1** (measurement principle), as `equation` environments referenced with `\eqref`.
- Formula 6 and the error sources → **4.5.2** (data quality and uncertainty).
- Measured results → chapter 5.1, only referenced from 4.5.
