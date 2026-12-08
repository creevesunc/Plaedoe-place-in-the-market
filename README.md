# PlaeDoe Direct

A responsive, static local marketplace storefront for PlaeDoe Direct.

## Storefront behavior

- Displays 15 product and vehicle listings.
- Search across listing title, description, and category.
- Filter by category.
- Each listing has an **Arrange Pickup** email inquiry link.
- Purchases are completed in person after the seller confirms availability and arrangements.

## Local-only sales policy

This storefront does **not** provide online checkout, payment processing, shipping, delivery, or remote payment. It does not collect payment details or shipping addresses.

**Meetup location:** Walmart Supercenter, 19265 Jeb Stuart Hwy, Stuart, VA 24171.

Customers should contact the seller and wait for confirmation before traveling. Prices and availability are subject to confirmation.

## Contact

- Email: chasewreeves@gmail.com
- Phone: 276-968-2529

## Run locally

Open `index.html` in a modern browser. No build step, package installation, API key, or backend is required.

## Deploy with GitHub Pages

1. Open the repository's **Settings → Pages**.
2. Under **Build and deployment**, select **GitHub Actions**.
3. The included workflow publishes the root static site on pushes to `main`.
4. After the workflow succeeds, open the Pages URL shown in repository settings.

## Project structure

- `index.html` — complete static storefront and listing data.
- `.github/workflows/pages.yml` — GitHub Pages deployment workflow.
- `.nojekyll` — disables Jekyll processing.
- `.gitignore` — common local/editor artifacts.

## Updating listings

Edit the `inventory` array in `index.html`. Each listing has an `id`, `cat`, `title`, `desc`, `price`, and `emoji`. Keep prices and descriptions accurate and verify availability before publishing changes.
