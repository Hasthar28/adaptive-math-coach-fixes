# Plan: thêm tính năng cho phần gợi ý học (bản 2, đã đối chiếu code)

Trạng thái: **chờ duyệt**, chưa sửa code.

## 1. Những gì đã có

| Thành phần | Tệp | Làm gì |
|---|---|---|
| Lộ trình huấn luyện | `src/app/api/roadmap/route.ts` | Xếp kỹ năng yếu theo thứ tự tiến trình; LLM viết lời, không có LLM thì tự viết |
| Ôn nền tảng | `withFoundations` + `src/lib/root-gap.ts` | Đi ngược kỹ năng tiên quyết, tối đa 3 tầng → "Ôn nền tảng" / "Kiểm tra nhanh" |
| Hàng ôn tập giãn cách | `src/lib/practice-schedule.ts` | Khoảng ôn theo Beta posterior; `/api/mastery` trả 5 mục `practiceQueue` |
| Kỹ năng tiếp theo | `src/lib/practice-loop.ts`, `practice-followup.ts` | Sau mỗi bài: lỗ hổng gốc → đầu hàng đến hạn → "làm tiếp" |
| Câu hỏi nhắm lỗi hay nhầm | `src/lib/practice-misconceptions.ts` | Gắn tối đa 2 lỗi nhầm vào câu cuối; trả gợi ý khi sai |

**Chỗ còn thiếu:** các phần chạy rời nhau, không có câu trả lời cho "hôm nay làm gì". Lỗi nhầm chỉ hiện trong một lần làm rồi mất. Gợi ý không gắn với mục tiêu nào.

## 2. Kết quả kiểm tra plan bản 1

| # | Giả định ở bản 1 | Kiểm tra thực tế | Kết luận |
|---|---|---|---|
| K1 | `/api/mastery` có sẵn dữ liệu cho gói hôm nay | Nhánh token có `posteriors` + `lastPracticedAt` (`updated_at` của `amc_lc_mastery`); nhánh mã phiên không có thời gian | ✅ Đủ dữ liệu, chỉ làm ở nhánh token |
| K2 | Gói 3–4 mục ≈ 10–15 phút | Mỗi bài luyện có 3–5 câu (`MIN/MAX_PRACTICE_QUESTIONS`) → 4 mục ≈ 16–25 phút | ⚠️ **Sửa: tối đa 3 mục** |
| K3 | Mục "kiểm tra nhanh" làm được ngay | `diagnosticProbes` chỉ là câu mẫu, không chấm được. Luyện tập phải qua `/api/practice/generate`, mà route này **cần LLM** (không có key → 503) | ⚠️ **Sửa:** mục mới dùng bài luyện thường. Ghi rõ: không có LLM thì gói vẫn hiện nhưng không bấm làm được |
| K4 | Bấm mục trong gói là luyện được | Luyện tập gắn với một phiên (`sessionId`). `/progress` lấy phiên gần nhất (`lastSessionId`). Quiz được cache theo phiên + kỹ năng; không `refresh` thì LLM cache trả lại đúng quiz cũ → cùng dấu vân tay → **bị coi là nộp lại, không tính điểm** (cơ chế lỗi 4) | ⚠️ **Rủi ro chính của F1.** Phải gọi generate với `refresh: true` khi kỹ năng đã có lần nộp được tính. Mỗi lần như vậy tốn 1 lần gọi LLM |
| K5 | Lỗi nhầm có sẵn để đếm | Câu hỏi đã có `misconception_id`; `hintsForWrongAnswers` đã dùng. Chỉ mục có 8.117 lỗi nhầm trên 6.526 kỹ năng | ✅ Đủ dữ liệu. Mỗi bài chỉ có ≤ 2 câu nhắm lỗi nên số lần trúng thưa → hạ ngưỡng còn **≥ 2 lần trong 60 ngày** |
| K6 | Lưu lỗi nhầm / mục tiêu vào hồ sơ học sinh | Bảng `amc_learners` không có cột JSONB dư (chỉ `component_mastery`, `coverage_history`, `session_ids`) → DB **phải có migration**. Chế độ Blob lưu hồ sơ ở **Blob công khai** (việc còn lại #1, chưa quyết) → thêm dữ liệu học tập vào đó là **lộ thêm**. `saveLearner` ghi đè cả hồ sơ → có thể mất cập nhật khi ghi song song | ⚠️ **Sửa:** không nhét vào hồ sơ. Dùng chỗ lưu riêng (xem §4) |
| K7 | Dùng `amc_events` để khỏi phải migration | `logEvent` chỉ ghi khi có DB, là ghi "cố gắng", không có chỉ mục theo `learner_id`, `scrubMeta` có thể cắt dữ liệu | ❌ Không dùng làm kho dữ liệu |
| K8 | Mục tiêu theo chuẩn dùng được đồ thị sẵn có | Có `getPrereqEdges`, `standardStatus`, chuẩn có `lcIds`. `findRootGap` chỉ tìm **một** lỗ hổng gần nhất, chưa liệt kê đủ | ✅ Làm được nhưng cần hàm duyệt mới. Mã chuẩn (vd `4.NF.B.3`) trùng giữa các bang → tra theo **mã + bang** của học sinh |
| K9 | Gói / mục tiêu thêm vào `/api/roadmap` | Roadmap đang dùng tiến độ tích lũy khi chỉ có mã phiên (việc còn lại #4, chưa quyết) | ⚠️ **Sửa:** không đụng roadmap. Chỉ hiện ở `/progress` (có token) |
| K10 | Số migration | Repo có 001–010; 011 cũ (thời hạn khóa đáp án) đã bị từ chối, chưa từng tạo | Migration mới sẽ là **011**, nội dung khác hẳn |

## 3. Ý tưởng đã nghĩ (11 ý)

| # | Ý tưởng | Giá trị | Công sức | Ghi chú |
|---|---|---|---|---|
| 1 | **Gói luyện hôm nay** | Cao | Thấp–vừa | Ghép các hàm có sẵn |
| 2 | **Theo dõi lỗi nhầm lặp lại** | Cao | Vừa | Cần chỗ lưu |
| 3 | **Mục tiêu có hạn** → đếm ngược | Cao | Vừa | Cần chỗ lưu + giao diện |
| 4 | Bài xác nhận thành thạo (chặn "thành thạo ảo") | Vừa | Thấp | Dự bị số 1, không cần lưu thêm |
| 5 | Ôn trộn kỹ năng đã thành thạo | Vừa | Thấp | Gộp vào #1 |
| 6 | Hiện "vì sao gợi ý cái này" | Vừa | Thấp | Gộp vào #1 (mỗi mục có lý do) |
| 7 | Độ khó tự điều chỉnh trong bài | Vừa | Cao | Phụ thuộc LLM |
| 8 | Giáo viên: nhóm học sinh cùng lỗ hổng | Vừa | Vừa | Đã có `classroom-plan.ts` một phần |
| 9 | Phụ huynh: hoạt động ở nhà | Thấp–vừa | Thấp | |
| 10 | Chuỗi ngày học | Thấp–vừa | Thấp | |
| 11 | Quay lại sau thời gian dài | Vừa | Thấp | Gộp vào #1 |

## 4. Ba tính năng đề xuất (đã sửa)

### F1. Gói luyện hôm nay: `buildTodayPlan()`

**Làm gì:** trả **tối đa 3 mục**, ước 10–15 phút, theo thứ tự:
1. Tối đa 1 mục **ôn nền tảng** (lỗ hổng gốc còn gap/learning).
2. 1–2 mục **đến hạn** theo điểm của `selectPracticeQueue`.
3. Còn chỗ thì thêm 1 mục **ôn trộn** kỹ năng đã thành thạo mà đến hạn; không có thì 1 kỹ năng chưa có dữ liệu.
- Không trùng kỹ năng. Mỗi mục có `reason` (hiện thành câu "vì sao") và `estMinutes` = số câu × 1 phút.
- Lâu không học (lần cuối > 14 ngày) thì gắn nhãn "khởi động lại": ưu tiên kỹ năng thành thạo cũ để kiểm tra nhớ.
- Không có gì đến hạn: lấy các mục sắp đến hạn như hàng ôn tập đang làm; vẫn trống thì trả `[]` kèm lời "Hôm nay không có gì đến hạn".

**Tệp:**
- Mới: `src/lib/today-plan.ts` (hàm thuần) + `today-plan.test.ts`.
- Sửa: `src/app/api/mastery/route.ts`, chỉ nhánh token: thêm `todayPlan`. Nhánh mã phiên không đổi.
- Sửa: `/progress` (khung "Hôm nay", nút "Bắt đầu" từng mục). Bấm thì gọi generate với `refresh: true` nếu kỹ năng đã có lần nộp được tính trong phiên đó (xử lý K4).

**Lưu trữ:** không. **LLM:** không thêm lúc lập gói; lúc bấm làm thì như luyện tập bình thường.

**Test:** không trùng kỹ năng; ôn nền đứng đầu khi có; ≤ 3 mục; nghỉ > 14 ngày → nhãn khởi động lại; cùng đầu vào + `now` cố định → cùng kết quả; nhánh mã phiên không có `todayPlan`; nút bấm gửi `refresh` đúng lúc (test giao diện).

---

### F2. Theo dõi lỗi nhầm lặp lại: `misconception-tracker.ts`

**Làm gì:**
- Chỉ ghi ở lần nộp **được tính** (sau `claimQuizSubmission` + ghi điểm thành công). Ghi lỗi nhầm hỏng thì **không** làm hỏng việc ghi điểm.
- Sai câu có `misconception_id` → `hits += 1`. Đúng câu nhắm cùng lỗi → `hits *= 0,5`.
- `topMisconceptions(k=3)`: `hits ≥ 2` và `lastAt` trong 60 ngày.
- Dùng ở:
  - `/api/practice/generate`: khi có token, ưu tiên các lỗi này lúc chọn gợi ý nhắm lỗi.
  - `/progress`: "Em hay nhầm: …" + nút "Luyện riêng lỗi này".

**Lưu trữ (xử lý K6):**
- DB: **bảng mới `amc_learner_misconceptions`** (`learner_id, misconception_id, lc_id, hits, last_at`, khóa chính `(learner_id, misconception_id)`), cộng/giảm bằng một lệnh upsert nguyên tử. **Cần migration 011 → chờ duyệt.**
- Không DB, local-fs: tệp riêng `data/learner-extras/<id>.json`, có khóa tuần tự theo học sinh (như `withLocalLock`). Không ghi vào hồ sơ.
- Blob: **tắt tính năng** (trả danh sách rỗng) cho tới khi quyết việc còn lại #1 (Blob công khai).

**Test:** nộp lại không đếm 2 lần; câu đúng làm giảm; quá 60 ngày không vào top; generate ưu tiên đúng lỗi; ghi lỗi nhầm hỏng thì điểm vẫn được ghi; chế độ Blob không ghi gì; DB: 5 lần nộp song song khác quiz đếm đủ 5 (không mất cập nhật). Tạm bỏ phần sửa để kiểm test có hỏng.

---

### F3. Mục tiêu có hạn: `planTowardGoal()`

**Làm gì:**
- Học sinh đặt 1 mục tiêu: **mã chuẩn + ngày**. Tra mã theo bang của học sinh (K8); mã không có / trùng không rõ → 400 kèm danh sách gợi ý.
- `planTowardGoal(goal, posteriors, now)`:
  - Hàm duyệt mới trên `getPrereqEdges` (≤ 3 tầng, ≤ 1 bước heuristic, không thấp hơn 2 lớp, giống luật của root-gap) → mọi chuẩn tiên quyết **chưa thành thạo** + chuẩn đích, xếp theo thứ tự tiên quyết.
  - Đổi ra kỹ năng (LC) qua `lcIds`; tiên quyết chưa có dữ liệu → mục "kiểm tra".
  - Trạng thái `done` / `on_track` / `behind` (kỹ năng còn lại > số ngày còn lại × 0,5, tức mỗi 2 ngày 1 kỹ năng).
  - Ghi rõ nguồn: đồ thị thật hay heuristic (như root-gap đang làm).
- F1 cộng điểm cho kỹ năng nằm trên đường tới mục tiêu, không thay hẳn hàng đến hạn.

**Tệp:**
- Mới: `src/lib/goal-plan.ts` + test; `src/app/api/learners/goal/route.ts` (GET/PUT, cần token, giới hạn tần suất).
- Sửa: `today-plan.ts`, `/progress`.

**Lưu trữ:** giống F2. DB thêm bảng `amc_learner_goals` vào **cùng migration 011**; local-fs dùng chung tệp extras; Blob tắt.

**Test:** chuẩn đích đã thành thạo hết → `done`; tiên quyết chưa có dữ liệu → mục kiểm tra; quá nhịp → `behind`; ngày trong quá khứ / mã không có → 400; không token → 401; mã trùng nhiều bang → chọn đúng bang của học sinh.

## 5. Thứ tự làm

| Giai đoạn | Nội dung | Cần quyết trước |
|---|---|---|
| G1 | F1 Gói luyện hôm nay | Không |
| G2 | F2 Lỗi nhầm (local-fs trước; DB nếu duyệt migration) | Migration 011 |
| G3 | F3 Mục tiêu | Migration 011 (chung với G2) |

Mỗi giai đoạn theo quy tắc cũ: test trước (hỏng khi chưa có code) → làm → tsc, eslint, `npm test`, Playwright → tạm bỏ phần sửa để kiểm test → dừng báo cáo kèm số token. Chỉ sửa trên máy; không đẩy GitHub, không chạm DB thật / Supabase khi chưa được bảo.

## 6. Cần quyết

1. Duyệt F1–F3, hay đổi F3 lấy **bài xác nhận thành thạo** (nhẹ hơn, không cần lưu)?
2. Duyệt **migration 011** (2 bảng mới: lỗi nhầm, mục tiêu) không? Không duyệt thì F2/F3 chỉ chạy ở chế độ local-fs.
3. Đồng ý **tắt F2/F3 ở chế độ Blob** cho tới khi quyết chuyện Blob công khai?
4. F1 gọi LLM thêm khi làm lại kỹ năng đã nộp (K4). Chấp nhận, hay giới hạn mỗi kỹ năng 1 lần mỗi ngày?
