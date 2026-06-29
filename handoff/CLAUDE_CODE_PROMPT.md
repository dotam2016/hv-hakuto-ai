# Prompt cho Claude Code — Hakuto BIC Homepage

> Copy toàn bộ nội dung dưới đây và dán vào Claude Code.

---

Hãy xây dựng một trang chủ (homepage) production-ready cho **"Hakuto BIC"** — Business Incubation Center, một bộ phận của Hakuto Co., Ltd. (công ty thương mại B2B Nhật Bản về điện tử & hóa chất). Đây là một landing page B2B doanh nghiệp: sạch sẽ, rộng rãi, độ tương phản cao, đáng tin cậy. Toàn bộ nội dung bằng **tiếng Nhật**.

## Stack
- Dùng **React + Vite + TypeScript** (hoặc Next.js nếu bạn thấy phù hợp hơn).
- Styling bằng **Tailwind CSS**.
- Font: **Noto Sans JP** (Google Fonts, weights 400/500/700/900) cho text, **Roboto Mono** cho ngày tháng/số.
- Desktop-first, thiết kế ở khung **1440px**. Không cần làm mobile.
- Tách thành các component React rõ ràng: `Header`, `HeroSlider`, `AboutSection`, `BusinessAreas`, `FeaturedProducts`, `CaseStudies`, `NewsSection`, `Footer`.

## Design System
- Background chính: `#ffffff`; section xen kẽ: `#f9fafb`; footer: `#111827`.
- Text chính: `#111827`; text phụ: `#4b5563`.
- Accent / CTA: `#2563eb` (blue-600); hover: `#1d4ed8` (blue-700); card hover tint: `#eff6ff` (blue-50).
- H1: 56–64px / 700; H2: 36px / 700; H3: 20px / 500–700; body: 16px / 400.
- Section padding dọc: 80–96px. Card radius: 12–16px. Button radius: 6px. Max content width: **1280px** căn giữa.

## QUAN TRỌNG — Dùng đúng các URL ảnh này (Unsplash, không tự thay)

**Hero slider (3 slide, ảnh nền full-bleed, gradient overlay tối từ trái sang phải, tự động chuyển sau 6s + dots + mũi tên prev/next):**
- Slide 1: `https://images.unsplash.com/photo-1518770660439-4636190af475?w=1900&q=80&auto=format&fit=crop`
- Slide 2: `https://images.unsplash.com/photo-1581092160562-40aa08e78837?w=1900&q=80&auto=format&fit=crop`
- Slide 3: `https://images.unsplash.com/photo-1532187863486-abf9dbad1b69?w=1900&q=80&auto=format&fit=crop`

**About BIC — ảnh bên phải (rounded-xl, shadow, có card nổi đè lên góc dưới-trái):**
- `https://images.unsplash.com/photo-1581091226825-a6a2a5aee158?w=900&q=80&auto=format&fit=crop`

**Featured Products (3 card, ảnh top 16:9):**
- RFID トレーサビリティシステム: `https://images.unsplash.com/photo-1553413077-190dd305871c?w=900&q=80&auto=format&fit=crop`
- OEMコスメティクス開発: `https://images.unsplash.com/photo-1596462502278-27bfdc403348?w=900&q=80&auto=format&fit=crop`
- 農業IoTセンサーパッケージ: `https://images.unsplash.com/photo-1625246333195-78d9c38ad449?w=900&q=80&auto=format&fit=crop`

**News — bài nổi bật bên trái (ảnh lớn):**
- `https://images.unsplash.com/photo-1576091160550-2173dba999ef?w=900&q=80&auto=format&fit=crop`

**News — 4 bài nhỏ bên phải (lưới 2×2, mỗi bài có thumbnail riêng):**
- 展示会情報: `https://images.unsplash.com/photo-1625246333195-78d9c38ad449?w=600&q=80&auto=format&fit=crop`
- 導入事例: `https://images.unsplash.com/photo-1553413077-190dd305871c?w=600&q=80&auto=format&fit=crop`
- お知らせ: `https://images.unsplash.com/photo-1596462502278-27bfdc403348?w=600&q=80&auto=format&fit=crop`
- プレスリリース: `https://images.unsplash.com/photo-1581092918056-0c4c3acd3789?w=600&q=80&auto=format&fit=crop`

**Footer — ảnh nền (các đường ánh sáng uốn lượn như mạch điện), opacity ~0.16, blend luminosity, phủ overlay `#111827` để giữ nền tối:**
- `https://images.unsplash.com/photo-1620712943543-bcc4688e7485?w=1900&q=80&auto=format&fit=crop`

## Cấu trúc các section (trên xuống dưới)

### Header (fixed top, cao 64px)
- Trái: logo ô vuông bo góc `#2563eb` chữ "BIC" trắng + 2 dòng text: "BIC" và "ビジネスインキュベーションセンター｜伯東株式会社".
- Giữa: nav — ホーム / BICについて / 事業領域 / 製品・ソリューション / 導入事例 / ニュース (hover màu xanh).
- Phải: nút CTA "お問い合わせ" nền blue-600.
- Nền `rgba(255,255,255,0.92)` + backdrop blur + border dưới. Khi scroll > 12px thêm shadow nhẹ.

### Section 1 — Hero (100vh, min 640px)
- Badge viền mảnh: "BIC — ビジネスインキュベーションセンター".
- H1 slide 1: "新しいビジネスの可能性を、ともに切り拓く"
- Sub slide 1: "医療・農業・化粧品・オフィスなど多岐にわたる分野で、お客様の課題解決を支援します"
- Slide 2 — H1: "技術と知見で、次の産業を育てる" / sub: "半導体・電子部品の専門商社として培った技術力を、新たな事業領域へと展開していきます"
- Slide 3 — H1: "多分野の課題に、ひとつの答えを" / sub: "商社機能とメーカー機能を融合させ、お客様一社一社に最適なソリューションを提供します"
- CTA: "詳しく見る →" nền blue-600. Gradient overlay trái→phải `rgba(7,12,22,0.82)` → trong suốt. Dưới: dots phân trang + bộ đếm "01 / 03" + nút ← →.

### Section 2 — About BIC (nền trắng, 2 cột 60/40)
- Trái: label "ABOUT BIC" (xanh, letter-spaced), H2 "ビジネスインキュベーションセンターとは", đoạn mô tả 3–4 dòng về sứ mệnh BIC, 3 stat badge ("5+ 事業領域" / "100+ 取扱製品" / "BtoB 専門対応"), link "詳しく見る →".
- Phải: ảnh (URL ở trên) + card nổi "伯東グループの新事業創出部門".

### Section 3 — 事業領域 (nền `#f9fafb`)
- Header giữa: H2 "事業領域" + subtitle.
- Lưới 3×2 card (icon line-art xanh ở trên, H3, mô tả 2 dòng, link "詳しく見る →"). Hover: nền blue-50, shadow nâng, nhấc lên. Dùng icon line SVG đơn giản (stroke `currentColor`).
- 6 card: 医療・ヘルスケア / 化粧品・美容 / 農業・食品 / オフィス環境 / RFID・IoT / 製造・産業 (mô tả như spec gốc).

### Section 4 — 注目製品・ソリューション (nền trắng)
- Header trái + nút "すべて見る →". Lưới 3 cột: ảnh top, badge category xanh, H3, mô tả 2 dòng, link "詳しく見る →". Hover nhấc + shadow.

### Section 5 — 導入事例 (nền `#f9fafb`)
- Header giữa. 3 card: thanh màu 4px blue-600 trên cùng, badge ngành, H3, trích đoạn 2–3 dòng, link "事例を読む →".
- 製造業 — RFID導入で在庫管理工数を60%削減 / 化粧品メーカー — ODMパートナーとして新ブランド立ち上げを支援 / 農業法人 — IoTセンサーで農作物の収量を30%向上.

### Section 6 — ニュース (nền trắng) — layout đặc biệt
- Header + nút "ニュース一覧を見る →" bên phải.
- Lưới 2 cột: **trái** = 1 bài nổi bật (ảnh lớn 300px + badge "FEATURED", ngày, tag, H3, đoạn excerpt). **phải** = lưới 2×2 gồm 4 bài nhỏ, mỗi bài có thumbnail ~130px ở trên, rồi ngày + tag + tiêu đề.
- Bài nổi bật: 2026.06.20 · プレスリリース · "BIC、医療機器向け新ソリューションの提供を開始".
- 4 bài nhỏ: 2026.06.12 展示会情報 "「スマート農業EXPO 2026」に出展いたします" / 2026.05.28 導入事例 "大手物流企業様へのRFIDシステム導入事例を公開" / 2026.05.15 お知らせ "化粧品ODM事業の生産体制を拡充しました" / 2026.04.30 プレスリリース "農業IoT分野における新たな業務提携を発表".
- Màu tag: プレスリリース `#2563eb`, 展示会情報 `#0891b2`, 導入事例 `#7c3aed`, お知らせ `#6b7280` (badge viền outline).

### Footer (nền `#111827` + ảnh mạch điện nói trên)
- 3 cột: (1) logo BIC trắng + tagline + copyright "© 2026 Hakuto Co., Ltd. Business Incubation Center." (2) サイトマップ (list link, hover blue-400) (3) お問い合わせ (địa chỉ 〒160-0023 東京都新宿区西新宿1-1-1, TEL, nút outline "お問い合わせはこちら →"). Dòng dưới: プライバシーポリシー / 利用規約 / サイトポリシー.

## Yêu cầu chất lượng
- Không dùng placeholder — dùng đúng các URL ảnh ở trên.
- Hiệu ứng hover mượt cho card/nút/news row. Shadow và độ sâu thật.
- Code sạch, tách component, dễ thay nội dung (đưa data news/products/areas vào mảng riêng).
