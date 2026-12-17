# Thay đổi so với bản gốc

Bản gốc: `hoang89210/adative-math-coach`, nhánh `main`, tải ngày 17/12/2026.
Bản này sửa 12 lỗi tìm được khi rà soát, chia 6 giai đoạn (A–F). Mỗi lỗi có test chứng minh: test hỏng trên code cũ, qua sau khi sửa.

## Kết quả kiểm tra

| | Bản gốc | Bản này |
|---|---|---|
| `npx tsc --noEmit` | sạch | sạch |
| `npx eslint` | sạch | sạch |
| `npm test` (backend) | 384 qua, 7 bỏ qua | **456 qua, 0 bỏ qua** |
| `npx playwright test` (giao diện) | 14 qua, 9 bỏ qua | **15 qua, 9 bỏ qua, 0 hỏng** |

9 test giao diện bỏ qua cần `RUN_E2E=1` và khóa OpenAI thật (như bản gốc).
7 test DB trước bị bỏ qua trên Windows nay chạy được (xem "Hạ tầng test").

## Quy ước số đã chốt

Định dạng số theo hệ phương Tây: dấu chấm là thập phân, dấu phẩy chỉ phân cách hàng nghìn (`1,200` = 1200). `1,5` không phải số hợp lệ: không bằng 15, không bằng 1.5.

---

## A. Chấm đáp án (lỗi 1, 2)

**Trước:** chấm sai các đáp án tương đương: `6.0`, `x = 6` bị chấm sai khi đáp án là `6`; `0.5` sai khi đáp án là `1/2`. Phần làm theo bước đọc `1,5` thành 15. Mỗi nơi chấm theo một kiểu riêng.

**Sau:** một module chấm chung `src/lib/answer-match.ts` (`gradeAnswer`, `answersEquivalent`, `parseNumber`) dùng cho bài chẩn đoán, luyện tập, làm theo bước và chế độ Demo. Câu trắc nghiệm vẫn phải chọn đúng phương án; phương án khác cùng giá trị vẫn sai.

File: `src/lib/answer-match.ts` (mới), `api/diagnostic/grade/route.ts`, `api/practice/record/route.ts`, `lib/scaffolding.ts`, `lib/demo.ts`, `app/results/page.tsx`.

## B. Mất dữ liệu học sinh khi chạy nhiều máy chủ (lỗi 3)

**Trước:** hồ sơ học sinh được cache trong bộ nhớ từng máy chủ. Máy chủ giữ bản cũ ghi đè lên phiên/tiến độ do máy chủ khác vừa lưu.

**Sau:** khi có DB luôn đọc từ DB, không cache. Gộp kết quả chẩn đoán vào hồ sơ trong giao dịch `SELECT ... FOR UPDATE`, nên các lần gộp đồng thời đều được giữ.

File: `src/lib/learners.ts`.

## C. Lộ trình lỗi thì bị chấm hai lần (lỗi 5)

**Trước:** nếu bước tạo lộ trình lỗi, bấm nộp lại sẽ chấm và cộng điểm lần nữa.

**Sau:** giữ kết quả đã chấm, chỉ thử lại phần lộ trình; khóa đáp án và nút Back; có nút "Thử lại lộ trình · Retry roadmap".

File: `src/app/test/page.tsx`.

## D. Báo lỗi nhưng vẫn ghi điểm (lỗi 6)

**Trước:** lệnh ghi điểm có giới hạn 2 giây phía client (`Promise.race`) trong khi Postgres vẫn chạy tiếp. Route trả 503, client thử lại, điểm bị cộng hai lần.

**Sau:** ghi trong giao dịch với `SET LOCAL statement_timeout` (thấp hơn giới hạn của client 500ms). Hết giờ thì Postgres hủy và rollback: "báo lỗi" luôn có nghĩa là "chưa ghi".

File: `src/lib/lc-mastery-store.ts`.

## E. Chống cày điểm và siết quyền xem (lỗi 4, 7, 8)

**Lỗi 4: cày điểm luyện tập.**
Trước: đáp án được trả sau lần nộp đầu, nhưng vẫn cho nộp lại (20 lần/15 phút) và lần nào cũng cộng điểm.
Sau: chỉ lần nộp đầu của mỗi bài được cộng điểm. Dấu "đã nộp" lưu ở `artifacts.quizSubmissions[<componentId>:<dấu vân tay bộ câu hỏi>]` trong bảng phiên có sẵn, đặt bằng một lệnh UPDATE có điều kiện (nhiều lần nộp cùng lúc chỉ một lần được tính). Không cần migration. Ghi điểm lỗi thì gỡ dấu để nộp lại vẫn được tính. Tạo bài mới thì tính lại. Nộp lại trả `alreadyRecorded: true`, giao diện báo chỉ lần đầu được tính.

**Lỗi 7: mã phiên làm lộ tiến độ tích lũy.**
Trước: `/api/mastery` với mã phiên 8 ký tự trả tiến độ tích lũy của cả học sinh.
Sau: mã phiên chỉ trả số liệu của đúng phiên đó (`mode: "session"`). Tiến độ tích lũy xem ở `/progress` (mã học sinh + PIN). Trang `/teacher` có thêm đường dẫn "Learner progress →" và ghi chú giải thích.

**Lỗi 8: `/api/learners`.**
Trước: tra mã và tạo học sinh không giới hạn tần suất; chế độ Blob tải toàn bộ tệp học sinh mỗi lần tra mã.
Sau: giới hạn theo IP mỗi 15 phút: tra mã 30 lần, tạo học sinh 10 lần. Chế độ Blob dùng tệp chỉ mục mã → id (tên tệp là HMAC của mã, không đoán được từ mã), mỗi lần tra đọc 2 tệp nhỏ. Học sinh tạo trước khi có chỉ mục được tìm bằng một lần quét toàn bộ cho mỗi máy chủ, lần quét đó bổ sung chỉ mục.

File: `session-store.ts`, `mastery.ts`, `types/skills.ts`, `api/practice/record/route.ts`, `components/LcMasterySection.tsx`, `api/mastery/route.ts`, `app/teacher/page.tsx`, `api/learners/route.ts`, `learners.ts`.

## F. Lỗi nhỏ (lỗi 9–12)

**Lỗi 9: trùng mã học sinh.** Mã `MATH-XXXXXX` chỉ có ~16,7 triệu tổ hợp.
Trước: trùng mã thì DB báo lỗi unique → tạo học sinh lỗi 500; ở chế độ Blob, mã của học sinh cũ bị trỏ sang học sinh mới.
Sau: trùng thì sinh mã mới, thử tối đa 5 lần. Blob/tệp kiểm mã đã có trước khi lưu.

**Lỗi 10: giới hạn tần suất không nguyên tử.**
Trước: đọc số lần, so sánh, rồi tăng bằng lệnh riêng. 20 yêu cầu cùng lúc với giới hạn 5 thì 16 lọt qua. Lệnh ghi dùng `Promise.race` 1,5 giây.
Sau: một lệnh upsert có điều kiện cho mỗi nhóm đếm, tất cả trong một giao dịch. Bị chặn thì rollback, không đếm. Lệnh ghi dùng `SET LOCAL statement_timeout`.

**Lỗi 11: tin dữ liệu trình duyệt.**
Trước: `scaffolding/record` ghi kết quả đúng/sai do trình duyệt gửi; `practice/generate` nhận mã kỹ năng bất kỳ (tốn một lần gọi LLM và lưu bài rác vào phiên).
Sau: `scaffolding/record` tự chấm bằng khóa mã hóa `stepKey` có sẵn, bỏ qua trường `result`. `practice/generate` chỉ nhận mã trong danh mục kỹ năng hoặc mã có trong kết quả/lộ trình của phiên.

**Lỗi 12: thiếu `AMC_LEARNER_TOKEN_SECRET` và không có DB.**
Trước: mỗi máy chủ dùng khóa ngẫu nhiên riêng → token học sinh lúc dùng được lúc không; khóa đáp án bài chẩn đoán và khóa bước cũng vậy.
Sau: có Blob thì dùng `BLOB_READ_WRITE_TOKEN` làm khóa dự phòng chung cho cả token học sinh và khóa đáp án/bước. `/api/health` có thêm `env.learnerTokenKey` (`secret` / `database` / `blob` / `ephemeral`, chỉ là tên nguồn, không phải khóa) và `warnings` khi đang dùng khóa tạm.

File: `learners.ts`, `pin-rate-limit.ts`, `api/scaffolding/record/route.ts`, `components/ScaffoldWalk.tsx`, `api/practice/generate/route.ts`, `learner-token.ts`, `answer-key.ts`, `api/health/route.ts`.

## Hạ tầng test

`src/lib/testing/scratch-pg.ts` tìm được PostgreSQL trên Windows (ví dụ `C:\Program Files\PostgreSQL\17\bin`), nên các test DB chạy được trên Windows. Test DB tự dựng Postgres tạm (thư mục tạm, cổng ngẫu nhiên), không đụng dữ liệu thật.

## Thay đổi hành vi cần biết khi triển khai

- Không cần chạy migration mới. Không đổi cấu trúc bảng.
- Học sinh nộp lại cùng một bài luyện tập không còn được cộng điểm.
- Giáo viên mở bằng mã phiên chỉ thấy kết quả của phiên đó; xem tiến độ tích lũy qua `/progress`.
- Tra mã quá 30 lần, tạo quá 10 học sinh trong 15 phút từ một IP sẽ nhận 429.
- Lịch sử các bước làm theo chỉ được ghi khi có `stepKey` (bản ghi từ dữ liệu mẫu/Demo không lưu, như trước).
- Khi deploy ở chế độ Blob không có `AMC_LEARNER_TOKEN_SECRET`: token học sinh cũ (ký bằng khóa ngẫu nhiên) hết hiệu lực một lần, học sinh đăng nhập lại.

## Danh sách tệp

Sửa (27): `src/app/api/diagnostic/grade/route.ts`, `src/app/api/health/route.ts`, `src/app/api/learners/route.ts`, `src/app/api/mastery/route.ts`, `src/app/api/practice/generate/route.ts`, `src/app/api/practice/record/route.ts`, `src/app/api/scaffolding/record/route.ts`, `src/app/results/page.tsx`, `src/app/teacher/page.tsx`, `src/app/test/page.tsx`, `src/components/LcMasterySection.tsx`, `src/components/ScaffoldWalk.tsx`, `src/lib/answer-key.ts`, `src/lib/demo.ts`, `src/lib/grade-route-nodb.test.ts`, `src/lib/lc-mastery-store.ts`, `src/lib/learner-token.ts`, `src/lib/learners.ts`, `src/lib/llm-cache-policy.test.ts`, `src/lib/mastery.ts`, `src/lib/pin-rate-limit.ts`, `src/lib/practice-no-fabrication.test.ts`, `src/lib/scaffold-record-limits.test.ts`, `src/lib/scaffolding.ts`, `src/lib/session-store.ts`, `src/lib/testing/scratch-pg.ts`, `src/lib/types/skills.ts`.

Mới (10): `src/lib/answer-match.ts`, `src/lib/answer-match.test.ts`, `src/lib/grading-equivalence-route.test.ts`, `src/lib/learners-db.test.ts`, `src/lib/lc-mastery-store-db.test.ts`, `src/lib/practice-resubmit-db.test.ts`, `src/lib/learners-blob-index.test.ts`, `src/lib/rate-limit-db.test.ts`, `src/lib/learner-token-key.test.ts`, `tests/e2e/test-submit-retry.spec.ts`.
