# YouTube Ad Blocker — Remote Rules

This repository hosts the **remote filter rules** for the YouTube Ad Blocker Chrome extension.

The extension automatically fetches `remote-rules.json` from this repo every **6 hours** and applies the latest ad-blocking rules.

## How to update rules

1. Edit `remote-rules.json`
2. **Increment the `version` number** (otherwise extensions won't re-download)
3. Commit and push to `main` branch
4. All extension users will get the update within 6 hours

## File Structure

- `remote-rules.json` — Contains network blocking rules, ad player keys, skip button selectors, and ad container selectors
