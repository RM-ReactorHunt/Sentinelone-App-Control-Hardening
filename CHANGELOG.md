# Changelog

## V2.1 — Initial repository edition

- Documented pilot settings, CSV import, validation, staged enforcement, and rollback using the supplied console captures.
- Prepared the public CSV from the supplied site export. Cleared `Scope Id`, `Scope Name`, and `Scope Path` and standardized line endings to CRLF. Preserved the 24 columns, rule order, and all other field values. The original export remains with the maintainer.
- Prepared the workbook for publication. Translated worksheet labels and status values, and removed the embedded private storage path, editor metadata, and Office add-in metadata. Retained the coverage, inventory, authorization, shadow AI, and research sheets.
- Preserved the supplied cover and three console captures byte-for-byte. Added artifact checksums and reconciled the workbook inventory to the CSV offline. Console import and endpoint enforcement still require tenant validation.
