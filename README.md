# Critter x Jenn Merch Storefront (`critterxjenn.shop`)

Interactive design prototype, 3D mascot `.glb` asset host (ready for free **GitHub Pages**), custom storefront banners, and copy-paste **Fourthwall Custom Code** snippets for **Critter Crew** + **Owa Fam**.

## Folder Structure

- `index.html` — Live interactive prototype of `critterxjenn.shop` (run locally or preview on GitHub Pages)
- `assets/logos/` — Transparent PNG brand logos (`critter-crew-logo.png`, `owa-fam-logo.png`)
- `assets/models/` — Rigged Meshy 3D `.glb` models (`critter-black.glb`, `critter-crimson.glb`, `jenn-black.glb`, `jenn-crimson.glb`)
- `assets/banners/` — Generated Cozy & Playful Pop hero banner, mascot lookbooks, and collab flat-lay images (upload directly into Fourthwall's Site Designer & Product Galleries!)
- `fourthwall-snippets/3d-mascot-wardrobe-section.html` — Copy-paste ready Fourthwall **Custom Code Section**

## Hosting Your `.glb` Models Free on GitHub Pages (3 Minutes)

1. Create a **public** GitHub repository named `critterxjenn-shop`.
2. Push this entire folder to `main`.
3. On GitHub, go to **Settings → Pages → Build and deployment → Deploy from a branch**, pick `main` / `/ (root)`, and click **Save**.
4. Wait ~60 seconds. Your `.glb` files will be live over HTTPS with automatic CORS at:
   `https://<YOUR_GITHUB_USERNAME>.github.io/critterxjenn-shop/assets/models/critter-black.glb`
5. Open `fourthwall-snippets/3d-mascot-wardrobe-section.html`, replace `YOUR_GITHUB_USERNAME`, and paste the code into Fourthwall under **Site design → Layout → Home → + Add page section → Custom code**.

## Local Preview

```powershell
python -m http.server 8080
```
Then open `http://localhost:8080` in your browser.
