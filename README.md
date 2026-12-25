# ResumeCraft — Modern & ATS-Friendly Resume Builder

A responsive, client-side Resume Builder built with **React + Vite + Tailwind CSS**. Zero backend or database required: all data lives securely in the browser (`localStorage`), enabling seamless, instant deployment on **Vercel**.

![Resume Builder](https://images.unsplash.com/photo-1586281380349-632531db7ed4?auto=format&fit=crop&q=80&w=1200&h=400)

---

## ✨ Features

- **2 Professional Resume Architectures**:
  - **Simple Resume (ATS-Friendly)**: Single-column, clean typography, contact icons, thin accent dividers, clear hierarchy, right-aligned dates, bullet points for achievements.
  - **Resume with Photo**: Sophisticated two-column format with dark navy sidebar, round cropped avatar with border, contact info, visual skill progress bars, languages, and extensive project showcase.
- **Client-Side Photo Cropper**: Automatic 1:1 square crop & base64 conversion (only shown for "Resume with Photo").
- **Real-Time Dynamic Accent Color**: Pick from 6 curated palettes (Indigo, Sapphire, Emerald, Crimson, Violet, Slate) that update live.
- **Font Switcher**: Live typography selector supporting *Inter*, *Poppins*, *Lato*, and *Playfair Display*.
- **Auto-Hiding Empty Sections**: Sections with no content automatically hide to avoid awkward whitespace or blank pages.
- **Export & Print**:
  - **Download as PDF**: High-DPI canvas capture using `html2canvas` + `jsPDF` configured to exact A4 standards (210×297mm).
  - **Print Ready**: `window.print()` with `@media print` CSS that isolates the resume, hides UI chrome, and ensures print-safe colors.
- **Live Dynamic QR Code**:
  - Displays QR code of the live website URL using `window.location.origin`.
  - Automatically points to your live Vercel URL upon deployment.
  - One-click **Download QR** button (saves as PNG).
- **Interactive Multi-Step Wizard**:
  - Personal Details (name, email, phone, location, portfolio, LinkedIn, GitHub)
  - Career Objective / Summary with 1-click role presets
  - Work Experience (multiple entries with dynamic bullet points)
  - Education (multiple entries with GPA / honors)
  - Skills (sliders with progress bars)
  - Projects (with tech stack and live/repo links)
  - Certifications & Languages
- **100% Privacy & Autosave**: Autosaves every change to `localStorage` with a subtle saved badge.
- **Dark & Light Mode**: Seamless theme switching with persistent user preference.
- **Responsive Layout**: Side-by-side Form and Live Preview on desktop; smooth tab toggle on mobile.

---

## 🚀 Quick Start (Local Development)

```bash
# 1. Install dependencies
npm install

# 2. Run local development server
npm run dev

# 3. Build for production
npm run build

# 4. Preview production build locally
npm run preview
```

The app will be available at `http://localhost:5173`.

---

## 🌐 Deploy Permanently on Vercel

### Option A: Using GitHub & Vercel Web Dashboard (Recommended)

1. **Push your code to GitHub**:
   ```bash
   git init
   git add .
   git commit -m "feat: complete modern AI resume builder"
   git branch -M main
   git remote add origin https://github.com/<YOUR_GITHUB_USERNAME>/<YOUR_REPO_NAME>.git
   git push -u origin main
   ```

2. **Deploy on Vercel**:
   - Go to [vercel.com](https://vercel.com) and log in.
   - Click **Add New...** -> **Project**.
   - Select your GitHub repository and click **Import**.
   - Vercel automatically detects the Vite configuration:
     - **Framework Preset**: `Vite`
     - **Build Command**: `npm run build`
     - **Output Directory**: `dist`
   - Click **Deploy**. In ~30 seconds, your site is live at `https://your-project.vercel.app`!

3. **Dynamic QR Code on Live Domain**:
   - The app uses `window.location.origin` for the QR code.
   - When deployed on Vercel, the QR code on the homepage **automatically links to your live Vercel URL**! Anyone scanning it with their smartphone camera will open your live builder immediately.

### Option B: Using Vercel CLI

```bash
# Install Vercel CLI globally
npm i -g vercel

# Run vercel deploy command
vercel
```

---

## 📁 Project Structure

```text
├── vercel.json                 # SPA route rewrite configuration for Vercel
├── index.html                  # HTML entry with Google Fonts (Inter, Poppins, Lato, Playfair)
├── tailwind.config.js          # Tailwind CSS design system config
├── postcss.config.js           # PostCSS configuration
├── package.json                # Project dependencies and scripts
└── src/
    ├── main.jsx                # React root mount
    ├── App.jsx                 # Top-level view router, autosave, & theme management
    ├── index.css               # Global styles, glassmorphism, & @media print rules
    ├── constants/
    │   └── initialData.js      # Sample professional resume, palettes, & empty templates
    ├── utils/
    │   ├── pdfExport.js        # High-res A4 PDF export using html2canvas & jsPDF
    │   └── imageCropper.js     # Square crop & Base64 conversion utility
    └── components/
        ├── Navbar.jsx          # Header with autosave badge, demo data button, & dark mode
        ├── Dashboard.jsx       # Animated hero, selectable cards, live QR code section
        ├── ResumeForm.jsx      # Multi-step wizard form with progress bar & validation
        ├── ResumePreview.jsx   # Live A4 preview, zoom controls, PDF download & print
        ├── DeploymentModal.jsx # In-app step-by-step GitHub & Vercel deployment modal
        ├── Footer.jsx          # Zero-backend privacy notice & footer links
        ├── icons/
        │   └── BrandIcons.jsx  # SVG icons for LinkedIn & GitHub
        └── templates/
            ├── SimpleTemplate.jsx # Single-column ATS-friendly template
            └── PhotoTemplate.jsx  # Two-column executive template with photo sidebar
```

---

## 📄 License

MIT — Feel free to use, modify, and deploy for your personal portfolio or commercial projects!
