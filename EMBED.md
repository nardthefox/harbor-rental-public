# Embedding the Rental Property Snapshot

This calculator is built to sit inside an iframe about 360–1200px wide. It does not break out of the frame. **Download PDF** uses the browser’s print dialog and works in an iframe if the frame is allowed to open dialogs.

Published URL: https://nardthefox.github.io/harbor-rental-public/

## Suggested snippet

```html
<iframe
  id="rental-snapshot"
  title="Rental Property Snapshot"
  src="https://nardthefox.github.io/harbor-rental-public/"
  loading="lazy"
  style="width:100%;max-width:1200px;border:0;min-height:7000px;"
  sandbox="allow-scripts allow-same-origin allow-modals"
></iframe>
<script>
  window.addEventListener("message", function (event) {
    var data = event.data;
    if (!data || data.source !== "harbor-rental-snapshot" || data.type !== "resize") return;
    var frame = document.getElementById("rental-snapshot");
    if (frame && typeof data.height === "number" && data.height > 0) {
      frame.style.minHeight = "0";
      frame.style.height = data.height + "px";
    }
  });
</script>
```

The starting `min-height` avoids a short flash before the first resize message. The handler must set `frame.style.minHeight = "0"` (or set `min-height` to the reported height) **before** setting `height`. If it does not, the 7,000px starting `min-height` wins over a shorter desktop height and leaves a large blank gap below the page.

## Sandbox notes

- `allow-scripts` is required for the calculator to run.
- `allow-same-origin` lets **Clear my data** and optional saving use `localStorage` on the framed origin (the calculator’s own origin, not the parent page). Saved numbers never leave the visitor’s device.
- `allow-modals` is required for **Download PDF** (`window.print`). If you omit it, the rest of the tool still works but print may be blocked.
- Do not add `allow-top-navigation` or similar. The calculator does not navigate the parent and does not frame-bust.
- The resize message is only `{ source, type, height }`. It does not include the visitor’s inputs or results. You can check `event.origin` against the calculator’s published origin if you want to be stricter than the example.

## Recommended height

The page opens empty. The iframe posts `{ source: "harbor-rental-snapshot", type: "resize", height }` after layout, and again after the snapshot’s open or close transition ends. Headless Chromium, real self-hosted fonts, More detail closed:

| Width | Empty (posted px) | Rental A, Year 1 loaded (posted px) |
|---|---:|---:|
| 320 | 2812 | 6708 |
| 342 | 2788 | 6325 |
| 360 | 2708 | 6052 |
| 390 | 2608 | 5768 |
| 412 | 2608 | 5507 |
| 430 | 2584 | 5352 |
| 956 | 1562 | 3313 |
| 1280 | 1542 | 3233 |
| 1920 | 1542 | 3233 |

With More detail open after Rental A Year 1, the posted height is 6,606px at 342px wide and 3,575px at 956px wide.

Use a starting `min-height` of **7,000px** so a phone is not clipped before the first resize message, including if the snapshot opens before that message lands. The handler then replaces that with the posted height. Adding units or a balloon note will post a taller height.

The content column is 1,120px max. The page is comfortable from 320px wide up. On a wider parent, cap the iframe (`max-width: 1200px`) and center it. The calculator centers its own 1,120px column inside a wider frame.
