# Repository guidelines

- This is the public MIT publication and archive repository for **This Week in Skills**, part of **This Week In Newsletters**, maintained by z08 Studio.
- The private companion `z08-studio/gen-newsletter-skills` owns collection, source reading, selection, writing and the sole content template. Never add a publication-local `templates/` directory.
- Publish every Wednesday at https://thisweekinskills.substack.com/. Coverage is Asia/Shanghai `[previous Wednesday 00:00, issue Wednesday 00:00)`.
- Keep the README reader-focused: banner, brief introduction, three sections, subscription and suggestions. Maintenance lives in `docs/maintenance.md`.
- Reuse the approved raspberry folded S identity in `assets/avatar.png` and the masthead in `assets/banner.png`.
- Create empty ignored drafts with `scripts/newsletter.sh new [YYYY-MM-DD]`. The default is the upcoming Wednesday in Asia/Shanghai, including today. Explicit valid dates override the default.
- Copy only reviewed generator output into drafts. Preserve its hidden skill-identity metadata so confirmed published archives drive the eight-issue cooldown across every section.
- Keep unpublished drafts, provider output, source material, keys and caches out of Git. Only archive after publication is confirmed and directly requested; never replace an existing draft or archive.
- Run `bash -n scripts/newsletter.sh` and `python3 -B -m unittest discover -s tests -v` after maintenance-tool changes. Keep the script executable. Commands never publish automatically.
- Keep tracked documentation and copy in English. Commit directly to `main`; create a PR only when explicitly requested.
