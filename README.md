<!-- markframe:start -->
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/hero.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/hero-light.svg"/><img src="./brand/readme/hero.svg" width="100%" alt="idna -- Pinned Unicode hosts, zero external deps."/></picture>
</p>

<p align="center">
  <a href="#documentation"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/nav-documentation.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/nav-documentation-light.svg"/><img src="./brand/readme/nav-documentation.svg" alt="Documentation"/></picture></a>&nbsp;
  <a href="#why-this-exists"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/nav-why-this-exists.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/nav-why-this-exists-light.svg"/><img src="./brand/readme/nav-why-this-exists.svg" alt="Why This Exists"/></picture></a>&nbsp;
  <a href="#the-drift-model"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/nav-drift-model.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/nav-drift-model-light.svg"/><img src="./brand/readme/nav-drift-model.svg" alt="Drift Model"/></picture></a>&nbsp;
  <a href="#layout"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/nav-layout.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/nav-layout-light.svg"/><img src="./brand/readme/nav-layout.svg" alt="Layout"/></picture></a>
</p>

<p align="center">
  <a href="#why-this-exists"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/card-eliminate-a-label-skew.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/card-eliminate-a-label-skew-light.svg"/><img src="./brand/readme/card-eliminate-a-label-skew.svg" width="48.8%" alt="Eliminate A-Label Skew"/></picture></a>&nbsp;
  <a href="#the-drift-model"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/card-strict-loose-seam-apis.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/card-strict-loose-seam-apis-light.svg"/><img src="./brand/readme/card-strict-loose-seam-apis.svg" width="48.8%" alt="Strict, Loose &amp; Seam APIs"/></picture></a>
</p>

---
<!-- markframe:end -->

Shared **UTS-46** host canonicalization for the netstar toolkit — map a Unicode
host to its punycode **A-label** (the lookup key) and back — over a **vendored,
pinned** copy of `golang.org/x/net/idna`. **Zero external dependencies.**

```go
idna.ToASCII("公司.cn", false)   // ("xn--55qx5d.cn", true)
idna.ToASCII("faß.de", false)    // ("xn--fa-hia.de", true)   — non-transitional
idna.ToASCII("_dmarc.x.com", false) // ("", false)            — STD3 rejects underscore
idna.ToASCII("_dmarc.x.com", true)  // ("_dmarc.x.com", true) — loose profile

idna.ToASCIIErr("公司.cn")             // ("xn--55qx5d.cn", nil) — seam shape for normie.Options.IDNA
idna.ToUnicode("xn--55qx5d.cn", false) // ("公司.cn", true)      — U-label for UTS-39 skeletoning
idna.Unicode()                         // "17.0.0"               — the pin; stamp it on stored A-labels
```

<!-- markframe:block:sec-docs:start -->
<a id="documentation"></a>
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/section-sec-docs.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/section-sec-docs-light.svg"/><img src="./brand/readme/section-sec-docs.svg" width="100%" alt="01 -- Documentation"/></picture>
</p>
<!-- markframe:block:sec-docs:end -->

- **Start here** — [docs/introduction.md](docs/introduction.md) ·
  [docs/executive-summary.md](docs/executive-summary.md)
- **Deep dive** — [docs/architecture.md](docs/architecture.md)
- **Operations** — [docs/userguide.md](docs/userguide.md) ·
  [internal/x/README.md](internal/x/README.md) (vendor + re-vendor procedure)

<!-- markframe:block:sec-why:start -->
<a id="why-this-exists"></a>
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/section-sec-why.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/section-sec-why-light.svg"/><img src="./brand/readme/section-sec-why.svg" width="100%" alt="02 -- Why This Exists"/></picture>
</p>
<!-- markframe:block:sec-why:end -->

One implementation, one pin, both consumers. `sanitize` (host rectify + TLD/apex)
and `normie` (URL canonicalization, via its `Options.IDNA` seam) both need UTS-46.
Two independently-pinned copies could resolve the same host to different A-labels —
a stale-key / silent-miss hazard across ingest and query. This repo vendors
`x/net/idna` (+ the `x/text` packages it needs) **in-tree** under
[`internal/x`](internal/x/README.md), pinned to **Unicode 17.0.0** independent of
the Go toolchain, behind a thin owned policy layer.

<!-- markframe:block:sec-drift:start -->
<a id="the-drift-model"></a>
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/section-sec-drift.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/section-sec-drift-light.svg"/><img src="./brand/readme/section-sec-drift.svg" width="100%" alt="03 -- The Drift Model"/></picture>
</p>
<!-- markframe:block:sec-drift:end -->

The A-label is a **lookup key**, so a changed mapping produces a stale key, not a
visible error. Keep two properties distinct:

- **Consistency** (internal) — ingest and query on the same pin always agree; the
  pin delivers this outright.
- **Coverage** (external) — a pinned table rejects codepoints assigned *after* the
  pin. This is the real, ongoing risk.

Stamp `Unicode()` onto every stored A-label / hash so a re-vendor is detectable as
skew during a rolling deploy, and migrate deliberately (diff the mapping tables for
changed ranges, recompute only the affected non-ASCII rows). This is the UTS-46
half; UTS-39 confusable skeletoning (never a lookup key, updates freely) is a
separate package.

<!-- markframe:block:sec-layout:start -->
<a id="layout"></a>
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/section-sec-layout.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/section-sec-layout-light.svg"/><img src="./brand/readme/section-sec-layout.svg" width="100%" alt="04 -- Layout"/></picture>
</p>
<!-- markframe:block:sec-layout:end -->

| Path | Purpose |
|---|---|
| [idna.go](idna.go) | the policy layer — `ToASCII` (strict/loose STD3), `ToASCIIErr`, `ToUnicode`, `Unicode` |
| [internal/x/](internal/x/README.md) | vendored, pruned `x/net/idna` + `x/text`, pinned Unicode 17.0.0 |

Go module `github.com/netstar-labs/idna`. Standard library only (the `x/*` code is
vendored, not a dependency). Build with `GOWORK=off`.

---

<div align="center">

<sub>Visual modules rendered with [markframe](https://github.com/grassclaw/markframe)</sub>

</div>
