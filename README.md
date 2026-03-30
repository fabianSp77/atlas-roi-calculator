# 🤖 AI ROI Calculator

**Built overnight by Rex — 2026-03-25**

## Was ist das?

Ein interaktiver Single-Page ROI Calculator der potenziellen Kunden zeigt, wieviel ihre manuelle Arbeit kostet — und wieviel AI-Automation einsparen würde.

**Ziel:** Lead-Magnet für Fabians AI-Automation-Business (Goal #2). Visitor berechnen ihren ROI und werden dann zum AI Employee Playbook / Audit Call geführt.

## Features

- 🎛️ **4 Slider:** Stundensatz, Team-Größe, Wochenstunden, Automatisierungsgrad
- 🏷️ **Task-Tags:** Klickbare Kategorien (Email, Onboarding, Research, etc.) mit Multiplier-Logik
- 📊 **Live Results:** Annual cost, savings, hours freed, ROI %
- 📋 **Share Button:** Kopiert formatiertes Ergebnis für Social Media
- 🚀 **CTA:** Direkt-Links zu Gumroad Playbook + Audit Call

## Tech Stack

- Single HTML file
- Tailwind CSS (CDN)
- Vanilla JS (keine Dependencies)
- Mobile-responsive

## Deployment

Einfach `index.html` öffnen oder auf GitHub Pages / Netlify hosten.

```bash
# Lokal testen
open index.html

# Quick deploy (Netlify CLI)
npx netlify deploy --dir . --prod
```

## Konfigurieren

Im HTML-File anpassen:
- **CTA Links:** Gumroad URL + Email-Adresse in der CTA-Section
- **Branding:** Footer-Text "Atlas AI" + Farben (brand = grün)
- **Multipliers:** `data-multiplier` auf den Task-Tags

## ROI-Berechnung

```
Annual Manual Cost = hourlyRate × teamSize × hoursWeek × 48 weeks
Automated Savings = Annual Cost × (automationPercent / 100) × taskMultiplier
Implementation Cost ≈ Savings × 15% (capped at €15k)
ROI = (Savings - ImplCost) / ImplCost × 100%
```

## Nächste Schritte

- [ ] Eigene Domain: `roi.atlasai.co` oder `calculator.fabianspitzer.de`
- [ ] Email-Capture vor dem "Copy Results" Button (Mailchimp/ConvertKit)
- [ ] Einbetten in die bestehende Atlas-Website
- [ ] A/B Test CTA: Playbook vs. Free Audit

---

*Automatisch gebaut vom Overnight Mini-App Builder · Rex für Fabian Spitzer*
