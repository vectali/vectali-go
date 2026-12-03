<a href="https://vectali.com">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/vectali/.github/main/assets/vectali-logo-dark.svg#gh-dark-mode-only">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/vectali/.github/main/assets/vectali-logo-light.svg#gh-light-mode-only">
    <img alt="Vectali" width="240" src="https://raw.githubusercontent.com/vectali/.github/main/assets/vectali-logo-light.svg">
  </picture>
</a>

# Vectali Go SDK

Official Go client for converting raster artwork to clean SVG, PDF, EPS, and DXF vectors. Requires Go 1.23+ and uses only the standard library.

[Documentation](https://vectali.com/docs/) · [Code Examples](https://vectali.com/docs/code-examples/) · [API Keys](https://app.vectali.com/api) · [Pricing](https://vectali.com/pricing/#api)

## Install

```bash
go get github.com/vectali/vectali-go@v0.4.0
```

> Every Vectali account includes **3 free hosted API trial conversions** so you can test end-to-end before choosing a plan.

## Quickstart

```go
package main

import (
	"context"
	"log"
	"os"

	"github.com/vectali/vectali-go"
)

func main() {
	ctx := context.Background()
	client := vectali.NewClient(os.Getenv("VECTALI_API_KEY"))
	result, err := client.Convert(ctx, "logo.png")
	if err != nil {
		log.Fatal(err)
	}
	if err := os.WriteFile("logo.svg", []byte(result.Svg), 0644); err != nil {
		log.Fatal(err)
	}
	pdf, err := client.Download(ctx, result.ConversionID, "pdf")
	if err != nil {
		log.Fatal(err)
	}
	if err := os.WriteFile("logo.pdf", pdf, 0644); err != nil {
		log.Fatal(err)
	}
}
```

## Key Methods

- `client.Convert(ctx, input, opts...)` accepts a file path, `[]byte`, or `io.Reader` (with optional `ConvertOptions{Filename, IdempotencyKey}`). Readers remain open.
- `client.Download(ctx, conversionID, format)` returns raw `[]byte` in memory (`"svg"`, `"pdf"`, `"eps"`, `"dxf"`). Uploads stream from the supplied reader.
- `client.GetAllowance(ctx)` and `client.Health(ctx)` inspect account credits and public API health.
- Configure `vectali.WithBaseURL(...)` and `vectali.WithTimeout(...)` on `NewClient`. Failures return `ResponseError` with the HTTP response preserved.

## Limits & Billing

| Limit | Value |
| --- | --- |
| Input formats | PNG, JPG, GIF, BMP, WebP |
| Output formats | SVG, PDF, EPS, DXF |
| Max file size | 10 MiB |
| Max resolution | 4,000,000 pixels (4096 px max per side) |
| Billing | 3 free hosted trial conversions included; 1 credit per successful conversion, downloads are free |

- **Idempotent retries:** Every conversion accepts an `Idempotency-Key` (auto-generated UUID v4 if omitted). Reuse the same key and image bytes after an uncertain network error to avoid double-charging.
- **No automatic retries:** Failed requests raise a structured error with HTTP status, `X-Vectali-Request-Id`, and `Retry-After`.
- **Server-side only:** Keep `VECTALI_API_KEY` in server environment variables, never in browser code, prompts, or Git.
- **Safe transport defaults:** 260-second timeout, redirects disabled, and cookies ignored.

---

Apache-2.0 · Source & tests in [vectali/api-tooling](https://github.com/vectali/api-tooling) (`v0.4.0`).
