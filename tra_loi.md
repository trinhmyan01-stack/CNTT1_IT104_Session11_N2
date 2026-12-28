## (1) Bề rộng thẻ ở 390, 768, 1024, 1280 px

- **390 px** (nội dung `.tour-list` ~358 px): **1 thẻ / dòng**, bề rộng ước tính **358 px** (nhờ `flex: 1 1 100%`, giãn lấp kín).
- **768 px** (nội dung `.tour-list` ~736 px): **2 thẻ / dòng**, mỗi thẻ rộng `(736 - 16) / 2` = **360 px** (nhờ `flex-grow: 1` chia đều phần dư sau khi trừ `gap: 1rem`).
- **1024 px** (nội dung `.tour-list` ~992 px): **4 thẻ / dòng**, mỗi thẻ rộng `(992 - 48) / 4` = **236 px** (tính theo `flex: 1 1 220px` + `gap: 1rem`).
- **1280 px** (nội dung `.tour-list` ~1248 px): **4 thẻ / dòng**, mỗi thẻ rộng `(1248 - 48) / 4` = **300 px** (tính theo `flex: 1 1 220px` + `gap: 1rem`).

## (2) Đặt thử `flex-basis: 50%` ở khối 768 px thì mỗi dòng mấy thẻ, vì sao?

Nếu đặt `flex-basis: 50%` ở `@media (min-width: 768px)` (kèm `flex-wrap: wrap` và `gap: 1rem`), mỗi dòng chỉ có **1 thẻ** (hoặc bị tràn ngang nếu không co).

**Vì sao:** `50%` tính theo bề rộng hộp cha (`736 px` $\rightarrow 368\text{ px}$/thẻ). Khi cộng thêm khoảng cách giữa 2 thẻ `gap: 1rem` (`16 px`), tổng tối thiểu cho 2 thẻ là:
`368 + 16 + 368 = 752 px > 736 px`.
Không đủ chỗ cho 2 thẻ trên cùng một dòng nên thẻ thứ hai bị đẩy xuống dòng mới (1 thẻ/dòng).
