# LƯU VỰC ĐẠI DIỆN C — HỒ SƠ THẾ GIỚI PHỤC VỤ TRUYỆN v0.2

**Mã dự án:** NTTDD  
**Trạng thái:** PROVISIONAL — mô hình lưu vực dùng để phát triển bối cảnh và cốt truyện; chưa phải CANON.  
**Phạm vi:** Địa hình, sông ngòi, khí hậu, sinh thái, nông nghiệp, cộng đồng và chất liệu truyện.  
**Nguyên tắc biên soạn:** Ưu tiên những gì ảnh hưởng đến đời sống và tình tiết. Địa chất chỉ giải thích nền địa hình ở mức cần thiết; không mô phỏng kiến tạo mảng chi tiết.

## 1. Vai trò của lưu vực trong thế giới truyện

Lưu vực C là một vùng mẫu ở phần phía nam thế giới, nơi một con sông lớn bắt nguồn từ miền núi C-1, chảy qua rừng và vùng đồi, mở rộng thành đồng bằng ngập theo mùa rồi đổ ra hải vực phía nam.

Đây là một vùng có nhiều kiểu sinh cảnh nằm trong cùng một hệ thống liên kết: núi rừng cung cấp nước và lâm sản; trung lưu là nơi trồng cây lâu năm, chế biến và trung chuyển; hạ lưu sản xuất lương thực; cửa sông gắn với thủy sản và giao thương biển.

**Lý do chọn lưu vực này:** nó tạo đủ không gian cho nông nghiệp, sinh hoạt, chăn nuôi, thu thập giống, khám phá sinh thái, giao thương và những xung đột quy mô vừa. Không cần biến nó thành trung tâm chính trị hay nơi quyết định vận mệnh thế giới.

Tên riêng, tọa độ, kích thước, quốc gia, chủng tộc cư trú và vị trí nông trang đều chưa chốt.

## 2. Bức tranh địa lý tổng thể

### 2.1. Bốn vùng chính

| Vùng | Cảnh quan dễ hình dung | Vai trò đời sống |
|---|---|---|
| Thượng nguồn | Núi, rừng ẩm, thung lũng hẹp, suối và thác | Nguồn nước, gỗ, dược liệu, cây chịu lạnh, chăn nuôi nhỏ |
| Trung lưu | Đồi thấp, thung lũng rộng, bãi sông, rừng xen vườn | Vườn cây, cây gia vị, nghề thủ công, bến sông và chợ trung chuyển |
| Hạ lưu | Đồng bằng, sông uốn khúc, ruộng, ao hồ, vùng ngập theo mùa | Lương thực, rau, chăn nuôi, thủy sản nước ngọt và kho lương |
| Cửa sông | Lạch nước, bãi bồi, bãi triều, vùng nước lợ và cụm dân cư ven biển | Đánh bắt, nuôi thủy sản, muối, đóng thuyền và thương mại |

### 2.2. Dòng chảy chính

Sông bắt nguồn từ nhiều suối núi và phụ lưu, hợp thành dòng chính ở vùng thượng nguồn thấp hơn. Khi xuống trung lưu, lòng sông rộng dần, dòng chảy chậm lại và bắt đầu tạo bãi bồi. Ở hạ lưu, sông uốn khúc qua đồng bằng, có thể đổi dòng sau những trận lũ lớn. Gần biển, dòng nước chịu ảnh hưởng của thủy triều và độ mặn.

Sơ đồ định hướng:

```
NÚI C-1 — rừng đầu nguồn, suối, thác
                 |
THƯỢNG NGUỒN — thung lũng, bản nhỏ, ruộng bậc
                 |
TRUNG LƯU — đồi, vườn cây, bến sông, chợ
                 |
HẠ LƯU — đồng bằng, ruộng, ao hồ, vùng ngập
                 |
CỬA SÔNG — nước lợ, bãi bồi, làng cá, cảng
                 |
HẢI VỰC PHÍA NAM
```

Không cần xác định ngay số nhánh sông, chiều dài hay lưu lượng. Điều cần giữ nhất quán là sông chảy từ vùng cao xuống vùng thấp, có phụ lưu hợp lý và có một cửa thoát ra biển. Hồ, đầm và vùng ngập phải có nguồn cấp nước; không đặt chúng tùy tiện.

## 3. Khí hậu và nhịp mùa

Khí hậu vùng thấp tương đối nóng ẩm, có mùa mưa và mùa khô rõ. Càng lên cao, nhiệt độ càng giảm; vùng núi có sương mù, mưa địa hình và mùa sinh trưởng ngắn hơn. Gió ẩm từ hải vực phía nam là nguồn mưa chính trong mùa nóng.

Không cần dựng mô hình khí quyển phức tạp ở cấp lưu vực. Chỉ cần giữ bốn quy luật:

- Mùa mưa làm sông dâng, đất ẩm, cây cối phát triển nhanh và đường đất khó đi.
- Lũ ở núi đến nhanh; lũ sông lớn đến chậm hơn; vùng trũng hạ lưu có thể ngập lâu sau khi mưa đã ngớt.
- Mùa khô khiến phụ lưu nhỏ giảm nước, một số vùng phải tích trữ hoặc phân phối nước.
- Bão và mưa trái mùa là biến cố không thường xuyên, đủ gây thiệt hại nhưng không phải năm nào cũng có đại nạn.

### Nhịp mùa phục vụ sinh hoạt

| Giai đoạn | Công việc và đời sống |
|---|---|
| Trước mùa mưa | Sửa mái, gia cố kho, nạo vét mương, chuẩn bị giống và vật tư |
| Đầu mùa mưa | Gieo trồng, xuống giống cây cần ẩm, cá và côn trùng hoạt động mạnh |
| Giữa mùa mưa | Chăm ruộng, chống úng, hạn chế đi đường núi; vùng thấp đề phòng lũ |
| Cuối mùa mưa/rút nước | Thu hoạch phù hợp, sửa ruộng, trồng cây ngắn ngày trên đất vừa bồi |
| Mùa khô | Phơi sấy, bảo quản, sửa công cụ, tưới tiết kiệm, vận tải đường bộ thuận lợi hơn |
| Chuyển mùa | Hội chợ, đổi giống, mua bán nông sản, chuẩn bị vụ mới |

Lịch này là nhịp tương đối, không phải lịch tháng cố định. Vùng núi và đồng bằng có thể lệch mùa vụ.

## 4. Đất đai và khả năng canh tác

Không phải đất nào gần sông cũng màu mỡ. Khả năng sử dụng đất phụ thuộc độ dốc, thời gian ngập, thoát nước và độ mặn.

| Khu vực | Đất thường gặp | Có thể làm gì |
|---|---|---|
| Sườn núi | Đất mỏng, nhiều đá, dễ xói mòn | Giữ rừng, trồng dược liệu/cây chịu lạnh, chăn thả hạn chế |
| Thung lũng | Đất pha phù sa và đất sườn tích | Ruộng nhỏ, rau, cây củ, vườn hộ |
| Đồi trung lưu | Đất phong hóa, tương đối sâu ở nơi có thảm phủ | Vườn cây ăn quả, gia vị, cây dầu, nông lâm kết hợp |
| Gò cao đồng bằng | Đất phù sa tương đối thoát nước | Nhà ở, kho, vườn, cây lương thực và rau |
| Vùng trũng | Đất sét/bùn, ngập lâu, có nơi chua hoặc yếm khí | Cây chịu ngập, thủy sinh, ao cá; cần quản lý nước |
| Cửa sông | Bùn, đất mặn hoặc nước lợ | Thủy sản, cây chịu mặn, rừng ngập mặn ở nơi phù hợp |

**Quy tắc quan trọng:** làng và kho lương thường đặt trên gò cao, bờ đất ổn định hoặc nền được gia cố; ruộng có thể nằm ở vùng thấp hơn. Người dân phải chấp nhận đánh đổi giữa đất tốt và nguy cơ ngập.

## 5. Thảm thực vật và sinh cảnh

- **Núi và đầu nguồn:** rừng ẩm nhiều tầng, cây gỗ lớn, dây leo, rêu, dương xỉ; lên cao chuyển thành rừng thấp, cây bụi và đồng cỏ núi.
- **Đồi trung lưu:** rừng gió mùa hoặc rừng thường xanh tùy độ ẩm; xen các khoảng vườn cây, nương và rừng thứ sinh.
- **Ven sông:** cây chịu ẩm, rừng ven bờ, bãi cỏ và bụi cây giữ đất; đây là hành lang đi lại và kiếm ăn của nhiều loài.
- **Đồng bằng ngập:** lau sậy, cỏ nước, cây chịu ngập, hồ nông và rừng ngập theo mùa.
- **Cửa sông:** bãi bùn, bãi triều, cây chịu mặn và rừng ngập mặn ở vùng đủ ấm, ít sóng mạnh.

Các sinh cảnh phải nối tiếp nhau tự nhiên. Không đặt rừng ngập mặn ở vùng núi lạnh, cũng không biến toàn bộ đồng bằng thành ruộng canh tác.

## 6. Nông nghiệp và nguồn thực phẩm

Lưu vực có nhiều hệ canh tác, không phụ thuộc một cây lương thực duy nhất.

| Khu vực | Cây trồng và thực phẩm | Hình thức canh tác |
|---|---|---|
| Núi cao | Cây củ, rau chịu lạnh, dược liệu, quả ôn mát | Vườn nhỏ, ruộng bậc, nông lâm |
| Thung lũng | Ngũ cốc ngắn ngày, đậu, rau, cây củ | Ruộng nhỏ, luân canh, vườn hộ |
| Đồi | Cây ăn quả, gia vị, cây dầu, cây lấy sợi, dược liệu | Vườn nhiều tầng, xen canh |
| Đồng bằng | Lương thực chủ lực, đậu, rau, cây thức ăn gia súc | Ruộng nước và ruộng khô tùy địa hình |
| Vùng ngập | Cây chịu ngập, rau bãi bồi, thủy sinh ăn được, cá | Canh tác theo mực nước, ao và kênh |
| Cửa sông | Cây chịu mặn, cá, tôm/giáp xác, nhuyễn thể | Đánh bắt theo mùa, đầm nuôi và vườn bờ cao |

### Nguyên tắc kinh tế nông nghiệp

- Nông hộ nhỏ thường trồng nhiều loại cây để tự cung cấp thực phẩm và giảm rủi ro.
- Trang trại hoặc điền trang lớn tập trung vào một số sản phẩm có thể vận chuyển và bảo quản.
- Lương thực tươi, cá và rau khó đi xa nếu thiếu muối, sấy, hun khói, lên men hoặc kho mát.
- Cây lâu năm cần vài mùa mới cho thu hoạch ổn định; không thể khai thác lợi nhuận ngay sau khi trồng.
- Thiên tai không chỉ làm mất mùa: còn làm hỏng giống, công cụ, kho chứa, đường vận chuyển và sức kéo.

## 7. Linh thực và linh thú

Lớp fantasy nên làm sinh thái phong phú hơn, không thay thế quy luật tự nhiên.

### 7.1. Linh thực

Dùng bốn nhóm chức năng trước, chưa cần đặt tên loài:

1. **Linh thực giữ đất:** rễ bám sâu, giúp ổn định bờ dốc hoặc bờ sông; phát triển chậm, khó di dời.
2. **Linh dược cộng sinh:** sống dưới tán rừng ẩm, phụ thuộc nấm, đất và cây chủ; thu hái quá mức sẽ làm quần thể suy giảm.
3. **Linh thực thủy sinh:** mọc ở hồ nông, đầm lầy hoặc kênh; có thể làm sạch nước ở mức nhất định nhưng một số loài dễ lan quá mức.
4. **Linh thực chịu mặn:** sống ở cửa sông, bãi bồi; có giá trị làm thuốc, thức ăn hoặc vật liệu.

Không phải loài nào cũng quý hiếm hoặc có giá trị thương mại. Một loài có thể quan trọng vì giữ đất, cung cấp thức ăn hay duy trì chuỗi sinh thái.

### 7.2. Linh thú

- Loài ăn quả và phát tán hạt ở rừng.
- Loài ăn cỏ di chuyển theo mùa ở vùng đồi và đồng bằng.
- Loài đào hang, làm đất tơi xốp nhưng có thể phá bờ ruộng.
- Loài săn mồi giữ cân bằng quần thể động vật nhỏ.
- Loài thủy sinh di cư giữa sông và cửa sông.
- Loài cộng sinh giúp thụ phấn hoặc bảo vệ một số linh thực.

Linh thú không mặc định thông minh, thân thiện hay có thể thuần hóa. Chúng cần thức ăn, lãnh địa, nơi sinh sản và thời gian hồi phục. Việc nuôi dưỡng phải có chi phí, rủi ro và giới hạn.

## 8. Cộng đồng và đời sống

Không cần tạo nhiều quốc gia hoặc thiết chế phức tạp ngay. Trước mắt chỉ cần bốn kiểu cộng đồng có quan hệ trao đổi:

### Thượng nguồn
Cụm làng nhỏ ở thung lũng và sườn núi. Sống bằng ruộng bậc, chăn nuôi, lâm sản, dược liệu và nghề dẫn đường. Họ hiểu rừng, nguồn nước, thời tiết và dấu hiệu lũ núi.

### Trung lưu
Làng ven sông, thị trấn ở hợp lưu và bến đò. Có vườn cây, xưởng chế biến, nghề mộc, dệt, sửa thuyền và chợ trao đổi hàng miền núi với đồng bằng.

### Hạ lưu
Làng nông nghiệp và thị trấn trên gò cao, gần kênh hoặc bến sông. Có kho lương, chợ nông sản, nghề làm công cụ, xay xát, chế biến và hệ thống tương trợ khi lũ.

### Cửa sông
Cộng đồng đánh cá, nuôi thủy sản, làm muối, đóng thuyền và buôn bán. Họ nắm tri thức thủy triều, gió mùa, luồng cá và cửa lạch.

### Quan hệ giữa các vùng

Thượng nguồn cung cấp nước, lâm sản và dược liệu; trung lưu chế biến và trung chuyển; hạ lưu cung cấp lương thực; cửa sông kết nối thương mại biển. Các vùng phụ thuộc nhau nhưng không phải lúc nào cũng hòa thuận.

Mâu thuẫn có thể đến từ quyền dùng nước, phí bến, quyền đánh bắt, khai thác rừng, giá lương thực, nợ giống hoặc trách nhiệm khi công trình ở thượng nguồn gây ngập cho hạ lưu.

## 9. Những vấn đề thực tế có thể trở thành tình tiết

| Vấn đề | Biểu hiện đời sống | Cơ hội cho truyện |
|---|---|---|
| Lũ và đổi dòng | Ruộng bị vùi, bến cũ mất tác dụng, làng phải sửa nhà | Cứu giống, dựng kho, giúp phục hồi vườn |
| Hạn và thiếu nước | Kênh chia nước, giếng cạn, cây trồng héo | Thử giống chịu hạn, thương lượng nguồn nước |
| Sâu bệnh | Một loại cây bị hại hàng loạt | Tìm thiên địch, đổi cách canh tác |
| Linh thú phá ruộng | Mùa di cư trùng mùa cây chín | Tìm cách bảo vệ mùa màng không cần tiêu diệt chúng |
| Ô nhiễm nguồn nước | Cá chết, cây dược liệu biến chất | Truy nguồn ô nhiễm, tìm giải pháp và bên chịu trách nhiệm |
| Đường núi bị chia cắt | Hàng hóa và người đi đường không đến được | Hành trình, cứu trợ, trao đổi vật tư |
| Tranh chấp giống | Giống tốt bị độc quyền hoặc mất sau thiên tai | Giao dịch, bảo tồn giống, xung đột lợi ích |

Không phải vấn đề nào cũng cần nữ chính giải quyết. Nàng có thể chỉ quan sát, mua bán, học hỏi, giúp một người quen hoặc rút lui khi việc đó vượt quá lợi ích và khả năng của mình.

## 10. Chất liệu trực tiếp cho tuyến nông trang

Lưu vực cung cấp một mạng lưới điểm đến hợp lý cho các chuyến đi ngắn và dài:

- Núi rừng: tìm cây dược liệu, giống chịu lạnh, phân hữu cơ và hiểu biết về linh thực.
- Trung lưu: đổi công cụ, thuê nhân công theo mùa, học kỹ thuật làm vườn và chế biến.
- Hạ lưu: mua giống lương thực, học quản lý nước, tìm vật liệu xây kho và trao đổi nông sản.
- Cửa sông: mua muối, cá khô, vật liệu biển và tiếp xúc thương nhân đường biển.

Nông trang có thể ở một tiểu vùng phù hợp, nhưng **chưa chọn vị trí**. Khi chọn cần xét: nguồn nước quanh năm, đất có thể cải tạo, nguy cơ lũ, khoảng cách đến chợ, quyền sử dụng đất, an ninh, hàng xóm và khả năng tiếp tế.

## 11. Những quy tắc nhất quán cần giữ khi viết

1. Sông chảy từ cao xuống thấp; phụ lưu phải có hướng nhập hợp lý.
2. Vùng ngập phải có nguyên nhân và chu kỳ; không phải năm nào cũng ngập giống nhau.
3. Đất tốt, đất ngập và đất dễ canh tác không đồng nghĩa.
4. Nhà ở, kho lương và đường giao thông phải thích ứng với lũ.
5. Cây trồng cần mùa sinh trưởng, nước, đất và thời gian; không thể thu hoạch ngay.
6. Linh thực/linh thú phải nằm trong chuỗi thức ăn và có giới hạn sinh thái.
7. Cộng đồng phải có sinh kế, trao đổi và tri thức địa phương; không chỉ tồn tại để giao nhiệm vụ cho nữ chính.
8. Ma pháp có thể hỗ trợ nhưng không xóa bỏ toàn bộ chi phí, lao động và hệ quả môi trường.
9. Không biến mỗi sự cố môi trường thành đại kiếp; phần lớn vấn đề nên có quy mô địa phương.
10. Địa chất chỉ cần được giải thích ở mức: vùng núi tạo nguồn nước, sông bồi đắp đồng bằng, địa hình và biển định hình khí hậu/sinh kế.

## 12. Những điểm còn mở

Các điểm sau chưa cần giải quyết ngay để bắt đầu viết bối cảnh:

- Tên lưu vực, sông, núi, thị trấn và cộng đồng.
- Hình dạng chính xác của cửa sông: châu thổ nhiều nhánh hay cửa vịnh.
- Số lượng phụ lưu lớn và vị trí các hồ.
- Lịch mùa theo tháng, lượng mưa, nhiệt độ và quy mô lưu vực.
- Tên loài cây, giống cây, linh thực và linh thú.
- Chủng tộc và mô hình chính trị cụ thể của các cộng đồng.
- Vị trí nông trang của nữ chính.
- Mức độ ảnh hưởng của linh khí/ma khí lên đất, nước và sinh vật.

Chỉ nên mở từng câu hỏi khi nó cần cho một tuyến truyện, nhân vật hoặc quyết định bản đồ.

## 13. Kết luận và trạng thái

**Lưu vực C ở v0.2 đã đủ dùng làm nền bối cảnh cấp truyện:** có cấu trúc địa hình, dòng sông, nhịp mùa, đất, sinh cảnh, hệ canh tác, linh thực/linh thú, cộng đồng và nguồn xung đột đời sống.

Đã chủ động lược bỏ mô tả kiến tạo mảng, phân loại đá và cơ chế địa chất chi tiết. Những thông tin đó không cần thiết cho giai đoạn hiện tại; nếu sau này một địa điểm hoặc tình tiết cần đến, chỉ bổ sung đúng phần liên quan.

Toàn bộ nội dung trong tài liệu vẫn là **PROVISIONAL**. Việc chọn C làm lưu vực đại diện là quyết định làm việc, không phải xác nhận CANON. Không xác lập địa danh, tọa độ, quốc gia, chủng tộc hoặc vị trí nông trang.


## Tài liệu mở rộng: cộng đồng, tín ngưỡng và địa điểm

Hồ sơ địa lý–sinh thái này được mở rộng bởi [Lưu vực C — Cộng đồng, Tín ngưỡng và Địa điểm Cốt truyện v0.1](12_C_BASIN_CULTURES_FAITHS_AND_STORY_LOCATIONS_DRAFT_0.1.md). Tài liệu mới phát triển các cộng đồng văn hóa, tín ngưỡng dân gian, hình tượng thần linh, thiết chế tôn giáo, đô thị, bến sông, di tích, vùng sinh thái và các địa điểm phục vụ hai tuyến cốt truyện. Toàn bộ phần mở rộng vẫn PROVISIONAL.
