# GLOBAL FLORA, FAUNA & PRACTICAL USE REGISTRY v0.1
# SỔ ĐĂNG KÝ THỰC VẬT, ĐỘNG VẬT VÀ CÔNG DỤNG ỨNG DỤNG

**Mã dự án:** NTTDD  
**Trạng thái:** PROVISIONAL — khung dữ liệu và các hồ sơ ứng viên phục vụ thiết kế thế giới; chưa phải toàn bộ danh sách loài CANON.  
**Phạm vi:** Thực vật, động vật, linh thực, linh dược, linh thú, yêu thú, ma thú, sinh vật đặc biệt; công dụng trong di chuyển, tu luyện, luyện đan, ẩm thực, chế tạo, nông nghiệp, sinh hoạt, quân sự, thương mại và sinh thái.  
**Tài liệu liên kết:** Module 16 — Global Naming & Bestiary Registry; World Bible 0.1; Global Climate & Ecology; Watershed C; Regional Profiles A–B–D–E.  
**Mục tiêu:** Khi viết truyện, tác giả có thể tra cứu một loài dùng được vào việc gì, cần nguyên liệu nào để chế tạo/luyện đan/nấu ăn, điều kiện khai thác ra sao và công dụng đó có giới hạn gì — không phải đối soát lại từ đầu.

---

## 1. Nguyên tắc thiết kế

1. **Một loài có thể có nhiều công dụng.** Ví dụ một loài cá có thể cung cấp thực phẩm, dầu, da/vảy làm vật liệu và một bộ phận có dược tính; mỗi công dụng phải có điều kiện và mức độ tin cậy riêng.
2. **Không phải mọi loài đều có giá trị sử dụng trực tiếp.** Nhiều loài chỉ giữ vai trò sinh thái, làm thức ăn cho loài khác hoặc là chỉ thị môi trường.
3. **Không biến mọi sinh vật thành nguyên liệu tu luyện.** Động vật, thực vật thông thường vẫn chiếm phần lớn sinh khối và đời sống thường nhật.
4. **Linh tính không đồng nghĩa ăn được, chữa bệnh hoặc có lợi.** Linh thực có thể độc; linh thú có thể mang ký sinh trùng; yêu đan không mặc định phù hợp với mọi tu sĩ.
5. **Công dụng phải có cơ chế và giới hạn.** Ghi rõ bộ phận sử dụng, cách sơ chế, độc tính, độ bền, mùa thu hoạch, tác dụng phụ, điều kiện bảo quản và đối tượng phù hợp.
6. **Phân biệt loài với sản phẩm.** Loài có ID riêng; thịt, da, dược liệu, dịch tiết, trứng, sữa, xương, phân bón và chế phẩm có mã sản phẩm riêng hoặc mã liên kết.
7. **Phân biệt công dụng tự nhiên, sau thuần dưỡng và sau chế biến.** Một con thú hoang có thể không chấp nhận cưỡi; cá thể được nuôi và huấn luyện qua nhiều thế hệ mới có thể trở thành vật cưỡi.
8. **Không mặc định công dụng phổ biến toàn cầu.** Một loài có thể được dùng làm thực phẩm ở vùng này, bị kiêng ở vùng khác, hoặc được bảo hộ vì tín ngưỡng.
9. **Không mặc định mọi loài đều có thể thuần hóa.** Khả năng thuần dưỡng phụ thuộc tập tính, vòng đời, trí tuệ, sinh sản, nhu cầu lãnh thổ và quan hệ với con người.
10. **Công dụng là dữ liệu truyện, không phải lời quảng cáo.** Ghi cả chi phí, rủi ro, nguồn cung và tác động sinh thái.

---

## 2. Hệ thống ID và liên kết dữ liệu

Dùng chung ID của Module 16:
- `FAU-REAL-xxxx`: động vật thông thường.
- `BST-SP-xxxx`: linh thú/linh cầm/linh ngư/linh trùng.
- `FLO-xxxx`: thực vật, nấm, tảo, linh thực, ma thực.
- `HAB-...`, `LOC-...`, `REG-...`: sinh cảnh, địa điểm, khu vực.

Mã ứng dụng đề xuất:
- `USE-TRN-xxxx`: di chuyển/vận tải/vật cưỡi.
- `USE-AGR-xxxx`: nông nghiệp/chăn nuôi/thụ phấn/kiểm soát sâu hại.
- `USE-ALC-xxxx`: luyện đan/dược liệu.
- `USE-FOOD-xxxx`: ẩm thực/linh thiện.
- `USE-CRAFT-xxxx`: chế tạo/vật liệu.
- `USE-HOME-xxxx`: sinh hoạt.
- `USE-MIL-xxxx`: quân sự/trinh sát/hộ vệ.
- `USE-ECO-xxxx`: sinh thái/chỉ thị môi trường.
- `PROD-xxxx`: sản phẩm hoặc nguyên liệu đã thu hoạch/chế biến.
- `PILL-xxxx`: đan dược/thành phẩm luyện đan.
- `DISH-xxxx`: món ăn/linh thiện.
- `FORM-xxxx`: công thức, phương pháp chế biến hoặc phối liệu.

Một bản ghi loài có thể liên kết nhiều USE-ID và PROD-ID. Không gắn trực tiếp một tên loài vào một công thức nếu công thức thực tế chỉ cần một bộ phận hoặc một dạng chế biến cụ thể.

---

## 3. Bộ thẻ công dụng bắt buộc

Mỗi công dụng phải ghi các trường sau:

| Trường | Nội dung |
|---|---|
| USE-ID | Mã công dụng ổn định |
| Loài nguồn | FAU/BST/FLO-ID và tên chuẩn |
| Nhóm công dụng | Di chuyển, đan dược, ẩm thực, chế tạo… |
| Sản phẩm/bộ phận | Thịt, sữa, trứng, lông, da, xương, sừng, vảy, mật, quả, rễ, lá, hoa, hạt, nhựa… |
| Cơ chế | Vì sao sản phẩm có tác dụng |
| Cách thu hoạch | Giết mổ, thu lượm, tỉa cành, lấy mật, lột xác, rụng tự nhiên… |
| Chế biến | Sơ chế, phơi, sấy, luyện, nấu, khử độc, bảo quản |
| Đối tượng sử dụng | Người thường, tu sĩ, chủng tộc cụ thể, linh thú hoặc đối tượng hạn chế |
| Công dụng chính/phụ | Tác dụng được xác nhận trong thiết kế |
| Giới hạn/rủi ro | Độc tính, phản ứng, quá liều, dị ứng, xung đột năng lượng, hỏng nhanh |
| Nguồn cung | Hoang dã, nuôi trồng, chăn nuôi, thương mại, khai thác theo mùa |
| Mức độ phổ biến | Phổ biến, khu vực, hiếm, cực hiếm, độc nhất |
| Trạng thái | CANON/PROVISIONAL/OPEN và mức chắc chắn trong thế giới |

### 3.1. Nhãn công dụng

Một loài có thể mang nhiều nhãn:
- `MOUNT-GROUND`: vật cưỡi trên mặt đất.
- `MOUNT-AIR`: vật cưỡi bay.
- `MOUNT-WATER`: vật cưỡi/di chuyển dưới nước.
- `PACK`: thồ hàng.
- `DRAUGHT`: kéo xe, kéo cày, vận chuyển nặng.
- `COURIER`: chuyển thư/tin.
- `SCOUT`: trinh sát/dẫn đường.
- `POLLINATOR`: thụ phấn.
- `PEST-CONTROL`: kiểm soát sinh vật gây hại.
- `FOOD`: thực phẩm.
- `MEDICINAL`: dược liệu.
- `ALCHEMY`: nguyên liệu luyện đan.
- `CRAFT-MATERIAL`: vật liệu chế tạo.
- `FERTILIZER`: phân bón/cải tạo đất.
- `ECO-INDICATOR`: chỉ thị sinh thái.

Nhãn chỉ là chỉ mục tra cứu, không thay thế hồ sơ công dụng và giới hạn.

---

## 4. Hệ thống di chuyển và vật cưỡi

### 4.1. Không chỉ có ngự kiếm hoặc phi hành bằng pháp khí

Các phương thức di chuyển có thể tồn tại song song:
- Đi bộ, xe kéo, thuyền, bè, xe trượt, đoàn thương lữ.
- Ngựa, linh mã, thú thồ, thú kéo xe, thú vượt địa hình.
- Linh cầm/phi thú chở người hoặc vận tải hàng không.
- Linh thú thủy sinh hỗ trợ vượt sông, hồ, biển hoặc lặn.
- Phi chu, linh chu, pháp khí bay, trận pháp truyền tống và các phương tiện tu luyện khác.

Ngự kiếm không phải phương thức mặc định của mọi người. Nó đòi hỏi năng lực, pháp khí, linh lực, kỹ thuật điều khiển và khả năng chịu tải. Người thường, tu sĩ cấp thấp, thương nhân, trẻ em, người già, người bị thương hoặc người cần vận chuyển hàng hóa vẫn cần phương tiện sinh học và cơ giới.

### 4.2. Phân loại vật cưỡi

| Nhóm | Công dụng | Điều kiện kiểm tra |
|---|---|---|
| Vật cưỡi mặt đất | Đi đường dài, vượt đồng bằng/đường núi | Tốc độ, sức bền, địa hình, tải trọng, thức ăn |
| Vật cưỡi bay | Vượt núi, vực, sông biển, đưa tin | Sải cánh, tải trọng, sức nâng, độ cao, thời tiết, điểm nghỉ |
| Vật cưỡi thủy sinh | Vượt biển/sông, lặn, cứu hộ | Hô hấp, tốc độ, dòng chảy, độ sâu, khả năng mang người |
| Thú thồ | Chở hàng qua đường khó | Khối lượng tải, sức bền, móng/chân, tính khí |
| Thú kéo | Kéo xe, cày ruộng, kéo thiết bị | Lực kéo, khả năng phối hợp, sức bền, nhu cầu dinh dưỡng |
| Sinh vật dẫn đường | Tìm đường, phát hiện nước/đường an toàn | Phạm vi cảm nhận, độ chính xác, điều kiện gây nhiễu |
| Sinh vật chuyển phát | Chuyển thư, vật nhỏ, tín hiệu | Tầm hoạt động, khả năng quay về, nguy cơ bị săn bắt |

### 4.3. Tiêu chuẩn bắt buộc khi thiết kế một loài vật cưỡi

Không được ghi đơn giản “có thể cưỡi” nếu chưa kiểm tra:
1. Kích thước và cấu trúc cơ thể có chịu được người/trọng lượng hàng không?
2. Khung xương, cơ, cánh hoặc vây có đủ sức nâng/vận chuyển không?
3. Có thể mang bao nhiêu người và bao nhiêu hành lý?
4. Tốc độ hành trình thực tế và quãng đường duy trì là bao nhiêu?
5. Cần nghỉ, ăn, uống và phục hồi trong bao lâu?
6. Có thể sinh sản trong điều kiện nuôi dưỡng hay phải bắt từ tự nhiên?
7. Tập tính có cho phép huấn luyện và hợp tác không?
8. Cần yên, dây cương, đai giữ, giáp hoặc thiết bị bảo hộ nào?
9. Có chịu được độ cao, lạnh, nóng, mưa bão, gió mạnh hoặc địa hình cụ thể không?
10. Chi phí nuôi, thức ăn, chuồng trại, thú y và nhân lực huấn luyện là bao nhiêu?

### 4.4. Phân biệt vật cưỡi với linh thú chiến đấu

- Vật cưỡi ưu tiên sức bền, tính khí ổn định, khả năng mang tải và độ an toàn.
- Linh thú chiến đấu ưu tiên năng lực phòng vệ/tấn công, phản xạ và khả năng phối hợp.
- Một loài có thể đảm nhiệm cả hai vai trò nhưng không mặc định; cá thể chiến đấu hung hãn có thể không thích hợp chở khách.
- Vật cưỡi không phải phương tiện bay vô hạn. Cần có giới hạn sức nâng, thời gian bay, độ cao, tốc độ, thời gian hồi phục và điều kiện thời tiết.
- Không phải ai cũng đủ khả năng điều khiển linh thú; cần huấn luyện, quan hệ tin cậy, khế ước hoặc thiết bị hỗ trợ tùy loài.

### 4.5. Danh mục nhu cầu vật cưỡi cần được lấp đầy

| ID nhu cầu | Vai trò cần có | Loại loài nền gợi ý | Phạm vi dùng |
|---|---|---|---|
| TRN-NEED-01 | Vật cưỡi phổ thông | Ngựa/thú móng guốc tương đương | Đường bộ, thương lữ, dân cư |
| TRN-NEED-02 | Vật cưỡi vùng núi | Dê/cừu/yak hoặc thú móng guốc leo núi | B, sơn mạch và đường dốc |
| TRN-NEED-03 | Thú thồ đường dài | Lừa/lạc đà/yak hoặc loài tương đương | Sa mạc, cao nguyên, hành lang xa |
| TRN-NEED-04 | Thú kéo nông nghiệp | Trâu/bò/ngựa kéo hoặc loài tương đương | Nông trang, đồng bằng, vận tải |
| TRN-NEED-05 | Vật cưỡi bay phổ thông | Phi thú cỡ lớn có sức nâng phù hợp | Vượt địa hình và hành trình có trạm nghỉ |
| TRN-NEED-06 | Phi thú đưa tin | Chim bay nhanh, định hướng tốt | Chuyển thư/tin, không nhất thiết chở người |
| TRN-NEED-07 | Vật cưỡi thủy sinh | Thú/cá lớn có khả năng mang tải | Sông, hồ, vùng biển |
| TRN-NEED-08 | Sinh vật chuyên dụng | Loài đặc hữu theo môi trường | Hang động, băng nguyên, đầm lầy, vùng dị thường |

Đây là các vai trò sinh thái–xã hội cần có trong thế giới, không có nghĩa mỗi vai trò chỉ có một loài. Có thể có nhiều loài thay thế theo vùng, giá thành, tầng lớp và điều kiện địa lý.

---

## 5. Danh mục công dụng cho luyện đan và dược liệu

### 5.1. Nhóm nguyên liệu cần có

| Nhóm nguyên liệu | Nguồn có thể | Vai trò trong công thức |
|---|---|---|
| Bổ dưỡng/cơ bản | Rễ, củ, hạt, quả, thịt, tủy | Bổ sung dinh dưỡng hoặc năng lượng ở mức phù hợp |
| Bổ khí/linh lực | Linh thực, quả, rễ, dịch tiết | Nguyên liệu chính hoặc phụ liệu cho đan dược bổ trợ |
| Dưỡng huyết/sinh cơ | Hoa, rễ, thịt, huyết, tủy | Hỗ trợ hồi phục theo cơ chế đã định |
| Thanh nhiệt/hạ hỏa | Lá, hoa, quả, rễ, khoáng vật | Điều hòa nhiệt tính hoặc xử lý trạng thái quá nhiệt |
| Hàn tính | Thực vật/sinh vật vùng lạnh, tinh chất đặc thù | Hỗ trợ công thức thiên hàn; có thể gây lạnh quá mức |
| Giải độc | Rễ, lá, nấm, dịch tiết, khoáng vật | Trung hòa hoặc giảm tác động của một số độc tố cụ thể |
| An thần/tĩnh tâm | Hoa, hạt, nhựa, hương liệu | Hỗ trợ giấc ngủ/tập trung; không mặc định trị mọi rối loạn |
| Cường thân/luyện thể | Thịt, gân, xương, vảy, quả, rễ | Nguyên liệu cho công thức luyện thể |
| Dẫn dược/ổn định | Nhựa cây, mật, dịch tiết, khoáng | Dẫn, kết dính, ổn định hoặc điều chỉnh phản ứng |
| Độc tính/khống chế | Nọc, độc hoa, bào tử, dịch tiết | Độc dược, thuốc mê, thuốc giải hoặc nghiên cứu độc tính |

### 5.2. Quy tắc liên kết đan dược

Mỗi đan dược cần một hồ sơ riêng:
- PILL-ID, tên, công dụng chính và đối tượng sử dụng.
- Thành phần chính, phụ liệu, chất dẫn, chất ổn định và chất xúc tác.
- ID loài nguồn và bộ phận được dùng.
- Tỷ lệ hoặc khoảng tỷ lệ; không cần chốt định lượng nếu hệ thống luyện đan chưa hoàn thiện.
- Phương pháp sơ chế, điều kiện luyện, thời gian, nhiệt độ/năng lượng.
- Tỷ lệ thành công, phẩm chất, tác dụng phụ và độc tính tích lũy.
- Nguyên liệu thay thế được hay không; nếu có thì tác động đến chất lượng.
- Giá thành, độ hiếm, mùa thu hoạch và rủi ro khai thác.
- Nguồn tri thức: tông môn, gia truyền, y sư, thương hội, di tích, thực nghiệm.

Không dùng một nguyên liệu quý hiếm làm thành phần bắt buộc cho mọi đan dược. Cần có công thức phổ thông, công thức chuyên biệt, công thức thay thế và công thức thất truyền.

---

## 6. Danh mục công dụng cho ẩm thực và linh thiện

### 6.1. Nhóm nguyên liệu

| Nhóm | Ví dụ loại nguyên liệu cần đăng ký | Công dụng |
|---|---|---|
| Lương thực | Ngũ cốc, củ, hạt, đậu | Cơm, cháo, bột, mì, bánh, thức ăn dự trữ |
| Rau và thân lá | Rau lá, măng, thân non, rong | Món xào, canh, muối chua, rau khô |
| Quả và hạt | Quả ngọt/chua, hạt dầu, quả khô | Ăn tươi, mứt, nước uống, dầu, gia vị |
| Nấm | Nấm ăn, nấm dược, nấm độc | Món ăn, gia vị, dược liệu; phải phân biệt độc tính |
| Thịt | Gia súc, gia cầm, thú rừng, linh thú được phép khai thác | Món chính, thịt khô, nước dùng |
| Cá và thủy sản | Cá, tôm, cua, sò, rong biển | Món nước, món nướng, muối, lên men |
| Sữa và trứng | Sữa, trứng, mật | Bánh, đồ uống, thực phẩm bảo quản |
| Gia vị | Muối, tiêu, ớt, gừng, thảo mộc, hương liệu | Tạo vị, khử mùi, bảo quản |
| Linh thực phẩm | Rau/quả/củ hấp thu linh khí | Linh thiện; phải ghi liều lượng và đối tượng |
| Sản phẩm lên men | Tương, mắm, rượu, giấm, men | Bảo quản và chế biến; không mặc định mọi sản phẩm có tác dụng tu luyện |

### 6.2. Quy tắc món ăn

Mỗi món ăn cần liên kết:
- DISH-ID và tên món.
- Thành phần chính/phụ, gia vị, chất tạo vị.
- Loài nguồn và sản phẩm cụ thể.
- Cách sơ chế, chế biến, bảo quản.
- Thời gian làm, thiết bị và kỹ năng cần thiết.
- Vùng văn hóa/địa phương và dị bản.
- Giá thành, tính mùa vụ, khả năng phục vụ số lượng lớn.
- Tác dụng dinh dưỡng hoặc hiệu ứng linh lực nếu có.
- Độc tính, dị ứng, kiêng kỵ và giới hạn khẩu phần.

**Linh thiện không đồng nghĩa đan dược dạng món ăn.** Món ăn có thể chỉ bổ dưỡng, ngon miệng hoặc giúp hồi phục thể lực; hiệu quả tu luyện phải có cơ chế, mức độ và giới hạn riêng. Một món ăn thường ngày không nên biến thành thuốc tăng tu vi chỉ vì có nguyên liệu linh tính.

---

## 7. Công dụng nông nghiệp và sinh hoạt

Cần đăng ký cả các loài ít hào nhoáng nhưng giúp nông trang và cộng đồng vận hành:
- Trâu/bò/thú kéo cày; thú thồ vận chuyển nông sản.
- Ong, bướm, chim và côn trùng thụ phấn.
- Chim, nhện, bọ săn mồi kiểm soát sâu hại.
- Giun, vi sinh vật và sinh vật đất hỗ trợ phân hủy/cải tạo đất.
- Loài ăn cỏ giúp quản lý thảm thực vật; loài ăn xác và phân hủy làm sạch sinh cảnh.
- Cây làm hàng rào, cây chắn gió, cây giữ đất, cây che bóng, cây làm phân xanh.
- Cây lấy gỗ, sợi, dầu, nhựa, thuốc nhuộm, giấy, vật liệu xây dựng.
- Nấm và vi sinh vật phục vụ lên men, ủ phân, xử lý phụ phẩm.
- Sinh vật chỉ thị chất lượng đất, nước, không khí hoặc biến động linh khí.

Không dùng linh thú để thay thế mọi lao động nông nghiệp. Nhiều công việc vẫn hiệu quả hơn bằng con người, công cụ, vật nuôi thường và tổ chức lao động.

---

## 8. Hồ sơ ứng viên công dụng ban đầu

Các hồ sơ dưới đây là **ứng viên thiết kế**, nhằm đặt chỗ cho công dụng cần thiết. Tên, loài, phân bố, năng lực và công dụng vẫn PROVISIONAL; không coi là sự thật đã được tác giả duyệt.

### 8.1. Nhóm di chuyển

| Mã ứng viên | Loài nền/ý tưởng | Vai trò dự kiến | Giới hạn bắt buộc |
|---|---|---|---|
| MNT-01 | Linh mã dựa trên ngựa/thú móng guốc | Vật cưỡi mặt đất phổ thông cho tu sĩ và thương lữ | Cần ăn, nghỉ, chăm sóc; không phi hành; tải trọng hữu hạn |
| MNT-02 | Sơn hành thú dựa trên dê/yak | Vật cưỡi hoặc thú thồ vùng núi | Chậm trên đồng bằng, khó nuôi ở nơi nóng ẩm |
| MNT-03 | Phi ưng cỡ lớn | Vận chuyển một người nhẹ hoặc hành lý nhỏ nếu cấu trúc cánh đủ sức nâng | Sức nâng giới hạn; cần điểm nghỉ; nguy hiểm khi gió bão |
| MNT-04 | Phi cầm đưa tin | Chuyển thư, tín hiệu hoặc vật nhỏ | Không mặc định chở người; có thể bị săn bắt hoặc lạc đường |
| MNT-05 | Thủy hành thú | Chở người/vật tư qua sông hồ hoặc vùng biển phù hợp | Phụ thuộc nước, dòng chảy, độ sâu và khả năng hô hấp |

**Lưu ý về phi thú:** một con chim lớn nhìn đẹp chưa chắc chở được người. Hồ sơ phải kiểm tra khối lượng cơ thể, diện tích cánh, cơ ngực, sức nâng và tiêu hao năng lượng. Có thể thiết kế một loài chuyên chở người và một loài chuyên đưa tin; không cần ép cùng một loài làm tất cả.

### 8.2. Nhóm thực phẩm và nông nghiệp

| Mã ứng viên | Loại loài | Công dụng dự kiến | Cần kiểm tra |
|---|---|---|---|
| AGR-FOOD-01 | Gia súc ăn cỏ | Thịt, sữa, da, phân bón, sức kéo | Sản lượng, thức ăn, bệnh, mùa sinh sản |
| AGR-FOOD-02 | Gia cầm | Thịt, trứng, lông, kiểm soát côn trùng | Thức ăn, chuồng trại, dịch bệnh |
| AGR-FOOD-03 | Ong/mật trùng | Thụ phấn, mật, sáp, sản phẩm dược/ẩm thực | Tính khí, nguồn hoa, mùa mật, nguy cơ đốt |
| AGR-FOOD-04 | Cá nước ngọt | Thực phẩm, dầu, phân/phụ phẩm | Chất lượng nước, mùa sinh sản, độc tố tích lũy |
| AGR-FOOD-05 | Nấm ăn | Thực phẩm, nguyên liệu lên men | Phân biệt loài ăn được/độc, điều kiện nuôi |
| AGR-FOOD-06 | Cây họ đậu/cây phân xanh | Lương thực, thức ăn chăn nuôi, cải tạo đất | Chu kỳ sinh trưởng, cố định đạm, luân canh |

### 8.3. Nhóm nguyên liệu dược và luyện đan

| Mã ứng viên | Dạng nguyên liệu cần có | Công dụng dự kiến | Giới hạn |
|---|---|---|---|
| ALC-01 | Linh quả hoặc linh hạt | Bổ dưỡng, làm nguyên liệu cơ bản | Không tăng tu vi vô hạn; hiệu quả tùy thể chất |
| ALC-02 | Rễ/củ dược tính | Dưỡng khí, hồi phục hoặc làm chất nền | Có thể cần thời gian sinh trưởng dài |
| ALC-03 | Hoa/thảo mộc thanh nhiệt | Điều hòa nhiệt tính, phối dược | Có thể gây phản ứng nếu dùng sai đối tượng |
| ALC-04 | Nấm/dược khuẩn | Dược liệu, men lên men hoặc chất xúc tác | Phải phân biệt loài có ích và loài độc |
| ALC-05 | Mật/nọc/dịch tiết sinh vật | Dẫn dược, giải độc hoặc độc dược | Liều lượng và quy trình xử lý nghiêm ngặt |
| ALC-06 | Xương/tủy/sừng/vảy | Luyện thể, vật liệu hoặc dược liệu | Không mặc định mọi bộ phận đều có dược tính |

---

## 9. Liên kết với 10 linh thú ứng viên đã có trong Module 16

Các liên kết dưới đây chỉ là hướng ứng dụng để kiểm tra, không tự động bổ sung công dụng chính thức:

| Loài ứng viên | Công dụng có thể nghiên cứu | Điều không được mặc định |
|---|---|---|
| Thạch Giáp Lộc | Chỉ thị rung động địa tầng; có thể nghiên cứu vai trò dẫn đường ở vùng núi/đá | Không mặc định là vật cưỡi hoặc điều khiển đá |
| Thanh Lưu Ly | Hỗ trợ nhận biết dòng chảy; có thể cộng sinh với ngư dân/người đi sông | Không tạo nước, không lọc sạch cả dòng sông |
| Nham Vĩ Dương | Leo núi, dẫn đường hoặc thồ tải nhẹ nếu cấu trúc phù hợp | Không miễn nhiễm sạt lở; không mặc định chở người |
| Tuyết Văn Ưng | Trinh sát, đưa tin; nghiên cứu khả năng vận tải nhẹ | Không mặc định đủ sức chở người trưởng thành |
| Vụ Lân Miêu | Kiểm soát gặm nhấm/côn trùng hoặc trinh sát trong rừng | Không tàng hình, không tự động thuần dưỡng |
| Bích Giáp Ngư | Chỉ thị chất lượng nước, nghiên cứu nuôi thủy sản | Không lọc sạch nguồn nước ô nhiễm |
| Trạch Văn Quy | Chỉ thị độ ẩm/nhiệt trong đầm lầy; có thể nghiên cứu làm vật nuôi quan sát sinh cảnh | Không phải kho lưu trữ nhiệt vô hạn, không di chuyển nhanh |
| Triều Vũ Hải Điêu | Dẫn đường hàng hải, báo biến động gió/mặt biển | Không điều khiển bão, không mặc định chở người |
| Ngọc Bối Hải Quy | Chỉ thị sinh thái biển; vật liệu mai chỉ được thu từ nguồn hợp pháp/rụng tự nhiên nếu phù hợp | Không săn bắt vô hạn để lấy mai; sinh trưởng chậm |
| Sương Nhung Hồ | Trinh sát vùng lạnh, chỉ thị biến động nhiệt/áp suất | Không tạo sương, không mặc định là thú cưỡi |

---

## 10. Sổ thành phẩm: đan dược, món ăn và vật liệu

Để tránh đến lúc viết truyện mới đối soát nguyên liệu, các thành phẩm cũng phải có ID và công thức liên kết.

### 10.1. Đan dược
Mỗi PILL-ID phải có:
- Tên và công dụng.
- Cấp độ/đối tượng sử dụng (khi hệ thống tu luyện đã đủ dữ liệu).
- Thành phần chính/phụ và PROD-ID của từng nguyên liệu.
- Loài nguồn, bộ phận thu hoạch và khu vực cung ứng.
- Công thức, điều kiện luyện, thời gian, tỷ lệ thành công.
- Tác dụng phụ, độc tính, điều kiện cấm dùng.
- Phiên bản công thức và nguồn tri thức.

### 10.2. Món ăn/linh thiện
Mỗi DISH-ID phải có:
- Tên món, vùng văn hóa, dị bản.
- Nguyên liệu chính/phụ, gia vị và PROD-ID.
- Loài/cây nguồn, mùa vụ và nguồn cung.
- Sơ chế, chế biến, bảo quản, khẩu phần.
- Hương vị, dinh dưỡng, hiệu ứng linh lực nếu có.
- Giá thành, độ phổ biến và điều kiện phục vụ.

### 10.3. Vật liệu
Mỗi PROD-ID phải ghi:
- Nguồn loài, bộ phận, cách thu hoạch.
- Độ bền, trọng lượng, độ đàn hồi, khả năng chịu nhiệt/ẩm/năng lượng.
- Cách xử lý, bảo quản, gia công.
- Sản phẩm thay thế và mức khan hiếm.
- Tác động sinh thái và quy định khai thác.

### 10.4. Bảng truy ngược
Mỗi nguyên liệu phải có thể truy ngược:
**PILL/DISH/PROD → nguyên liệu → loài nguồn → khu vực/sinh cảnh → mùa vụ → nguồn cung → công dụng khác.**

Nhờ đó, nếu một loài tuyệt chủng, bị cấm khai thác hoặc không xuất hiện tại khu vực nữ chính đang ở, có thể xác định ngay món ăn/đan dược/vật liệu nào bị ảnh hưởng và có nguyên liệu thay thế hay không.

---

## 11. Kinh tế, quyền tiếp cận và khai thác bền vững

- Loài phổ biến có thể được nuôi đại trà; loài quý có thể cần giấy phép, vùng bảo hộ hoặc quyền khai thác của cộng đồng.
- Một số linh thú có trí tuệ cao hoặc ý thức rõ ràng không được xem như gia súc/nguyên liệu thông thường.
- Việc săn bắt yêu thú có thể chịu luật tông môn, chính quyền, hiệp ước cộng đồng hoặc quy định bảo tồn.
- Trứng, sữa, lông rụng, sừng rụng, tơ, mật và sản phẩm thu được không gây hại có thể là nguồn cung thay thế cho giết mổ.
- Nguồn nguyên liệu phải tính đến mùa sinh sản, mật độ quần thể, thời gian tái tạo và tác động lên chuỗi thức ăn.
- Không tạo nguồn cung vô hạn chỉ vì hệ thống nông trang có thể nhân giống; tốc độ sinh trưởng và điều kiện sinh thái vẫn là giới hạn.
- Vật cưỡi quý không chỉ có giá mua: còn có chuồng trại, thức ăn, huấn luyện, chăm sóc, bảo hiểm/rủi ro, người điều khiển và trạm nghỉ.

---

## 12. Quy trình thêm loài và công dụng mới

1. Tra Module 16 để kiểm tra tên, alias và ID.
2. Xác định đây là loài mới, biến thể địa phương, cá thể đặc biệt hay tên gọi khác của loài đã có.
3. Tạo hồ sơ sinh thái trước khi gắn công dụng.
4. Kiểm tra cơ chế sinh học/năng lượng và giới hạn.
5. Tạo USE-ID cho từng công dụng riêng biệt.
6. Tạo PROD-ID nếu có sản phẩm/nguyên liệu thu hoạch.
7. Nếu là đan dược hoặc món ăn, tạo PILL-ID/DISH-ID và liên kết công thức.
8. Kiểm tra nguồn cung, mùa vụ, giá thành, quyền khai thác và tác động sinh thái.
9. Kiểm tra xem công dụng có xung đột với hồ sơ loài hoặc quy tắc thế giới không.
10. Cập nhật Module 16, Module 17, Story Bible và changelog khi cần.

---

## 13. Checklist continuity trước khi viết cảnh

### Vật cưỡi
- [ ] Loài này có thể chở người hay chỉ chở hàng/đưa tin?
- [ ] Tải trọng, tầm hoạt động, tốc độ và thời gian nghỉ đã rõ chưa?
- [ ] Nhân vật có đủ năng lực/kinh nghiệm/quan hệ để điều khiển không?
- [ ] Địa hình, thời tiết và thức ăn có phù hợp không?
- [ ] Có thiết bị yên/đai/bảo hộ cần thiết không?
- [ ] Chi phí, nguồn cung và quyền sở hữu có hợp lý không?

### Đan dược
- [ ] Công thức đã có PILL-ID chưa?
- [ ] Nguyên liệu có ID và nguồn cung chưa?
- [ ] Bộ phận nào của loài được dùng?
- [ ] Có cách sơ chế/khử độc/bảo quản không?
- [ ] Tác dụng phụ, đối tượng cấm dùng và nguyên liệu thay thế đã rõ chưa?

### Ẩm thực
- [ ] Món ăn đã có DISH-ID chưa?
- [ ] Nguyên liệu có sẵn tại vùng và mùa đó không?
- [ ] Loài/cây có ăn được không, cần sơ chế gì?
- [ ] Giá thành và quy mô chế biến có hợp lý không?
- [ ] Hiệu ứng linh thiện có bị phóng đại thành đan dược không?

### Sinh thái và khai thác
- [ ] Việc lấy nguyên liệu có gây suy giảm quần thể không?
- [ ] Loài có được bảo hộ hoặc có ý thức cao không?
- [ ] Có mùa sinh sản/di cư/ngủ đông cần tránh không?
- [ ] Có tác động dây chuyền đến thiên địch, con mồi hoặc cây trồng không?

---

## 14. Các vấn đề OPEN

1. Hệ thống phẩm cấp đan dược, linh thiện và nguyên liệu sẽ được xác lập theo tiêu chí nào?
2. Linh thú có thể ký khế ước, hợp tác tự nguyện, được thuần dưỡng hay có nhiều cơ chế khác nhau?
3. Có giới hạn pháp lý/đạo đức nào đối với việc săn bắt, nuôi nhốt và sử dụng yêu thú có trí tuệ?
4. Vật cưỡi bay có phổ biến đến mức nào ở các tầng tu luyện và tầng lớp xã hội?
5. Phi chu, pháp khí bay và linh thú bay cạnh tranh/bổ trợ nhau ra sao về chi phí, tốc độ, tải trọng và độ an toàn?
6. Công thức đan dược/món ăn được truyền bá qua tông môn, gia tộc, thương hội, y quán hay cộng đồng địa phương?
7. Có hệ thống tiêu chuẩn chất lượng, kiểm nghiệm độc tính và chứng nhận nguồn gốc nguyên liệu không?
8. Mức độ tương đồng sinh học với động vật/thực vật Trái Đất sẽ được xác lập đến đâu?
9. Những loài nào có ý thức/pháp quyền đủ để không được xem là tài nguyên khai thác?
10. Các loài và công thức đặc trưng của từng chủng tộc sẽ khác nhau như thế nào?

---


## 15. Danh mục loài khởi tạo theo khu vực

- Tài liệu: [01_WORLD/18_REGIONAL_FLORA_FAUNA_CATALOGUE_DRAFT_0.1.md](01_WORLD/18_REGIONAL_FLORA_FAUNA_CATALOGUE_DRAFT_0.1.md).
- **Trạng thái: PROVISIONAL**, tập hợp danh mục khởi tạo theo A–E, phân biệt thực vật/cây trồng, động vật thường, vật nuôi, loài hoang dã và biến thể fantasy.
- Bổ sung công dụng và giới hạn cho từng mục; kiểm tra nhu cầu vật cưỡi, nguồn thực phẩm, vật liệu, nguyên liệu dược và vai trò sinh thái.

---

## 16. Kết luận trạng thái

- Module 17 thiết lập lớp dữ liệu công dụng để liên kết loài với di chuyển, luyện đan, ẩm thực, chế tạo, nông nghiệp, sinh hoạt, quân sự, thương mại và sinh thái.
- Nhu cầu vật cưỡi mặt đất, vùng núi, bay, thủy sinh, thú thồ và thú kéo đã được đưa vào danh mục thiết kế.
- Nhu cầu nguyên liệu đan dược, món ăn, linh thiện, vật liệu và sản phẩm nông nghiệp đã được phân nhóm.
- Mười linh thú ứng viên trong Module 16 được bổ sung hướng nghiên cứu công dụng nhưng không bị gán năng lực/công dụng vượt quá hồ sơ hiện tại.
- Các mã MNT/AGR/ALC là mã ứng viên công dụng, chưa thay thế ID loài chính thức.
- Các loài, tên gọi, công thức, công dụng và phân bố trong module đều PROVISIONAL/OPEN cho đến khi tác giả duyệt.
- Không mặc định mọi linh thú đều cưỡi được, mọi linh dược đều dùng được cho mọi người, hoặc mọi nguyên liệu đều có thể khai thác vô hạn.

**Trạng thái cuối:** PROVISIONAL — chờ tác giả phản biện và duyệt.
