# Manga FOX V5.2.1 — Hybrid Online/Offline Translation

- Added Android validated-Internet detection using `ConnectivityManager` and `NET_CAPABILITY_VALIDATED`; added `ACCESS_NETWORK_STATE` permission.
- Added an optional Google Translate GTX web adapter without an API key. It uses bounded UTF-8 chunks, Arabic-result validation, per-source cache keys and the existing HTTP error handling.
- Google GTX is explicitly labelled unofficial/experimental. It is not Google Cloud Translation and may change or be blocked without notice.
- Existing LibreTranslate and MyMemory providers remain available as fallbacks and retain their existing HTTPS/limit handling.
- The explicit `online_text` policy now acts as Hybrid mode: online sources are attempted first only when Internet is validated; unresolved blocks then go to the on-device Qwen model and finally ML Kit.
- The default `download_only` privacy mode is unchanged. No OCR text is transmitted until the user explicitly selects Hybrid mode.
- OpenRouter requests and cloud rescue calls are skipped while Android has no validated Internet connection.
- The existing one-bubble fallback still uses Qwen when page-context translation is disabled.
- Did not add a fake Ollama/MarianMT/NLTK selector: Ollama does not directly load every Transformers checkpoint, `opus-mt-ar-en` has the reverse language direction (Arabic→English), `opus-mt-ja-ar` lacks an Android-ready runtime/model package in this repository, and NLTK does not ship a production translation model for these language pairs.
