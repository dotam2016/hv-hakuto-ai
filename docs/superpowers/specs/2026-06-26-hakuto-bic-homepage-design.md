# Hakuto BIC — Homepage Demo Design Spec
**Date:** 2026-06-26  
**Project:** Hakuto Business Incubation Center (BIC) — Trang chủ Demo  
**Status:** Draft — Pending Implementation

---

## 1. Bối Cảnh Dự Án

### Khách hàng
**Hakuto Co., Ltd.** — Bộ phận Business Incubation Center (BIC)  
- Đơn vị mới thành lập, chuyên tạo ra và hỗ trợ các lĩnh vực kinh doanh mới
- Lĩnh vực: Y tế, Mỹ phẩm, Nông nghiệp, Văn phòng, RFID và nhiều hơn nữa
- Hiện chưa có trang web riêng, tách biệt khỏi corporate site của tập đoàn

### Mục tiêu Website
- Tiếp cận theo hướng **「コト売り」** (bán giải pháp) thay vì 「モノ売り」 (bán sản phẩm)
- Tăng inquiry và tư vấn từ khách hàng B2B mới
- Tăng cường brand image của Hakuto Group trong mảng đa lĩnh vực

### Phạm vi Bản Demo
Bản demo này bao gồm **một file HTML duy nhất** chạy trực tiếp trên trình duyệt, tập trung vào trang chủ với 6 sections chính.

---

## 2. Tech Stack

| Thư viện | Phiên bản | Nguồn | Vai trò |
|---|---|---|---|
| **Tailwind CSS** | v3 (Play CDN) | `cdn.tailwindcss.com` | Utility-first styling toàn bộ layout |
| **Swiper.js** | v11 | `cdn.jsdelivr.net` | Hero slider tự động, touch-enabled |
| **AOS.js** | v2 | `cdn.jsdelivr.net` | Scroll-triggered animations |
| **Noto Sans JP** | — | Google Fonts CDN | Typography chuẩn tiếng Nhật |
| **Vanilla JS** | ES6 | Inline `<script>` | Mobile drawer toggle, scroll behavior |

**Không cần build step** — mở `index.html` trực tiếp trên trình duyệt là chạy được.

---

## 3. Cấu Trúc File

```
hakuto-bic/
└── index.html          ← toàn bộ demo (HTML + inline Tailwind + JS)
```

---

## 4. Thiết Kế Màu Sắc & Typography

### Color Palette
| Token | Giá trị | Dùng cho |
|---|---|---|
| `white` | `#ffffff` | Nền chính, card background |
| `gray-50` | `#f9fafb` | Nền alternate sections |
| `gray-100` | `#f3f4f6` | Nền section phụ |
| `gray-600` | `#4b5563` | Body text phụ |
| `gray-900` | `#111827` | Heading chính, body text |
| `blue-600` | `#2563eb` | Primary accent, CTA buttons |
| `blue-700` | `#1d4ed8` | Hover state của blue-600 |
| `blue-50` | `#eff6ff` | Card hover background nhẹ |

### Typography (Noto Sans JP)
```html
<link href="https://fonts.googleapis.com/css2?family=Noto+Sans+JP:wght@300;400;500;700&display=swap" rel="stylesheet">
```

| Element | Font Weight | Tailwind Class |
|---|---|---|
| H1 (Hero title) | 700 | `text-4xl md:text-6xl font-bold` |
| H2 (Section title) | 700 | `text-3xl font-bold` |
| H3 (Card title) | 500 | `text-xl font-medium` |
| Body text | 400 | `text-base font-normal` |
| Caption / meta | 300 | `text-sm font-light` |

---

## 5. Layout & Navigation

### 5.1 Header (Fixed Top)
- **Position:** `fixed top-0 left-0 right-0 z-50`
- **Height:** `h-16` (64px)
- **Background:** `bg-white/95 backdrop-blur-sm` — hơi trong suốt khi ở hero, đặc khi scroll
- **Shadow:** xuất hiện sau khi scroll > 10px: `shadow-sm`
- **Border bottom:** `border-b border-gray-100`

**Cấu trúc Header (Desktop):**
```
[Logo + BIC テキスト]   [ホーム] [BICについて] [事業領域] [製品・ソリューション] [導入事例] [ニュース]   [お問い合わせ ▶]
```

**Cấu trúc Header (Mobile `md:` breakpoint):**
```
[☰ Hamburger]   [Logo BIC]   [お問い合わせ]
```

- Nav links desktop: `text-sm font-medium text-gray-700 hover:text-blue-600 transition-colors`
- CTA button: `bg-blue-600 text-white px-4 py-2 rounded text-sm hover:bg-blue-700`
- Smooth scroll khi click nav link (scroll-behavior: smooth)

### 5.2 Mobile Drawer
- **Trigger:** Hamburger icon (3 lines → X khi mở)
- **Drawer:** Slides từ trái, width `w-72` (288px), `bg-white`, full height
- **Overlay:** `fixed inset-0 bg-black/40 backdrop-blur-sm z-40` — dimmed + blur
- **Z-index:** Drawer `z-50`, overlay `z-40`, content `z-0`
- **Đóng:** Click overlay hoặc click X trên drawer
- **Transition:** `transform translate-x-0` / `-translate-x-full` với `transition-transform duration-300`

Nội dung drawer (mobile):
```
[Logo BIC]
─────────────
ホーム
BICについて
事業領域
製品・ソリューション
導入事例
ニュース
─────────────
[お問い合わせ ▶]
```

---

## 6. Sections — Chi Tiết

### Section 1: Hero Slider (Swiper)

**Vị trí:** Ngay dưới header, `mt-16` để không bị header che  
**Chiều cao:** `h-screen` (100vh)  
**Thư viện:** Swiper.js v11

**Swiper Config:**
```js
{
  loop: true,
  autoplay: { delay: 5000, disableOnInteraction: false },
  effect: 'fade',
  pagination: { el: '.swiper-pagination', clickable: true },
  navigation: { nextEl: '.swiper-button-next', prevEl: '.swiper-button-prev' }
}
```

**Mỗi slide gồm:**
- Background image full-cover (placeholder từ Unsplash — technology/electronics theme)
  - Slide 1: `https://images.unsplash.com/photo-1518770660439-4636190af475` (circuit board)
  - Slide 2: `https://images.unsplash.com/photo-1581091226825-a6a2a5aee158` (lab/tech)
  - Slide 3: `https://images.unsplash.com/photo-1485827404703-89b55fcc595e` (innovation)
- Gradient overlay: `bg-gradient-to-r from-black/60 to-transparent`
- Text block (căn trái, giữa theo chiều dọc):
  - Badge: `BIC — ビジネスインキュベーションセンター`
  - H1: Tagline tiếng Nhật (khác nhau mỗi slide)
  - Paragraph: Mô tả ngắn
  - CTA: `[詳しく見る →]` button

**Nội dung 3 slides:**
| | Slide 1 | Slide 2 | Slide 3 |
|---|---|---|---|
| **Tagline** | 新しいビジネスの可能性を、ともに切り拓く | テクノロジーと専門知識で、課題を解決する | 多様な領域で、革新的なソリューションを提供 |
| **Sub** | 医療・農業・化粧品・オフィスなど多岐にわたる分野で、お客様の課題解決を支援します | 半導体・電子部品の知見と化学技術を融合し、最適なソリューションをご提案します | BICは伯東グループの新事業創出部門として、幅広い産業に革新をもたらします |

### Section 2: About BIC (BICについて)

**Layout:** 2 cột (desktop) — Text trái / Visual phải  
**Nền:** `bg-white`  
**AOS:** `data-aos="fade-up"` trên toàn section

Nội dung:
- Badge: `ABOUT BIC`
- H2: `ビジネスインキュベーションセンターとは`
- Đoạn text: Giới thiệu BIC, mission, phương châm コト売り
- 3 icon stats ngang:
  - `5+` 事業領域
  - `100+` 取扱製品
  - `BtoB` 専門対応

Visual phải: Placeholder image (modern office / tech lab) với border radius

### Section 3: 事業領域 (Business Areas)

**Layout:** Grid 3 cột desktop / 2 cột tablet / 1 cột mobile  
**Nền:** `bg-gray-50`  
**AOS:** Mỗi card `data-aos="fade-up"` với `data-aos-delay` tăng dần 0/100/200/300/400/500ms

**6 Cards:**
| Icon | Tiêu đề | Mô tả ngắn |
|---|---|---|
| 🏥 | 医療・ヘルスケア | 医療機器・診断機器向けの電子部品および専門ソリューション |
| 💄 | 化粧品・美容 | ODM対応の化粧品開発から製造までトータルサポート |
| 🌾 | 農業・食品 | スマート農業を支えるセンサー・制御技術の導入支援 |
| 🏢 | オフィス環境 | 快適なオフィス環境を実現する音響・空間ソリューション |
| 📡 | RFID・IoT | 資産管理・物流効率化に向けたRFIDシステム構築 |
| ⚙️ | 製造・産業 | 製造業の自動化・スマート化を支援するFA機器の提案 |

Card style: `bg-white rounded-xl p-6 shadow-sm hover:shadow-md hover:bg-blue-50 transition-all duration-300`

### Section 4: 注目製品・ソリューション (Featured Products)

**Layout:** Grid 3 cột desktop / 1 cột mobile  
**Nền:** `bg-white`  
**AOS:** Cards lẻ `data-aos="fade-right"`, cards chẵn `data-aos="fade-left"`, delay 100ms/card

**3 Product Cards:**
| | Card 1 | Card 2 | Card 3 |
|---|---|---|---|
| **Tag** | RFID | 化粧品ODM | スマート農業 |
| **Title** | RFIDトレーサビリティシステム | OEMコスメティクス開発 | 農業IoTセンサーパッケージ |
| **Desc** | 製造・物流ラインの資産追跡を効率化する統合型RFIDソリューション | 少量多品種対応のODMコスメ開発。処方から製造・パッケージまで一貫対応 | 土壌・気象データをリアルタイム収集し、収量最大化を支援するIoTパッケージ |

Card style: Image trên (aspect ratio 16/9, placeholder) + content dưới, tag badge màu blue, `[詳しく見る →]` link

### Section 5: 導入事例 (Case Studies)

**Layout:** Grid 3 cột desktop / 1 cột mobile  
**Nền:** `bg-gray-50`  
**AOS:** `data-aos="zoom-in"` mỗi card, delay 0/150/300ms

**3 Case Study Cards:**
| | Case 1 | Case 2 | Case 3 |
|---|---|---|---|
| **Industry** | 製造業 | 化粧品メーカー | 農業法人 |
| **Title** | RFID導入で在庫管理工数を60%削減 | ODMパートナーとして新ブランド立ち上げを支援 | IoTセンサーで農作物の収量を30%向上 |
| **Desc** | 大手製造メーカーの複数工場にまたがる在庫管理をRFIDで統合し、年間工数を大幅削減... | 化粧品の企画から処方開発・製造まで一気通貫でサポートし、6ヶ月でブランド立ち上げを実現... | 露地栽培農場にIoTセンサーを展開し、気象・土壌データの最適化で収量30%改善を達成... |

Card style: Top bar màu blue-600 (4px), `bg-white rounded-xl p-6 shadow-sm`, Industry badge

### Section 6: ニュース (News)

**Layout:** List dạng bảng — full width  
**Nền:** `bg-white`  
**AOS:** Mỗi item `data-aos="fade-up"` stagger 50ms

**5 News Items** (mỗi item gồm: Date / Tag / Title):
```
2026.06.20  [プレスリリース]  BICが農業IoTソリューションの新パッケージを発表
2026.06.10  [展示会情報]     JAPAN IT WEEK 2026に出展いたします
2026.05.28  [導入事例]       RFIDシステム導入事例を公開しました
2026.05.15  [お知らせ]       化粧品ODMサービスのラインナップを拡充しました
2026.04.30  [プレスリリース]  ビジネスインキュベーションセンター公式サイトを開設
```

Bottom: `[ニュース一覧を見る →]` button

---

## 7. Footer

**Nền:** `bg-gray-900 text-white`  
**Layout:** 3 cột (desktop) / 1 cột (mobile)

Cột 1: Logo + Tagline + Copyright  
Cột 2: Links — BICについて / 事業領域 / 製品・ソリューション / 導入事例 / ニュース  
Cột 3: Contact info + `[お問い合わせはこちら]` button

Copyright line: `© 2026 伯東株式会社 ビジネスインキュベーションセンター All Rights Reserved.`

---

## 8. Accessibility (a11y)

| Yêu cầu | Cách thực hiện |
|---|---|
| Semantic HTML | `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>` |
| ARIA labels | `aria-label` trên nav, drawer, buttons |
| Keyboard navigation | Drawer đóng khi nhấn `Escape`, focus trap trong drawer |
| Alt text | `alt` đầy đủ trên tất cả `<img>` |
| Color contrast | Text trên nền đáp ứng WCAG AA (ratio ≥ 4.5:1) |
| `lang` attribute | `<html lang="ja">` |
| Skip link | `<a href="#main-content" class="sr-only focus:not-sr-only">` |
| Button labels | Icon-only buttons có `aria-label` |
| Focus visible | Tailwind `focus:ring-2 focus:ring-blue-500` |

---

## 9. SEO (Cấu Trúc HTML)

```html
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>ビジネスインキュベーションセンター | 伯東株式会社</title>
  <meta name="description" content="伯東BICは医療・化粧品・農業・RFIDなど多彩な領域でソリューションを提供する新事業創出部門です。">
  <meta property="og:title" content="ビジネスインキュベーションセンター | 伯東株式会社">
  <meta property="og:description" content="コト売りの視点で、お客様の課題を解決します。">
  <meta property="og:type" content="website">
  <link rel="canonical" href="https://bic.hakuto.co.jp/">
</head>
```

Heading hierarchy:
```
h1 (Hero — 1 per page, in first slide)
  h2 (BICについて)
  h2 (事業領域)
    h3 (各カード title)
  h2 (注目製品・ソリューション)
    h3 (各製品 title)
  h2 (導入事例)
    h3 (各事例 title)
  h2 (ニュース)
```

---

## 10. AOS Configuration

```js
AOS.init({
  duration: 700,
  easing: 'ease-out-cubic',
  once: true,        // animation chỉ chạy 1 lần khi scroll vào
  offset: 80,        // trigger khi element cách bottom viewport 80px
  delay: 0
});
```

---

## 11. Responsive Breakpoints (Tailwind)

| Breakpoint | Width | Layout thay đổi |
|---|---|---|
| `sm` | 640px | Grid 2 cột cho Business Areas |
| `md` | 768px | Header full nav hiện / Hamburger ẩn |
| `lg` | 1024px | Grid 3 cột cho cards, 2 cột cho About BIC |
| `xl` | 1280px | Max content width `max-w-7xl mx-auto` |

---

## 12. Không Nằm Trong Phạm Vi Demo Này

- Trang con (chỉ làm trang chủ)
- Form liên hệ functional (chỉ UI, không có backend)
- CMS integration
- SEO tracking / Analytics
- Đa ngôn ngữ (chỉ tiếng Nhật)
- Ảnh thực tế (dùng Unsplash placeholder)
