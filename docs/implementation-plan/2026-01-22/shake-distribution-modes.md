# Shake Distribution Modes

**Date**: 2026-01-22  
**Status**: Planning  
**File**: `camera_shake.py`

## Overview

Add a new input parameter that controls how shake intensity is distributed throughout the video timeline. Currently, shake is uniform with a separate settle_frames feature at the end. This refactor:

1. **Adds** distribution modes for intensity curves across the video
2. **Removes** the settle_frames parameter (distribution modes like `ease_out` or `ramp_down` achieve similar results more flexibly)

---

## Distribution Modes

| Mode | Description |
|------|-------------|
| `even` | Uniform intensity throughout the entire video |
| `center` | Intensity ramps up toward the middle frame, then back down (bell curve) |
| `ramp_up` | Starts at zero, linearly increases to full intensity |
| `ramp_down` | Starts at full intensity, linearly decreases to zero |
| `ease_in` | Slow start, accelerates toward full intensity (quadratic) |
| `ease_out` | Fast start, decelerates toward zero (quadratic) |
| `ease_in_out` | Slow start, fast middle, slow end (smooth S-curve) |

**Note**: `ease_out` and `ramp_down` provide settling behavior, making the old `settle_frames` parameter redundant.

---

## Files to Modify

### `camera_shake.py`

#### INPUT_TYPES (update)
- **Add** `distribution` parameter as a dropdown selection with the mode names listed above
- **Remove** `settle_frames` parameter entirely
- Include tooltip explaining the distribution purpose

#### Method: `_settle_envelope` (remove)
- Delete this method entirely - no longer needed

#### New Method: `_distribution_envelope`
- Accepts: frame count `n`, distribution mode string
- Returns: numpy array of shape `(n,)` with values in range `[0.0, 1.0]`
- Each mode implements its specific curve formula

#### Method: `shake` (update)
- Remove `settle_frames` from method signature
- Remove call to `_settle_envelope`
- Call `_distribution_envelope` to get the intensity curve
- Apply envelope to tx, ty, rot, sc_offset (same as current envelope application)

---

## Curve Formulas (Reference)

Where `t` is normalized frame position from `0.0` (first frame) to `1.0` (last frame):

| Mode | Formula |
|------|---------|
| even | `1.0` |
| center | `sin(π * t)` |
| ramp_up | `t` |
| ramp_down | `1 - t` |
| ease_in | `t²` |
| ease_out | `1 - (1-t)²` |
| ease_in_out | `0.5 * (1 - cos(π * t))` |

---

## Edge Cases to Handle

1. **Single frame input**: Return array of `[1.0]` (no variation possible)
2. **Two frames**: Curves should still produce valid start/end values

---

## Testing Considerations

- Verify each distribution mode produces expected curve shape
- Test with various video lengths (short clips, long sequences)
- Ensure `even` mode produces identical output to current implementation (without settle)
- Confirm `ease_out` provides similar "return to origin" behavior as old settle_frames

---

## Execution Log

**2026-01-22** - Implementation complete

1. Removed `settle_frames` parameter from `INPUT_TYPES`
2. Added `distribution` dropdown with 7 modes: even, center, ramp_up, ramp_down, ease_in, ease_out, ease_in_out
3. Replaced `_settle_envelope` method with `_distribution_envelope`
4. Updated `shake` method signature and logic to use distribution envelope

**Files modified**: `camera_shake.py`

