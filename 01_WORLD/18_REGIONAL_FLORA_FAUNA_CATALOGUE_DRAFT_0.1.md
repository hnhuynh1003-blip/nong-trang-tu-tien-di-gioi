# REGIONAL FLORA & FAUNA CATALOGUE v0.1
# DANH MỤC THỰC VẬT, ĐỘNG VẬT VÀ LOÀI ỨNG DỤNG THEO KHU VỰC A–E

**Mã dự án:** NTTDD  
**Trạng thái:** PROVISIONAL — danh mục khởi tạo theo sinh cảnh và nhu cầu sử dụng; chưa phải danh sách đầy đủ hoặc CANON.  
**Tài liệu phụ thuộc:** Module 09 — Global Climate & Ecology; Module 11 — Representative Watershed C; Module 14 — Regional Profiles A–B–D–E; Module 16 — Naming & Bestiary Registry; Module 17 — Practical Use Registry.  
**Nguyên tắc:** Danh mục này là bộ khởi tạo có công dụng cụ thể, không phải toàn bộ đa dạng sinh học của thế giới. Mỗi khu vực còn có hàng trăm hoặc hàng nghìn loài chưa đăng ký.

---

## 1. Mục tiêu và phạm vi

Module 18 chuyển các nhóm sinh cảnh A–E thành danh mục loài có thể dùng trực tiếp trong thiết kế truyện. Mỗi mục được ghi theo bốn lớp:

1. **Loài nền:** động vật/thực vật thông thường hoặc tương đồng sinh học.
2. **Biến thể fantasy:** linh thực, ma thực, linh thú, yêu thú hoặc dị chủng có thể phát triển từ loài nền.
3. **Công dụng:** di chuyển, thực phẩm, luyện đan, chế tạo, nông nghiệp, sinh hoạt, thương mại và sinh thái.
4. **Điều kiện và giới hạn:** nơi sống, mùa vụ, cách thu hoạch, nguồn cung, độc tính, khả năng thuần dưỡng và tác động sinh thái.

Đây là danh mục theo khu vực chức năng A–E, không phải ranh giới phân bố tuyệt đối. Loài di cư, loài du nhập, loài phân bố xuyên vùng và các nhánh địa phương sẽ được ghi riêng khi có đủ dữ liệu.

## 2. Quy tắc ID và trạng thái

- `FLO-REG-xxxx`: thực vật/cây trồng/nấm/tảo thuộc danh mục khu vực.
- `FAU-REG-xxxx`: động vật thông thường thuộc danh mục khu vực.
- `BST-REG-xxxx`: biến thể linh thú/yêu thú được đề xuất trong danh mục khu vực.
- ID là mã làm việc ổn định; nếu tên đổi, giữ ID và cập nhật alias trong Module 16.
- Các mã FLO-REG/FAU-REG là ID loài trong danh mục khu vực. Các biến thể linh thú dùng trực tiếp BST-SP-CAND-ID của Module 16; không tạo ID thứ hai cho cùng một loài. Các biến thể mới nối tiếp BST-SP-CAND-011 trở đi.

Tất cả mục loài mới trong Module 18 hiện là **PROVISIONAL**. Tên loài thông thường có thể là tên nhóm phổ thông; chưa khẳng định mọi giống/loài sinh học tương ứng đều tồn tại nguyên dạng.

## 3. Quy ước công dụng

| Nhãn | Ý nghĩa |
|---|---|
| FOOD | Thực phẩm thông thường |
| SPIRIT-FOOD | Nguyên liệu linh thiện; cần xác định liều và đối tượng |
| ALCHEMY | Nguyên liệu dược/luyện đan |
| MOUNT-GROUND | Vật cưỡi mặt đất |
| MOUNT-AIR | Vật cưỡi bay |
| MOUNT-WATER | Vật cưỡi hoặc hỗ trợ di chuyển dưới nước |
| PACK / DRAUGHT | Thú thồ / thú kéo |
| POLLINATION | Thụ phấn |
| PEST-CONTROL | Kiểm soát sinh vật gây hại |
| CRAFT | Vật liệu chế tạo |
| HOME | Sinh hoạt, nhiên liệu, sợi, dầu, gỗ, hương liệu |
| ECO | Vai trò sinh thái/chỉ thị môi trường |
| TRADE | Sản phẩm có thể trao đổi thương mại |

Không phải mọi công dụng đều đã xác nhận. Công dụng có điều kiện được ghi bằng “có thể”, “ứng viên” hoặc “cần kiểm tra”.

---

## 4. Khu vực A — lưu vực, đồng bằng, rừng ôn đới và hành lang đất liền

A có thể gồm thượng nguồn/sơn địa, trung lưu, đồng bằng, rừng hỗn giao, vùng đất ngập và duyên hải. Không phải toàn A đều là đồng bằng màu mỡ.

### 4.1. Thực vật và nấm

| ID | Tên làm việc | Sinh cảnh/loại | Công dụng | Lưu ý |
|---|---|---|---|---|
| FLO-REG-0001 | Lúa nước | Ruộng đồng bằng | FOOD: gạo, cám, rơm; phụ phẩm chăn nuôi | Cần nước và quản lý ruộng; không hợp vùng ngập sâu quanh năm |
| FLO-REG-0002 | Kê | Gò cao/đất nhẹ | FOOD: hạt, bột, cháo; thức ăn gia súc | Chịu hạn tương đối; năng suất phụ thuộc đất và mưa |
| FLO-REG-0003 | Đậu hạt | Ruộng luân canh/vườn | FOOD, thức ăn chăn nuôi, cải thiện đất | Dễ bị ảnh hưởng bởi úng và sâu bệnh |
| FLO-REG-0004 | Tre | Ven sông/sườn ẩm | CRAFT/HOME: nhà, giàn, đồ dùng; măng làm thực phẩm | Cần quản lý rễ và khai thác |
| FLO-REG-0005 | Dâu tằm | Vườn/rìa làng | Lá nuôi tằm; quả ăn được; cành làm củi | Nuôi tằm phụ thuộc mùa lá và nguồn giống |
| FLO-REG-0006 | Sen | Ao hồ/đầm nông | FOOD: củ, hạt; ALCHEMY ứng viên | Cần nước phù hợp; không thu hái cạn kiệt |
| FLO-REG-0007 | Quế | Đồi ẩm | FOOD, ALCHEMY, HOME: vỏ thơm/tinh dầu | Thu vỏ theo chu kỳ; không mặc định liều cao an toàn |
| FLO-REG-0008 | Gừng | Vườn ẩm thoát nước | FOOD, ALCHEMY: gia vị/dược liệu phổ thông | Củ dễ thối khi úng |
| FLO-REG-0009 | Nấm gỗ ăn được | Rừng ẩm | FOOD; có thể nuôi trồng | Phải định danh loài; không gom mọi nấm gỗ thành nhóm an toàn |
| FLO-REG-0010 | Cỏ thức ăn gia súc | Đồng cỏ/bãi chăn | Thức ăn, cỏ khô, phủ đất | Dinh dưỡng thay đổi theo mùa và đất |

### 4.2. Động vật

| ID | Tên làm việc | Sinh cảnh/loại | Công dụng | Lưu ý |
|---|---|---|---|---|
| FAU-REG-0001 | Trâu nước | Ruộng nước/vùng ẩm | FOOD, DRAUGHT, phân bón, da | Cần nước tắm và thức ăn; sức kéo tùy giống |
| FAU-REG-0002 | Bò | Đồng cỏ/nông nghiệp | FOOD, sữa, da, phân bón, DRAUGHT | Không phải giống nào cũng cho sữa hoặc kéo cày tốt |
| FAU-REG-0003 | Ngựa đồng bằng | Đồng cỏ/đường đất | MOUNT-GROUND, vận tải nhẹ | Cần chăm móng, thức ăn, huấn luyện và trạm nghỉ |
| FAU-REG-0004 | Lợn nhà/lợn rừng | Làng/rừng rìa nông nghiệp | FOOD, phân bón; lợn rừng săn bắt có kiểm soát | Không đồng nhất vật nuôi với loài hoang dã |
| FAU-REG-0005 | Gà | Làng/trang trại | FOOD: thịt/trứng; kiểm soát một số côn trùng | Cần chuồng và kiểm soát dịch bệnh |
| FAU-REG-0006 | Vịt/ngỗng | Ao/ruộng/bãi cỏ | FOOD, trứng, lông; kiểm soát ốc/côn trùng phù hợp | Có thể gây hại cây non |
| FAU-REG-0007 | Cá chép | Ao hồ/sông chậm | FOOD, nuôi thủy sản | Cần kiểm soát mật độ, oxy và chất lượng nước |
| FAU-REG-0008 | Rái cá | Sông/hồ | ECO: chỉ thị thủy vực; có thể xung đột ao cá | Không mặc định thuần dưỡng |
| FAU-REG-0009 | Ong mật | Vườn/rừng | POLLINATION, mật, sáp, TRADE | Phụ thuộc nguồn hoa; có nguy cơ đốt và dịch bệnh đàn |
| FAU-REG-0010 | Hải ly | Sông/hồ có cây gỗ | ECO: tác động dòng chảy, tạo vùng nước | Đắp đập có thể gây ngập đất canh tác |

### 4.3. Biến thể fantasy ứng viên

| ID | Tên làm việc | Nền tảng | Công dụng dự kiến | Giới hạn |
|---|---|---|---|---|
| BST-SP-CAND-011 | Linh Mã Lưu Vân | Ngựa đồng bằng | MOUNT-GROUND; bền bỉ đường dài, cảm nhận biến đổi địa hình | Không bay; tải và tầm hoạt động hữu hạn; cần cỏ/khoáng |
| BST-SP-CAND-012 | Thanh Mộc Tằm | Tằm/dâu tằm | Tạo tơ bền dùng dệt vải/vật liệu nhẹ | Cần lá đúng loài; tơ thu theo chu kỳ, không tự thành vải |
| BST-SP-CAND-013 | Thủy Văn Ngưu | Trâu nước | DRAUGHT trong ruộng lầy; cảm nhận biến động nước nông | Không miễn nhiễm lũ, không kéo tải vô hạn |

---

## 5. Khu vực B — cao nguyên, sơn mạch, thung lũng và địa hình phân cắt

B có đai sinh thái thay đổi theo độ cao: chân núi có thể là rừng, sườn núi có rừng thưa/đồng cỏ, cao nguyên lạnh có cây bụi và cỏ thấp, thung lũng kín có vi khí hậu riêng.

### 5.1. Thực vật và nấm

| ID | Tên làm việc | Sinh cảnh/loại | Công dụng | Lưu ý |
|---|---|---|---|---|
| FLO-REG-0011 | Đại mạch | Cao nguyên mát/lạnh | FOOD: hạt, bột, thức ăn gia súc | Cần giống chịu rét và mùa sinh trưởng phù hợp |
| FLO-REG-0012 | Kiều mạch | Sườn núi/đất nghèo vừa | FOOD: bột, cháo; luân canh | Nhạy sương giá khi ra hoa |
| FLO-REG-0013 | Khoai củ vùng núi | Thung lũng mát | FOOD, dự trữ mùa lạnh | Cần chọn giống và xử lý độc tính nếu có |
| FLO-REG-0014 | Bách xù | Sườn khô lạnh | HOME, gia vị/hương liệu ứng viên | Không phải mọi bộ phận đều ăn được |
| FLO-REG-0015 | Tùng/lãnh sam | Rừng núi lạnh | CRAFT/HOME: gỗ, nhựa, nhiên liệu | Khai thác phải giữ rừng đầu nguồn |
| FLO-REG-0016 | Đỗ quyên núi | Đai núi | Cảnh quan, mật hoa cho côn trùng | Một số loài có độc; không mặc định mật an toàn |
| FLO-REG-0017 | Rêu giữ ẩm | Đá/rừng ẩm | ECO: chỉ thị ẩm; vật liệu đệm | Sinh trưởng chậm, tránh thu gom diện rộng |
| FLO-REG-0018 | Nấm cộng sinh rễ | Đất dưới rừng | ECO: chu trình dinh dưỡng; ALC nghiên cứu | Không mặc định là nấm ăn |

### 5.2. Động vật

| ID | Tên làm việc | Sinh cảnh/loại | Công dụng | Lưu ý |
|---|---|---|---|---|
| FAU-REG-0011 | Dê núi | Vách đá/sườn dốc | FOOD, sữa, lông/da; có thể nuôi | Thú hoang không mặc định chịu người |
| FAU-REG-0012 | Cừu núi/cừu nhà | Đồng cỏ cao | FOOD, len, da, phân bón | Cần bãi chăn và quản lý ký sinh |
| FAU-REG-0013 | Yak/bò lông dài | Cao nguyên lạnh | PACK/MOUNT-GROUND, sữa, thịt, lông, DRAUGHT | Kém thích nghi vùng nóng ẩm thấp |
| FAU-REG-0014 | Marmot | Đồng cỏ núi | ECO; con mồi của thú săn mồi | Có chu kỳ ngủ đông; không săn bắt đại trà |
| FAU-REG-0015 | Báo tuyết | Núi cao lạnh | ECO: điều tiết con mồi | Không phải vật nuôi/vật cưỡi |
| FAU-REG-0016 | Đại bàng núi | Vách đá | ECO, trinh sát khi huấn luyện đặc biệt | Không mặc định đủ sức chở người |
| FAU-REG-0017 | Kền kền | Núi/vùng mở | ECO: phân hủy xác, vệ sinh sinh thái | Phụ thuộc nguồn xác; nhạy độc tố |
| FAU-REG-0018 | Thỏ núi | Bụi núi/đồng cỏ | FOOD, con mồi cho thú săn mồi | Quần thể chịu áp lực săn bắt |
| FAU-REG-0019 | Gà lôi núi | Rừng núi | FOOD, trứng/lông tùy loài | Cần bảo vệ sinh cảnh và mùa sinh sản |

### 5.3. Biến thể fantasy ứng viên

| ID | Tên làm việc | Nền tảng | Công dụng dự kiến | Giới hạn |
|---|---|---|---|---|
| BST-SP-CAND-003 | Nham Vĩ Dương | Dê núi; liên kết Module 16 | PACK tải nhẹ, dẫn đường trên địa hình đá | Không miễn nhiễm sạt lở; không mặc định chở người |
| BST-SP-CAND-004 | Tuyết Văn Ưng | Đại bàng/chim săn mồi; liên kết Module 16 | Trinh sát, đưa tin, định vị trong sương/tuyết | Không mặc định chở người; sức nâng và thời tiết giới hạn |
| BST-SP-CAND-014 | Thiết Bối Yak | Yak vùng cao | PACK/MOUNT-GROUND sau huấn luyện | Tải và quãng đường hữu hạn; cần thức ăn thô và nghỉ |

---

## 6. Khu vực C — lưu vực nhiệt đới nóng ẩm, sông lớn, đồng bằng và cửa sông

C được chia thành thượng nguồn, trung lưu, hạ lưu và cửa sông. Cùng một loài có thể chỉ sống ở một hoặc hai miền; không ghi toàn lưu vực nếu điều kiện nước, độ cao và độ mặn khác nhau.

### 6.1. Thực vật và nấm

| ID | Tên làm việc | Sinh cảnh | Công dụng | Lưu ý |
|---|---|---|---|---|
| FLO-REG-0019 | Lúa nước nhiệt đới | Hạ lưu/đồng bằng | FOOD, rơm/cám làm phụ phẩm | Giống chịu ngập và chịu hạn khác nhau |
| FLO-REG-0020 | Chuối | Trung lưu/vườn ẩm | FOOD: quả, hoa; thân giả làm phụ phẩm | Dễ hư sau thu hoạch; cần quản lý bệnh |
| FLO-REG-0021 | Khoai môn | Đất ẩm/bờ mương | FOOD: củ/lá sau sơ chế | Có thể gây kích ứng nếu chế biến sai |
| FLO-REG-0022 | Măng tre | Rừng ẩm/vườn tre | FOOD, CRAFT qua thân trưởng thành | Một số măng cần luộc/xử lý |
| FLO-REG-0023 | Dừa | Duyên hải/cửa sông | FOOD: nước/cơm; HOME: dầu/xơ/vỏ | Nhạy rét; cần đất và nước phù hợp |
| FLO-REG-0024 | Trầu/dây leo gia vị | Vườn ẩm có giàn | Gia vị/nghi lễ địa phương; TRADE | Không mặc định có tác dụng y học |
| FLO-REG-0025 | Cây gia vị họ gừng | Rừng thứ sinh/vườn | FOOD, ALCHEMY ứng viên | Phân biệt loài ăn được, dược liệu và loài kích ứng |
| FLO-REG-0026 | Đước/mắm | Rừng ngập mặn cửa sông | ECO: giữ bờ, nơi sinh sản thủy sản | Không khai thác rừng ngập mặn tùy tiện |
| FLO-REG-0027 | Rong nước ngọt | Ao/hồ/kênh sạch | FOOD/thức ăn thủy sản ở loài phù hợp | Có thể tích lũy ô nhiễm |
| FLO-REG-0028 | Nấm mối/nấm đất theo mùa | Rừng/vườn có cộng sinh | FOOD, TRADE theo mùa | Định danh chính xác; tránh nhầm nấm độc |

### 6.2. Động vật

| ID | Tên làm việc | Sinh cảnh | Công dụng | Lưu ý |
|---|---|---|---|---|
| FAU-REG-0020 | Trâu nước | Ruộng/bãi ngập/ven sông | DRAUGHT, FOOD, phân bón | Cần nước và đồng cỏ; có thể làm hư bờ ruộng |
| FAU-REG-0021 | Lợn rừng | Rừng ẩm/rìa nông nghiệp | FOOD có kiểm soát; ECO | Có thể phá mùa màng |
| FAU-REG-0022 | Khỉ ăn quả | Rừng/rìa vườn | ECO: phát tán hạt | Không mặc định thuần dưỡng; có thể mang bệnh |
| FAU-REG-0023 | Cầy | Rừng/nông nghiệp xen kẽ | ECO: ăn quả/côn trùng; phân tán hạt | Có thể vào vườn, không mặc định là vật nuôi |
| FAU-REG-0024 | Cá sấu | Sông/đầm/cửa sông tùy loài | ECO: thú săn mồi đầu bảng | Nguy hiểm; không dùng làm vật cưỡi |
| FAU-REG-0025 | Cá trê/cá da trơn | Sông/ao/nước chậm | FOOD, nuôi thủy sản | Chất lượng thịt phụ thuộc nước và thức ăn |
| FAU-REG-0026 | Cá chình | Sông/cửa sông/biển tùy vòng đời | FOOD, TRADE | Vòng đời phức tạp; cần bảo vệ bãi sinh sản |
| FAU-REG-0027 | Tôm/cua nước ngọt | Sông/ruộng/ao/vùng ngập | FOOD, nuôi thủy sản | Nhạy ô nhiễm; quản lý mùa sinh sản |
| FAU-REG-0028 | Ong rừng và bướm | Rừng/vườn/bờ sông | POLLINATION; mật/sáp ở loài phù hợp | Phụ thuộc mùa hoa; không phá tổ |
| FAU-REG-0029 | Vịt trời | Đầm/hồ/ruộng ngập | FOOD có kiểm soát; ECO | Loài di cư cần bảo vệ theo mùa |

### 6.3. Biến thể fantasy ứng viên

| ID | Tên làm việc | Nền tảng | Công dụng dự kiến | Giới hạn |
|---|---|---|---|---|
| BST-SP-CAND-005 | Vụ Lân Miêu | Mèo rừng; liên kết Module 16 | Trinh sát rừng, cảm nhận vùng sương dày, kiểm soát gặm nhấm ở mức tự nhiên | Không tàng hình; không tự động thuần dưỡng |
| BST-SP-CAND-006 | Bích Giáp Ngư | Cá nước ngọt; liên kết Module 16 | Chỉ thị biến đổi chất lượng nước; nghiên cứu nuôi thủy sản | Không lọc sạch cả sông; nhạy ô nhiễm/thiếu oxy |
| BST-SP-CAND-007 | Trạch Văn Quy | Rùa đầm lầy; liên kết Module 16 | Chỉ thị vi khí hậu/độ ẩm | Chậm; tích trữ nhiệt/ẩm có giới hạn |
| BST-SP-CAND-015 | Hỏa Vĩ Trĩ | Chim trĩ vùng rừng ấm | Trứng/thịt nếu nuôi; lông trang sức/nghi lễ | Không phun lửa; tên không đồng nghĩa năng lực hỏa công |

### 6.4. Phân bố theo bốn miền C

| Miền | Thực vật nổi bật | Động vật nổi bật | Công dụng dễ xuất hiện |
|---|---|---|---|
| Thượng nguồn | Cây rừng ẩm, tre, cây dược liệu, nấm cộng sinh | Dê/khỉ/cầy/chim rừng, cá suối | Thu thập giống, dược liệu, dẫn đường, thú thồ nhẹ |
| Trung lưu | Chuối, tre, cây gia vị, vườn cây lâu năm | Gia cầm, ong, cá sông, thú ăn quả | Vườn cây, mật, món ăn, chợ giống, chế biến |
| Hạ lưu | Lúa, đậu, rau nước, cây bờ mương | Trâu, vịt, cá, tôm/cua | Lương thực, sức kéo, thủy sản, phân bón |
| Cửa sông | Đước/mắm, cây chịu mặn, rong | Cá nước lợ, cua, chim nước, cá sấu | Thủy sản, muối, đóng thuyền, bảo vệ bờ |

---

## 7. Khu vực D — ngoại hải, quần đảo, bờ biển và sinh cảnh đảo

D không phải một quần xã biển đồng nhất. Cần phân biệt đảo núi lửa, đảo san hô, đảo rừng ẩm, đảo khô, bãi triều, rạn san hô, thảm cỏ biển và vùng biển sâu.

### 7.1. Thực vật và tảo

| ID | Tên làm việc | Sinh cảnh | Công dụng | Lưu ý |
|---|---|---|---|---|
| FLO-REG-0029 | Dừa đảo | Đảo nhiệt đới/bờ cát | FOOD, dầu, xơ, vật liệu | Nhạy lạnh và thiếu nước ngọt kéo dài |
| FLO-REG-0030 | Cây chịu gió mặn ven biển | Bờ đảo/cồn cát | HOME, chắn gió, giữ cát | Cần xác định loài và mức chịu mặn |
| FLO-REG-0031 | Rong biển ăn được | Bờ đá/vùng triều | FOOD, phân bón, nguyên liệu chế biến | Có thể tích lũy độc tố nếu nước ô nhiễm |
| FLO-REG-0032 | Cỏ biển | Nước nông ven đảo | ECO: nơi ươm giống thủy sinh, giữ trầm tích | Không phải rong biển; cần bảo tồn nền đáy |
| FLO-REG-0033 | Đước đảo | Vịnh kín/lạch nước lợ | ECO: giữ bờ, nơi sinh sản thủy sản | Chỉ phù hợp đảo có bùn và nước lợ |
| FLO-REG-0034 | Cây ăn quả đảo | Rừng đảo ẩm | FOOD, TRADE; phát tán hạt qua chim/dơi | Loài đặc hữu cần bảo vệ; mùa quả hữu hạn |
| FLO-REG-0035 | Cây gia vị thơm | Đảo rừng ẩm | FOOD, HOME, ALCHEMY ứng viên | Cần xác định bộ phận và độc tính |
| FLO-REG-0036 | Tảo khoáng hóa | Bãi đá/vùng biển giàu khoáng | CRAFT/ALCHEMY nghiên cứu | Chưa xác định khả năng sử dụng; có thể tích lũy độc tố |

### 7.2. Động vật

| ID | Tên làm việc | Sinh cảnh | Công dụng | Lưu ý |
|---|---|---|---|---|
| FAU-REG-0030 | Cá ngừ | Biển khơi | FOOD, TRADE | Di cư xa; cần mùa vụ và hạn ngạch |
| FAU-REG-0031 | Cá rạn | Rạn san hô/đá ngầm | FOOD, ECO | Không khai thác cá non/phá rạn |
| FAU-REG-0032 | Cua biển | Bãi triều/rạn/cửa lạch | FOOD, TRADE | Quản lý mùa lột xác/sinh sản |
| FAU-REG-0033 | Hàu/sò | Bãi triều/nước sạch | FOOD, nuôi trồng | Có thể tích lũy độc tố; cần kiểm tra nước |
| FAU-REG-0034 | Mực/bạch tuộc | Ven bờ/biển sâu tùy loài | FOOD, TRADE | Vòng đời và nơi sinh sản khác nhau |
| FAU-REG-0035 | Rùa biển | Bờ cát/biển | ECO: duy trì hệ sinh thái | Bãi đẻ và trứng cần bảo vệ |
| FAU-REG-0036 | Hải âu/chim biển | Đảo/vách đá/biển khơi | ECO, chỉ thị ngư trường | Tổ và mùa sinh sản nhạy cảm |
| FAU-REG-0037 | Cá heo | Biển ven bờ/khơi | ECO, quan sát đàn cá | Không mặc định thuần dưỡng hay cưỡi |
| FAU-REG-0038 | Hải sâm | Đáy biển nông | FOOD, TRADE | Một số quần thể tái tạo chậm |

### 7.3. Biến thể fantasy ứng viên

| ID | Tên làm việc | Nền tảng | Công dụng dự kiến | Giới hạn |
|---|---|---|---|---|
| BST-SP-CAND-008 | Triều Vũ Hải Điêu | Chim biển; liên kết Module 16 | Trinh sát biển, nhận biết thay đổi gió/sóng | Không điều khiển bão; không bay xuyên mọi thời tiết |
| BST-SP-CAND-009 | Ngọc Bối Hải Quy | Rùa biển; liên kết Module 16 | Chỉ thị sinh thái biển; mai có thể phát quang tự nhiên | Sinh trưởng chậm; không săn bắt lấy mai |
| BST-SP-CAND-016 | Lưu Sa Hải Mã | Cá ngựa/loài cá biển nhỏ | Cảm nhận dòng chảy cục bộ, hỗ trợ khảo sát sinh thái | Không phải vật cưỡi; kích thước nhỏ, dễ tổn thương |
| BST-SP-CAND-017 | Lam Giáp Hải Ngưu | Thú biển ăn cỏ giả tưởng | Có thể hỗ trợ kéo bè/vận tải ven bờ theo quan hệ cộng sinh | Không mặc định thuần dưỡng; cần thảm cỏ biển lớn |

---

## 8. Khu vực E — vùng đất phía bắc, rừng lạnh, hồ và đồng cỏ mùa đông

E có mùa lạnh dài hơn, mùa sinh trưởng ngắn, rừng lá kim/hỗn giao, đồng cỏ lạnh, hồ và vùng đất ngập theo mùa. Kết nối E–A vẫn là giả thuyết PROVISIONAL.

### 8.1. Thực vật và nấm

| ID | Tên làm việc | Sinh cảnh | Công dụng | Lưu ý |
|---|---|---|---|---|
| FLO-REG-0037 | Lúa mạch đen | Đồng ruộng lạnh | FOOD: bột, bánh, thức ăn gia súc | Cần giống thích nghi mùa vụ ngắn |
| FLO-REG-0038 | Yến mạch | Đồng cỏ/đất mát | FOOD, thức ăn cho ngựa/gia súc | Năng suất phụ thuộc mùa sinh trưởng |
| FLO-REG-0039 | Việt quất/berry rừng | Rừng thưa/đầm than bùn | FOOD, bảo quản khô, TRADE | Mùa quả ngắn; không thu hái cạn kiệt |
| FLO-REG-0040 | Thông | Rừng lạnh | CRAFT/HOME: gỗ, nhựa, củi | Khai thác phải tính tốc độ tái sinh |
| FLO-REG-0041 | Bạch dương | Rừng hỗn giao | CRAFT/HOME: gỗ, vỏ, nhựa cây | Nhựa cây theo mùa; khai thác không làm chết cây |
| FLO-REG-0042 | Liễu | Bờ hồ/sông | CRAFT: cành đan; ECO: giữ bờ | Cần đất ẩm phù hợp |
| FLO-REG-0043 | Rêu địa y | Đá/rừng lạnh | ECO: chỉ thị không khí/ẩm; vật liệu đệm | Sinh trưởng chậm, tránh khai thác diện rộng |
| FLO-REG-0044 | Nấm gỗ vùng lạnh | Gỗ mục/rừng | FOOD/ALCHEMY sau định danh | Có loài độc; không gom theo hình dáng |

### 8.2. Động vật

| ID | Tên làm việc | Sinh cảnh | Công dụng | Lưu ý |
|---|---|---|---|---|
| FAU-REG-0039 | Tuần lộc | Đồng cỏ/rừng lạnh | MOUNT-GROUND, PACK, kéo xe nhẹ; thịt/da tùy giống | Cần địa bàn chăn thả và thức ăn mùa đông |
| FAU-REG-0040 | Nai sừng tấm | Rừng lạnh/đầm lầy | ECO; thịt/da nếu khai thác có kiểm soát | Không phải vật cưỡi phổ thông |
| FAU-REG-0041 | Cáo vùng lạnh | Rừng/đồng cỏ lạnh | ECO; lông chỉ khi khai thác hợp pháp | Không mặc định nuôi làm thú cưng |
| FAU-REG-0042 | Thỏ tuyết | Rừng thưa/đồng cỏ lạnh | FOOD, con mồi của thú săn mồi | Thay lông theo mùa; quần thể dao động |
| FAU-REG-0043 | Sói xám | Rừng/đồng cỏ lạnh | ECO: điều tiết quần thể con mồi | Không phải chó nhà; không mặc định thuần hóa |
| FAU-REG-0044 | Ngỗng trời | Hồ/đầm và vùng di cư | FOOD ở loài được phép; lông; ECO | Mùa di cư/sinh sản cần quản lý |
| FAU-REG-0045 | Cá hồi | Sông lạnh/hồ/biển tùy vòng đời | FOOD, TRADE | Cần tuyến sinh sản và chất lượng nước phù hợp |
| FAU-REG-0046 | Hải cẩu | Bờ biển lạnh | ECO, quan sát sinh thái | Không mặc định là vật cưỡi hoặc nguồn khai thác đại trà |

### 8.3. Biến thể fantasy ứng viên

| ID | Tên làm việc | Nền tảng | Công dụng dự kiến | Giới hạn |
|---|---|---|---|---|
| BST-SP-CAND-010 | Sương Nhung Hồ | Cáo vùng lạnh; liên kết Module 16 | Trinh sát vùng lạnh, cảm nhận thay đổi nhiệt/áp suất | Không tạo sương; năng lực phụ thuộc nền cảnh |
| BST-SP-CAND-018 | Băng Nguyên Lộc | Tuần lộc/nai vùng lạnh | MOUNT-GROUND, PACK; đi tuyết và kéo xe trượt | Cần thức ăn mùa đông; không chịu nóng kéo dài |
| BST-SP-CAND-019 | Phong Tuyết Khuyển | Chó kéo xe vùng lạnh | DRAUGHT, dẫn đường theo nhóm, cứu hộ trong bão tuyết | Cần huấn luyện theo đàn; tải và thời gian hoạt động hữu hạn |

---

## 9. Bảng nhu cầu vật cưỡi và mức độ đáp ứng

| Nhu cầu | Loài ứng viên | Vùng phù hợp | Trạng thái | Khoảng trống |
|---|---|---|---|---|
| Vật cưỡi mặt đất phổ thông | Ngựa đồng bằng, Linh Mã Lưu Vân | A | Có ứng viên | Cần xác lập tải, tầm hoạt động, chi phí |
| Vật cưỡi/thú thồ vùng núi | Yak, Nham Vĩ Dương, Thiết Bối Yak | B | Có ứng viên | Chưa có giống chuyên chở qua vực/hành lang hẹp |
| Vật cưỡi bay chở người | Chưa chốt | B/D hoặc vùng núi/đảo | OPEN | Cần thiết kế riêng về sức nâng, tải và độ an toàn |
| Phi cầm đưa tin | Tuyết Văn Ưng, chim biển/loài đưa tin | B/D | Có hướng ứng viên | Cần kiểm tra định hướng và huấn luyện |
| Vật cưỡi thủy sinh chở người | Chưa chốt | C/D | OPEN | Thuyền vẫn có thể là phương tiện chính |
| Thú kéo xe trượt | Tuần lộc, Phong Tuyết Khuyển | E | Có ứng viên | Cần xác định văn hóa chăn nuôi và mùa hoạt động |
| Thú kéo nông cụ | Trâu, bò | A/C | Có ứng viên | Phân biệt giống địa phương và điều kiện canh tác |

**Nguyên tắc:** thế giới không cần có vật cưỡi bay ở mọi nơi. Phi chu, pháp khí, thuyền và đường bộ có thể cạnh tranh/bổ trợ theo giá thành, tải trọng, an toàn và địa hình. Không được cho mọi chim lớn đều chở người.

## 10. Danh mục nhu cầu nguyên liệu và thành phẩm

| Nhóm thành phẩm | Nguồn loài/cây có thể dùng | Việc cần làm tiếp |
|---|---|---|
| Lương thực/thực phẩm | Lúa, kê, đại mạch, kiều mạch, khoai, đậu, gia súc, gia cầm, cá | Tạo giống, mùa vụ, bảo quản và món ăn địa phương |
| Gia vị/dược liệu phổ thông | Gừng, quế, cây họ gừng, cây gia vị thơm, nấm đã định danh | Phân biệt công dụng ẩm thực với dược tính |
| Nguyên liệu linh thiện | Linh quả, linh cốc, linh rau, thịt/cá linh thú đủ điều kiện | Chưa gắn hiệu quả tu luyện khi cơ chế chưa chốt |
| Nguyên liệu luyện đan | Rễ, hoa, hạt, nấm, mật, dịch tiết, xương/tủy/vảy | Tạo hồ sơ PILL/PROD riêng; không suy diễn từ tên loài |
| Vật liệu | Tre, gỗ, tơ tằm, len, da, sừng rụng, vỏ sò, nhựa cây | Xác định độ bền, xử lý và quy định khai thác |
| Nông nghiệp | Trâu, bò, ong, cỏ thức ăn, cây họ đậu, sinh vật đất | Thiết kế chu kỳ nuôi trồng và cân bằng sinh thái |

**Chưa tạo công thức đan dược hay món ăn cụ thể** trong module này. Mục đích là lập danh mục nguồn nguyên liệu và tránh tạo công thức khi chưa xác định được nguồn cung, tính an toàn và cơ chế.

## 11. Quy tắc mở rộng danh mục

1. Không coi mỗi bảng là toàn bộ sinh vật của khu vực; đây là loài nền đại diện và loài có công dụng dễ dùng.
2. Mỗi khu vực tiếp tục bổ sung động vật không xương sống, côn trùng, lưỡng cư, bò sát, cá, chim, thực vật bậc thấp, nấm và vi sinh vật.
3. Với mỗi loài phổ biến, có thể tạo nhiều giống địa phương; chỉ cấp ID loài mới nếu khác biệt đủ lớn về sinh học, sinh thái hoặc công dụng.
4. Một loài nền có thể có một hoặc nhiều biến thể linh thú/yêu thú; không phải mọi cá thể đều giác tỉnh.
5. Không đặt tên biến thể chỉ bằng cách gắn “Linh/Huyền/Ma” vào tên con vật; cần đặc điểm nhận diện và cơ chế năng lực.
6. Biến thể có thể xuất hiện nhiều vùng nếu có đường di cư/tổ tiên chung; không ép mỗi vùng chỉ có loài đặc hữu.
7. Loài có giá trị dược liệu/ẩm thực phải có bộ phận sử dụng, sơ chế, độc tính và mùa thu hoạch.
8. Loài vật cưỡi phải có cấu trúc cơ thể, sức nâng, tải trọng, thức ăn, thời gian nghỉ và tính khí phù hợp.
9. Loài nguy cấp, trí tuệ cao hoặc có ý thức rõ ràng không được mặc định là tài nguyên khai thác.
10. Mọi thay đổi tên/ID/phân bố phải đồng bộ Module 16; công dụng phải đồng bộ Module 17.

## 12. Các câu hỏi OPEN

1. Loài thông thường nào tồn tại nguyên dạng, loài nào chỉ là nhóm tương đồng sinh học?
2. Cần thiết kế bao nhiêu dòng vật cưỡi bay chuyên chở người, và chúng phổ biến đến tầng lớp nào?
3. Có vật cưỡi thủy sinh cỡ lớn hay thuyền vẫn là phương tiện chính?
4. Linh Mã Lưu Vân và các biến thể mới là loài độc lập hay dòng/giống linh thú của loài nền?
5. Linh thực/ma thực được phân loại theo nguồn năng lượng, công dụng hay cả hai?
6. Có hệ thống bảo tồn/giấy phép săn bắt xuyên các khu vực không?
7. Cần xác lập mùa vụ toàn cầu trước khi gán mùa thu hoạch cụ thể như thế nào?
8. Giống cây/cây trồng trao đổi xuyên lục địa tới mức nào, và loài nào bị giới hạn bởi khí hậu?

## 13. Kết luận trạng thái

- Đã tạo danh mục khởi tạo cho A–E, có phân biệt cây trồng/thực vật, động vật thường, vật nuôi, loài hoang dã và biến thể fantasy.
- Danh mục có **44 mã thực vật, 46 mã động vật và 17 mã biến thể fantasy ứng viên**; các biến thể đã có trong Module 16 dùng lại BST-SP-CAND-ID; biến thể mới nối tiếp từ BST-SP-CAND-011.
- Đã gắn công dụng chính và giới hạn cho từng mục; bổ sung phân bố theo bốn miền của lưu vực C.
- Đã kiểm tra sơ bộ nhu cầu vật cưỡi mặt đất, vùng núi, bay, thủy sinh, thú thồ và thú kéo; ghi rõ khoảng trống vật cưỡi bay chở người và thủy sinh chở người.
- Chưa tạo công thức đan dược/món ăn cụ thể; chỉ xác định nhóm nguồn nguyên liệu.
- Mọi loài, tên, công dụng, phân bố và biến thể mới trong module đều PROVISIONAL; không chuyển thành CANON khi chưa được tác giả duyệt.

**Trạng thái cuối:** PROVISIONAL — danh mục khởi tạo để tác giả phản biện, bổ sung và duyệt.
