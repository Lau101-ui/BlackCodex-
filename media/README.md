# BlackCodex media ingestion

This folder is the hand-off point for approved, optimized portfolio media. The current prototype contains no verified project footage or stills. Do not replace the pending states until source material has been reviewed and the right to publish it has been confirmed.

## Non-negotiable checks

For every asset, confirm:
1. Which project it belongs to. Do not infer this from Drive folder order or link order.
2. That it is a final, approved export or an approved frame extracted from one.
3. Lau's exact contribution and any required client, artist, event, participant or photographer credits.
4. Permission to publish it on a public portfolio, including any music, appearance, location or client restrictions.
5. Whether names, logos, faces or sensitive event details should be withheld.

## Recommended derivative formats

- Project stills/posters: AVIF or WebP, with a JPEG fallback only where needed.
- Responsive image widths: approximately 640, 960 and 1440 pixels; do not upscale small originals.
- Hero still: aim for a visually clean frame at 1600px wide, with a compressed file appropriate to its displayed size.
- Video: do not commit full video exports to the Git repository. GitHub Pages is for the site and optimized stills, not a video archive.
- Video playback: use a click-to-play poster first. Choose an approved host or delivery method only after checking public access, privacy, bandwidth and embed policy.
- Never autoplay sound. Avoid autoplay video on mobile and respect reduced-motion/data-saving preferences.

## Naming convention

Use lowercase project slugs and descriptive roles:

```
media/
  matama/
    poster-1600.avif
    still-01-960.webp
    still-02-960.webp
  chimanyano/
    poster-1600.avif
    still-01-960.webp
```

Do not put client names, personal data or private notes in filenames.

## Project intake fields

Before an asset is added to a page, record:
- Project slug and public-facing title
- Asset filename and type (poster, still, gallery image, video URL)
- Source export identity (private working note; do not publish access tokens)
- Exact role and credits
- Year/date, if verified
- Permission status and any restrictions
- Alt text describing the actual image, not promotional claims
- Crop/focal point for desktop and mobile

## Current source status

Four Google Drive links were previously shared and described as final video exports for different projects. They have not been retrieved or watched here. Their project mappings remain intentionally blank in `manifest.json`. Do not assume link order equals project order.

## Integration workflow

1. Retrieve and review one export at a time through an accessible source.
2. Identify the project and select a strong, representative frame.
3. Confirm rights, credits, role and public-use permission.
4. Generate optimized poster/still derivatives.
5. Update `manifest.json` with verified asset paths and metadata.
6. Replace only that project's pending media slot and test its crop at desktop and mobile widths.
7. For video, add a click-to-play embed only after host and privacy implications are agreed.
