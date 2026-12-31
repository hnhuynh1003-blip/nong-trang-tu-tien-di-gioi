# GLOBAL NAMING & BESTIARY REGISTRY v0.1 — SỔ ĐĂNG KÝ DANH PHÁP, LINH THÚ, ĐỘNG VẬT VÀ ĐỊA DANH

**Mã dự án:** NTTDD  
**Trạng thái:** PROVISIONAL — quy chuẩn quản lý danh pháp và dữ liệu nền; các danh sách loài/địa điểm chưa được tác giả duyệt thành CANON, trừ tên sáu thời đại đã có trong World Bible.  
**Phạm vi:** Tên thời đại/lịch sử; tên loài động vật thông thường; tên linh thú; phân bố theo khu vực, sinh cảnh và địa điểm; tên gọi địa phương, bí danh và lịch sử xuất hiện.  
**Tài liệu nền:** World Bible 0.1; Global World Map v0.1; Global Climate & Ecology v0.1; Representative Watershed C v0.2; C Basin Cultures, Faiths & Story Locations v0.1; Regional Profiles A–B–D–E v0.1; Global Migration & Civilization Network v0.1.  
**Mục đích vận hành:** Mọi tên mới trong quá trình xây dựng thế giới phải được đăng ký và đối chiếu tại đây trước khi sử dụng lặp lại trong hồ sơ, đại cương hoặc chương truyện.

---

## 1. Mục tiêu và nguyên tắc quản lý

Tài liệu này là sổ đăng ký trung tâm (registry), không phải một bách khoa toàn thư hoàn chỉnh. Nó lưu tên chuẩn, mã định danh, quan hệ phân loại và vị trí xuất hiện để tránh trùng tên, đổi tên tùy tiện, sai phân bố hoặc tạo ra những loài không tương thích sinh thái.

### 1.1. Nguyên tắc bắt buộc

1. **Một thực thể — một mã định danh ổn định.** Tên có thể đổi theo quyết định biên tập, nhưng ID không đổi.
2. **Một tên chuẩn — có thể có nhiều tên địa phương.** Tên địa phương, tên cổ, biệt danh và tên học thuật phải được ghi là bí danh, không tạo nhầm thành loài/thực thể mới.
3. **Tên không chứng minh sự tồn tại.** Một loài được ghi trong truyền thuyết hoặc sách cổ không mặc định là loài có thật.
4. **Phân bố phải có căn cứ sinh thái và địa lý.** Không đặt loài vào một khu vực chỉ vì tên nghe hợp cảnh.
5. **Khu vực và địa điểm là hai cấp khác nhau.** Ghi “C” chưa đủ nếu câu chuyện cần biết loài xuất hiện ở thượng nguồn, trung lưu, hạ lưu hay cửa sông.
6. **Lịch sử xuất hiện phải có thời điểm và nguồn thông tin.** Một loài có thể tuyệt chủng, di cư, được du nhập hoặc chỉ được phát hiện ở thời đại muộn.
7. **Không đồng nhất động vật thường với linh thú.** Linh thú là phân loại fantasy có tiêu chí riêng; không phải cứ con vật lớn, hiếm hoặc nguy hiểm là linh thú.
8. **Không đồng nhất tên gọi với phân loại sinh học.** Một tên dân gian có thể chỉ nhiều loài khác nhau; một loài có thể có nhiều tên.
9. **Không đổi tên đã dùng trong bản thảo mà không ghi alias/redirect.** Nếu đổi, phải ghi tên cũ, tên mới, lý do, phạm vi thay thế và ngày/phiên bản.
10. **Chưa chốt thì phải ghi rõ.** Dùng PROVISIONAL hoặc OPEN; không lặng lẽ nâng thành CANON.

### 1.2. Phạm vi của registry

Registry quản lý ít nhất sáu nhóm:

- **ERA:** thời đại, kỷ nguyên, giai đoạn lịch sử và tên gọi lịch sử.
- **FAUNA-REAL:** động vật thông thường/động vật không có năng lực siêu nhiên đã xác nhận.
- **BEAST-SPIRIT:** linh thú, linh cầm, linh ngư, linh trùng và các phân nhóm linh sinh vật có hồ sơ riêng.
- **FLORA:** thực vật thông thường, linh thực, ma thực và giống cây canh tác.
- **LOCATION:** địa danh, địa hình, sinh cảnh, khu vực và điểm xuất hiện.
- **ALIAS / TERM:** tên địa phương, tên cổ, tên học thuật, thuật ngữ, tên gọi sai hoặc tên chưa xác định.

Module 16 ưu tiên ERA, FAUNA-REAL, BEAST-SPIRIT và LOCATION. Flora có thể được mở rộng trong module riêng nhưng phải dùng chung quy tắc ID và địa danh.

---

## 2. Hệ thống mã định danh

Mỗi mục được cấp ID duy nhất, không tái sử dụng kể cả khi mục bị loại khỏi danh sách đang hoạt động.

| Nhóm | Tiền tố | Ví dụ | Phạm vi |
|---|---|---|---|
| Thời đại/kỷ nguyên | ERA | ERA-001 | Thời đại, kỷ nguyên, giai đoạn lịch sử |
| Động vật thường | FAU | FAU-REAL-0001 | Loài/nhóm động vật thông thường |
| Linh thú | BST | BST-SP-0001 | Linh thú hoặc phân loài linh thú |
| Thực vật | FLO | FLO-0001 | Cây, nấm, tảo, linh thực, ma thực |
| Khu vực lớn | REG | REG-A | Vùng A–E hoặc địa vực lớn |
| Tiểu vùng/sinh cảnh | HAB | HAB-C-UPRIVER-01 | Sinh cảnh hoặc tiểu vùng |
| Địa điểm | LOC | LOC-C-0001 | Thành, trấn, núi, sông, hồ, rừng, đảo, bí cảnh |
| Tên thay thế | ALS | ALS-0001 | Bản ghi alias/đồng danh |
| Thuật ngữ | TRM | TRM-0001 | Tên gọi phân loại, thuật ngữ văn hóa/học thuật |

**Quy tắc ID:**
- ID không chứa tên riêng để không phải đổi khi đổi tên.
- Mã khu vực A–E chỉ là mã làm việc; nếu bản đồ đổi, ID cũ được giữ và ghi quan hệ khu vực mới.
- Không dùng lại ID đã đánh dấu RETIRED hoặc MERGED.
- Khi hai mục bị xác định là cùng một loài, giữ một ID chính, mục còn lại chuyển MERGED và trỏ về ID chính.
- Khi một tên cũ được chứng minh chỉ một loài khác, tách bản ghi và tạo ID mới; không sửa lịch sử dữ liệu.

---

## 3. Trạng thái dữ liệu và mức độ chắc chắn

### 3.1. Trạng thái biên tập

| Trạng thái | Ý nghĩa | Cách sử dụng |
|---|---|---|
| CANON | Tác giả đã duyệt | Được dùng nhất quán trong mọi tài liệu |
| PROVISIONAL | Đề xuất đang kiểm tra | Có thể dùng trong bản nháp nhưng phải gắn nhãn |
| OPEN | Chưa đủ dữ liệu hoặc chưa quyết định | Không dùng như sự thật đã xác lập |
| RETIRED | Không còn dùng làm mục hiện hành | Giữ để truy vết lịch sử |
| MERGED | Đã gộp vào mục khác | Phải trỏ tới ID chính |
| DISPUTED | Có nhiều cách gọi/phân loại chưa thống nhất | Giữ các cách hiểu song song |

### 3.2. Mức độ chắc chắn trong thế giới

- **Confirmed:** nhiều nguồn độc lập hoặc quan sát trực tiếp xác nhận.
- **Observed:** đã được ghi nhận tại một địa điểm/thời điểm cụ thể nhưng chưa đủ dữ liệu về toàn bộ phân bố.
- **Reported:** có lời kể/ghi chép, chưa kiểm chứng độc lập.
- **Legendary:** chỉ xuất hiện trong truyền thuyết, nghi lễ, văn học hoặc lời kể.
- **Hypothesized:** giả thuyết học thuật/tu luyện đang được tranh luận.
- **Unknown:** chưa biết.

Không trộn trạng thái biên tập với mức độ chắc chắn trong thế giới. Ví dụ: một mục PROVISIONAL có thể mô tả một loài được người dân trong truyện xác nhận là có thật; ngược lại, một mục CANON có thể ghi nhận rằng một truyền thuyết vẫn chưa được chứng minh.

---

## 4. Quy tắc đặt tên chuẩn

### 4.1. Tên chuẩn

Tên chuẩn là tên được dùng trong Story Bible, hồ sơ loài, bản đồ và bản thảo truyện.

- Ưu tiên ngắn, dễ đọc, dễ nhớ và không gây nhầm lẫn.
- Không đặt tên chỉ để nghe “fantasy”; tên phải gợi được đặc điểm, môi trường, hành vi, hình thái hoặc lịch sử.
- Không dùng cùng một tên chuẩn cho hai loài khác nhau.
- Không lạm dụng các hậu tố “linh”, “tiên”, “ma”, “huyền”, “cổ”, “thần” để tạo cảm giác kỳ ảo.
- Tên chuẩn có thể là tên phổ thông; tên học thuật/cổ ngữ/địa phương được ghi riêng.
- Tên loài không mặc định phản ánh bản chất thật. Tên “hỏa…” không có nghĩa loài đó miễn nhiễm lửa nếu chưa có dữ liệu.

### 4.2. Tên địa phương và bí danh

Mỗi alias phải ghi:
- Tên gọi.
- Ngôn ngữ/cộng đồng sử dụng.
- Khu vực và thời kỳ sử dụng.
- Loại tên: địa phương, cổ, thương mại, tôn giáo, học thuật, biệt danh, tên miệt thị hoặc tên nhầm.
- Mục tiêu tham chiếu: ID loài/địa điểm/thời đại.
- Tình trạng: còn dùng, cổ, hiếm, sai hoặc gây tranh cãi.

Một tên có thể là alias ở khu vực này nhưng là tên chuẩn của loài khác ở khu vực khác. Khi đó phải có ngữ cảnh địa lý rõ ràng, không gộp máy móc.

### 4.3. Tên theo thời đại

- Tên thời đại chính thức không thay đổi trong lời kể trung tính nếu đã được CANON.
- Cùng một thời đại có thể có tên gọi khác nhau trong sử sách của từng cộng đồng; các tên đó là alias/diễn giải lịch sử.
- Không tự đặt thêm “kỷ nguyên vàng”, “thời đại thần linh” hoặc tên tương tự làm thời đại chính thức nếu chưa được duyệt.
- Các giai đoạn nhỏ bên trong một thời đại phải có cấp phân loại riêng (ERA-SUB), không đánh đồng với sáu thời đại lớn.

### 4.4. Tên địa lý

- Tên địa điểm phải gắn với LOC-ID và cấp địa lý: thế giới → lục địa/khối đất → khu vực → tiểu vùng/lưu vực → sinh cảnh → địa điểm cụ thể.
- Không dùng một tên cho cả khu vực và một thành phố trong khu vực nếu không có lý do lịch sử rõ ràng.
- Tên cổ của một địa điểm đã đổi chủ hoặc đổi ngôn ngữ phải được lưu lại như alias.
- Tên dân gian có thể khác tên hành chính; cả hai đều được ghi nhưng phải xác định loại.

---

## 5. Danh mục thời đại và thời kỳ lịch sử

### 5.1. Sáu thời đại lớn — CANON

| ID | Tên chuẩn | Thứ tự | Trạng thái | Ghi chú |
|---|---|---:|---|---|
| ERA-001 | Sơ Khai | 1 | CANON | Thời đại đầu tiên trong khung lịch sử |
| ERA-002 | Vạn Tộc Khai Minh | 2 | CANON | Thời đại phát triển và khai minh của các tộc |
| ERA-003 | Thịnh Thế Vạn Pháp | 3 | CANON | Thời đại hưng thịnh của nhiều hệ thống pháp/tu luyện |
| ERA-004 | Đại Kiếp Phân Thiên | 4 | CANON | Thời đại gắn với biến cố lớn; bản chất và diễn biến vẫn OPEN |
| ERA-005 | Chư Tộc Phân Trị | 5 | CANON | Thời đại phân trị giữa nhiều tộc/thế lực |
| ERA-006 | Hiện Tại | 6 | CANON | Thời đại của tuyến truyện chính |

**Lưu ý:** Tên sáu thời đại là CANON. Niên đại tuyệt đối, thời lượng, mốc bắt đầu/kết thúc, trình tự sự kiện chi tiết và tên các giai đoạn nhỏ vẫn OPEN.

### 5.2. Cách ghi thời gian trong tài liệu

Khi chưa có niên đại tuyệt đối, sử dụng định dạng tương đối:
- “Cuối thời Vạn Tộc Khai Minh”.
- “Đầu thời Thịnh Thế Vạn Pháp”.
- “Trong giai đoạn hậu Đại Kiếp”.
- “Vài thế hệ trước thời Hiện Tại”.
- “Không rõ thời điểm; có thể thuộc cuối Sơ Khai hoặc đầu Vạn Tộc Khai Minh”.

Không tự tạo năm thứ X, triều đại thứ Y hoặc mốc lịch chung khi hệ thống lịch chưa được thiết kế.

### 5.3. Mẫu đăng ký thời kỳ phụ

| ID | Tên chuẩn | Thuộc thời đại | Khoảng thời gian | Đặc trưng | Trạng thái |
|---|---|---|---|---|---|
| ERA-SUB-001 | OPEN | ERA-001 | OPEN | Chưa xác định | OPEN |

Mỗi thời kỳ phụ phải có lý do phân chia: biến cố, thay đổi thiết chế, chuyển đổi công nghệ, biến động sinh thái hoặc cách gọi được cộng đồng lịch sử sử dụng. Không tạo giai đoạn chỉ để lấp bảng niên biểu.

---

## 6. Phân loại động vật thông thường và linh thú

### 6.1. Động vật thông thường — FAUNA-REAL

Là các loài động vật có cơ sở sinh học thông thường trong thế giới, không cần năng lực siêu nhiên để giải thích sự tồn tại.

Có thể gồm:
- Thú có vú trên cạn, thú bay, thú bán thủy sinh và thú biển.
- Chim, bò sát, lưỡng cư, cá.
- Côn trùng, nhện và các nhóm động vật không xương sống.
- Loài hoang dã, vật nuôi, loài di cư và loài đã được thuần dưỡng.

“Thực động vật” trong registry được hiểu là động vật thông thường, không phải “động vật có thật ngoài Trái Đất” bắt buộc phải tồn tại nguyên dạng trong thế giới. Có thể dùng loài tương đồng sinh học với động vật Trái Đất; mức độ tương đồng phải được ghi rõ nếu cần.

### 6.2. Linh thú — BEAST-SPIRIT

Linh thú là loài hoặc cá thể có đặc tính siêu nhiên gắn với linh khí, ma khí, chuyển hóa năng lượng hoặc cơ chế fantasy đã được xác lập.

Không phải mọi cá thể của một loài đều tự động là linh thú. Cần phân biệt:
- Loài động vật thường có cá thể đột biến/giác tỉnh.
- Một loài linh thú có vòng đời và sinh học riêng.
- Cá thể hoang dã có năng lực nhưng chưa được phân loại.
- Linh thú được thuần dưỡng/hợp tác với cư dân.
- Linh thú hộ địa, linh thú cộng sinh hoặc sinh vật có vai trò sinh thái đặc thù.
- Sinh vật trong truyền thuyết chưa có bằng chứng.

### 6.3. Các trục phân loại linh thú

| Trục | Nhóm phân loại gợi ý | Câu hỏi cần ghi |
|---|---|---|
| Hình thái | Thú, cầm, ngư, trùng, bò sát, lưỡng cư, đa hình | Cơ thể, kích thước, cấu trúc vận động |
| Sinh cảnh | Rừng, núi, đồng cỏ, sông hồ, đầm lầy, biển, đảo, hang động, băng nguyên | Nơi kiếm ăn, trú ẩn và sinh sản |
| Năng lượng | Linh tính, ma tính, song tính/chuyển hóa, không rõ | Nguồn năng lượng và cơ chế sử dụng |
| Sinh thái | Ăn cỏ, ăn thịt, ăn tạp, lọc thức ăn, ký sinh, phân hủy | Vị trí trong chuỗi thức ăn |
| Quan hệ với người | Hoang dã, cộng sinh, có thể thuần dưỡng, được bảo hộ, nguy hiểm | Mức độ tiếp xúc và điều kiện hợp tác |
| Mức độ nguy hiểm | Thấp, trung bình, cao, cực cao, chưa rõ | Nguy cơ thực tế, không chỉ dựa vào cấp tu vi |
| Phân bố | Đặc hữu, bản địa, di cư, du nhập, phân bố rời rạc | Vùng và hành lang di chuyển |
| Chu kỳ | Ngày/đêm, mùa, di cư, ngủ đông, sinh sản theo chu kỳ | Thời điểm quan sát và khai thác an toàn |

Không tạo một bảng cấp bậc sức mạnh duy nhất cho mọi linh thú. Một loài nhỏ có thể nguy hiểm do độc, dịch bệnh hoặc số lượng; một loài lớn có thể hiền và tránh con người.

---

## 7. Danh mục động vật thông thường theo khu vực — danh sách ứng viên

**Trạng thái toàn bộ danh sách trong mục này: PROVISIONAL.** Đây là danh sách loài tương đồng sinh học có thể dùng làm nền tham khảo, không phải tuyên bố chúng đã tồn tại hoặc phân bố chính xác trong thế giới. Chưa có địa điểm cụ thể nào được chốt. Khi dựng bản đồ chi tiết, phải kiểm tra khí hậu, nguồn nước, sinh cảnh, nguồn thức ăn và lịch sử di cư trước khi xác nhận.

### 7.1. A — lưu vực, đồng bằng, rừng ôn đới và hành lang đất liền

| Tên phổ thông ứng viên | Nhóm | Sinh cảnh có thể phù hợp | Ghi chú phân bố |
|---|---|---|---|
| Hươu | Thú móng guốc | Rừng, rìa rừng, đồng cỏ | Có thể có nhiều loài/nhánh theo khí hậu |
| Lợn rừng | Thú móng guốc | Rừng, bụi rậm, vùng nông nghiệp rìa rừng | Có thể gây thiệt hại mùa màng |
| Cáo | Thú ăn thịt nhỏ | Đồng cỏ, rừng thưa, vùng đồi | Không mặc định cùng một loài ở mọi đới |
| Rái cá | Thú bán thủy sinh | Sông, hồ, vùng đất ngập | Cần thủy vực có nguồn thức ăn |
| Lửng | Thú đào hang | Rừng, đồng cỏ, vùng đồi | Phụ thuộc nền đất và nguồn thức ăn |
| Chồn | Thú ăn thịt nhỏ | Rừng, đồng cỏ, bờ nước | Tên phổ thông có thể chỉ nhiều loài |
| Sói | Thú ăn thịt | Rừng, đồng cỏ, vùng lạnh | Cần quần thể con mồi và lãnh địa rộng |
| Gấu nâu | Thú ăn tạp lớn | Rừng ôn đới, núi, thung lũng | Chỉ dùng ở vùng đủ sinh khối |
| Hải ly | Thú gặm nhấm bán thủy sinh | Sông, hồ, rừng ven nước | Có thể tác động dòng chảy và bờ sông |
| Sếu | Chim nước | Đầm lầy, bãi bồi, đồng cỏ ẩm | Có thể là loài di cư |
| Diệc | Chim nước | Sông, hồ, ruộng, cửa sông | Phân bố theo nguồn cá/lưỡng cư |
| Cá chép | Cá nước ngọt | Sông chậm, hồ, ao | Cần kiểm tra nhiệt độ và thủy vực |
| Cá hồi | Cá di cư | Sông lạnh và vùng biển thích hợp | Chỉ đặt ở hệ sông có đường di cư phù hợp |
| Rùa nước ngọt | Bò sát | Ao, hồ, sông chậm | Cần bãi phơi nắng và nơi đẻ trứng |

### 7.2. B — cao nguyên, sơn mạch, thung lũng và vùng địa hình phân cắt

| Tên phổ thông ứng viên | Nhóm | Sinh cảnh có thể phù hợp | Ghi chú phân bố |
|---|---|---|---|
| Dê núi | Thú móng guốc | Vách đá, sườn núi, cao nguyên | Thích hợp địa hình dốc |
| Cừu núi | Thú móng guốc | Đồng cỏ núi, sườn đá | Cần vùng cỏ và nơi tránh thú săn mồi |
| Bò yak/bò Tây Tạng | Thú móng guốc | Cao nguyên lạnh | Tên làm chuẩn có thể đổi theo sinh học thế giới |
| Marmot/chuột marmot | Thú gặm nhấm | Đồng cỏ núi, cao nguyên | Có thể ngủ đông |
| Thỏ núi | Thú gặm nhấm | Đồng cỏ, bụi núi, vùng lạnh | Phải phân biệt với thỏ đồng bằng |
| Báo tuyết | Thú ăn thịt | Núi cao lạnh, địa hình đá | Chỉ ở dải núi có con mồi phù hợp |
| Linh miêu | Thú ăn thịt | Rừng núi, rừng lạnh | Phân bố phụ thuộc thảm rừng và con mồi |
| Đại bàng | Chim săn mồi | Núi, cao nguyên, vách đá | Có thể dùng nhiều loài khác nhau |
| Kền kền | Chim ăn xác | Núi, cao nguyên, vùng mở | Phụ thuộc nguồn xác động vật |
| Gà lôi | Chim mặt đất | Rừng núi, bụi rậm | Có thể phân hóa theo sinh cảnh |
| Kỳ giông | Lưỡng cư | Suối lạnh, rừng ẩm, hang | Cần nước/độ ẩm phù hợp |
| Cá hồi suối | Cá nước ngọt | Suối lạnh, nước giàu oxy | Chỉ khi thủy hệ có kết nối thích hợp |

### 7.3. C — lưu vực nóng ẩm, rừng, sông, đồng bằng ngập và cửa sông

| Tên phổ thông ứng viên | Nhóm | Sinh cảnh có thể phù hợp | Ghi chú phân bố |
|---|---|---|---|
| Khỉ macaque/khỉ đuôi dài | Linh trưởng | Rừng, rìa rừng, vùng núi thấp | Cần xác định loài cụ thể sau |
| Cầy vòi | Thú ăn tạp | Rừng, vườn cây, rìa khu dân cư | Có thể ăn quả và động vật nhỏ |
| Tê tê | Thú ăn côn trùng | Rừng, rừng thưa | Nhạy cảm với săn bắt; không mặc định phổ biến |
| Lợn rừng | Thú móng guốc | Rừng, bụi rậm, vùng nông nghiệp | Có thể xung đột với ruộng vườn |
| Nai | Thú móng guốc | Rừng, đồng cỏ ẩm, rìa rừng | Cần nguồn thức ăn theo mùa |
| Trâu nước | Thú móng guốc | Đồng bằng ngập, đầm lầy, ruộng | Có thể là vật nuôi hoặc quần thể hoang |
| Voi | Thú có vú lớn | Rừng, đồng cỏ, hành lang nước | Chỉ đặt nơi có sinh khối và hành lang rộng |
| Cá sấu | Bò sát | Sông, hồ, đầm, cửa sông tùy loài | Cần phân biệt nước ngọt/nước lợ |
| Trăn | Bò sát | Rừng, đầm, rìa sông | Phụ thuộc con mồi và nhiệt độ |
| Rắn hổ mang | Bò sát | Rừng thưa, đồng cỏ, vùng nông nghiệp | Có độc; cần mô tả hành vi hợp lý |
| Rùa mai mềm | Bò sát | Sông, hồ, vùng nước chậm | Cần bãi cát/bùn để đẻ |
| Chim mỏ sừng | Chim | Rừng nhiệt đới | Gắn với cây có hốc và nguồn quả |
| Bói cá | Chim | Sông, hồ, cửa sông | Phụ thuộc nguồn cá và bờ đậu |
| Cá trê | Cá nước ngọt | Ao, đầm, sông chậm | Có thể chịu nước ít oxy tùy loài |
| Cá chình | Cá nước ngọt/di cư | Sông, cửa sông, biển | Vòng đời cần xác định theo nhóm loài |
| Cua đồng | Giáp xác | Ruộng, mương, đầm | Có thể là thực phẩm và mắt xích sinh thái |
| Tôm nước ngọt | Giáp xác | Sông, suối, ao | Phụ thuộc chất lượng nước |
| Ếch đồng | Lưỡng cư | Ruộng, ao, vùng ngập | Gắn với mùa mưa và sinh sản |
| Muỗi | Côn trùng | Nước đọng, vùng ẩm | Có thể là vector bệnh; không dùng như chi tiết nền vô hại |

### 7.4. D — ngoại hải, quần đảo, biển, bờ đá và rạn đảo

| Tên phổ thông ứng viên | Nhóm | Sinh cảnh có thể phù hợp | Ghi chú phân bố |
|---|---|---|---|
| Rùa biển | Bò sát | Biển ấm/ôn hòa, bãi cát đẻ trứng | Cần bãi đẻ và tuyến di cư |
| Cá heo | Thú biển | Vùng biển ven bờ/ngoài khơi | Có nhiều loài, không gộp thành một loài |
| Cá voi | Thú biển | Hải vực sâu, vùng kiếm ăn theo mùa | Cần tuyến di cư và nguồn thức ăn |
| Hải cẩu | Thú biển | Bờ lạnh, đảo đá, vùng biển ôn đới/lạnh | Không đặt ở mọi đảo |
| Hải âu | Chim biển | Đảo, vách đá, biển khơi | Tổ ở nơi an toàn, thức ăn từ biển |
| Chim hải âu lớn | Chim biển | Biển khơi và đảo xa | Cần vùng gió và hành trình bay dài |
| Chim cốc | Chim biển/nước | Bờ đá, cửa sông, đảo | Ăn cá, thường tụ tập nơi có bãi đậu |
| Cua biển | Giáp xác | Bãi triều, rạn, bờ đá | Nhiều loài; cần xác định vùng triều |
| Tôm hùm | Giáp xác | Đáy biển đá/rạn | Không mặc định mọi vùng biển đều có |
| Bạch tuộc | Thân mềm | Rạn đá, đáy biển, hang ngầm | Cần nơi trú và nguồn thức ăn |
| Mực | Thân mềm | Vùng biển ven bờ/ngoài khơi | Có thể di chuyển theo mùa |
| Cá ngừ | Cá biển | Biển khơi, vùng nước giàu thức ăn | Có thể là đối tượng đánh bắt xa bờ |
| Cá rạn | Cá biển | Rạn san hô/đá | Chỉ ở vùng có điều kiện rạn phù hợp |
| Cá đuối | Cá biển | Đáy cát, vùng ven bờ/ngoài khơi | Cần phân biệt nhóm loài |
| Cá mập | Cá biển | Nhiều tầng nước tùy loài | Không mặc định tất cả đều săn người |

### 7.5. E — vùng đất phía bắc, rừng lạnh, đồng cỏ lạnh, hồ và băng nguyên

| Tên phổ thông ứng viên | Nhóm | Sinh cảnh có thể phù hợp | Ghi chú phân bố |
|---|---|---|---|
| Tuần lộc | Thú móng guốc | Đài nguyên, rừng lạnh, đồng cỏ lạnh | Có thể di cư theo mùa |
| Nai sừng tấm | Thú móng guốc | Rừng lạnh, đầm lầy, hồ | Cần sinh cảnh rừng và vùng nước |
| Bò xạ hương | Thú móng guốc | Đài nguyên lạnh | Chỉ ở vùng lạnh đủ rộng |
| Cáo Bắc Cực | Thú ăn thịt | Đài nguyên, bờ biển lạnh | Phân bố theo vùng lạnh |
| Sói xám | Thú ăn thịt | Rừng, đồng cỏ lạnh, đài nguyên | Cần quần thể con mồi |
| Linh miêu Á-Âu | Thú ăn thịt | Rừng lạnh, rừng hỗn giao | Không mặc định xuất hiện ở mọi E |
| Gấu nâu | Thú ăn tạp | Rừng lạnh, núi, thung lũng | Có thể ngủ đông/giảm hoạt động |
| Thỏ tuyết | Thú gặm nhấm | Rừng lạnh, bụi thấp, đài nguyên | Có thể đổi màu lông theo mùa |
| Chồn ermine | Thú ăn thịt nhỏ | Rừng lạnh, đồng cỏ, vùng đá | Có thể đổi màu lông theo mùa |
| Cú tuyết | Chim săn mồi | Đài nguyên và vùng mở lạnh | Phân bố phụ thuộc con mồi |
| Ngỗng trời | Chim nước | Hồ, đầm, vùng đất ngập | Có thể di cư theo mùa |
| Thiên nga | Chim nước | Hồ, sông, đầm | Cần thủy vực phù hợp |
| Cá hồi | Cá di cư | Sông lạnh và biển | Phải có đường di cư liên thông |
| Cá tuyết | Cá biển | Hải vực lạnh/ôn đới | Chỉ dùng nơi có điều kiện biển phù hợp |
| Hải cẩu | Thú biển | Bờ biển lạnh và đảo | Có thể liên kết hệ sinh thái E–D |

### 7.6. Quy tắc dùng danh sách động vật ứng viên

- Không phải tất cả loài trong bảng đều phải có mặt trong thế giới.
- Một tên phổ thông có thể cần tách thành nhiều loài theo sinh cảnh hoặc địa vực.
- Nếu chọn loài làm CANON, phải cấp ID FAU, xác định sinh cảnh, phân bố, thức ăn, sinh sản và quan hệ với người.
- Loài có phạm vi phân bố xuyên vùng phải có hành lang/điều kiện sinh thái giải thích được.
- Không dùng loài hiện đại ở mọi vùng chỉ để tạo cảm giác quen thuộc; có thể tạo loài tương đồng hoặc loài đặc hữu khi bản đồ và sinh thái yêu cầu.
- Không gắn loài vào một địa điểm cụ thể trước khi địa điểm đó có hồ sơ và vị trí tương đối.

---

## 8. Registry linh thú — cấu trúc danh mục

**Chưa chốt loài linh thú chính thức trong module này.** Không tự ý tạo hàng loạt tên linh thú trước khi phân bố sinh thái và quy tắc năng lượng được phát triển. Mục này thiết lập chuẩn để đăng ký chúng nhất quán.

### 8.1. Trường dữ liệu bắt buộc

| Trường | Nội dung |
|---|---|
| ID | BST-SP-xxxx |
| Tên chuẩn | Tên duy nhất dùng trong Story Bible |
| Tên địa phương/alias | Các tên theo cộng đồng, vùng, thời đại |
| Phân loại | Thú/cầm/ngư/trùng/bò sát/lưỡng cư/khác |
| Nguồn gốc | Loài bản địa, biến dị, giác tỉnh, lai ghép, chưa rõ |
| Năng lượng | Linh tính, ma tính, chuyển hóa, không rõ |
| Sinh cảnh | Biome và điều kiện cư trú |
| Phân bố | Khu vực, tiểu vùng, địa điểm, hành lang di cư |
| Thời đại | Lần xuất hiện/ghi nhận theo ERA-ID |
| Sinh thái | Thức ăn, kẻ săn mồi, đối thủ, vai trò trong chuỗi thức ăn |
| Sinh học | Kích thước, vòng đời, sinh sản, tuổi thọ, mùa hoạt động |
| Năng lực | Năng lực đã xác nhận, giới hạn, chi phí và điều kiện kích hoạt |
| Hành vi | Lãnh địa, tập tính, giao tiếp, phản ứng với người |
| Quan hệ với cư dân | Hoang dã, cộng sinh, vật nuôi, bảo hộ, nguy hiểm |
| Mức nguy hiểm | Đánh giá dựa trên hành vi và rủi ro thực tế |
| Tình trạng | Hoang dã, hiếm, di cư, tuyệt chủng, nuôi dưỡng, chưa rõ |
| Nguồn chứng cứ | Quan sát, hồ sơ, truyền thuyết, khảo sát, suy luận |
| Trạng thái biên tập | CANON/PROVISIONAL/OPEN/... |

### 8.2. Mẫu đăng ký linh thú

| ID | Tên chuẩn | Phân nhóm | Năng lượng | Sinh cảnh | Phân bố | Thời đại | Trạng thái |
|---|---|---|---|---|---|---|---|
| BST-SP-0001 | OPEN | OPEN | OPEN | OPEN | OPEN | OPEN | OPEN |

### 8.3. Quy tắc tạo tên linh thú

- Có thể đặt tên theo hình thái, tiếng kêu, tập tính, môi trường, màu sắc, năng lực hoặc truyền thuyết; không buộc mọi tên đều theo một công thức.
- Tên không được trùng với động vật thường nếu hai thực thể khác nhau; nếu cùng nguồn gốc, dùng tên loài gốc + định danh phân nhánh phù hợp.
- Tên địa phương phải ghi cộng đồng sử dụng; không lấy một tên địa phương làm tên toàn cầu nếu chưa có lý do.
- Loài có thể có tên cổ khác tên hiện tại; phải lưu cả hai và gắn thời đại.
- Tránh tên quá dài hoặc chồng quá nhiều tính từ. Tên chuẩn nên dễ gọi trong văn xuôi.
- Năng lực không được suy ra chỉ từ tên. Phải có hồ sơ cơ chế, giới hạn và chi phí.
- Linh thú có trí tuệ cao không mặc định là có thể nói tiếng người; giao tiếp cần được thiết kế riêng.
- Không mặc định linh thú đều có thể thuần dưỡng hoặc trở thành thú cưỡi.


### 8.4. Danh sách tên linh thú ứng viên v0.1

**Tất cả tên dưới đây là PROVISIONAL, chỉ là pool tên để tác giả lựa chọn/chỉnh sửa.** Chúng không xác lập loài chính thức, không khẳng định phân bố cuối cùng và không gắn với địa điểm cụ thể. Mỗi đề xuất có một nét sinh thái/năng lực đủ phân biệt để tránh chỉ đổi tên nhưng cùng một thiết kế.

| ID tạm | Tên linh thú ứng viên | Hình thái gợi ý | Sinh cảnh dự kiến | Đặc trưng fantasy đề xuất | Giới hạn cần giữ |
|---|---|---|---|---|---|
| BST-SP-CAND-001 | Thạch Giáp Lộc | Hươu có lớp sừng/giáp khoáng hóa | Rừng ôn đới, rìa núi A | Sừng tích khoáng và cảm nhận rung động mặt đất | Cần khoáng chất; không điều khiển đá, giáp nặng làm giảm tốc |
| BST-SP-CAND-002 | Thanh Lưu Ly | Thú bán thủy sinh dạng rái cá | Sông, hồ và suối A | Cảm nhận dòng chảy, lặn lâu và tạo nhiễu động nước nhỏ | Không tạo nước; năng lực giảm mạnh ở nơi khô |
| BST-SP-CAND-003 | Nham Vĩ Dương | Dê núi có đuôi/lông cứng như đá | Vách núi, cao nguyên B | Bám địa hình đá, phát hiện khe nứt và rung chấn nhỏ | Không miễn nhiễm sạt lở; cần bề mặt bám và thức ăn vùng núi |
| BST-SP-CAND-004 | Tuyết Văn Ưng | Chim săn mồi núi cao | Sơn mạch lạnh, cao nguyên B | Thị lực tốt trong tuyết/sương, lông giữ nhiệt và lướt gió núi | Không bay vô hạn; phụ thuộc luồng khí và con mồi |
| BST-SP-CAND-005 | Vụ Lân Miêu | Thú săn mồi nhỏ dạng mèo rừng | Rừng ẩm, rừng núi thấp C | Điều chỉnh màu/lớp lông để hòa vào sương và bóng rừng | Không tàng hình hoàn toàn; cần độ ẩm và nơi che phủ |
| BST-SP-CAND-006 | Bích Giáp Ngư | Cá nước ngọt có vảy ánh xanh | Sông sâu, hồ và vùng nước chậm C | Nhận biết biến đổi chất lượng nước qua cơ quan cảm giác đặc biệt | Không tự lọc sạch cả dòng sông; nhạy với ô nhiễm và thiếu oxy |
| BST-SP-CAND-007 | Trạch Văn Quy | Rùa đầm lầy có hoa văn trên mai | Đầm lầy, bãi ngập và cửa sông C | Mai lưu giữ nhiệt/độ ẩm, giúp sống qua biến động mực nước | Tích trữ có giới hạn; di chuyển chậm, cần vùng nước và bãi phơi |
| BST-SP-CAND-008 | Triều Vũ Hải Điêu | Chim biển săn cá | Vách đảo, bờ biển và quần đảo D | Đọc luồng gió và biến động mặt biển để tìm đàn cá | Không điều khiển bão; cần gió biển và nguồn cá |
| BST-SP-CAND-009 | Ngọc Bối Hải Quy | Rùa biển lớn | Vùng biển ấm/ôn hòa, bãi cát đảo D | Mai có cấu trúc khoáng sinh học phát sáng nhẹ theo chu kỳ | Không phải kho báu di động; sinh trưởng chậm, phụ thuộc bãi đẻ |
| BST-SP-CAND-010 | Sương Nhung Hồ | Cáo vùng lạnh có lớp lông đổi sắc theo mùa | Rừng lạnh, đồng cỏ và hồ E | Cảm nhận thay đổi nhiệt/áp suất, ngụy trang theo nền tuyết hoặc cỏ | Không tạo sương mù; khả năng ngụy trang phụ thuộc mùa và nền cảnh quan |

**Quy tắc xử lý pool ứng viên:**
- Tên chỉ được chuyển sang danh mục loài chính thức khi tác giả duyệt và hồ sơ sinh thái/năng lực được hoàn thiện.
- Có thể đổi tên nhưng phải giữ ID ứng viên và ghi tên cũ thành alias nếu đã được dùng trong tài liệu khác.
- Không bắt buộc giữ đủ hai loài cho mỗi khu vực; phân bố thực tế có thể không cân bằng.
- Không mặc định các loài này cùng xuất hiện ở thời đại Hiện Tại. Cần ghi riêng thời đại hình thành, thời đại được ghi nhận và tình trạng hiện tại.
- Không mặc định linh thú đều hiếm, mạnh hoặc có thể thuần dưỡng. Một số có thể đóng vai trò sinh thái bình thường, tránh tiếp xúc với người.

### 8.4.1. Bổ sung pool linh thú ứng viên từ Regional Catalogue v0.1

Các tên dưới đây được thêm từ Module 18. Tất cả vẫn **PROVISIONAL**; ID được cấp nối tiếp, không trùng với 10 ứng viên đầu tiên.

| ID tạm | Tên linh thú ứng viên | Hình thái/nền tảng | Sinh cảnh dự kiến | Công dụng/hướng nghiên cứu | Giới hạn cần giữ |
|---|---|---|---|---|---|
| BST-SP-CAND-011 | Linh Mã Lưu Vân | Ngựa/thú móng guốc | Đồng cỏ, lưu vực A | Vật cưỡi đường bộ, bền bỉ đường dài | Không bay; tải và tầm hoạt động hữu hạn; cần cỏ/khoáng |
| BST-SP-CAND-012 | Thanh Mộc Tằm | Tằm/dâu tằm | Vườn dâu, vùng trồng dâu A | Tạo tơ bền cho dệt vải/vật liệu nhẹ | Cần lá đúng loài; tơ thu theo chu kỳ |
| BST-SP-CAND-013 | Thủy Văn Ngưu | Trâu nước | Ruộng lầy, vùng nước nông A/C | Kéo nông cụ, cảm nhận biến động nước nông | Không miễn nhiễm lũ; không kéo tải vô hạn |
| BST-SP-CAND-014 | Thiết Bối Yak | Yak/bò lông dài vùng cao | Cao nguyên lạnh B | Thú thồ/vật cưỡi vùng núi sau huấn luyện | Tải và quãng đường hữu hạn; cần thức ăn thô và nghỉ |
| BST-SP-CAND-015 | Hỏa Vĩ Trĩ | Chim trĩ vùng rừng ấm | Rừng ấm C | Trứng/thịt nếu nuôi; lông dùng trang sức/nghi lễ | Không phun lửa; tên không đồng nghĩa năng lực hỏa công |
| BST-SP-CAND-016 | Lưu Sa Hải Mã | Cá ngựa/loài cá biển nhỏ | Thảm cỏ biển, vùng nước nông D | Cảm nhận dòng chảy cục bộ, hỗ trợ khảo sát sinh thái | Không phải vật cưỡi; kích thước nhỏ, dễ tổn thương |
| BST-SP-CAND-017 | Lam Giáp Hải Ngưu | Thú biển ăn cỏ giả tưởng | Vịnh nông, thảm cỏ biển D | Có thể hỗ trợ kéo bè/vận tải ven bờ theo quan hệ cộng sinh | Không mặc định thuần dưỡng; cần nguồn cỏ biển lớn |
| BST-SP-CAND-018 | Băng Nguyên Lộc | Tuần lộc/nai vùng lạnh | Đồng cỏ lạnh, rừng E | Vật cưỡi, thú thồ, kéo xe trượt | Cần thức ăn mùa đông; không chịu nóng kéo dài |
| BST-SP-CAND-019 | Phong Tuyết Khuyển | Chó kéo xe vùng lạnh | Rừng lạnh/đồng cỏ E | Kéo xe, dẫn đường theo nhóm, cứu hộ bão tuyết | Cần huấn luyện theo đàn; tải và thời gian hoạt động hữu hạn |

### 8.5. Phân biệt loài và cá thể

Một loài linh thú có thể có nhiều cá thể với tên riêng. Không đưa tên cá thể vào danh mục loài.

- **BST-SP:** loài linh thú.
- **CHR:** cá thể có tên riêng (có thể tạo registry nhân vật/sinh vật cá thể riêng).
- **POP:** quần thể địa phương hoặc đàn.
- **HAB:** sinh cảnh.
- **LOC:** địa điểm.

Ví dụ minh họa cấu trúc: một loài BST-SP-0001 có thể có quần thể POP-C-01 tại một thung lũng, cá thể CHR-0001 được một nhân vật nuôi; ba bản ghi không được gộp thành một.

---

## 9. Registry địa danh và vị trí xuất hiện

### 9.1. Cấp phân cấp địa lý

| Cấp | Mã | Ví dụ dạng dữ liệu |
|---|---|---|
| Thế giới | WLD | Tên thế giới còn OPEN |
| Địa vực năng lượng | DOM | Phàm vực, Linh vực, Hoang vực, Ma vực, Thiên khuyết |
| Khối địa lý/lục địa | REG | A, B, C, D, E (mã làm việc) |
| Tiểu vùng/lưu vực | SUB | Thượng nguồn C, trung lưu C, hạ lưu C, cửa sông C |
| Sinh cảnh | HAB | Rừng ẩm, đồng cỏ lạnh, đầm lầy, rạn đảo |
| Địa điểm | LOC | Núi, sông, hồ, thành, trấn, rừng, đảo, bí cảnh |
| Điểm cụ thể | SITE | Hang, bãi sinh sản, bến, trạm, cửa ải, mỏ, vườn giống |

### 9.2. Các mã khu vực làm việc hiện có

| Mã | Tên mô tả hiện tại | Trạng thái |
|---|---|---|
| REG-A | Khối lục địa phía tây; lưu vực, đồng bằng, hành lang đất liền | PROVISIONAL |
| REG-B | Khối lục địa phía đông; cao nguyên, sơn mạch, thung lũng phân cắt | PROVISIONAL |
| REG-C | Khối lục địa phía nam; lưu vực nóng ẩm, sông, đồng bằng ngập và cửa sông | PROVISIONAL |
| REG-D | Vùng ngoại hải/quần đảo/hàng hải | PROVISIONAL |
| REG-E | Vùng đất phía bắc/khí hậu lạnh; kết nối E–A vẫn PROVISIONAL | PROVISIONAL |

**CANON ở cấp mô hình:** thế giới có nhiều lục địa, đại dương, quần đảo; A–E chỉ là nhãn làm việc, không phải tên lục địa chính thức. Năm địa vực năng lượng không trùng ranh giới địa lý vật chất.

### 9.3. Địa điểm làm việc đã xuất hiện trong tài liệu

Các tên dưới đây được trích từ hồ sơ khu vực/cộng đồng hiện có. Chúng vẫn là tên làm việc PROVISIONAL, không phải địa danh canon.

| ID tạm | Tên làm việc | Khu vực/quan hệ | Nguồn tài liệu | Trạng thái |
|---|---|---|---|---|
| LOC-C-WORK-001 | Thành Hợp Lưu | C; nút đô thị/lưu vực | Module 12 | PROVISIONAL |
| LOC-C-WORK-002 | Trấn Bờ Cao | C; điểm dân cư | Module 12 | PROVISIONAL |
| LOC-C-WORK-003 | Bến Tam Triều | C; bến nước/cửa sông | Module 12 | PROVISIONAL |
| LOC-C-WORK-004 | Sơn Từ Đầu Nguồn | C; địa điểm tín ngưỡng | Module 12 | PROVISIONAL |
| LOC-C-WORK-005 | Đại Tự Mùa Gặt | C; thiết chế tín ngưỡng | Module 12 | PROVISIONAL |
| LOC-C-WORK-006 | Hải Miếu Người Trở Về | C; duyên hải/tín ngưỡng | Module 12 | PROVISIONAL |
| LOC-C-WORK-007 | Rừng Giới Hạn | C; sinh cảnh/địa điểm | Module 12 | PROVISIONAL |
| LOC-C-WORK-008 | Đầm Cổ | C; đất ngập nước | Module 12 | PROVISIONAL |
| LOC-C-WORK-009 | Di Tích Bậc Nước | C; di tích thủy lợi | Module 12 | PROVISIONAL |
| LOC-C-WORK-010 | Cổ Đạo Qua Núi | C; tuyến đường | Module 12 | PROVISIONAL |
| LOC-A-WORK-001 | Thành Lưu Nguyên | A; đô thị hợp lưu | Module 14 | PROVISIONAL |
| LOC-A-WORK-002 | Đồng Bậc Mùa | A; vùng nông nghiệp | Module 14 | PROVISIONAL |
| LOC-A-WORK-003 | Cửa Ải Trường Phong | A/E; hành lang đất liền | Module 14 | PROVISIONAL |
| LOC-A-WORK-004 | Phố Lò Bảy Nghề | A; cụm làng nghề | Module 14 | PROVISIONAL |
| LOC-A-WORK-005 | Hồ Tích Mưa | A; hồ/lưu vực | Module 14 | PROVISIONAL |
| LOC-A-WORK-006 | Kho Cũ Bờ Đông | A; di tích kho vận | Module 14 | PROVISIONAL |
| LOC-B-WORK-001 | Thành Bậc Mây | B; đô thị cao nguyên | Module 14 | PROVISIONAL |
| LOC-B-WORK-002 | Đèo Hai Mùa | B; đèo núi | Module 14 | PROVISIONAL |
| LOC-B-WORK-003 | Hồ Gương Đá | B; hồ núi | Module 14 | PROVISIONAL |
| LOC-B-WORK-004 | Lò Rèn Huyền Nham | B; cụm luyện kim | Module 14 | PROVISIONAL |
| LOC-B-WORK-005 | Vườn Dược Thạch | B; vườn dược liệu | Module 14 | PROVISIONAL |
| LOC-B-WORK-006 | Địa Cung Mạch Cũ | B; địa vực ngầm/di tích | Module 14 | PROVISIONAL |
| LOC-B-WORK-007 | Trạm Đường Vách | B; trạm đường núi | Module 14 | PROVISIONAL |
| LOC-D-WORK-001 | Cảng Bảy Luồng | D; cảng biển | Module 14 | PROVISIONAL |
| LOC-D-WORK-002 | Đảo Vườn Mưa | D; đảo/sinh cảnh | Module 14 | PROVISIONAL |
| LOC-D-WORK-003 | Eo Hải Đăng | D; eo biển | Module 14 | PROVISIONAL |
| LOC-D-WORK-004 | Xưởng Thuyền Vảy Gỗ | D; xưởng đóng thuyền | Module 14 | PROVISIONAL |
| LOC-D-WORK-005 | Quần Đảo Mù Trắng | D; quần đảo cách ly | Module 14 | PROVISIONAL |
| LOC-D-WORK-006 | Trạm Khảo Sát Hải Sinh | D; trạm nghiên cứu | Module 14 | PROVISIONAL |
| LOC-D-WORK-007 | Cảng Cũ Dưới Triều | D; cảng/di tích | Module 14 | PROVISIONAL |
| LOC-E-WORK-001 | Chợ Gió Bắc | E; chợ vùng lạnh | Module 14 | PROVISIONAL |
| LOC-E-WORK-002 | Trạm Ba Lò Sưởi | E; trạm đường mùa lạnh | Module 14 | PROVISIONAL |
| LOC-E-WORK-003 | Hồ Ngủ Đông | E; hồ vùng lạnh | Module 14 | PROVISIONAL |
| LOC-E-WORK-004 | Đồng Cỏ Trở Về | E; đồng cỏ/đường di cư | Module 14 | PROVISIONAL |
| LOC-E-WORK-005 | Thành Mỏ Xám | E; khu mỏ/đô thị | Module 14 | PROVISIONAL |
| LOC-E-WORK-006 | Rừng Đèn Thấp | E; rừng lạnh | Module 14 | PROVISIONAL |
| LOC-E-WORK-007 | Cửa Đất Phía Bắc | E; hành lang đất liền | Module 14 | PROVISIONAL |
| LOC-E-WORK-008 | Nhà Lưu Lịch Mùa | E; thiết chế lưu trữ lịch mùa | Module 14 | PROVISIONAL |

**Lưu ý:** Các mã WORK chỉ là mã tạm trong registry. Khi địa điểm được duyệt và xác định cấp địa lý, có thể chuyển sang LOC-ID chính thức nhưng phải giữ bảng ánh xạ để không đứt liên kết tài liệu.

### 9.4. Hồ sơ địa điểm tối thiểu

Mỗi địa điểm quan trọng phải ghi:
- ID và tên chuẩn.
- Tên cũ/alias và ngôn ngữ cộng đồng.
- Cấp địa lý và vị trí tương đối.
- Khu vực, địa vực năng lượng và sinh cảnh.
- Nguồn nước, địa hình và điều kiện khí hậu.
- Loài động vật/linh thú/thực vật đã ghi nhận.
- Thời đại hình thành, thời đại được ghi nhận và lịch sử đổi tên.
- Cư dân, quyền quản lý/quyền sử dụng và chức năng kinh tế.
- Tuyến tiếp cận, mùa đi lại, rủi ro và khoảng cách tương đối.
- Trạng thái biên tập và độ chắc chắn trong thế giới.

---

## 10. Bảng liên kết loài — sinh cảnh — địa điểm — thời đại

Đây là bảng quan trọng nhất để chống sai continuity. Không ghi loài chỉ bằng tên; phải gắn ID sinh cảnh, địa điểm và thời đại.

### 10.1. Mẫu bản ghi phân bố

| Species ID | Tên chuẩn | Habitat ID | Location ID | Thời đại ghi nhận | Kiểu xuất hiện | Chắc chắn |
|---|---|---|---|---|---|---|
| FAU-REAL-0001 | OPEN | HAB-OPEN | LOC-OPEN | ERA-OPEN | Bản địa/di cư/du nhập | OPEN |
| BST-SP-0001 | OPEN | HAB-OPEN | LOC-OPEN | ERA-OPEN | Hoang dã/cộng sinh/nuôi dưỡng | OPEN |

### 10.2. Kiểu xuất hiện

- **Native:** loài bản địa, có quần thể tự duy trì.
- **Migratory:** loài di cư qua khu vực theo chu kỳ.
- **Introduced:** loài được con người/sinh vật khác đưa đến.
- **Escaped/Feral:** loài nuôi thoát ra và hình thành quần thể hoang.
- **Extirpated:** biến mất khỏi khu vực nhưng còn tồn tại nơi khác.
- **Extinct:** tuyệt chủng toàn thế giới trong thiết lập.
- **Seasonal visitor:** chỉ xuất hiện theo mùa.
- **Captive/Cultivated:** chỉ ghi nhận trong nuôi dưỡng hoặc khu bảo tồn.
- **Legendary/Unverified:** mới có lời kể, chưa xác nhận.

### 10.3. Quy tắc cập nhật phân bố

- Khi thêm địa điểm xuất hiện mới, không sửa bản ghi gốc nếu đó là quan sát ở thời điểm khác; thêm dòng phân bố mới.
- Nếu loài biến mất khỏi một khu vực, ghi thời điểm và nguyên nhân giả định; không xóa địa điểm lịch sử.
- Nếu hai nguồn ghi nhận khác nhau, giữ cả hai nguồn và đánh dấu DISPUTED.
- Nếu một loài chỉ xuất hiện trong một chương do cá thể được vận chuyển đến, không suy ra đó là vùng phân bố tự nhiên.
- Khi một linh thú xuất hiện trong bí cảnh, phân biệt quần thể bản địa của bí cảnh với cá thể xâm nhập/được đưa vào.

---

## 11. Quy trình thêm tên mới khi viết truyện

Mọi tên mới phải đi qua quy trình sau:

1. **Tìm kiếm registry:** kiểm tra tên chuẩn, alias, tên gần giống và ID đã tồn tại.
2. **Xác định loại:** thời đại, động vật thường, linh thú, thực vật, địa điểm, nhân vật, thuật ngữ hay alias.
3. **Tạo ID:** cấp mã mới theo nhóm; không tái sử dụng mã cũ.
4. **Đặt tên chuẩn:** chọn tên dễ đọc, không trùng và phù hợp ngôn ngữ/cộng đồng.
5. **Gắn vị trí:** khu vực → tiểu vùng → sinh cảnh → địa điểm cụ thể nếu đã biết.
6. **Gắn thời đại:** xác định lần đầu xuất hiện, giai đoạn phổ biến, biến mất hoặc đổi tên.
7. **Kiểm tra sinh thái/lịch sử:** thức ăn, khí hậu, nguồn nước, tuyến di cư, năng lượng, quyền cư trú và lịch sử khu vực.
8. **Ghi alias:** tên địa phương, tên cổ, tên thương mại, biệt danh và cách gọi sai.
9. **Đặt trạng thái:** CANON/PROVISIONAL/OPEN và mức độ chắc chắn trong thế giới.
10. **Cập nhật tài liệu liên quan:** Master Story Bible, hồ sơ khu vực, hồ sơ sinh thái, bản đồ hoặc hồ sơ nhân vật khi cần.
11. **Kiểm tra continuity:** tìm mọi nơi tên cũ/tên mới được sử dụng và cập nhật đồng bộ.
12. **Ghi changelog:** mô tả tên/ID mới, thay đổi phân bố và lý do.

Không tạo tên mới trực tiếp trong chương truyện rồi bỏ qua registry. Nếu cần viết nháp nhanh, dùng placeholder có ID tạm và đăng ký sau trước khi khóa bản thảo.

---

## 12. Quy tắc tránh trùng lặp và trôi danh pháp

### 12.1. Trùng tên

- Hai loài khác nhau không dùng cùng tên chuẩn.
- Nếu trùng tên địa phương, phải thêm vùng/cộng đồng hoặc phân loại trong bản ghi.
- Tên địa điểm có thể lặp ở các vùng khác nhau nếu có lý do văn hóa, nhưng phải có LOC-ID riêng và tên đầy đủ khi xuất hiện trong văn bản.
- Tên cá thể không được dùng làm tên loài nếu không có quy ước đặt tên lịch sử rõ ràng.

### 12.2. Đổi tên

Mỗi lần đổi tên phải có:
- ID giữ nguyên.
- Tên cũ.
- Tên mới.
- Lý do.
- Tài liệu/chương cần cập nhật.
- Alias được giữ hay loại bỏ.
- Phiên bản và người duyệt.

### 12.3. Mở rộng phân loại

Nếu một tên dân gian được phát hiện chỉ nhiều loài:
- Giữ tên dân gian làm tên nhóm/alias.
- Tạo các ID loài riêng.
- Ghi dấu hiệu phân biệt và khu vực sử dụng.
- Không xóa tên dân gian khỏi lịch sử cộng đồng.

Nếu một loài có nhiều dạng địa phương:
- Giữ một ID loài nếu khác biệt chỉ là tên gọi.
- Tạo phân loài/biến thể riêng chỉ khi có khác biệt sinh học hoặc năng lực đủ rõ.
- Không tạo phân loài chỉ vì màu sắc hoặc kích thước thay đổi theo mùa.

---

## 13. Danh mục nguồn tên và nguồn chứng cứ

Mỗi tên/loài/địa điểm nên ghi một trong các nguồn:
- **OBS:** quan sát trực tiếp trong truyện.
- **DOC:** văn bản, bản đồ, sổ sách, hồ sơ.
- **ORAL:** truyền khẩu, lời kể.
- **RITUAL:** nghi lễ, tín ngưỡng, văn hóa.
- **ECO:** suy luận sinh thái/địa lý.
- **ARC:** thông tin từ arc hoặc sự kiện nguyên tác.
- **SYSTEM:** thông tin do hệ thống cung cấp (nếu cơ chế hệ thống được duyệt).
- **HYP:** giả thuyết nghiên cứu.
- **META:** ghi chú của tác giả/Story Bible, không phải kiến thức nhân vật trong thế giới.

Một mục có thể có nhiều nguồn. Nguồn META không được tự động biến thành tri thức mà nhân vật trong thế giới biết.

---

## 14. Mẫu bảng registry để duy trì về sau

### 14.1. Master Index

| ID | Tên chuẩn | Nhóm | Khu vực | Thời đại | Trạng thái | Tài liệu chi tiết |
|---|---|---|---|---|---|---|
| ERA-001 | Sơ Khai | ERA | Toàn thế giới | 1 | CANON | World Bible |
| ERA-002 | Vạn Tộc Khai Minh | ERA | Toàn thế giới | 2 | CANON | World Bible |
| ERA-003 | Thịnh Thế Vạn Pháp | ERA | Toàn thế giới | 3 | CANON | World Bible |
| ERA-004 | Đại Kiếp Phân Thiên | ERA | Toàn thế giới | 4 | CANON | World Bible |
| ERA-005 | Chư Tộc Phân Trị | ERA | Toàn thế giới | 5 | CANON | World Bible |
| ERA-006 | Hiện Tại | ERA | Toàn thế giới | 6 | CANON | World Bible |

### 14.2. Mẫu hồ sơ động vật thường

| Trường | Giá trị |
|---|---|
| ID | FAU-REAL-0001 |
| Tên chuẩn | OPEN |
| Tên địa phương | OPEN |
| Nhóm phân loại | OPEN |
| Kích thước | OPEN |
| Sinh cảnh | OPEN |
| Khu vực | OPEN |
| Địa điểm ghi nhận | OPEN |
| Thức ăn | OPEN |
| Sinh sản/chu kỳ | OPEN |
| Vai trò sinh thái | OPEN |
| Quan hệ với cư dân | OPEN |
| Thời đại ghi nhận | OPEN |
| Nguồn chứng cứ | OPEN |
| Trạng thái | OPEN |

### 14.3. Mẫu hồ sơ linh thú

| Trường | Giá trị |
|---|---|
| ID | BST-SP-0001 |
| Tên chuẩn | OPEN |
| Alias | OPEN |
| Phân nhóm | OPEN |
| Nguồn gốc | OPEN |
| Năng lượng | OPEN |
| Sinh cảnh | OPEN |
| Khu vực/địa điểm | OPEN |
| Thời đại ghi nhận | OPEN |
| Sinh thái/thức ăn | OPEN |
| Năng lực/giới hạn/cái giá | OPEN |
| Hành vi | OPEN |
| Quan hệ với cư dân | OPEN |
| Mức nguy hiểm | OPEN |
| Nguồn chứng cứ | OPEN |
| Trạng thái | OPEN |

### 14.4. Mẫu hồ sơ địa điểm

| Trường | Giá trị |
|---|---|
| ID | LOC-OPEN |
| Tên chuẩn | OPEN |
| Alias | OPEN |
| Cấp địa lý | OPEN |
| Khu vực | OPEN |
| Địa vực năng lượng | OPEN |
| Sinh cảnh | OPEN |
| Địa hình/nguồn nước | OPEN |
| Loài thường ghi nhận | OPEN |
| Linh thú ghi nhận | OPEN |
| Thời đại hình thành/ghi nhận | OPEN |
| Cư dân/quyền quản lý | OPEN |
| Tuyến tiếp cận/rủi ro | OPEN |
| Nguồn chứng cứ | OPEN |
| Trạng thái | OPEN |

---

## 15. Các vấn đề OPEN cần quyết định sau

1. Tên thế giới chính thức và hệ ngôn ngữ/cách phiên âm trong từng cộng đồng.
2. Quy tắc ngữ âm và cấu trúc tên theo văn hóa A–E, chủng tộc và thời đại.
3. Động vật trong thế giới có tương đồng hoàn toàn với sinh học Trái Đất hay có nhiều nhánh tiến hóa riêng?
4. Tiêu chí chính thức để phân biệt động vật thường, linh thú, yêu thú và sinh vật có trí tuệ.
5. Linh thú có thể tiến hóa/giác tỉnh theo cơ chế nào, và cơ chế đó liên hệ ra sao với linh khí/ma khí?
6. Hệ thống phân loại linh thú có do học giả/tông môn xây dựng hay mỗi cộng đồng có cách phân loại riêng?
7. Loài di cư xuyên địa vực năng lượng chịu tác động gì?
8. Có lịch chung toàn cầu hay mỗi nền văn minh dùng lịch riêng?
9. Các tên sáu thời đại có phải tên sử học hiện đại dùng chung, hay là cách dịch thống nhất cho nhiều tên cổ khác nhau?
10. Khi một loài tuyệt chủng hoặc biến mất khỏi một khu vực, nguồn tư liệu nào còn lưu giữ thông tin?

---

## 16. Checklist trước khi đưa tên vào bản thảo

- [ ] Đã tra cứu tên chuẩn và alias trong registry.
- [ ] Đã cấp ID duy nhất.
- [ ] Đã phân loại đúng nhóm.
- [ ] Đã xác định trạng thái CANON/PROVISIONAL/OPEN.
- [ ] Đã gắn khu vực và sinh cảnh phù hợp.
- [ ] Đã gắn địa điểm cụ thể nếu câu chuyện cần.
- [ ] Đã gắn thời đại hoặc ghi rõ chưa xác định.
- [ ] Đã kiểm tra nguồn thức ăn, chu kỳ sinh sản và vai trò sinh thái nếu là động vật.
- [ ] Đã phân biệt loài với cá thể.
- [ ] Đã ghi tên địa phương/alias nếu có.
- [ ] Đã cập nhật các tài liệu có liên quan.
- [ ] Đã ghi changelog khi thay đổi dữ liệu đã tồn tại.

---


## 18. Liên kết sang sổ công dụng thực vật, động vật và thành phẩm

- Tài liệu: [01_WORLD/17_GLOBAL_FLORA_FAUNA_AND_PRACTICAL_USE_REGISTRY_DRAFT_0.1.md](01_WORLD/17_GLOBAL_FLORA_FAUNA_AND_PRACTICAL_USE_REGISTRY_DRAFT_0.1.md).
- **Trạng thái: PROVISIONAL**, bổ sung lớp dữ liệu công dụng cho các loài và sản phẩm: vật cưỡi/vận tải, luyện đan, ẩm thực/linh thiện, chế tạo, nông nghiệp, sinh hoạt, quân sự và sinh thái.
- Thiết lập mã USE/PROD/PILL/DISH/FORM và cơ chế truy ngược thành phẩm → nguyên liệu → loài nguồn → khu vực/sinh cảnh/mùa vụ/nguồn cung.
- Bổ sung tiêu chuẩn kiểm tra vật cưỡi mặt đất, phi thú, thủy thú, thú thồ và thú kéo; không mặc định loài có cánh nào cũng chở được người.
- Bổ sung danh mục nhu cầu nguyên liệu cho đan dược, món ăn và linh thiện, cùng các giới hạn về độc tính, đối tượng sử dụng, mùa vụ, chi phí và khai thác bền vững.

---


## 20. Danh mục loài theo khu vực A–E

- Tài liệu: [01_WORLD/18_REGIONAL_FLORA_FAUNA_CATALOGUE_DRAFT_0.1.md](01_WORLD/18_REGIONAL_FLORA_FAUNA_CATALOGUE_DRAFT_0.1.md).
- **Trạng thái: PROVISIONAL**, danh mục khởi tạo cây trồng/thực vật, động vật thông thường, vật nuôi, loài hoang dã và biến thể fantasy theo A–E; bao gồm phân bố theo bốn miền của lưu vực C.
- Mọi loài mới dùng ID FLO-REG, FAU-REG, BST-REG; tên/alias được quản lý theo Module 16; công dụng được liên kết với Module 17.

---

## 21. Kết luận trạng thái

- Sáu thời đại lớn là CANON và đã được đưa vào registry với ERA-ID cố định.
- A–E tiếp tục là mã khu vực làm việc; không biến thành tên lục địa chính thức.
- Các tên địa điểm lấy từ Module 12 và 14 được tập hợp thành danh mục tra cứu, nhưng vẫn là tên làm việc PROVISIONAL.
- Danh sách động vật thông thường là danh sách ứng viên theo sinh cảnh, không xác nhận phân bố chính xác.
- Danh mục linh thú chưa tự ý tạo tên loài mới; đã thiết lập chuẩn dữ liệu, quy tắc đặt tên và quy trình đăng ký chúng nhất quán.
- Mọi loài phải gắn với khu vực/sinh cảnh/địa điểm/thời đại và nguồn chứng cứ phù hợp.
- Mọi tên mới phải được kiểm tra registry trước khi sử dụng lặp lại.
- Không có nội dung OPEN hoặc PROVISIONAL nào tự động trở thành CANON.

**Trạng thái cuối:** PROVISIONAL — chờ tác giả duyệt quy chuẩn và danh mục ứng viên.
