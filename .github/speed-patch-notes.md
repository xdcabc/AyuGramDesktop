# [SPEED] download acceleration patches

Applied at build time by `.github/workflows/win-speed.yml`:

- `Telegram/SourceFiles/storage/download_manager_mtproto.h`: `kDownloadPartSize` 128KB -> 256KB
- `Telegram/SourceFiles/storage/download_manager_mtproto.cpp`: kStartWaitedInSession 4x->8x, kMaxWaitedInSession 16x->32x, kStartSessionsCount 1->2, kMaxSessionsCount 8->12, kRetryAddSessionTimeout 8s->2s, kRetryAddSessionSuccesses 3->2, kBadRequestDurationThreshold 8s->12s
- `Telegram/SourceFiles/media/streaming/media_streaming_loader.h`: Loader::kPartSize 128KB -> 256KB
