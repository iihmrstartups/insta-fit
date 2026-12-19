# Insta Fit

**Post any photo to Instagram without it getting cropped.**

🔗 **Live tool:** https://iihmrstartups.github.io/insta-fit/

When a photo doesn't match Instagram's shape, Instagram crops it, and you lose parts of the image. Insta Fit fixes that. It places your whole photo, centred, on a correctly sized Instagram canvas, so there's nothing left for Instagram to cut off.

## How it works

1. Open the link on your phone or computer.
2. Add one or more photos (drag and drop, choose files, or paste).
3. **Download** them, or tap **Share** to send them straight to Instagram, WhatsApp or any other app.

## What you can choose

| Option | Choices |
| --- | --- |
| Canvas size | **3:4** (1080×1440, Instagram's new tall format), **4:5** (1080×1350), **1:1** (1080×1080), **Story** (1080×1920) |
| Background | White, black, a blurred version of your photo, or any colour |
| Margin | Optional space around the image, 0–20% |
| Download format | JPG (high quality) or PNG (lossless) |

- **Several photos at once:** every image comes out the same size, which is handy for carousels. Download them all as one ZIP.
- **Grid or Stack view:** switch how multiple previews are laid out.
- **iPhone photos are rotated correctly**, using the orientation saved in the photo.

> **Note:** Instagram's own app accepts 3:4 uploads. Some scheduling tools that post through Meta's API (such as Buffer) only accept up to 4:5, so pick **4:5** if you schedule posts.

## Private by design

Everything happens in your browser. Your photos are **never uploaded or stored anywhere**, and they're gone when you close the tab. There's no server, no database and no tracking. It's free, with no sign-up.

## How it's built

- A single `index.html` file: HTML, CSS and plain JavaScript, with no frameworks and no external libraries.
- Images are fitted on an HTML canvas, with step-down resizing for sharp results.
- "Download all" builds the ZIP inside the page, so nothing is fetched from anywhere else.
- Hosted free on GitHub Pages.

### Run it yourself

Download `index.html` and open it in any modern browser. That's it. To host your own copy, fork this repository and turn on **Settings → Pages → Deploy from a branch → main / (root)**.

### Known limitation

HEIC photos (the iPhone default) only open in Safari. In other browsers, export the photo as JPG first.

## Suggest changes

Have an idea, found a bug, or want something to work differently? Suggestions are welcome.

### Option 1: Open an issue (no coding needed)

1. Sign in to GitHub. A free account is enough.
2. Go to the **[Issues](https://github.com/iihmrstartups/insta-fit/issues)** tab of this repository.
3. Click **New issue**.
4. Give it a short title, for example *"Add a 16:9 canvas option"* or *"Share button doesn't work on my phone"*.
5. Describe what you'd like or what went wrong. For bugs, mention your phone or computer and browser, and attach a screenshot if you can.
6. Click **Submit new issue**.

### Option 2: Make the change yourself (pull request)

1. Click **Fork** at the top of this page to make your own copy.
2. In your copy, open `index.html`, click the ✏️ pencil icon, and make your edit.
3. Click **Commit changes**.
4. Go back to this repository and click **Pull requests → New pull request → compare across forks**, then choose your fork.
5. Explain what you changed and why, then click **Create pull request**.

Each suggestion is reviewed before anything changes on the live tool.

---

Made by Shivam Verma
