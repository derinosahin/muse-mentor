# Muse Mentor

Static university coursework prototype for Daten- und Informatikrecht. All eight final pages use the supplied wording, with presentation markers removed and minimal functional UI text added. No framework, backend, package installation, or API key is required.

## Media included

All ten selected artworks, the original 152-frame GIF, the original logo and nine motion frames, the uploaded pencil recording and both user-selected fonts are bundled locally. No remote image or font requests are required. The source and license of each asset are documented in `copyright.html`. The pencil recording is by youandbiscuitme (CC BY 3.0); Zen Dots and Montserrat are provided under SIL OFL 1.1 with the original notices included. Feather's MIT notice remains included. The GIF still preview is extracted from the first frame and credited under CC BY-SA 4.0. The original artwork files are unchanged. Numbered HTML evaluation overlays are documented on the copyright page; CC BY-SA annotated presentations are offered under CC BY-SA 4.0.

Review separate design, personality and other third-party rights before public distribution, especially the furniture and art-class photographs. The image license alone does not clear these rights.

## Preview

Open `index.html` in your browser (Safari or Chrome). For a more reliable preview of cookie preferences across pages, use a local server if Python 3 is available:

```sh
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Publish on GitHub Pages

1. Create a repository, e.g. `muse-mentor`. Make it public if required by the course or your GitHub plan.
2. Upload the **contents** of this folder, not the ZIP and not an extra enclosing directory. `index.html` must be at the repository root, and all assets should remain in their corresponding folders. Include `.nojekyll` if possible (optional for this simple site).
3. In repository Settings > Pages, choose Deploy from a branch, select `main` and `/ (root)`, and save.
4. Open the URL GitHub Pages provides. Test every page and the demo controls again before submitting the link.

All navigation and asset paths are relative, so a repository subpath is supported. You can remove this README and the media preparation script from the public repo before publishing if you wish.

## Functionality

- Eight pages, responsive layouts, original logo and user-controlled motion mark.
- Guest artwork file selection and drag and drop, local image preview, mock evaluation and clickwrap.
- Sample evaluation panels for the three paid plans with artwork selectors, bounded image sizes and numbered visual feedback.
- Plan selection, mock account and subscription confirmation with terms acceptance.
- Cookie preference reject/accept/customize controls; consent stored locally for up to about six months. No actual analytics or third-party tracking code.
- Contact form with required fields, associated error messages and local confirmation. It does not send anything.
- Optional quiet pencil background sound within the sample evaluation section, off by default. After explicit opt-in the full recording loops at 10% volume while the section is visible; it pauses when leaving the section or switching tabs. The original recording remains available on the credits page. No autoplay before opt-in. Model GIF only plays on request using the included original file.

## Verification and limitations

Static source checks: eight HTML pages, exactly one h1 per page, no duplicate IDs, all image elements have alt attributes, and JavaScript syntax checked. Direct file navigation is blocked in the environment. An offline Chromium render using the same HTML, CSS, JS and embedded local assets confirmed that Zen Dots and Montserrat load, the sample plan and artwork selectors work, and the layout fits a 390px mobile viewport without horizontal overflow. The revised sound behavior was also tested in an isolated offline Chromium harness using the original recording: opt-in, 10% volume, pause outside the evaluation section, resume on return and mute all worked. The actual hosted site, cross-page storage/navigation, audible playback on the actual hosted website, WAVE, axe, screen-reader and final 200% zoom tests remain to be verified. The accessibility statement retains the supplied text but has a separate status note to avoid representing unperformed tests as complete. Remove/update that status note only after you perform and document the tests. The privacy policy similarly retains the intended service's text with a separate prototype notice. A public GitHub Pages site has host-level logs and cannot be assumed to provide EEA-only processing. No real company, payment, account, AI or contact backend is implemented. The `.example` email address is intentionally non-operational.

Before submission, check the deployed site with WAVE and axe, manually test Tab/Shift+Tab/Enter/Space, focus visibility, 200% zoom, mobile reflow and a screen reader. Test clickwrap, form validation, local file preview, cookie rejection/customization, animation controls and every link. Confirm whether the site actually meets the desired conformance status and revise the statement only as necessary. This project has not been published to GitHub yet.
