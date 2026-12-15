# PRecords

Life sounds better on vinyl.

An independent digital vinyl player and book-inspired soundtrack platform with pink, blue, glitter and holographic visual design.

## Run
Open index.html in a modern browser or serve the repository using a static HTTP server. Import audio files you have permission to play. No uploads or API keys are needed for local playback.

## Current implementation
Local audio queue, playback controls, seek, volume, animated record and tonearm, Web Audio spectrum, three record palettes and responsive layout. Queue is session-only. Browser behavior has not yet been verified.

## Roadmap
1. Verify local playback and mobile layout; add automated regression checks.
2. Interactive record studio: glitter materials, custom sleeves, persistent collections and accessible controls.
3. Independent music discovery and supported YouTube embeds; no unofficial streaming or extraction.
4. Paperback Records: book metadata, spoiler-aware mood profiles, explainable soundtrack ranking.
5. Listening room, audio-reactive graphics, performance and accessibility validation.
6. Production deployment and release after acceptance tests.

## Acceptance
Real audio playback, queue navigation, seeking, error handling, keyboard access, reduced motion, mobile layout and verified deployment. External music playback is subject to provider restrictions. Book soundtrack generation and persistence are not implemented yet.

## Studio and online playback
Record titles, palette, glitter intensity and custom artwork persist in browser local storage. The listening room currently supports local audio. Music search opens YouTube Music externally; supported HTTPS YouTube video links can be embedded using the privacy-enhanced player. Embedded playback uses provider controls and may be unavailable for restricted videos. Local playback closes the embed to avoid overlapping audio. No direct catalog API or synchronized online vinyl animation is implemented. Browser and deployment validation remain pending.

## Paperback Records baseline
Search Open Library by title or author, select a book, rank five moods using subject-keyword matches or manually override the mood, and discover three music styles through YouTube Music search links. Save up to 50 literary records locally and transfer book titles into Record Studio. This is a deterministic metadata-based recommendation baseline, not a trained AI model or track-level playlist generator. External API availability, browser compatibility and end-to-end behavior remain unverified.

## Track playlists and navigation
The Player, Studio, Paperback and Collection tabs separate the main experiences. Paperback can request up to nine tracks from the iTunes US catalogue using mood-based queries, deduplication and a two-track-per-artist limit. Generated track metadata can be saved in local storage (up to 50 playlists), reopened and removed. Saved tracks link to YouTube Music search; they are not downloaded audio or provider-native playlists. CI syntax and element-ID checks are configured; browser and external API verification remain pending.

## Multi-atmosphere recommendations
Paperback uses normalized title and subject metadata, weighted theme vocabulary and an optional secondary mood to diversify catalogue queries. Theme evidence is qualitative, not calibrated confidence. Explicit user mood selection takes precedence. Catalogue previews and full-track discovery are separate from local audio playback. The default catalogue storefront is India. Deployment uses GitHub Pages after successful validation; repository Pages source must be GitHub Actions.
