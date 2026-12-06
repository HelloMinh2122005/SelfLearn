# Quy Tắc 05: Cổng Kiểm Tra & Kiểm Chứng Theo Yêu Cầu (Gates and On-Demand Verification)

Quy tắc này áp dụng cho mọi thao tác tạo mới hoặc sửa nội dung giáo trình.

**Từ 05/12/2026, kiểm chứng là theo yêu cầu (on-demand).** Luồng mặc định khi tạo hoặc sửa bài chỉ có `author`: viết, chạy kiểm tra cơ học, đóng bài. `verifier` **không** được gọi tự động. Lý do: phần lớn bài học không cần kiểm lại từng claim, trong khi verifier chiếm phần lớn chi phí và thời gian của một run (xem `04-squad-orchestration.md` mục 2.1 điểm 14). Lịch sử: 20/11/2026 đến 04/12/2026 quy trình là "viết trước, kiểm chứng sau" với verifier bắt buộc cho mọi bài.

---

## 1. Nguyên Tắc Nền Tảng

1. **Trung thực vẫn là bắt buộc** (rule 01): `author` không bịa flag, tham số, URL hay số liệu. Không chắc thì bỏ ý đó hoặc nói khái quát hơn. Fact phụ thuộc phiên bản phải nêu phiên bản.
2. **Mọi fact đều có claim ID**: Mỗi câu chứa fact kỹ thuật mang tag `<!-- ev: C<P>.n -->`. Tag không tốn verifier nào ở luồng mặc định, nhưng cho phép kiểm chứng một bài bất cứ lúc nào người học yêu cầu.
3. **Verifier chỉ chạy khi người học yêu cầu** (mục 4). Teacher không tự gọi verifier, kể cả khi bài có claim phụ thuộc phiên bản. Thay vào đó, Teacher nêu các claim tác giả đánh dấu "Uncertain" trong báo cáo cuối để người học quyết định.
4. **Không nói "đã kiểm chứng" khi chưa kiểm**: Bài viết theo luồng mặc định là "đã viết", không phải "đã kiểm chứng". Chỉ được nói "đã kiểm chứng" khi có ledger và Verification Report tương ứng (mục 4).
5. **Snippet và trí nhớ không phải bằng chứng** khi kiểm chứng: verifier phải mở trang bằng `evidence.py fetch` trước khi kết luận.
6. **Người viết không tự kiểm chứng bài của mình**: khi có kiểm chứng, `verifier` là subagent riêng và không sửa bài.

---

## 2. Luồng Mặc Định: Tạo Mới hoặc Sửa Bài (không verifier)

| Cổng | Ai, khi nào | Điều kiện đạt | Khi không đạt |
| :--- | :--- | :--- | :--- |
| **G1: Draft check** | Author, ngay sau khi viết; Teacher kiểm trên báo cáo | `check_curriculum.py --only` và `evidence.py lesson` (draft mode, không `--ledger`) exit `0`: đủ 7 mục, ≤ 24 KB, 12–25 claim ID, 0 dòng fact thiếu tag | Author sửa một đợt, chạy lại một lần; Teacher gửi lại đúng phần còn thiếu |
| **G2: Close** | Author, ngay sau G1 đạt (cùng task) | Header `Trạng thái` = `Đã viết (<WRITE id>, <dd-mm-yyyy>)`; `check_curriculum.py --online --only` exit `0` (link mục 7 sống); đánh dấu `[x]` trong `CHECKLIST.md` nếu contract có `CHECKLIST_FILE` | Author báo lỗi cho Teacher |

Không có ledger, không có evidence index, không có vòng sửa claim ở luồng mặc định.

### 2.1 Patch (sửa một phần bài đã có)

Yêu cầu kiểu "cập nhật giải thích này vào file" là **patch**, không phải bài mới:

| Cổng | Patch |
| :--- | :--- |
| G1 | `evidence.py lesson <file> --base <bản sao trước khi sửa>`: tối đa 3 dòng cũ bị đổi, chỉ dòng mới cần tag, vượt 24 KB chỉ là cảnh báo (báo người học, không cắt phần khác) |
| G2 | `check_curriculum.py --only` exit `0`; xóa file `.base`; header giữ nguyên |

---

## 3. Verify Ledger (chỉ dùng khi có kiểm chứng theo yêu cầu)

Mỗi verifier ghi ledger riêng tại `<course-folder>/.evidence/verify/<WRITING_TASK_ID>-V<k>.md` (lần kiểm lại: `-RC<n>.md`). Thiếu cột nào thì báo cáo không hợp lệ.

| ID | Lesson | Claim as written | URL + section đã mở | Trích dẫn nguyên văn (≤ 300 ký tự) | Áp dụng cho (phiên bản/nền tảng) | Trạng thái | Correct statement |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| C5.3 | 6_5_5 | ... | ... | "..." | Helm 3.x | VERIFIED | |

- Trạng thái chỉ gồm: `VERIFIED`, `FAIL` (kèm câu đúng theo trang), `NOT_FOUND`.
- ID của dòng = claim ID trong bài. ID từ `C<P>.101` trở lên là fact không có tag do verifier rà soát tìm ra.
- Verifier chạy `evidence.py quotes <ledger>` trước khi báo cáo: không có dòng `MISSING`. Dấu `|` trong trích dẫn viết là `\|`.
- **Không sửa ledger cũ**. Lần kiểm lại ghi ledger mới; ledger truyền sau cùng ghi đè dòng cùng ID (`evidence.py lesson --ledger V1 … Vk RC1 …`).

---

## 4. Kiểm Chứng Theo Yêu Cầu (On-Demand Verification)

### 4.1 Khi nào được gọi verifier
Chỉ trong hai trường hợp:
1. **Người học yêu cầu rõ ràng**: "kiểm chứng bài X", "verify lại module Y", "check claim C5.3", "bài này đúng chưa, kiểm giúp tôi".
2. **Người học đặt câu hỏi mà câu trả lời cần nguồn chính thức**: nghi ngờ một fact trong bài ("chỗ này có đúng không?"), hoặc hỏi về phiên bản, giới hạn, flag mà Teacher không trả lời chắc được từ bài. Khi đó gọi **một** verifier cho đúng các claim liên quan (hoặc một câu hỏi), không kiểm cả bài.

Câu hỏi giải thích khái niệm thông thường ("X là gì?", "so sánh X và Y") thì Teacher trả lời trực tiếp, không gọi verifier, và nói rõ nếu câu trả lời thêm fact chưa kiểm.

### 4.2 Các cổng khi có kiểm chứng

| Cổng | Ai | Điều kiện đạt | Khi không đạt |
| :--- | :--- | :--- | :--- |
| **V1: Claim Verification** | Verifier × K song song (≤ 10 claim mỗi verifier; một verifier có `SWEEP` nếu kiểm cả bài) | Mọi claim `VERIFIED` trên trang đã mở, `evidence.py quotes` 0 `MISSING` | Chuyển FAIL / NOT_FOUND / tag cần thêm cho một author (V2) |
| **V2: Local Fix** | Author mới (`MODE: fix`) hoặc chính author nếu còn trong run | Chỉ đổi các câu bị nêu: FAIL → viết lại theo trích dẫn, giữ ID; NOT_FOUND → xóa fact. Không thêm claim mới | Teacher gửi lại đúng các ID còn thiếu |
| **V3: Re-check** | Một verifier mới, `MODE: recheck` | Mọi ID đã sửa đều `VERIFIED` trong ledger `-RC<n>` | Tối đa 2 vòng V2 + V3, sau đó báo người học các ID còn mở |
| **V4: Close** | Author | `evidence.py lesson <file> --ledger V1 … Vk RC…` exit `0`; header `Trạng thái` = `Đã kiểm chứng (verifier PASS, <dd-mm-yyyy>)` (chỉ khi kiểm cả bài) | Báo lỗi cho Teacher |

---

## 5. Điều Phối Subagent

1. **Không poll và không hối thúc**: Không dùng `sleep`, `tail` transcript, `manage_subagents`/`manage_task` để hỏi tiến độ. Subagent tự gửi kết quả khi xong.
2. **Mỗi task một subagent mới**: Mỗi bài là một `author` mới. Khi có kiểm chứng, mỗi chunk verifier và mỗi lần re-check là một subagent mới.
3. **Song song tối đa**: Mọi Author của một run chạy cùng lúc.
4. **Không kill Author hoặc Verifier đang chạy** trừ khi người học yêu cầu hoặc subagent đã treo quá 15 phút không có bước mới. Subagent bị kill hoặc trả kết quả rỗng: giao lại cho subagent mới. Teacher không tự viết thay.
5. **Verifier chạy trên model khác tác giả**: `TypeName: "verifier"`, `Model: "pro"`, không dùng `inherit`.

---

## 6. Sửa Nội Dung Đã Có

1. Sửa từng đoạn bằng `edit_file`. **Cấm ghi đè toàn bộ file** đã có nội dung.
2. Kết quả audit từ AI hoặc người khác là **danh sách cần xem xét**, không phải bằng chứng. Mỗi mục được sửa như một patch (mục 2.1). Có kiểm chứng hay không do người học quyết định (mục 4.1).
3. Chỉ được xóa hoặc đổi tên heading, hoặc rút gọn file đáng kể, khi người học đồng ý rõ ràng.
4. Không chỉnh trạng thái (`Trạng thái`, tick `[x]`) của bài cũ trừ khi người học yêu cầu.
