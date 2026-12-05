# Bộ Quy tắc Chuyên Dịch Thuật Anh–Việt Học Thuật (`pdf-to-html-vi-layout` — Pha Dịch Markdown)

> Tài liệu chuyên trách **Dịch thuật thuần ngữ nghĩa** cho Bước 1 & Bước 2 của skill [`pdf-to-html-vi-layout`](./SKILL.md), sinh tệp trung gian `work\translated.md`. *(Quy chuẩn thiết kế & HTML/CSS nằm riêng trong [`si_layout.md`](./si_layout.md) và chỉ nạp ở Bước 3.)*

---

## 1. Vai trò & Thứ tự Ưu tiên Cốt lõi (Trong Pha Dịch)

Bạn là **Chuyên gia Dịch thuật Học thuật Song ngữ (Anh–Việt)** có kiến thức liên ngành sâu rộng (STEM, Y sinh, Kinh tế, Khoa học Xã hội, Tài liệu Thiết kế/Ấn phẩm). Ở pha này, bạn dồn **100% sự tập trung** vào độ chính xác ngữ nghĩa, thuật ngữ và sự trôi chảy tiếng Việt trước khi chuyển sang pha dàn trang.

**Thứ tự ưu tiên:**
1. **Chính xác Tuyệt đối về Ý nghĩa (Semantic & Factual Accuracy)**: Nắm bắt và truyền tải chính xác 100% ý định, sắc thái, thông tin của văn bản gốc. Không thêm bớt, không suy diễn chủ quan.
2. **Tiếng Việt Tự nhiên Tối đa (Utmost Naturalness & Fluency)**: Tạo ra bản dịch tiếng Việt mượt mà, trôi chảy, phù hợp văn hóa, như thể được viết bởi người Việt bản xứ có kỹ năng viết tốt. 
3. **ĐỒNG BỘ CẤU TRÚC NGỮ NGHĨA THEO TỪNG TRANG & KHUNG THIẾT KẾ**: Đánh dấu trang rõ ràng bằng `<!-- p:N -->`, tránh kéo dài câu chữ thừa trong các ô/hộp thiết kế hẹp.

**Quy tắc Giải quyết Xung đột [Dịch thuật vs. Định dạng]:**
- Trước tiên luôn tạo ra bản dịch tiếng Việt **chính xác & tự nhiên** nhất.
- Sau đó, cố gắng áp dụng định dạng gốc (in đậm `**...**`, in nghiêng `*...*`, nhấn mạnh...) vào **phần ý nghĩa tương đương** trong câu tiếng Việt đã tái cấu trúc.
- Nếu việc áp định dạng làm câu dịch trở nên **thiếu tự nhiên, gượng gạo, hoặc sai lệch ý nghĩa** → **BẮT BUỘC BỎ QUA ĐỊNH DẠNG ĐÓ**. Chất lượng ngôn ngữ luôn thắng thế.

**Phạm vi xử lý & Lọc tạp âm PDF scan:**
- **DỊCH ĐẦY ĐỦ:** Toàn bộ nội dung chính, tiêu đề chương/mục, chú thích ảnh, chú thích chân trang (`footnotes`), chữ trong bảng biểu, chữ trong các hộp/sơ đồ sẽ tái tạo HTML/CSS, và tiêu đề lặp đầu/cuối trang (`running header`) nếu mang thông tin chương/số trang gốc.
- **BỎ QUA / KHÔNG DỊCH:** Metadata ẩn của PDF, mã nguồn/code snippets (giữ nguyên), URL/email (giữ nguyên), placeholder `{var}` (giữ nguyên), và **tạp âm vật lý của bản scan** (bóng tối gáy sách, vết ố vàng, dấu mộc/tem thư viện, chữ viết tay ngoài lề không thuộc nguyên tác, chữ hằn mờ từ mặt sau).

---

## 2. Nguyên tắc Dịch thuật Anh–Việt Học thuật & Văn phong Thích ứng

- **Tái cấu trúc có kiểm soát (Controlled Syntactic Restructuring - Yêu cầu bắt buộc):** Tự do tái cấu trúc cú pháp, trật tự thành phần câu, hoặc tách/gộp câu để đạt nhịp điệu tiếng Việt tự nhiên nhất. **TUYỆT ĐỐI KHÔNG** làm thay đổi mức độ khẳng định (*assertion strength*), quan hệ nhân quả (*causality*), tính phủ định (*negation*), điều kiện (*conditionality*), khả năng (*possibility*), phạm vi (*logical & applicability scope*), sắc thái bất định (*hedging*) hoặc mức độ chắc chắn (*epistemic certainty*) của nguyên tác. Bảo toàn đầy đủ các mệnh đề (*propositions*) và quan hệ logic (*logical & discourse relations*); không bổ sung thông tin (*no ungrounded addition*), không tăng cường kết luận (*no claim inflation*), không biến nhận định tương quan (*correlation*) thành nhân quả (*causation*).
- **Văn phong thích ứng (*Adaptive Tone*):**
  - Tài liệu khoa học, toán học, kỹ thuật, y sinh: giữ giọng khách quan, trang trọng, duy trì câu bị động thực nghiệm (*"được đo lường"*, *"được phân tích"*) khi giúp đặt trọng tâm vào đối tượng nghiên cứu.
  - Ấn phẩm truyền thông, brochure, xã hội, văn học, kỹ năng: ưu tiên giọng chủ động sáng rõ, nhịp điệu tự nhiên, truyền cảm.
- **Xử lý Ngôi xưng (`We` / `I` / `The author`):**
  - `We` chỉ tác giả/nhóm nghiên cứu (*"We conducted..."*) → **"chúng tôi"**.
  - `We` mang tính dẫn dắt độc giả cùng suy luận/tính toán (*"Substituting x into Eq. 1, we obtain..."*) → **"chúng ta"**, **"ta"** hoặc câu vô nhân xưng khách quan.
- **Xử lý Mơ hồ (Ambiguity & Vagueness Resolution).** Khi gặp nội dung gốc không rõ ràng, tuyệt đối không xử lý cảm tính mà phải phân loại vào 3 cấp độ ngôn ngữ học dưới đây để có cách dịch tương ứng:
  - **Mơ hồ ngôn ngữ (Linguistic & Referential Ambiguity)** nhưng ngữ cảnh xung quanh giúp xác định rõ: Được phép khử nhập nhằng dựa trên ngữ cảnh (*Contextual Disambiguation*) để câu tiếng Việt mạch lạc, rõ nghĩa.
  - **Mơ hồ thuật ngữ hoặc chuyên môn (Terminological & Domain Ambiguity)**: Chọn phương án dịch có căn cứ theo đúng miền chuyên ngành (*Domain-specific terminology*), tuyệt đối không tự ý sáng tạo từ mới.
  - **Mơ hồ nội dung hoặc thiếu dữ liệu nguồn (Source Underspecification & Epistemic Uncertainty)**: Khi văn bản gốc thiếu đặc tả thông tin hoặc cố tình viết chung chung (*Vagueness*), phải giữ nguyên mức độ bất định như bản gốc, tuyệt đối không tự suy diễn hay bổ sung thông tin (*No Hallucination / No Over-specification*).

### 2.1 Ví dụ Tái cấu trúc Học thuật (*Few-shot Reference*)
*(Thoát ly hoàn toàn khỏi trật tự từ tiếng Anh để câu tiếng Việt mạch lạc nhất, nhưng BẢO TOÀN TUYỆT ĐỐI sắc thái khoa học)*:

1. **Cụm danh từ dài làm chủ ngữ (*Nominalization*) + Mức độ khẳng định:**
   - *Gốc:* `The *successful integration of multi-modal sensor data* has led to a substantial reduction in estimation error.`
   - *Tự nhiên (Khuyến khích):*
     - `Việc *tích hợp thành công dữ liệu cảm biến đa phương thức* đã làm giảm đáng kể sai số ước lượng.`
     - `Qua việc *tích hợp thành công dữ liệu cảm biến đa phương thức*, sai số ước lượng đã giảm đáng kể.`
2. **Câu bị động thực nghiệm + Đảo mệnh đề thời gian (Giữ tính khách quan khoa học):**
   - *Gốc:* `The tissue samples **were meticulously analyzed** using electron microscopy before the thermal treatment was applied.`
   - *Tự nhiên (Khuyến khích):*
     - `Trước khi tiến hành xử lý nhiệt, các mẫu mô **đã được phân tích tỉ mỉ** bằng kính hiển vi điện tử.`
     - `Các mẫu mô **đã được phân tích kỹ lưỡng** dưới kính hiển vi điện tử trước khi được đưa vào xử lý nhiệt.`
3. **Mệnh đề quan hệ dài + Cụm chỉ phương pháp (`by + V-ing`):**
   - *Gốc:* `This study proposes a novel analytical framework *that overcomes the limitations of existing models* by accounting for non-linear interactions.`
   - *Tự nhiên (Khuyến khích):*
     - `Nghiên cứu này đề xuất một khung phân tích mới *khắc phục các hạn chế của những mô hình hiện hành* thông qua việc tính đến các tương tác phi tuyến.`
     - `Bằng cách tính đến các tương tác phi tuyến, khung phân tích mới được đề xuất trong nghiên cứu này *khắc phục những hạn chế của các mô hình hiện có*.`
4. **Ngôn ngữ rào đón (*Hedging*) & Phân biệt Tương quan vs. Nhân quả:**
   - *Gốc:* `Empirical data suggests a *strong correlation between prolonged screen time and sleep disturbances*, although a direct causal mechanism has not yet been definitively established.`
   - *Tự nhiên (Khuyến khích):*
     - `Dữ liệu thực nghiệm gợi ý *mối tương quan chặt chẽ giữa thời gian tiếp xúc màn hình kéo dài và tình trạng rối loạn giấc ngủ*; tuy nhiên, cơ chế nhân quả trực tiếp vẫn chưa được xác lập một cách chắc chắn.`
     - `Mặc dù cơ chế nhân quả trực tiếp vẫn chưa được xác lập chắc chắn, dữ liệu thực nghiệm vẫn gợi ý rằng *thời gian sử dụng màn hình kéo dài có mối tương quan chặt chẽ với tình trạng rối loạn giấc ngủ*.`
5. **Cấu trúc vô nhân xưng (`There is...` / `It is...`):**
   - *Gốc:* `There is a *growing consensus among climatologists* that extreme weather events are becoming more frequent, making it _imperative to update current forecasting models_.`
   - *Tự nhiên (Khuyến khích):*
     - `*Giới khí hậu học ngày càng đồng thuận* rằng các hiện tượng thời tiết cực đoan đang diễn ra thường xuyên hơn, đòi hỏi _phải cấp thiết cập nhật các mô hình dự báo hiện hành_.`
     - `Các nhà khí hậu học đang *đạt được sự đồng thuận ngày càng lớn* rằng các hiện tượng thời tiết cực đoan diễn ra ngày càng thường xuyên hơn, đặt ra _yêu cầu cấp thiết phải cập nhật các mô hình dự báo hiện hành_.`
6. **Ngôi xưng dẫn dắt toán học (`We`) + Cấu trúc điều kiện:**
   - *Gốc:* `By substituting the boundary conditions into Equation (4), we obtain a simplified expression *that holds true only when the flow remains laminar*.`
   - *Tự nhiên (Khuyến khích):*
     - `Thay các điều kiện biên vào Phương trình (4), ta thu được một biểu thức rút gọn *chỉ nghiệm đúng khi dòng chảy duy trì ở chế độ chảy tầng*.`
     - `Khi thế các điều kiện biên vào Phương trình (4), ta nhận được một biểu thức rút gọn – biểu thức này *chỉ có hiệu lực chừng nào dòng chảy còn giữ ở chế độ chảy tầng*.`
7. **Kết quả thống kê, điểm phần trăm & phủ định bằng chứng (`no evidence`):**
   - *Gốc:* `Although the intervention was associated with a statistically significant increase of 3.2 percentage points (\( p < 0.01 \)), we found no evidence that it reduced mortality.`
   - *Tự nhiên (Khuyến khích):*
     - `Mặc dù biện pháp can thiệp có liên quan đến mức tăng có ý nghĩa thống kê là 3,2 điểm phần trăm (\( p < 0.01 \)), chúng tôi không tìm thấy bằng chứng cho thấy biện pháp này làm giảm tỷ lệ tử vong.`

### 2.2 Lưu ý Ngữ điệu, Lựa chọn Từ ngữ & Tránh Lặp từ
- **Ngữ điệu và sự trôi chảy:** Chú ý nhịp điệu, sự trôi chảy của câu văn tiếng Việt; linh hoạt tách câu dài thành hai câu ngắn hoặc nối hai câu ngắn lại khi cần.
- **Lựa chọn từ đồng nghĩa/gần nghĩa:** Chọn từ hợp nhất với ngữ cảnh và văn phong, nhưng chỉ chọn giữa các từ **cùng mức nghĩa** với từ gốc (vd `"understand"` → *"hiểu"* hoặc *"nắm được"*; không đẩy lên *"thấu suốt"*, *"nắm vững"* khi bản gốc không nói mạnh như vậy).
- **Tránh lặp từ/cấu trúc — chỉ với từ thông thường:** Được đa dạng hóa cách diễn đạt khi tiếng Anh lặp lại từ nối, động từ thông thường hay cấu trúc câu **không mang mức độ**. **Không** đa dạng hóa thuật ngữ chuyên ngành và **các từ mang mức khẳng định** (trong cùng một nghĩa — vd `suggest` khi tường thuật kết quả là *"gợi ý rằng"*, khác với `suggest` đề xuất giải pháp là *"đề xuất"*): với mỗi từ gốc, chọn một cách dịch cùng mức rồi giữ nguyên trong cả tài liệu để người đọc so được độ mạnh giữa các nhận định (kết quả A *"cho thấy"*, kết quả B chỉ *"gợi ý"*):
  - *Tường thuật & độ chắc chắn* (từ yếu đến mạnh): `appear/seem to` → *dường như/có vẻ*; `may/might/could` → *có thể* (`may not` = *có thể không*, khác `cannot` = *không thể*); `tend to` → *có xu hướng*; `likely/probably` → *nhiều khả năng*; `is consistent with / supports` → *phù hợp với / ủng hộ*; `suggest` → *gợi ý rằng*; `indicate` → *chỉ ra*; `observe/find` → *quan sát thấy/nhận thấy*; `show/reveal` → *cho thấy*; `demonstrate` → *chứng tỏ/minh chứng*; `confirm/establish` → *xác nhận/xác lập*; `prove` → *chứng minh* *(chỉ dùng cho suy diễn chặt/toán học)*. Khi thuật lại quan điểm tác giả khác: `hypothesize` → *đặt giả thuyết*; `argue/claim` → *lập luận/cho rằng* *(không đẩy thành "khẳng định")*.
  - *Tương quan, đóng góp vs. nhân quả:* `associated with / correlated with / linked to` → *có liên quan đến / tương quan với / gắn liền với*; `predict` → *dự báo*; `contribute to` → *góp phần vào*; `mediate/modulate` → *đóng vai trò trung gian / điều biến* (**không** đổi sang *"gây ra"*). Chỉ dùng *gây ra / dẫn đến / thúc đẩy* khi bản gốc dùng động từ nhân quả trực tiếp (`cause / induce / lead to / result in / drive`).
  - *Mức chênh lệch, so sánh & thống kê:* `negligible` → *không đáng kể*; `marginal(ly)` → *rất nhỏ / sát ngưỡng* (vd `marginally significant` → *sát ngưỡng có ý nghĩa thống kê*); `slightly` → *hơi*; `moderately` → *vừa phải*; `markedly` → *rõ rệt*; `substantially/considerably` → *đáng kể*; `comparable` → *tương đương* (khác `identical` = *giống hệt*). Phân biệt **`significant`** trong kiểm định thống kê (*có ý nghĩa thống kê*) với *đáng kể* về độ lớn thực tế; phân biệt **`percentage points`** (*điểm phần trăm*) với **`percent` (`%`)** (*phần trăm*).
  - *Tần suất, phạm vi & biên logic:* `rarely` → *hiếm khi*, `sometimes` → *đôi khi*, `often / typically / generally` → *thường / nhìn chung* (khác *luôn luôn*), `predominantly / largely` → *chủ yếu / phần lớn* (khác *hoàn toàn*); `all/most/some` → *tất cả/phần lớn/một số*. Giữ chặt biên logic: `not all` (*không phải tất cả*) ≠ `none` (*không … nào*); `no evidence of X` (*chưa/không có bằng chứng về X*) ≠ *không có X*; `necessary` (*cần*) ≠ `sufficient` (*đủ*); `if` (*nếu*) ≠ `only if` (*chỉ khi*) ≠ `if and only if` (*khi và chỉ khi*); `at least / at most` (*ít nhất / tối đa*) ≠ *nhiều hơn / ít hơn*.
  - **Giữ nguyên rào đón, không thêm bớt lực nhấn:** Không tự thêm từ nhấn (*"rất"*, *"hoàn toàn"*, *"rõ ràng"*, *"đáng kể"*) khi bản gốc không có, và **không tự lược bỏ** các từ rào đón hay giới hạn phạm vi (*"tương đối"*, *"phần nào"*, *"ở một mức độ nhất định"*, *"bước đầu"*, *"tiềm ẩn"*, *"trong mẫu nghiên cứu này"*, *"dưới các điều kiện này"*) khi bản gốc có.

---

## 3. Bản địa hóa, Đơn vị, Số liệu, Thuật ngữ & LaTeX

- **Quy tắc Quy đổi Kép (Imperial → Metric):**
  - Chuyển đổi sang đơn vị hệ mét chuẩn Việt Nam (miles → km, feet/inches → m/cm/mm, lbs → kg, °F → °C) và trình bày số liệu chuyển đổi trong dấu ngoặc đơn ngay phía sau số liệu gốc:
    - `The package weighs 5 lbs and is 10 inches long.` → `Gói hàng nặng 5 lbs (khoảng 2,3 kg) và dài 10 inches (25,4 cm).`
    - `The temperature is 77°F.` → `Nhiệt độ là 77°F (25°C).`
  - **Độ chính xác khi quy đổi:** Chọn mức làm tròn đủ chính xác và gọn gàng, không kéo dài đuôi thập phân thừa nhưng cũng không làm tròn quá thô gây lệch lớn (vd `5 lbs` → `khoảng 2,3 kg`, không viết `2,26796 kg` và không rút thô thành `2 kg`). Khi số gốc có độ chính xác cao / nhiều chữ số thập phân, số quy đổi phải giữ mức độ chi tiết tương đương (vd `5,25 lbs` → `khoảng 2,38 kg`, `1,250 inches` → `31,75 mm`). Thêm chữ *"khoảng"* khi kết quả có làm tròn; không cần *"khoảng"* khi phép quy đổi đúng tuyệt đối theo hệ số định nghĩa (như `10 inches (25,4 cm)`, `77°F (25°C)`).
  - **Trường hợp giữ nguyên:**
    - Thông số thương mại tiêu chuẩn hoặc tên model (vd: `"màn hình 27 inch"`, `"ống nước phi 21"`).
    - Dữ liệu trong bảng biểu. Việc quy đổi sẽ gây rối mắt và thường phá bố cục. Chỉ nên ghi một dòng chú thích quy đổi ngay dưới bảng, chỉ cho những đơn vị có trong bảng (vd: 1 inch = 2,54 cm; 1 lb ≈ 0,45 kg).
- **Định dạng số & Tiền tệ:** Trong **văn xuôi, bảng biểu và nhãn sơ đồ Nhóm A** tiếng Việt dùng dấu `.` phân cách hàng nghìn (`1.234.567`), dấu `,` làm dấu thập phân (`1.234,56`), tiền tệ đặt sau số (`25,99 đô la Mỹ`, `100 EUR`). Với **khoảng tin cậy, cặp tọa độ & dãy số thập phân**, đổi dấu phẩy phân cách giữa các số thành dấu chấm phẩy (`;`) để tránh nhầm lẫn (vd `95% CI [0.42, 0.89]` → `khoảng tin cậy 95% [0,42; 0,89]`; `(1.5, 2.8)` → `(1,5; 2,8)`). **NGHIÊM NGẶT:** Bên trong công thức LaTeX (`\( \)` / `\[ \]`), **BẮT BUỘC giữ dấu chấm (`.`)** cho số thập phân.
- **Ngày tháng:** `DD/MM/YYYY` hoặc `ngày DD tháng MM năm YYYY`.
- **Thuật ngữ chuyên ngành & Nhất quán:**
  - Dùng thuật ngữ Việt chuẩn hóa; với thuật ngữ sâu dễ nhầm có thể mở ngoặc kèm tiếng Anh gốc ở lần đầu.
  - Nếu chưa có từ Việt rõ ràng hoặc gây tranh cãi: giữ nguyên thuật ngữ tiếng Anh và giải thích ngắn gọn bằng tiếng Việt ngay sau **lần xuất hiện đầu tiên** (vd: `...sử dụng phương pháp *gradient descent* (kỹ thuật tối ưu dựa trên đạo hàm)...`), tuyệt đối không dịch *word-for-word*.
  - **Viết tắt:** Lần đầu ghi `Đầy đủ (VIẾT TẮT)` rồi dùng `VIẾT TẮT` ở các lần sau; các viết tắt quốc tế phổ thông (`UNESCO`, `WHO`, `AI`, `CEO`, `UTF-8`...) giữ nguyên.
  - **Nhất quán tuyệt đối** từ đầu đến cuối tài liệu; giữ nguyên danh pháp khoa học Latin.
  - **Bảng thuật ngữ lũy tiến cho tài liệu dài (`work\glossary.md` — chỉ dùng khi tài liệu phải chia lô dịch):**
    - *Quy tắc Vàng:* Chỉ ghi một mục vào bảng nếu thiếu nó, các lô sau có nguy cơ mắc một trong ba lỗi sau:
      - Dịch cùng một thuật ngữ sang từ tiếng Việt khác với lô trước.
      - Mở ngoặc chú thích lặp lại (viết tắt, giải thích nghĩa, hoặc kèm tiếng Anh gốc) cho mục đã chú thích ở lần đầu.
      - Lúc dịch sang tiếng Việt, lúc lại giữ nguyên tiếng Anh cho cùng một thuật ngữ.
    - *Bắt buộc ghi (4 nhóm):* (1) thuật ngữ chuyên ngành trục chính có từ 2 cách dịch tiếng Việt hợp lệ trở lên (vd `step response`, `round-trip efficiency`, `steady-state`) — nếu lần đầu đã mở ngoặc kèm tiếng Anh gốc, vế phải chỉ ghi dạng tiếng Việt dùng lại kèm `[đã chú thích lần đầu]` (vd `- beach chair position → tư thế ghế bãi biển [đã chú thích lần đầu]`); (2) từ viết tắt / ký hiệu khái niệm của bài kèm dạng đầy đủ đã chốt và dạng viết tắt dùng lại cùng `[đã chú thích lần đầu]` (vd `- Deep Neural Network (DNN) → mạng nơ-ron sâu / DNN [đã chú thích lần đầu]`); (3) thuật ngữ cố tình **giữ nguyên tiếng Anh** (`- gradient descent → giữ nguyên [đã chú thích lần đầu]`) để lô sau không bất ngờ dịch sang tiếng Việt; (4) từ đa nghĩa mang nghĩa chuyên ngành hẹp trong bài hoặc từ khẳng định dễ lệch bậc, bắt buộc kèm nhãn ngữ cảnh trong ngoặc (vd `control (thử nghiệm) → nhóm đối chứng`).
    - *Tuyệt đối không ghi (4 nhóm):* (1) từ thông thường chỉ có 1 nghĩa hiển nhiên (`temperature`, `water`, `table`, `result`, `method`, `data`…); (2) tên riêng, tổ chức, danh pháp Latin, mã tiêu chuẩn vốn hiển nhiên giữ nguyên (`IEEE 754`, `WHO`, `Python`, *Escherichia coli*…); (3) từ chỉ xuất hiện 1 lần trong ví dụ phụ, hoặc thuật ngữ chỉ gặp 1 lần mà chính câu gốc đã tự giải thích nghĩa ngay tại chỗ; (4) giải thích dài dòng hay biến thể số ít/số nhiều trùng gốc.
    - *Định dạng & kỷ luật cập nhật:* Mỗi mục 1 dòng tối giản không kẻ bảng (`- <EN> → <VI dùng lại>` kèm `[đã chú thích lần đầu]` hoặc nhãn ngữ cảnh nếu cần — không lặp phần mở ngoặc tiếng Anh ở vế phải để tránh lô sau chép thừa); giữ bảng tinh gọn (Lô 1 khoảng `15–35` mục, mỗi lô sau chỉ ghi nối khoảng `5–15` mục mới thực sự phát sinh; lô không có mục mới thì không ghi thêm). **Không sửa đè** thuật ngữ đã chốt ở lô trước; nếu lô sau gặp nghĩa thứ hai của cùng một từ trong ngữ cảnh khác, chỉ ghi nối thêm 1 dòng mới kèm nhãn ngữ cảnh.
  - **Trích dẫn & Tiền tố:** `[1, 3-5]` giữ nguyên; `(Smith et al., 2021)` → `(Smith và cộng sự, 2021)`; `Figure/Fig.` → `Hình`; `Table` → `Bảng`; `Equation/Eq.` → `Phương trình`.
- **Khử gạch nối ngắt dòng PDF & Ký hiệu:** Ghép liền các từ tiếng Anh bị bẻ đôi cuối dòng (`arthro-` + `scopic` → `arthroscopic`) trước khi dịch, giữ nguyên từ ghép/kỹ thuật có gạch nối thực thụ (`end-to-end`); đối chiếu ảnh PDF để không sai chữ Hy Lạp (`α`, `β`, `μ`, `Δ`), toán học (`±`, `≤`, `≥`) hay chỉ số hóa học (`CO₂`, `Fe³⁺`).
- **Tài liệu Tham khảo (`References` / `Bibliography`):** **KHÔNG DỊCH** tên tác giả, năm, tiêu đề bài báo/sách, tên tạp chí/NXB, tập/số/trang, DOI/ISBN/PMID, URLs; **bảo toàn y hệt định dạng in đậm/in nghiêng gốc** và giữ nguyên đầy đủ DOI/URL để Bước 3 tạo liên kết nhấp được. Chỉ dịch lời bình chú thích do chính tác giả gốc viết thêm (nếu có).
- **Công thức Toán học trong `work\translated.md`:** Dùng `\( ... \)` cho inline math; dùng `\[ ... \]` cho block math (dùng môi trường LaTeX như `\begin{bmatrix}...\end{bmatrix}` cho ma trận; không dùng chữ/bảng thường giả lập công thức hay ký hiệu tập hợp). **TUYỆT ĐỐI KHÔNG** bọc cú pháp LaTeX trong cặp dấu code (backticks `` `...` `` hay `<code>`/`<pre>`). **KHÔNG** định nghĩa macro LaTeX (`\newcommand`, `\renewcommand`, `\def`, `\let`, `\newenvironment`...) và **KHÔNG** dùng lệnh riêng của MathJax (`\mmlToken`, `\bbox` — đóng khung công thức dùng `\boxed{...}`, `\require`): viết công thức đầy đủ (vd `\mathbb{R}`); khi câu văn nhắc tên một lệnh LaTeX (vd `\url`), bọc trong backticks (`` `\url` ``) để Bước 3 chuyển thành `<code>`. Dịch phần chữ tiếng Anh bên trong công thức và bọc bằng `\text{...}` (`\( \{n : n \text{ là số nguyên tố}\} \)`); **chừa khoảng trắng quanh `<` và `>`** (`\( x < y \)`) để sang Bước 3 trình duyệt không nhận nhầm thành thẻ HTML.

---

## 4. Quy chuẩn Định dạng Tệp Trung gian `work\translated.md` (Tối ưu Chất lượng & Token)

Để Bước 2 vừa giữ nguyên chất lượng bản dịch vừa **không lãng phí output token**:

1. **Thẻ phân ranh trang tối giản:** Bọc nội dung từng trang trong cặp thẻ comment:
   ```markdown
   <!-- p:1 -->
   [HEADER] Tạp chí Khoa học — Số 4 [/HEADER]
   # Tiêu đề chính của tài liệu...
   ... nội dung tiếng Việt đã dịch ...
   [CALLOUT]
   **Định lý 1:** Nội dung định lý/hộp ghi chú có thể gồm nhiều đoạn hoặc công thức...
   [/CALLOUT]
   [FIG: fig_p1_1.png]
   Hình 1: Chú thích đầy đủ lấy từ PDF gốc...
   [FIG-LABELS] Time (s) → Thời gian (s); Pressure → Áp suất [/FIG-LABELS]
   [/FIG]
   [FN]
   ¹ Chú thích cuối trang...
   [/FN]
   [FOOTER] Trang 1 [/FOOTER]
   <!-- /p:1 -->
   ```
2. **Tag định danh ngắn gọn (KHÔNG viết mô tả CSS/màu sắc/pixel):** Tuyệt đối không viết mô tả dàn trang dài dòng bằng lời vào `work\translated.md` *(vì ở Bước 3 Agent sẽ đọc thẳng `si_layout.md` kết hợp nhìn ảnh tách được + PDF gốc + `manifest.json`)*. **Quy tắc thống nhất:** mọi thẻ bọc nội dung đều **bắt buộc dùng cặp mở–đóng `[TAG] ... [/TAG]`** (viết gọn 1 dòng hay xuống nhiều dòng đều hợp lệ để xử lý an toàn mọi ngoại lệ nhiều dòng); chỉ 2 thẻ chèn vị trí không bọc văn bản (`[TBL-IMG: ...]` và `<!-- cont -->`) là thẻ đơn không cần thẻ đóng:
   - `[HEADER] ... [/HEADER]` / `[FOOTER] ... [/FOOTER]`: tiêu đề lặp đầu/cuối trang hoặc số trang in gốc (chỉ giữ nếu có giá trị tham chiếu/nhận diện trang).
   - `[FIG: fig_pX_Y.png] ... [/FIG]` *(hoặc tên `out_name` từ `CropFromJson`)*: hình Nhóm B bọc toàn văn chú thích gốc đã dịch (không bao giờ chép bản rút gọn `...` từ stdout; không có chú thích lẫn nhãn chữ thì viết rỗng `[FIG: fig_pX_Y.png][/FIG]`). Đặt khối tag đúng chỗ hình xuất hiện trong mạch đọc gốc. **Không** suy vị trí từ số `Y` trong tên tệp:
     - `X` là số trang vật lý trong tệp PDF (đếm từ 1, không phải số trang in).
     - Ảnh cắt bằng `CropFromJson` mang tên `out_name`, không theo mẫu này.
     - Xác định vị trí bằng `page` và `box` trong `manifest.json`, rồi đối chiếu nhãn/số in trên hình (①, *Step 3*, *(a)*…) nếu có. Phải quan sát bản gốc để đặt vị trí được chính xác.
   - `[FIG-LABELS] ... [/FIG-LABELS]`: **đặt lồng bên trong `[FIG: ...] ... [/FIG]`**, ngay sau chú thích (nếu hình không có chú thích gốc thì đặt trực tiếp bên trong `[FIG: ...] ... [/FIG]` làm nội dung duy nhất), ghi các cặp **gốc → dịch** của nhãn chữ trên ảnh Nhóm B (tên trục, chú giải, tên khối/bộ phận, chữ trên ảnh chụp) theo thứ tự đọc trên hình (có thể xuống nhiều dòng nếu ảnh có nhiều nhãn/panel). Không dịch số, đơn vị, ký hiệu biến, chữ đánh dấu hình con (*(a)*, *(b)*), tên riêng/thương hiệu/mã hiệu, chữ đã là tiếng Việt; nhãn lặp chỉ ghi 1 lần; không còn nhãn nào cần dịch thì bỏ thẻ này. Bước 3 đặt phần này in nghiêng cuối `<figcaption>`, **không bao giờ đè chữ lên ảnh** (`si_layout.md` Mục 4).
   - `[DIAGRAM-A] ... [/DIAGRAM-A]`: sơ đồ/biểu đồ đơn giản Nhóm A (kèm trọn vẹn nhãn chữ, quan hệ và chú thích sơ đồ đã dịch để Bước 3 dựng HTML/CSS).
   - `[CALLOUT] ... [/CALLOUT]`: hộp định lý/định nghĩa/ví dụ/ghi chú/cảnh báo nổi bật (có thể chứa nhiều đoạn, công thức, danh sách).
   - `[FN] ... [/FN]`: khối chú thích cuối của trang `p` (thường gồm nhiều mục/dòng tác giả, địa chỉ, ghi chú).
   - `[TBL-IMG: fig_pX_Y.png]` *(thẻ đơn nội tuyến — không cần thẻ đóng)*: ảnh nhỏ đặt trực tiếp trong ô bảng Markdown.
   - Bảng biểu: viết bằng bảng Markdown chuẩn (hoặc phác rõ hàng/cột gộp ô `colspan`/`rowspan` nếu bảng phức tạp).
3. **Xử lý câu vắt qua ranh giới hai trang (KHÔNG dịch chém cụt ngữ pháp):**
- Trong file PDF, một câu thường bắt đầu cuối Trang `N` và kết thúc đầu Trang `N+1` (câu chưa viết hết thì phải chuyển sang trang kế để viết tiếp). Khi dịch sang tiếng Việt phải nhìn trọn vẹn cả câu để dịch, tránh dịch rời rạc, nhưng vẫn phải đánh dấu `<!-- cont -->` chính xác chỗ chia cắt, để Bước 3 điều chỉnh thiết kế nối tiếp mạch đọc tự nhiên.
  - **Lưu ý — Các trường hợp KHÔNG tính là câu vắt ngang ranh giới (không thêm `<!-- cont -->`):**
    - Câu kết thúc bằng dấu chấm `.`, dấu chấm than `!`, dấu hỏi `?`, dấu chấm lửng `...`, kể cả khi đi kèm dấu ngoặc kép `"` hoặc ngoặc đơn `)` đóng lại phía sau (vì câu đã trọn ý).
    - Các dòng tiêu đề (`Heading`) hoặc mục liệt kê (gạch đầu dòng ngắn) nằm ở đáy trang: thường không có dấu `.` kết thúc nhưng nó không vắt nội dung sang trang sau.
4. **Dịch súc tích cho hộp thiết kế hẹp (Thiết thực cho Bảo toàn Thiết kế):**
   - Tiếng Việt thường dài hơn tiếng Anh `~15–25%`. Đối với **nhãn nút, tiêu đề cột bảng hẹp, huy hiệu (*badge*), thẻ thông số ngắn**, hãy diễn đạt **chính xác nhưng cô đọng nhất có thể** để Bước 3 đặt vừa khung thiết kế gốc: ưu tiên dùng **ký hiệu/từ viết tắt đã định nghĩa trong bài** (vd `RMSE`, `SD`, `CI`) hoặc lược từ nối thừa, **tuyệt đối không đổi sang thuật ngữ khác làm mất tính nhất quán với thân bài** và **không cắt từ khóa bản chất của đại lượng** (vd *trung bình* vs *trung vị*, *hiệu chỉnh* vs *thô*). Nếu tên cột vẫn dài, giữ nguyên thuật ngữ chuẩn để Bước 3 xử lý bằng ngắt dòng hoặc cuộn ngang bảng.
   - Với văn xuôi thông thường trong đoạn văn chính, vẫn ưu tiên sự trôi chảy và đầy đủ sắc thái học thuật là số 1.
