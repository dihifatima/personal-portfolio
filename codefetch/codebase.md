<source_code>
eslint.config.js
```
import js from '@eslint/js'
import globals from 'globals'
import reactHooks from 'eslint-plugin-react-hooks'
import reactRefresh from 'eslint-plugin-react-refresh'
import { defineConfig, globalIgnores } from 'eslint/config'

export default defineConfig([
  globalIgnores(['dist']),
  {
    files: ['**/*.{js,jsx}'],
    extends: [
      js.configs.recommended,
      reactHooks.configs.flat.recommended,
      reactRefresh.configs.vite,
    ],
    languageOptions: {
      ecmaVersion: 2020,
      globals: globals.browser,
      parserOptions: {
        ecmaVersion: 'latest',
        ecmaFeatures: { jsx: true },
        sourceType: 'module',
      },
    },
    rules: {
      'no-unused-vars': ['error', { varsIgnorePattern: '^[A-Z_]' }],
    },
  },
])
```

index.html
```
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <link rel="icon" type="image/png" href="/favicon4.png" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <title>portfolio-dihifatima</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.jsx"></script>
  </body>
</html>
```

package.json
```
{
  "name": "portfolio",
  "private": true,
  "version": "0.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "lint": "eslint .",
    "preview": "vite preview"
  },
  "dependencies": {
    "framer-motion": "^14.14.0",
    "react": "^19.2.0",
    "react-dom": "^19.2.0",
    "react-icons": "^5.6.0",
    "react-router-dom": "^7.18.5"
  },
  "devDependencies": {
    "@eslint/js": "^9.39.1",
    "@tailwindcss/postcss": "^4.2.1",
    "@types/react": "^19.2.7",
    "@types/react-dom": "^19.2.3",
    "@vitejs/plugin-react": "^5.1.1",
    "autoprefixer": "^10.4.27",
    "eslint": "^9.39.1",
    "eslint-plugin-react-hooks": "^7.0.1",
    "eslint-plugin-react-refresh": "^0.4.24",
    "globals": "^16.5.0",
    "postcss": "^8.5.8",
    "tailwindcss": "^4.2.1",
    "vite": "^7.3.1"
  }
}
```

postcss.config.cjs
```
module.exports = {
  plugins: {
    '@tailwindcss/postcss': {},
  },
}
```

tailwind.config.js
```
/** @type {import('tailwindcss').Config} */
export default {
  content: [
    "./index.html",
    "./src/**/*.{js,jsx,ts,tsx}",
  ],
  theme: {
    extend: {
      colors: {
        primary: '#87C9EB',  // exemple bleu clair de ta palette
        secondary: '#3993B3',
        accent: '#F37000',
      },
      fontFamily: {
        sans: ['Inter', 'ui-sans-serif', 'system-ui'], // ou ta police préférée
      },
    },
  },
  plugins: [],
}
```

vite.config.js
```
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

// https://vite.dev/config/
export default defineConfig({
  plugins: [react()],
})
```

src/App.css
```
```

src/App.jsx
```
import { BrowserRouter, Routes, Route } from "react-router-dom";
import ScrollToTop from "./components/ScrollToTop";
import HomePage from "./pages/HomePage";
import ProjectDetailPage from "./pages/ProjectDetailPage";

export default function App() {
  return (
    <BrowserRouter>
      <ScrollToTop />
      <Routes>
        <Route path="/" element={<HomePage />} />
        <Route path="/projects/:slug" element={<ProjectDetailPage />} />
      </Routes>
    </BrowserRouter>
  );
}
```

src/index.css
```
@import "tailwindcss";

@theme {
  --color-bg: #FFFFFF;          /* Fond blanc */
  --color-bg2: #060F20;         /* Fond secondaire Fond sphere */
  --color-text: #DDEEFF;        /* Texte  BleuClaire */
  --color-muted: #7BBFDE;       /* Texte secondaire bleu */
  --color-pink-clair: #FFB3CF;     
  --color-Rose-vi: #FF6B9D;
}


body {
  background-color: #FFFFFF;
  color: #FFFFFF;
  font-family: 'Inter', sans-serif;
}
h1 { font-size: 2.5rem; font-weight: 400; line-height: 1.5; }
h2 { font-size: 1.5em; font-weight: 300; line-height: 1.2; }
h3 { font-size: 1.25rem; font-weight: 200; line-height: 1.3; }
h4 { font-size: 1rem; font-weight: 100; line-height: 1.3;}
p { font-size: 1rem; font-weight: 100;line-height: 1.3 }


```

src/main.jsx
```
import { StrictMode } from 'react'
import { createRoot } from 'react-dom/client'
import './index.css'
import App from './App.jsx'

createRoot(document.getElementById('root')).render(
  <StrictMode>
    <App />
  </StrictMode>,
)
```

src/components/About.jsx
```
import { motion } from "framer-motion";
import myPhoto from "../assets/photo4.png";
import SectionTitle from "./SectionTitle";

const INFO = [
  { label: "Nom",    value: "Dihi Fatima" },
  { label: "Email",  value: "dihifatima08@gmail.com", href: "mailto:dihifatima08@gmail.com" },
  { label: "Tél",    value: "+212 6 09 98 46 65",     href: "tel:+212609984665" },
  { label: "Statut", value: "Étudiante Ingénieure · 5ᵉ année EMSI" },
];

const DEVICON = "https://cdn.jsdelivr.net/gh/devicons/devicon/icons";

const TECHS = [
  { name: "Java",            logo: `${DEVICON}/java/java-original.svg` },
  { name: "Spring Boot",     logo: `${DEVICON}/spring/spring-original.svg` },
  { name: "React",           logo: `${DEVICON}/react/react-original.svg` },
  { name: "Next.js",         logo: `${DEVICON}/nextjs/nextjs-original.svg` },
  { name: "Jenkins",         logo: `${DEVICON}/jenkins/jenkins-original.svg` },
  { name: "GitHub Actions",  logo: "https://cdn.simpleicons.org/githubactions/000000" },
  { name: "SonarQube",       logo: `${DEVICON}/sonarqube/sonarqube-original.svg` },
  { name: "MySQL",           logo: `${DEVICON}/mysql/mysql-original.svg` },
  { name: "Docker",          logo: `${DEVICON}/docker/docker-original.svg` },
  { name: "Git",             logo: `${DEVICON}/git/git-original.svg` },
  { name: "Kubernetes",      logo: `${DEVICON}/kubernetes/kubernetes-plain.svg` },
  { name: "Microservices",   logo: `${DEVICON}/apachekafka/apachekafka-original.svg` },
  { name: "Spring Cloud",    logo: `${DEVICON}/spring/spring-original.svg` },
  { name: "Grafana",         logo: `${DEVICON}/grafana/grafana-original.svg` },
  { name: "Spring Security", logo: `${DEVICON}/spring/spring-original.svg` },
  { name: "JWT",             logo: "https://cdn.simpleicons.org/jsonwebtokens/000000" },
];

export default function About() {
  return (
    <>
      <style>{`
        .info-row {
          display: flex; align-items: flex-start; gap: 10px;
          padding: 10px 14px;
          background: #fff;
          border-radius: 10px;
          border: 1px solid #e8edf2;
          transition: box-shadow 0.25s, transform 0.25s, border-color 0.25s;
          margin-bottom: 8px;
        }
        .info-row:hover {
          box-shadow: 0 6px 20px rgba(123,191,222,0.18);
          border-color: #7BBFDE;
          transform: translateX(4px);
        }
        .tech-pill-about {
          display: inline-flex; align-items: center; gap: 7px;
          background: #fff;
          border: 1px solid #e8edf2;
          border-radius: 10px;
          padding: 6px 12px;
          font-size: 0.75rem;
          font-weight: 600;
          color: #060F20;
          cursor: default;
          transition: border-color 0.2s, transform 0.2s, box-shadow 0.2s;
        }
        .tech-pill-about:hover {
          border-color: #7BBFDE;
          transform: translateY(-3px);
          box-shadow: 0 6px 16px rgba(123,191,222,0.15);
        }
        .about-btn-solid {
          display: inline-flex; align-items: center; gap: 8px;
          background: #7BBFDE; color: #060F20;
          font-size: 0.84rem; font-weight: 700;
          padding: 11px 28px; border-radius: 999px;
          text-decoration: none; border: none; cursor: pointer;
          transition: background 0.2s, transform 0.2s, box-shadow 0.2s;
          box-shadow: 0 4px 16px rgba(123,191,222,0.3);
        }
        .about-btn-solid:hover { background: #060F20; color: #7BBFDE; transform: translateY(-2px); }
        .about-btn-outline {
          display: inline-flex; align-items: center; gap: 8px;
          background: transparent; color: #060F20;
          font-size: 0.84rem; font-weight: 600;
          padding: 10px 26px; border-radius: 999px;
          text-decoration: none; border: 1.5px solid #d1d5db; cursor: pointer;
          transition: border-color 0.2s, color 0.2s, transform 0.2s;
        }
        .about-btn-outline:hover { border-color: #FF6B9D; color: #FF6B9D; transform: translateY(-2px); }

        @media (max-width: 900px) {
          .about-grid { grid-template-columns: 1fr !important; }
        }
      `}</style>

      <section id="about" style={{ background: "#f4f6f9", padding: "100px 0 96px" }}>
        <div style={{ maxWidth: "1140px", margin: "0 auto", padding: "0 5%" }}>
          <SectionTitle label="A_PROPOS" />

          <div
            className="about-grid"
            style={{
              display: "grid",
              gridTemplateColumns: "1fr 260px 1fr",
              gap: "48px",
              alignItems: "start",
            }}
          >
            {/* ── LEFT ── */}
            <motion.div
              initial={{ opacity: 0, x: -50 }}
              whileInView={{ opacity: 1, x: 0 }}
              viewport={{ once: true, margin: "-80px" }}
              transition={{ duration: 0.7, ease: [0.22, 1, 0.36, 1] }}
            >
              <h2
                style={{
                  fontSize: "clamp(1.3rem, 2.5vw, 1.65rem)",
                  fontWeight: 800,
                  color: "#060F20",
                  lineHeight: "1.3",
                  marginBottom: "16px",
                  letterSpacing: "-0.02em",
                }}
              >
                Développeuse Full Stack{" "}
                <span style={{ color: "#7BBFDE" }}>Java / Spring Boot  </span>
              </h2>

              <p style={{ fontSize: "0.87rem", color: "#4b6180", lineHeight: "1.9", marginBottom: "24px" }}>
                Étudiante ingénieure en 5ᵉ année en Développement Digital et Systèmes
                d'Information à l'EMSI Marrakech. Passionnée par le développement
                Full Stack, les pratiques DevOps et l'intelligence artificielle.
                Je recherche un stage PFE de 4 à 6 mois pour mettre mes compétences
                au service de projets innovants.
              </p>

              <div style={{ display: "flex", gap: "12px", flexWrap: "wrap" }}>
                <a
                  href="/CV_Dihi_Fatima_PFE_2027.pdf"
                  download="CV_Dihi_Fatima_PFE_2027.pdf"
                  className="about-btn-solid"
                >
                  <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2.2">
                    <path d="M21 15v4a2 2 0 01-2 2H5a2 2 0 01-2-2v-4M7 10l5 5 5-5M12 15V3" />
                  </svg>
                  Télécharger mon CV
                </a>
              </div>
            </motion.div>

            {/* ── CENTER — Photo ── */}
            <motion.div
              initial={{ opacity: 0, y: 40 }}
              whileInView={{ opacity: 1, y: 0 }}
              viewport={{ once: true, margin: "-80px" }}
              transition={{ duration: 0.7, ease: [0.22, 1, 0.36, 1], delay: 0.1 }}
              style={{ display: "flex", flexDirection: "column", alignItems: "center", gap: "16px" }}
            >
              <div
                style={{
                  width: "240px",
                  height: "300px",
                  borderRadius: "16px",
                  overflow: "hidden",
                  boxShadow: "0 20px 50px rgba(123,191,222,0.25)",
                  border: "3px solid #fff",
                }}
              >
                <img
                  src={myPhoto}
                  alt="Fatima Dihi"
                  style={{ width: "100%", height: "100%", objectFit: "cover", objectPosition: "top center" }}
                />
              </div>
            </motion.div>

            {/* ── RIGHT — Technologies ── */}
            <motion.div
              initial={{ opacity: 0, x: 50 }}
              whileInView={{ opacity: 1, x: 0 }}
              viewport={{ once: true, margin: "-80px" }}
              transition={{ duration: 0.7, ease: [0.22, 1, 0.36, 1], delay: 0.2 }}
            >
              <h3 style={{ fontSize: "1rem", fontWeight: 700, color: "#060F20", marginBottom: "6px" }}>
                Technologies maîtrisées
              </h3>
              <div
                style={{
                  width: "32px",
                  height: "3px",
                  background: "linear-gradient(90deg, #7BBFDE, #FF6B9D)",
                  borderRadius: "2px",
                  marginBottom: "20px",
                }}
              />

              <div style={{ display: "flex", flexWrap: "wrap", gap: "8px" }}>
                {TECHS.map((tech, i) => (
                  <motion.span
                    key={tech.name}
                    className="tech-pill-about"
                    initial={{ opacity: 0, y: 10 }}
                    whileInView={{ opacity: 1, y: 0 }}
                    viewport={{ once: true }}
                    transition={{ delay: 0.3 + i * 0.05, duration: 0.4 }}
                  >
                    <img
                      src={tech.logo}
                      alt={tech.name}
                      style={{ width: "17px", height: "17px", objectFit: "contain" }}
                      onError={(e) => { e.currentTarget.style.display = "none"; }}
                    />
                    {tech.name}
                  </motion.span>
                ))}
              </div>
            </motion.div>
          </div>
        </div>
      </section>
    </>
  );
}
```

src/components/Certifications.jsx
```
import { useState } from "react";
import { motion, AnimatePresence } from "framer-motion";
import SectionTitle from "./SectionTitle";
import { CERTIFICATIONS } from "../data/Data";

export default function Certifications() {
  const [current, setCurrent] = useState(0);
  const [direction, setDirection] = useState(1);

  if (!CERTIFICATIONS || CERTIFICATIONS.length === 0) {
    return (
      <section id="certifications" style={{ background: "#f4f6f9", padding: "80px 0" }}>
        <div style={{ maxWidth: "1140px", margin: "0 auto", padding: "0 5%" }}>
          <SectionTitle label="CERTIFICATIONS" />
          <div style={{
            textAlign: "center", padding: "60px 20px",
            background: "#fff", borderRadius: "16px",
            border: "1.5px dashed #DDEEFF",
          }}>
            <p style={{ fontSize: "0.95rem", fontWeight: 600, color: "#060F20", marginBottom: "8px" }}>
              Certifications en cours de préparation
            </p>
            <p style={{ fontSize: "0.82rem", color: "#7BBFDE" }}>
              Cette section sera mise à jour avec mes certifications dès leur obtention.
            </p>
          </div>
        </div>
      </section>
    );
  }

  const total = CERTIFICATIONS.length;

  const go = (dir) => {
    setDirection(dir);
    setCurrent((prev) => (prev + dir + total) % total);
  };

  const cert = CERTIFICATIONS[current];

  /* initiales pour l'avatar fallback */
  const initials = cert.issuer
    ? cert.issuer.trim().slice(0, 2).toUpperCase()
    : "CE";

  return (
    <>
      <style>{`
        .cert-arrow {
          width: 44px; height: 44px;
          border-radius: 50%;
          border: 1.5px solid #e8edf5;
          background: #fff;
          display: flex; align-items: center; justify-content: center;
          cursor: pointer;
          color: #060F20;
          transition: border-color 0.2s, background 0.2s, color 0.2s, box-shadow 0.2s;
          flex-shrink: 0;
        }
        .cert-arrow:hover {
          border-color: #7BBFDE;
          background: #7BBFDE;
          color: #fff;
          box-shadow: 0 4px 16px rgba(123,191,222,0.3);
        }
        .cert-dot {
          width: 8px; height: 8px;
          border-radius: 50%;
          border: 1.5px solid #7BBFDE;
          background: transparent;
          cursor: pointer;
          transition: background 0.2s, transform 0.2s;
          padding: 0;
        }
        .cert-dot.active {
          background: #7BBFDE;
          transform: scale(1.25);
        }
        .cert-skill-tag {
          font-size: 0.63rem;
          font-weight: 700;
          padding: 3px 9px;
          border-radius: 6px;
          background: #f0f7ff;
          color: #060F20;
          border: 1px solid #DDEEFF;
          text-transform: uppercase;
          letter-spacing: 0.05em;
        }
      `}</style>

      <section id="certifications" style={{ background: "#f4f6f9", padding: "100px 0 96px" }}>
        <div style={{ maxWidth: "860px", margin: "0 auto", padding: "0 5%" }}>
          <SectionTitle label="CERTIFICATIONS" />

          {/* ── Carousel wrapper ── */}
          <div style={{ display: "flex", alignItems: "center", gap: "16px" }}>

            {/* Arrow left */}
            <button className="cert-arrow" onClick={() => go(-1)} aria-label="Précédent">
              <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2.2">
                <polyline points="15 18 9 12 15 6" />
              </svg>
            </button>

            {/* Card */}
            <div style={{ flex: 1, overflow: "hidden", position: "relative", minHeight: "320px" }}>
              <AnimatePresence mode="wait" custom={direction}>
                <motion.div
                  key={current}
                  custom={direction}
                  initial={{ opacity: 0, x: direction * 60 }}
                  animate={{ opacity: 1, x: 0 }}
                  exit={{ opacity: 0, x: direction * -60 }}
                  transition={{ duration: 0.4, ease: [0.22, 1, 0.36, 1] }}
                  style={{
                    background: "#fff",
                    borderRadius: "20px",
                    padding: "32px 32px 28px",
                    border: "1.5px solid #e8edf5",
                    boxShadow: "0 8px 32px rgba(6,15,32,0.07)",
                    display: "flex",
                    flexDirection: "column",
                    gap: "20px",
                  }}
                >
                  {/* ── Header : logo + titre + issuer ── */}
                  <div style={{ display: "flex", alignItems: "flex-start", gap: "16px" }}>

                    {/* Avatar / Logo */}
                    {cert.logo ? (
                      <img
                        src={cert.logo}
                        alt={cert.issuer}
                        style={{
                          width: "52px", height: "52px",
                          objectFit: "contain",
                          borderRadius: "12px",
                          border: "1.5px solid #e8edf5",
                          flexShrink: 0,
                          background: "#fff",
                        }}
                        onError={(e) => { e.currentTarget.style.display = "none"; }}
                      />
                    ) : (
                      <div style={{
                        width: "52px", height: "52px",
                        borderRadius: "50%",
                        background: "linear-gradient(135deg, #7BBFDE, #060F20)",
                        display: "flex", alignItems: "center", justifyContent: "center",
                        flexShrink: 0,
                        fontSize: "1rem", fontWeight: 800, color: "#fff",
                      }}>
                        {initials}
                      </div>
                    )}

                    {/* Title + issuer */}
                    <div style={{ flex: 1 }}>
                      <h3 style={{
                        fontSize: "1rem", fontWeight: 800,
                        color: "#060F20", lineHeight: 1.3,
                        marginBottom: "6px",
                      }}>
                        {cert.title}
                      </h3>

                      {/* Issuer */}
                      <div style={{ display: "flex", alignItems: "center", gap: "6px", marginBottom: "4px" }}>
                        <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="#7BBFDE" strokeWidth="2">
                          <circle cx="12" cy="8" r="6"/><path d="M15.477 12.89L17 22l-5-3-5 3 1.523-9.11"/>
                        </svg>
                        <span style={{ fontSize: "0.78rem", color: "#7BBFDE", fontWeight: 600 }}>
                          {cert.issuer?.trim()}
                        </span>
                      </div>

                      {/* Date badge */}
                      <div style={{ display: "flex", alignItems: "center", gap: "6px" }}>
                        <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="#FF6B9D" strokeWidth="2">
                          <rect x="3" y="4" width="18" height="18" rx="2"/><line x1="16" y1="2" x2="16" y2="6"/>
                          <line x1="8" y1="2" x2="8" y2="6"/><line x1="3" y1="10" x2="21" y2="10"/>
                        </svg>
                        <span style={{ fontSize: "0.73rem", color: "#FF6B9D", fontWeight: 700 }}>
                          {cert.date?.trim()}
                        </span>
                      </div>
                    </div>

                    {/* Counter */}
                    <span style={{
                      fontSize: "0.7rem", fontWeight: 700,
                      color: "#7BBFDE",
                      background: "rgba(123,191,222,0.1)",
                      border: "1px solid rgba(123,191,222,0.2)",
                      borderRadius: "8px",
                      padding: "4px 10px",
                      flexShrink: 0,
                    }}>
                      {current + 1} / {total}
                    </span>
                  </div>

                  {/* ── Description with quote marks ── */}
                  {cert.description && (
                    <div style={{ position: "relative", padding: "0 10px" }}>
                      {/* Quote open */}
                      <span style={{
                        position: "absolute", top: "-8px", left: "-4px",
                        fontSize: "2.5rem", lineHeight: 1,
                        color: "rgba(123,191,222,0.25)", fontFamily: "Georgia, serif",
                        userSelect: "none",
                      }}>"</span>

                      <p style={{
                        fontSize: "0.83rem", color: "#4b6180",
                        lineHeight: 1.8, margin: "0 16px",
                      }}>
                        {cert.description}
                      </p>

                      {/* Quote close */}
                      <span style={{
                        position: "absolute", bottom: "-20px", right: "0",
                        fontSize: "2.5rem", lineHeight: 1,
                        color: "rgba(123,191,222,0.25)", fontFamily: "Georgia, serif",
                        userSelect: "none",
                      }}>"</span>
                    </div>
                  )}

                  {/* ── Skills ── */}
                  {cert.skills && cert.skills.length > 0 && (
                    <div style={{ display: "flex", flexWrap: "wrap", gap: "6px", paddingTop: "8px" }}>
                      {cert.skills.map((s) => (
                        <span key={s} className="cert-skill-tag">{s}</span>
                      ))}
                    </div>
                  )}

                  {/* ── Footer : credential link ── */}
                  {cert.credentialUrl && (
                    <div style={{ marginTop: "auto", paddingTop: "4px" }}>
                      <a
                        href={cert.credentialUrl}
                        target="_blank"
                        rel="noopener noreferrer"
                        style={{
                          display: "inline-flex", alignItems: "center", gap: "6px",
                          fontSize: "0.78rem", fontWeight: 700, color: "#7BBFDE",
                          textDecoration: "none",
                          transition: "color 0.2s",
                        }}
                        onMouseEnter={(e) => e.currentTarget.style.color = "#FF6B9D"}
                        onMouseLeave={(e) => e.currentTarget.style.color = "#7BBFDE"}
                      >
                        <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2.2">
                          <path d="M18 13v6a2 2 0 01-2 2H5a2 2 0 01-2-2V8a2 2 0 012-2h6"/>
                          <polyline points="15 3 21 3 21 9"/><line x1="10" y1="14" x2="21" y2="3"/>
                        </svg>
                        Voir le certificat
                      </a>
                    </div>
                  )}
                </motion.div>
              </AnimatePresence>
            </div>

            {/* Arrow right */}
            <button className="cert-arrow" onClick={() => go(1)} aria-label="Suivant">
              <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2.2">
                <polyline points="9 18 15 12 9 6" />
              </svg>
            </button>
          </div>

          {/* ── Dot indicators ── */}
          <div style={{ display: "flex", justifyContent: "center", gap: "8px", marginTop: "28px" }}>
            {CERTIFICATIONS.map((_, i) => (
              <button
                key={i}
                className={`cert-dot${i === current ? " active" : ""}`}
                onClick={() => { setDirection(i > current ? 1 : -1); setCurrent(i); }}
                aria-label={`Certification ${i + 1}`}
              />
            ))}
          </div>

        </div>
      </section>
    </>
  );
}
```

src/components/Contact.jsx
```
import { useState } from "react";
import { motion } from "framer-motion";
import SectionTitle from "./SectionTitle";

const EMAIL    = "dihifatima08@gmail.com";
const PHONE    = "+212609984665";
const WHATSAPP = `https://wa.me/212609984665?text=${encodeURIComponent("Bonjour Fatima, je vous contacte depuis votre portfolio.")}`;

const CONTACT_INFO = [
  {
    icon: (
      <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#7BBFDE" strokeWidth="1.8">
        <path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0118 0z"/><circle cx="12" cy="10" r="3"/>
      </svg>
    ),
    label: "Adresse",
    value: "Marrakech, Maroc",
  },
  {
    icon: (
      <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#7BBFDE" strokeWidth="1.8">
        <path d="M22 16.92v3a2 2 0 01-2.18 2 19.79 19.79 0 01-8.63-3.07A19.5 19.5 0 013.07 9.81a19.79 19.79 0 01-3.07-8.68A2 2 0 012 .99h3a2 2 0 012 1.72c.127.96.361 1.903.7 2.81a2 2 0 01-.45 2.11L6.09 8.91a16 16 0 006 6l1.27-1.27a2 2 0 012.11-.45c.907.339 1.85.573 2.81.7A2 2 0 0122 16.92z"/>
      </svg>
    ),
    label: "Téléphone",
    value: "+212 6 09 98 46 65",
    href: `tel:${PHONE}`,
  },
  {
    icon: (
      <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#7BBFDE" strokeWidth="1.8">
        <path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"/><polyline points="22,6 12,13 2,6"/>
      </svg>
    ),
    label: "Email",
    value: EMAIL,
    href: `mailto:${EMAIL}`,
  },
];

export default function Contact() {
  const [form, setForm]   = useState({ prenom: "", nom: "", email: "", phone: "", msg: "" });
  const [sent, setSent]   = useState(false);
  const [error, setError] = useState(false);

  const handleSend = () => {
    if (!form.prenom || !form.email || !form.msg) {
      setError(true);
      setTimeout(() => setError(false), 3000);
      return;
    }
    setSent(true);
    setForm({ prenom: "", nom: "", email: "", phone: "", msg: "" });
    setTimeout(() => setSent(false), 4000);
  };

  return (
    <>
      <style>{`
        .c-input {
          width: 100%;
          background: rgba(123,191,222,0.06);
          border: 1.5px solid rgba(123,191,222,0.15);
          border-radius: 10px;
          padding: 13px 16px;
          font-size: 0.85rem;
          color: #DDEEFF;
          outline: none;
          transition: border-color 0.2s, background 0.2s, box-shadow 0.2s;
          box-sizing: border-box;
          font-family: inherit;
        }
        .c-input::placeholder { color: rgba(221,238,255,0.25); }
        .c-input:focus {
          border-color: #7BBFDE;
          background: rgba(123,191,222,0.1);
          box-shadow: 0 0 0 3px rgba(123,191,222,0.1);
        }
        .submit-btn {
          background: #FF6B9D; color: #fff;
          font-size: 0.82rem; font-weight: 800;
          letter-spacing: 0.1em; text-transform: uppercase;
          padding: 13px 40px; border: none; border-radius: 999px;
          cursor: pointer;
          box-shadow: 0 6px 20px rgba(255,107,157,0.3);
          transition: background 0.2s, transform 0.2s, box-shadow 0.2s;
        }
        .submit-btn:hover { background: #FFB3CF; color: #060F20; transform: translateY(-2px); box-shadow: 0 10px 28px rgba(255,107,157,0.4); }
        .submit-btn.sent   { background: #22c55e; box-shadow: 0 6px 20px rgba(34,197,94,0.3); }
        .submit-btn.error  { background: #ef4444; box-shadow: 0 6px 20px rgba(239,68,68,0.3); }
        .contact-info-card {
          display: flex; align-items: center; gap: 16px;
          padding: 16px 20px;
          background: rgba(123,191,222,0.05);
          border: 1px solid rgba(123,191,222,0.12);
          border-radius: 12px;
          transition: border-color 0.2s, background 0.2s, transform 0.2s;
          text-decoration: none;
        }
        .contact-info-card:hover {
          border-color: rgba(123,191,222,0.35);
          background: rgba(123,191,222,0.1);
          transform: translateX(4px);
        }
        .wa-btn {
          display: inline-flex; align-items: center; gap: 10px;
          background: rgba(37,211,102,0.1);
          border: 1.5px solid rgba(37,211,102,0.3);
          color: #25d366; font-size: 0.83rem; font-weight: 700;
          padding: 12px 28px; border-radius: 999px;
          text-decoration: none;
          transition: background 0.2s, transform 0.2s;
        }
        .wa-btn:hover { background: rgba(37,211,102,0.2); transform: translateY(-2px); }
        @media(max-width:768px){
          .contact-grid { grid-template-columns: 1fr !important; }
          .form-2col    { grid-template-columns: 1fr !important; }
        }
      `}</style>

      <section id="contact" style={{ background: "#060F20", padding: "100px 0 96px" }}>
        <div style={{ maxWidth: "1060px", margin: "0 auto", padding: "0 6%" }}>

          <SectionTitle label="CONTACT" />

          <div
            className="contact-grid"
            style={{ display: "grid", gridTemplateColumns: "1.1fr 0.9fr", gap: "64px", alignItems: "start" }}
          >

            {/* ── LEFT — Formulaire ── */}
            <motion.div
              initial={{ opacity: 0, x: -30 }}
              whileInView={{ opacity: 1, x: 0 }}
              viewport={{ once: true, margin: "-60px" }}
              transition={{ duration: 0.7, ease: [0.22, 1, 0.36, 1] }}
            >
              <p style={{ fontSize: "0.87rem", color: "rgba(221,238,255,0.5)", lineHeight: 1.8, marginBottom: "28px" }}>
                Une opportunité de stage, une question ou juste envie d'échanger ?
                Remplissez le formulaire et je vous répondrai rapidement.
              </p>

              <div className="form-2col" style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: "12px", marginBottom: "12px" }}>
                <input className="c-input" type="text" placeholder="Prénom *"
                  value={form.prenom} onChange={(e) => setForm({ ...form, prenom: e.target.value })} />
                <input className="c-input" type="text" placeholder="Nom"
                  value={form.nom} onChange={(e) => setForm({ ...form, nom: e.target.value })} />
              </div>

              <div className="form-2col" style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: "12px", marginBottom: "12px" }}>
                <input className="c-input" type="email" placeholder="Email *"
                  value={form.email} onChange={(e) => setForm({ ...form, email: e.target.value })} />
                <input className="c-input" type="tel" placeholder="Téléphone"
                  value={form.phone} onChange={(e) => setForm({ ...form, phone: e.target.value })} />
              </div>

              <textarea
                className="c-input"
                rows={6}
                placeholder="Votre message *"
                value={form.msg}
                onChange={(e) => setForm({ ...form, msg: e.target.value })}
                style={{ resize: "none", marginBottom: "22px", display: "block" }}
              />

              <div style={{ display: "flex", alignItems: "center", gap: "16px", flexWrap: "wrap" }}>
                <button
                  onClick={handleSend}
                  className={`submit-btn ${sent ? "sent" : ""} ${error ? "error" : ""}`}
                >
                  {sent  ? "Envoyé !" :
                   error ? "Champs requis" :
                   "Envoyer"}
                </button>

                <a href={WHATSAPP} target="_blank" rel="noopener noreferrer" className="wa-btn">
                  <svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor">
                    <path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/>
                  </svg>
                  WhatsApp
                </a>
              </div>
            </motion.div>

            {/* ── RIGHT — Infos ── */}
            <motion.div
              initial={{ opacity: 0, x: 30 }}
              whileInView={{ opacity: 1, x: 0 }}
              viewport={{ once: true, margin: "-60px" }}
              transition={{ duration: 0.7, ease: [0.22, 1, 0.36, 1], delay: 0.1 }}
              style={{ display: "flex", flexDirection: "column", gap: "12px", paddingTop: "60px" }}
            >
              {CONTACT_INFO.map(({ icon, label, value, href }, i) => {
                const content = (
                  <>
                    <div style={{ flexShrink: 0 }}>{icon}</div>
                    <div>
                      <div style={{ fontSize: "0.67rem", fontWeight: 700, color: "#7BBFDE", textTransform: "uppercase", letterSpacing: "0.08em", marginBottom: "2px" }}>
                        {label}
                      </div>
                      <div style={{ fontSize: "0.83rem", color: "rgba(221,238,255,0.65)", fontWeight: 500 }}>
                        {value}
                      </div>
                    </div>
                  </>
                );
                return href ? (
                  <a key={label} href={href} className="contact-info-card">{content}</a>
                ) : (
                  <div key={label} className="contact-info-card">{content}</div>
                );
              })}

              {/* Dispo badge */}
              <div style={{
                marginTop: "6px",
                display: "flex", alignItems: "center", gap: "10px",
                padding: "14px 18px",
                background: "rgba(34,197,94,0.07)",
                border: "1px solid rgba(34,197,94,0.2)",
                borderRadius: "10px",
              }}>
                <div style={{ width: "9px", height: "9px", borderRadius: "50%", background: "#22c55e", boxShadow: "0 0 0 3px rgba(34,197,94,0.2)", flexShrink: 0 }} />
                <span style={{ fontSize: "0.82rem", color: "#22c55e", fontWeight: 600 }}>
                  Disponible pour stage PFE · Fév. 2027 (6 mois)
                </span>
              </div>

              {/* LinkedIn CTA */}
              <a
                href="https://www.linkedin.com/in/fatima-dihi-b3b759337/"
                target="_blank"
                rel="noopener noreferrer"
                style={{
                  display: "flex", alignItems: "center", justifyContent: "center", gap: "10px",
                  padding: "12px 20px", borderRadius: "10px",
                  background: "rgba(10,102,194,0.1)", border: "1px solid rgba(10,102,194,0.3)",
                  color: "#7BBFDE", fontSize: "0.82rem", fontWeight: 700,
                  textDecoration: "none",
                  transition: "background 0.2s, transform 0.2s",
                }}
                onMouseEnter={(e) => { e.currentTarget.style.background = "rgba(10,102,194,0.18)"; e.currentTarget.style.transform = "translateY(-2px)"; }}
                onMouseLeave={(e) => { e.currentTarget.style.background = "rgba(10,102,194,0.1)"; e.currentTarget.style.transform = "translateY(0)"; }}
              >
                <svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor">
                  <path d="M20.447 20.452h-3.554v-5.569c0-1.328-.027-3.037-1.852-3.037-1.853 0-2.136 1.445-2.136 2.939v5.667H9.351V9h3.414v1.561h.046c.477-.9 1.637-1.85 3.37-1.85 3.601 0 4.267 2.37 4.267 5.455v6.286zM5.337 7.433a2.062 2.062 0 01-2.063-2.065 2.064 2.064 0 112.063 2.065zm1.782 13.019H3.555V9h3.564v11.452zM22.225 0H1.771C.792 0 0 .774 0 1.729v20.542C0 23.227.792 24 1.771 24h20.451C23.2 24 24 23.227 24 22.271V1.729C24 .774 23.2 0 22.222 0h.003z"/>
                </svg>
                Voir mon profil LinkedIn
              </a>
            </motion.div>

          </div>
        </div>
      </section>
    </>
  );
}
```

src/components/Experience.jsx
```
import { useEffect, useRef, useState } from "react";
import { motion } from "framer-motion";
import { EXPERIENCE } from "../data/Data.js";
import SectionTitle from "./SectionTitle";

const TECH_ICONS = {
  "Spring Framework": "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/spring/spring-original.svg",
  "Spring Boot": "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/spring/spring-original.svg",
  "Next.js": "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nextjs/nextjs-original.svg",
  "React": "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/react/react-original.svg",
  "React Native": "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/react/react-original.svg",
  "Tailwind CSS": "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/tailwindcss/tailwindcss-plain.svg",
  "TailwindCSS": "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/tailwindcss/tailwindcss-plain.svg",
  "PostgreSQL": "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/postgresql/postgresql-original.svg",
  "MySQL": "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/mysql/mysql-original.svg",
  "Git/GitHub": "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/github/github-original.svg",
  "Git": "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/git/git-original.svg",
  "Docker": "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/docker/docker-original.svg",
  "Java": "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/java/java-original.svg",
  "TypeScript": "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg",
  "MongoDB": "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/mongodb/mongodb-original.svg",
};

function TechBadge({ tech }) {
  const icon = TECH_ICONS[tech];
  return (
    <span style={{
      display: "inline-flex", alignItems: "center", gap: "5px",
      background: "rgba(123,191,222,0.08)",
      border: "1px solid rgba(123,191,222,0.2)",
      borderRadius: "6px", padding: "3px 9px",
      fontSize: "0.7rem", color: "#a0c4d8", fontWeight: 500,
      whiteSpace: "nowrap",
    }}>
      {icon && (
        <img src={icon} alt="" style={{ width: "13px", height: "13px", objectFit: "contain", filter: "brightness(1.1)" }}
          onError={(e) => { e.target.style.display = "none"; }}
        />
      )}
      {tech}
    </span>
  );
}

function ExperienceCard({ item, index, isDetailed }) {
  return (
    <motion.div
      initial={{ opacity: 0, y: 24 }}
      whileInView={{ opacity: 1, y: 0 }}
      viewport={{ once: true, margin: "-40px" }}
      transition={{ duration: 0.6, ease: [0.22, 1, 0.36, 1], delay: index * 0.1 }}
      style={{ position: "relative", paddingLeft: "32px", marginBottom: "28px" }}
    >
      {/* Timeline dot */}
      <div style={{
        position: "absolute",
        left: "-5px", top: "16px",
        width: "12px", height: "12px",
        borderRadius: "50%",
        background: "linear-gradient(135deg, #7BBFDE, #FF6B9D)",
        border: "2px solid rgba(123,191,222,0.25)",
        zIndex: 1,
        boxShadow: "0 0 10px rgba(123,191,222,0.4)",
      }} />

      {/* Card */}
      <div
        style={{
          background: "rgba(123,191,222,0.04)",
          border: "1px solid rgba(123,191,222,0.12)",
          borderRadius: "14px",
          padding: "20px 22px 18px",
          transition: "border-color 0.3s, background 0.3s",
        }}
        onMouseEnter={(e) => {
          e.currentTarget.style.background = "rgba(123,191,222,0.08)";
          e.currentTarget.style.borderColor = "rgba(123,191,222,0.28)";
        }}
        onMouseLeave={(e) => {
          e.currentTarget.style.background = "rgba(123,191,222,0.04)";
          e.currentTarget.style.borderColor = "rgba(123,191,222,0.12)";
        }}
      >
        {/* Header */}
        <div style={{ display: "flex", alignItems: "flex-start", justifyContent: "space-between", gap: "12px", marginBottom: "12px" }}>
          <div style={{ flex: 1 }}>
            <span style={{
              display: "inline-block",
              fontSize: "0.68rem", fontWeight: 700, color: "#FF6B9D",
              letterSpacing: "0.07em",
              background: "rgba(255,107,157,0.08)",
              border: "1px solid rgba(255,107,157,0.2)",
              borderRadius: "5px", padding: "2px 8px",
              marginBottom: "8px",
            }}>
              {item.date}
            </span>
            <div style={{ fontSize: "0.95rem", fontWeight: 700, color: "#DDEEFF", lineHeight: "1.35", marginBottom: "4px" }}>
              {item.title}
            </div>
            {item.entreprise && (
              <div style={{ fontSize: "0.78rem", color: "#7BBFDE", fontWeight: 500 }}>
                {item.entreprise}
              </div>
            )}
          </div>
        </div>

        {/* Detailed */}
        {isDetailed && (
          <div style={{ marginBottom: "12px" }}>
            {item.sujet && (
              <div style={{ marginBottom: "10px" }}>
                <span style={{ fontSize: "0.68rem", fontWeight: 700, color: "#7BBFDE", textTransform: "uppercase", letterSpacing: "0.06em" }}>
                  Contexte
                </span>
                <p style={{ fontSize: "0.78rem", color: "#a0b4cc", lineHeight: "1.7", margin: "4px 0 0" }}>
                  {item.sujet}
                </p>
              </div>
            )}
            {item.missions && item.missions.length > 0 && (
              <div style={{ marginBottom: "10px" }}>
                <span style={{ fontSize: "0.68rem", fontWeight: 700, color: "#7BBFDE", textTransform: "uppercase", letterSpacing: "0.06em" }}>
                  Missions
                </span>
                <ul style={{ margin: "6px 0 0", paddingLeft: "16px", display: "flex", flexDirection: "column", gap: "5px" }}>
                  {item.missions.map((m, i) => (
                    <li key={i} style={{ fontSize: "0.76rem", color: "#a0b4cc", lineHeight: "1.65" }}>{m}</li>
                  ))}
                </ul>
              </div>
            )}
          </div>
        )}

        {/* Tech badges */}
        {item.techs && item.techs.length > 0 && (
          <div style={{ display: "flex", flexWrap: "wrap", gap: "6px", marginTop: "8px" }}>
            {item.techs.map((t, i) => (
              <TechBadge key={i} tech={t} />
            ))}
          </div>
        )}

        {/* Link */}
        {item.link && (
          <a
            href={item.link}
            target="_blank"
            rel="noopener noreferrer"
            style={{
              display: "inline-flex", alignItems: "center", gap: "5px",
              marginTop: "12px",
              fontSize: "0.75rem", fontWeight: 600, color: "#7BBFDE",
              textDecoration: "none",
              transition: "color 0.2s",
            }}
            onMouseEnter={(e) => e.currentTarget.style.color = "#FF6B9D"}
            onMouseLeave={(e) => e.currentTarget.style.color = "#7BBFDE"}
          >
            <svg width="11" height="11" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2.2">
              <path d="M18 13v6a2 2 0 01-2 2H5a2 2 0 01-2-2V8a2 2 0 012-2h6"/>
              <polyline points="15 3 21 3 21 9"/><line x1="10" y1="14" x2="21" y2="3"/>
            </svg>
            Voir le projet en ligne
          </a>
        )}
      </div>
    </motion.div>
  );
}

export default function Experience() {
  const [isDetailed, setIsDetailed] = useState(false);

  return (
    <>
      <style>{`
        .toggle-btn-exp {
          display: flex; align-items: center; gap: 7px;
          background: rgba(123,191,222,0.07);
          border: 1px solid rgba(123,191,222,0.2);
          border-radius: 8px;
          padding: 7px 16px;
          font-size: 0.78rem; font-weight: 600;
          color: #7BBFDE; cursor: pointer;
          transition: background 0.2s, border-color 0.2s;
          font-family: 'Courier New', monospace;
          letter-spacing: 0.04em;
        }
        .toggle-btn-exp:hover { background: rgba(123,191,222,0.14); border-color: rgba(123,191,222,0.35); }
        .toggle-btn-exp.active { background: rgba(123,191,222,0.14); border-color: #7BBFDE; color: #DDEEFF; }
      `}</style>

      <section id="experience" style={{ background: "#060F20", padding: "100px 0 96px" }}>
        <div style={{ maxWidth: "820px", margin: "0 auto", padding: "0 6%" }}>

          <SectionTitle label="EXPÉRIENCE" />

          {/* Toggle */}
          <div style={{ display: "flex", gap: "10px", marginBottom: "40px" }}>
            <button className={`toggle-btn-exp ${!isDetailed ? "active" : ""}`} onClick={() => setIsDetailed(false)}>
              <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2.2"><line x1="8" y1="6" x2="21" y2="6"/><line x1="8" y1="12" x2="21" y2="12"/><line x1="8" y1="18" x2="21" y2="18"/><line x1="3" y1="6" x2="3.01" y2="6"/><line x1="3" y1="12" x2="3.01" y2="12"/><line x1="3" y1="18" x2="3.01" y2="18"/></svg>
              Compact
            </button>
            <button className={`toggle-btn-exp ${isDetailed ? "active" : ""}`} onClick={() => setIsDetailed(true)}>
              <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2.2"><rect x="3" y="3" width="7" height="7"/><rect x="14" y="3" width="7" height="7"/><rect x="14" y="14" width="7" height="7"/><rect x="3" y="14" width="7" height="7"/></svg>
              Détaillé
            </button>
          </div>

          {/* Timeline */}
          <div style={{ position: "relative", paddingLeft: "8px" }}>
            {/* Timeline line */}
            <div style={{
              position: "absolute",
              left: "0px", top: 0, bottom: 0,
              width: "2px",
              background: "linear-gradient(180deg, #7BBFDE 0%, #FF6B9D 60%, transparent 100%)",
              borderRadius: "2px",
            }} />

            {EXPERIENCE.map((item, i) => (
              <ExperienceCard key={i} item={item} index={i} isDetailed={isDetailed} />
            ))}
          </div>
        </div>
      </section>
    </>
  );
}
```

src/components/Footer.jsx
```
import logo from "../assets/logo2.png";
import { useNavigate } from "react-router-dom";

const FOOTER_LINKS = [
  ["Accueil",      "hero"],
  ["À propos",     "about"],
  ["Projets",      "projects"],
  ["Expérience",   "experience"],
  ["Compétences",  "skills"],
  ["Certifications","certifications"],
  ["Contact",      "contact"],
];

const SOCIALS = [
  {
    label: "LinkedIn",
    href: "https://www.linkedin.com/in/fatima-dihi-b3b759337/",
    icon: '<svg width="15" height="15" viewBox="0 0 24 24" fill="currentColor"><path d="M20.447 20.452h-3.554v-5.569c0-1.328-.027-3.037-1.852-3.037-1.853 0-2.136 1.445-2.136 2.939v5.667H9.351V9h3.414v1.561h.046c.477-.9 1.637-1.85 3.37-1.85 3.601 0 4.267 2.37 4.267 5.455v6.286zM5.337 7.433a2.062 2.062 0 01-2.063-2.065 2.064 2.064 0 112.063 2.065zm1.782 13.019H3.555V9h3.564v11.452zM22.225 0H1.771C.792 0 0 .774 0 1.729v20.542C0 23.227.792 24 1.771 24h20.451C23.2 24 24 23.227 24 22.271V1.729C24 .774 23.2 0 22.222 0h.003z"/></svg>',
  },
  {
    label: "GitHub",
    href: "https://github.com/dihifatima",
    icon: '<svg width="15" height="15" viewBox="0 0 24 24" fill="currentColor"><path d="M12 0C5.374 0 0 5.373 0 12c0 5.302 3.438 9.8 8.207 11.387.599.111.793-.261.793-.577v-2.234c-3.338.726-4.033-1.416-4.033-1.416-.546-1.387-1.333-1.756-1.333-1.756-1.089-.745.083-.729.083-.729 1.205.084 1.839 1.237 1.839 1.237 1.07 1.834 2.807 1.304 3.492.997.107-.775.418-1.305.762-1.604-2.665-.305-5.467-1.334-5.467-5.931 0-1.311.469-2.381 1.236-3.221-.124-.303-.535-1.524.117-3.176 0 0 1.008-.322 3.301 1.23A11.509 11.509 0 0112 5.803c1.02.005 2.047.138 3.006.404 2.291-1.552 3.297-1.23 3.297-1.23.653 1.653.242 2.874.118 3.176.77.84 1.235 1.911 1.235 3.221 0 4.609-2.807 5.624-5.479 5.921.43.372.823 1.102.823 2.222v3.293c0 .319.192.694.801.576C20.566 21.797 24 17.3 24 12c0-6.627-5.373-12-12-12z"/></svg>',
  },
  {
    label: "WhatsApp",
    href: "https://wa.me/212609984665",
    icon: '<svg width="15" height="15" viewBox="0 0 24 24" fill="currentColor"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/></svg>',
  },
];

export default function Footer() {
  const navigate = useNavigate();

  const scrollTo = (id) => {
    if (window.location.pathname !== "/") {
      navigate("/");
      setTimeout(() => {
        document.getElementById(id)?.scrollIntoView({ behavior: "smooth" });
      }, 100);
    } else {
      document.getElementById(id)?.scrollIntoView({ behavior: "smooth" });
    }
  };

  return (
    <>
      <style>{`
        .footer-nav-btn {
          font-size: 0.82rem;
          color: rgba(221,238,255,0.5);
          text-decoration: none;
          transition: color 0.2s, transform 0.2s;
          background: none; border: none; cursor: pointer;
          padding: 4px 0;
          font-family: inherit;
          text-align: left; display: block;
        }
        .footer-nav-btn:hover { color: #7BBFDE; transform: translateX(4px); }
        .footer-soc {
          width: 32px; height: 32px; border-radius: 50%;
          border: 1px solid rgba(123,191,222,0.22);
          display: flex; align-items: center; justify-content: center;
          color: rgba(221,238,255,0.4); text-decoration: none;
          transition: border-color 0.2s, color 0.2s, transform 0.2s;
        }
        .footer-soc:hover { border-color: #FF6B9D; color: #FF6B9D; transform: translateY(-2px); }
        @media(max-width:768px){
          .footer-main { grid-template-columns: 1fr !important; }
        }
      `}</style>

      <footer style={{ background: "#060F20", borderTop: "1px solid rgba(123,191,222,0.1)" }}>
        <div
          className="footer-main"
          style={{
            maxWidth: "1100px", margin: "0 auto",
            padding: "52px 6% 36px",
            display: "grid",
            gridTemplateColumns: "220px 1fr 160px",
            gap: "48px",
            alignItems: "start",
          }}
        >
          {/* Logo + Social */}
          <div style={{ display: "flex", flexDirection: "column", alignItems: "flex-start" }}>
            <img
              src={logo}
              alt="Dihi Fatima"
              style={{ height: "100px", width: "auto", objectFit: "contain", display: "block", marginBottom: "18px" }}
            />
            <div style={{ display: "flex", gap: "8px", marginBottom: "16px" }}>
              {SOCIALS.map(({ href, icon, label }) => (
                <a key={label} href={href} target="_blank" rel="noopener noreferrer"
                  className="footer-soc" title={label}
                  dangerouslySetInnerHTML={{ __html: icon }}
                />
              ))}
            </div>
            <div style={{ display: "flex", alignItems: "center", gap: "7px" }}>
              <div style={{ width: "7px", height: "7px", borderRadius: "50%", background: "#22c55e", boxShadow: "0 0 6px rgba(34,197,94,0.5)" }} />
              <span style={{ fontSize: "0.74rem", color: "#22c55e", fontWeight: 600 }}>Disponible · PFE Fév. 2027</span>
            </div>
          </div>

          {/* À propos */}
          <div style={{ padding: "0 20px" }}>
            <div style={{ fontSize: "0.68rem", fontWeight: 700, color: "#7BBFDE", textTransform: "uppercase", letterSpacing: "0.12em", marginBottom: "14px" }}>
              // À propos
            </div>
            <p style={{ fontSize: "0.82rem", color: "rgba(221,238,255,0.45)", lineHeight: 1.85, margin: 0 }}>
              Étudiante ingénieure en Développement Digital et Systèmes d'Information
              à l'EMSI Marrakech  Passionnée par le développement Full Stack,
              le DevOps et l'intelligence artificielle. Je cherche un stage PFE de 4 à 6 mois
              à partir de février 2027.
            </p>
            <div style={{ marginTop: "16px", display: "flex", flexWrap: "wrap", gap: "6px" }}>
              {["Java", "Spring Boot", "React", "Next.js", "DevOps"].map((t) => (
                <span key={t} style={{
                  fontSize: "0.65rem", fontWeight: 700,
                  padding: "2px 9px", borderRadius: "5px",
                  background: "rgba(123,191,222,0.08)",
                  border: "1px solid rgba(123,191,222,0.18)",
                  color: "#7BBFDE", textTransform: "uppercase", letterSpacing: "0.05em",
                }}>
                  {t}
                </span>
              ))}
            </div>
          </div>

          {/* Navigation */}
          <div>
            <div style={{ fontSize: "0.68rem", fontWeight: 700, color: "#7BBFDE", textTransform: "uppercase", letterSpacing: "0.12em", marginBottom: "14px" }}>
              // Navigation
            </div>
            <div style={{ display: "flex", flexDirection: "column", gap: "2px" }}>
              {FOOTER_LINKS.map(([label, id]) => (
                <button key={id} onClick={() => scrollTo(id)} className="footer-nav-btn">
                  {label}
                </button>
              ))}
            </div>
          </div>
        </div>

        {/* Bottom bar */}
        <div style={{
          borderTop: "1px solid rgba(123,191,222,0.07)",
          padding: "14px 6%",
          display: "flex", alignItems: "center", justifyContent: "space-between",
          maxWidth: "1100px", margin: "0 auto",
        }}>
          <span style={{ fontSize: "0.71rem", color: "rgba(221,238,255,0.22)" }}>
            © 2026 Dihi Fatima · Tous droits réservés
          </span>
          <span style={{ fontSize: "0.71rem", color: "rgba(221,238,255,0.22)" }}>
            Made with <span style={{ color: "#FF6B9D" }}>♥</span> · React & Framer Motion
          </span>
        </div>
      </footer>
    </>
  );
}
```

src/components/Hero.jsx
```
import { useState, useEffect } from "react";
import { motion } from "framer-motion";
import myPhoto from "../assets/photo4.png";

const TYPING_TEXTS = [
  "Étudiante Ingénieure en Génie Logiciel",
  "Développeuse Full Stack Java / React",
  "Passionnée par le DevOps & l'IA",
];

const fadeUp = (delay = 0) => ({
  initial: { opacity: 0, y: 32 },
  animate: { opacity: 1, y: 0 },
  transition: { duration: 0.7, ease: [0.22, 1, 0.36, 1], delay },
});

export default function Hero() {
  const [typedText, setTypedText] = useState("");
  const [textIndex, setTextIndex] = useState(0);
  const [charIndex, setCharIndex] = useState(0);
  const [deleting, setDeleting] = useState(false);

  const scrollTo = (id) =>
    document.getElementById(id)?.scrollIntoView({ behavior: "smooth" });

  useEffect(() => {
    const current = TYPING_TEXTS[textIndex];
    let timeout;
    if (!deleting && charIndex < current.length) {
      timeout = setTimeout(() => setCharIndex((c) => c + 1), 60);
    } else if (!deleting && charIndex === current.length) {
      timeout = setTimeout(() => setDeleting(true), 1800);
    } else if (deleting && charIndex > 0) {
      timeout = setTimeout(() => setCharIndex((c) => c - 1), 35);
    } else if (deleting && charIndex === 0) {
      setDeleting(false);
      setTextIndex((i) => (i + 1) % TYPING_TEXTS.length);
    }
    setTypedText(current.slice(0, charIndex));
    return () => clearTimeout(timeout);
  }, [charIndex, deleting, textIndex]);

  return (
    <>
      <style>{`
        @keyframes floatPhoto {
          0%, 100% { transform: translate(-50%, 0px); }
          50%       { transform: translate(-50%, -12px); }
        }
        @keyframes rotateSlow {
          from { transform: translate(-50%, 0) rotate(0deg); }
          to   { transform: translate(-50%, 0) rotate(360deg); }
        }
        @keyframes pulse-dot {
          0%, 100% { opacity: 0.5; transform: scale(1); }
          50%       { opacity: 1;   transform: scale(1.3); }
        }
        @keyframes blink {
          0%, 100% { opacity: 1; }
          50%       { opacity: 0; }
        }
        @keyframes float-shape {
          0%, 100% { transform: translateY(0px); }
          50%       { transform: translateY(-10px); }
        }
        @keyframes shimmer {
          0% { background-position: -200% center; }
          100% { background-position: 200% center; }
        }
        .hero-float-photo { animation: floatPhoto 4.5s ease-in-out infinite; }
        .hero-float-ring { animation: rotateSlow 20s linear infinite; }
        .hero-pulse-dot { animation: pulse-dot 2s ease-in-out infinite; }
        .hero-pulse-dot-2 { animation: pulse-dot 2.6s ease-in-out infinite; animation-delay: 0.8s; }
        .hero-float-shape1 { animation: float-shape 3.5s ease-in-out infinite; }
        .hero-float-shape2 { animation: float-shape 4.2s ease-in-out infinite; animation-delay: 1s; }
        .cursor-blink {
          display: inline-block;
          width: 2px; height: 1.1em;
          background: #7BBFDE;
          margin-left: 3px;
          vertical-align: middle;
          animation: blink 0.8s step-end infinite;
          border-radius: 1px;
        }
        .wave-emoji {
          display: inline-block;
          animation: waveHand 1.5s ease-in-out infinite;
          transform-origin: 70% 70%;
        }
        .hero-btn-primary {
          display: inline-flex; align-items: center; gap: 8px;
          background: #7BBFDE; color: #060F20;
          font-size: 0.88rem; font-weight: 700;
          padding: 12px 28px; border-radius: 999px;
          border: none; cursor: pointer;
          box-shadow: 0 8px 24px rgba(123,191,222,0.35);
          transition: background 0.2s, transform 0.2s, box-shadow 0.2s;
          text-decoration: none;
        }
        .hero-btn-primary:hover {
          background: #DDEEFF;
          transform: translateY(-3px);
          box-shadow: 0 12px 32px rgba(123,191,222,0.5);
        }
        .hero-btn-secondary {
          display: inline-flex; align-items: center; gap: 8px;
          background: transparent; color: #fff;
          font-size: 0.88rem; font-weight: 600;
          padding: 11px 26px; border-radius: 999px;
          border: 1.5px solid rgba(255,255,255,0.35); cursor: pointer;
          transition: border-color 0.2s, transform 0.2s, background 0.2s;
          text-decoration: none;
        }
        .hero-btn-secondary:hover {
          border-color: rgba(255,255,255,0.75);
          transform: translateY(-3px);
          background: rgba(255,255,255,0.05);
        }
        .hero-social-link {
          display: flex; align-items: center; justify-content: center;
          width: 38px; height: 38px;
          border-radius: 50%;
          border: 1px solid rgba(123,191,222,0.3);
          color: #7BBFDE;
          text-decoration: none;
          transition: border-color 0.2s, color 0.2s, transform 0.2s, background 0.2s;
        }
        .hero-social-link:hover {
          border-color: #FF6B9D;
          color: #FF6B9D;
          transform: translateY(-3px);
          background: rgba(255,107,157,0.07);
        }
        .gradient-name {
          background: linear-gradient(135deg, #fff 30%, #7BBFDE 70%, #FFB3CF 100%);
          -webkit-background-clip: text;
          -webkit-text-fill-color: transparent;
          background-clip: text;
        }
      `}</style>

      <section
        id="hero"
        className="relative min-h-screen overflow-hidden flex items-center"
      >
        {/* Background */}
        <div
          className="absolute inset-0 z-0 bg-cover bg-center"
          style={{
            backgroundImage:
              "url('https://images.unsplash.com/photo-1517134191118-9d595e4c8c2b?w=1600&q=80')",
          }}
        />

        {/* Overlay */}
        <div
          className="absolute inset-0 z-[1]"
          style={{
            background:
              "linear-gradient(110deg,rgba(6,15,32,.88) 0%,rgba(6,15,32,.72) 55%,rgba(6,15,32,.45) 100%)",
          }}
        />

        {/* Subtle grid pattern */}
        <div
          className="absolute inset-0 z-[1] pointer-events-none"
          style={{
            backgroundImage: `radial-gradient(circle at 1px 1px, rgba(123,191,222,0.06) 1px, transparent 0)`,
            backgroundSize: "40px 40px",
          }}
        />

        {/* Content */}
        <div className="relative z-[2] w-full max-w-[1200px] mx-auto px-[6%] py-24 grid grid-cols-1 md:grid-cols-[1.2fr_0.8fr] gap-10 items-center">

          {/* LEFT */}
          <div>
            {/* Greeting */}
            <motion.p
              {...fadeUp(0.1)}
              style={{ color: "rgba(221,238,255,0.7)", marginBottom: "12px", fontSize: "1rem" }}
            >
              Bonjour, je suis
            </motion.p>

            {/* Name */}
            <motion.h1
              {...fadeUp(0.2)}
              className="gradient-name mb-2 leading-tight font-extrabold"
              style={{
                fontSize: "clamp(2.6rem, 5.5vw, 3.5rem)",
                letterSpacing: "-0.02em",
              }}
            >
              Fatima Dihi
            </motion.h1>

            {/* Typing animation */}
            <motion.div {...fadeUp(0.35)} style={{ marginBottom: "20px", minHeight: "2em" }}>
              <span
                style={{
                  color: "#7BBFDE",
                  fontSize: "clamp(0.95rem, 2vw, 1.1rem)",
                  fontWeight: 500,
                  borderBottom: "2px solid rgba(123,191,222,0.4)",
                  paddingBottom: "2px",
                  display: "inline-block",
                }}
              >
                {typedText}
                <span className="cursor-blink" />
              </span>
            </motion.div>

            {/* Bio */}
            <motion.p
              {...fadeUp(0.45)}
              style={{
                color: "rgba(221,238,255,0.6)",
                fontSize: "0.9rem",
                lineHeight: "1.8",
                maxWidth: "480px",
                marginBottom: "32px",
              }}
            >
             Élève ingénieure en 5e année en Développement Digital et
Systèmes d’Information à l’EMSI, passionnée par le développement
Full Stack ainsi que par les pratiques DevOps. À la recherche d’un
stage PFE de 4 à 6 mois à partir de février 2027.
            </motion.p>

            {/* CTA Buttons */}
            <motion.div {...fadeUp(0.55)} style={{ display: "flex", flexWrap: "wrap", gap: "12px", marginBottom: "32px" }}>
              <button
                onClick={() => scrollTo("projects")}
                className="hero-btn-primary"
              >
                Découvrir mes projets
                <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2.5">
                  <path d="M5 12h14M12 5l7 7-7 7" />
                </svg>
              </button>

              <button
                onClick={() => {
                  const link = document.createElement("a");
                  link.href = "/CV_Dihi_Fatima_PFE_2027.pdf";
                  link.download = "CV_Dihi_Fatima_PFE_2027.pdf";
                  link.click();
                }}
                className="hero-btn-secondary"
              >
                <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2">
                  <path d="M21 15v4a2 2 0 01-2 2H5a2 2 0 01-2-2v-4M7 10l5 5 5-5M12 15V3" />
                </svg>
                Télécharger mon CV
              </button>
            </motion.div>

            {/* Social links */}
            <motion.div {...fadeUp(0.65)} style={{ display: "flex", gap: "10px" }}>
              <a
                href="https://github.com/dihifatima"
                target="_blank"
                rel="noopener noreferrer"
                className="hero-social-link"
                title="GitHub"
              >
                <svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor">
                  <path d="M12 0C5.374 0 0 5.373 0 12c0 5.302 3.438 9.8 8.207 11.387.599.111.793-.261.793-.577v-2.234c-3.338.726-4.033-1.416-4.033-1.416-.546-1.387-1.333-1.756-1.333-1.756-1.089-.745.083-.729.083-.729 1.205.084 1.839 1.237 1.839 1.237 1.07 1.834 2.807 1.304 3.492.997.107-.775.418-1.305.762-1.604-2.665-.305-5.467-1.334-5.467-5.931 0-1.311.469-2.381 1.236-3.221-.124-.303-.535-1.524.117-3.176 0 0 1.008-.322 3.301 1.23A11.509 11.509 0 0112 5.803c1.02.005 2.047.138 3.006.404 2.291-1.552 3.297-1.23 3.297-1.23.653 1.653.242 2.874.118 3.176.77.84 1.235 1.911 1.235 3.221 0 4.609-2.807 5.624-5.479 5.921.43.372.823 1.102.823 2.222v3.293c0 .319.192.694.801.576C20.566 21.797 24 17.3 24 12c0-6.627-5.373-12-12-12z"/>
                </svg>
              </a>
              <a
                href="https://www.linkedin.com/in/fatima-dihi-b3b759337/"
                target="_blank"
                rel="noopener noreferrer"
                className="hero-social-link"
                title="LinkedIn"
              >
                <svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor">
                  <path d="M20.447 20.452h-3.554v-5.569c0-1.328-.027-3.037-1.852-3.037-1.853 0-2.136 1.445-2.136 2.939v5.667H9.351V9h3.414v1.561h.046c.477-.9 1.637-1.85 3.37-1.85 3.601 0 4.267 2.37 4.267 5.455v6.286zM5.337 7.433a2.062 2.062 0 01-2.063-2.065 2.064 2.064 0 112.063 2.065zm1.782 13.019H3.555V9h3.564v11.452zM22.225 0H1.771C.792 0 0 .774 0 1.729v20.542C0 23.227.792 24 1.771 24h20.451C23.2 24 24 23.227 24 22.271V1.729C24 .774 23.2 0 22.222 0h.003z"/>
                </svg>
              </a>
              <a
                href={`https://wa.me/212609984665`}
                target="_blank"
                rel="noopener noreferrer"
                className="hero-social-link"
                title="WhatsApp"
              >
                <svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor">
                  <path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/>
                </svg>
              </a>

              {/* Scroll indicator */}
              <div style={{ display: "flex", alignItems: "center", gap: "8px", marginLeft: "16px" }}>
                <div style={{
                  width: "1px", height: "32px",
                  background: "rgba(221,238,255,0.2)",
                  borderRadius: "1px",
                }} />
                <span style={{ fontSize: "0.72rem", color: "rgba(221,238,255,0.4)", letterSpacing: "0.1em", textTransform: "uppercase" }}>
                  Scroll
                </span>
              </div>
            </motion.div>
          </div>

          {/* RIGHT — Photo */}
          <motion.div
            initial={{ opacity: 0, x: 50 }}
            animate={{ opacity: 1, x: 0 }}
            transition={{ duration: 0.8, ease: [0.22, 1, 0.36, 1], delay: 0.3 }}
            className="relative flex justify-center items-end mt-8 md:mt-0"
            style={{ height: "420px" }}
          >
            {/* Glow */}
            <div
              className="absolute bottom-0 left-1/2 -translate-x-1/2"
              style={{
                width: "280px", height: "280px",
                borderRadius: "50%",
                background: "radial-gradient(circle, rgba(123,191,222,0.15) 0%, transparent 70%)",
                filter: "blur(30px)",
                zIndex: 0,
              }}
            />

            {/* Glass circle */}
            <div
              className="absolute bottom-0 left-1/2 -translate-x-1/2"
              style={{
                width: "340px", height: "340px",
                borderRadius: "50%",
                background: "rgba(255,255,255,0.05)",
                backdropFilter: "blur(6px)",
                border: "2px solid rgba(255,255,255,0.1)",
              }}
            />

            {/* Rotating ring */}
            <div
              className="hero-float-ring absolute bottom-0 left-1/2"
              style={{
                width: "374px", height: "374px",
                borderRadius: "50%",
                border: "2px dashed rgba(123,191,222,0.35)",
                zIndex: 1,
              }}
            />

            {/* Pink ring */}
            <div
              className="absolute bottom-0 left-1/2 -translate-x-1/2"
              style={{
                width: "360px", height: "360px",
                borderRadius: "50%",
                border: "1.5px solid rgba(255,107,157,0.2)",
                zIndex: 1,
              }}
            />

            {/* Photo */}
            <div
              className="hero-float-photo absolute bottom-0 left-1/2 overflow-hidden"
              style={{
                width: "312px", height: "312px",
                borderRadius: "160px 160px 50% 50%",
                zIndex: 2,
              }}
            >
              <img
                src={myPhoto}
                alt="Fatima Dihi"
                className="w-full h-full object-cover object-top"
              />
            </div>

            {/* Decorative dots */}
            <div className="hero-float-shape1 absolute top-6 left-6 z-[3]" style={{ width: "38px", height: "38px", borderRadius: "50%", border: "3.5px solid #7BBFDE" }} />
            <svg className="hero-float-shape2 absolute top-4 right-14 z-[3]" width="26" height="26" viewBox="0 0 26 26" fill="none">
              <polygon points="13,2 25,24 1,24" stroke="rgba(255,179,207,0.6)" strokeWidth="2" fill="none" />
            </svg>
            <div className="hero-pulse-dot absolute top-14 right-10 z-[3] rounded-full" style={{ width: "9px", height: "9px", background: "#FFB3CF" }} />
            <div className="hero-pulse-dot-2 absolute bottom-20 left-8 z-[3] rounded-full" style={{ width: "9px", height: "9px", background: "#7BBFDE" }} />
            <div className="hero-pulse-dot absolute top-1/2 left-2 z-[3] rounded-full bg-white/30" style={{ width: "7px", height: "7px" }} />

            {/* Stats card */}
            <motion.div
              initial={{ opacity: 0, scale: 0.8 }}
              animate={{ opacity: 1, scale: 1 }}
              transition={{ delay: 0.9, duration: 0.5 }}
              style={{
                position: "absolute",
                bottom: "20px",
                right: "-10px",
                zIndex: 5,
                background: "rgba(6,15,32,0.85)",
                backdropFilter: "blur(12px)",
                border: "1px solid rgba(123,191,222,0.2)",
                borderRadius: "12px",
                padding: "10px 16px",
                display: "flex",
                flexDirection: "column",
                gap: "2px",
              }}
            >
              <div style={{ fontSize: "0.65rem", color: "#7BBFDE", fontWeight: 700, textTransform: "uppercase", letterSpacing: "0.08em" }}>
                Disponible
              </div>
              <div style={{ display: "flex", alignItems: "center", gap: "6px" }}>
                <div style={{ width: "7px", height: "7px", borderRadius: "50%", background: "#22c55e", boxShadow: "0 0 6px rgba(34,197,94,0.6)" }} />
                <span style={{ fontSize: "0.78rem", color: "#DDEEFF", fontWeight: 600 }}>stage PFE de 4 à 6 mois à partir de février 2027</span>
              </div>
            </motion.div>
          </motion.div>

        </div>
      </section>
    </>
  );
}
```

src/components/Navbar.jsx
```
import { useState, useEffect } from "react";
import { useNavigate, useLocation } from "react-router-dom";
import logo from "../assets/logo2.png";

const NAV_LINKS = [
  ["Accueil", "hero"],
  ["À propos", "about"],
  ["Projets", "projects"],
  ["Expérience", "experience"],
  ["Compétences", "skills"],
  ["Contact", "contact"],
];

const SOCIALS = [
  {
    label: "LinkedIn",
    href: "https://www.linkedin.com/in/fatima-dihi-b3b759337/",
    icon: '<svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor"><path d="M20.447 20.452h-3.554v-5.569c0-1.328-.027-3.037-1.852-3.037-1.853 0-2.136 1.445-2.136 2.939v5.667H9.351V9h3.414v1.561h.046c.477-.9 1.637-1.85 3.37-1.85 3.601 0 4.267 2.37 4.267 5.455v6.286zM5.337 7.433a2.062 2.062 0 01-2.063-2.065 2.064 2.064 0 112.063 2.065zm1.782 13.019H3.555V9h3.564v11.452zM22.225 0H1.771C.792 0 0 .774 0 1.729v20.542C0 23.227.792 24 1.771 24h20.451C23.2 24 24 23.227 24 22.271V1.729C24 .774 23.2 0 22.222 0h.003z"/></svg>',
  },
  {
    label: "GitHub",
    href: "https://github.com/dihifatima",
    icon: '<svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor"><path d="M12 0C5.374 0 0 5.373 0 12c0 5.302 3.438 9.8 8.207 11.387.599.111.793-.261.793-.577v-2.234c-3.338.726-4.033-1.416-4.033-1.416-.546-1.387-1.333-1.756-1.333-1.756-1.089-.745.083-.729.083-.729 1.205.084 1.839 1.237 1.839 1.237 1.07 1.834 2.807 1.304 3.492.997.107-.775.418-1.305.762-1.604-2.665-.305-5.467-1.334-5.467-5.931 0-1.311.469-2.381 1.236-3.221-.124-.303-.535-1.524.117-3.176 0 0 1.008-.322 3.301 1.23A11.509 11.509 0 0112 5.803c1.02.005 2.047.138 3.006.404 2.291-1.552 3.297-1.23 3.297-1.23.653 1.653.242 2.874.118 3.176.77.84 1.235 1.911 1.235 3.221 0 4.609-2.807 5.624-5.479 5.921.43.372.823 1.102.823 2.222v3.293c0 .319.192.694.801.576C20.566 21.797 24 17.3 24 12c0-6.627-5.373-12-12-12z"/></svg>',
  },
];

export default function Navbar() {
  const [active, setActive] = useState("hero");
  const [scrolled, setScrolled] = useState(false);
  const [menuOpen, setMenuOpen] = useState(false);
  const navigate = useNavigate();
  const location = useLocation();

  const isHomePage = location.pathname === "/";

  const scrollTo = (id) => {
    if (!isHomePage) {
      navigate("/");
      setTimeout(() => {
        document.getElementById(id)?.scrollIntoView({ behavior: "smooth" });
      }, 100);
    } else {
      document.getElementById(id)?.scrollIntoView({ behavior: "smooth" });
    }
    setActive(id);
    setMenuOpen(false);
  };

  useEffect(() => {
    const handler = () => {
      setScrolled(window.scrollY > 10);
      for (const [, id] of [...NAV_LINKS].reverse()) {
        const el = document.getElementById(id);
        if (el && el.getBoundingClientRect().top <= 80) {
          setActive(id);
          break;
        }
      }
    };
    window.addEventListener("scroll", handler);
    return () => window.removeEventListener("scroll", handler);
  }, []);

  return (
    <>
      <style>{`
        .nav-link-btn {
          position: relative;
          font-size: 13px;
          font-weight: 500;
          background: transparent;
          border: none;
          cursor: pointer;
          padding: 6px 14px;
          border-radius: 8px;
          transition: color 0.2s;
          letter-spacing: 0.03em;
        }
        .nav-link-btn::after {
          content: '';
          position: absolute;
          bottom: 2px;
          left: 50%;
          transform: translateX(-50%) scaleX(0);
          width: 60%;
          height: 2px;
          background: linear-gradient(90deg, #7BBFDE, #FF6B9D);
          border-radius: 2px;
          transition: transform 0.25s cubic-bezier(0.4,0,0.2,1);
        }
        .nav-link-btn.active::after,
        .nav-link-btn:hover::after {
          transform: translateX(-50%) scaleX(1);
        }
        .nav-social {
          width: 34px; height: 34px;
          border-radius: 50%;
          border: 1px solid rgba(123,191,222,0.35);
          display: flex; align-items: center; justify-content: center;
          color: #7BBFDE;
          text-decoration: none;
          transition: border-color 0.2s, color 0.2s, transform 0.2s, background 0.2s;
        }
        .nav-social:hover {
          border-color: #FF6B9D;
          color: #FF6B9D;
          transform: translateY(-2px);
          background: rgba(255,107,157,0.07);
        }
        .hamburger span {
          display: block;
          width: 22px; height: 2px;
          background: #DDEEFF;
          border-radius: 2px;
          transition: transform 0.3s, opacity 0.3s;
        }
        .hamburger.open span:nth-child(1) { transform: translateY(7px) rotate(45deg); }
        .hamburger.open span:nth-child(2) { opacity: 0; }
        .hamburger.open span:nth-child(3) { transform: translateY(-7px) rotate(-45deg); }

        .mobile-menu {
          position: fixed;
          top: 60px; left: 0; right: 0;
          background: rgba(6,15,32,0.98);
          backdrop-filter: blur(16px);
          border-bottom: 1px solid rgba(123,191,222,0.15);
          padding: 20px 6% 28px;
          display: flex;
          flex-direction: column;
          gap: 4px;
          z-index: 49;
          transform: translateY(-110%);
          opacity: 0;
          transition: transform 0.35s cubic-bezier(0.4,0,0.2,1), opacity 0.3s;
        }
        .mobile-menu.open {
          transform: translateY(0);
          opacity: 1;
        }
        .mobile-nav-btn {
          background: none; border: none;
          font-size: 0.95rem; font-weight: 500;
          color: rgba(221,238,255,0.65);
          text-align: left; cursor: pointer;
          padding: 10px 0;
          border-bottom: 1px solid rgba(123,191,222,0.08);
          transition: color 0.2s;
        }
        .mobile-nav-btn:hover, .mobile-nav-btn.active { color: #7BBFDE; }

        .scroll-progress {
          position: fixed;
          top: 60px; left: 0;
          height: 2px;
          background: linear-gradient(90deg, #7BBFDE, #FF6B9D);
          z-index: 51;
          transition: width 0.1s linear;
        }
      `}</style>

      {/* Scroll progress bar */}
      <div
        className="scroll-progress"
        style={{
          width: `${scrolled ? Math.min(
            ((window.scrollY) / (document.documentElement.scrollHeight - window.innerHeight)) * 100,
            100
          ) : 0}%`,
        }}
      />

      <nav
        className="fixed top-0 left-0 right-0 z-50 h-[60px] flex items-center px-[5%] transition-all duration-300"
        style={{
          background: scrolled
            ? "rgba(6,15,32,0.95)"
            : "linear-gradient(180deg, rgba(10,10,20,0.75) 0%, rgba(10,10,20,0.0) 100%)",
          backdropFilter: scrolled ? "blur(12px)" : "none",
          borderBottom: scrolled ? "1px solid rgba(123,191,222,0.1)" : "none",
        }}
      >
        <div className="relative w-full max-w-6xl mx-auto flex items-center gap-6">

          {/* Logo */}
          <img
            src={logo}
            alt="Dihi Fatima"
            className="w-auto object-contain cursor-pointer flex-shrink-0 hover:opacity-90 transition-opacity"
            style={{ height: "60px" }}
            onClick={() => scrollTo("hero")}
          />

          {/* Nav links — desktop */}
          <ul className="hidden md:flex flex-1 justify-center gap-1 list-none m-0 p-0">
            {NAV_LINKS.map(([label, id]) => {
              const isActive = active === id && isHomePage;
              return (
                <li key={id}>
                  <button
                    onClick={() => scrollTo(id)}
                    className={`nav-link-btn ${isActive ? "active" : ""}`}
                    style={{
                      color: isActive ? "#DDEEFF" : "rgba(221,238,255,0.6)",
                    }}
                  >
                    {label}
                  </button>
                </li>
              );
            })}
          </ul>

          {/* Social icons — desktop */}
          <div className="hidden md:flex items-center gap-2 flex-shrink-0">
            {SOCIALS.map(({ href, icon, label }) => (
              <a
                key={label}
                href={href}
                target="_blank"
                rel="noopener noreferrer"
                className="nav-social"
                title={label}
                dangerouslySetInnerHTML={{ __html: icon }}
              />
            ))}
          </div>

          {/* Hamburger — mobile */}
          <button
            className={`hamburger ${menuOpen ? "open" : ""} md:hidden ml-auto flex flex-col gap-[5px] bg-transparent border-none cursor-pointer p-1`}
            onClick={() => setMenuOpen((o) => !o)}
            aria-label="Menu"
          >
            <span /><span /><span />
          </button>
        </div>
      </nav>

      {/* Mobile menu */}
      <div className={`mobile-menu ${menuOpen ? "open" : ""}`}>
        {NAV_LINKS.map(([label, id]) => (
          <button
            key={id}
            className={`mobile-nav-btn ${active === id ? "active" : ""}`}
            onClick={() => scrollTo(id)}
          >
            {label}
          </button>
        ))}
        <div style={{ display: "flex", gap: "10px", marginTop: "12px" }}>
          {SOCIALS.map(({ href, icon, label }) => (
            <a
              key={label}
              href={href}
              target="_blank"
              rel="noopener noreferrer"
              className="nav-social"
              dangerouslySetInnerHTML={{ __html: icon }}
            />
          ))}
        </div>
      </div>
    </>
  );
}
```

src/components/ProjectCard.jsx
```
import { useState } from "react";
import { useNavigate } from "react-router-dom";
import { motion } from "framer-motion";

export default function ProjectCard({
  slug,
  image, cat, title, desc,
  techs = [], status = "done",
  link = "#",
  github = "#",
  fit = "cover",
  privateRepo = false,
  index = 0,
}) {
  const hasGithub = github && github !== "#";
  const hasLink   = link && link !== "#";
  const [imgError, setImgError] = useState(false);
  const navigate = useNavigate();

  const MAX_TECHS    = 4;
  const visibleTechs = techs.slice(0, MAX_TECHS);
  const extraCount   = techs.length - MAX_TECHS;

  return (
    <motion.div
      initial={{ opacity: 0, y: 32 }}
      whileInView={{ opacity: 1, y: 0 }}
      viewport={{ once: true, margin: "-60px" }}
      transition={{ duration: 0.6, ease: [0.22, 1, 0.36, 1], delay: index * 0.08 }}
      whileHover={{ y: -6, transition: { duration: 0.25 } }}
      style={{
        display: "flex", flexDirection: "column",
        borderRadius: "18px", overflow: "hidden",
        background: "#fff",
        border: "1.5px solid #e8edf5",
        boxShadow: "0 4px 20px rgba(6,15,32,0.07)",
        cursor: "pointer",
      }}
    >
      {/* ── Image ── */}
      <div
        style={{ position: "relative", height: "210px", background: "#DDEEFF", overflow: "hidden" }}
        onClick={() => slug && navigate(`/projects/${slug}`)}
      >
        {!imgError ? (
          <motion.img
            src={image}
            alt={title}
            onError={() => setImgError(true)}
            whileHover={{ scale: 1.06 }}
            transition={{ duration: 0.5 }}
            style={{
              width: "100%", height: "100%",
              objectFit: fit, objectPosition: "top center",
              padding: fit === "contain" ? "14px" : 0,
              boxSizing: "border-box",
            }}
          />
        ) : (
          <div style={{
            width: "100%", height: "100%",
            display: "flex", alignItems: "center", justifyContent: "center",
          }}>
            <span style={{ fontSize: "3rem", fontWeight: 900, color: "rgba(123,191,222,0.3)" }}>
              {title.slice(0, 2).toUpperCase()}
            </span>
          </div>
        )}

        {/* Gradient overlay */}
        <div style={{
          position: "absolute", inset: 0,
          background: "linear-gradient(to top, rgba(6,15,32,0.15) 0%, transparent 40%)",
          pointerEvents: "none",
        }} />

        {/* Status badge */}
        <div style={{ position: "absolute", top: "12px", right: "12px" }}>
          <span style={{
            display: "flex", alignItems: "center", gap: "5px",
            fontSize: "0.65rem", fontWeight: 800,
            padding: "5px 11px", borderRadius: "8px",
            letterSpacing: "0.06em",
            boxShadow: "0 2px 8px rgba(6,15,32,0.15)",
            ...(status === "done"
              ? { background: "#ffffff", color: "#15803d", border: "1px solid #86efac" }
              : { background: "#ffffff", color: "#e0457b", border: "1px solid #FFB3CF" }
            ),
          }}>
            <svg width="8" height="8" viewBox="0 0 24 24" fill="currentColor">
              {status === "done" ? (
                <path d="M22 11.08V12a10 10 0 11-5.93-9.14M22 4L12 14.01l-3-3"/>
              ) : (
                <><circle cx="12" cy="12" r="10"/><polyline points="12 6 12 12 16 14"/></>
              )}
            </svg>
            {status === "done" ? "TERMINÉ" : "EN COURS"}
          </span>
        </div>

        {/* Category badge */}
        <div style={{ position: "absolute", top: "12px", left: "12px" }}>
          <span style={{
            fontSize: "0.62rem", fontWeight: 700,
            padding: "4px 10px", borderRadius: "6px",
            background: "rgba(6,15,32,0.7)",
            color: "#7BBFDE",
            backdropFilter: "blur(4px)",
            border: "1px solid rgba(123,191,222,0.3)",
            letterSpacing: "0.05em",
            textTransform: "uppercase",
          }}>
            {cat}
          </span>
        </div>
      </div>

      {/* ── Body ── */}
      <div style={{
        display: "flex", flexDirection: "column", flex: 1,
        padding: "20px 20px 18px",
      }}>
        <h3 style={{
          fontSize: "0.98rem", fontWeight: 800,
          color: "#060F20",
          letterSpacing: "0.01em", lineHeight: "1.35",
          marginBottom: "10px",
          display: "-webkit-box", WebkitLineClamp: 2, WebkitBoxOrient: "vertical", overflow: "hidden",
        }}>
          {title}
        </h3>

        <p
          title={desc}
          style={{
            fontSize: "0.81rem", color: "#3d516b",
            lineHeight: "1.7", marginBottom: "16px", flex: 1,
            display: "-webkit-box", WebkitLineClamp: 3, WebkitBoxOrient: "vertical", overflow: "hidden",
          }}
        >
          {desc}
        </p>

        {/* Tech badges */}
        <div style={{ display: "flex", flexWrap: "wrap", gap: "6px", marginBottom: "18px" }}>
          {visibleTechs.map((t) => (
            <span key={t} style={{
              fontSize: "0.65rem", fontWeight: 700,
              padding: "3px 10px", borderRadius: "6px",
              background: "#f0f7ff", color: "#060F20",
              border: "1px solid #DDEEFF",
              textTransform: "uppercase", letterSpacing: "0.05em",
            }}>
              {t}
            </span>
          ))}
          {extraCount > 0 && (
            <span style={{
              fontSize: "0.65rem", fontWeight: 700,
              padding: "3px 10px", borderRadius: "6px",
              background: "#fff0f5", color: "#FF6B9D",
              border: "1px solid #FFB3CF",
            }}>
              +{extraCount}
            </span>
          )}
        </div>

        {/* ── Buttons ── */}
        <div style={{ display: "grid", gridTemplateColumns: slug ? "1fr 1fr 1fr" : "1fr 1fr", gap: "8px" }}>

          {/* Voir les détails */}
          {slug && (
            <button
              onClick={() => navigate(`/projects/${slug}`)}
              style={{
                display: "flex", alignItems: "center", justifyContent: "center", gap: "5px",
                padding: "10px 0", borderRadius: "10px",
                fontSize: "0.72rem", fontWeight: 700,
                background: "linear-gradient(135deg, #7BBFDE, #5aa8cc)",
                color: "#fff",
                border: "none",
                cursor: "pointer",
                letterSpacing: "0.03em",
                transition: "opacity 0.2s, transform 0.2s",
              }}
              onMouseEnter={(e) => { e.currentTarget.style.opacity = "0.9"; e.currentTarget.style.transform = "translateY(-2px)"; }}
              onMouseLeave={(e) => { e.currentTarget.style.opacity = "1"; e.currentTarget.style.transform = "translateY(0)"; }}
            >
              <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2.5">
                <circle cx="11" cy="11" r="8"/><path d="m21 21-4.35-4.35"/>
              </svg>
              Détails
            </button>
          )}

          {/* GitHub */}
          <a
            href={hasGithub ? github : undefined}
            target="_blank"
            rel="noopener noreferrer"
            aria-disabled={!hasGithub}
            title={hasGithub ? "Voir le code sur GitHub" : privateRepo ? "Dépôt privé" : "Code non public"}
            style={{
              display: "flex", alignItems: "center", justifyContent: "center", gap: "5px",
              padding: "10px 0", borderRadius: "10px",
              fontSize: "0.72rem", fontWeight: 700,
              background: "#111827", color: "#fff",
              textDecoration: "none", letterSpacing: "0.03em",
              border: "1.5px solid #1f2937",
              transition: "background 0.2s, transform 0.2s",
              opacity: hasGithub ? 1 : 0.4,
              cursor: hasGithub ? "pointer" : "not-allowed",
            }}
            onMouseEnter={(e) => {
              if (!hasGithub) return;
              e.currentTarget.style.background = "#1f2937";
              e.currentTarget.style.transform = "translateY(-2px)";
            }}
            onMouseLeave={(e) => {
              e.currentTarget.style.background = "#111827";
              e.currentTarget.style.transform = "translateY(0)";
            }}
          >
            <svg width="13" height="13" viewBox="0 0 24 24" fill="currentColor">
              <path d="M12 0C5.374 0 0 5.373 0 12c0 5.302 3.438 9.8 8.207 11.387.599.111.793-.261.793-.577v-2.234c-3.338.726-4.033-1.416-4.033-1.416-.546-1.387-1.333-1.756-1.333-1.756-1.089-.745.083-.729.083-.729 1.205.084 1.839 1.237 1.839 1.237 1.07 1.834 2.807 1.304 3.492.997.107-.775.418-1.305.762-1.604-2.665-.305-5.467-1.334-5.467-5.931 0-1.311.469-2.381 1.236-3.221-.124-.303-.535-1.524.117-3.176 0 0 1.008-.322 3.301 1.23A11.509 11.509 0 0112 5.803c1.02.005 2.047.138 3.006.404 2.291-1.552 3.297-1.23 3.297-1.23.653 1.653.242 2.874.118 3.176.77.84 1.235 1.911 1.235 3.221 0 4.609-2.807 5.624-5.479 5.921.43.372.823 1.102.823 2.222v3.293c0 .319.192.694.801.576C20.566 21.797 24 17.3 24 12c0-6.627-5.373-12-12-12z"/>
            </svg>
            GitHub
          </a>

          {/* Live Demo */}
          <a
            href={hasLink ? link : undefined}
            target="_blank"
            rel="noopener noreferrer"
            aria-disabled={!hasLink}
            title={hasLink ? "Voir la démo" : "Démo non disponible"}
            style={{
              display: "flex", alignItems: "center", justifyContent: "center", gap: "5px",
              padding: "10px 0", borderRadius: "10px",
              fontSize: "0.72rem", fontWeight: 700,
              background: "transparent", color: "#2f7fa6",
              textDecoration: "none", letterSpacing: "0.03em",
              border: "1.5px solid #7BBFDE",
              transition: "background 0.2s, color 0.2s, transform 0.2s",
              opacity: hasLink ? 1 : 0.4,
              cursor: hasLink ? "pointer" : "not-allowed",
            }}
            onMouseEnter={(e) => {
              if (!hasLink) return;
              e.currentTarget.style.background = "#7BBFDE";
              e.currentTarget.style.color = "#060F20";
              e.currentTarget.style.transform = "translateY(-2px)";
            }}
            onMouseLeave={(e) => {
              e.currentTarget.style.background = "transparent";
              e.currentTarget.style.color = "#2f7fa6";
              e.currentTarget.style.transform = "translateY(0)";
            }}
          >
            <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2.2">
              <path d="M18 13v6a2 2 0 01-2 2H5a2 2 0 01-2-2V8a2 2 0 012-2h6"/>
              <polyline points="15 3 21 3 21 9"/><line x1="10" y1="14" x2="21" y2="3"/>
            </svg>
            Démo
          </a>
        </div>
      </div>
    </motion.div>
  );
}
```

src/components/Projects.jsx
```
import { useState } from "react";
import { motion, AnimatePresence } from "framer-motion";
import ProjectCard from "./ProjectCard";
import SectionTitle from "./SectionTitle";
import { PROJECTS } from "../data/Data";

const FILTERS = [
  { label: "Tous", value: "Tous" },
  { label: "Stage", value: "stage" },
  { label: "Mobile & IA", value: "mobile" },
  { label: "Web", value: "web" },
  { label: "Data Science", value: "data" },
];

function matchFilter(project, filter) {
  if (filter === "Tous") return true;
  const cat = project.cat.toLowerCase();
  if (filter === "stage") return cat.includes("stage") || cat.includes("fin d'études");
  if (filter === "mobile") return cat.includes("mobile");
  if (filter === "web") return cat.includes("web") || cat.includes("collaborative");
  if (filter === "data") return cat.includes("ia") || cat.includes("données");
  return true;
}

export default function Projects() {
  const [activeFilter, setActiveFilter] = useState("Tous");

  const filtered = PROJECTS.filter((p) => matchFilter(p, activeFilter));

  return (
    <>
      <style>{`
        .filter-pill {
          padding: 7px 20px;
          border-radius: 999px;
          font-size: 0.78rem;
          font-weight: 700;
          letter-spacing: 0.04em;
          border: 1.5px solid #e8edf5;
          background: #fff;
          color: #4b6180;
          cursor: pointer;
          transition: all 0.22s cubic-bezier(0.4,0,0.2,1);
        }
        .filter-pill:hover { border-color: #7BBFDE; color: #7BBFDE; }
        .filter-pill.active {
          background: #7BBFDE;
          color: #fff;
          border-color: #7BBFDE;
          box-shadow: 0 4px 14px rgba(123,191,222,0.35);
        }
      `}</style>

      <section id="projects" style={{ background: "#f4f6f9", padding: "100px 0 96px" }}>
        <div style={{ maxWidth: "1140px", margin: "0 auto", padding: "0 5%" }}>

          <SectionTitle label="PROJETS" />

          {/* Filters */}
          <div style={{ display: "flex", justifyContent: "center", flexWrap: "wrap", gap: "8px", marginBottom: "48px" }}>
            {FILTERS.map((f) => (
              <button
                key={f.value}
                onClick={() => setActiveFilter(f.value)}
                className={`filter-pill ${activeFilter === f.value ? "active" : ""}`}
              >
                {f.label}
              </button>
            ))}
          </div>

          {/* Counter */}
          <div style={{ display: "flex", justifyContent: "flex-end", marginBottom: "24px" }}>
            <span style={{ fontSize: "0.78rem", color: "#7BBFDE", fontWeight: 600 }}>
              {filtered.length} projet{filtered.length > 1 ? "s" : ""}
            </span>
          </div>

          {/* Grid */}
          <div style={{
            display: "grid",
            gridTemplateColumns: "repeat(auto-fill, minmax(310px, 1fr))",
            gap: "24px",
          }}>
            <AnimatePresence mode="popLayout">
              {filtered.map((project, i) => (
                <ProjectCard key={project.slug || project.title} {...project} index={i} />
              ))}
            </AnimatePresence>
          </div>

          {filtered.length === 0 && (
            <motion.div
              initial={{ opacity: 0 }}
              animate={{ opacity: 1 }}
              style={{ textAlign: "center", padding: "80px 0" }}
            >
              <p style={{ fontSize: "0.88rem", color: "#7BBFDE" }}>
                Aucun projet dans cette catégorie.
              </p>
            </motion.div>
          )}
        </div>
      </section>
    </>
  );
}
```

src/components/ScrollToTop.jsx
```
import { useEffect } from "react";
import { useLocation } from "react-router-dom";

export default function ScrollToTop() {
  const { pathname } = useLocation();
  useEffect(() => {
    window.scrollTo({ top: 0, behavior: "instant" });
  }, [pathname]);
  return null;
}
```

src/components/SectionTitle.jsx
```
import { useState, useEffect, useRef } from "react";

export default function SectionTitle({ label }) {
  const [displayed, setDisplayed] = useState("");
  const [done, setDone]           = useState(false);
  const [visible, setVisible]     = useState(false);
  const ref                       = useRef(null);

  // Observe quand le titre entre dans le viewport
  useEffect(() => {
    const observer = new IntersectionObserver(
      ([entry]) => {
        if (entry.isIntersecting) {
          setVisible(true);
        } else {
          // Reset quand on quitte la section — relance au prochain scroll
          setVisible(false);
          setDisplayed("");
          setDone(false);
        }
      },
      { threshold: 0.5 }
    );
    if (ref.current) observer.observe(ref.current);
    return () => observer.disconnect();
  }, []);

  // Lance le typewriter quand visible
  useEffect(() => {
    if (!visible) return;
    setDisplayed("");
    setDone(false);
    let i = 0;
    const interval = setInterval(() => {
      i++;
      setDisplayed(label.slice(0, i));
      if (i >= label.length) {
        clearInterval(interval);
        setDone(true);
      }
    }, 70);
    return () => clearInterval(interval);
  }, [visible, label]);

  return (
    <div ref={ref} style={{ textAlign: "center", marginBottom: "60px" }}>

      <div style={{
        display: "inline-flex",
        alignItems: "center",
        fontSize: "clamp(1.4rem, 3vw, 2rem)",
        fontWeight: "900",
        letterSpacing: "0.05em",
        textTransform: "uppercase",
      }}>
        <span style={{ color: "var(--color-pink-clair)" }}>&lt;</span>
        <span style={{ color: "var(--color-Rose-vi)" }}>{displayed}</span>
        <span style={{
          display: "inline-block",
          width: "2px",
          height: "1.1em",
          background: "#7BBFDE",
          marginLeft: "3px",
          verticalAlign: "middle",
          animation: done ? "none" : "blink-cur 0.7s step-end infinite",
          opacity: done ? 0 : 1,
          transition: "opacity 0.4s 0.6s",
        }} />
        <span style={{ color: "var(--color-pink-clair)" }}>/&gt;</span>
      </div>

      <style>{`
        @keyframes blink-cur {
          0%, 100% { opacity: 1; }
          50%       { opacity: 0; }
        }
      `}</style>

      <div style={{
        width: "48px", height: "3px",
        background: "linear-gradient(90deg, #7BBFDE, #FF6B9D)",
        borderRadius: "2px",
        margin: "12px auto 0",
      }} />

    </div>
  );
}
```

src/components/Skills.jsx
```
import { motion } from "framer-motion";
import SectionTitle from "./SectionTitle";

const D = "https://cdn.jsdelivr.net/gh/devicons/devicon/icons";
const SI = "https://cdn.simpleicons.org";

const SKILL_CATEGORIES = [
  {
    title: "Frontend",
    color: "#7BBFDE",
    icon: "🖥️",
    skills: [
      { name: "React",        icon: `${D}/react/react-original.svg` },
      { name: "Next.js",      icon: `${D}/nextjs/nextjs-original.svg` },
      { name: "React Native", icon: `${D}/react/react-original.svg` },
      { name: "Angular",      icon: `${D}/angularjs/angularjs-original.svg` },
      { name: "Vue.js",       icon: `${D}/vuejs/vuejs-original.svg` },
      { name: "TypeScript",   icon: `${D}/typescript/typescript-original.svg` },
      { name: "JavaScript",   icon: `${D}/javascript/javascript-original.svg` },
      { name: "Tailwind CSS", icon: `${D}/tailwindcss/tailwindcss-plain.svg` },
      { name: "HTML5",        icon: `${D}/html5/html5-original.svg` },
      { name: "CSS3",         icon: `${D}/css3/css3-original.svg` },
    ],
  },
  {
    title: "Backend & Architecture",
    color: "#FF6B9D",
    icon: "⚙️",
    skills: [
      { name: "Java",             icon: `${D}/java/java-original.svg` },
      { name: "Spring Boot",      icon: `${D}/spring/spring-original.svg` },
      { name: "Spring Security",  icon: `${D}/spring/spring-original.svg` },
      { name: "Spring Cloud",     icon: `${D}/spring/spring-original.svg` },
      { name: "Microservices",    icon: `${D}/apachekafka/apachekafka-original.svg` },
      { name: "REST API",         icon: null },
      { name: "JWT",              icon: `${SI}/jsonwebtokens/ffffff` },
      { name: "RabbitMQ",         icon: `${D}/rabbitmq/rabbitmq-original.svg` },
      { name: "Python",           icon: `${D}/python/python-original.svg` },
    ],
  },
  {
    title: "Bases de données",
    color: "#7BBFDE",
    icon: "🗄️",
    skills: [
      { name: "MySQL",       icon: `${D}/mysql/mysql-original.svg` },
      { name: "PostgreSQL",  icon: `${D}/postgresql/postgresql-original.svg` },
      { name: "MongoDB",     icon: `${D}/mongodb/mongodb-original.svg` },
      { name: "Redis",       icon: `${D}/redis/redis-original.svg` },
      { name: "SQL Server",  icon: `${D}/microsoftsqlserver/microsoftsqlserver-plain.svg` },
    ],
  },
  {
    title: "DevOps & Cloud",
    color: "#FFB3CF",
    icon: "🚀",
    skills: [
      { name: "Docker",          icon: `${D}/docker/docker-original.svg` },
      { name: "Kubernetes",      icon: `${D}/kubernetes/kubernetes-plain.svg` },
      { name: "Jenkins",         icon: `${D}/jenkins/jenkins-original.svg` },
      { name: "GitHub Actions",  icon: `${SI}/githubactions/ffffff` },
      { name: "SonarQube",       icon: `${D}/sonarqube/sonarqube-original.svg` },
      { name: "Grafana",         icon: `${D}/grafana/grafana-original.svg` },
      { name: "Prometheus",      icon: `${D}/prometheus/prometheus-original.svg` },
      { name: "CI/CD",           icon: null },
      { name: "Firebase",        icon: `${D}/firebase/firebase-plain.svg` },
    ],
  },
  {
    title: "IA & Data Science",
    color: "#c084fc",
    icon: "🤖",
    skills: [
      { name: "Machine Learning", icon: null },
      { name: "Deep Learning",    icon: null },
      { name: "Data Mining",      icon: null },
      { name: "TensorFlow",       icon: `${D}/tensorflow/tensorflow-original.svg` },
      { name: "Keras",            icon: `${D}/keras/keras-original.svg` },
      { name: "Pandas",           icon: `${D}/pandas/pandas-original.svg` },
      { name: "NumPy",            icon: `${D}/numpy/numpy-original.svg` },
      { name: "Matplotlib",       icon: `${D}/matplotlib/matplotlib-original.svg` },
    ],
  },
  {
    title: "Outils & Méthodes",
    color: "#34d399",
    icon: "🛠️",
    skills: [
      { name: "Git",          icon: `${D}/git/git-original.svg` },
      { name: "GitHub",       icon: `${D}/github/github-original.svg` },
      { name: "Postman",      icon: `${D}/postman/postman-original.svg` },
      { name: "Figma",        icon: `${D}/figma/figma-original.svg` },
      { name: "Jira",         icon: `${D}/jira/jira-original.svg` },
      { name: "Swagger",      icon: `${SI}/swagger/ffffff` },
      { name: "Maven",        icon: `${D}/maven/maven-original.svg` },
      { name: "IntelliJ",     icon: `${D}/intellij/intellij-original.svg` },
      { name: "VS Code",      icon: `${D}/vscode/vscode-original.svg` },
    ],
  },
  {
    title: "Modélisation & Méthodes",
    color: "#fb923c",
    icon: "📐",
    skills: [
      { name: "UML",         icon: null },
      { name: "Merise",      icon: null },
      { name: "Agile/Scrum", icon: null },
      { name: "Design Patterns", icon: null },
      { name: "MVC",         icon: null },
    ],
  },
];

function SkillPill({ name, icon, index, color }) {
  return (
    <motion.div
      initial={{ opacity: 0, y: 10 }}
      whileInView={{ opacity: 1, y: 0 }}
      viewport={{ once: true }}
      transition={{ delay: index * 0.03, duration: 0.4 }}
      style={{
        display: "inline-flex", alignItems: "center", gap: "8px",
        padding: "7px 14px", borderRadius: "999px",
        border: "1px solid rgba(123,191,222,0.2)",
        background: "rgba(221,238,255,0.04)",
        cursor: "default", whiteSpace: "nowrap",
        transition: "background 0.2s, border-color 0.2s, transform 0.2s",
      }}
      whileHover={{ y: -2, transition: { duration: 0.15 } }}
      onMouseEnter={(e) => {
        e.currentTarget.style.background = "rgba(123,191,222,0.12)";
        e.currentTarget.style.borderColor = "rgba(123,191,222,0.5)";
      }}
      onMouseLeave={(e) => {
        e.currentTarget.style.background = "rgba(221,238,255,0.04)";
        e.currentTarget.style.borderColor = "rgba(123,191,222,0.2)";
      }}
    >
      {icon ? (
        <img
          src={icon}
          alt={name}
          style={{ width: "17px", height: "17px", objectFit: "contain", filter: "brightness(1.1)" }}
          onError={(e) => { e.target.style.display = "none"; }}
        />
      ) : (
        <span style={{
          width: "7px", height: "7px", borderRadius: "50%",
          background: color || "#7BBFDE",
          display: "inline-block", flexShrink: 0,
        }} />
      )}
      <span style={{
        fontSize: "0.78rem", fontWeight: 500,
        color: "rgba(221,238,255,0.8)",
        fontFamily: "'Courier New', monospace",
        letterSpacing: "0.02em",
      }}>
        {name}
      </span>
    </motion.div>
  );
}

export default function Skills() {
  let cumulativeIndex = 0;

  return (
    <section id="skills" style={{ background: "#060F20", padding: "100px 0 96px" }}>
      <div style={{ maxWidth: "1100px", margin: "0 auto", padding: "0 5%" }}>

        <SectionTitle label="COMPÉTENCES" />

        <div style={{
          display: "grid",
          gridTemplateColumns: "repeat(auto-fit, minmax(290px, 1fr))",
          gap: "20px",
        }}>
          {SKILL_CATEGORIES.map((category) => {
            const start = cumulativeIndex;
            cumulativeIndex += category.skills.length;
            return (
              <motion.div
                key={category.title}
                initial={{ opacity: 0, y: 30 }}
                whileInView={{ opacity: 1, y: 0 }}
                viewport={{ once: true, margin: "-40px" }}
                transition={{ duration: 0.6, ease: [0.22, 1, 0.36, 1] }}
                style={{
                  background: "rgba(221,238,255,0.03)",
                  border: "1px solid rgba(123,191,222,0.14)",
                  borderRadius: "16px",
                  padding: "26px 22px",
                  transition: "border-color 0.2s, background 0.2s",
                }}
                whileHover={{ borderColor: "rgba(123,191,222,0.3)", transition: { duration: 0.2 } }}
              >
                {/* Header */}
                <div style={{ marginBottom: "18px" }}>
                  <div style={{ display: "flex", alignItems: "center", gap: "8px", marginBottom: "10px" }}>
                    <span style={{ fontSize: "1rem" }}>{category.icon}</span>
                    <div style={{
                      width: "3px", height: "14px", borderRadius: "2px",
                      background: category.color || "#7BBFDE", flexShrink: 0,
                    }} />
                    <h3 style={{
                      fontSize: "0.85rem", fontWeight: 700,
                      color: category.color || "rgba(221,238,255,0.75)",
                      margin: 0, letterSpacing: "0.04em",
                    }}>
                      {category.title}
                    </h3>
                    {/* Compteur */}
                    <span style={{
                      marginLeft: "auto",
                      fontSize: "0.65rem", fontWeight: 700,
                      color: "rgba(221,238,255,0.3)",
                    }}>
                      {category.skills.length}
                    </span>
                  </div>
                  <div style={{
                    height: "1px",
                    background: `linear-gradient(90deg, ${category.color || "#7BBFDE"}55, transparent)`,
                  }} />
                </div>

                {/* Pills */}
                <div style={{ display: "flex", flexWrap: "wrap", gap: "8px" }}>
                  {category.skills.map((skill, i) => (
                    <SkillPill
                      key={skill.name}
                      name={skill.name}
                      icon={skill.icon}
                      index={start + i}
                      color={category.color}
                    />
                  ))}
                </div>
              </motion.div>
            );
          })}
        </div>

      </div>
    </section>
  );
}
```

src/data/Data.js
```
// ─── IMPORTS ──────────────────────────────────────────────────────────────────
import smartflowImg from "../assets/smartflow-preview.png";
import inveneoProjectImg from "../assets/inveneoProjectImg.png";
import adminproProjectimg from "../assets/adminproProjectimg.png";
import projetAnalyseDeDonneImg from "../assets/projetAnalyseDeDonneImg.png";
import ITCommunityIMG from "../assets/ITCommunityIMG.png";

// ─── EXPERIENCE ────────────────────────────────────────────────────────────────
export const EXPERIENCE = [
  {
    date: "Juillet 2026 – Août 2026",
    title: "Développeuse Full Stack Mobile – Stage PFA",
    entreprise: "Inveneo, Marrakech",
    logo: null,
    sujet:
      "Conception et développement d'une application mobile de supervision DevOps centralisée, permettant le suivi en temps réel des pipelines CI/CD via des connecteurs GitHub, Jenkins et SonarQube.",
    missions: [
      "Intégration des connecteurs GitHub, Jenkins et SonarQube : authentification OAuth, mesures de qualité par commit, association commit → build.",
      "Suivi en temps réel des pipelines CI/CD depuis l'application mobile.",
      "Mise en place de notifications en temps réel (webhook et push mobile) avec Firebase Cloud Messaging.",
      "Développement d'écrans Pipelines et Home personnalisables.",
    ],
    techs: [
      "Spring Boot",
      "JPA/Hibernate",
      "React Native",
      "Expo",
      "GitHub/Jenkins/SonarQube API",
      "Firebase Cloud Messaging",
      "REST API",
    ],
  },
  {
    date: "Avril 2025 – Juin 2025",
    title: "Développeuse Full Stack Web – Stage PFE",
    entreprise: "Adminpro Advisors Solutions, Marrakech",
    logo: null,
    sujet:
      "Conception et développement d'un site web full stack visant à digitaliser les services d'accompagnement et de conseil de l'entreprise.",
    missions: [
      "Conception de l'architecture full stack (Next.js / Spring Boot / PostgreSQL) avec API REST et modélisation UML.",
      "Mise en place de la sécurité : authentification JWT, OAuth2 Google, activation de compte par email, réinitialisation de mot de passe sécurisée (BCrypt).",
      "Développement du tableau de bord administrateur : gestion des clients, demandes de services, articles, FAQ, témoignages, RDV et admins secondaires (RBAC).",
      "Développement de l'espace client : inscription multi-étapes, prise de RDV avec calendrier et créneaux dynamiques, génération automatique de reçu PDF.",
      "Déploiement de l'application en production : adminproadvisorssolutions.com",
      "Rédaction de la documentation complète, gestion de projet en méthodologie Agile Scrum (Trello + Gantt).",
    ],
    techs: [
      "Spring Framework",
      "Next.js",
      "TailwindCSS",
      "PostgreSQL",
      "JWT",
      "OAuth2 Google",
      "REST API",
      "Git/GitHub",
      "Agile/Scrum",
    ],
    link: "https://adminproadvisorssolutions.com",
  },
  {
    date: "Février 2026 – Mai 2026",
    title: "Développeuse Full Stack – Système Intelligent de Gestion de Projets et Ressources",
    entreprise: "EMSI Marrakech",
    logo: null,
    sujet:
      "Conception et développement d'une application web full stack modulaire combinant un module IA pour l'analyse automatique des cahiers des charges et l'estimation des coûts, délais et risques via Gemini API — et un module Agile complet avec gestion des rôles et suivi en temps réel.",
    missions: [
      "Scraping de cahiers des charges, génération de prompts et estimation automatique des coûts, délais et risques via Gemini API.",
      "Résilience du service IA avec Resilience4J : Circuit Breaker, Retry et Fallback pour garantir la continuité de service.",
      "Conception d'une architecture full stack modulaire (Next.js / Spring Boot / MySQL) avec API REST sécurisée et authentification JWT.",
      "Développement des fonctionnalités Agile : projets, backlog, sprints, tickets, Kanban — avec RBAC (Administrateur / Chef de projet / Membre d'équipe).",
      "Communication asynchrone via RabbitMQ et navigation optimisée avec pagination côté serveur.",
      "Mise en place de tests de qualité : tests unitaires (JUnit 5 / Mockito) et tests d'intégration, avec analyse de la qualité du code via SonarCloud.",
      "Rédaction de la documentation complète : cahier des charges, charte de projet, maquettes et documentation technique.",
    ],
    techs: [
      "Spring Boot",
      "JPA/Hibernate",
      "Next.js",
      "MySQL",
      "Gemini API",
      "Web Scraping",
      "RabbitMQ",
      "Resilience4J",
      "JWT",
      "REST API",
      "JUnit 5",
      "Mockito",
      "SonarCloud",
      "Agile/Scrum",
    ],
  },
];

// ─── EDUCATION ────────────────────────────────────────────────────────────────
export const EDUCATION = [
  { date: "2025 - 2027", title: "Ingénierie Développement Digital & SI (2DSI)", org: "EMSI Marrakech" },
  { date: "2024 - 2025", title: "Licence Systèmes Informatiques Répartis (SIR)", org: "Faculté des Sciences et Techniques · Marrakech" },
  { date: "2021 - 2024", title: "DEUST", org: "Faculté des Sciences et Techniques · Marrakech" },
  { date: "2020 - 2021", title: "Baccalauréat Sciences Physiques", org: "Lycée Youssef Ben Tachafine · Tinghir" },
];

// ─── PROJECTS ─────────────────────────────────────────────────────────────────
export const PROJECTS = [
  {
    slug: "inveneo-devops",
    image: inveneoProjectImg,
    cat: "Stage PFA · DevOps & Mobile",
    title: "Application Mobile de Supervision DevOps",
    desc: "Application mobile de supervision DevOps centralisée pour le suivi en temps réel des pipelines CI/CD via des connecteurs GitHub, Jenkins et SonarQube, avec notifications push en temps réel et écrans personnalisables.",
    techs: ["Spring Boot", "JPA/Hibernate", "React Native", "Expo", "Jenkins", "SonarQube", "Firebase Cloud Messaging", "REST API"],
    status: "done",
    github: "#",
    link: "https://lnkd.in/p/ehVkuWTk",
    // ── Détails ─────────────────────────────────────────────────
    type: "Stage PFA",
    periode: "Juillet 2026 – Août 2026",
    entreprise: "Inveneo, Marrakech",
    description_longue: "Application mobile de supervision DevOps centralisée développée lors d'un stage PFA chez Inveneo. Elle permet aux équipes de développement de suivre en temps réel l'état de leurs pipelines CI/CD, la qualité de leur code et les notifications d'événements critiques — directement depuis leur smartphone.",
    problematique: "Les équipes DevOps chez Inveneo manquaient d'un outil mobile centralisé pour surveiller leurs pipelines CI/CD. Ils devaient alterner entre plusieurs interfaces web (GitHub, Jenkins, SonarQube) pour obtenir une vue d'ensemble, ce qui ralentissait la détection des erreurs.",
    solution: "Développement d'une application mobile React Native/Expo avec un backend Spring Boot centralisant les données de GitHub, Jenkins et SonarQube via leurs APIs respectives. Les développeurs reçoivent des notifications push Firebase en temps réel lors d'échecs de build ou de dégradation de la qualité de code.",
    fonctionnalites: [
      {
        titre: "Supervision CI/CD en temps réel",
        desc: "Suivi de l'état des pipelines GitHub Actions et Jenkins directement depuis l'application mobile, avec indicateurs visuels clairs (succès, échec, en cours)."
      },
      {
        titre: "Connecteurs multi-outils",
        desc: "Intégration des APIs GitHub, Jenkins et SonarQube avec authentification OAuth pour chaque outil. Association commit → build → qualité de code."
      },
      {
        titre: "Notifications push Firebase",
        desc: "Système de notifications en temps réel via webhooks côté serveur et Firebase Cloud Messaging côté mobile, alertant sur les échecs critiques."
      },
      {
        titre: "Écrans personnalisables",
        desc: "Dashboard Home et écran Pipelines configurables selon les préférences de chaque développeur."
      },
      {
        titre: "Métriques de qualité SonarQube",
        desc: "Affichage des mesures de qualité par commit : couverture de tests, bugs, vulnérabilités, code smells."
      },
    ],
    architecture: {
      frontend: "React Native + Expo — interface mobile cross-platform (iOS & Android)",
      backend: "Spring Boot + JPA/Hibernate — API REST centralisatrice des données DevOps",
      database: "Base de données relationnelle pour la persistance des configurations et historiques",
      integrations: "GitHub API, Jenkins API, SonarQube API, Firebase Cloud Messaging",
      auth: "OAuth2 pour l'authentification aux outils tiers, JWT pour l'API interne",
    },
    mes_contributions: [
      "Conception et développement complet du backend Spring Boot (architecture, API REST, intégrations)",
      "Intégration des connecteurs GitHub, Jenkins et SonarQube avec gestion des authentifications OAuth",
      "Implémentation du système de notifications push (webhooks serveur + Firebase Cloud Messaging)",
      "Développement des écrans React Native : Home, Pipelines, Détails de build",
      "Association commit → build → métriques qualité pour une vue unifiée",
      "Tests d'intégration des connecteurs et validation fonctionnelle",
    ],
    difficultes: [
      "Synchronisation des données entre trois APIs hétérogènes avec des modèles de données différents",
      "Gestion de la latence des webhooks et garantie de la fiabilité des notifications en temps réel",
    ],
    gallery: [inveneoProjectImg],
  },
  {
    slug: "adminpro",
    image: adminproProjectimg,
    cat: "Projet de Fin d'Études",
    title: "Gestion des Services d'Accompagnement – Adminpro",
    desc: "Site web complet pour Adminpro Advisors Solutions — interface publique, espace admin interne, gestion des utilisateurs, intégration OAuth2 et chatbot Google. Déployé en production.",
    techs: ["Spring", "Next.js", "Tailwind CSS", "PostgreSQL", "OAuth2", "JWT", "Scrum"],
    status: "done",
    github: "#",
    link: "https://adminproadvisorssolutions.com/",
    // ── Détails ─────────────────────────────────────────────────
    type: "Stage PFE",
    periode: "Avril 2025 – Juin 2025",
    entreprise: "Adminpro Advisors Solutions, Marrakech",
    description_longue: "Projet de Fin d'Études réalisé chez Adminpro Advisors Solutions. Développement d'une plateforme web full stack visant à digitaliser entièrement les services d'accompagnement et de conseil de l'entreprise — de la prise de contact jusqu'à la gestion des rendez-vous et la facturation.",
    problematique: "Adminpro Advisors Solutions gérait ses clients et ses prestations de conseil manuellement (email, téléphone, tableurs). Cette approche limitait leur croissance et ne permettait pas une expérience client professionnelle et fluide.",
    solution: "Développement d'une plateforme web complète avec une interface publique présentant les services, un espace client pour les prises de RDV et le suivi des demandes, et un tableau de bord administrateur complet avec RBAC pour gérer l'ensemble de l'activité.",
    fonctionnalites: [
      {
        titre: "Authentification sécurisée multi-méthodes",
        desc: "Inscription, connexion par email/mot de passe, OAuth2 Google, activation de compte par email et réinitialisation sécurisée de mot de passe (BCrypt + tokens)."
      },
      {
        titre: "Espace client complet",
        desc: "Inscription multi-étapes guidée, prise de rendez-vous avec calendrier dynamique et créneaux en temps réel, suivi de l'état des demandes, génération automatique de reçus PDF."
      },
      {
        titre: "Tableau de bord administrateur",
        desc: "Gestion complète : clients, demandes de services, articles/blog, FAQ, témoignages, rendez-vous, admins secondaires avec RBAC (rôles et permissions granulaires)."
      },
      {
        titre: "Interface publique",
        desc: "Site vitrine présentant les services, avec formulaires de contact, FAQ dynamique et témoignages clients."
      },
      {
        titre: "Génération de documents PDF",
        desc: "Génération automatique de reçus et confirmations de rendez-vous au format PDF."
      },
    ],
    architecture: {
      frontend: "Next.js 14 + Tailwind CSS — SSR et optimisation SEO",
      backend: "Spring Boot (Spring Security, Spring Data JPA) — API REST sécurisée",
      database: "PostgreSQL — modélisation relationnelle complète",
      auth: "JWT + OAuth2 Google + BCrypt — sécurité multi-couches",
      integrations: "JavaMail (emails), iText (PDF), API Google Calendar",
    },
    mes_contributions: [
      "Conception complète de l'architecture full stack (diagrammes UML : cas d'utilisation, classes, séquence)",
      "Mise en place de la sécurité : Spring Security, JWT, OAuth2 Google, BCrypt, activation par email",
      "Développement du tableau de bord administrateur avec RBAC complet",
      "Développement de l'espace client : inscription multi-étapes, prise de RDV, génération PDF",
      "Déploiement en production sur adminproadvisorssolutions.com",
      "Rédaction de la documentation complète et pilotage Agile (Trello + Gantt)",
    ],
    difficultes: [
      "Implémentation du système de créneaux dynamiques en temps réel (conflits de RDV, timezone)",
      "Configuration complexe de Spring Security pour gérer plusieurs méthodes d'authentification simultanément",
    ],
    gallery: [adminproProjectimg],
  },
  {
    slug: "analyse-donnees-cancer",
    image: projetAnalyseDeDonneImg,
    cat: "IA & Analyse de Données",
    title: "Diagnostic du Cancer du Sein – Analyse de Données",
    desc: "Étude de données médicales open-source (Wisconsin Breast Cancer Diagnostic) : 30 caractéristiques morphologiques analysées via des méthodes statistiques avancées (ANOVA, Pearson, ACP) pour identifier les variables liées à la malignité.",
    techs: ["Python", "Pandas", "Scikit-learn", "Matplotlib", "Seaborn", "ACP", "Statistiques"],
    status: "done",
    github: "#",
    link: "https://www.linkedin.com/posts/fatima-dihi-b3b759337_projet-danalyse-de-donn%C3%A9es-diagnostic-activity-7414834136374538240-vWA-",
    // ── Détails ─────────────────────────────────────────────────
    type: "Projet académique",
    periode: "2024 - 2025",
    entreprise: "Faculté des Sciences et Techniques, Marrakech",
    description_longue: "Projet d'analyse de données médicales portant sur le dataset Wisconsin Breast Cancer Diagnostic (UCI). L'objectif était d'explorer et d'analyser 30 caractéristiques morphologiques de cellules tumorales pour identifier les variables statistiquement significatives dans la prédiction de la malignité d'une tumeur.",
    problematique: "Le diagnostic du cancer du sein repose sur l'analyse de caractéristiques cytologiques. Comment identifier, parmi 30 variables morphologiques, celles qui discriminent le mieux les tumeurs bénignes des tumeurs malignes ?",
    solution: "Application d'une démarche statistique rigoureuse en trois étapes : analyse univariée pour décrire chaque variable, analyse bivariée (ANOVA, corrélation de Pearson, détection de multicolinéarité) pour identifier les relations avec la cible, et analyse multivariée (ACP) pour réduire la dimensionnalité.",
    fonctionnalites: [
      {
        titre: "Analyse univariée",
        desc: "Description statistique complète de chaque variable : distribution, quartiles, valeurs aberrantes, visualisations (histogrammes, boxplots)."
      },
      {
        titre: "Analyse bivariée (ANOVA & Pearson)",
        desc: "Tests ANOVA pour évaluer la significativité de chaque variable par rapport au diagnostic. Corrélation de Pearson et détection de multicolinéarité."
      },
      {
        titre: "Analyse en Composantes Principales (ACP)",
        desc: "Réduction de dimensionnalité pour identifier les axes de variance maximale et visualiser la séparabilité des classes bénigne/maligne."
      },
      {
        titre: "Visualisations statistiques",
        desc: "Graphiques professionnels avec Matplotlib et Seaborn : heatmaps de corrélation, biplots ACP, graphiques de dispersion colorés par diagnostic."
      },
    ],
    architecture: {
      frontend: "Jupyter Notebook — rapport interactif avec visualisations intégrées",
      backend: "Python — pipeline d'analyse de données",
      database: "Dataset UCI Wisconsin Breast Cancer Diagnostic (569 observations, 30 variables)",
      integrations: "Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn, SciPy",
      auth: "N/A",
    },
    mes_contributions: [
      "Nettoyage et préparation du dataset (valeurs manquantes, encodage, normalisation)",
      "Réalisation complète des analyses univariée, bivariée et multivariée",
      "Implémentation et interprétation de l'ACP avec Scikit-learn",
      "Production des visualisations statistiques et rédaction des conclusions analytiques",
      "Identification des 10 variables les plus discriminantes pour la phase de modélisation",
    ],
    difficultes: [
      "Interprétation des résultats de l'ACP et choix du nombre optimal de composantes",
      "Gestion de la multicolinéarité entre variables morphologiques fortement corrélées",
    ],
    gallery: [projetAnalyseDeDonneImg],
  },
  {
    slug: "itcommunity",
    image: ITCommunityIMG,
    cat: "Application Web Collaborative",
    title: "ITCommunity Platform",
    desc: "Application web pour la gestion et le partage de connaissances entre membres d'une communauté IT, avec système de rôles et espace de discussion.",
    techs: ["ASP.NET", "SQL Server", "Next.js"],
    status: "done",
    github: "https://github.com/dihifatima/projet_ITCommunity",
    link: "https://www.linkedin.com/posts/fatima-dihi-b3b759337_itcommunity-aspnet-nextjs-activity-7410441432534097920-6aHl",
    // ── Détails ─────────────────────────────────────────────────
    type: "Projet académique",
    periode: "2023 - 2024",
    entreprise: "Faculté des Sciences et Techniques, Marrakech",
    description_longue: "Application web collaborative développée pour faciliter le partage de connaissances au sein d'une communauté IT. La plateforme permet aux membres de publier du contenu, d'interagir via des discussions et de gérer leurs ressources selon leur rôle.",
    problematique: "Les communautés IT manquent souvent d'un espace unifié pour partager des connaissances techniques, poser des questions et collaborer. Les outils génériques (forums, réseaux sociaux) ne répondent pas aux besoins spécifiques des développeurs.",
    solution: "Développement d'une plateforme web dédiée avec un système de rôles (admin, modérateur, membre), des espaces de publication et de discussion, et une interface moderne avec Next.js.",
    fonctionnalites: [
      {
        titre: "Système de rôles et permissions",
        desc: "Gestion des membres avec différents niveaux d'accès : administrateur, modérateur et membre. Chaque rôle dispose de permissions spécifiques."
      },
      {
        titre: "Espace de partage de connaissances",
        desc: "Publication d'articles, tutoriels et ressources techniques. Système de catégorisation et de recherche."
      },
      {
        titre: "Espace de discussion",
        desc: "Forum de questions/réponses et discussions entre membres de la communauté."
      },
      {
        titre: "Interface moderne",
        desc: "Frontend Next.js avec interface responsive et expérience utilisateur fluide."
      },
    ],
    architecture: {
      frontend: "Next.js — interface web moderne et responsive",
      backend: "ASP.NET Core — API REST",
      database: "SQL Server — base de données relationnelle",
      auth: "Authentification avec gestion des rôles",
      integrations: "N/A",
    },
    mes_contributions: [
      "Développement du frontend avec Next.js",
      "Conception et implémentation du système de rôles et permissions",
      "Développement des fonctionnalités de partage et de discussion",
      "Modélisation de la base de données SQL Server",
    ],
    difficultes: [
      "Conception d'un système de permissions flexible et extensible",
      "Synchronisation entre le frontend Next.js et le backend ASP.NET",
    ],
    gallery: [ITCommunityIMG],
  },
  {
    slug: "app-dermatologique",
    image: "https://images.unsplash.com/photo-1576091160550-2173dba999ef?w=700&q=80",
    cat: "Application Mobile & IA",
    title: "App Dermatologique Android",
    desc: "Application Android pour le suivi de l'état de la peau avec module IA pour prédiction du type de peau via API REST et Machine Learning.",
    techs: ["Android Java", "Spring Boot", "PostgreSQL", "Retrofit", "Machine Learning"],
    status: "wip",
    github: "#",
    link: "#",
    // ── Détails ─────────────────────────────────────────────────
    type: "Projet personnel",
    periode: "En cours",
    entreprise: "Projet personnel",
    description_longue: "Application Android en cours de développement pour le suivi et l'analyse de l'état de la peau. Elle intègre un module d'intelligence artificielle pour prédire le type de peau et recommander des soins personnalisés.",
    problematique: "Le suivi de l'état de la peau nécessite généralement des consultations médicales fréquentes et coûteuses. Une application mobile pourrait permettre un suivi autonome et personnalisé.",
    solution: "Application Android avec un backend Spring Boot hébergeant un modèle de Machine Learning pour l'analyse d'images de peau. L'utilisateur peut photographier sa peau et recevoir une analyse et des recommandations personnalisées.",
    fonctionnalites: [
      {
        titre: "Analyse IA de la peau",
        desc: "Module de Machine Learning pour prédire le type de peau et détecter des anomalies à partir de photos."
      },
      {
        titre: "Suivi personnalisé",
        desc: "Historique des analyses et suivi de l'évolution de l'état de la peau dans le temps."
      },
      {
        titre: "Recommandations personnalisées",
        desc: "Suggestions de soins adaptées au type de peau et aux problèmes détectés."
      },
    ],
    architecture: {
      frontend: "Android Java — application native Android",
      backend: "Spring Boot — API REST + hébergement du modèle ML",
      database: "PostgreSQL — stockage des données utilisateur et historiques",
      integrations: "Retrofit (HTTP Android), modèle ML (TensorFlow/Scikit-learn)",
      auth: "Authentification utilisateur",
    },
    mes_contributions: [
      "Développement de l'application Android avec Java",
      "Création du backend Spring Boot avec exposition du modèle ML via API REST",
      "Intégration Retrofit pour la communication Android/API",
      "Entraînement et intégration du modèle de prédiction",
    ],
    difficultes: [
      "Projet en cours — optimisation des performances du modèle ML sur données limitées",
    ],
    gallery: [],
  },
];

// ─── CERTIFICATIONS ───────────────────────────────────────────────────────────
// Ajoutez vos certifications ici quand vous les obtenez.
// Structure : { title, issuer, date, description, skills, credentialUrl, logo }
export const CERTIFICATIONS = [
  // Exemple de structure (à remplir avec vos vraies certifications) :
 {
  "title": "Azure DevOps Fundamentals and Agile Project Management",
  "issuer": "coursera.org ",
  "date": "19 novembre 2026",
  "description": "Formation couvrant les fondamentaux du DevOps, de l'Agile et de Scrum pour la planification, la collaboration et la livraison logicielle. Inclut la création de user stories, la gestion des backlogs et la planification des sprints avec Azure Boards, la création de tableaux de bord, requêtes et plans de livraison pour le suivi d'avancement et la détection précoce de la dette technique, ainsi que l'utilisation de wikis, diagrammes Mermaid, l'intégration Teams et les métriques DevOps.",
  "skills": [
    "Azure DevOps",
    "ci cd",
    "Microsoft Azure",
    "Agile Project Management",
    "Software Development Life Cycle",
    "Backlogs",
    "Project Management Life Cycle",
    "DevOps",
    "Devops Tools",
    "Sprint Planning",
    "Agile Methodology",
    "Project Management",
    "User Story"
  ],
  "credentialUrl": "https://coursera.org/share/df3cf2ab360057a673dc6bcc980c9834",
  "logo": "https://d3njjcbhbojbot.cloudfront.net/api/utilities/v1/imageproxy/http://coursera-university-assets.s3.amazonaws.com/7c/212ae2ebaf4db49f5fad51aa8d5808/360x360-1-.png?auto=format%2Ccompress&dpr=2"
},
  {
  "title": "Angular Basics: Build Your First Web Application",
  "issuer": "coursera.org ",
  "date": "  12 novembre 2026",
  "description": "Formation pratique sur les fondamentaux d'Angular pour concevoir des applications web modernes à partir de zéro. Couvre l'architecture et les concepts clés du framework, la création de composants réutilisables, l'implémentation du data binding ainsi que la configuration du routage, de la navigation et des routes dynamiques.",
  "skills": [
    "Angular",
    "Web Development",
    "Front-End Development",
    "Component Architecture",
    "Data Binding",
    "Routing & Navigation",
    "TypeScript"
  ],
  "credentialUrl": "https://coursera.org/share/8e30769636a7339c58737e8717264608",
  "logo": "https://d3njjcbhbojbot.cloudfront.net/api/utilities/v1/imageproxy/http://coursera-university-assets.s3.amazonaws.com/7c/212ae2ebaf4db49f5fad51aa8d5808/360x360-1-.png?auto=format%2Ccompress&dpr=2&w=80&h=80"
},
  {
  "title": "Hibernate & JPA",
  "issuer": "MLIAEdu Academy ",
  "date": "21 octobre 2026",
  "description": "Cours pratique sur Hibernate et JPA (score global : 81 %), couvrant la configuration d'un projet Maven avec H2, le mapping d'entités et les stratégies d'héritage, les requêtes avancées avec pagination, l'optimistic locking (@Version), l'optimisation des performances (cache de second niveau, résolution du problème N+1 via JOIN FETCH et Entity Graph) et la réalisation d'un projet de réservation de salles.",
  "skills": [
    "Hibernate",
    "JPA",
    "Java",
    "Maven",
    "H2",
    "ORM",
    "Entity Mapping",
    "Inheritance Mapping",
    "JPQL / Criteria Queries",
    "Optimistic Locking",
    "Performance Optimization",
    "Second-Level Cache",
    "N+1 Query Problem"
  ],
  "credentialUrl": "https://mliaedu.toubkalit.com/verify-certificate/28-9da7e035-cc1a-4591-82d1-eda7fc8e3b84-033077",
  "logo": "https://mliaedu.toubkalit.com/"
},
 {
  "title": "Spring - Ecosystem and Core",
  "issuer": "coursera.org ",
  "date": "11 octobre 2026",
  "description": "Cours en ligne proposé par LearnQuest via Coursera sur l'écosystème et les concepts fondamentaux de Spring (durée estimée : environ 11 heures, note obtenue : 89.07 %), couvrant la programmation Java, la configuration XML, l'environnement de développement, le Spring Framework et les tests avec JUnit.",
  "skills": [
    "Java Programming",
    "Extensible Markup Language (XML)",
    "Development Environment",
    "Spring Framework",
    "Java",
    "JUnit"
  ],
  "credentialUrl": "https://coursera.org/share/8e30769636a7339c58737e8717264608",
  "logo": "https://d3njjcbhbojbot.cloudfront.net/api/utilities/v1/imageproxy/http://coursera-university-assets.s3.amazonaws.com/91/3ae3bf6d924c9180182672d7302dab/LearnQuest-logo_1200x1200.png?auto=format%2Ccompress&dpr=2&w=80&h=80"
},
  {
    "title": "Introduction to Big Data",
    "issuer": "coursera.org ",
    "date": "Mars 2026",
    "description": "Cours proposé par University of California San Diego via Coursera (durée estimée : environ 18 heures, note obtenue : 95.98 %), couvrant les fondamentaux du Big Data, les systèmes de fichiers, la data science, l'analyse de données, Apache Hadoop et la scalabilité.",
    "skills": [
      "File Systems",
      "Data Science",
      "Data Analysis",
      "Apache Hadoop",
      "Scalability",
      "Big Data"
    ],
    "credentialUrl": "https://coursera.org/share/...",
    "logo": "https://d3njjcbhbojbot.cloudfront.net/api/utilities/v1/imageproxy/http://coursera-university-assets.s3.amazonaws.com/7c/212ae2ebaf4db49f5fad51aa8d5808/360x360-1-.png?auto=format%2Ccompress&dpr=2"
  },
  {
    "title": "Introduction to Cloud Computing",
    "issuer": "coursera.org ",
    "date": "Mois AAAA",
    "description": "Cours proposé par IBM via Coursera couvrant la définition et l'historique du cloud computing, les modèles de service (IaaS, PaaS, SaaS) et de déploiement (Public, Private, Hybrid), l'infrastructure cloud, les tendances émergentes (multi-cloud hybride, microservices, serverless, cloud native, DevOps, modernisation applicative) ainsi que les services des principales plateformes cloud (AWS, Microsoft Azure, Google Cloud, IBM Cloud, Alibaba Cloud, etc.).",
    "skills": [
      "Infrastructure As A Service (IaaS)",
      "Cloud Deployment",
      "Public Cloud",
      "DevOps",
      "Cloud Computing Architecture",
      "Cloud Development",
      "Cloud Storage",
      "Application Deployment",
      "Cloud Engineering",
      "Docker (Software)",
      "Cloud Security",
      "Cloud-Native Computing"
    ],
    "credentialUrl": "",
    "logo": "https://d3njjcbhbojbot.cloudfront.net/api/utilities/v1/imageproxy/http://coursera-university-assets.s3.amazonaws.com/bb/f5ced2bdd4437aa79f00eb1bf7fbf0/IBM-Logo-Blk---Square.png?auto=format%2Ccompress&dpr=2&w=80&h=80"
  },
  {
    "title": "Introduction to Machine Learning",
    "issuer": "coursera.org ",
    "date": "Mois AAAA",
    "description": "Cours proposé par Duke University via Coursera portant sur différents modèles de machine learning appliqués à des problématiques variées (du diagnostic médical à la prédiction de texte) et sur l'implémentation pratique de modèles de data science sur des jeux de données.",
    "skills": [
      "Unsupervised Learning",
      "Logistic Regression",
      "Artificial Neural Networks",
      "Model Optimization",
      "Applied Machine Learning",
      "Medical Imaging",
      "Image Analysis",
      "Computer Vision",
      "Supervised Learning",
      "PyTorch (Machine Learning Library)",
      "Convolutional Neural Networks",
      "Transfer Learning"
    ],
    "credentialUrl": "https://coursera.org/share/...",
    "logo": "https://d3njjcbhbojbot.cloudfront.net/api/utilities/v1/imageproxy/https://coursera-university-assets.s3.amazonaws.com/6d/3cb3e06c357d40ef60000fb3d12d72/dukesquare_blue.png?auto=format%2Ccompress&dpr=2&w=80&h=80"
  }


];
```

src/pages/HomePage.jsx
```
import Navbar from "../components/Navbar";
import Hero from "../components/Hero";
import About from "../components/About";
import Projects from "../components/Projects";
import Experience from "../components/Experience";
import Skills from "../components/Skills";
import Certifications from "../components/Certifications";
import Contact from "../components/Contact";
import Footer from "../components/Footer";

export default function HomePage() {
  return (
    <>
      <Navbar />
      <Hero />
      <About />
      <Projects />
      <Experience />
      <Skills />
      <Certifications />
      <Contact />
      <Footer />
    </>
  );
}
```

src/pages/ProjectDetailPage.jsx
```
import { useParams, useNavigate } from "react-router-dom";
import { useState, useEffect, useRef } from "react";
import { motion, AnimatePresence } from "framer-motion"; // eslint-disable-line no-unused-vars
import { PROJECTS } from "../data/Data";
import Navbar from "../components/Navbar";
import Footer from "../components/Footer";

// ─── COULEURS & TOKENS ────────────────────────────────────────────────────────
const C = {
  bg:        "#FFFFFF",
  bg2:       "#F4F7FB",
  bg3:       "#EEF3FA",
  navy:      "#0B1D35",
  navyLight: "#1E3A5F",
  cyan:      "#7BBFDE",
  cyanDark:  "#2f7fa6",
  rose:      "#FF6B9D",
  rosePale:  "#FFB3CF",
  text:      "#1A2E45",
  muted:     "#4B6180",
  mutedLt:   "#7A93AD",
  border:    "#DDE6F0",
  borderLt:  "#EEF3FA",
};

// ─── TECH ICONS ───────────────────────────────────────────────────────────────
const TECH_ICONS = {
  "Spring Boot":     "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/spring/spring-original.svg",
  "Spring Framework":"https://cdn.jsdelivr.net/gh/devicons/devicon/icons/spring/spring-original.svg",
  "Spring":          "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/spring/spring-original.svg",
  "React":           "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/react/react-original.svg",
  "React Native":    "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/react/react-original.svg",
  "Next.js":         "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nextjs/nextjs-original.svg",
  "Expo":            "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/expo/expo-original.svg",
  "Java":            "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/java/java-original.svg",
  "Python":          "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg",
  "JavaScript":      "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg",
  "TypeScript":      "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg",
  "MySQL":           "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/mysql/mysql-original.svg",
  "PostgreSQL":      "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/postgresql/postgresql-original.svg",
  "MongoDB":         "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/mongodb/mongodb-original.svg",
  "Docker":          "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/docker/docker-original.svg",
  "Jenkins":         "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/jenkins/jenkins-original.svg",
  "Git":             "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/git/git-original.svg",
  "Tailwind CSS":    "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/tailwindcss/tailwindcss-plain.svg",
  "TailwindCSS":     "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/tailwindcss/tailwindcss-plain.svg",
  "Pandas":          "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/pandas/pandas-original.svg",
  "Scikit-learn":    "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/scikitlearn/scikitlearn-original.svg",
  "Firebase":        "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/firebase/firebase-plain.svg",
  "Firebase Cloud Messaging": "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/firebase/firebase-plain.svg",
  "ASP.NET":         "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/dotnetcore/dotnetcore-original.svg",
  "SQL Server":      "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/microsoftsqlserver/microsoftsqlserver-plain.svg",
  "Android Java":    "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/android/android-plain.svg",
  "JPA/Hibernate":   "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/java/java-original.svg",
  "RabbitMQ":        "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rabbitmq/rabbitmq-original.svg",
  "JWT":             "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/java/java-original.svg",
  "Git/GitHub":      "https://cdn.jsdelivr.net/gh/devicons/devicon/icons/git/git-original.svg",
};

// ─── ARCHITECTURE ICONS ────────────────────────────────────────────────────────
const ARCH_ICONS = {
  frontend:     <svg viewBox="0 0 24 24" fill="none" stroke={C.cyan} strokeWidth="1.8" width="22" height="22"><rect x="3" y="3" width="18" height="18" rx="3"/><path d="M9 9l3 3-3 3M13 15h3"/></svg>,
  backend:      <svg viewBox="0 0 24 24" fill="none" stroke={C.cyan} strokeWidth="1.8" width="22" height="22"><path d="M5 12h14M12 5v14"/><circle cx="12" cy="12" r="9"/></svg>,
  database:     <svg viewBox="0 0 24 24" fill="none" stroke={C.cyan} strokeWidth="1.8" width="22" height="22"><ellipse cx="12" cy="6" rx="8" ry="3"/><path d="M4 6v12c0 1.657 3.582 3 8 3s8-1.343 8-3V6"/><path d="M4 12c0 1.657 3.582 3 8 3s8-1.343 8-3"/></svg>,
  auth:         <svg viewBox="0 0 24 24" fill="none" stroke={C.rose} strokeWidth="1.8" width="22" height="22"><path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/></svg>,
  integrations: <svg viewBox="0 0 24 24" fill="none" stroke={C.cyan} strokeWidth="1.8" width="22" height="22"><path d="M18 13v6a2 2 0 01-2 2H5a2 2 0 01-2-2V8a2 2 0 012-2h6"/><polyline points="15 3 21 3 21 9"/><line x1="10" y1="14" x2="21" y2="3"/></svg>,
};

// ─── SECTION LABEL MAP ─────────────────────────────────────────────────────────
const ARCH_LABELS = {
  frontend:     "Frontend",
  backend:      "Backend",
  database:     "Base de données",
  auth:         "Sécurité & Authentification",
  integrations: "Intégrations & APIs",
};

// ─── COMPOSANTS ATOMIQUES ─────────────────────────────────────────────────────

function ReadingProgressBar() {
  const [progress, setProgress] = useState(0);
  useEffect(() => {
    const update = () => {
      const { scrollTop, scrollHeight, clientHeight } = document.documentElement;
      setProgress((scrollTop / (scrollHeight - clientHeight)) * 100);
    };
    window.addEventListener("scroll", update, { passive: true });
    return () => window.removeEventListener("scroll", update);
  }, []);
  return (
    <div style={{
      position: "fixed", top: 0, left: 0, right: 0, height: "3px",
      background: "transparent", zIndex: 999, pointerEvents: "none",
    }}>
      <div style={{
        height: "100%", width: `${progress}%`,
        background: `linear-gradient(90deg, ${C.cyan}, ${C.rose})`,
        transition: "width 0.1s linear",
        borderRadius: "0 2px 2px 0",
      }} />
    </div>
  );
}

function SectionWrapper({ id, children, bg = C.bg, style = {} }) {
  return (
    <motion.section
      id={id}
      initial={{ opacity: 0, y: 32 }}
      whileInView={{ opacity: 1, y: 0 }}
      viewport={{ once: true, margin: "-80px" }}
      transition={{ duration: 0.65, ease: [0.22, 1, 0.36, 1] }}
      style={{ background: bg, ...style }}
    >
      {children}
    </motion.section>
  );
}

function SectionHeader({ number, label, title, subtitle }) {
  return (
    <div style={{ marginBottom: "48px" }}>
      <div style={{ display: "flex", alignItems: "center", gap: "12px", marginBottom: "16px" }}>
        {number && (
          <span style={{
            fontSize: "0.65rem", fontWeight: 800, color: C.cyan,
            background: `rgba(123,191,222,0.1)`,
            border: `1px solid rgba(123,191,222,0.25)`,
            borderRadius: "6px", padding: "3px 10px",
            letterSpacing: "0.1em", textTransform: "uppercase",
          }}>{number}</span>
        )}
        <span style={{
          fontSize: "0.65rem", fontWeight: 800, color: C.mutedLt,
          letterSpacing: "0.12em", textTransform: "uppercase",
        }}>{label}</span>
        <div style={{ flex: 1, height: "1px", background: C.borderLt }} />
      </div>
      <h2 style={{
        fontSize: "clamp(1.35rem, 2.5vw, 1.9rem)",
        fontWeight: 800, color: C.navy,
        lineHeight: 1.2, margin: "0 0 12px",
        letterSpacing: "-0.02em",
      }}>{title}</h2>
      {subtitle && (
        <p style={{ fontSize: "0.9rem", color: C.muted, lineHeight: 1.75, margin: 0, maxWidth: "680px" }}>
          {subtitle}
        </p>
      )}
    </div>
  );
}

function TechBadge({ name, large }) {
  const icon = TECH_ICONS[name];
  return (
    <span style={{
      display: "inline-flex", alignItems: "center", gap: large ? "10px" : "7px",
      background: "#F0F7FF",
      border: `1.5px solid ${C.border}`,
      borderRadius: large ? "10px" : "8px",
      padding: large ? "8px 16px" : "5px 12px",
      fontSize: large ? "0.82rem" : "0.72rem",
      color: C.navyLight, fontWeight: 600,
      transition: "border-color 0.2s, background 0.2s",
    }}>
      {icon && (
        <img src={icon} alt="" style={{ width: large ? "18px" : "14px", height: large ? "18px" : "14px", objectFit: "contain" }}
          onError={(e) => { e.target.style.display = "none"; }}
        />
      )}
      {name}
    </span>
  );
}

function InfoPill({ label, value, icon }) {
  return (
    <div style={{
      display: "flex", flexDirection: "column", gap: "6px",
      background: C.bg, border: `1px solid ${C.border}`,
      borderRadius: "12px", padding: "16px 20px",
      minWidth: "140px",
    }}>
      <div style={{ display: "flex", alignItems: "center", gap: "7px" }}>
        {icon}
        <span style={{ fontSize: "0.65rem", fontWeight: 700, color: C.mutedLt, textTransform: "uppercase", letterSpacing: "0.09em" }}>{label}</span>
      </div>
      <span style={{ fontSize: "0.85rem", fontWeight: 700, color: C.navy, lineHeight: 1.3 }}>{value}</span>
    </div>
  );
}

function FeatureCard({ feature, index }) {
  const isLarge = index === 0;
  if (isLarge) {
    return (
      <motion.div
        initial={{ opacity: 0, y: 24 }}
        whileInView={{ opacity: 1, y: 0 }}
        viewport={{ once: true }}
        transition={{ duration: 0.6, delay: 0.1 }}
        style={{
          background: C.bg,
          border: `1.5px solid ${C.border}`,
          borderRadius: "16px", padding: "32px",
          borderLeft: `4px solid ${C.cyan}`,
          boxShadow: "0 4px 24px rgba(11,29,53,0.06)",
          marginBottom: "24px",
        }}
      >
        <div style={{ display: "flex", alignItems: "flex-start", gap: "16px" }}>
          <div style={{
            width: "44px", height: "44px", borderRadius: "12px", flexShrink: 0,
            background: `rgba(123,191,222,0.12)`,
            display: "flex", alignItems: "center", justifyContent: "center",
          }}>
            <svg viewBox="0 0 24 24" fill="none" stroke={C.cyan} strokeWidth="2" width="20" height="20">
              <path d="M13 2L3 14h9l-1 8 10-12h-9l1-8z"/>
            </svg>
          </div>
          <div style={{ flex: 1 }}>
            <span style={{ fontSize: "0.65rem", fontWeight: 800, color: C.cyan, letterSpacing: "0.1em", textTransform: "uppercase" }}>
              Fonctionnalité clé
            </span>
            <h3 style={{ fontSize: "1.1rem", fontWeight: 800, color: C.navy, margin: "6px 0 12px", letterSpacing: "-0.01em" }}>
              {feature.titre}
            </h3>
            <p style={{ fontSize: "0.88rem", color: C.muted, lineHeight: 1.8, margin: 0 }}>
              {feature.desc}
            </p>
          </div>
        </div>
      </motion.div>
    );
  }
  return (
    <motion.div
      initial={{ opacity: 0, y: 20 }}
      whileInView={{ opacity: 1, y: 0 }}
      viewport={{ once: true }}
      transition={{ duration: 0.5, delay: index * 0.07 }}
      whileHover={{ y: -3, transition: { duration: 0.2 } }}
      style={{
        background: C.bg,
        border: `1.5px solid ${C.border}`,
        borderRadius: "14px", padding: "24px",
        boxShadow: "0 2px 12px rgba(11,29,53,0.04)",
        transition: "box-shadow 0.2s",
      }}
      onMouseEnter={(e) => { e.currentTarget.style.boxShadow = "0 8px 32px rgba(123,191,222,0.15)"; e.currentTarget.style.borderColor = C.cyan; }}
      onMouseLeave={(e) => { e.currentTarget.style.boxShadow = "0 2px 12px rgba(11,29,53,0.04)"; e.currentTarget.style.borderColor = C.border; }}
    >
      <div style={{
        width: "36px", height: "36px", borderRadius: "10px",
        background: index % 2 === 0 ? `rgba(123,191,222,0.1)` : `rgba(255,107,157,0.08)`,
        display: "flex", alignItems: "center", justifyContent: "center",
        marginBottom: "14px",
      }}>
        <svg viewBox="0 0 24 24" fill="none" stroke={index % 2 === 0 ? C.cyan : C.rose} strokeWidth="2" width="17" height="17">
          <path d="M12 2l3.09 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14 2 9.27l6.91-1.01L12 2z"/>
        </svg>
      </div>
      <h3 style={{ fontSize: "0.92rem", fontWeight: 800, color: C.navy, margin: "0 0 10px", lineHeight: 1.3 }}>
        {feature.titre}
      </h3>
      <p style={{ fontSize: "0.82rem", color: C.muted, lineHeight: 1.75, margin: 0 }}>
        {feature.desc}
      </p>
    </motion.div>
  );
}

function ArchitectureBlock({ architecture }) {
  const entries = Object.entries(architecture).filter(([, v]) => v && v !== "N/A");
  const layers = {
    frontend:     { color: "#2563EB", bg: "#EFF6FF", label: "CLIENT" },
    backend:      { color: "#0891B2", bg: "#ECFEFF", label: "SERVEUR" },
    database:     { color: "#7C3AED", bg: "#F5F3FF", label: "DONNÉES" },
    auth:         { color: "#DC2626", bg: "#FEF2F2", label: "SÉCURITÉ" },
    integrations: { color: "#059669", bg: "#ECFDF5", label: "APIS" },
  };

  return (
    <div>
      {/* Visual diagram */}
      <div style={{
        background: C.bg2, border: `1px solid ${C.border}`,
        borderRadius: "16px", padding: "32px", marginBottom: "24px",
        overflowX: "auto",
      }}>
        <div style={{
          display: "flex", alignItems: "center", justifyContent: "center",
          gap: "0", flexWrap: "wrap", minWidth: "400px",
        }}>
          {entries.map(([key], i) => {
            const style = layers[key] || { color: C.cyanDark, bg: "#F0F7FF", label: key.toUpperCase() };
            const isLast = i === entries.length - 1;
            return (
              <div key={key} style={{ display: "flex", alignItems: "center" }}>
                <motion.div
                  initial={{ opacity: 0, scale: 0.85 }}
                  whileInView={{ opacity: 1, scale: 1 }}
                  viewport={{ once: true }}
                  transition={{ delay: i * 0.12, duration: 0.5 }}
                  style={{
                    background: style.bg,
                    border: `2px solid ${style.color}`,
                    borderRadius: "12px",
                    padding: "14px 20px",
                    textAlign: "center",
                    minWidth: "100px",
                    maxWidth: "150px",
                  }}
                >
                  <div style={{
                    fontSize: "0.58rem", fontWeight: 800, color: style.color,
                    letterSpacing: "0.1em", textTransform: "uppercase", marginBottom: "6px",
                  }}>{style.label}</div>
                  <div style={{ fontSize: "0.75rem", fontWeight: 700, color: C.navy, lineHeight: 1.3 }}>
                    {ARCH_LABELS[key] || key}
                  </div>
                </motion.div>
                {!isLast && (
                  <motion.div
                    initial={{ opacity: 0, scaleX: 0 }}
                    whileInView={{ opacity: 1, scaleX: 1 }}
                    viewport={{ once: true }}
                    transition={{ delay: i * 0.12 + 0.1, duration: 0.3 }}
                    style={{
                      display: "flex", alignItems: "center", padding: "0 8px", flexShrink: 0,
                    }}
                  >
                    <div style={{ width: "24px", height: "2px", background: C.border }} />
                    <svg viewBox="0 0 8 8" width="8" height="8" style={{ flexShrink: 0 }}>
                      <path d="M0 4h6M4 1l3 3-3 3" stroke={C.mutedLt} strokeWidth="1.5" fill="none" strokeLinecap="round"/>
                    </svg>
                  </motion.div>
                )}
              </div>
            );
          })}
        </div>
      </div>

      {/* Detailed rows */}
      <div style={{ display: "flex", flexDirection: "column", gap: "10px" }}>
        {entries.map(([key, value], i) => {
          const icon = ARCH_ICONS[key];
          const style = layers[key] || { color: C.cyanDark, bg: "#F0F7FF" };
          return (
            <motion.div
              key={key}
              initial={{ opacity: 0, x: -16 }}
              whileInView={{ opacity: 1, x: 0 }}
              viewport={{ once: true }}
              transition={{ delay: i * 0.08, duration: 0.5 }}
              style={{
                display: "flex", alignItems: "flex-start", gap: "16px",
                background: C.bg, border: `1.5px solid ${C.border}`,
                borderRadius: "12px", padding: "16px 20px",
              }}
            >
              <div style={{
                width: "40px", height: "40px", borderRadius: "10px", flexShrink: 0,
                background: style.bg,
                display: "flex", alignItems: "center", justifyContent: "center",
              }}>
                {icon || (
                  <svg viewBox="0 0 24 24" fill="none" stroke={style.color} strokeWidth="2" width="18" height="18">
                    <circle cx="12" cy="12" r="10"/><path d="M12 8v4l3 3"/>
                  </svg>
                )}
              </div>
              <div style={{ flex: 1 }}>
                <div style={{ fontSize: "0.68rem", fontWeight: 800, color: style.color, textTransform: "uppercase", letterSpacing: "0.09em", marginBottom: "4px" }}>
                  {ARCH_LABELS[key] || key}
                </div>
                <div style={{ fontSize: "0.84rem", color: C.muted, lineHeight: 1.65 }}>
                  {value}
                </div>
              </div>
            </motion.div>
          );
        })}
      </div>
    </div>
  );
}

function ChallengeCard({ challenge, index }) {
  return (
    <motion.div
      initial={{ opacity: 0, y: 20 }}
      whileInView={{ opacity: 1, y: 0 }}
      viewport={{ once: true }}
      transition={{ delay: index * 0.1, duration: 0.5 }}
      style={{
        background: C.bg,
        border: `1.5px solid ${C.border}`,
        borderRadius: "14px", overflow: "hidden",
        boxShadow: "0 2px 12px rgba(11,29,53,0.04)",
      }}
    >
      <div style={{
        background: `rgba(255,107,157,0.06)`,
        borderBottom: `1px solid rgba(255,107,157,0.15)`,
        padding: "16px 20px",
        display: "flex", alignItems: "center", gap: "10px",
      }}>
        <div style={{
          width: "28px", height: "28px", borderRadius: "8px",
          background: `rgba(255,107,157,0.12)`,
          display: "flex", alignItems: "center", justifyContent: "center", flexShrink: 0,
        }}>
          <svg viewBox="0 0 24 24" fill="none" stroke={C.rose} strokeWidth="2" width="14" height="14">
            <path d="M10.29 3.86L1.82 18a2 2 0 001.71 3h16.94a2 2 0 001.71-3L13.71 3.86a2 2 0 00-3.42 0z"/>
            <line x1="12" y1="9" x2="12" y2="13"/><line x1="12" y1="17" x2="12.01" y2="17"/>
          </svg>
        </div>
        <span style={{ fontSize: "0.72rem", fontWeight: 800, color: C.rose, textTransform: "uppercase", letterSpacing: "0.08em" }}>
          Défi #{index + 1}
        </span>
      </div>
      <div style={{ padding: "20px" }}>
        <p style={{ fontSize: "0.85rem", color: C.muted, lineHeight: 1.8, margin: 0 }}>
          {challenge}
        </p>
      </div>
    </motion.div>
  );
}

function ContributionItem({ text, index }) {
  return (
    <motion.div
      initial={{ opacity: 0, x: -20 }}
      whileInView={{ opacity: 1, x: 0 }}
      viewport={{ once: true }}
      transition={{ delay: index * 0.07, duration: 0.5 }}
      style={{
        display: "flex", alignItems: "flex-start", gap: "14px",
        padding: "16px 0",
        borderBottom: `1px solid ${C.borderLt}`,
      }}
    >
      <div style={{
        width: "26px", height: "26px", borderRadius: "50%", flexShrink: 0,
        background: `linear-gradient(135deg, ${C.cyan}, ${C.cyanDark})`,
        display: "flex", alignItems: "center", justifyContent: "center",
        fontSize: "0.65rem", fontWeight: 800, color: "#fff",
        marginTop: "1px",
      }}>{index + 1}</div>
      <p style={{ fontSize: "0.87rem", color: C.text, lineHeight: 1.75, margin: 0, flex: 1 }}>
        {text}
      </p>
    </motion.div>
  );
}

function GalleryLightbox({ images, initialIndex, onClose }) {
  const [current, setCurrent] = useState(initialIndex);

  useEffect(() => {
    const handler = (e) => {
      if (e.key === "Escape") onClose();
      if (e.key === "ArrowLeft") setCurrent((c) => (c - 1 + images.length) % images.length);
      if (e.key === "ArrowRight") setCurrent((c) => (c + 1) % images.length);
    };
    window.addEventListener("keydown", handler);
    return () => window.removeEventListener("keydown", handler);
  }, [images.length, onClose]);

  return (
    <motion.div
      initial={{ opacity: 0 }}
      animate={{ opacity: 1 }}
      exit={{ opacity: 0 }}
      style={{
        position: "fixed", inset: 0, zIndex: 1000,
        background: "rgba(11,29,53,0.96)",
        display: "flex", alignItems: "center", justifyContent: "center",
        padding: "24px",
      }}
      onClick={onClose}
    >
      <motion.div
        initial={{ scale: 0.92, opacity: 0 }}
        animate={{ scale: 1, opacity: 1 }}
        exit={{ scale: 0.92, opacity: 0 }}
        transition={{ type: "spring", stiffness: 260, damping: 22 }}
        onClick={(e) => e.stopPropagation()}
        style={{ position: "relative", maxWidth: "90vw", maxHeight: "85vh" }}
      >
        <img
          src={images[current]} alt={`Image ${current + 1}`}
          style={{ maxWidth: "100%", maxHeight: "80vh", objectFit: "contain", borderRadius: "14px", display: "block" }}
        />
        {images.length > 1 && (
          <>
            <button
              onClick={() => setCurrent((c) => (c - 1 + images.length) % images.length)}
              style={{
                position: "absolute", left: "-56px", top: "50%", transform: "translateY(-50%)",
                background: "rgba(255,255,255,0.12)", border: "1px solid rgba(255,255,255,0.2)",
                borderRadius: "50%", width: "44px", height: "44px",
                color: "#fff", cursor: "pointer", fontSize: "1.3rem",
                display: "flex", alignItems: "center", justifyContent: "center",
                backdropFilter: "blur(8px)",
              }}
            >‹</button>
            <button
              onClick={() => setCurrent((c) => (c + 1) % images.length)}
              style={{
                position: "absolute", right: "-56px", top: "50%", transform: "translateY(-50%)",
                background: "rgba(255,255,255,0.12)", border: "1px solid rgba(255,255,255,0.2)",
                borderRadius: "50%", width: "44px", height: "44px",
                color: "#fff", cursor: "pointer", fontSize: "1.3rem",
                display: "flex", alignItems: "center", justifyContent: "center",
                backdropFilter: "blur(8px)",
              }}
            >›</button>
          </>
        )}
        <button
          onClick={onClose}
          style={{
            position: "absolute", top: "-14px", right: "-14px",
            background: C.rose, border: "none", borderRadius: "50%",
            width: "32px", height: "32px", color: "#fff",
            cursor: "pointer", fontSize: "0.9rem",
            display: "flex", alignItems: "center", justifyContent: "center",
            fontWeight: 700,
          }}
        >✕</button>
        <div style={{ textAlign: "center", marginTop: "14px", color: "rgba(255,255,255,0.5)", fontSize: "0.78rem" }}>
          {current + 1} / {images.length} · Appuyez sur Échap pour fermer
        </div>
      </motion.div>
    </motion.div>
  );
}

// ─── PAGE PRINCIPALE ───────────────────────────────────────────────────────────
export default function ProjectDetailPage() {
  const { slug } = useParams();
  const navigate  = useNavigate();
  const [lightboxIndex, setLightboxIndex] = useState(null);
  const heroRef = useRef(null);

  const projectIndex = PROJECTS.findIndex((p) => p.slug === slug);
  const project      = PROJECTS[projectIndex];
  const nextProject  = projectIndex < PROJECTS.length - 1 ? PROJECTS[projectIndex + 1] : PROJECTS[0];
  const prevProject  = projectIndex > 0 ? PROJECTS[projectIndex - 1] : null;

  // Scroll to top on slug change
  useEffect(() => { window.scrollTo(0, 0); }, [slug]);

  if (!project) {
    return (
      <div style={{ background: C.bg, minHeight: "100vh", display: "flex", alignItems: "center", justifyContent: "center" }}>
        <Navbar />
        <div style={{ textAlign: "center" }}>
          <div style={{ marginBottom: "24px", display: "flex", justifyContent: "center" }}>
            <svg width="48" height="48" viewBox="0 0 24 24" fill="none" stroke={C.cyan} strokeWidth="1.5">
              <circle cx="11" cy="11" r="8"/><path d="m21 21-4.35-4.35"/>
            </svg>
          </div>
          <h1 style={{ color: C.navy, marginBottom: "12px" }}>Projet introuvable</h1>
          <button
            onClick={() => navigate("/#projects")}
            style={{
              background: C.cyan, color: "#fff", border: "none",
              borderRadius: "999px", padding: "12px 28px",
              cursor: "pointer", fontWeight: 700, fontSize: "0.88rem",
            }}
          >Retour aux projets</button>
        </div>
      </div>
    );
  }

  const hasGithub = project.github && project.github !== "#";
  const hasLink   = project.link && project.link !== "#";
  const galleryImages = (project.gallery || []).filter(Boolean).filter((g) => typeof g === "string");

  const isWip = project.status === "wip";

  // ─── RENDER ──────────────────────────────────────────────────────────────────
  return (
    <div style={{ background: C.bg, minHeight: "100vh", overflowX: "hidden" }}>
      <ReadingProgressBar />
      <Navbar />

      <style>{`
        * { box-sizing: border-box; }
        @media (max-width: 768px) {
          .hero-grid { grid-template-columns: 1fr !important; }
          .hero-grid .hero-visual { order: -1; }
          .overview-grid { grid-template-columns: 1fr !important; }
          .features-grid { grid-template-columns: 1fr !important; }
          .challenges-grid { grid-template-columns: 1fr !important; }
          .contrib-cols { grid-template-columns: 1fr !important; }
          .nav-cards { grid-template-columns: 1fr !important; }
          .arch-diagram { flex-direction: column !important; align-items: flex-start !important; }
        }
        @media (max-width: 480px) {
          .hero-info-pills { flex-direction: column !important; }
          .hero-actions { flex-direction: column !important; }
        }
        .back-btn:hover { background: rgba(123,191,222,0.12) !important; color: ${C.cyanDark} !important; }
        .primary-btn:hover { background: ${C.cyanDark} !important; transform: translateY(-2px); box-shadow: 0 8px 24px rgba(123,191,222,0.35) !important; }
        .ghost-btn:hover { border-color: ${C.navy} !important; color: ${C.navy} !important; transform: translateY(-2px); }
        .nav-card:hover { border-color: ${C.cyan} !important; box-shadow: 0 8px 32px rgba(123,191,222,0.15) !important; }
        .tech-badge:hover { border-color: ${C.cyan} !important; background: rgba(123,191,222,0.08) !important; }
        .gallery-item:hover .gallery-overlay { opacity: 1 !important; }
        @media (prefers-reduced-motion: reduce) {
          *, *::before, *::after { animation-duration: 0.01ms !important; transition-duration: 0.01ms !important; }
        }
      `}</style>

      {/* ═══════════════════════════════════════════════════════════════════════
          HERO SECTION — SPLIT LAYOUT
      ═══════════════════════════════════════════════════════════════════════ */}
      <section ref={heroRef} style={{
        background: `linear-gradient(135deg, ${C.navy} 0%, #1E3A5F 50%, #0D2444 100%)`,
        paddingTop: "96px", paddingBottom: "0",
        position: "relative", overflow: "hidden",
      }}>
        {/* Background pattern */}
        <div style={{
          position: "absolute", inset: 0, pointerEvents: "none",
          backgroundImage: `radial-gradient(circle at 1px 1px, rgba(123,191,222,0.06) 1px, transparent 0)`,
          backgroundSize: "36px 36px",
        }} />
        {/* Accent glow */}
        <div style={{
          position: "absolute", top: "-120px", right: "-80px",
          width: "480px", height: "480px", borderRadius: "50%",
          background: "radial-gradient(circle, rgba(123,191,222,0.08) 0%, transparent 70%)",
          pointerEvents: "none",
        }} />

        <div style={{ maxWidth: "1160px", margin: "0 auto", padding: "0 5%", position: "relative" }}>

          {/* Back button */}
          <motion.button
            initial={{ opacity: 0, x: -20 }}
            animate={{ opacity: 1, x: 0 }}
            transition={{ duration: 0.5 }}
            className="back-btn"
            onClick={() => navigate("/#projects")}
            style={{
              display: "inline-flex", alignItems: "center", gap: "8px",
              background: "rgba(255,255,255,0.08)", border: "1px solid rgba(255,255,255,0.15)",
              borderRadius: "10px", padding: "9px 18px",
              fontSize: "0.78rem", fontWeight: 600, color: "rgba(255,255,255,0.75)",
              cursor: "pointer", marginBottom: "36px",
              transition: "all 0.2s",
            }}
          >
            <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2.2">
              <path d="M19 12H5M12 5l-7 7 7 7"/>
            </svg>
            Retour aux projets
          </motion.button>

          {/* Hero content grid */}
          <div className="hero-grid" style={{
            display: "grid",
            gridTemplateColumns: project.image ? "1fr 480px" : "1fr",
            gap: "60px", alignItems: "center",
            paddingBottom: "64px",
          }}>
            {/* Left col — text */}
            <div>
              {/* Meta badges */}
              <motion.div
                initial={{ opacity: 0, y: 20 }}
                animate={{ opacity: 1, y: 0 }}
                transition={{ duration: 0.6, delay: 0.1 }}
                style={{ display: "flex", flexWrap: "wrap", gap: "8px", marginBottom: "20px" }}
              >
                <span style={{
                  fontSize: "0.65rem", fontWeight: 800, color: C.rose,
                  background: "rgba(255,107,157,0.15)", border: "1px solid rgba(255,107,157,0.3)",
                  borderRadius: "7px", padding: "4px 12px",
                  textTransform: "uppercase", letterSpacing: "0.09em",
                }}>{project.type || project.cat}</span>
                {project.periode && (
                  <span style={{
                    fontSize: "0.65rem", fontWeight: 600, color: "rgba(255,255,255,0.55)",
                    background: "rgba(255,255,255,0.07)", border: "1px solid rgba(255,255,255,0.12)",
                    borderRadius: "7px", padding: "4px 12px",
                  }}>{project.periode}</span>
                )}
                {isWip && (
                  <span style={{
                    fontSize: "0.65rem", fontWeight: 800, color: "#FFC107",
                    background: "rgba(255,193,7,0.12)", border: "1px solid rgba(255,193,7,0.3)",
                    borderRadius: "7px", padding: "4px 12px",
                    textTransform: "uppercase", letterSpacing: "0.09em",
                  }}>En cours</span>
                )}
              </motion.div>

              {/* Title */}
              <motion.h1
                initial={{ opacity: 0, y: 24 }}
                animate={{ opacity: 1, y: 0 }}
                transition={{ duration: 0.7, delay: 0.15 }}
                style={{
                  fontSize: "clamp(1.7rem, 4vw, 2.8rem)",
                  fontWeight: 900, color: "#FFFFFF",
                  lineHeight: 1.15, margin: "0 0 16px",
                  letterSpacing: "-0.025em",
                }}
              >
                {project.title}
              </motion.h1>

              {/* Entreprise */}
              {project.entreprise && (
                <motion.p
                  initial={{ opacity: 0, y: 16 }}
                  animate={{ opacity: 1, y: 0 }}
                  transition={{ duration: 0.6, delay: 0.2 }}
                  style={{
                    fontSize: "0.9rem", color: C.cyan,
                    marginBottom: "20px", fontWeight: 600,
                    display: "flex", alignItems: "center", gap: "7px",
                  }}
                >
                  <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" width="14" height="14">
                    <path d="M3 9l9-7 9 7v11a2 2 0 01-2 2H5a2 2 0 01-2-2z"/>
                    <polyline points="9 22 9 12 15 12 15 22"/>
                  </svg>
                  {project.entreprise}
                </motion.p>
              )}

              {/* Description */}
              <motion.p
                initial={{ opacity: 0, y: 16 }}
                animate={{ opacity: 1, y: 0 }}
                transition={{ duration: 0.6, delay: 0.25 }}
                style={{
                  fontSize: "0.95rem", color: "rgba(255,255,255,0.65)",
                  lineHeight: 1.8, margin: "0 0 28px", maxWidth: "560px",
                }}
              >
                {project.description_longue || project.desc}
              </motion.p>

              {/* Tech badges */}
              <motion.div
                initial={{ opacity: 0, y: 12 }}
                animate={{ opacity: 1, y: 0 }}
                transition={{ duration: 0.6, delay: 0.3 }}
                style={{ display: "flex", flexWrap: "wrap", gap: "8px", marginBottom: "32px" }}
              >
                {project.techs.slice(0, 6).map((t) => (
                  <span key={t} style={{
                    display: "inline-flex", alignItems: "center", gap: "7px",
                    background: "rgba(255,255,255,0.07)",
                    border: "1px solid rgba(255,255,255,0.14)",
                    borderRadius: "8px", padding: "5px 12px",
                    fontSize: "0.75rem", color: "rgba(255,255,255,0.75)", fontWeight: 600,
                  }}>
                    {TECH_ICONS[t] && (
                      <img src={TECH_ICONS[t]} alt="" style={{ width: "14px", height: "14px", objectFit: "contain", filter: "brightness(1.5)" }}
                        onError={(e) => { e.target.style.display = "none"; }}
                      />
                    )}
                    {t}
                  </span>
                ))}
                {project.techs.length > 6 && (
                  <span style={{
                    background: "rgba(255,107,157,0.12)", border: "1px solid rgba(255,107,157,0.25)",
                    borderRadius: "8px", padding: "5px 12px",
                    fontSize: "0.75rem", color: C.rosePale, fontWeight: 700,
                  }}>+{project.techs.length - 6}</span>
                )}
              </motion.div>

              {/* Action buttons */}
              <motion.div
                initial={{ opacity: 0, y: 12 }}
                animate={{ opacity: 1, y: 0 }}
                transition={{ duration: 0.6, delay: 0.35 }}
                className="hero-actions"
                style={{ display: "flex", flexWrap: "wrap", gap: "12px" }}
              >
                {hasLink && (
                  <a
                    href={project.link} target="_blank" rel="noopener noreferrer"
                    className="primary-btn"
                    style={{
                      display: "inline-flex", alignItems: "center", gap: "9px",
                      background: C.cyan, color: "#fff",
                      padding: "12px 26px", borderRadius: "10px",
                      fontSize: "0.84rem", fontWeight: 700, textDecoration: "none",
                      transition: "all 0.2s", border: "none",
                      boxShadow: "0 4px 16px rgba(123,191,222,0.2)",
                    }}
                  >
                    <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2.2">
                      <path d="M18 13v6a2 2 0 01-2 2H5a2 2 0 01-2-2V8a2 2 0 012-2h6"/>
                      <polyline points="15 3 21 3 21 9"/><line x1="10" y1="14" x2="21" y2="3"/>
                    </svg>
                    Voir le projet
                  </a>
                )}
                {hasGithub && (
                  <a
                    href={project.github} target="_blank" rel="noopener noreferrer"
                    className="ghost-btn"
                    style={{
                      display: "inline-flex", alignItems: "center", gap: "9px",
                      background: "transparent", color: "rgba(255,255,255,0.8)",
                      border: "1.5px solid rgba(255,255,255,0.25)",
                      padding: "11px 24px", borderRadius: "10px",
                      fontSize: "0.84rem", fontWeight: 700, textDecoration: "none",
                      transition: "all 0.2s",
                    }}
                  >
                    <svg width="15" height="15" viewBox="0 0 24 24" fill="currentColor">
                      <path d="M12 0C5.374 0 0 5.373 0 12c0 5.302 3.438 9.8 8.207 11.387.599.111.793-.261.793-.577v-2.234c-3.338.726-4.033-1.416-4.033-1.416-.546-1.387-1.333-1.756-1.333-1.756-1.089-.745.083-.729.083-.729 1.205.084 1.839 1.237 1.839 1.237 1.07 1.834 2.807 1.304 3.492.997.107-.775.418-1.305.762-1.604-2.665-.305-5.467-1.334-5.467-5.931 0-1.311.469-2.381 1.236-3.221-.124-.303-.535-1.524.117-3.176 0 0 1.008-.322 3.301 1.23A11.509 11.509 0 0112 5.803c1.02.005 2.047.138 3.006.404 2.291-1.552 3.297-1.23 3.297-1.23.653 1.653.242 2.874.118 3.176.77.84 1.235 1.911 1.235 3.221 0 4.609-2.807 5.624-5.479 5.921.43.372.823 1.102.823 2.222v3.293c0 .319.192.694.801.576C20.566 21.797 24 17.3 24 12c0-6.627-5.373-12-12-12z"/>
                    </svg>
                    GitHub
                  </a>
                )}
              </motion.div>
            </div>

            {/* Right col — visual */}
            {project.image && (
              <motion.div
                className="hero-visual"
                initial={{ opacity: 0, scale: 0.95, y: 20 }}
                animate={{ opacity: 1, scale: 1, y: 0 }}
                transition={{ duration: 0.8, delay: 0.2, ease: [0.22, 1, 0.36, 1] }}
                style={{ position: "relative" }}
              >
                {/* Decorative frame */}
                <div style={{
                  position: "absolute", inset: "-8px",
                  borderRadius: "24px",
                  background: "linear-gradient(135deg, rgba(123,191,222,0.15), rgba(255,107,157,0.08))",
                  zIndex: 0,
                }} />
                <motion.div
                  whileHover={{ scale: 1.02 }}
                  transition={{ duration: 0.4 }}
                  style={{
                    position: "relative", zIndex: 1,
                    borderRadius: "18px", overflow: "hidden",
                    border: "1px solid rgba(255,255,255,0.12)",
                    boxShadow: "0 24px 64px rgba(0,0,0,0.4), 0 0 0 1px rgba(255,255,255,0.05)",
                  }}
                >
                  <img
                    src={project.image} alt={project.title}
                    style={{ width: "100%", display: "block", objectFit: "cover", objectPosition: "top center", maxHeight: "340px" }}
                    loading="lazy"
                  />
                  {/* Bottom overlay */}
                  <div style={{
                    position: "absolute", bottom: 0, left: 0, right: 0, height: "80px",
                    background: "linear-gradient(to top, rgba(11,29,53,0.8), transparent)",
                    pointerEvents: "none",
                  }} />
                </motion.div>
              </motion.div>
            )}
          </div>
        </div>

        {/* Wave separator */}
        <div style={{ lineHeight: 0, marginTop: "-1px" }}>
          <svg viewBox="0 0 1440 56" xmlns="http://www.w3.org/2000/svg" preserveAspectRatio="none" style={{ display: "block", width: "100%", height: "56px" }}>
            <path d="M0 32L48 26.7C96 21 192 11 288 10.7C384 11 480 21 576 26.7C672 32 768 32 864 29.3C960 27 1056 21 1152 18.7C1248 16 1344 16 1392 16L1440 16V56H1392C1344 56 1248 56 1152 56C1056 56 960 56 864 56C768 56 672 56 576 56C480 56 384 56 288 56C192 56 96 56 48 56H0V32Z" fill={C.bg}/>
          </svg>
        </div>
      </section>

      {/* ═══════════════════════════════════════════════════════════════════════
          SECTION 01 — PROJECT OVERVIEW
      ═══════════════════════════════════════════════════════════════════════ */}
      <SectionWrapper bg={C.bg} style={{ padding: "72px 0" }}>
        <div style={{ maxWidth: "1160px", margin: "0 auto", padding: "0 5%" }}>
          <SectionHeader
            number="01"
            label="Vue d'ensemble"
            title="Aperçu du projet"
            subtitle="Contexte, objectifs et environnement de réalisation du projet."
          />
          <div className="overview-grid" style={{ display: "grid", gridTemplateColumns: "1fr 1fr 1fr", gap: "16px" }}>
            <InfoPill
              label="Type de projet"
              value={project.type || project.cat}
              icon={<svg viewBox="0 0 24 24" fill="none" stroke={C.cyan} strokeWidth="2" width="14" height="14"><rect x="2" y="3" width="20" height="14" rx="2"/><line x1="8" y1="21" x2="16" y2="21"/><line x1="12" y1="17" x2="12" y2="21"/></svg>}
            />
            {project.periode && (
              <InfoPill
                label="Période"
                value={project.periode}
                icon={<svg viewBox="0 0 24 24" fill="none" stroke={C.cyan} strokeWidth="2" width="14" height="14"><rect x="3" y="4" width="18" height="18" rx="2"/><line x1="16" y1="2" x2="16" y2="6"/><line x1="8" y1="2" x2="8" y2="6"/><line x1="3" y1="10" x2="21" y2="10"/></svg>}
              />
            )}
            {project.entreprise && (
              <InfoPill
                label="Contexte"
                value={project.entreprise}
                icon={<svg viewBox="0 0 24 24" fill="none" stroke={C.rose} strokeWidth="2" width="14" height="14"><path d="M3 9l9-7 9 7v11a2 2 0 01-2 2H5a2 2 0 01-2-2z"/><polyline points="9 22 9 12 15 12 15 22"/></svg>}
              />
            )}
            <InfoPill
              label="Statut"
              value={project.status === "wip" ? "En cours de développement" : "Projet terminé"}
              icon={<svg viewBox="0 0 24 24" fill="none" stroke={project.status === "wip" ? "#F59E0B" : "#22C55E"} strokeWidth="2" width="14" height="14"><path d={project.status === "wip" ? "M12 2v4M12 18v4M4.93 4.93l2.83 2.83M16.24 16.24l2.83 2.83M2 12h4M18 12h4M4.93 19.07l2.83-2.83M16.24 7.76l2.83-2.83" : "M22 11.08V12a10 10 0 11-5.93-9.14M22 4L12 14.01l-3-3"}/></svg>}
            />
          </div>

          {/* Description longue */}
          {project.description_longue && (
            <div style={{
              marginTop: "32px",
              background: `linear-gradient(135deg, rgba(123,191,222,0.05), rgba(255,107,157,0.03))`,
              border: `1.5px solid ${C.border}`,
              borderRadius: "16px", padding: "28px 32px",
              borderLeft: `4px solid ${C.cyan}`,
            }}>
              <p style={{ fontSize: "0.9rem", color: C.muted, lineHeight: 1.85, margin: 0 }}>
                {project.description_longue}
              </p>
            </div>
          )}
        </div>
      </SectionWrapper>

      {/* ═══════════════════════════════════════════════════════════════════════
          SECTION 02 — CONTEXT & PROBLEM
      ═══════════════════════════════════════════════════════════════════════ */}
      {(project.problematique || project.solution) && (
        <SectionWrapper bg={C.bg2} style={{ padding: "72px 0" }}>
          <div style={{ maxWidth: "1160px", margin: "0 auto", padding: "0 5%" }}>
            <SectionHeader
              number="02"
              label="Contexte & Problématique"
              title="Contexte et solution adoptée"
            />
            <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: "24px" }} className="features-grid">
              {project.problematique && (
                <motion.div
                  initial={{ opacity: 0, x: -20 }}
                  whileInView={{ opacity: 1, x: 0 }}
                  viewport={{ once: true }}
                  transition={{ duration: 0.6 }}
                  style={{
                    background: C.bg,
                    border: `1.5px solid rgba(255,107,157,0.2)`,
                    borderRadius: "16px", padding: "28px",
                    borderTop: `4px solid ${C.rose}`,
                  }}
                >
                  <div style={{ display: "flex", alignItems: "center", gap: "10px", marginBottom: "16px" }}>
                    <div style={{
                      width: "32px", height: "32px", borderRadius: "8px",
                      background: "rgba(255,107,157,0.1)",
                      display: "flex", alignItems: "center", justifyContent: "center",
                    }}>
                      <svg viewBox="0 0 24 24" fill="none" stroke={C.rose} strokeWidth="2" width="16" height="16">
                        <circle cx="12" cy="12" r="10"/><line x1="12" y1="8" x2="12" y2="12"/><line x1="12" y1="16" x2="12.01" y2="16"/>
                      </svg>
                    </div>
                    <span style={{ fontSize: "0.72rem", fontWeight: 800, color: C.rose, textTransform: "uppercase", letterSpacing: "0.1em" }}>
                      Problématique
                    </span>
                  </div>
                  <p style={{ fontSize: "0.87rem", color: C.muted, lineHeight: 1.85, margin: 0 }}>
                    {project.problematique}
                  </p>
                </motion.div>
              )}
              {project.solution && (
                <motion.div
                  initial={{ opacity: 0, x: 20 }}
                  whileInView={{ opacity: 1, x: 0 }}
                  viewport={{ once: true }}
                  transition={{ duration: 0.6, delay: 0.1 }}
                  style={{
                    background: C.bg,
                    border: `1.5px solid rgba(123,191,222,0.2)`,
                    borderRadius: "16px", padding: "28px",
                    borderTop: `4px solid ${C.cyan}`,
                  }}
                >
                  <div style={{ display: "flex", alignItems: "center", gap: "10px", marginBottom: "16px" }}>
                    <div style={{
                      width: "32px", height: "32px", borderRadius: "8px",
                      background: "rgba(123,191,222,0.1)",
                      display: "flex", alignItems: "center", justifyContent: "center",
                    }}>
                      <svg viewBox="0 0 24 24" fill="none" stroke={C.cyan} strokeWidth="2" width="16" height="16">
                        <path d="M22 11.08V12a10 10 0 11-5.93-9.14"/><polyline points="22 4 12 14.01 9 11.01"/>
                      </svg>
                    </div>
                    <span style={{ fontSize: "0.72rem", fontWeight: 800, color: C.cyanDark, textTransform: "uppercase", letterSpacing: "0.1em" }}>
                      Solution développée
                    </span>
                  </div>
                  <p style={{ fontSize: "0.87rem", color: C.muted, lineHeight: 1.85, margin: 0 }}>
                    {project.solution}
                  </p>
                </motion.div>
              )}
            </div>
          </div>
        </SectionWrapper>
      )}

      {/* ═══════════════════════════════════════════════════════════════════════
          SECTION 03 — KEY FEATURES
      ═══════════════════════════════════════════════════════════════════════ */}
      {project.fonctionnalites && project.fonctionnalites.length > 0 && (
        <SectionWrapper bg={C.bg} style={{ padding: "72px 0" }}>
          <div style={{ maxWidth: "1160px", margin: "0 auto", padding: "0 5%" }}>
            <SectionHeader
              number="03"
              label="Fonctionnalités"
              title="Fonctionnalités principales"
              subtitle="Les capacités clés développées et implémentées dans ce projet."
            />

            {/* Feature hero — première fonctionnalité mise en avant */}
            <FeatureCard feature={project.fonctionnalites[0]} index={0} />

            {/* Grille des autres fonctionnalités */}
            {project.fonctionnalites.length > 1 && (
              <div
                className="features-grid"
                style={{
                  display: "grid",
                  gridTemplateColumns: `repeat(${Math.min(project.fonctionnalites.length - 1, 3)}, 1fr)`,
                  gap: "16px",
                }}
              >
                {project.fonctionnalites.slice(1).map((f, i) => (
                  <FeatureCard key={i} feature={f} index={i + 1} />
                ))}
              </div>
            )}
          </div>
        </SectionWrapper>
      )}

      {/* ═══════════════════════════════════════════════════════════════════════
          SECTION 04 — TECHNICAL ARCHITECTURE
      ═══════════════════════════════════════════════════════════════════════ */}
      {project.architecture && Object.values(project.architecture).some(v => v && v !== "N/A") && (
        <SectionWrapper bg={C.bg2} style={{ padding: "72px 0" }}>
          <div style={{ maxWidth: "1160px", margin: "0 auto", padding: "0 5%" }}>
            <SectionHeader
              number="04"
              label="Architecture technique"
              title="Architecture du système"
              subtitle="Vue d'ensemble de la stack technique et des composants qui forment ce projet."
            />
            <ArchitectureBlock architecture={project.architecture} />
          </div>
        </SectionWrapper>
      )}

      {/* ═══════════════════════════════════════════════════════════════════════
          SECTION 05 — TECHNOLOGY STACK
      ═══════════════════════════════════════════════════════════════════════ */}
      {project.techs && project.techs.length > 0 && (
        <SectionWrapper bg={C.bg} style={{ padding: "72px 0" }}>
          <div style={{ maxWidth: "1160px", margin: "0 auto", padding: "0 5%" }}>
            <SectionHeader
              number="05"
              label="Stack technologique"
              title="Technologies utilisées"
              subtitle="L'ensemble des outils, frameworks et librairies qui composent ce projet."
            />
            <div style={{ display: "flex", flexWrap: "wrap", gap: "12px" }}>
              {project.techs.map((t, i) => (
                <motion.div
                  key={t}
                  initial={{ opacity: 0, scale: 0.9 }}
                  whileInView={{ opacity: 1, scale: 1 }}
                  viewport={{ once: true }}
                  transition={{ delay: i * 0.05, duration: 0.4 }}
                  className="tech-badge"
                >
                  <TechBadge name={t} large />
                </motion.div>
              ))}
            </div>
          </div>
        </SectionWrapper>
      )}

      {/* ═══════════════════════════════════════════════════════════════════════
          SECTION 06 — MY CONTRIBUTIONS
      ═══════════════════════════════════════════════════════════════════════ */}
      {project.mes_contributions && project.mes_contributions.length > 0 && (
        <SectionWrapper bg={C.bg2} style={{ padding: "72px 0" }}>
          <div style={{ maxWidth: "1160px", margin: "0 auto", padding: "0 5%" }}>
            <SectionHeader
              number="06"
              label="Contributions personnelles"
              title="Mon rôle dans ce projet"
              subtitle="Les responsabilités que j'ai prises en charge et les contributions que j'ai apportées à ce projet."
            />
            <div
              className="contrib-cols"
              style={{
                display: "grid",
                gridTemplateColumns: "1fr 1fr",
                gap: "0 48px",
              }}
            >
              <div>
                {project.mes_contributions
                  .filter((_, i) => i % 2 === 0)
                  .map((c, i) => (
                    <ContributionItem key={i} text={c} index={i * 2} />
                  ))}
              </div>
              <div>
                {project.mes_contributions
                  .filter((_, i) => i % 2 !== 0)
                  .map((c, i) => (
                    <ContributionItem key={i} text={c} index={i * 2 + 1} />
                  ))}
              </div>
            </div>
          </div>
        </SectionWrapper>
      )}

      {/* ═══════════════════════════════════════════════════════════════════════
          SECTION 07 — TECHNICAL CHALLENGES
      ═══════════════════════════════════════════════════════════════════════ */}
      {project.difficultes && project.difficultes.length > 0 && (
        <SectionWrapper bg={C.bg} style={{ padding: "72px 0" }}>
          <div style={{ maxWidth: "1160px", margin: "0 auto", padding: "0 5%" }}>
            <SectionHeader
              number="07"
              label="Défis techniques"
              title="Challenges rencontrés"
              subtitle="Les difficultés techniques identifiées et les solutions adoptées pour les résoudre."
            />
            <div
              className="challenges-grid"
              style={{
                display: "grid",
                gridTemplateColumns: project.difficultes.length === 1 ? "1fr" : "repeat(auto-fill, minmax(400px, 1fr))",
                gap: "16px",
              }}
            >
              {project.difficultes.map((d, i) => (
                <ChallengeCard key={i} challenge={d} index={i} />
              ))}
            </div>
          </div>
        </SectionWrapper>
      )}

      {/* ═══════════════════════════════════════════════════════════════════════
          SECTION 08 — PROJECT GALLERY
      ═══════════════════════════════════════════════════════════════════════ */}
      {galleryImages.length > 0 && (
        <SectionWrapper bg={C.bg2} style={{ padding: "72px 0" }}>
          <div style={{ maxWidth: "1160px", margin: "0 auto", padding: "0 5%" }}>
            <SectionHeader
              number="08"
              label="Galerie"
              title="Galerie du projet"
              subtitle="Captures d'écran et visuels du projet. Cliquez pour agrandir."
            />
            <div style={{
              display: "grid",
              gridTemplateColumns: galleryImages.length === 1
                ? "1fr"
                : "repeat(auto-fill, minmax(280px, 1fr))",
              gap: "16px",
            }}>
              {galleryImages.map((img, i) => (
                <motion.div
                  key={i}
                  className="gallery-item"
                  initial={{ opacity: 0, y: 20 }}
                  whileInView={{ opacity: 1, y: 0 }}
                  viewport={{ once: true }}
                  transition={{ delay: i * 0.1, duration: 0.5 }}
                  onClick={() => setLightboxIndex(i)}
                  whileHover={{ scale: 1.02, transition: { duration: 0.2 } }}
                  style={{
                    borderRadius: "14px", overflow: "hidden",
                    cursor: "zoom-in",
                    border: `1.5px solid ${C.border}`,
                    boxShadow: "0 4px 16px rgba(11,29,53,0.06)",
                    position: "relative",
                  }}
                >
                  <img
                    src={img}
                    alt={`${project.title} — capture ${i + 1}`}
                    style={{
                      width: "100%",
                      height: galleryImages.length === 1 ? "auto" : "220px",
                      objectFit: "cover", objectPosition: "top center", display: "block",
                    }}
                    loading="lazy"
                  />
                  <div className="gallery-overlay" style={{
                    position: "absolute", inset: 0,
                    background: "rgba(11,29,53,0.4)",
                    display: "flex", alignItems: "center", justifyContent: "center",
                    opacity: 0, transition: "opacity 0.2s",
                  }}>
                    <svg viewBox="0 0 24 24" fill="none" stroke="white" strokeWidth="2" width="32" height="32">
                      <circle cx="11" cy="11" r="8"/><line x1="21" y1="21" x2="16.65" y2="16.65"/>
                      <line x1="11" y1="8" x2="11" y2="14"/><line x1="8" y1="11" x2="14" y2="11"/>
                    </svg>
                  </div>
                </motion.div>
              ))}
            </div>
          </div>
        </SectionWrapper>
      )}

      {/* ═══════════════════════════════════════════════════════════════════════
          SECTION 09 — NEXT PROJECT
      ═══════════════════════════════════════════════════════════════════════ */}
      <section style={{
        background: `linear-gradient(135deg, ${C.navy} 0%, #1E3A5F 100%)`,
        padding: "72px 0",
        position: "relative", overflow: "hidden",
      }}>
        <div style={{
          position: "absolute", inset: 0, pointerEvents: "none",
          backgroundImage: `radial-gradient(circle at 1px 1px, rgba(123,191,222,0.05) 1px, transparent 0)`,
          backgroundSize: "36px 36px",
        }} />

        <div style={{ maxWidth: "1160px", margin: "0 auto", padding: "0 5%", position: "relative" }}>
          <div style={{ textAlign: "center", marginBottom: "48px" }}>
            <span style={{
              fontSize: "0.65rem", fontWeight: 800, color: C.cyan,
              letterSpacing: "0.12em", textTransform: "uppercase",
            }}>Projet suivant</span>
            <h2 style={{
              fontSize: "clamp(1.3rem, 2.5vw, 1.9rem)",
              fontWeight: 800, color: "#fff",
              margin: "10px 0 0", letterSpacing: "-0.02em",
            }}>Continuez à explorer</h2>
          </div>

          <div
            className="nav-cards"
            style={{ display: "grid", gridTemplateColumns: prevProject ? "1fr 1fr" : "1fr", gap: "16px", maxWidth: "800px", margin: "0 auto" }}
          >
            {prevProject && (
              <motion.button
                whileHover={{ y: -4 }}
                transition={{ duration: 0.2 }}
                onClick={() => navigate(`/projects/${prevProject.slug}`)}
                className="nav-card"
                style={{
                  display: "flex", alignItems: "center", gap: "16px",
                  background: "rgba(255,255,255,0.06)",
                  border: "1.5px solid rgba(255,255,255,0.12)",
                  borderRadius: "14px", padding: "20px",
                  cursor: "pointer", textAlign: "left",
                  transition: "all 0.2s",
                }}
              >
                <svg viewBox="0 0 24 24" fill="none" stroke={C.cyan} strokeWidth="2" width="20" height="20" style={{ flexShrink: 0 }}>
                  <path d="M19 12H5M12 5l-7 7 7 7"/>
                </svg>
                <div>
                  <div style={{ fontSize: "0.62rem", color: "rgba(255,255,255,0.4)", letterSpacing: "0.1em", textTransform: "uppercase", marginBottom: "4px" }}>
                    Précédent
                  </div>
                  <div style={{ fontSize: "0.9rem", fontWeight: 700, color: "#fff", lineHeight: 1.3 }}>
                    {prevProject.title}
                  </div>
                  <div style={{ fontSize: "0.75rem", color: C.cyan, marginTop: "3px" }}>
                    {prevProject.cat}
                  </div>
                </div>
              </motion.button>
            )}

            {nextProject && nextProject.slug !== project.slug && (
              <motion.button
                whileHover={{ y: -4 }}
                transition={{ duration: 0.2 }}
                onClick={() => navigate(`/projects/${nextProject.slug}`)}
                className="nav-card"
                style={{
                  display: "flex", alignItems: "center", justifyContent: "flex-end", gap: "16px",
                  background: "rgba(255,255,255,0.06)",
                  border: "1.5px solid rgba(255,255,255,0.12)",
                  borderRadius: "14px", padding: "20px",
                  cursor: "pointer", textAlign: "right",
                  transition: "all 0.2s",
                }}
              >
                <div>
                  <div style={{ fontSize: "0.62rem", color: "rgba(255,255,255,0.4)", letterSpacing: "0.1em", textTransform: "uppercase", marginBottom: "4px" }}>
                    Suivant
                  </div>
                  <div style={{ fontSize: "0.9rem", fontWeight: 700, color: "#fff", lineHeight: 1.3 }}>
                    {nextProject.title}
                  </div>
                  <div style={{ fontSize: "0.75rem", color: C.cyan, marginTop: "3px" }}>
                    {nextProject.cat}
                  </div>
                </div>
                <svg viewBox="0 0 24 24" fill="none" stroke={C.cyan} strokeWidth="2" width="20" height="20" style={{ flexShrink: 0 }}>
                  <path d="M5 12h14M12 5l7 7-7 7"/>
                </svg>
              </motion.button>
            )}
          </div>

          {/* Back to all projects */}
          <div style={{ textAlign: "center", marginTop: "32px" }}>
            <motion.button
              whileHover={{ y: -2 }}
              onClick={() => navigate("/#projects")}
              style={{
                display: "inline-flex", alignItems: "center", gap: "8px",
                background: "transparent", border: "1.5px solid rgba(255,255,255,0.2)",
                borderRadius: "10px", padding: "11px 24px",
                fontSize: "0.82rem", fontWeight: 700, color: "rgba(255,255,255,0.65)",
                cursor: "pointer", transition: "all 0.2s",
              }}
              onMouseEnter={(e) => { e.currentTarget.style.borderColor = C.cyan; e.currentTarget.style.color = C.cyan; }}
              onMouseLeave={(e) => { e.currentTarget.style.borderColor = "rgba(255,255,255,0.2)"; e.currentTarget.style.color = "rgba(255,255,255,0.65)"; }}
            >
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" width="13" height="13">
                <path d="M19 12H5M12 5l-7 7 7 7"/>
              </svg>
              Voir tous les projets
            </motion.button>
          </div>
        </div>
      </section>

      <Footer />

      {/* ─── LIGHTBOX ──────────────────────────────────────────────────────────── */}
      <AnimatePresence>
        {lightboxIndex !== null && galleryImages.length > 0 && (
          <GalleryLightbox
            images={galleryImages}
            initialIndex={lightboxIndex}
            onClose={() => setLightboxIndex(null)}
          />
        )}
      </AnimatePresence>
    </div>
  );
}
```

</source_code>