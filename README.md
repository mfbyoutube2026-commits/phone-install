# CalculatorMFB — Free Online Calculators for Pakistan

**Live site: https://calculatormfb.site**

Free calculators and step-by-step guides for everyday money and date math in Pakistan — no sign-up, no paywall, works on any phone.

## What's inside

- **Loan & finance:** EMI calculator, car loan EMI (Karachi), bike loan EMI, home loan (Mera Pakistan Mera Ghar), salary tax, freelancer IT-export tax, FBR property transfer tax
- **Islamic finance:** Zakat calculator (Nisab), Islamic inheritance calculator
- **Everyday math:** age, percentage, LCM & GCF, GST, BMI, date calculator, unit converter, CGPA to percentage, marla to square feet
- **Guides (English + Roman Urdu):** EMI kaise calculate karein, Zakat kaise nikalein, LCM kaise nikalein, and more under `articles/`

Rates and formulas come from official sources — the State Bank of Pakistan, FBR tax slabs, the Sarafa Association — and every page names its source and the date it was checked.

## Tech

Plain static HTML, CSS and vanilla JavaScript. No build step, no framework, no backend. Deploy anywhere static hosting works; the live site runs on Cloudflare Pages.

```bash
# preview locally
python3 -m http.server 8000
# deploy (Cloudflare Pages)
npx wrangler pages deploy . --project-name calculator-ai
```

## Notes for anyone deploying a copy

- **Binary assets are not in this repo** (the connector used to publish it handles text files only): `og-image.png`, the article header images under `articles/images/`, `assets/farhan.jpg`, the walkthrough poster, and the two walkthrough videos under `assets/`. Add your own images or restore them from the live site.
- **Analytics:** the Cloudflare Web Analytics beacon token is a placeholder (`YOUR_CLOUDFLARE_BEACON_TOKEN`) — put your own token in, or remove the beacon script tag.
- **Search Console:** the Google verification HTML file is not included — add your own.
- `ads.txt` carries the site's AdSense publisher ID; replace it with yours if you run ads.

## Author

Built by **Muhammad Farhan** — AI automation developer. Portfolio: https://farhan-portfolio-5ep.pages.dev/

## License

MIT — see [LICENSE](LICENSE).
