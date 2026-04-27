# Play Store listing — Al-Maqlub (المقلوب)

Draft copy for Google Play Console "Main store listing" page. Play Console accepts separate translations per language — upload all three.

---

## Metadata (common to all languages)

- **Package name**: `org.workshopdiy.almaqlub`
- **Category**: `Books & Reference` (primary), `Education` (secondary if allowed)
- **Tags**: Islamic studies, Arabic, trilingual, education, al-Ghazali
- **Contact email**: `abdelhak.bourdim@gmail.com`
- **Website**: `https://workshop-diy.org`
- **Privacy policy URL**: REQUIRED — host a simple page (see template at end of this file).
- **Content rating**: Everyone (no violence, no gambling, no mature content).
- **Ads**: No.
- **In-app purchases**: No.
- **Data safety**: No data collected, no data shared.

---

## Arabic (ar) — primary

### App name (≤30 chars)
```
المقلوب
```

### Short description (≤80 chars)
```
الشعر المقلوب العربي — متحف ومنشئ ولعبة وقارئ
```

### Full description (≤4000 chars)
```
🔄 المقلوب

تطبيق أربعة في واحد لفن الشعر المقلوب العربي القديم. متحف يضم ١٠ قصائد مقلوبة كلاسيكية، استوديو تأليف مع رسم محور التماثل، لعبة ألغاز تفاعلية، وقارئ ذو اتجاهين. جزء من عائلة كلامي للأدوات العربية.

— من workshop-diy.org
```

---

## English (en)

### App name
```
Al-Maqlub — Al-Maqlub
```

### Short description
```
Arabic palindrome poetry — museum, creator, game, reciter
```

### Full description
```
🔄 Al-Maqlub

A four-in-one app for the ancient Arabic art of palindrome poetry. Museum of 10 verified classical palindromes, real-time composition studio with symmetry-axis animation, interactive puzzle game, and dual-direction reciter. Part of the Kalami Arabic tools family.

— From workshop-diy.org
```

---

## French (fr)

### App name
```
Al-Maqlub — Al-Maqlub
```

### Short description
```
Poésie palindrome arabe — musée, créateur, jeu, récitant
```

### Full description
```
🔄 Al-Maqlub

Application quatre-en-un pour l'art ancien de la poésie palindrome arabe. Musée de 10 palindromes classiques, studio de composition en temps réel avec animation d'axe de symétrie, jeu de puzzle interactif, et récitant bidirectionnel.

— De workshop-diy.org
```

---

## Graphics needed (minimum)

| Asset | Size | Source |
|---|---|---|
| App icon | 512×512 PNG | `store-assets/play-store-icon-512.png` (regenerate per book) |
| Feature graphic | 1024×500 PNG | `store-assets/feature-graphic.png` (render from `feature-graphic.html`) |
| Phone screenshots | min 2, 320–3840px, 16:9 portrait | Capture from emulator / real device |
| 7" tablet screenshots (optional) | min 2, 1024×600+ | Run emulator with tablet profile |

Screenshots to capture (book-specific — adjust list to actual app screens):
1. Home / cover / introduction
2. Main content navigation
3. Reading or interaction mode
4. Quiz or self-assessment (if applicable)
5. Theme switch (optional — shows the 3 variants)

---

## Privacy policy template

Copy to a public page (GitHub Pages works). Change email + date.

```
Privacy Policy — Al-Maqlub
Last updated: 2026-04-27

The Al-Maqlub app does not collect, store, transmit, or share any personal
data. All content is bundled with the app and runs entirely on your device.
The app does not use analytics, advertising networks, crash reporters, or
third-party SDKs.

The app requires no special permissions beyond internet access, which is
used only to load the occasional external link (e.g. workshop-diy.org) if
you tap it — never silently in the background.

If you have questions, contact: abdelhak.bourdim@gmail.com
```
