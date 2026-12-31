THE BOOK CLUB — GITHUB PAGES + PAGES CMS

WHAT THIS VERSION DOES
- Keeps the existing visual design and responsive layout.
- Loads the featured book, reading archive, gatherings and photo gallery from editable JSON files.
- Includes a Pages CMS configuration at .pages.yml.
- Includes a GitHub Actions workflow to publish the website to GitHub Pages.
- Keeps the Members page. Its current password gate is only a casual deterrent, not secure authentication.

EDITING CONTENT WITH PAGES CMS
1. Create a GitHub repository for this website and upload all files and folders.
2. Use main as the default branch.
3. Open https://app.pagescms.org and sign in with GitHub.
4. Install/authorize the Pages CMS GitHub App for the repository.
5. Open the repository in Pages CMS. It reads .pages.yml automatically.
6. Open Overall Home Page — Harrisburg Book Club to edit the shared landing page. Open the chapter-prefixed Reading list, Gatherings, Photo gallery or Page photos collections to edit each chapter, then Save.
7. Each save commits the updated JSON file to GitHub. The deployment workflow publishes the change.

GITHUB PAGES SETUP
1. In the GitHub repository, open Settings > Pages.
2. Under Build and deployment, choose GitHub Actions as the source.
3. The included .github/workflows/pages.yml deploys the repository contents whenever you push to main.
4. After the first successful workflow run, GitHub displays the public website address in Settings > Pages.

IMPORTANT CONTENT EDITING NOTES
- To set the Book of the Week, set featured = true on that book. Set it to false on the previous featured book. Only one should be true.
- To add a book, add an item in Reading list through Pages CMS. Set its year and display month for the archive.
- To add a gathering, add an item in Gatherings. Give it a unique ID, such as event-four.
- To link a book to a gathering, enter that gathering's ID in the book's Related gathering ID field.
- Book covers, gallery photos and fixed page photos go into the uploads folder. Keep image paths relative, for example uploads/cover.jpg.
- To add a gallery photo, open Photo gallery in Pages CMS, add an entry, upload the photo, and optionally enter a caption and accessibility description. Save to publish it.
- To replace the Home or Our Story photo, open Page photos in Pages CMS and edit the matching entry. Keep the Page location value as hero or about; upload a replacement image and save.
- Book of the Week and archive cover photos are managed in Reading list, in each book entry’s Book cover field.
- Do not rename data/books.json or data/gatherings.json; the website reads those exact paths.

LOCAL PREVIEW
Because the page loads JSON using fetch(), do not open index.html directly as a file. Run a local web server from this folder:
  python3 -m http.server 8000
Then open:
  http://localhost:8000

GITHUB REPOSITORY VISIBILITY
GitHub Pages on GitHub Free normally requires a public repository. This means source files and JSON content are public. Do not put private member information, passwords or confidential content in this repository.

MEMBERS PAGE SECURITY
members.html currently uses a client-side password gate. It is not secure access control: visitors can inspect the source or bypass the gate. Do not use it for sensitive or confidential member information. For genuinely private members content, use server-side authentication or a separate membership platform.

FILES
- index.html: public homepage
- members.html: simple members landing page
- styles.css: website styling
- data/books.json: featured book and archive content
- data/gatherings.json: gathering/event content
- data/gallery.json: photo gallery entries
- data/page-photos.json: fixed Home and Our Story photos
- uploads/: book covers and uploaded images
- .pages.yml: Pages CMS editing configuration
- .github/workflows/pages.yml: automatic GitHub Pages deployment


HARRISBURG BOOK CLUB — TWO CHAPTER STRUCTURE

The site now has a shared Harrisburg Book Club landing page and two independent chapter sites:
- /midtown/ — Midtown Chapter
- /uptown/ — Uptown Chapter

Each chapter has its own data directory under data/midtown/ or data/uptown/. Each directory contains its own books.json, gatherings.json, gallery.json, page-photos.json and page copy JSON files. Changes to one chapter’s books, calendar, gallery or page text do not change the other chapter.

The featured selection is a BOOK OF THE MONTH. In Pages CMS, choose the chapter-prefixed collections (Midtown — ... or Uptown — ...). Book cover, gallery and page photos are stored in the shared uploads media library; keep Midtown images in uploads/midtown/ and Uptown images in uploads/uptown/ so they remain organised by chapter.

The existing visual design and navigation are retained within both chapter sites.


OVERALL HARRISBURG BOOK CLUB HOMEPAGE
- The shared landing page at index.html loads its editable copy from data/overall-home.json.
- In Pages CMS, open “Overall Home Page — Harrisburg Book Club” to edit the banner note, welcome text, headline, introduction, Midtown and Uptown card text, and footer.
- The chapter card destinations remain fixed to midtown/index.html and uptown/index.html so editing the labels does not break navigation.

SHARED BOOK LINKS
- Book links are shared by Midtown and Uptown.
- Edit the single Pages CMS collection “Shared — Book links”.
- The shared content is stored in data/page-book-links.json and appears identically in both chapters.

MEMBERS SECTION
- Members navigation and footer links have been removed from both chapters.
- The old members.html page has been removed.

LOGO
- Shared logo asset: assets/harrisburg-book-club-logo.png
- A small, muted version appears in the shared homepage header and in both chapter headers.
- The logo uses the Capitol, Harrisburg skyline, bridge and open book line drawing; botanical decoration has been removed.

CONTACT FORMS (FORMSPREE)
- Midtown and Uptown now have separate contact forms.
- Create two forms in Formspree and configure each form's recipient email in Formspree.
- Copy each Formspree form ID into data/contact-forms.json:
  - midtown: Midtown Formspree ID
  - uptown: Uptown Formspree ID
- The email addresses have been removed from the public contact page JSON and Pages CMS fields.
- The submit buttons remain disabled until the relevant Formspree ID is added.
