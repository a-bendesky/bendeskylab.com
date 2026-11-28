# bendeskylab.com

The Bendesky Lab website. It's a plain [Jekyll](https://jekyllrb.com) site that
GitHub Pages builds and hosts for free. **All content you'll routinely change
lives in four text files in the `_data/` folder.** You never have to touch HTML.

| What you want to change | File to edit |
|---|---|
| News items | `_data/news.yml` |
| Current lab members | `_data/people.yml` (photos in `assets/img/people/`) |
| Alumni | `_data/alumni.yml` |
| Publications | `_data/publications.yml` (PDFs in `assets/pdfs/`) |
| Research text | `research.html` |
| Address / phone | `contact.html` and the footer in `_layouts/default.html` |

Each `.yml` file starts with a short comment explaining its fields and a
template you can copy.

---

## Updating the site (from the browser, no software needed)

1. Go to the repository on github.com.
2. Open the file (e.g. `_data/news.yml`) and click the ✏️ pencil icon.
3. Make your change, then click **Commit changes**.
4. The live site updates automatically in about a minute.

### Add a news item
Paste at the top of `_data/news.yml`:

```yaml
- year: 2026
  date: "December 1"
  text: "Kip's paper is out in [Nature](https://doi.org/...). Congratulations!"
```

### Add a person
1. Upload their photo: open `assets/img/people/` → **Add file → Upload files**.
   Square photos look best; name it like `firstname-lastname.jpg`.
2. In `_data/people.yml`, copy an existing block and edit it:

```yaml
- name: Jane Doe
  role: Postdoc
  photo: jane-doe.jpg
  email: jd1234@columbia.edu
  bluesky: https://bsky.app/profile/janedoe.bsky.social   # optional
  bio: >-
    Jane received her PhD from ... She is studying ...
```

The order in the file is the order on the page.

### Move someone to alumni
Delete their block from `people.yml`, and add two lines at the top of `alumni.yml`:

```yaml
- name: Jane Doe
  then: Postdoc, then Assistant Professor at ...
```

### Add a publication (with PDF)
1. Upload the PDF: open `assets/pdfs/` → **Add file → Upload files**.
   Use a simple name without spaces, e.g. `2026-krupa-genetics.pdf`.
2. Paste at the top of `_data/publications.yml`:

```yaml
- title: "Title of the paper"
  authors: "Krupa SL, ..., Bendesky A"
  journal: "Genetics"
  details: "2026 Feb 26;232(1):iyag049"
  year: 2026
  url: https://doi.org/10.1093/genetics/iyag049
  pdf: 2026-krupa-genetics.pdf
  supplement: 2026-krupa-genetics-SI.pdf     # optional
  coverage:                                  # optional
    - text: "Author. Headline. Outlet. Date."
      url: https://...
```

To add a PDF to an existing paper, just add a `pdf: filename.pdf` line to its
entry. "Bendesky A" is bolded automatically.

> **Note on PDFs:** files in `assets/pdfs/` are publicly downloadable. Most
> journals allow authors to post their accepted manuscript or a personal-use
> copy; check each journal's policy before posting the final publisher PDF.

### YAML gotchas
- Indentation matters — use spaces, never tabs, and line up with the block above.
- Keep text inside `"double quotes"`. If the text itself contains a `"`, wrap it
  in `'single quotes'` instead.
- If a change breaks the site, GitHub shows a red ✗ next to the commit (under the
  **Actions** tab) and the old version stays live. Fix the file and commit again.

---

## One-time setup: putting it on GitHub and pointing bendeskylab.com at it

1. **Create the repository.** On github.com click **New repository**, name it
   e.g. `bendeskylab.com`, make it **Public**, and don't add a README.
2. **Upload the code.** From this folder in Terminal:
   ```bash
   git remote add origin https://github.com/YOUR-USERNAME/bendeskylab.com.git
   git push -u origin main
   ```
   (Or use GitHub Desktop: *File → Add Local Repository*, then *Publish*.)
3. **Turn on Pages.** Repository → **Settings → Pages** → *Source: Deploy from a
   branch* → Branch `main`, folder `/ (root)` → Save. The `CNAME` file already
   tells GitHub the custom domain is `bendeskylab.com`.
4. **Move the domain.** bendeskylab.com's DNS is on Google Domains nameservers
   (now managed by Squarespace Domains — log in at domains.squarespace.com).
   In its DNS settings, remove the existing A/CNAME records that point to Carrd
   and add:

   | Type | Host | Value |
   |---|---|---|
   | A | @ | 185.199.108.153 |
   | A | @ | 185.199.109.153 |
   | A | @ | 185.199.110.153 |
   | A | @ | 185.199.111.153 |
   | CNAME | www | YOUR-USERNAME.github.io |

5. Back in **Settings → Pages**, wait for the DNS check to pass (minutes to a few
   hours), then tick **Enforce HTTPS**.
6. Once the new site is live at bendeskylab.com, cancel the Carrd site.

**Email:** `andres@bendeskylab.com` is routed through **Mailgun** (MX records
`mxa.mailgun.org` / `mxb.mailgun.org`). **Do not delete the MX or TXT records**
when you change DNS — only replace the A/CNAME records above, or email will stop.

---

## Previewing on your own computer (optional)

Not needed — editing on github.com is enough. If you want a local preview:

```bash
bundle install
bundle exec jekyll serve
```

then open http://localhost:4000.
