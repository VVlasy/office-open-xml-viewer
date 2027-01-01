# OpenCloud Office Viewer 0.1.1 with library 0.92.1

A build of [opencloud-office-viewer](https://github.com/lsheva/opencloud-office-viewer)
(commit 169b657, AGPL-3.0-or-later). The only change is `bump-to-0.92.1.patch`:
`@silurus/ooxml` and `@silurus/ooxml-legacy-office` 0.89.8 -> 0.92.1, the first
release that opens files whose main part has another name.

To build it: apply the patch, `pnpm install --ignore-scripts`, `pnpm build`.
`SHA256SUMS` lists the files of the result.
