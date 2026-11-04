# 🎬 CineCards Vocabulary & Subtitles Database

This repository contains the subtitle-based English vocabulary decks for **500 top movies and TV series** (682 decks) used by the CineCards app.

## Structure
- catalog/catalog_index.json: Master index with metadata for all 500 titles (genres, IMDb ratings, difficulty, descriptions, and seasons).
- catalog/{id}_s{season}.json: Vocabulary decks with lemma frequencies (Pareto 60%, 80%, 100%), Russian translations, phonetic IPA, and contextual dialog quotes with timestamps.

## CDN Access via jsDelivr
Fast, global CDN with automatic compression and CORS enabled:
`
https://cdn.jsdelivr.net/gh/teqan/cinecards-data@main/catalog/{deck_file}.json
`
