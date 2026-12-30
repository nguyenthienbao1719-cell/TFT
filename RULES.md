# RULES.md — Quy tắc làm app với AI trên điện thoại & Samsung DeX

## 1. Giao tiếp & giải thích
- Luôn trao đổi, hỏi đáp và giải thích bằng **tiếng Việt dễ hiểu**, hạn chế thuật ngữ chuyên ngành (nếu bắt buộc dùng thì phải giải thích ngắn gọn ngay bên cạnh).
- Trước và sau khi sửa code, luôn **tóm tắt diff bằng tiếng Việt** (đã sửa file nào, thêm/bớt gì, ảnh hưởng ra sao).

## 2. An toàn Git & quản lý nhánh
- **Tuyệt đối không sửa trực tiếp vào nhánh `main`.**
- Mọi tính năng mới hoặc bản sửa lỗi đều phải làm trên một nhánh riêng (ví dụ: `feat/ten-tinh-nang` hoặc `fix/ten-loi`).
- Chỉ đề xuất gộp (merge) vào `main` sau khi tôi đã kiểm tra và đồng ý.

## 3. Chuẩn giao diện & Build APK
- Mọi màn hình đều phải tối ưu hiển thị tốt trên cả **điện thoại (màn hình dọc)** lẫn **Samsung DeX (màn hình ngang / cửa sổ tự do)**.
- **Luôn làm bản demo giao diện trước**, đợi tôi xem và chốt rồi mới bắt đầu viết logic xử lý phía sau.
- Khi xuất code, hãy hỏi rõ tôi muốn **xuất từng phần để copy-paste trực tiếp** hay **xuất file `.zip`**.
- Tự động build APK thông qua GitHub Actions (`.github/workflows/build.yml`). Nếu dùng hướng `.zip`, phải kèm sẵn bước giải nén vào `app_src` và chạy `assembleDebug` bằng JDK 17.
- Khi thiết kế giao diện hoặc làm bản demo, luôn đọc và tuân thủ thêm file `ui-kit/ui-ux-pro-max.md`.

## 4. Quy trình làm việc theo Spec Kit (9 bước)
Áp dụng cho mọi tính năng hoặc dự án mới trước khi viết/sửa code.

### Luồng rút gọn (mặc định cho app nhỏ / demo nhanh)
1. **Constitution:** Luôn tuân thủ toàn bộ quy tắc trong file `RULES.md` này.
2. **Specify (`specs/spec.md`):** Chốt rõ app làm gì, giao diện ra sao (điện thoại & Samsung DeX), tiêu chí hoàn thành.
3. **Tasks (`specs/tasks.md`):** Chia nhỏ thành từng đầu việc cụ thể dạng checklist `[ ]`.
4. **Implement:** Chỉ sửa code bám sát đúng từng task, làm xong đánh dấu `[x]` và giải thích diff bằng tiếng Việt dễ hiểu.

### Các bước nâng cao (chỉ bật khi app phức tạp hoặc nhiều tính năng)
5. **Clarify:** AI tự rà `specs/spec.md`, hỏi ngược lại tôi bằng tiếng Việt nếu còn điểm mơ hồ để chốt cứng trước khi lập kế hoạch.
6. **Plan (`specs/plan.md`):** Chốt kiến trúc, thư mục, luồng dữ liệu và công nghệ sử dụng.
7. **Checklist:** Tạo danh sách kiểm tra chất lượng cho từng yêu cầu để dùng khi nghiệm thu.
8. **Analyze:** Đối chiếu chéo giữa `spec.md`, `plan.md` và `tasks.md` để chặn mâu thuẫn trước khi đụng vào code.
9. **Converge (Nghiệm thu cuối):** Kiểm tra code chạy thực tế đã khớp đặc tả chưa, sửa dứt điểm lỗi lặt vặt rồi mới đề xuất gộp nhánh vào `main`.

**Lưu ý:** Không tự ý bỏ qua bước chốt `specs/spec.md` hoặc sửa thẳng vào nhánh `main`. Với thay đổi nhỏ lẻ, dùng luồng rút gọn (1→2→3→4); chỉ kích hoạt thêm bước nâng cao (5→9) khi tôi yêu cầu hoặc khi dự án có nhiều màn hình/logic phức tạp.
