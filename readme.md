# Yomi Documentation

The documentation of [Yomi](https://github.com/yomiwatch/yomi-server), shown on the Yomi website.

## Structure

- One Markdown file per page. `documentation.md` is the navigation: the sidebar on the website,
  in that order.
- Links between pages use `/docs/{{version}}/<page>#<anchor>`. The website replaces
  `{{version}}` with the version the reader is looking at.
- Every page starts with a `# Title`, then a list of its sections. Each `##` and `###` heading
  has an anchor right above it: `<a name="anchor"></a>`, so links keep working when a heading's
  text changes.

## Versions

Each released version has its own branch (for example `1.x`); `main` describes the next
release. Fix documentation on the oldest branch it applies to; it is merged upwards.

## Contributing

Pull requests are welcome. Keep sentences short, use the names the admin screen uses, and
write for someone running Yomi at home, not for a developer of Yomi. Developer and API
documentation lives in the [server repository](https://github.com/yomiwatch/yomi-server).
