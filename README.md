# Moiz Zulfiqar | Performance Marketing Portfolio

## Publish on GitHub Pages

1. Create or open your GitHub repository. Extract the ZIP and upload its contents (not the enclosing directory) to the root of the repository. Keep `index.html` and `images/` at the same level, with all filenames unchanged. Commit to `main`.
2. In the repository, open **Settings > Pages**. Under Build and deployment, select **Deploy from a branch**, choose `main` and `/ (root)`, and save.
3. Open the website link shown in Pages after deployment. A project site normally uses `https://YOUR-USERNAME.github.io/YOUR-REPO/`.

## Before sharing with clients

- The profile photo is still a placeholder. The existing Add photo button only previews a local image temporarily. For a permanent photo, put `profile.jpg` in `images/`, edit `index.html` to add `src="images/profile.jpg"` to the image with id `heroProfilePhoto`, remove its `hidden` attribute, and add `hidden` to `heroPortraitPlaceholder` and `heroPhotoLabel`. You may also hide the preview-only photo button.
- Search for `contactConfig` in `index.html` and update the configured email if needed and add HTTPS LinkedIn/Instagram profile links when available. Phone and WhatsApp links are configured. The inquiry form sends submissions through FormSubmit to moizzulfiqar96@outlook.com. After deployment, submit a test inquiry, open the FormSubmit activation email (check Junk), and activate the form. Submit a second test to confirm delivery. Visitors may see a CAPTCHA and a FormSubmit confirmation page. Form data is processed by this third-party service; see https://formsubmit.co/documentation. The standalone email link opens Outlook Web.
- The existing redacted evidence is preserved byte-for-byte. Review all screenshots before public release. Do not upload unredacted originals to a public repository.

## Files

- `index.html`: all ten sections, embedded Bootstrap, CSS and JS; no build needed.
- `images/`: 14 anonymized evidence images and one separate lead performance chart (15 files total). All paths are relative and case-sensitive; both results and case study popups reuse the same evidence files.
- `.nojekyll`: serve the files directly on GitHub Pages.

For a local preview, open `index.html` with the `images` directory beside it, or use a static web server.
