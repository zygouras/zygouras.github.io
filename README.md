# Nikolaos Zygouras — Website migration starter

This is a **GitHub Pages-ready starting point**, prepared from the public Warwick pages
* Home: https://warwick.ac.uk/fac/sci/maths/people/staff/zygouras/
* Research: https://warwick.ac.uk/fac/sci/maths/people/staff/zygouras/research_work/

Files:
* `index.html`: academic homepage
* `research.html`: lecture notes, surveys and publications
* `style.css`: visual layout for both pages
* `profile-photo.jpg` (optional): save your chosen portrait with this name alongside the HTML files. Until then, the website displays the existing portrait hosted on Warwick as a fallback.

The public-facing text, major sections, and publication titles have been carried across.
This is a **redesigned site, not a byte-for-byte copy of the Warwick layout**. Check the content and links carefully before publishing.

## Publish using GitHub website (no programming required)
1. Sign into https://github.com/ and create a **public** repository named
   `<YOUR-GITHUB-USERNAME>.github.io` (substitute your actual username, using lowercase).
2. Unzip this folder on your computer.
3. Open the new repository in your browser and use **Add file → Upload files**.
4. Upload `index.html`, `research.html`, and `style.css` to the top level of the repository, together with your portrait named `profile-photo.jpg` (if available); commit.
5. Open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**.
6. Choose branch `main`, folder `/(root)`, click **Save**.
7. Visit `https://<YOUR-GITHUB-USERNAME>.github.io/` after deployment.

Alternatively, use GitHub Desktop to clone the repository, copy the 3 files into
its local folder, then **Commit to main → Push origin**. Pages configuration is the same.

## IMPORTANT before the Warwick page changes or disappears
Several lecture notes are still linked **directly to Warwick**, including:
* https://warwick.ac.uk/fac/sci/maths/people/staff/zygouras/symmetric.pdf
* https://warwick.ac.uk/fac/sci/maths/people/staff/zygouras/gradprob-notes.pdf
* https://warwick.ac.uk/fac/sci/maths/people/staff/zygouras/research_work/discrete_stochastic_analysis.pdf
* https://warwick.ac.uk/fac/sci/maths/people/staff/zygouras/research_work/bonn.pdf
* https://warwick.ac.uk/fac/sci/maths/people/staff/zygouras/research_work/my_thesis.pdf
* https://warwick.ac.uk/fac/sci/maths/people/staff/zygouras/tcc-ip/

To make these independent, download your own PDFs from Warwick, create a folder
named `files` next to `index.html`, put the PDFs in that folder, and replace the
Warwick PDF addresses in HTML with local paths, e.g. `files/symmetric.pdf`.
Some conference links and archived notes will likewise need reviewing, and some
Warwick course websites may require sign-in and cannot be migrated automatically.
ArXiv links should remain external (and do not need mirroring).

The updated homepage displays a portrait on the right of the introduction. The image that was pasted into chat was not available as a downloadable file when this package was produced, so no photo file is bundled here. The page falls back to the publicly available Warwick headshot until you save the exact photo you want as `profile-photo.jpg` in the same folder as `index.html`. On GitHub, use **Add file → Upload files** and upload that photo as well. That way your preferred photo is independently hosted with your site, and you do not have to edit HTML. If your photo is different from the Warwick headshot, it will be displayed instead immediately when uploaded.
The website does not copy Warwick's logo, navigation, or branding.

## Editing
You can edit text inside `index.html` or `research.html` with any text editor
(e.g. TextEdit in plain-text mode or VS Code). You can also edit files directly
on GitHub using the pencil icon, commit the changes, and Pages will republish.

## Caveat
Older papers without an arXiv link in the source are included as text without a URL.
A few conference links are included as plain text where the original target was
not independently verified. Review the editorial and publication details prior
to publishing; they are snapshots of the current Warwick page.
