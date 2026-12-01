# 9 Website Platforms, Tested Live (2027 Open Dataset)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24702297.svg)](https://doi.org/10.5281/zenodo.24702297) · [Figshare Mirror (`10.6084/m9.figshare.35165824`)](https://doi.org/10.6084/m9.figshare.35165824) · [Harvard Dataverse (`10.7910/DVN/77POMS`)](https://doi.org/10.7910/DVN/77POMS)

Anonymized live benchmark of **406 verified U.S. websites across 9 website platforms** (377 clean HTML audits and 116 completed mobile Lighthouse runs), published by **[Mirin Research](https://mirin.com/research)** under **CC BY 4.0**.

- **Interactive Visual Report:** [9 Website Platforms, Tested Live](https://mirin.com/research/website-builder-benchmarks-2027)
- **Technical Summaries (Canonical to Mirin Research):** [Dev.to (406-Site Breakdown)](https://dev.to/mirinlabs/we-audited-406-live-websites-across-9-website-builders-94-missed-3s-mobile-lcp-mirin-research-cbd) · [Hashnode (Mirin Research Blog)](https://mirinlabs.hashnode.dev/9-website-platforms-tested-live-2027-website-builder-benchmarks-406-site-mirin-research-audit)
- **Companion Reports:**
  - [Can AI Search Actually Read Local Websites? (1,063 sites)](https://mirin.com/research/local-business-ai-search-readability-2027) ([open dataset](https://github.com/mirinlabs/ai-search-readability-benchmark-2027))
  - [The 10-Second Waiting Room: Why Therapy Websites Lose Mobile Clients (170 sites)](https://mirin.com/research/state-of-therapist-websites-2027) ([open dataset](https://github.com/mirinlabs/website-speed-benchmarks-2027))
  - [Which Small-Business Industries Have the Slowest Websites? (692 sites)](https://mirin.com/research/small-business-website-speed-benchmark-2027) ([open dataset](https://github.com/mirinlabs/website-speed-benchmarks-2027))
- **Direct R2 CSV Download:** [`mirin-platform-fleet-benchmarks-2027-anonymized.csv`](https://assets.mirin.com/marketing/datasets/mirin-platform-fleet-benchmarks-2027-anonymized.csv)

![9 Website Platforms, Tested Live](https://mirin.com/research/charts/platform-fleet-benchmarks-2027.png)

## Headline Findings

| Platform | Verified Sites | Median Est. Google Visits/mo | Under 10 Visits/mo | Median AI Score | Missing Local Schema | Verified `/llms.txt` | HTTP 403 WAF | Mobile Lab LCP |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| [Brighter Vision](https://mirin.com/compare/brighter-vision) | 50 | 251.3 | 12.0% | 78.0/100 | 68.8% | 33.3% | 4.0% | 8.09s (n=18) |
| [PatientGain](https://mirin.com/compare/patientgain) | 39 | 747.4 | 5.1% | 88.1/100 | 8.1% | 5.4% | 5.1% | n < 10 |
| [Scorpion](https://mirin.com/compare/scorpion) | 17 | 156.7 | 29.4% | HTTP 403 | Blocked | Blocked | 100.0% | n < 10 |
| [GoDaddy](https://mirin.com/compare/godaddy) | 50 | 7.1 | 56.0% | 72.7/100 | 6.0% | 70.0% | 0.0% | n < 10 |
| [Showit](https://mirin.com/compare/showit) | 50 | 194.7 | 14.0% | 57.0/100 | 92.0% | 4.0% | 0.0% | 7.21s (n=18) |
| [Squarespace](https://mirin.com/compare/squarespace) | 50 | 171.5 | 12.0% | 73.0/100 | 16.0% | 0.0% | 0.0% | 13.21s (n=18) |
| [Webflow](https://mirin.com/compare/webflow) | 50 | 75.9 | 24.0% | 80.3/100 | 42.0% | 20.0% | 0.0% | 5.46s (n=18) |
| [Wix](https://mirin.com/compare/wix) | 50 | 80.0 | 28.0% | 76.2/100 | 4.0% | 96.0% | 0.0% | 6.37s (n=18) |
| [WordPress](https://mirin.com/compare/wordpress) | 50 | 89.4 | 30.0% | 65.5/100 | 71.4% | 16.7% | 16.0% | 5.27s (n=18) |

## Files Included

- [`data/mirin-platform-fleet-benchmarks-2027-anonymized.csv`](data/mirin-platform-fleet-benchmarks-2027-anonymized.csv): 406 anonymized, shuffled, binned U.S. website records with zero domains, URLs, or business names.
- [`data/platform-fleet-benchmarks-2027.json`](data/platform-fleet-benchmarks-2027.json): Aggregate cohort metrics, 95% Wilson confidence intervals, quartiles, and Lighthouse summaries.

## Citation (CC BY 4.0)

> Mirin Research (2026), "9 Website Platforms, Tested Live": anonymized benchmark of 406 verified live U.S. websites across 9 platforms (377 clean HTML checks, 116 mobile Lighthouse runs). 94.0% of mobile runs exceed 3s (3.4% under 2.5s LCP); 23.4% earn under 10 estimated monthly organic Google visits; 38.7% omit LocalBusiness JSON-LD. https://mirin.com/research/website-builder-benchmarks-2027

## License

Published under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE).
