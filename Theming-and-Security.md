# Theming and Security

UnixNotis separates local presentation files from notification trust decisions. Local CSS is a user
configuration input; sender-controlled paths, images, names, and actions are untrusted notification
input.

## Contents

- [Runtime CSS contract](#runtime-css-contract)
- [Layer ownership](#layer-ownership)
- [Trusted identity and claimed presentation](#trusted-identity-and-claimed-presentation)
- [Notification image roles](#notification-image-roles)
- [SVG rendering boundary](#svg-rendering-boundary)
- [Media artwork policy](#media-artwork-policy)
- [Preset and export safety](#preset-and-export-safety)
- [Safe styling workflow](#safe-styling-workflow)

## Runtime CSS contract

The runtime always loads the five active theme layers from `[theme]`:

1. `base.css`
2. `panel.css`
3. `popup.css`
4. `widgets.css`
5. `media.css`

`theme.toml` is legacy/theme-directory compatibility metadata, not part of normal preset export or a
runtime requirement. A configured file is loaded on startup and again after a debounced watcher event.
Missing, empty, invalid UTF-8, oversized, symlinked,
non-regular, or unreadable files use the embedded fallback for that layer and keep the process
running.

The file reader accepts only regular files, refuses symlink traversal, and uses one shared bounded
CSS-size policy for runtime loading, `noticenterctl css-check`, and preset inspection. Relative CSS
asset URLs are rebased against the stylesheet path. Remote CSS assets are not fetched by the runtime.

User selectors remain later than generated geometry overrides where an intentional runtime policy
does not need to win. Reduced-motion is an active accessibility policy and may therefore override
animation rules in the panel.

## Layer ownership

| File | Owns |
| --- | --- |
| `base.css` | shared tokens, typography, surfaces, common states |
| `panel.css` | panel shell, header, notification rows, group headers, panel actions |
| `popup.css` | popup shell, identity row, popup actions and close controls |
| `widgets.css` | quick settings, sliders, stat cards, command cards, section layout |
| `media.css` | MPRIS card geometry, cover art, transport buttons, player navigation |

The Rust widget hierarchy owns allocation, stack measurement, and interaction. CSS owns visual
treatment. Stacked notification layers use a measured same-cell grid with positive offsets; old
negative-margin overlay recipes are not compatible with the current list-row contract.

## Stable notification hooks

Important panel hooks include:

- `.unixnotis-panel-card-row`
- `.unixnotis-panel-card`
- `.unixnotis-panel-card-grouped`
- `.unixnotis-panel-card.collapsed-group-preview`
- `.unixnotis-group-row-collapsed`
- `.unixnotis-group-row-expanded`
- `.unixnotis-panel-card-thumbnail`
- `.unixnotis-panel-content-image`
- `.unixnotis-panel-sender-visual`
- `.unixnotis-panel-card-has-actions`
- `.unixnotis-panel-card-no-actions`
- `.unixnotis-panel-card-has-thumbnail`
- `.unixnotis-panel-card-no-thumbnail`
- `.unixnotis-dnd-menu`

The structural notification row gap is a GTK layout invariant, not a theme token. Keep the card
surface full-width and avoid selectors that set a fixed width or negative top margin on a row.

## Trusted identity and claimed presentation

The daemon returns an attribution record containing a daemon-selected display name, the sender's
claimed name, resolved desktop id, badge icon, assurance, interaction policies, reason, and grouping
key. A claimed app name or desktop id is bounded and presentation-only. It cannot become identity
evidence or select the trusted badge. The `app` rule uses only positively assured daemon-resolved
identity and fails closed for unresolved, conflicting, or relay attribution; `claimed_app` is the
explicit opt-in rule for matching the sender-controlled `app_name` claim.

The interaction policies are independent:

- default activation
- action buttons
- inline reply

Visual permission is also independent from activation. A trusted local application may provide a
bounded visual even when activation requires confirmation. Unresolved, relayed, conflicting, and
portal-only senders cannot cause host-path reads.

## Notification image roles

The daemon stores pixels, not sender filesystem paths:

| Role | Meaning | Client placement |
| --- | --- | --- |
| `ConversationAvatar` | contact, group, conversation, or account image | identity/avatar slot, 56×56 px in the panel |
| `ApplicationProvidedIcon` | sender-provided decorative application visual | decorative thumbnail only; trusted badge stays visible |
| `ContentImage` | screenshot, attachment, or message image | content-media slot, subject to thumbnail setting |
| `None` | no usable sender visual | no image slot |

Communication image data may become a conversation avatar only after generic communication evidence
and positive local association are present. The UI must check both the role and non-empty sanitized
pixels so a history row cannot render a blank avatar tile.

Host-path admission requires positive identity and verified launch evidence. The daemon opens files
with no-follow, regular-file, nonblocking, close-on-exec semantics, applies byte/dimension/pixel
limits, decodes off the GTK thread, downsamples avatars/application visuals to a small bounded size,
and gives content thumbnails a separate limit. Clients never receive a sender path.

## SVG rendering boundary

The `unixnotis-svg-renderer` helper rasterizes local SVG assets before GTK receives them. It accepts
at most 1,024,000 SVG bytes and produces no more than 2048×2048 pixels. Secondary embedded or
external images are rejected. The helper clears the inherited environment and applies Linux CPU,
address-space, and file-size limits. These limits reduce parser and raster workload, but the helper
is a constrained renderer rather than a complete filesystem sandbox.

The helper is part of the installed UnixNotis binary set. A missing helper, rejected SVG, invalid
UTF-8 asset, or oversized image fails closed and leaves the application running with a fallback icon
or no image. Preset import applies the same local-file and asset checks before writing files.

## Media artwork policy

The media defaults are:

```toml
[media]
show_art = true
local_art_policy = "all_admitted"
remote_art_policy = "native_only"
```

Native admitted players may use bounded regular local files. Browser-family players never receive
local-file artwork under any policy. Native players may fetch public HTTPS artwork under
`native_only`; browser HTTPS artwork requires the explicit `browsers_too` policy. Private addresses,
localhost, credentials, redirects, and proxy use remain denied.

Browser MPRIS deduplication uses process identity first. Plasma browser bridges may carry a
`kde:pid` source hint, which is used only as a deduplication relationship and never as security
authority. Independent browser processes remain separate even when track metadata matches.

## Preset and export safety

`theme.toml` is local theme-directory compatibility metadata, not part of normal preset export, and
does not decide whether local runtime CSS is read. Preset import still validates archive paths, CSS references,
image assets, executable content, and bounded input before writing. Remote CSS references are rejected
by default. Expert external CSS import is a one-time, confirmed materialization step; runtime remains
self-contained.

Use:

```sh
noticenterctl css-check
noticenterctl theme export-stock
noticenterctl preset inspect setup.unixnotis
noticenterctl preset import setup.unixnotis --dry-run
```

The export command creates editable copies in a new directory and refuses to overwrite an existing
destination. Re-export a shared bundle with the target CLI after reviewing its commands and paths.

## Safe styling workflow

1. Back up the config directory or export a known-good preset
2. Edit one layer at a time
3. Run `noticenterctl css-check`
4. Keep the panel or popup process open to observe hot reload
5. Use the stable hooks rather than changing widget structure
6. Restart all three processes after Rust/layout changes
7. Export a fresh preset only after local paths and scripts are portable

If a file is invalid, embedded styling appears by design. That fallback is not evidence that local
CSS loading has been disabled.
