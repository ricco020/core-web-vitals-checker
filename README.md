# Core Web Vitals Checker

A tiny, dependency-free tool to check whether a page passes **Google's Core Web Vitals**. Enter your **LCP, INP and CLS** and it rates each one against the official *good / needs-improvement / poor* thresholds (measured at the 75th percentile), then tells you if the page passes overall.

## Live demo

Hosted, multilingual version (English, French, Spanish, German, Italian, Portuguese):

**https://vuetelemetry.com/web-vitals-checker**

## The thresholds (Google, web.dev)

| Metric | Good | Needs improvement | Poor |
|--------|------|-------------------|------|
| LCP (Largest Contentful Paint) | <= 2.5 s | <= 4.0 s | > 4.0 s |
| INP (Interaction to Next Paint) | <= 200 ms | <= 500 ms | > 500 ms |
| CLS (Cumulative Layout Shift) | <= 0.1 | <= 0.25 | > 0.25 |

A page is counted as passing Core Web Vitals only when **all three** are in the good range.

## Usage

Open `index.html` in any browser, or use the [live demo](https://vuetelemetry.com/web-vitals-checker). Type your values; the ratings update live.

## Honest note

This rates the numbers you enter against the public thresholds; it does not measure your site. Get real field values from the Chrome User Experience Report, PageSpeed Insights or the `web-vitals` JavaScript library, then paste them here.

## License

MIT - see [LICENSE](LICENSE).
