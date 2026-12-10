# Camp Walden Email Signature Site

- `index.html`: the signature builder. Send staff this page's link.
- `photo.html`: photo maker (for Shane). Turns a staff photo into the yellow-ringed circle.
- `images/`: shared icons and the video button.
- `images/staff/`: one photo per person, named `firstname-lastname.png`.

## Adding a new staff member
1. Open `photo.html` on the live site, type their full name, choose their photo, drag and zoom to center the face, then click **Download Photo**.
2. On GitHub, open the `images/staff` folder, click **Add file → Upload files**, drop in the photo and click **Commit changes**.
3. Within a minute or two, their photo appears in the builder when they type their name exactly the same way.

## Changing something for everyone
Replace a file in `images/` with a new file that has the same name (for example, a new `video-button.png`). Every signature updates automatically, because the signatures link to these files.
Changing a link or the layout? Edit `index.html`. Staff then need to copy and paste their signature again.
