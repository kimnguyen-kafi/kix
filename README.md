# kix — KAFI Design System, browser build

Compiled [`@kafi/design-system`](https://github.com/Kafivn/k-ds-web-internal) (tokens, MUI theme, React components),
hosted on GitHub Pages so a plain HTML page can load it by URL, with no build step.

```
https://kimnguyen-kafi.github.io/kix/<version>/kafi-ds.js
https://kimnguyen-kafi.github.io/kix/<version>/kafi-ds.css
```

| Version | Built from |
|---|---|
| `0.11.2` | `k-ds-web-internal` tag `v0.11.2` |

Only the design system is in these files. React, MUI, Emotion and the other packages it uses are
loaded by your page from [esm.sh](https://esm.sh) through an import map. The fonts (Be Vietnam Pro,
Inter, IBM Plex Mono) are bundled in `assets/`.

## Use it in an HTML page

1. Link the stylesheet.
2. Copy the import map below. Keep every line: each package must load exactly once, or hooks,
   the theme and drag-and-drop break.
3. Import components in a `<script type="module">`. Without a build step there is no JSX, so use
   `React.createElement`.

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8" />
  <link rel="stylesheet" href="https://kimnguyen-kafi.github.io/kix/0.11.2/kafi-ds.css" />
  <script type="importmap">
    {
      "imports": {
        "@kafi/design-system": "https://kimnguyen-kafi.github.io/kix/0.11.2/kafi-ds.js",
        "react": "https://esm.sh/react@19.2.8?external=@dnd-kit/core,@dnd-kit/utilities,@emotion/react,@emotion/styled,@mui/material,react,react-dom",
        "react/": "https://esm.sh/react@19.2.8/X-ZUBkbmQta2l0L2NvcmUsQGRuZC1raXQvdXRpbGl0aWVzLEBlbW90aW9uL3JlYWN0LEBlbW90aW9uL3N0eWxlZCxAbXVpL21hdGVyaWFsLHJlYWN0LHJlYWN0LWRvbQ/",
        "react-dom": "https://esm.sh/react-dom@19.2.8?external=@dnd-kit/core,@dnd-kit/utilities,@emotion/react,@emotion/styled,@mui/material,react,react-dom",
        "react-dom/": "https://esm.sh/react-dom@19.2.8/X-ZUBkbmQta2l0L2NvcmUsQGRuZC1raXQvdXRpbGl0aWVzLEBlbW90aW9uL3JlYWN0LEBlbW90aW9uL3N0eWxlZCxAbXVpL21hdGVyaWFsLHJlYWN0LHJlYWN0LWRvbQ/",
        "@emotion/react": "https://esm.sh/@emotion/react@11.14.0?external=@dnd-kit/core,@dnd-kit/utilities,@emotion/react,@emotion/styled,@mui/material,react,react-dom",
        "@emotion/react/": "https://esm.sh/@emotion/react@11.14.0/X-ZUBkbmQta2l0L2NvcmUsQGRuZC1raXQvdXRpbGl0aWVzLEBlbW90aW9uL3JlYWN0LEBlbW90aW9uL3N0eWxlZCxAbXVpL21hdGVyaWFsLHJlYWN0LHJlYWN0LWRvbQ/",
        "@emotion/styled": "https://esm.sh/@emotion/styled@11.14.1?external=@dnd-kit/core,@dnd-kit/utilities,@emotion/react,@emotion/styled,@mui/material,react,react-dom",
        "@emotion/styled/": "https://esm.sh/@emotion/styled@11.14.1/X-ZUBkbmQta2l0L2NvcmUsQGRuZC1raXQvdXRpbGl0aWVzLEBlbW90aW9uL3JlYWN0LEBlbW90aW9uL3N0eWxlZCxAbXVpL21hdGVyaWFsLHJlYWN0LHJlYWN0LWRvbQ/",
        "@mui/material": "https://esm.sh/@mui/material@9.1.2?external=@dnd-kit/core,@dnd-kit/utilities,@emotion/react,@emotion/styled,@mui/material,react,react-dom",
        "@mui/material/": "https://esm.sh/@mui/material@9.1.2/X-ZUBkbmQta2l0L2NvcmUsQGRuZC1raXQvdXRpbGl0aWVzLEBlbW90aW9uL3JlYWN0LEBlbW90aW9uL3N0eWxlZCxAbXVpL21hdGVyaWFsLHJlYWN0LHJlYWN0LWRvbQ/",
        "@mui/icons-material": "https://esm.sh/@mui/icons-material@9.1.1?external=@dnd-kit/core,@dnd-kit/utilities,@emotion/react,@emotion/styled,@mui/material,react,react-dom",
        "@mui/icons-material/": "https://esm.sh/@mui/icons-material@9.1.1/X-ZUBkbmQta2l0L2NvcmUsQGRuZC1raXQvdXRpbGl0aWVzLEBlbW90aW9uL3JlYWN0LEBlbW90aW9uL3N0eWxlZCxAbXVpL21hdGVyaWFsLHJlYWN0LHJlYWN0LWRvbQ/",
        "@mui/x-date-pickers": "https://esm.sh/@mui/x-date-pickers@9.11.0?external=@dnd-kit/core,@dnd-kit/utilities,@emotion/react,@emotion/styled,@mui/material,react,react-dom",
        "@mui/x-date-pickers/": "https://esm.sh/@mui/x-date-pickers@9.11.0/X-ZUBkbmQta2l0L2NvcmUsQGRuZC1raXQvdXRpbGl0aWVzLEBlbW90aW9uL3JlYWN0LEBlbW90aW9uL3N0eWxlZCxAbXVpL21hdGVyaWFsLHJlYWN0LHJlYWN0LWRvbQ/",
        "@dnd-kit/core": "https://esm.sh/@dnd-kit/core@6.3.1?external=@dnd-kit/core,@dnd-kit/utilities,@emotion/react,@emotion/styled,@mui/material,react,react-dom",
        "@dnd-kit/core/": "https://esm.sh/@dnd-kit/core@6.3.1/X-ZUBkbmQta2l0L2NvcmUsQGRuZC1raXQvdXRpbGl0aWVzLEBlbW90aW9uL3JlYWN0LEBlbW90aW9uL3N0eWxlZCxAbXVpL21hdGVyaWFsLHJlYWN0LHJlYWN0LWRvbQ/",
        "@dnd-kit/sortable": "https://esm.sh/@dnd-kit/sortable@8.0.0?external=@dnd-kit/core,@dnd-kit/utilities,@emotion/react,@emotion/styled,@mui/material,react,react-dom",
        "@dnd-kit/utilities": "https://esm.sh/@dnd-kit/utilities@3.2.2?external=@dnd-kit/core,@dnd-kit/utilities,@emotion/react,@emotion/styled,@mui/material,react,react-dom",
        "@dnd-kit/utilities/": "https://esm.sh/@dnd-kit/utilities@3.2.2/X-ZUBkbmQta2l0L2NvcmUsQGRuZC1raXQvdXRpbGl0aWVzLEBlbW90aW9uL3JlYWN0LEBlbW90aW9uL3N0eWxlZCxAbXVpL21hdGVyaWFsLHJlYWN0LHJlYWN0LWRvbQ/",
        "@tanstack/react-virtual": "https://esm.sh/@tanstack/react-virtual@3.14.6?external=@dnd-kit/core,@dnd-kit/utilities,@emotion/react,@emotion/styled,@mui/material,react,react-dom",
        "react-markdown": "https://esm.sh/react-markdown@10.1.0?external=@dnd-kit/core,@dnd-kit/utilities,@emotion/react,@emotion/styled,@mui/material,react,react-dom",
        "remark-gfm": "https://esm.sh/remark-gfm@4.0.1?external=@dnd-kit/core,@dnd-kit/utilities,@emotion/react,@emotion/styled,@mui/material,react,react-dom",
        "xlsx": "https://esm.sh/xlsx@0.18.5?external=@dnd-kit/core,@dnd-kit/utilities,@emotion/react,@emotion/styled,@mui/material,react,react-dom",
        "echarts": "https://esm.sh/echarts@5.6.0?external=@dnd-kit/core,@dnd-kit/utilities,@emotion/react,@emotion/styled,@mui/material,react,react-dom"
      }
    }
  </script>
</head>
<body>
  <div id="root"></div>
  <script type="module">
    import React from "react";
    import { createRoot } from "react-dom/client";
    import { ThemeProvider } from "@mui/material/styles";
    import CssBaseline from "@mui/material/CssBaseline";
    import { lightTheme, StatusBadge, ProgressBar } from "@kafi/design-system";

    const h = React.createElement;
    createRoot(document.getElementById("root")).render(
      h(ThemeProvider, { theme: lightTheme },
        h(CssBaseline),
        h(StatusBadge, { status: "IN_PROGRESS" }),
        h(ProgressBar, { value: 62 }),
      ),
    );
  </script>
</body>
</html>
```

The page works opened straight from disk (`file://`, tested in Chrome) or served over `http(s)://`;
no local server is needed, because every module comes from kix or esm.sh.
A fuller example (list, Kanban board, Gantt chart) is `standalone/sample.html` in `k-ds-web-internal`.

**Tips**

- Import MUI by sub-path (`@mui/material/Box`, `@mui/material/styles`). The root `"@mui/material"`
  pulls in every MUI component.
- Everything `@kafi/design-system` exports is available: components, `lightTheme`, `statusPalette`,
  `tonePalette`, the `KAFI_*` chart colours, and helpers such as `formatDuration` and `sortBy`.
  The components and their props are in the DS Storybook.
- Date components (`EditableDate`, `DateRangeField`, …) need a `<LocalizationProvider>` from
  `@mui/x-date-pickers` with a date adapter, which you add to the import map yourself.
- The import map's versions match `k-treasury-mo`. `pkg/` entries carry esm.sh's shared-package list
  as an encoded `X-…` path segment, because an import-map prefix cannot end in a query string. To
  change the list: `printf 'e<packages, comma-separated, sorted>' | base64 | tr '+/' '-_' | tr -d '='`.
- GitHub Pages lets browsers cache files for 10 minutes. A released version folder is never changed.

## Publish a new version

In `k-ds-web-internal`, at the new tag:

```bash
git checkout vX.Y.Z
pnpm install
pnpm build            # → dist/
```

Then in this repo:

```bash
mkdir X.Y.Z
cp -R ../k-ds-web-internal/dist/. X.Y.Z/
git add X.Y.Z && git commit -m "Add kafi-ds X.Y.Z" && git push
```

Add the version to the table above. Never overwrite an existing version folder: pages pinned to it
would change under their users.

## Licence

Proprietary: KAFI's property, all rights reserved. Public hosting grants no licence; see
[LICENSE](LICENSE). The bundled fonts stay under the SIL Open Font License 1.1 ([third-party/](third-party/)).
