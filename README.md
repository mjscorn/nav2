# Hybrid nav concept

Interactive **Hybrid nav concept** prototype for QuickBooks left-navigation research. Click-to-open flyouts, customize modal, and apps edit mode. Hub/spoke navigation: L0 items open a dedicated panel with L1/L2 options, recents, shortcuts, and contextual entry points for that domain.

**Live site:** https://github.intuit.com/pages/myoung8/hybrid-nav-concept/

Exported from [Concept B](https://github.intuit.com/myoung8/nav-concept-tests/tree/master/3.0) in `nav-concept-tests`.

## Preview locally

```bash
python3 -m http.server 8081
```

Open http://127.0.0.1:8081/

## Update from source

From the `nav-concept-tests` repo:

```bash
./scripts/deploy-hybrid-nav-concept.sh
```

## What you can test

- Left nav: collapse/expand, app L0 → L1 navigation, bookmarks, reports, feed
- **Create** menu (condensed + expanded mega-menu)
- Global search and Ask AI panel (mock data)
- Customize modal (appearance, pinned apps, nav behavior)
- Profile flyout and company switcher

All interactions use static mock data — nothing hits a real backend.
