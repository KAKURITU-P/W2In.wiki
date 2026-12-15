# Resources and licenses

**English** | [日本語](Resources-and-Licenses)

> **Scope**: Pointers to official material. Reference version: W2IN 0.1 Beta / protocol v1, commit `e985a50` (2026-12-15). Latest public release: v0.1.0-beta.9.

## 1. Official links

| Kind | Link |
| --- | --- |
| Repository | [KAKURITU-P/W2In](https://github.com/KAKURITU-P/W2In) |
| Releases | [W2In Releases](https://github.com/KAKURITU-P/W2In/releases) |
| Official Inputs (VN/FX) | [KAKURITU-P/W2In-Pads](https://github.com/KAKURITU-P/W2In-Pads) |
| Information portal | [W2IN Family](https://kakuritu-p.github.io/W2IN-Family/) |
| Developer | KAKURITU-P |

W2IN Family is an information portal; it does not imply membership in the W2IN specification.

## 2. Normative sources

This Wiki points to them; it is not the original.

| Source | Content |
| --- | --- |
| [README.md](https://github.com/KAKURITU-P/W2In/blob/main/README.md) | Overview, layout, build, security posture |
| [docs/03-spec.md](https://github.com/KAKURITU-P/W2In/blob/main/docs/03-spec.md) | W2IN 0.1 specification overview, principles, conformance |
| [docs/04-protocol.md](https://github.com/KAKURITU-P/W2In/blob/main/docs/04-protocol.md) | Session protocol v1 |
| [docs/05-package-format.md](https://github.com/KAKURITU-P/W2In/blob/main/docs/05-package-format.md) | `.w2in`, manifest, integrity, signature |
| [docs/06-auth-permissions.md](https://github.com/KAKURITU-P/W2In/blob/main/docs/06-auth-permissions.md) | Identity, approval, permissions |
| [docs/07-threat-model.md](https://github.com/KAKURITU-P/W2In/blob/main/docs/07-threat-model.md) | Threat model |
| [docs/08-architecture.md](https://github.com/KAKURITU-P/W2In/blob/main/docs/08-architecture.md) | Reference architecture |
| [docs/10-limitations.md](https://github.com/KAKURITU-P/W2In/blob/main/docs/10-limitations.md) | Limitations and open decisions |
| [docs/11-verification.md](https://github.com/KAKURITU-P/W2In/blob/main/docs/11-verification.md) | Verification report |
| [docs/14-security-review.md](https://github.com/KAKURITU-P/W2In/blob/main/docs/14-security-review.md) | Security review response |
| [docs/17-input-developer-guide.md](https://github.com/KAKURITU-P/W2In/blob/main/docs/17-input-developer-guide.md) | Input developer guide |
| [docs/19-specification-maturation.md](https://github.com/KAKURITU-P/W2In/blob/main/docs/19-specification-maturation.md) | Specification maturation design and status ledger |
| [docs/21-package-updates.md](https://github.com/KAKURITU-P/W2In/blob/main/docs/21-package-updates.md) | Updates, rollback, version management |

## 3. Machine-readable definitions

| Source | Content |
| --- | --- |
| [schemas/manifest.schema.json](https://github.com/KAKURITU-P/W2In/blob/main/schemas/manifest.schema.json) | Manifest |
| [schemas/protocol.schema.json](https://github.com/KAKURITU-P/W2In/blob/main/schemas/protocol.schema.json) | Protocol messages |
| [schemas/preset-export.schema.json](https://github.com/KAKURITU-P/W2In/blob/main/schemas/preset-export.schema.json) | Preset export |
| [sdk/w2in-sdk.js](https://github.com/KAKURITU-P/W2In/blob/main/sdk/w2in-sdk.js) | Official SDK (optional) |
| [sdk/w2in-sdk.d.ts](https://github.com/KAKURITU-P/W2In/blob/main/sdk/w2in-sdk.d.ts) | TypeScript definitions |

When sources conflict, precedence is: normative text > JSON Schema / protocol definitions > test vectors > SDK / type definitions > reference implementation > implementation notes.

## 4. Official Inputs and clients

- **Official Inputs (VN/FX)**: developed and distributed by [W2In-Pads](https://github.com/KAKURITU-P/W2In-Pads). They get no runtime privilege and use the same public specification as third-party Inputs.
- **W2IN Box**: the Android reference runtime in this repository. Releases provide `W2IN-Box.apk` and `SHA256SUMS.txt`.
- **WingRDP Display**: host targeted by the reference adapter.
- **SWingRDP**: a host where reuse through public runtime interfaces is described in the docs. Its integration is outside this Wiki.

"Official Input" does not imply any permission or protocol privilege.

## 5. License and attribution

- **Implementation**: Apache License 2.0 ([LICENSE](https://github.com/KAKURITU-P/W2In/blob/main/LICENSE)).
- **Specification policy**: WOSP (W2IN Open Specification Policy, [WOSP.md](https://github.com/KAKURITU-P/W2In/blob/main/WOSP.md)), which imposes no restrictions beyond Apache-2.0.
- Third-party notices and copyright statements are maintained in the repository (`NOTICE` etc.). Keep the original notices when reusing material.
- Developer attribution: **KAKURITU-P**.
- This Wiki explains W2IN and does not change the license of the normative sources.

> Licensing can differ by artifact. Check individual file headers and the repository LICENSE / NOTICE.

### Contributors

- **かくりつ (KAKURITU-P)** — [github.com/KAKURITU-P](https://github.com/KAKURITU-P)
  - Conception, specification and reference implementation of W2IN

### Special Thanks

- **千本木碧音 (AoneSenbongi)** — [github.com/AoneSenbongi](https://github.com/AoneSenbongi)
  - Third-party W2IN Input development and practical verification

## 6. Citing

```
W2IN 0.1 Beta specification, KAKURITU-P, commit e985a50.
https://github.com/KAKURITU-P/W2In
```

Including the version and commit lets others check the exact content later.

## 7. Keeping this Wiki up to date

1. Check for upstream changes.
   ```powershell
   git -C H:\AIcoder\w2in-refs\W2In fetch
   git -C H:\AIcoder\w2in-refs\W2In log --oneline <old>..origin/main -- docs schemas sdk
   ```
2. Read the diffs in `docs/`, `schemas/` and `sdk/`.
3. Update affected Wiki pages in **both** languages.
4. Update the reference commit at the top of each page.
5. Re-verify code examples against the current SDK and schema.
6. Check internal links.
7. If you find a contradiction, do not fill it in: mark "the sources disagree" and report it.
8. Publish after the representative's review.

Recording the version and commit makes it traceable which specification state a Wiki page describes.

## 8. Verification state of this Wiki

As of 2026-12-15 at reference commit `e985a50`:

- Pairing of 23 Japanese/English pairs (46 pages) and reachability from `_Sidebar` are checked by script.
- Internal links and anchors: all resolve.
- External links (specification sources, SDK, GitHub profiles, diagram SVGs, ...): all returned HTTP 200.
- JSON examples: 34 validate against `manifest.schema.json` / `protocol.schema.json`. Four excerpts (integrity / permissions fragments) are intentionally not complete JSON.
- Code examples: executed in a Chromium test harness (`validation/`).
  - Tutorial `app.js`: all 10 checks passed.
  - [Examples](Input-Examples-EN) snippets: all 15 checks passed.
  - No-SDK client example: all 5 checks passed.
  - Browser mock in [Develop without Android tooling](No-Android-Toolchain-EN): all 5 checks passed.
- Device behaviour is based on the W2IN Box verification records, with unverified items marked.

The harness lives in `validation/` and is not published as a GitHub Wiki page. To re-verify, run `python verify_wiki.py` and open the HTML files in `validation/` in a browser.

## Read next

- [Home](Home-EN)
- [Specification overview](Specification-Overview-EN)
- [FAQ](FAQ-EN)
