# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

---

## Projekt

Rebuild + premium redesign strony **jurex-autogaz.pl** – warsztatu LPG w Zgierzu/Łodzi.

**Faza 1 (UKOŃCZONA):** Wierny klon oryginału – 4 osobne strony HTML.  
**Faza 2 (NASTĘPNA):** Premium redesign – nowoczesny, animowany, dark-theme.

---

## Uruchamianie

Projekt to czysty HTML/CSS/JS – **bez build stepu, bez npm**.

```
# Opcja 1: otwórz bezpośrednio
start index.html

# Opcja 2: Live Server w VS Code (zalecane – hot reload)
# Kliknij "Go Live" w pasku statusu

# Opcja 3: screenshot przez Playwright (weryfikacja)
cd C:\Users\admini\AppData\Local\Temp\claude\...\scratchpad
node <skrypt>.js
```

Do robienia screenshotów weryfikacyjnych używaj Playwright (node + pakiet `playwright` zainstalowany w katalogu scratchpad).

---

## Architektura klonu (Faza 1)

### Struktura plików

```
index.html        ← O FIRMIE (strona główna)
benzyna-gaz.html  ← BENZYNA GAZ
cennik.html       ← CENNIK
kontakt.html      ← KONTAKT
css/style.css     ← NIEUŻYWANE przez klon (zarezerwowane na Fazę 2)
js/main.js        ← NIEUŻYWANE przez klon (zarezerwowane na Fazę 2)
```

### Jak działa klon

Klon **ładuje CSS, JS i obrazy bezpośrednio z serwera oryginału** (`www.jurex-autogaz.pl`), dzięki czemu wygląda identycznie bez lokalnych assetów:

```html
<!-- Motyw Artisteer – CSS z oryginału -->
<link rel="stylesheet" href="https://www.jurex-autogaz.pl/wp-content/themes/jurex_/style.css" />
<link rel="stylesheet" href="https://www.jurex-autogaz.pl/wp-content/themes/jurex_/style.responsive.css" />

<!-- jQuery + skrypty oryginału (dodają klasę .desktop do <html>) -->
<script src="https://www.jurex-autogaz.pl/wp-content/themes/jurex_/jquery.js"></script>
<script src="https://www.jurex-autogaz.pl/wp-content/themes/jurex_/script.js"></script>
```

Klasa `.desktop` na `<html>` (dodawana dynamicznie przez `script.js`) aktywuje layout 1000px. Bez niej strona przechodzi w tryb responsive.

### Nawigacja między stronami

Każda strona ma w `<nav>` klasę `active` ustawioną na właściwym `<li>`. Linki są **relatywne** (`href="kontakt.html"`), nie absolutne.

### Obrazy

Wszystkie obrazy to absolutne URL-e do `jurex-autogaz.pl/wp-content/uploads/`. Nie ma lokalnych kopii obrazów.

---

## Dane firmy (niezmienne przy redesignie)

| | |
|---|---|
| **Adres** | 95-100 Zgierz, ul. Przerwy-Tetmajera 19 |
| **Tel.** | (42) 716 09 55 · 606 329 701 · 601 075 906 |
| **Email** | biuro@jurex-autogaz.pl |
| **Godziny** | Pon–Pt 8:00–17:00, Sob 8:00–13:00 |
| **Marki** | KME, STAG, AG CENTRUM, SOLARIS DIESEL |
| **Gwarancja** | 2 lata lub 50 000 km |

---

## Faza 2 – Premium redesign (wytyczne)

### Stack docelowy

- HTML5 + CSS3 (własne, zastępują styl Artisteer)
- Animacje: **AOS** (Animate On Scroll) lub **GSAP ScrollTrigger**
- Fonty: Google Fonts – **Montserrat** (nagłówki) + **Inter** (treść)
- Ikony: Font Awesome lub Heroicons

### Paleta kolorów

| Rola | Hex |
|---|---|
| Tło główne | `#0A0E1A` |
| Akcent (CTA, wyróżnienia) | `#FF6B00` |
| Tekst główny | `#FFFFFF` |
| Tekst drugorzędny | `#94A3B8` |

### Docelowa struktura stron (single-page lub multi-page)

1. **Navbar** – sticky, blur-backdrop po scroll, logo lewo, menu prawo, CTA button
2. **Hero** – fullscreen, gradient/obraz tła, animowany headline, 2× CTA
3. **Statystyki** – animowane liczniki (25+ lat, liczba klientów, marki)
4. **O firmie** – 2 kolumny: tekst + grafika
5. **Usługi** – grid 6 kart z hover: lift + glow
6. **Marki** – logo strip / marquee
7. **Cennik** – karty z wariantami
8. **Obszar działania** – mapa lub tagi miast
9. **Kontakt** – formularz + dane + iframe Google Maps
10. **Footer** – logo, linki, dane, copyright

### Obowiązkowe efekty animacyjne

- Tekst hero: typewriter lub reveal z dołu
- Sekcje przy scroll: fade + slide-up (AOS `data-aos="fade-up"`)
- Liczniki: counter-up przy wejściu w viewport
- Karty usług: `transform: translateY(-8px)` + `box-shadow` glow na hover
- Navbar: `backdrop-filter: blur(12px)` po scroll > 50px
- Przyciski CTA: shimmer lub pulse keyframe

### Zasady przy redesignie

- Nie usuwaj żadnych danych kontaktowych ani treści merytorycznych
- Mobile-first: breakpointy 640 / 768 / 1024 / 1280px
- Po każdej istotnej zmianie wizualnej: **zrób screenshot i oceń** przed kontynuacją
- Weryfikuj na: desktop 1440px · tablet 768px · mobile 375px
