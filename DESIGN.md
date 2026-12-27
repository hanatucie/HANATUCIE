# Hệ thống thiết kế — Tô Bạch Minh (HanaTucie)

## 1. Định hướng thương hiệu (Brand Direction)
Lấy cảm hứng trực tiếp từ tài nguyên thật trong dự án:
- **Violet / Amethyst (`#A78BFA` / `#7C3AED`)** từ `images/icon-tim.gif`.
- **Sakura Rose (`#F472B6` / `#EC4899`)** từ `images/icon-hong.gif`.
- **Starlight Gold (`#F5C451`)** từ ánh sáng vàng trên video nền `bg.mp4`.
- **Deep Astral Indigo (`#0B0D1A`)** làm nền mặc định (Dark Cosmic Mode) giúp nổi bật nhân vật, QR, thẻ dịch vụ và video nền; hỗ trợ thêm **Frost Lavender Light Mode (`#F6F7FC`)** qua nút chuyển giao diện.

## 2. Kiến trúc Token 3 lớp (Three-Layer Tokens)
1. **Primitive**: Bảng màu gốc `--p-violet-*`, `--p-rose-*`, `--p-gold-*`, `--p-emerald-*`, `--p-slate-*`.
2. **Semantic**: Vai trò theo theme (`--bg`, `--bg-elevated`, `--bg-card`, `--text`, `--text-muted`, `--border`, `--accent`, `--accent-soft`, `--success`, `--danger`, `--ring`).
3. **Component**: Token chuyên biệt cho topbar, card, button, stepper, QR frame, order receipt và BGM dock.

## 3. Typography
- **Display & UI**: `Be Vietnam Pro` (400, 500, 600, 700, 800) — hỗ trợ dấu tiếng Việt sắc nét, hiện đại.
- **Data / Code / Price**: `JetBrains Mono` (500, 700) kết hợp `font-variant-numeric: tabular-nums` chỉ dành cho mã đơn Base32, STK MoMo, UID, thời lượng nhạc và giá tiền.

## 4. Nguyên tắc UX & Accessibility
- Không dùng emoji làm icon giao diện — toàn bộ dùng SVG đồng nhất nét (`stroke-width: 1.75–2`).
- Độ tương phản chữ chính/phụ đạt chuẩn ≥ 4.5:1 trên cả hai chế độ sáng/tối.
- Khung QR luôn giữ nền trắng tinh (`#FFFFFF`) để quét mã ổn định trong mọi chế độ.
- Hỗ trợ đầy đủ điều hướng bàn phím (`/` mở tìm kiếm, mũi tên chọn gợi ý, `Escape` đóng popup, `focus-visible` rõ nét).
- Tôn trọng `prefers-reduced-motion: reduce` (tắt chuyển động lặp và video nền).
- Giữ nguyên toàn bộ logic mã hóa đơn hàng Base32 (`TAGS`, `GROUPS`, `LOCKED`, `encodeOrder`), số tài khoản MoMo, mã giảm giá `HANATUCIE`, đường dẫn và danh sách nhạc `music/`.
