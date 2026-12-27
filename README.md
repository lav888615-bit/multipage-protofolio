# Lavanya P — Multi-Page Resume & Bio-data Portfolio

A responsive, multi-page personal resume and bio-data portfolio website created for **Lavanya P**, Computer Science and Engineering student at **PES Institute of Technology and Management**.

Built using clean, easy-to-understand web fundamentals with no frameworks or backend dependencies, making it ideal for a college practical assignment and free hosting on **GitHub Pages**.

---

## Technologies Used

- **HTML5** — Semantic multi-page structure
- **CSS3** — Custom responsive design theme (White, Dark Navy Blue, Royal Blue, Very Light Blue)
- **JavaScript & jQuery (3.7.1)** — Project filtering, certificate modal previews, and contact form validation
- **Bootstrap 5.3.3** — Responsive grid, navbar, cards, and modals
- **Bootstrap Icons (1.11.3)** — Crisp vector UI icons
- **Google Fonts** — *Plus Jakarta Sans* & *Inter*

---

## Website Features

1. **Home Page (`index.html`)** — Profile photograph, introduction, academic snapshot cards, professional summary, core skill pills, direct buttons for Projects / Resume PDF download / Contact, and social links.
2. **About Me / Bio-data (`about.html`)** — Personal information table, career objective, educational qualifications table, interactive visual education timeline, academic achievements, hobbies & interests, and an editable section for languages known.
3. **Technical Skills (`skills.html`)** — Organized categories: Programming Languages, Frontend Development, Backend Development (ready to update), Database Technologies, Development Tools, and Soft Skills. Displayed cleanly without invented percentage bars.
4. **Certificates (`certificates.html`)** — Genuine Infosys Springboard certificates converted from PDF to high-resolution PNG images, with full-size modal lightbox viewing, download option, and online verification reference (`verify.onwingspan.com`).
5. **Projects (`projects.html`)** — Portfolio cards for *Bus Reservation System*, *Travel Planning AI Agent*, and *SmartExit Hostel Leave Application* with category filtering powered by jQuery and custom illustrative SVG covers (clearly labeled and ready to replace with actual screenshots and repo links).
6. **Contact (`contact.html`)** — Direct contact links (Email, Phone, LinkedIn, GitHub, Location) and a contact form with real-time jQuery validation plus a prefilled `mailto:` fallback (transparently explaining that no backend mail server is attached).
7. **Bio-data Sheet (`biodata.html`)** — Dedicated two-column printable bio-data layout with a **Print Bio-data** button.
8. **Downloadable A4 Resume (`resume/Lavanya_P_Resume.pdf`)** — Clean single-page printable PDF resume linked across all pages.

---

## Project Structure

```text
resume-portfolio/   (or this repository root folder)
│
├── index.html
├── about.html
├── skills.html
├── certificates.html
├── projects.html
├── contact.html
├── biodata.html
│
├── css/
│   └── style.css
│
├── js/
│   └── script.js
│
├── images/
│   ├── profile.jpg
│   ├── certificates/
│   │   ├── basics-of-python.png
│   │   ├── basics-of-python.pdf
│   │   ├── python-fundamentals-part-1.png
│   │   ├── python-fundamentals-part-1.pdf
│   │   ├── python-fundamentals-part-2.png
│   │   └── python-fundamentals-part-2.pdf
│   └── projects/
│       ├── bus-reservation.svg
│       ├── travel-ai-agent.svg
│       └── smartexit-hostel.svg
│
├── resume/
│   └── Lavanya_P_Resume.pdf
│
└── README.md
```

---

## How to Run Locally (VS Code + Live Server)

1. Open **Visual Studio Code**.
2. Go to **File → Open Folder…** and select this project folder.
3. Open the **Extensions** panel (`Ctrl + Shift + X`), search for **Live Server** (by Ritwick Dey), and click **Install**.
4. Right-click `index.html` in the Explorer panel and click **Open with Live Server**.
5. Your browser will open the site (typically at `http://127.0.0.1:5500/index.html`).
6. Test all six pages using the top navigation bar, open a certificate preview, test project filters, submit the contact form, and click **Download Resume**.

### Common Fixes
- **Images not showing:** Ensure file names match exact letter casing (important on GitHub Pages, which is case-sensitive). Always open the project via Live Server rather than double-clicking files inside nested zips.
- **Bootstrap icons/fonts missing:** Make sure you have an active internet connection because Bootstrap 5, Bootstrap Icons, jQuery, and Google Fonts load from CDN.
- **Resume download opens in tab:** Some browsers preview PDFs in-tab by default; right-click **Download Resume → Save link as…** or use the browser's download icon.

---

## How to Update Future Content

- **Add a new certificate:** Place the image inside `images/certificates/`, copy a certificate card inside `certificates.html`, and update its `src`, `data-cert-*` attributes, title, organization, and completion date.
- **Update projects:** Replace the illustrative SVG files inside `images/projects/` with real screenshots, update the descriptions/technologies in `projects.html`, and replace the GitHub profile links with exact repository URLs.
- **Add languages or backend skills:** Edit the marked comments in `about.html` and `skills.html`.
- **Enable real email delivery on the Contact form:** Connect `contact.html` to a free static form service such as [Formspree](https://formspree.io/).

---

## How to Host for Free on GitHub Pages

1. **Create a GitHub account** at [https://github.com](https://github.com) (or sign in to your existing account).
2. Click the **+** icon (top right) → **New repository**.
3. Set **Repository name** to `resume-portfolio`, choose **Public**, and click **Create repository**.
4. On the repository page, click **uploading an existing file**.
5. Drag and drop **all files and folders** from this project folder (`index.html`, `about.html`, `skills.html`, `certificates.html`, `projects.html`, `contact.html`, `css/`, `js/`, `images/`, `resume/`, `README.md`).
6. Write a commit message (e.g., `Initial portfolio upload`) and click **Commit changes**.
7. Open repository **Settings** → click **Pages** in the left sidebar.
8. Under **Build and deployment → Source**, select **Deploy from a branch**.
9. Under **Branch**, choose **`main`** and **`/ (root)`**, then click **Save**.
10. Wait 1–2 minutes and refresh the **Pages** settings page to see your live website URL:

```text
https://YOUR-USERNAME.github.io/resume-portfolio/
```

*(For example, using GitHub username `lav888615-bit`, once deployed and verified, the expected URL format will be `https://lav888615-bit.github.io/resume-portfolio/`.)*
