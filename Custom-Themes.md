# Custom Themes Guide

SonolusReverse-Plus lets you create and import custom **color themes** for Sonolus using simple `.json` files — no account or VIP required.

---

## JSON Schema

Every custom theme is a `.json` file with the following structure:

```json
{
    "Id": "catppuccin_mocha",
    "Title": "Catppuccin Mocha",
    "Colors": {
        "MainSurface": "#1e1e2e",
        "MainBackground": "#11111b",
        "MainBackgroundAltFirst": "#181825",
        "MainBackgroundAltSecond": "#313244",
        "MainSuccess": "#a6e3a1",
        "MainWarning": "#f38ba8",
        "TextNormal": "#cdd6f4",
        "TextDisabled": "#6c7086",
        "ButtonNormal": "#45475a",
        "ButtonHighlighted": "#585b70",
        "ButtonPressed": "#313244",
        "ButtonDisabled": "#1e1e2e"
    }
}
```

---

## Field Reference

### Top-level Fields

| Field | Type | Required | Description |
| :--- | :--- | :---: | :--- |
| `Id` | `string` | Yes | Unique theme identifier (alphanumeric / underscores). Automatically prefixed with `sr_custom_` internally. |
| `Title` | `string` | Yes | Display name shown in the **Select Theme** screen and Settings. |
| `Colors` | `object` | Yes | Object containing all 12 HEX color fields listed below. |

### `Colors` Fields

All color values must be valid Unity HTML HEX color strings (`#RRGGBB` or `#RRGGBBAA`).

| Key | Description |
| :--- | :--- |
| `MainSurface` | Primary card / panel surface color. |
| `MainBackground` | Main screen background color. |
| `MainBackgroundAltFirst` | Secondary background tint (first alternating shade). |
| `MainBackgroundAltSecond` | Secondary background tint (second alternating shade). |
| `MainSuccess` | Positive / confirmation accent color. |
| `MainWarning` | Warning / destructive action accent color. |
| `TextNormal` | Default text color. |
| `TextDisabled` | Muted / disabled text color. |
| `ButtonNormal` | Default button background color. |
| `ButtonHighlighted` | Highlighted / focused button background color. |
| `ButtonPressed` | Pressed button background color. |
| `ButtonDisabled` | Disabled button background color. |

---

## How to Install & Use

### Method 1: Import In-Game (Recommended)

1. Save your theme file with a `.json` extension on your device.
2. Open **Sonolus → Settings → SonolusReverse** tab.
3. Under **Theme** (*Chủ đề tùy chỉnh*), tap **Import** (*Nhập*) and pick your `.json` file.
4. Tap **Select** (*Chọn*) and pick your imported theme from the list.

### Method 2: Manual File Placement

Copy your `.json` theme file directly into the `CustomThemes/` folder shown in the **Theme** description inside Settings:

- **Android**: `/storage/emulated/0/Android/data/com.FosFenes.Sonolus/files/SonolusReverse/CustomThemes/`
- **iOS**: `<App Documents>/SonolusReverse/CustomThemes/`

Then restart Sonolus (or tap **Refresh** in Settings) and select your theme.

---

## Troubleshooting

- **"Failed to import theme"**: Verify your JSON syntax (no trailing commas) and ensure `Id`, `Title`, and all 12 keys inside `Colors` are non-empty strings.
- **Duplicate `Id`**: Importing a theme with the same `Id` as an existing custom theme replaces the previous one in memory.
- **Invalid files**: Corrupted or invalid `.json` files placed in `CustomThemes/` are automatically removed on load to prevent startup issues.
