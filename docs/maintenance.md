# Maintenance

This public MIT repository owns publication branding, local draft tools and the confirmed published archive. The private [gen-newsletter-skills](https://github.com/z08-studio/gen-newsletter-skills) companion owns the content template and production pipeline.

## Weekly workflow

Publish manually every Wednesday on [Substack](https://thisweekinskills.substack.com/). The generator covers Asia/Shanghai `[previous Wednesday 00:00, issue Wednesday 00:00)`.

1. Run `pnpm newsletter --issue-date YYYY-MM-DD` in the generator after the Wednesday cutoff. Review `output/final/draft.md`, `output/final/description.txt`, coverage and source evidence.
2. Review the 20 Picks and 25 More Skills links. Choose the Skill of the Week from Picks and use the generator’s `skill-of-the-week` skill for a 25–45-word problem-first blurb before publication. The chosen skill remains in Picks and counts once in metadata. Directory popularity is a discovery signal; source review does not establish that a skill was tested or is safe to execute.
3. Run `./scripts/newsletter.sh new [YYYY-MM-DD]` here to create an empty ignored draft. Copy the reviewed output into it, including the final hidden `skills-edition` comment. Review the issue cover separately.
4. Publish manually. Only after publication is confirmed, and when explicitly requested, run `./scripts/newsletter.sh archive YYYY-MM-DD-issue-NN.md` and commit the published edition.

An archive file is a record of publication. Repository creation and draft generation do not publish an issue. Keep the archive empty until an edition is actually published.

## Drafts and archives

The default draft date is the upcoming Wednesday in Asia/Shanghai, including today. Explicit valid dates override the default for a delayed edition. Numbers continue across regular draft and archive files. The script refuses duplicate dates, invalid calendar dates, symlinks, external archive inputs and replacement of existing files.

```sh
./scripts/newsletter.sh new
./scripts/newsletter.sh new 2026-11-04
# After confirmed publication, when requested:
./scripts/newsletter.sh archive 2026-11-04-issue-01.md
```

Unpublished drafts and attachments stay ignored. The generator reads only confirmed `archive/YYYY/YYYY-MM-DD-issue-NN.md` files for cooldown. Preserve the generated metadata when editing: it contains canonical repository/file identities and content fingerprints. Missing metadata stops subsequent generation instead of silently losing repeat protection. Drafts and local generator runs never count as published history.

## Checks

```sh
bash -n scripts/newsletter.sh
python3 -B -m unittest discover -s tests -v
```

CI runs those checks on macOS and Linux. Tests use temporary repositories and never modify real drafts.
