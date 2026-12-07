# Editor v1.3 capabilities

Use these options only when advertised by the live runtime. The repository helper contract is 6.5.0; an installed older helper can have fewer capabilities. Exact project/session, Canvas scope and fresh expected revisions remain required. See the [generated schemas](mcp-mutation-contract.json) and [types](mcp-mutation-contract.d.ts).

## Mockups and shapes

`mockup.style` accepts `ui` in addition to `basic` and `realDevice`. `frameColor` uses the ordinary RGBA color object and controls the UI frame. Discover compatible mockups through `list_mockups`; do not invent device IDs or dimensions.

For an existing mockup, use `edit_canvas.changes.update.mockup` with its observed reference. Send only the requested style/color properties and preserve the screenshot source and other geometry. Colors require red, green, blue and alpha components in 0...1. Verify the committed style and color in state and preview before reporting completion.

Simple shapes and blobs are Drawings, discoverable through `list_drawings`. Use the observed `assetID`; no separate asset family or shape tool is needed. Newly added shapes default to black with no border. Size retains the native proportions.

## Graphic appearance

Symbols, Drawings, Illustrations and Managed Images expose `effects` in state and in add/update payloads:

- `borderColor`, `borderWidth`: silhouette outline; width zero removes it.
- `shadowColor`, `shadowBlur`, `shadowOpacity`, `shadowOffsetX`, `shadowOffsetY`: native shadow; opacity zero removes it.

Colors are RGBA objects. Width/blur are nonnegative, opacity is 0...1, offsets may be negative. Omitted effect properties preserve the current values. Empty effects patches are invalid.

Managed Images, including existing SVG images, accept `fill` as a solid or a two-color gradient. `originalColors: true` clears the override. Do not combine it with `fill`. An omitted fill preserves the exact current tint and every observed gradient stop. Do not round-trip an arbitrary observed gradient through the two-color write schema. This does not add SVG ingress: stage only formats advertised by the live image transport.

## Replace a graphic

Use `edit_canvas.changes.replaceAssets` instead of delete/add. Each entry has an existing `reference` and one exact `replacement`:

```json
{"reference":{"kind":"drawing","id":"<observed UUID>"},"replacement":{"kind":"symbol","symbolID":"star.fill"}}
```

Other sources are `{"kind":"drawing","assetID":"<observed ID>"}`, `{"kind":"illustration","assetID":"<observed ID>"}`, or `{"kind":"image","source":{"kind":"staged","ref":"<fresh staged ref>"}}`. Resolve catalog IDs live. Managed Image references come from the normal native transfer/staging workflow; paths and base64 are not replacement authority.

The native replacement retains the element UUID, center, rotation, opacity, zIndex, overflow and effects, fits the new intrinsic proportions in the prior bounds, and remaps group membership if the family changes. Image-to-image replacement also retains corner radius and tint. Reobserve the resulting kind and geometry before dependent edits; the old family reference is no longer valid after a cross-family replacement. Stage refs are consumed only after a successful commit. A failed or stale transaction does not consume them. Never replay a successful or uncertain replacement.

## Public App Store association

`read_public_app` reads the current public listing and persistence. `search_public_apps` searches by user-supplied name or App Store URL plus a two-letter `country`, without linking. Identify the intended candidate, then call `link_public_app` with its short-lived session-bound `candidateRef` and `expectedProjectRevision`. On expiry or intervening project edits, search again; do not reconstruct a candidate reference or automatically select the first result.

A public association requires no API key and grants no authenticated Target, version, locale or publishing authority. The ordinary [Target workflow](target-app.md) still governs ASC-dependent requests. A conflicting publishing Target is refused without clearing it. After an uncertain link reply, reconcile with `read_public_app` on the same exact project/session before any further mutation. Applied is not necessarily saved; inspect persistence.
