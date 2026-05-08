---
version: alpha
name: FitPulse
description: Fitness & Gym con IA — Entrenamiento personalizado, rutinas adaptativas, nutrición inteligente. Dark-mode-first con energia deportiva, acentos rojo-fuego y tipografia bold compressed.
colors:
  primary: "#0a0a0f"
  secondary: "#141419"
  tertiary: "#1c1c24"
  surface: "#12121a"
  accent: "#ff2d55"
  accent-hover: "#ff4d75"
  accent-glow: "rgba(255,45,85,0.15)"
  success: "#30d158"
  warning: "#ff9f0a"
  text-primary: "#f5f5f7"
  text-secondary: "#a1a1a6"
  text-muted: "#636366"
  border: "rgba(255,255,255,0.06)"
  border-hover: "rgba(255,45,85,0.3)"
typography:
  h1:
    fontFamily: "Inter"
    fontSize: "clamp(2.5rem, 5vw, 4rem)"
    fontWeight: 800
    lineHeight: 1.05
    letterSpacing: "-0.04em"
  h2:
    fontFamily: "Inter"
    fontSize: "clamp(1.8rem, 3.5vw, 2.5rem)"
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: "-0.03em"
  h3:
    fontFamily: "Inter"
    fontSize: "clamp(1.2rem, 2vw, 1.5rem)"
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: "-0.02em"
  body-lg:
    fontFamily: "Inter"
    fontSize: "1.125rem"
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: "-0.01em"
  body:
    fontFamily: "Inter"
    fontSize: "1rem"
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: "0"
  caption:
    fontFamily: "Inter"
    fontSize: "0.875rem"
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: "0.01em"
  mono:
    fontFamily: "JetBrains Mono"
    fontSize: "0.8rem"
    fontWeight: 500
    lineHeight: 1.5
    letterSpacing: "0"
rounded:
  sm: "6px"
  md: "10px"
  lg: "16px"
  xl: "24px"
  full: "9999px"
spacing:
  xs: "4px"
  sm: "8px"
  md: "16px"
  lg: "24px"
  xl: "40px"
  xxl: "64px"
  xxxl: "96px"
shadows:
  sm: "0 2px 8px rgba(0,0,0,0.4)"
  md: "0 4px 20px rgba(0,0,0,0.5)"
  lg: "0 8px 40px rgba(0,0,0,0.6)"
  glow: "0 0 30px rgba(255,45,85,0.2)"
  glow-lg: "0 0 60px rgba(255,45,85,0.15)"
gradients:
  hero: "linear-gradient(135deg, #0a0a0f 0%, #1a0a10 50%, #0a0a0f 100%)"
  accent: "linear-gradient(135deg, #ff2d55 0%, #ff6b35 100%)"
  card: "linear-gradient(180deg, rgba(255,255,255,0.03) 0%, rgba(255,255,255,0) 100%)"
  cta: "linear-gradient(135deg, #ff2d55 0%, #ff4d75 50%, #ff6b35 100%)"
components:
  button-primary:
    background: "linear-gradient(135deg, #ff2d55 0%, #ff6b35 100%)"
    textColor: "#ffffff"
    rounded: "10px"
    padding: "14px 32px"
    fontWeight: 700
    fontSize: "1rem"
    shadow: "0 4px 20px rgba(255,45,85,0.3)"
  button-secondary:
    background: "rgba(255,255,255,0.05)"
    textColor: "#f5f5f7"
    rounded: "10px"
    padding: "14px 32px"
    fontWeight: 600
    fontSize: "1rem"
    border: "1px solid rgba(255,255,255,0.1)"
  card:
    background: "linear-gradient(180deg, rgba(255,255,255,0.03) 0%, rgba(255,255,255,0.01) 100%)"
    border: "1px solid rgba(255,255,255,0.06)"
    rounded: "16px"
    padding: "32px"
  card-hover:
    border: "1px solid rgba(255,45,85,0.3)"
    shadow: "0 8px 40px rgba(255,45,85,0.1)"
  input:
    background: "rgba(255,255,255,0.04)"
    border: "1px solid rgba(255,255,255,0.08)"
    textColor: "#f5f5f7"
    rounded: "10px"
    padding: "12px 16px"
  badge:
    background: "rgba(255,45,85,0.1)"
    textColor: "#ff2d55"
    rounded: "9999px"
    padding: "4px 12px"
    fontSize: "0.75rem"
    fontWeight: 600
---

## Overview

FitPulse es una plataforma de fitness con IA que se siente como un entrenador personal de élite en tu bolsillo. El diseño es dark-mode-first con energía deportiva: fondos casi negros (#0a0a0f) que hacen explotar el rojo-fuego del acento (#ff2d55). La tipografía Inter en weights bold (700-800) con letter-spacing negativo crea headlines comprimidos y potentes, como un grito de guerra en el gimnasio. Cada elemento transmite fuerza, precisión y resultados.

La estética combina la oscuridad controlada de Linear con la energía bruta del fitness de élite. No es un diseño "bonito" — es un diseño que te hace querer entrenar.

## Colors

- **Primary (#0a0a0f):** Fondo principal — negro profundo con tinte cálido, como un gimnasio a oscuras con luces de neón.
- **Accent (#ff2d55):** Rojo-fuego — el color de la adrenalina, el esfuerzo, el pulso acelerado. Único acento cromático.
- **Accent Gradient (ff2d55 → ff6b35):** Gradiente de fuego para CTAs principales — de rojo intenso a naranja explosivo.
- **Text Primary (#f5f5f7):** Blanco cálido para máxima legibilidad sobre fondos oscuros.
- **Text Secondary (#a1a1a6):** Gris plateado para texto de apoyo.
- **Border (rgba 255,255,255,0.06):** Bordes casi invisibles que definen sin distraer.
- **Success (#30d158):** Verde para logros, streaks, completados.

## Typography

- **Inter** como fuente única — de 400 (body) a 800 (display).
- **Display headlines:** weight 800, letter-spacing -0.04em, line-height 1.05. Compresión extrema para máximo impacto.
- **Body:** weight 400, line-height 1.6, letter-spacing 0. Legibilidad limpia.
- **JetBrains Mono** para datos numéricos (pesos, repeticiones, métricas).
- Jerarquía agresiva: los headlines DOMINAN la pantalla.

## Layout

- **Max-width:** 1200px centrado
- **Secciones:** Full-width con padding lateral responsive (24px mobile, 64px desktop)
- **Grid de features:** 3 columnas desktop → 2 tablet → 1 mobile
- **Hero:** Full-height (min 90vh) con contenido centrado verticalmente
- **Spacing vertical entre secciones:** 80-96px desktop, 48-64px mobile

## Secciones

1. **Hero:** Headline masivo "Entrenamiento con IA que se adapta a ti", subtítulo con propuesta de valor, CTA primario (gradient fire), stats flotantes (10k+ usuarios, 98% satisfacción)
2. **Social Proof:** Logos de marcas/medios + métricas animadas
3. **Problema:** "Los entrenamientos genéricos no funcionan" — 3 pain points con iconos
4. **Solución/Features:** 4 cards con iconos animados — Rutinas IA, Nutrición, Progreso, Comunidad
5. **Programas:** 4 cards de programas (Hipertrofia/Definición/Fuerza/Funcional) con precios
6. **Planes:** 3 tiers (Starter/Pro/Elite) con toggle mensual/anual
7. **Testimonials:** 3 cards con fotos, nombres, resultados reales
8. **FAQ:** 5 preguntas con accordion
9. **CTA Final:** Sección full-width con gradient fire + botón
10. **Footer:** Links, social, legal

## Motion

- Scroll reveal con fade-up (intersection observer)
- Contadores animados en stats
- Hover effects con glow rojo en cards
- Partículas sutiles en hero (puntos de luz flotantes)
- Transiciones suaves (0.3s ease-out)
- Respetar prefers-reduced-motion

## Unique Elements

- **Pulse indicator:** Punto rojo pulsante junto al logo (como un latido)
- **Metric cards:** Numeros grandes en mono font con label pequeño
- **Program cards:** Cada programa tiene un icono unico y un color sutil de fondo
- **Gradient fire CTAs:** Los botones principales tienen gradiente rojo→naranja con glow
- **Dark glass cards:** Cards con fondo translúcido y blur sutil
