# Việc còn lại cần quyết

Các việc dưới đây đã được tìm ra khi rà soát nhưng chưa làm, vì cần chủ dự án quyết định. Mỗi việc ghi: vấn đề, rủi ro, các phương án.

## 1. Mã băm PIN nằm trong tệp Blob công khai

**Vấn đề:** ở chế độ không DB (Vercel Blob), hồ sơ học sinh lưu ở `learners/<id>.json` với `access: "public"`, trong đó có `pinHash` và `pinSalt`. PIN chỉ 4–6 chữ số, nên ai có URL tệp có thể dò lại PIN rất nhanh.

**Rủi ro:** thấp–trung bình. URL chứa UUID nên khó đoán, nhưng lộ một URL (log, chia sẻ) là lộ PIN. Không ảnh hưởng khi dùng Postgres.

**Phương án:**
- a) Trộn thêm một khóa bí mật phía server khi băm PIN ("pepper"), có phiên bản hash; học sinh cũ tự chuyển sang cách mới ở lần đăng nhập đúng tiếp theo. Không phụ thuộc cấu hình kho Blob. *(Đề xuất)*
- b) Chuyển tệp học sinh sang `access: "private"` (thư viện `@vercel/blob` 2.9.0 hỗ trợ), nhưng kho Blob phải được cấu hình private; đổi khi kho chưa cấu hình sẽ làm hỏng việc tạo học sinh.
- c) Để nguyên, chỉ khuyến nghị dùng Postgres khi triển khai thật.

## 2. Khóa đáp án bài chẩn đoán dùng lại được trong 6 giờ

**Vấn đề:** `answerKey` (`src/lib/answer-key.ts`, `ANSWER_KEY_TTL_SEC = 6 giờ`) dùng được nhiều lần. Học sinh làm bài, xem đáp án ở trang kết quả, rồi gửi lại cùng khóa với toàn đáp án đúng; lần gửi lại vẫn được cộng vào tiến độ.

**Rủi ro:** trung bình: tiến độ thành thạo có thể bị đẩy lên giả.

**Phương án:**
- a) Migration mới (bảng ghi khóa đã dùng) để mỗi khóa chỉ cộng điểm một lần; người quản trị Supabase phải chạy migration, code cần nhánh dự phòng khi chưa có bảng. *(Đã được hỏi, chủ dự án chưa duyệt.)*
- b) Rút thời hạn khóa, ví dụ xuống 1 giờ: giảm rủi ro, không chặn hẳn.
- c) Để nguyên.

## 3. Câu tự luận chấm `6/8` là đúng khi đáp án là `3/4`

**Vấn đề:** bộ chấm coi các phân số bằng nhau là tương đương. Với câu kiểu "rút gọn phân số", `6/8` lẽ ra phải sai.

**Rủi ro:** thấp. Đây là hành vi gốc, có test riêng, đang giữ nguyên.

**Phương án:** thêm cờ loại câu hỏi (ví dụ `requireSimplest`) để câu rút gọn chỉ chấp nhận dạng tối giản; các câu khác giữ như cũ.

## 4. `/api/roadmap` dùng tiến độ tích lũy của học sinh

**Vấn đề:** khi tạo lộ trình cho một phiên, route dùng tiến độ tích lũy của học sinh để chọn bước "ôn nền tảng". Không trả số điểm ra ngoài, nhưng tên các bước gợi ý có thể phản ánh kỹ năng đã/chưa vững từ các phiên khác.

**Rủi ro:** rất thấp. Đang giữ nguyên vì giúp lộ trình sát hơn.

**Phương án:** giữ nguyên, hoặc chỉ dùng số liệu của phiên đó (đồng bộ với lỗi 7).

## 5. Ghi đè toàn bộ một loại artifact khi lưu cả phiên

**Vấn đề:** `storeSave` (`src/lib/session-store.ts`) gộp cột `artifacts` ở cấp trên cùng (`||`). Nếu nơi nào đó lưu cả phiên với bản `artifacts` cũ, một nhóm như `quizSubmissions` có thể bị thay bằng bản cũ hơn. Hiện chỉ lưu cả phiên lúc chấm bài chẩn đoán (phiên mới), nên chưa gặp.

**Rủi ro:** thấp, tiềm ẩn.

**Phương án:** gộp sâu theo từng nhóm artifact trong câu `on conflict`, hoặc cấm `storeSave` ghi `artifacts` khi phiên đã tồn tại.

## 6. `stepKey` không gắn với kỹ năng

**Vấn đề:** khóa bước làm theo không chứa `componentId`, nên có thể dùng khóa của kỹ năng này để ghi lịch sử cho kỹ năng khác.

**Rủi ro:** rất thấp: lịch sử bước chỉ dùng để sắp thứ tự bước, không cộng điểm.

**Phương án:** thêm `componentId` vào nội dung khóa khi niêm phong và kiểm khi ghi.

## 7. Chế độ chạy cục bộ (local-fs) quét cả thư mục khi tạo học sinh

**Vấn đề:** để chống trùng mã (lỗi 9), chế độ không DB, không Blob gọi `findLearnerByCode`, vốn đọc toàn bộ tệp trong `data/learners` mỗi lần tạo học sinh.

**Rủi ro:** chỉ ảnh hưởng khi chạy trên máy với rất nhiều học sinh; không ảnh hưởng triển khai thật.

**Phương án:** dùng chỉ mục mã → id giống chế độ Blob.

## 8. Biến môi trường nên đặt khi triển khai

- `AMC_LEARNER_TOKEN_SECRET`: nên đặt rõ ràng. Thiếu nó thì token ký bằng URL DB hoặc Blob token; đổi mật khẩu DB/Blob sẽ đăng xuất mọi học sinh. `/api/health` cảnh báo khi đang dùng khóa tạm.
- `AMC_ANSWER_KEY_SECRET`: tương tự cho khóa đáp án.
