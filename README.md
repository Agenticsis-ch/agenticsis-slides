# Agenticsis Slides

A browser tool that generates a presentation from a topic, with a chart or diagram on each slide, using Claude through your own Anthropic API key.

**Live demo:** https://agenticsis-slides.vercel.app

## What it does

- Generates a deck from a topic, with a slide count you choose (5 to 15, default 8) and theme colours.
- Uses six slide types: hero, bullets, split, quote, call to action and statistic.
- Generates a chart or diagram for each slide (bar, line, donut, comparison and similar) as HTML and SVG. You can regenerate a graphic with your own prompt, skip it, or upload an image instead.
- Lets you edit slide text, then present the deck in the browser with keyboard navigation.
- Exports to PowerPoint (.pptx, with editable text), PDF (through the browser's print dialog) or a ZIP of PNG images.
- Shows a running token count and an estimated cost.

## How it works and where your data goes

The app is a static front end. There is no server of ours and no database.

- Your topic and the slide content are sent from your browser directly to the Anthropic API (`api.anthropic.com`) with your own API key. Anthropic processes those requests under your account and its own terms.
- Your API key is stored in your browser's `localStorage` (key `agenticsis_api_key`) and is sent only to Anthropic. Anyone with access to your browser profile can read it, so use a key with a spend limit and remove it on shared computers.
- While you present, the deck is auto-saved to `localStorage` (key `agenticsis_slides_session`) so you can resume it later in the same browser. Uploaded images are included when they fit; if the storage quota is exceeded they are dropped from the saved copy. Clear your site data to remove it.
- Exports are created in your browser. Nothing is uploaded.
- The page loads its fonts from Google Fonts, so Google sees an ordinary page request from your browser.
- The repository contains no analytics code.

## Run it locally

```bash
npm install
npm run dev      # development server
npm run build    # type-check and production build into dist/
npm run lint     # ESLint
npm run preview  # serve the production build
```

No environment variables are needed: the key is entered in the app. The `.env.example` file lists `VITE_ANTHROPIC_API_KEY`, but the code does not read it. Node.js 20.19 or newer is recommended.

## Stack

React 19, TypeScript, Vite, Tailwind CSS 4, Anthropic SDK (browser mode), PptxGenJS, html2canvas, JSZip, file-saver.

## Limitations

- Needs your own Anthropic API key; a deck makes several model calls (one for the outline plus one per graphic) and costs tokens on your account. The model (`claude-opus-4-6`) is hard-coded, so costs per deck are higher than with smaller models.
- The charts are drawn from what the model remembers. There is no web search or data lookup, so figures, years and sources in the graphics and statistic slides can be wrong or out of date. Verify every number before you present it.
- The PDF export uses the browser's print dialog, and the PDF and PNG exports are screenshots, not editable. Only the PPTX export keeps text editable.
- Generated graphics are inserted into the page as HTML. Treat decks and sessions from unknown sources with the same care as any other web content.
- There are no automated tests.

## Status

Stable free tool. Issues are welcome; there is no feature roadmap.

## License

The code in this repository is licensed under [Apache-2.0](LICENSE). You may use, copy and change it.

Built by Sofía Salazar Mora with Claude Code as pair programmer. A free tool by [Agenticsis](https://agenticsis.ch).
