# fi.resume — Fazle Imam's Interactive Resume

A polished, single-file interactive resume built with pure HTML, CSS, and JavaScript. Features a live-editing config panel (admin-only), one-click PDF export, ATS keyword support, and a fully responsive layout.

---

## ✨ Features

- **Admin-protected config panel** — only admins with the password can edit profile data; visitors see a clean, read-only resume
- **Live preview** — every change in the config panel reflects instantly on the resume
- **One-page PDF export** — optimised print CSS fits the entire resume on a single A4 page
- **ATS keywords section** — indexed keywords boost resume visibility with applicant tracking systems
- **Skill proficiency bars** — visual progress indicators for key skills
- **Persistent config** — changes are saved to browser `localStorage` and survive page refreshes
- **Import / Export** — back up or restore your config as a `.json` file
- **Accent colour theming** — pick from presets or any custom hex colour
- **Fully responsive** — works on desktop, tablet, and mobile
- **Zero dependencies** — no frameworks, no build tools, no npm; just one `.html` file

---

## 🚀 Getting Started

### Option 1 — Open directly in a browser
Download `index.html` and open it in any modern browser. No server required.

### Option 2 — Host on GitHub Pages
1. Fork or clone this repository
2. Go to **Settings → Pages**
3. Set source to `main` branch, `/ (root)`
4. Your resume will be live at `https://<your-username>.github.io/<repo-name>/`

---

## 🔐 Admin Access

The config panel is protected by a password. By default the password is:

```
admin123
```

**To change it**, open `index.html` and find this line near the top of the `<script>` block:

```js
const ADMIN_PASSWORD = 'admin123'; // ← Change this password
```

Replace `admin123` with your own password and save.

> **Note:** This is a client-side password — it protects casual editing, not server-level access. For a truly private resume, host it behind authentication (e.g. Netlify password protection, Cloudflare Access).

### How it works

| User type | What they see |
|---|---|
| Visitor | Resume only — no config panel, no edit buttons |
| Admin (logged in) | Full config panel + Save button + live editing |

Session persists until the browser tab is closed (uses `sessionStorage`).

---

## 🖨️ PDF Export

Click **⬇ Download PDF** in the top navigation bar. The browser print dialog will open — choose **Save as PDF**.

Tips for the best result:
- Set paper size to **A4**
- Set margins to **None**
- Enable **Background graphics** (for the coloured header)
- The layout is optimised to fit on **one page**

---

## ⚙️ Customising Your Data (Admin)

1. Click **🔑 Admin** in the top bar and enter your password
2. The config panel will appear on the left with four tabs:

| Tab | What you can configure |
|---|---|
| **Basics** | Name, title, contact details, summary, badges, stats, education, open-to list |
| **Experience** | Job entries — title, company, period, location, bullet points |
| **Skills** | Proficiency bars, language/framework/database/tool tags, ATS keywords |
| **Theme** | Accent colour, section visibility toggles |

3. Click **💾 Save** to persist changes to your browser
4. Use **Export config.json** to back up your data; **Import config.json** to restore it on another device

---

## 📁 Project Structure

```
index.html   ← Entire app (HTML + CSS + JS, self-contained)
README.md    ← This file
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Markup | HTML5 |
| Styling | CSS3 (custom properties, grid, flexbox) |
| Logic | Vanilla JavaScript (ES6+) |
| Fonts | Google Fonts — Syne, DM Sans, DM Mono |
| Storage | `localStorage` (config), `sessionStorage` (admin session) |

---

## 📄 License

MIT — free to use, modify, and redistribute.  
Built by **Fazle Imam** · [LinkedIn](https://www.linkedin.com/in/fazle-imam)
