# Cybersecurity Awareness Month Campaign

**The Second Factor** is a newspaper-style awareness website about multi-factor authentication (MFA): why a password alone isn't enough anymore, what breaches cost when MFA is missing, and how to turn it on.

## What's on the page

- A front page printed on crumpled, folded newsprint, with a blackletter masthead and a Vol. / edition / date bar
- The lead story: what MFA is, real breaches that started with a stolen password and no second factor (Change Healthcare, Snowflake), and why authenticator apps and passkeys beat text-message codes
- A halftone illustration of an authenticator app with live demo codes that refresh every 30 seconds
- A "Quick hits" list of trusted authenticator apps
- A QR code and a button that open the companion video on YouTube

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole site: markup, styles and script in one file |
| `paper.jpg` | Tileable wrinkled-newsprint texture used as the page background |
| `shade.jpg` | Matching shadow map laid over the page so text and images follow the creases |

## View it

Open `index.html` in any browser. Keep the two `.jpg` files in the same folder.

To put it online for free, turn on GitHub Pages for this repo (Settings → Pages → Deploy from branch → `main` / root).

## Sources

- Microsoft Research, *How effective is multifactor authentication at deterring cyberattacks?* (2023)
- TechCrunch, UnitedHealth CEO testimony on the Change Healthcare breach (2024)
- TechTarget, Change Healthcare final victim count (2025)
- Mandiant, UNC5537 targets Snowflake customer instances (2024)
- Cybernews, 50 firms breached using stolen cloud-storage passwords (2026)
- Malwarebytes, 24 billion stolen records exposed online (2026)
- CISA, *Implementing Phishing-Resistant MFA* fact sheet

## Credits

- **Aboubakar Felix Amadou:** main idea, wireframes, and the YouTube video link
- **Claude (Anthropic):** built the website from those wireframes, including the code, article text and research, and the wrinkled-newsprint textures

Made for a Cybersecurity Awareness Month assignment.
