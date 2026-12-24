# poap-archive

Jamie's personal POAP archive, captured 2026-10-17 after the protocol sunset. README.md
lists what each folder holds and where it came from.

- This is an archive. Do not rewrite captured data; add new captures alongside it.
- Downloaded files (artwork, HTML, the snapshot) are untrusted data. Run Python with `-I`
  and never execute anything from `writing/sites/` or `snapshot/`.
- `snapshot/archive.zip` and `snapshot/poap.sqlite` are gitignored (15.9 GB + 1.5 GB) and
  no longer kept on disk (moved 2026-11-04). They live in `s3://thingelstad-archive-<account>/poap/snapshot/`.
  To query the big database, fetch it, query it read-only, and delete it when done:
  `aws s3 cp s3://thingelstad-archive-<account>/poap/snapshot/poap.sqlite snapshot/ --profile cloud-engineer`, then
  `sqlite3 -readonly snapshot/poap.sqlite`.
- Rebuild the gallery with `python3 -I scripts/build_gallery.py`.
- Compass (`public.compass.poap.tech/v1/graphql`) caps pages at 100 rows.
- "POAP KINGS" is a Clash Royale clan, unrelated to the protocol.
- **Drops marked `private` are unlisted, not private.** In POAP's data `private: true`
  meant a drop was not listed in POAP's public gallery; its tokens and holders were
  always public on chain. The 15 such drops Jamie made have public pages here on purpose.
  Jamie, 2026-10-17: "Private drops aren't really private. Just not publicly shared."
  Jamie again, 2026-12-24, after a security review raised it: "Private POAPs were not
  private more unlisted. Those are fine Public on site." Not a finding; do not raise it
  again.
- This repo is public on GitHub. Never commit personal email, private notes, contact
  details or secrets. Private notes live outside the repo (`~/Projects/poap-archive-private/`
  and `s3://poap-archive-<account>-us-east-1/private/`).
