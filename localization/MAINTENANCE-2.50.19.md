# n8n 2.50.19 maintenance

The language pack moves directly from 2.46.7 to 2.50.19, the version published under the `n8n` npm package's `latest` tag at the time of verification. The version watcher tracks that npm tag. Intermediate versions were not tested individually. This release does not certify the separate n8n 3.x distribution.

## Sources and coverage

- [n8n 2.50.19](https://github.com/n8n-io/n8n/releases/tag/n8n%402.50.19) declares `n8n-editor-ui@2.50.15`, `n8n-nodes-base@2.50.17`, and `@n8n/n8n-nodes-langchain@2.50.18`.
- The editor package has no source maps. The [English catalog](https://github.com/n8n-io/n8n/blob/n8n%402.50.19/packages/frontend/%40n8n/i18n/src/locales/en.json) comes from the corresponding release tag, whose editor version matches the npm dependency. Node text comes from the published node definitions.
- Each locale adds 1,306 uncovered editor strings and 169 new or changed node strings, for 39,724 unique keys per locale. Technical identifiers and examples can match the source. This incremental count excludes older untranslated node text and is not a measure of live UI coverage.

## Verification

The generated overlays were tested with short counters, plural forms, formatted WhatsApp numbers, and protected code and output text. The installer ran in isolation against the four official npm packages. Reinstalling produced no new node translation files, and removing each language restored all 45,269 original files byte for byte.

Publishing requires macOS, Windows and Linux checks. Traditional Chinese and Spanish remain previews pending native-speaker UI review.
