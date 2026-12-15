# Resources and licenses

**English** | [日本語](Resources-and-Licenses)

> **Scope**: Pointers to official material. Reference version: W2IN 1.0 (adopted 2026-12-15) / package 0.1 / protocol v1, commit `e1abd50` (2026-12-15). The latest W2IN Box product Release is **v1.0.0**. WOSP is a **Draft**.

## 1. Official links

| Kind | Link |
| --- | --- |
| Repository | [KAKURITU-P/W2In](https://github.com/KAKURITU-P/W2In) |
| Specification index | [spec/README.md](https://github.com/KAKURITU-P/W2In/blob/main/spec/README.md) |
| Specification 1.0 tag | [spec-v1.0](https://github.com/KAKURITU-P/W2In/tree/spec-v1.0) (`e1abd50`) |
| Adoption record | [spec/09-adoption.md](https://github.com/KAKURITU-P/W2In/blob/main/spec/09-adoption.md) |
| Conformance tests | [conformance/](https://github.com/KAKURITU-P/W2In/tree/main/conformance) |
| Operating policy | [WOSP.md](https://github.com/KAKURITU-P/W2In/blob/main/WOSP.md) (Draft) |
| Releases | [W2In Releases](https://github.com/KAKURITU-P/W2In/releases) (W2IN Box: [v1.0.0](https://github.com/KAKURITU-P/W2In/releases/tag/v1.0.0)) |
| Official Inputs (VN/FX) | [KAKURITU-P/W2In-Pads](https://github.com/KAKURITU-P/W2In-Pads) |
| Information portal | [W2IN Family](https://kakuritu-p.github.io/W2IN-Family/) |
| Developer | KAKURITU-P |

W2IN Family is an information portal; it does not imply membership in the W2IN specification.

## 2. Normative sources

This Wiki points to them; it is not the original.

| Source | Content |
| --- | --- |
| [README.md](https://github.com/KAKURITU-P/W2In/blob/main/README.md) | Overview, layout, build, security posture |
| [spec/01-overview.md](https://github.com/KAKURITU-P/W2In/blob/main/spec/01-overview.md) | Overview, principles, terminology, version model |
| [spec/02-protocol.md](https://github.com/KAKURITU-P/W2In/blob/main/spec/02-protocol.md) | Session protocol v1, size contract |
| [spec/03-package-format.md](https://github.com/KAKURITU-P/W2In/blob/main/spec/03-package-format.md) | `.w2in`, manifest, integrity, signature |
| [spec/04-identity-permissions.md](https://github.com/KAKURITU-P/W2In/blob/main/spec/04-identity-permissions.md) | Identity, trust, storage, approval, permissions, updates |
| [spec/05-conformance.md](https://github.com/KAKURITU-P/W2In/blob/main/spec/05-conformance.md) | Profiles, claims, no certification |
| [spec/06-compatibility.md](https://github.com/KAKURITU-P/W2In/blob/main/spec/06-compatibility.md) | 1.x compatibility, deprecation, version axes |
| [spec/07-web-environment.md](https://github.com/KAKURITU-P/W2In/blob/main/spec/07-web-environment.md) | Minimum web execution environment |
| [spec/08-reference-implementation-status.md](https://github.com/KAKURITU-P/W2In/blob/main/spec/08-reference-implementation-status.md) | MET / PARTIAL / GAP / UNVERIFIED record |
| [spec/CONVENTIONS.md](https://github.com/KAKURITU-P/W2In/blob/main/spec/CONVENTIONS.md) | MUST/SHOULD/MAY, document classes, precedence |
| [WOSP.md](https://github.com/KAKURITU-P/W2In/blob/main/WOSP.md) | Operating policy for the specification (**Draft**) |
| [docs/07-threat-model.md](https://github.com/KAKURITU-P/W2In/blob/main/docs/07-threat-model.md) | Threat model (informative) |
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
- **W2IN Box**: the Android reference runtime in this repository. The latest product Release is **v1.0.0** (versionCode 13, APK SHA-256 `97dd661a...154c`). Releases provide `W2IN-Box.apk`, `SHA256SUMS.txt` and `device-check.w2in`. It is not fully conformant.
- **WingRDP Display**: host targeted by the reference adapter.
- **SWingRDP**: a host where reuse through public runtime interfaces is described in the docs. Its integration is outside this Wiki.

"Official Input" does not imply any permission or protocol privilege.

## 5. License and attribution

- **Implementation**: Apache License 2.0 ([LICENSE](https://github.com/KAKURITU-P/W2In/blob/main/LICENSE)).
- **Specification policy**: WOSP (W2IN Open Specification Policy, [WOSP.md](https://github.com/KAKURITU-P/W2In/blob/main/WOSP.md)). **Draft.** Intended to impose no restrictions beyond Apache-2.0, but patent/trademark items remain unconfirmed (`docs/29`).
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
W2IN 1.0 (adopted 2026-12-15) specification, KAKURITU-P, commit e1abd50.
https://github.com/KAKURITU-P/W2In
```

Including the version and commit lets others check the exact content later.

## 7. Keeping this Wiki up to date

1. Check for upstream changes.
   ```powershell
   git -C H:\AIcoder\w2in-refs\W2In fetch
   git -C H:\AIcoder\w2in-refs\W2In log --oneline <old>..origin/main -- spec schemas sdk conformance docs
   ```
2. Read the diffs in `spec/`, `docs/`, `schemas/`, `sdk/` and `conformance/`.
3. Update affected Wiki pages in **both** languages.
4. Update the reference commit at the top of each page.
5. Re-verify code examples against the current SDK and schema.
6. Check internal links.
7. If you find a contradiction, do not fill it in: mark "the sources disagree" and report it.
8. Publish after the representative's review.

Recording the version and commit makes it traceable which specification state a Wiki page describes.

## 8. Verification state of this Wiki

As of 2026-12-15 at reference commit `e1abd50`:

- Pairing of 23 Japanese/English pairs (46 pages) and reachability from `_Sidebar` are checked by script.
- Internal links and anchors: all resolve.
- 49 external links (specification sources, SDK, GitHub profiles, diagram SVGs, ...): all returned HTTP 200.
- JSON examples: 34 validate against `manifest.schema.json` / `protocol.schema.json`. Four excerpts (integrity / permissions fragments) are intentionally not complete JSON.
- Code examples: executed in a Chromium test harness (`validation/`).
  - Tutorial `app.js`: all 10 checks passed.
  - [Examples](Input-Examples-EN) snippets: all 16 checks passed.
  - No-SDK client example: all 5 checks passed.
  - Browser mock in [Develop without Android tooling](No-Android-Toolchain-EN): all 5 checks passed.
- Device behaviour is based on the W2IN Box verification records, with unverified items marked.

The harness lives in `validation/` and is not published as a GitHub Wiki page. To re-verify, run `python verify_wiki.py` and open the HTML files in `validation/` in a browser.

## Read next

- [Home](Home-EN)
- [Specification overview](Specification-Overview-EN)
- [FAQ](FAQ-EN)
