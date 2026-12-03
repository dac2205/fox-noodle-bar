# Fox Noodle Bar — Game Design Document (v2.0)

> Game nấu ăn – phục vụ khách theo thời gian (time-management cooking), một tay, trên điện thoại.
> Người chơi là **cáo đầu bếp** mở quán mì giữa rừng, phục vụ các con thú.

---

## 0. Chuẩn tham chiếu world-class (Benchmark)

Ba game được chọn vì là chuẩn mực của thể loại, mỗi game mạnh ở một trục khác nhau:

| Game | Vì sao là chuẩn | Bài học lấy về |
|---|---|---|
| **Overcooked! 2** (Ghost Town Games / Team17, 2018) | Chuẩn mực về *độ đọc hiểu* và *cảm giác hỗn loạn vui*. Đề cử BAFTA, được khen ngợi rộng rãi về game design. | Phiếu order bằng icon, đọc trong < 1 giây · trạng thái trạm nấu rõ bằng hình + màu + chuyển động · mục tiêu **1–3 sao** mỗi màn · **tip combo** khi giao liên tiếp · cảnh báo cháy rõ ràng. |
| **Good Pizza, Great Pizza** (TapBlaze, mobile) | Chuẩn mực *cozy mobile*: chơi một tay, nhịp nhẹ nhàng, khách có tính cách. | Khách có **tên + câu thoại + phản ứng** · thao tác chạm trực quan, xúc giác · nhịp chơi tha thứ, không phạt nặng · cửa hàng nâng cấp giữa ngày có giá trị rõ ràng. |
| **Cook, Serve, Delicious! 3?!** (Vertigo Gaming, 2020) | Chuẩn mực *chiều sâu kỹ năng (mastery)*: chính xác, chuỗi, chấm điểm. | **Chuỗi (chain) thưởng** khi không mắc lỗi · chấm điểm cuối ca rõ ràng (sao, số khách, chuỗi tốt nhất) · lỗi được **giải thích** chứ không chỉ "sai". |

### 6 tiêu chuẩn rút ra (thước đo để rà soát)

1. **Clarity — Đọc hiểu tức thì:** mọi order đọc được trong < 1s; mỗi trạng thái trạm nấu phân biệt bằng ≥ 2 kênh (hình, màu, chuyển động, chữ).
2. **Game Feel — Phản hồi mọi thao tác:** mỗi lần chạm có phản hồi ≤ 100ms bằng hình + âm thanh + rung (haptic); thành công được ăn mừng, thất bại được giải thích.
3. **Flow — Độ khó & nhịp:** onboarding dạy bằng làm (không phải đọc chữ); mỗi ngày giới thiệu tối đa 1 cơ chế mới; mục tiêu 1–3 sao; combo thưởng kỹ năng.
4. **Warmth — Nhân vật & cảm xúc:** khách có tên, biểu cảm theo kiên nhẫn, câu thoại khi nhận món/bỏ đi.
5. **Progression — Tiến triển & giữ chân:** sao mỗi ngày được lưu, kỷ lục, nâng cấp có tác động cảm nhận được.
6. **Polish & Access — Hoàn thiện & tiếp cận:** 60fps trên Android tầm trung, nút tạm dừng, tắt âm, tôn trọng *giảm chuyển động*, vùng chạm ≥ 48dp, không phụ thuộc chỉ vào màu.

---

## 1. MDA

### Mechanics (luật & thành phần)
- **Nồi mì:** Rảnh → Đang nấu (3.5s / tốc độ bếp) → Chín (6s để lấy) → Cháy.
- **Bát (2 khay):** nhận mì từ nồi, thêm topping (mỗi loại tối đa 1).
- **Topping:** Trứng, Chả cá (ngày 1) · Hành (ngày 2) · Thịt (ngày 3) · Tôm (ngày 4).
- **Ấm trà** (nâng cấp): pha 2.5s, phục vụ riêng.
- **Khách:** 3 ghế, order = bát mì + tập topping (+ trà); thanh kiên nhẫn giảm theo thời gian.
- **Combo:** giao đúng liên tiếp → hệ số ×1 → ×1.5 → ×2 → ×2.5 → ×3. Mất combo khi khách bỏ đi hoặc giao sai.
- **Ngày:** 90 giây mở cửa; khách cuối phục vụ xong mới đóng.
- **Sao:** 1★ = mục tiêu, 2★ = 1.4×, 3★ = 1.8× mục tiêu. Cần 1★ để qua ngày.
- **Cửa hàng:** bếp mạnh, thêm nồi, trang trí, máy trà, nhạc nền.

### Dynamics (hành vi nảy sinh khi chơi)
- **Xếp hàng ưu tiên:** người chơi phải chọn phục vụ khách sắp hết kiên nhẫn trước hay giữ combo.
- **Nấu trước (pre-cooking):** nấu sẵn mì vào khay chờ khách — rủi ro cháy vs. tốc độ.
- **Đa nhiệm nhịp nhàng:** vòng lặp nồi → bát → topping → khách lặp với 2–3 luồng song song.
- **Quản lý rủi ro combo:** chậm mà chắc để giữ ×3, hay nhanh mà dễ sai.

### Aesthetics (cảm xúc mục tiêu, theo 8 loại MDA)
- **Challenge** (chính): áp lực thời gian vừa phải, "suýt kịp" thật đã.
- **Sensation:** màu pastel, âm thanh "ting", rung nhẹ, xu bay lên.
- **Fantasy:** làm chủ một quán mì nhỏ ấm cúng giữa rừng.
- **Submission/Cozy:** không chết, không phạt nặng — thua thì chơi lại ngày đó.

---

## 2. Gameplay

**Core loop (5–10 giây):** Nấu mì → Lấy ra bát → Thêm topping → Chạm khách → Nhận xu.
**Session loop (90 giây):** Mở quán → phục vụ dòng khách → đóng cửa → chấm sao.
**Meta loop (nhiều ngày):** Kiếm xu → nâng cấp quán → mở topping mới → ngày khó hơn.

### Onboarding (Ngày 1, dạy bằng làm)
1. Mũi tên + vòng sáng chỉ vào **nồi** — "Chạm để nấu mì".
2. Khi chín — "Chạm để lấy mì ra bát".
3. Chỉ vào **topping** khách gọi — "Thêm đúng topping".
4. Chỉ vào **khách** — "Chạm khách để phục vụ".
Trong lúc hướng dẫn, khách đầu tiên **không mất kiên nhẫn** và đồng hồ ngày **đứng yên**.

---

## 3. Rules (luật chi tiết)

| Luật | Giá trị |
|---|---|
| Thời gian ngày | 90s |
| Mục tiêu xu ngày n | 40 + 25·n |
| Kiên nhẫn khách | (28 − min(n,8)) giây × hệ số trang trí |
| Giãn cách khách | max(2.5, 7 − 0.5n) + ngẫu nhiên 0–3s |
| Số topping/order | 1 … min(3, 1 + n/2) |
| Xu một món | 6 + 3·topping + 4 (nếu trà) + ≤5 thưởng nhanh + tip, **× combo** |
| Giao sai | Không mất bát, mất combo, khách bị sốc 1s, hiển thị "thiếu/thừa" topping |
| Khách bỏ đi | Mất combo, ghi nhận "khách bỏ đi" |
| Phục vụ thông minh | Chạm khách → tự chọn bát khớp order trong 2 khay |
| Qua ngày | Đạt ≥ 1★ |

---

## 4. Art Style

- **Hướng:** cozy-kawaii, sticker 2D, pastel ban ngày.
- **Nét:** viền nâu sô-cô-la `#5A3221`, dày 3px (UI) / 3 đơn vị SVG (nhân vật). Không dùng đen tuyền.
- **Hình khối:** bo tròn tối đa, không góc nhọn; đổ bóng phẳng (offset dọc 4–6px cùng màu viền).
- **Nhân vật:** chibi, đầu ≈ thân, mắt tròn có highlight, má hồng, 4 biểu cảm (calm, neutral, angry, happy).
- **Bối cảnh:** mái hiên sọc coral–kem, noren, đèn lồng, sàn caro kem, quầy mint chấm bi, kệ gỗ.

## 5. Design System

### Màu (tokens)
| Token | Hex | Dùng cho |
|---|---|---|
| `--ol` | `#5A3221` | Viền, chữ |
| `--cream` | `#FFF7E8` | Nền thẻ |
| `--coral` | `#FF7A59` | Nhấn, cảnh báo nhẹ |
| `--orange` | `#F27B3C` → `#FFB070` | Nút chính, biển tên |
| `--mint` | `#9BE3C6` | Trạng thái tốt, quầy |
| `--pink` | `#FFC2C7` | Khay bát |
| `--gold` | `#FFD866` | Chọn, xu, sao |
| `--danger` | `#FF5A4E` | Cháy, giận |

### Typography
- Font hệ thống bo tròn (`ui-rounded`, SF Pro Rounded, Nunito). Trọng lượng 800–900 cho số và tiêu đề.
- Cỡ: Tiêu đề 30–38 · HUD 16 · Nhãn 11–12 · Body 15.

### Thành phần
- **Nút viên kẹo:** bo 16–22px, viền 3px, bóng `0 5px 0 var(--ol)`, nhấn lún 4px.
- **Tag nhãn:** nền kem, viền 2px, bo 8px, đặt dưới nút.
- **Biển tên:** gradient cam, viền 4px, lá trang trí 2 góc.
- **Thanh tiến trình:** nền kem, viền 2.5–3px, fill màu trạng thái.
- **Bubble order:** nền trắng, viền 3px, đuôi xoay 45°.

### Motion
- Bấm: 80ms · Nổi chữ: 1s ease-out · Nhân vật nhún: 2.2s · Lắc lỗi: 300ms.
- Tôn trọng `prefers-reduced-motion`: tắt nhún, lắc, confetti.

### Âm thanh & Haptic
| Sự kiện | Âm | Rung |
|---|---|---|
| Chạm nút | pop ngắn | 8ms |
| Mì chín | ding 2 nốt | 20ms |
| Giao đúng | xu leng keng (theo combo cao dần) | 25ms |
| Giao sai | buzz trầm | 60–40–60ms |
| Cháy / khách bỏ | sizzle / hừ | 80ms |
| Hết ngày | fanfare 3 nốt | — |

---

## 6. Rà soát v1 → v2 (Audit)

| # | Tiêu chuẩn | Vấn đề ở v1 | Mức | Cách sửa ở v2 |
|---|---|---|---|---|
| 1 | Polish | Vẽ lại toàn bộ DOM + SVG mỗi khung hình → giật trên Android, chạm có thể trượt | Cao | Render theo thay đổi, chỉ cập nhật thanh tiến trình |
| 2 | Game Feel | Không có âm thanh, không rung | Cao | WebAudio SFX + `navigator.vibrate` + nút tắt âm |
| 3 | Flow | Onboarding là một khối chữ | Cao | Hướng dẫn tương tác 4 bước, đóng băng thời gian |
| 4 | Clarity | Giao sai chỉ hiện "✗" | Cao | Lắc bubble + ghi rõ "Thiếu 🥚 / Thừa 🍥" |
| 5 | Flow | Không có combo / sao | Cao | Combo ×1–×3, chấm 1–3★, lưu sao tốt nhất |
| 6 | Clarity | Mì sắp cháy không cảnh báo | TB | Nồi rung + nhãn "Sắp cháy!" khi > 60% |
| 7 | Warmth | Khách không có tên/thoại | TB | Tên theo loài + câu thoại khi nhận món/bỏ đi |
| 8 | Game Feel | Xu chỉ hiện số | TB | Xu bay vào bộ đếm, counter nảy, confetti 3★ |
| 9 | Polish | Không tạm dừng; dòng credit đè lên bếp | TB | Nút ⏸ / 🔊 trên HUD; credit chuyển vào màn mở đầu |
| 10 | Flow | Phải chọn đúng khay trước khi chạm khách | TB | Phục vụ thông minh: tự chọn khay khớp |
| 11 | Progression | Màn hết ngày thiếu thống kê | TB | Tổng kết: sao, khách phục vụ, bỏ đi, combo cao nhất |
| 12 | Access | Không tôn trọng giảm chuyển động | Thấp | Media query `prefers-reduced-motion` |
| 13 | Polish | Khoảng trống lớn ở đáy trên máy cao | Thấp | Bếp giãn đều theo chiều cao màn hình |
