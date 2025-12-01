ICJAMS' Interstellar Dimenisons — Local site

What this is
- A self-contained copy of your "ICJAMS' Interstellar Dimenisons" converted into a small local website.
- Includes `index.html` and 40 placeholder `slotNN.html` pages so links work immediately.

How to open
- Quick (no server required): double-click `index.html` to open it in your browser (file:// URL). Links to the slot pages will work.
- Recommended (serves over HTTP): run a local server from the folder. In PowerShell:

```powershell
# open a server on port 8000 (Python 3)
python -m http.server 8000
# then open http://localhost:8000 in your browser
```

What you may want to do next
- Replace the placeholder slot pages (`slot1.html` ... `slot40.html`) with your actual art pages or point links to external pages.
- Replace the starfield background with your high-resolution image: edit `index.html` and change the CSS `background` property in the `<style>` block.

If you want, I can:
- Inline your background image if you provide it (or I can embed a remote image URL),
- Create a gallery template for the slot pages that includes an image viewer, or
- Package everything into a zip for download.
