# Nhật ký giữ - sửa - loại bỏ: trang Bình Giọt Sương

Họ tên: Võ Phan Đăng Khoa
Lớp: IT01

| Đoạn mã (tệp, dòng) | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| `* { box-sizing: border-box; margin: 0; padding: 0; }` (`css/style.css`, dòng 2–6) | Giữ | Quy tắc khởi tạo đúng yêu cầu; thẻ rộng 20rem tính cả đệm và viền | `kiem_tra.py`: `css_reset` và `kiem_tep_css_s08` đạt; Computed `box-sizing: border-box`, hình hộp `.product-card` rộng 320px |
| `body` (`css/style.css`, dòng 8–14) | Giữ | Phông `Manrope`, cỡ `1rem`, dòng cao `1.6`, màu chữ `#1f2a30` và nền `#f4f8f9` đúng bản thiết kế | `kiem_tra.py`: `co_chu_rem`, `mau_hex`, `phong_dung_ma_nhung`, `phong_co_du_phong` đạt; Computed `font-size: 16px` |
| `.site-header` (`css/style.css`, dòng 16–23) | Sửa | Thêm `top: 0;` để `position: sticky` bám mép trên khi cuộn | Computed trước sửa: `position: sticky`, `top: auto`; sau khi cuộn ở 390 px và 1280 px header trôi khỏi mép trên |
| `.product-list { position: relative; }` (`css/style.css`, dòng 65–67) | Loại bỏ | Làm điểm tựa sai cho `.badge`, khiến hai nhãn dồn chồng lên góc danh sách thay vì từng thẻ | Đo vị trí DevTools ở 390 px và 1280 px: hai `.badge` có cùng tọa độ neo theo `.product-list` |
| `.product-card` (`css/style.css`, dòng 70–79) | Sửa | Bỏ `height: 22rem;` và thêm `position: relative;` để thẻ tự giãn theo nội dung và làm mốc cho `.badge` | Hình hộp thẻ cốc ở 390 px trước sửa: nội dung vượt quá chiều cao `352px` (`22rem`); sau sửa: chiều cao tự khớp nội dung |
| `.badge` (`css/style.css`, dòng 102–113) | Giữ | Vị trí `top: 0.75rem`, `right: 0.75rem`, màu `#c2410c` / `#ffffff`, bo góc `1rem` khớp bản thiết kế | Computed sau khi chuyển mốc sang `.product-card`: `position: absolute`, `top: 12px`, `right: 12px` trên từng thẻ giảm giá |

## Công cụ nào thấy vấn đề nào

| Vấn đề (tệp, dòng) | Script | Trình kiểm W3C | DevTools (Styles, Computed, hình hộp) | So với yêu cầu ở 390 px và 1280 px, có cuộn trang |
|---|---|---|---|---|
| `.site-header` thiếu `top: 0` (`css/style.css`, dòng 16–23) | không | không | thấy | thấy |
| `.product-list` giữ `position: relative` làm lệch `.badge` (`css/style.css`, dòng 65–67) | không | không | thấy | thấy |
| `.product-card` đặt `height: 22rem` gây tràn thẻ (`css/style.css`, dòng 72) | không | không | thấy | thấy |

## Việc dùng AI (bỏ trống nếu không dùng)

- Tôi đã hỏi: Rà soát `index.html` và `css/style.css` của trang Bình Giọt Sương theo `yeu_cau_gui_ai.md`, chỉ ra lỗi dòng nào, hậu quả khi cuộn ở 390 px và 1280 px, và đề xuất sửa tối thiểu giữ nguyên nhật ký.
- Đề xuất tôi giữ, và cách tôi kiểm chứng: Giữ reset `*`, quy tắc `body`, và thông số `.badge`; kiểm chứng bằng `python kiem_tra.py` và đối chiếu Computed/hình hộp.
- Đề xuất tôi loại, và vì sao: Loại `position: relative` khỏi `.product-list` và bỏ `height: 22rem` trên `.product-card` vì gây chồng nhãn và tràn nội dung thẻ cốc.
