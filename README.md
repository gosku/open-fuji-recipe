# Open Fuji Recipe (OFR) — Specification

Version: **1** (draft)

A community-maintained, open interchange format for Fujifilm camera film simulation recipes. OFR is designed for app-to-app data exchange. It is not a camera transfer format and does not replace camera-specific workflows such as `.FP1` files or field-by-field USB/Bluetooth programming.

---

## Structure

An OFR document is a JSON object with two logical sections: **envelope** (metadata about the recipe and the document itself) and **settings** (the camera dial values).

```json
{
  "v": 1,
  "hash": "a3f2...",
  "name": "Kodachrome 64",
  "sensors": ["X-Trans IV"],
  "source_url": "https://fujixweekly.com/2020/05/27/...",
  "source_attribution": "Fuji X Weekly",

  "film_simulation": "Classic Chrome",
  "dynamic_range": "DR400",
  "d_range_priority": "Off",
  "grain_roughness": "Weak",
  "grain_size": "Small",
  "color_chrome_effect": "Weak",
  "color_chrome_fx_blue": "Off",
  "white_balance": "Daylight",
  "white_balance_red": 2,
  "white_balance_blue": -5,
  "highlight": -1,
  "shadow": 0.5,
  "color": 2,
  "sharpness": -2,
  "high_iso_nr": -4,
  "clarity": 0
}
```

---

## Envelope Fields

| Field | Type | Required | Description |
|---|---|---|---|
| `v` | integer | yes | OFR schema version. Currently `1`. |
| `hash` | string | no | SHA-256 of the canonical settings payload (see [Hash](#hash)). Used as a stable cross-app identifier. |
| `name` | string | no | Human-readable recipe name. Max 25 ASCII characters. |
| `sensors` | array of strings | no | Sensor generations the recipe is intended for. Values from the [sensor list](#sensors). An empty array and an absent field are equivalent. Included in the hash (see [Hash](#hash)). |
| `source_url` | string | no | URL of the original post or page where the recipe was published. |
| `source_attribution` | string | no | Display name of the source (e.g. `"Fuji X Weekly"`). |

---

## Settings Fields

All numeric settings use JSON numbers, not strings. Fields that do not apply to the current recipe are omitted entirely (see [Omission rules](#omission-rules)).

### Film Simulation

| Field | Type | Required | Values |
|---|---|---|---|
| `film_simulation` | string | yes | See [film simulation list](#film-simulations). |

### Dynamic Range

Exactly one of `dynamic_range` or `d_range_priority` is active at a time.

| Field | Type | Required | Values |
|---|---|---|---|
| `dynamic_range` | string | conditional | `"DR100"`, `"DR200"`, `"DR400"`, `"DR-Auto"` |
| `d_range_priority` | string | yes | `"Off"`, `"Auto"`, `"Weak"`, `"Strong"` |

When `d_range_priority` is not `"Off"`, omit `dynamic_range`, `highlight`, and `shadow`.

### Grain

| Field | Type | Required | Values |
|---|---|---|---|
| `grain_roughness` | string | yes | `"Off"`, `"Weak"`, `"Strong"` |
| `grain_size` | string | conditional | `"Small"`, `"Large"` — omit when `grain_roughness` is `"Off"` |

### Color Chrome

Omit both fields for monochrome film simulations.

| Field | Type | Required | Values |
|---|---|---|---|
| `color_chrome_effect` | string | conditional | `"Off"`, `"Weak"`, `"Strong"` |
| `color_chrome_fx_blue` | string | conditional | `"Off"`, `"Weak"`, `"Strong"` |

### White Balance

| Field | Type | Required | Values |
|---|---|---|---|
| `white_balance` | string | yes | See [white balance list](#white-balance-modes). |
| `wb_kelvin` | integer | conditional | 2500–10000. Include only when `white_balance` is `"Kelvin"`. |
| `white_balance_red` | integer | yes | -9 to +9 |
| `white_balance_blue` | integer | yes | -9 to +9 |

### Tone

Omit `highlight` and `shadow` when `d_range_priority` is not `"Off"`.

| Field | Type | Required | Values |
|---|---|---|---|
| `highlight` | number | conditional | -2 to +4, whole or half steps (e.g. `-1`, `0.5`, `2`) |
| `shadow` | number | conditional | -2 to +4, whole or half steps |

### Color and Detail

`color` and `color_chrome_*` are omitted for monochrome film simulations. `monochromatic_color_warm_cool` and `monochromatic_color_magenta_green` are only included for monochrome film simulations.

| Field | Type | Required | Values |
|---|---|---|---|
| `color` | integer | conditional | -4 to +4 |
| `sharpness` | integer | yes | -4 to +4 |
| `high_iso_nr` | integer | yes | -4 to +4 |
| `clarity` | integer | yes | -5 to +5 |
| `monochromatic_color_warm_cool` | integer | conditional | -9 to +9 |
| `monochromatic_color_magenta_green` | integer | conditional | -9 to +9 |

---

## Omission Rules

Fields are omitted (not set to `null` or a placeholder) when they do not apply:

| Condition | Omit these fields |
|---|---|
| `d_range_priority` is not `"Off"` | `dynamic_range`, `highlight`, `shadow` |
| `grain_roughness` is `"Off"` | `grain_size` |
| Monochrome film simulation | `color`, `color_chrome_effect`, `color_chrome_fx_blue` |
| Color (non-monochrome) film simulation | `monochromatic_color_warm_cool`, `monochromatic_color_magenta_green` |
| `white_balance` is not `"Kelvin"` | `wb_kelvin` |

---

## Hash

The `hash` field is a SHA-256 digest computed over the **settings fields plus `sensors`**, excluding only the remaining envelope fields (`v`, `hash`, `name`, `source_url`, `source_attribution`).

`sensors` is included because different sensor generations render color differently even with identical dial values. A recipe tuned for X-Trans IV and a recipe tuned for X-Trans V are distinct recipes and must produce distinct hashes, even if their settings are identical.

Canonical form for hashing:

1. Take all settings fields present in the document, plus `sensors` (use an empty array if absent).
2. Sort keys alphabetically.
3. Serialize to compact JSON (no whitespace).
4. UTF-8 encode and compute SHA-256.
5. Encode the digest as a lowercase hex string.

The hash identifies the recipe's intent uniquely and independently of where it came from or what it is called. Two recipes with identical settings and sensors but different names or sources will produce the same hash.

---

## Reference Lists

### Film Simulations

Color: `"Provia"`, `"Velvia"`, `"Astia"`, `"Classic Chrome"`, `"Pro Neg. Hi"`, `"Pro Neg. Std"`, `"Classic Negative"`, `"Eterna"`, `"Eterna Bleach Bypass"`, `"Nostalgic Negative"`, `"Reala Ace"`

Monochrome: `"Acros STD"`, `"Acros Yellow"`, `"Acros Red"`, `"Acros Green"`, `"Monochrome STD"`, `"Monochrome Yellow"`, `"Monochrome Red"`, `"Monochrome Green"`, `"Sepia"`

### Sensors

`"X-Trans I"`, `"X-Trans II"`, `"X-Trans III"`, `"X-Trans IV"`, `"X-Trans V"`, `"GFX"`, `"Bayer"`, `"EXR-CMOS"`, `"Full Spectrum"`

Sensors in the `sensors` array represent an **editorial judgement** by the recipe author: the settings have been tested and produce the intended result on those sensor generations. Sensor compatibility cannot be reliably derived from settings alone, since different sensor generations render color differently even with identical dial values.

### White Balance Modes

`"Auto"`, `"Auto (white priority)"`, `"Auto (ambience priority)"`, `"Daylight"`, `"Shade"`, `"Incandescent"`, `"Fluorescent 1"`, `"Fluorescent 2"`, `"Fluorescent 3"`, `"Kelvin"`, `"Underwater"`, `"Custom 1"`, `"Custom 2"`, `"Custom 3"`

---

## Versioning

The `v` field is incremented when a breaking change is made to the schema. Additive changes (new optional fields) do not require a version bump. Implementations should reject documents with an unrecognised `v` value.
