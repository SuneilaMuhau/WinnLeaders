# WinnLeaders Website - Plano de Desenvolvimento

## Design Guidelines

### Referências de Design
- **IBM.com**: Clean, tecnológico, espaço branco generoso
- **Deel.com**: HR tech moderno, gradientes suaves, tipografia bold
- **Style**: Minimalista + Tecnológico + Corporativo Premium

### Paleta de Cores
- Primary Dark: #0A1628 (Navy Deep - background hero)
- Primary Blue: #1E3A5F (Dark Blue - sections)
- Accent Red: #C41E3A (WinnLeaders Brand Red - CTAs, highlights)
- Accent Cyan: #00B4D8 (Cyan - tech details, icons)
- Light Blue: #90E0EF (Light accents)
- White: #FFFFFF (Background clean sections)
- Gray Light: #F8FAFC (Section backgrounds)
- Gray Text: #64748B (Secondary text)

### Tipografia
- Font: Space Grotesk (headings) + Inter (body)
- H1: Space Grotesk 700, 56-72px
- H2: Space Grotesk 700, 36-48px
- H3: Space Grotesk 600, 24px
- Body: Inter 400, 16px
- Small: Inter 400, 14px

### Estilos de Componentes Chave
- **Buttons Primary**: bg-red (#C41E3A), text-white, rounded-lg, hover: brighten
- **Buttons Secondary**: border cyan, text-cyan, transparent bg
- **Cards**: white bg, shadow-lg, rounded-2xl, hover: lift + shadow
- **Nav**: transparent → dark on scroll, backdrop-blur
- **Gradients**: from-[#0A1628] to-[#1E3A5F]

### Imagens Geradas (CDN URLs)
1. hero-bg: https://mgx-backend-cdn.metadl.com/generate/images/548493/2026-02-19/062b0a2b-95a7-4771-8601-19e4a3789538.png
2. pam-dashboard: https://mgx-backend-cdn.metadl.com/generate/images/548493/2026-02-19/9ce44ac0-7c1d-4351-aade-0b99f053903c.png
3. team-collaboration: https://mgx-backend-cdn.metadl.com/generate/images/548493/2026-02-19/5c406f19-51ea-4fc6-a6a1-b4a6e21a505e.png
4. services-bg: https://mgx-backend-cdn.metadl.com/generate/images/548493/2026-02-19/c86e4219-f26c-491b-9e91-8cda06957326.png
5. payroll-service: https://mgx-backend-cdn.metadl.com/generate/images/548493/2026-02-19/1d59009a-9b9c-446d-8aa3-fe599e36881a.png
6. about-office: https://mgx-backend-cdn.metadl.com/generate/images/548493/2026-02-19/d22e1be4-2ad9-4bdd-a6cb-d0042cfdec81.png

---

## Ficheiros a Criar

1. `src/pages/Index.tsx` — Página principal (orquestra todas as secções)
2. `src/components/Navbar.tsx` — Navegação sticky com scroll effect
3. `src/components/HeroSection.tsx` — Hero com imagem, headline, CTA
4. `src/components/ServicesSection.tsx` — 5 cards de serviços
5. `src/components/DifferentiatorsSection.tsx` — 6 diferenciais com ícones
6. `src/components/PAMSection.tsx` — Plataforma PAM showcase
7. `src/components/AboutSection.tsx` — Sobre Nós + missão/visão
8. `src/components/ContactSection.tsx` — WhatsApp + Telefone + Email
9. `src/components/Footer.tsx` — Rodapé completo
10. `src/index.css` — Estilos globais, fontes Google
11. `index.html` — Meta tags, título, fontes