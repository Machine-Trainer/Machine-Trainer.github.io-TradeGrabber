# Machine-Trainer.github.io-TradeGrabber

TradeGrabber GitHub Pages documentation site.

## Structure

- `index.md`: docs homepage
- `account-api-binding/`: exchange onboarding and API binding docs in Markdown
- `faq/`: common issues and troubleshooting
- `_layouts/`: shared Jekyll layouts
- `_config.yml`: GitHub Pages / Jekyll config
- `assets/css/site.css`: shared site styles

## Recommended content hierarchy

1. Home
2. Getting Started
3. Account Opening and API Binding
4. FAQ
5. Support / Changelog

## GitHub Pages deployment

1. Push this repository to GitHub.
2. In GitHub, open `Settings -> Pages`.
3. Set `Build and deployment` to `Deploy from a branch`.
4. Select the publishing source as the default branch and the `/ (root)` folder.
5. Save, then wait for GitHub Pages to build the Jekyll site from the Markdown source files.

For a repository named `Machine-Trainer.github.io-TradeGrabber`, the project site path is typically:

`https://<your-github-username>.github.io/Machine-Trainer.github.io-TradeGrabber/`

If you later bind a custom domain, add a `CNAME` file at the repository root.

## Local development

1. Install gems:
   `bundle install`
2. Start the local server:
   `bundle exec jekyll serve`
3. Open:
   `http://127.0.0.1:4000/`
