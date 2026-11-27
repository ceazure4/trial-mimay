# Mimay's Travels & Tales

A responsive, editable travel-journal homepage inspired by the broad structure of TheWorldTravelGuy.com (image-led hero, compact navigation, travel-guide sections, recent posts, destinations, and newsletter area). It uses original copy and Mimay's branding rather than copying the reference site's wording or identity.

## Edit and customize

1. Open `index.html` in a browser.
2. Select **Edit site** at the lower-right corner.
3. Click outlined text to edit it. Use **Upload image** to choose a photo from your computer, or **Change photo** to paste an image URL. Uploads are resized/compressed in the browser before saving.
4. Use the controls in the editor bar to change body font, heading font, overall text size, and accent color.
5. Select **YouTube video** and paste a YouTube link and title. The video must already be uploaded to YouTube; the site embeds it using YouTube's privacy-enhanced player.
6. Changes autosave in that browser. Use **Export edits** for a JSON backup.
7. Choose **Download updated site** to produce `mimays-travels-and-tales.html` with your current text, photos, videos, and design settings embedded. Rename it to `index.html` before publishing, or upload it as the homepage file.

The browser editor is server-free. Autosaved edits are local to your browser; to publish edits for everyone, download the updated site and replace the hosted `index.html` with it. Uploaded images are embedded in the downloaded HTML so you don't need to upload them separately. Very large sets of embedded images make the exported file larger.

## Free public hosting with a free address

GitHub Pages provides free static hosting and an address like `https://yourname.github.io/` (a custom domain name is usually paid).

1. Create a free GitHub account and a new **public** repository.
2. Upload `index.html` to the repository root. You can also upload this README.
3. Open **Settings → Pages** in the repository.
4. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/ (root)`, then save.
5. GitHub will show the public URL once the deployment finishes.

You can also use Netlify's free static-site hosting by uploading the folder through its dashboard. The site has no build step or paid dependencies.

## Notes

- The default photos are externally hosted Unsplash images, so an internet connection is needed until you replace them.
- The newsletter form is a visual demo and does not collect addresses. Connect a mailing-list service if you want subscriptions.
- Contact is a placeholder email link; change it to your real address in edit mode.
- Browser-local saves do not sync across devices. Use **Download updated site** to publish your latest changes.

