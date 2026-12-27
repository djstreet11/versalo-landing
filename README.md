# Versalo landing page

A one-page landing page for Versalo, a fictional app that translates Shopify stores into 30 languages. Built as a work sample.

Live: https://djstreet11.github.io/versalo-landing/

## Files

- `index.html`: the whole page, with its CSS and JavaScript inline. No framework, no build step, no external requests.
- `og.png`: the 1200×630 image for social previews. The page itself does not load it.

## Run locally

Open `index.html` in a browser.

## Where things are

- **Tracking:** the `submit` handler at the bottom of `index.html` runs `window.dataLayer.push({event: "generate_lead", plan: "starter"})` once, only after the form passes validation.
- **Validation:** the `rules` object just above it, one rule per field.
- **Colours:** the variables at the top of the `<style>` block.

The form has no backend. It does not send or store anything.

## How it was tested

In real Chrome at 390 px, against the live URL: empty, partial and invalid submits, a valid submit, a double click, a keyboard-only sign-up, the `dataLayer` contents after each, sideways scroll at 320 to 1440 px, the head tags, and PageSpeed Insights on mobile.
