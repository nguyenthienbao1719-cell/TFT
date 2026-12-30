# UI/UX Pro Max & Impeccable — Chuẩn thiết kế cho Android & Samsung DeX

## 1. Bố cục & Vùng chạm (Mobile-First + DeX Ready)
- **Vùng chạm (Touch target):** Mọi nút bấm, icon tương tác phải có diện tích chạm tối thiểu `44×44px` (tốt nhất `48×48px` trên màn hình cảm ứng) và cách nhau ít nhất `8px` để không bấm nhầm.
- **Safe Area & Thanh điều hướng:** Luôn chừa khoảng thở trên/dưới cho camera đục lỗ, thanh trạng thái (status bar) và thanh cử chỉ hệ thống (navigation bar).
- **Chuyển đổi mượt Mobile ↔ Samsung DeX:**
  - *Màn hình dọc (điện thoại):* 1 cột gọn gàng, đưa các nút thao tác chính xuống **1/3 phía dưới** màn hình cho dễ bấm bằng ngón cái.
  - *Màn hình ngang / cửa sổ tự do (DeX):* Tự động chuyển sang bố cục 2 cột (danh sách trái / chi tiết phải) hoặc dạng lưới (grid), không kéo giãn nút/thẻ dài ngoằng tràn hết chiều ngang màn hình.

## 2. Phong cách thị giác (Liquid Glass & Hiện đại)
- **Kính mờ thông minh:** Ưu tiên hiệu ứng *frosted / liquid glass* có chiều sâu (nền bán trong suốt, viền sáng mảnh ở mép trên trái, đổ bóng mềm). **Lưu ý:** Hạn chế lạm dụng `backdrop-blur` nặng trên toàn màn hình để giữ máy mát và không tụt FPS khi mở nhiều cửa sổ trên DeX.
- **Icon & Hình khối:** Ưu tiên bo góc mềm kiểu *squircle* đồng bộ với ngôn ngữ One UI, giữ khoảng trắng (padding/spacing) thoáng giữa các nhóm thông tin (tối thiểu `16px` ở lề màn hình, `12px` giữa các thẻ).
- **Tương phản & Chữ viết:** Tách biệt rõ tiêu đề, nội dung phụ và trạng thái. Tránh phối màu tím-xanh mặc định nhàm chán; luôn đảm bảo chữ đọc rõ cả khi đặt trên nền kính mờ lẫn nền tối (Dark Mode).

## 3. Chuyển động & Hiệu ứng (Mượt 60–120fps)
- **Chỉ animate thuộc tính nhẹ GPU:** Ưu tiên `transform` và `opacity`; không animate `width`, `height`, `top`, `left` gây giật khung hình.
- **Cảm giác chạm tự nhiên:**
  - Nút bấm: thu nhẹ `0.95` khi nhấn giữ (`active/pressed`), bật lại theo nhịp lò xo (`spring`) hoặc `ease-out`.
  - Xuất hiện danh sách/thẻ: trượt nhẹ từ dưới lên cách nhau `0.04s–0.06s` (`stagger`).
- Không dùng các quy tắc chỉ hợp cho chuột máy tính (như bắt buộc *hover* mới hiện nút).

## 4. Khâu đánh bóng kiểu "Impeccable" (Bắt buộc tự soi trước khi giao)
Trước khi gửi bản demo giao diện hoặc báo hoàn thành task, AI phải tự kiểm tra và sửa ngay nếu dính các lỗi sau:
1. **Lệch khung / tràn chữ:** Không có chữ nào bị cắt cụt, tràn viền hoặc đè lên nhau khi thu nhỏ cửa sổ trên DeX.
2. **Đều và thoáng:** Các thẻ (card) cùng hàng phải đều chiều cao, căn lề trái/phải thẳng tắp, không chỗ quá chật chỗ quá rộng.
3. **Đúng trọng tâm:** Màn hình chỉ giữ lại thông tin và nút thực sự cần thiết; bỏ bớt viền thừa, icon trang trí rối mắt.
4. **Kiểm thử thực tế:** Luôn xuất bản demo giao diện cho tôi xem trước (trên điện thoại & DeX) rồi mới chốt code logic.

