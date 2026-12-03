# Applied Heat email signature

A page for Applied Heat staff to build, copy and install their email signature.

- `index.html`: the signature builder. Fill in name, job title, email and phone, copy the signature, then follow the install steps for Outlook, Gmail, Apple Mail or phones.
- `signature.html`: Elmarie Myburgh's signature as a standalone HTML file.

## Images

The signature loads its images from `https://appliedheat.co.za/wp-content/uploads/2026/12/`:

- `Applied-Heat-logo.png`
- `signature-rate-great.png`, `signature-rate-okay.png`, `signature-rate-poor.png`
- `Fiery-Christmas-banner-–-bauble-v5.gif`

Keep those files in the website's media library. Renaming or deleting them breaks every signature.

## Editing

- **On the page:** change the details and links in the form, then copy again.
- **In `signature.html`:** the name, job title and email sit straight after the `<!-- NAME -->`, `<!-- TITLE -->` and `<!-- EMAIL -->` markers. Every link is an `href` value. Phone links are written `tel:+27117864200`, with no spaces.
- **After 18 January 2027:** untick the festive box on the page, or delete everything from `<!-- FESTIVE START -->` to `<!-- FESTIVE END -->` in `signature.html`.
