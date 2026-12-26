# AutoStock · Inventory and restocking

[Try the inventory demo](https://anas-al-munyah-demos.anas-aboud.chatgpt.site/autostock/) · [Browser tests](https://github.com/Anas-Aboud/autostock-system-analysis/actions/workflows/tests.yml)

How should staff know which products need attention and how much to reorder? This university systems-analysis project follows the decision from a stock-level change to a proposed supplier request.

**My role on the team** was to write the [functional and non-functional requirements](docs/requirements.png), create the [event table](docs/event-table.png) and [UML use case diagram](docs/use-case-diagram.png), and design the [Figma screens](docs/figma-overview.png) for monitoring stock and restocking.

## From a requirement to a screen

The original submission was a design and analysis project. The later HTML, CSS and JavaScript prototype lets you try part of the proposed workflow with sample electronics data.

![Dashboard showing stock alerts and the restock queue](docs/ui-preview.png)

1. Open the demo or [index.html](index.html) locally and choose **Critical** in the restock queue.
2. Select **Restock** for the USB-C cable. The example shows 6 units in stock and a target of 50, so the dialog suggests 44.
3. Change the quantity and create a simulated request. The page displays a confirmation. No supplier receives an order and no stock level changes.

[Inventory](docs/inventory-screen.png) · [Restock rules](docs/restock-rules-screen.png) · [Suppliers](docs/suppliers-screen.png) · [Mobile view](docs/mobile-preview.png)

## Scope

The dashboard summary and six-product catalog are separate examples. Search and filters run in the browser. Login, persistent inventory, automatic ordering, supplier integration and the performance targets in the requirements remain proposed features.

## Run the browser tests

With Node.js and npm installed, run these commands from the repository folder.

```sh
npm install
npx playwright install chromium
npm test
```

To use an existing Chromium installation, set `CHROMIUM_PATH` to its executable path and skip the browser download.

[The Playwright suite](tests/smoke-test.mjs) exercises all four dashboard screens, critical-stock filtering, cancelling with an empty quantity, creating a simulated request, and checking the count after a product search.
