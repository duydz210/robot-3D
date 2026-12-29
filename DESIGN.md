# DESIGN.md — Robot Trợ Lý 3D (AI Lab Style)

## 1. Aesthetic Direction
- **Theme**: Clean, bright, futuristic **AI Lab / Editorial Tech**.
- **Mood**: Minimalist, approachable, high-trust, with crisp contrast between pure white surfaces, coral-red accents, and cyan holographic robot details.
- **Điểm nhấn duy nhất**: robot là nhân vật chính; nền và card giữ yên tĩnh.

## 2. Color Palette

### Light Mode (Primary)
| Token | Value | Usage |
| :--- | :--- | :--- |
| `--bg` | `#f5f6fa` | Base canvas background |
| `--bg-accent` | `#ffffff` | Radial center highlight |
| `--surface` | `rgba(255, 255, 255, 0.94)` | Speech bubble & floating cards |
| `--surface-border` | `rgba(15, 23, 42, 0.08)` | Subtle card & bubble borders |
| `--ink` | `#0f172a` | Primary headings & body text |
| `--ink-muted` | `#64748b` | Subtitles & secondary labels |
| `--accent` | `#ef4444` | Coral-red icon badges & highlights |
| `--tech-cyan` | `#38e8ff` | Robot wireframe & eye/core glow |

### Dark Mode
| Token | Value | Usage |
| :--- | :--- | :--- |
| `--bg` | `#0b1120` | Deep space navy background |
| `--bg-accent` | `#131c31` | Radial center highlight |
| `--surface` | `rgba(30, 41, 59, 0.88)` | Translucent dark cards & bubble |
| `--ink` | `#f8fafc` | Primary text |
| `--accent` | `#f87171` | Soft coral-red accent |

## 3. Typography
- **Font Family**: `'Be Vietnam Pro', system-ui, -apple-system, sans-serif`
- **Hierarchy**:
  - Header Title: `1.15rem`, `700` weight, tight tracking (`-0.01em`).
  - Speech Bubble: `1rem`, `500` weight, `1.45` line-height.
  - 3D Service Card Title: `34px` bold (`#0f172a`).
  - 3D Service Card Subtitle: `25px` regular (`#475569`).

## 4. Layout & Spatial Architecture
- **Full-Viewport Stage**: `100vh` flex column with zero scrollbars.
- **Background**: Subtle radial light gradient + faint geometric grid lines (hình lục giác mờ, opacity ≤ 0.06).
- **Speech Bubble**: Positioned above/right of the robot's head with a clean white surface, soft diffused shadow, and a bottom-left pointer tail.
- **Floating 3D Service Cards**: 6 cards arranged symmetrically (3 left, 3 right), hover scale `1.07x`, red border highlight, robot look-at + pointing.

| Card | Mô tả | Mini widget |
| :--- | :--- | :--- |
| AI Chatbox | Trợ lý tư vấn 24/7 | 3 chấm đang gõ |
| AI Analytics | Phân tích SEO website | Cột tăng dần |
| TextPro AI | Xử lý văn bản thông minh | Nhãn `Aa → aA` |
| AI Content | Viết bài chuẩn SEO | 2 dòng chữ giả |
| AI Logo | Phân tích thương hiệu | Vòng điểm `92` |
| AI Image | Nén & đổi định dạng ảnh | Thanh tiến trình `-78%` |

## 5. Robot Model (`robot.glb`)
- Dựng từ lưới gốc, khoảng 296 nghìn tam giác, giữ normal gốc, trọng số xương đã làm mượt. Nén meshopt (cần `MeshoptDecoder`).
- Animation: `idle`, `wave`, `nod` (chỉ cổ, đầu, ngực cử động), `phone` (chân đứng yên, tay đặt cạnh tai).

## 6. Tương tác
| Trạng thái | Hiệu ứng |
| :--- | :--- |
| Nghỉ | `idle` |
| Không thao tác 30 giây | `wave` |
| Click robot | `nod` |
| Click card AI Chatbox | `phone` |
| Hover robot | Dải quét, viền cyan, cổ và đầu nhìn theo chuột |
| Hover card | Đầu quay về phía card |
