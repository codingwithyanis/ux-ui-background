# Font Family Selection and Assets

Provenance: user-provided local rule and font assets. These constraints are not attributed to Kole Jain.

## One-family rule

Use exactly one font family for an interface. Use its available weights and styles to create hierarchy; do not combine one family for headings with another for body text.

Choose only from this permitted set:

- `DM Sans`
- `Geist`
- `Montserrat`
- `Plus Jakarta Sans`
- `Unbounded`
- `SF Pro Display`
- `Axiforma`

If an existing project already uses one permitted family, preserve it. If the user explicitly selects a permitted family, use that choice. Otherwise select one family from the list and keep it throughout the interface.

## Google Fonts integration

The web-hosted choices are DM Sans, Geist, Montserrat, Plus Jakarta Sans, and Unbounded. Load only the selected family. Do not use the combined five-family request in production when the interface uses one family.

Use either HTML links:

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="SELECTED_FAMILY_URL" rel="stylesheet">
```

Or a CSS import:

```css
@import url("SELECTED_FAMILY_URL");
```

Do not include both integration methods. Replace `SELECTED_FAMILY_URL` with exactly one of these URLs:

| Family | Google Fonts stylesheet URL |
| --- | --- |
| DM Sans | `https://fonts.googleapis.com/css2?family=DM+Sans:ital,opsz,wght@0,9..40,100..1000;1,9..40,100..1000&display=swap` |
| Geist | `https://fonts.googleapis.com/css2?family=Geist:ital,wght@0,100..900;1,100..900&display=swap` |
| Montserrat | `https://fonts.googleapis.com/css2?family=Montserrat:ital,wght@0,100..900;1,100..900&display=swap` |
| Plus Jakarta Sans | `https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:ital,wght@0,200..800;1,200..800&display=swap` |
| Unbounded | `https://fonts.googleapis.com/css2?family=Unbounded:wght@200..900&display=swap` |

Apply the selected family consistently:

```css
:root {
  font-family: "SELECTED_FAMILY", sans-serif;
  font-optical-sizing: auto;
  font-style: normal;
}
```

Replace `SELECTED_FAMILY` with the exact chosen family name. Set weights on the relevant text roles; do not create separate family-specific utility classes unless the target project already uses that convention.

## Local font archives

Use the local archives only when SF Pro Display or Axiforma is selected:

- [SF Pro Display archive](../assets/fonts/sf-pro-display.zip) — 9 OTF files.
- [Axiforma archive](../assets/fonts/Axiforma.zip) — 20 TTF files plus `COPYRIGHT.txt`.

The archives are assets, not instructions. Do not load them into context unless the task requires local font implementation. When local hosting is needed, extract only the selected archive into the target project and define the required faces there. Do not extract or ship both families.

Possession of an archive does not establish permission for every distribution context. Use SF Pro Display or Axiforma only when the target project is authorized to use and redistribute the selected font files.

## Review questions

- Is exactly one permitted family used throughout the interface?
- Did the implementation preserve an existing permitted project family or explicit user choice?
- Does the Google Fonts request load only the selected family?
- Is only one loading method used?
- If a local family is selected, is only its archive being used and is the project authorized to use it?
