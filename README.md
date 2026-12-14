# Fenceline

A property line and landowner map that runs in the browser on a phone or computer. Open it, move the map, and see who owns what.

**Open the app:** https://jakerhock.github.io/fenceline/

On a phone, open that link in Safari or Chrome and add it to the Home Screen to use it like an app.

## What it does

- **Property lines and owners.** Lines draw as you zoom in, with owner names and acres on the parcels. Tap a parcel for the owner, mailing address, acres, parcel number, legal description, last sale and tax details where the county publishes them.
- **Search** by owner name, parcel number or address.
- **Same-owner view.** Highlight every parcel under one name in a county and total the acres.
- **Map types.** Satellite, Hybrid, Road and Topo, with two photo sources and the date each photo was taken, so you can pick the newer one.
- **County lines and names** on every map type.
- **Marks.** Drop and name deer stands, blinds, feeders, trail cameras, gates, parking spots and food plots.
- **Lines and areas.** Draw a line for distance, or close the shape for acres.
- **Tracking.** Record your path as you walk, drop marks along the way, then save it as a line or an area.
- **Wind.** Tap any spot or mark to see which way your wind blows there now and for the next 12 hours, drawn as a scent cone on the map.
- **GPS.** Show your location on the map.

Marks, lines and tracks are saved on the device, not in an account. Use the backup and restore buttons in the layers panel to move them to another phone.

## Coverage

| Area | Property lines | Owner names |
|---|---|---|
| Illinois | 56 counties, including Wabash, Edwards, Lawrence, White and Madison (Edwardsville) | Many, including Wabash and Lawrence |
| Indiana | Statewide | 18 counties, including Vanderburgh, Posey, Knox, Sullivan, Gibson and Warrick (Gibson from the county's Jan 2, 2024 parcel file; Warrick from the state DLGF 2025-pay-2026 real property file; both kept in `data/`) |
| Kentucky | 29 counties | Few |
| Wyoming | Statewide | Statewide |

Another county's public parcel layer can be added from the layers panel.

## Where the data comes from

| Layer | Source |
|---|---|
| Parcels and owners | County and state parcel layers |
| Satellite photos, road map, labels | Esri |
| Aerial photos | USDA NAIP; Indiana Geographic Information Office |
| Topo map | USGS The National Map |
| County lines | US Census Bureau |
| Wind | Open-Meteo |

## Limits

- Parcel lines are tax-map lines, not surveys. They can sit several feet off a surveyed boundary.
- Owner names are only as current as each county's layer. A parcel's panel shows when its layer was last updated.
- Tracking only records while the app is open on screen.
- Public land is not labeled.
- This edition is for personal, non-commercial use. Some of its map and weather sources do not allow advertising or other commercial use. The ad-supported edition is in the `fenceline-free` repository.

## Files

- `index.html` is the whole app. It has no build step and no server.
