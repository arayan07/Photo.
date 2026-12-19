# Photo Capture

A single-page camera app: opens your camera, lets you snap a photo, and
downloads it as `photo.jpg` to your device's gallery/downloads folder.

## How to put this on GitHub (so it works on your phone)

1. Go to https://github.com and create a new repository (e.g. `photo-capture`).
   Make it **Public** (GitHub Pages needs this on free plans).
2. Upload `index.html` from this folder into the repo:
   - On the repo page, click **Add file → Upload files**.
   - Drag in `index.html`.
   - Click **Commit changes**.
3. Turn on GitHub Pages:
   - Go to the repo's **Settings** tab.
   - In the left sidebar, click **Pages**.
   - Under "Build and deployment" → **Source**, choose **Deploy from a branch**.
   - Under **Branch**, choose `main` (or `master`) and folder `/ (root)`, then **Save**.
4. Wait about 1 minute, then refresh the Pages settings page. You'll see a
   link like:

   ```
   https://<your-username>.github.io/photo-capture/
   ```

5. Open that link **on your phone's browser**. Allow camera access when asked.
   Camera access only works because this link is `https://` — it will not
   work if you just open the HTML file directly from your file system.

## Using it

- Tap the round shutter button to take a photo.
- Tap **Save to gallery** to download it as `photo.jpg` (on most phones this
  goes to your Downloads or Photos app depending on browser settings).
- Tap **Retake** to try again.

## Notes

- This needs HTTPS to access the camera — GitHub Pages provides that
  automatically, which is why these steps matter.
- Nothing is uploaded anywhere; the photo stays on your device the whole time.
