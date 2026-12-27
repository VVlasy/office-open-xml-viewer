# OpenCloud Office Viewer 0.1.1 with a main-part fix

A build of [opencloud-office-viewer](https://github.com/lsheva/opencloud-office-viewer)
0.1.1 (commit 169b657, AGPL-3.0-or-later), unchanged, against
[office-open-xml-viewer](https://github.com/yukiyokotani/office-open-xml-viewer)
v0.89.8 (MIT) with `office-open-xml-viewer-0.89.8-main-part.patch` applied.

To build it: apply the patch to v0.89.8, run `pnpm build:wasm`, copy
`packages/{docx,xlsx,pptx}/src/wasm/*_parser_bg.wasm` over the files of the same
name in the viewer's `node_modules/@silurus/ooxml/dist`, and run `pnpm build`
in the viewer. `SHA256SUMS` lists the files of the result.
