# COSRX product landing page

An independent frontend study of a single-product shopping page. The design uses React 19 and TypeScript to guide visitors from the product overview to usage instructions and an offer link.

## Explore the page

| Design choice | Implementation |
| --- | --- |
| Separate the page layout from individual sections | [App.tsx](App.tsx) composes the header, hero, benefits, comparisons, testimonials, instructions, offer and footer. |
| Keep calls to action consistent | The [Button](components/Button.tsx) component accepts a variant and an optional link. The [offer section](components/LimitedOffer.tsx) supplies its destination. |
| Keep product copy editable | [Constants](constants.ts) and [types](types.ts) hold shared content and definitions. |

## Run locally

```sh
npm install
npm run dev
```

Run `npm run build` followed by `npm run preview` to inspect the compiled page. The [HTML entry point](index.html) loads Tailwind and web fonts over the network. The interface requires no AI key.

## Review checklist

- Check the [hero](components/Hero.tsx) and [usage instructions](components/HowToUse.tsx) at phone and desktop widths.
- Tab through interactive controls. Inspect the offer destination before following any external link.
- Review all copy, testimonials, image rights and product claims before any commercial use.

This is a portfolio exercise built from an AI Studio scaffold. It has no official brand affiliation, inventory system, order processing or checkout backend.
