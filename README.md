# 🎬 CineCards Vocabulary & Subtitles Database

This repository contains the encrypted English vocabulary database for **500 top movies and TV series** (682 decks) used by the CineCards application.

## Security & Encryption
All decks in `catalog/*.enc` are encrypted with **AES-256-CBC** and compressed with GZip. Files are proprietary data blobs for the CineCards app and cannot be decoded without the application decryption key.

## CDN Distribution
Decrypted on-the-fly inside the client application via jsDelivr CDN:
```
https://cdn.jsdelivr.net/gh/teqan/cinecards-data@main/catalog/{deck_file}.enc
```
