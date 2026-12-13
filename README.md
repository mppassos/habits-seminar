# How Habits Actually Work — Seminar 2

An English, practical-guide presentation by **Matheus Oliveira · Intermediate 2 · T 09**. The slides are a self-contained HTML deck with keyboard navigation, visible cue words, speaker notes, optional video, and print-to-PDF styling.

## Files

- `index.html` — presentation deck (14 slides).
- `roteiro.html` — English speaking script, timing plans, emergency phrases, pronunciation helper.
- `assets/img/` — locally stored slide artwork.

## Run locally

You can open `index.html` directly in a modern browser, but a local web server is more reliable for the optional embedded video and browser features. From this folder, run:

```bash
python3 -m http.server 4173 --bind 0.0.0.0
```

Then open <http://localhost:4173>. Use a recent Chrome, Edge, or Firefox for presenting and printing.

## Keyboard controls

- `→` / `←` — next / previous slide (also `Space` / `PageDown`, `PageUp`).
- `N` — toggle speaker notes.
- `C` — show/hide cue words.
- `P` — open the print dialog for PDF export.
- `F` — fullscreen.
- `H` or `?` — shortcut help; `Esc` closes it.
- `Home` / `End` — first / last slide.

The on-screen arrow buttons are available as a fallback. For a classroom run-through, connect the projector first, press `F`, and test arrow navigation, audio, and video before the audience arrives.

## Export slides to PDF

1. Open `index.html` in a desktop browser.
2. Press `P` (or click **PDF**).
3. In the print dialog choose **Save as PDF**, **Landscape**, **Margins: None**, and enable **Background graphics**.
4. If available, turn off browser headers and footers; save the PDF.

The slide PDF is designed as widescreen 16:9 pages. The optional video is represented by its title and link on the PDF slide. You can also print `roteiro.html` separately to create a PDF script.

## Deploy on GitHub Pages

1. Create a GitHub repository and upload the **contents of this folder** (`index.html`, `roteiro.html`, `README.md`, and `assets/`). The presentation must be at the repository root for the simplest setup.
2. Open the repository's **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch `main` and folder `/ (root)`, then click **Save**.
5. Wait for the Pages deployment check to complete. GitHub will show the published URL in the Pages settings, typically `https://YOUR-USERNAME.github.io/REPOSITORY/`.
6. Open the published URL and check both the slides and the `roteiro.html` link. Since assets use relative paths, they should work from the Pages site.

A custom domain and a build workflow are not required. Avoid renaming or moving the `assets` directory unless you update the image paths in `index.html`.

## Video and offline notes

The optional clip is TED-Ed's **“Why is it so hard to break a bad habit?”** (about 5 minutes); the slide includes a locally bundled thumbnail and an external YouTube link if the embedded player is blocked. The embed is loaded only when its slide is shown. It still needs internet access and may be restricted by the classroom network or browser settings. Rehearse with the actual projector/audio setup. Use only 60–75 seconds; if the player is blocked or slow, skip the video and continue to the takeaway. The rest of the deck and its images are local.

## Timing

Recommended **Plan A** in `roteiro.html`: no video; use the student playbook and, if on time, the three traps slide; go straight to the takeaway. Target is under 10 minutes. **Plan B** includes only a 60–75 second video excerpt and skips the traps slide. Do not run the full three-minute video in the seminar.

## Notes on evidence

The deck gives short, classroom-friendly summaries and includes source names on the slides. Habit formation varies by person and behavior; the 66-day figure is an average from one study, not a universal deadline. The habit-loop and habit-change frameworks are useful models rather than a promise that every habit can be changed instantly.
