# Contributing

Ship-to-Store is a local skill for Claude Code and OpenAI Codex: one stdlib-only Python scanner, a JSON SDK catalog, and Markdown references. Please keep it that way. No runtime dependencies, no network calls in scripts, no hosted services.

## Run the tests

```bash
python -m unittest discover -s tests -v
```

Python 3.9+ on Linux, macOS or Windows.

## Add or fix an SDK

Edit `skills/ship-to-store/scripts/sdk_catalog.json`:

```json
{"id": "vendor-sdk", "vendor": "Vendor", "category": ["analytics"], "tracking": "no|possible|yes",
 "match": {"npm": ["pkg", "@scope/*"], "pub": [], "pod": [], "spm": ["repo-name"], "maven": ["group:artifact", "group:*"], "nuget": [], "pypi": []},
 "domains": ["api.vendor.com"], "possible_data": ["device_id", "app_interactions"], "capabilities": [],
 "docs": "https://vendor.com/privacy"}
```

- `possible_data` uses the category keys in `DATA_CATEGORIES` (`scan.py`) and must come from the vendor's own documentation.
- `tracking: "yes"` only for SDKs whose main purpose is ads or attribution.
- `capabilities` (`camera`, `location`, `photos`, …) only for SDKs that access a protected resource.
- Add the package to a fixture and assert it in `tests/test_scan.py`.

## Update a platform or legal rule

Rules change. When you update a reference file, link the **official** source (Apple, Google, legislation, regulator) and update its "checked" date. Do not cite blogs as authority.

## Release

Every PR adds its changes under `## Unreleased` in `CHANGELOG.md`. Releases are automated by `.github/workflows/release.yml`:

- **Usual way:** GitHub → **Actions → release → Run workflow**, then pick **patch** (fixes), **minor** (new checks, SDKs or features) or **major** (breaking changes to the skill's behaviour or scripts). The workflow:
  1. runs the tests;
  2. bumps `version` in `.claude-plugin/plugin.json` and `plugin.json`;
  3. moves the Unreleased entries under the new version;
  4. commits that to `master`;
  5. tags `vX.Y.Z` and publishes a GitHub release with those entries as notes and the OpenAI upload ZIP attached.
- **Or in a PR:** bump `version` in both files yourself and rename `## Unreleased` to `## X.Y.Z (date)`. Merging it to `master` tags and publishes that version.

Merges that don't change the version never release. Plugin users get a release with `claude plugin update ship-to-store@brekquater`; without a version bump they keep the old copy. Anthropic's directory picks up the new version from GitHub. OpenAI's does not: upload the release's `ship-to-store-X.Y.Z-openai.zip` at [platform.openai.com/plugins](https://platform.openai.com/plugins), wait for the review, then publish it. Before a release that touches the manifest, run `claude plugin validate --strict .` locally (CI doesn't have the `claude` CLI).

## Claude Code and Codex

Both agents use the same skill, `skills/ship-to-store/`. `.claude-plugin/plugin.json` is the Claude Code manifest; the root `plugin.json` adds the listing text and logo for OpenAI's plugin directory. The release workflow keeps their versions equal. Keep `SKILL.md` and the references agent-neutral ("the agent", no tool names or slash commands). To try a change in Codex without touching your own setup, set `CODEX_HOME` to an empty folder, then run `codex plugin marketplace add .` and `codex plugin add ship-to-store@brekquater`.

## Test data

Fixtures must be synthetic. Never commit real credentials, personal data, or secret-shaped strings. Tests build fake secrets at runtime by string concatenation.

## Security issues

Do not open a public issue for a vulnerability such as a redaction bypass. Contact the maintainers privately via the repository's security advisory feature.
