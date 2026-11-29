# Motion60 Assets & Catalog Repository

Source-of-truth repository for **Motion60**'s royalty-free music/SFX catalog and speech-to-text model manifests, served in production via **Cloudflare R2** at `https://assets.motion60.com/` (with edge caching, query-string stripping, and burst rate-limiting).

## Layout
- `catalog.json`: Root `schemaVersion = 1` manifest fetched by the app (`https://assets.motion60.com/catalog.json`).
- `models_manifest.json` / `models_manifest_v2.json`: Speech-to-text & VAD manifests pointing to mirrored ONNX/vocab artifacts under `https://assets.motion60.com/stt/`.
- `tracks/music/`: Royalty-free music tracks (`.m4a` / `.mp3`).
- `tracks/sfx/`: Royalty-free sound effects (`.wav` / `.m4a` / `.mp3`).
- `stt/opencc_s2twp.tsv`: Simplified-to-Traditional (Taiwan) dictionary for SenseVoice CJK captions.
- `ATTRIBUTION.md`: License & artist attribution log for every track in the catalog.
- `scripts/build_catalog.py`: Generates deterministic `catalog.json` from `tracks/music/` and `tracks/sfx/`.
- `.github/workflows/sync-r2.yml`: Auto-syncs `tracks/`, `stt/opencc_s2twp.tsv`, and JSON manifests to the `motion60-assets` R2 bucket on push to `main`.

## Usage
1. Drop audio files into `tracks/music/<category>/` or `tracks/sfx/<category>/` (or flat under `tracks/music/` / `tracks/sfx/`).
2. Run:
   ```bash
   python3 scripts/build_catalog.py --root . --output catalog.json
   ```
3. Commit `catalog.json`, `ATTRIBUTION.md`, and audio assets, then push to `main`.
4. **GitHub Actions R2 Auto-Sync:** Configure these 3 repository secrets in GitHub (`Settings -> Secrets and variables -> Actions`) for `.github/workflows/sync-r2.yml`:
   - `R2_ACCOUNT_ID`
   - `R2_ACCESS_KEY_ID`
   - `R2_SECRET_ACCESS_KEY`
5. To override the asset base URL in local Android builds, set `MUSIC_CATALOG_BASE_URL` / `SPEECH_MODELS_BASE_URL` in `local.properties` or pass `-PmusicCatalogBaseUrl=...` / `-PspeechModelsBaseUrl=...`.
