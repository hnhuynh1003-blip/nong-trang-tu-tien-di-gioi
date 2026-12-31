# GLOBAL ATMOSPHERIC CIRCULATION & OCEAN CURRENTS v0.1
**Mã dự án:** NTTDD  
**Trạng thái:** PROVISIONAL — mô hình làm việc, chưa phải CANON.  
**Phụ thuộc:** Global World Map v0.1; Global Climate & Ecology Framework v0.1.

## 1. Mục đích và giả định làm việc

Tài liệu xác lập mô hình gió và hải lưu đủ nhất quán để chọn một lưu vực đại diện. Đây chưa phải bản đồ khí tượng có tọa độ. A–E là nhãn làm việc; vị trí và kích thước thực tế vẫn chưa chốt.

**Giả định tối thiểu để mô hình vận hành:**
- Hành tinh có hai bán cầu, trục quay và độ nghiêng đủ tạo mùa; chu kỳ mùa có thể gần kiểu Trái Đất nhưng chưa chốt thông số.
- Hoàn lưu khí quyển quy mô lớn có các dải gió đông nhiệt đới, gió tây ôn đới và gió đông vùng cực ở mức xu thế.
- Đại dương trung tâm và các hải vực ngoại vi trao đổi nước qua những cửa biển/eo biển; chưa giả định chúng tạo thành một vòng tuần hoàn đơn giản duy nhất.
- Gió mùa xuất hiện theo khu vực do chênh lệch nhiệt đất–biển, vị trí dải hội tụ và địa hình; không áp một lịch gió mùa chung cho mọi lục địa.

Nếu sau này tác giả chọn trục quay/độ nghiêng khác đáng kể, phải rà soát lại hướng gió và lịch mùa.

## 2. Các đai gió hành tinh

| Đới | Xu thế gió nền | Tác động thường gặp | Giới hạn áp dụng |
|---|---|---|---|
| Nhiệt đới | Gió đông tín phong hướng về vùng hội tụ nhiệt đới | Đưa ẩm từ biển vào một số bờ; hỗ trợ dòng biển xích đạo | Hướng và cường độ bị điều chỉnh bởi bờ biển, mùa và địa hình |
| Cận nhiệt | Vùng áp cao tương đối ổn định, có thể có gió yếu/biến thiên | Hạn chế mưa ở một số bờ và nội lục; tạo vùng trời quang | Không phải toàn bộ cận nhiệt đều là hoang mạc |
| Ôn đới | Gió tây và các hệ thống áp thấp di chuyển | Đưa ẩm từ đại dương vào bờ đón gió; tạo thời tiết đổi nhanh | Sơn mạch và vị trí lục địa có thể chặn/đổi hướng |
| Cận cực/cực | Gió đông lạnh, khối khí lạnh và bão vĩ độ cao | Lạnh, gió mạnh, băng biển và bão tuyết | Bờ biển có thể ôn hòa hơn nội lục |

Đây là khung quy luật, không phải hướng gió chính xác tại từng bờ. Trước khi gán hướng gió cho một địa điểm, cần biết vị trí tương đối của đại dương và sơn mạch.

## 3. Gió mùa theo vùng

### 3.1. Cơ chế chung
Khi lục địa nóng lên nhanh hơn đại dương, áp suất trên đất liền giảm tương đối và có thể hút không khí ẩm từ biển vào. Khi lục địa nguội nhanh hơn biển, hướng gió có thể đảo hoặc suy yếu. Dải hội tụ nhiệt đới dịch chuyển theo mùa làm thay đổi vùng mưa.

### 3.2. Các miền gió mùa tiềm năng
- **C:** ứng viên rõ nhất cho gió mùa nhiệt đới/cận nhiệt nếu có bờ biển ấm, đồng bằng rộng và miền nâng C-1. Mùa gió từ biển vào có thể tạo mưa lớn ở sườn đón gió và lưu vực; mùa khô cần được giải thích bằng đảo gió, dịch chuyển dải hội tụ hoặc gió từ nội lục.
- **A:** có thể có gió mùa ven biển cục bộ nếu lưu vực lớn và chênh lệch nhiệt đất–biển đủ mạnh; không nên mặc định toàn lục địa A có gió mùa.
- **B:** cao nguyên và bồn địa có thể tạo gió thung lũng, gió núi, gió phơn; gió mùa ven biển có thể suy yếu khi vượt qua sơn mạch.
- **E:** gió mùa không phải cơ chế chủ đạo; biến động khối khí lạnh, bão ôn đới, băng biển và mùa tan băng quan trọng hơn.
- **D/quần đảo:** gió biển và gió mùa hàng hải có thể đổi hướng theo mùa, tác động trực tiếp tuyến tàu, mưa đảo và mùa bão.

## 4. Hải lưu — cấu trúc chức năng

Chưa chốt dòng chảy cụ thể. Mô hình làm việc cần ít nhất các thành phần:

1. **Dòng xích đạo hướng tây:** có thể hình thành dưới tác động tín phong ở vùng nhiệt đới, vận chuyển nước ấm về phía tây trong một số đại dương.
2. **Dòng hồi lưu/xích đạo hướng đông:** có thể xuất hiện giữa các dòng xích đạo hoặc theo mùa, cân bằng một phần vận chuyển nước.
3. **Dòng rìa tây của bồn đại dương:** thường có thể mạnh, hẹp và ấm, vận chuyển nhiệt về phía vĩ độ cao.
4. **Dòng rìa đông của bồn đại dương:** có thể lạnh hơn, rộng và chậm; ở một số bờ tạo nước trồi giàu dinh dưỡng, sương mù và khô hạn ven biển.
5. **Dòng vĩ độ cao và tuần hoàn sâu:** trao đổi nhiệt, oxy và chất dinh dưỡng giữa tầng mặt/tầng sâu; có thể bị gián đoạn bởi địa hình đáy biển.
6. **Dòng qua eo biển/quần đảo:** tăng tốc, xoáy và đổi hướng; tạo vùng nguy hiểm nhưng cũng là ngư trường hoặc điểm trung chuyển.

Không được vẽ dòng biển chỉ dựa vào mong muốn tạo khí hậu. Cần xem xét hướng gió nền, hình dạng bồn đại dương, vị trí lục địa và địa hình đáy biển.

## 5. Bố trí hải lưu làm việc trên bản đồ

### 5.1. Đại dương trung tâm
- Tín phong hai bán cầu có thể đẩy các dòng mặt nhiệt đới về phía tây; dòng hồi lưu có thể tồn tại ở vùng giữa.
- Ở vĩ độ trung bình, gió tây có thể tạo dòng chảy hướng đông; các dòng này bị bẻ cong khi gặp lục địa và chuỗi đảo.
- Rìa bồn đại dương có thể có một dòng nóng hướng cực và một dòng lạnh hướng xích đạo, nhưng bên nào nóng/lạnh phải xác định sau khi chốt hình dạng bồn biển.
- Quần đảo và sống núi ngầm chia dòng thành các nhánh, tạo xoáy và vùng nước trồi.

### 5.2. Hải vực ngoại vi phía nam
- Nếu C giáp hải vực ấm, dòng biển nóng ven bờ có thể cấp ẩm cho mùa mưa và làm giảm biên độ nhiệt.
- Một nhánh dòng lạnh ngoài khơi có thể tạo vùng sương mù/khô hạn ở một phần bờ; không nên đồng thời giả định cùng một đoạn bờ vừa có dòng lạnh mạnh vừa có nguồn ẩm nóng ổn định nếu không có cơ chế mùa hoặc phân tầng dòng.
- Dòng qua chuỗi đảo D có thể tạo hành lang tàu theo mùa và vùng xoáy nguy hiểm.

### 5.3. Hải vực phía bắc
- Dòng biển ấm có thể làm một số bờ E ít lạnh hơn dự đoán theo vĩ độ.
- Dòng lạnh từ vùng cực có thể tạo băng biển, sương mù và vùng nước giàu dinh dưỡng khi gặp dòng ấm.
- Băng biển theo mùa có thể thay đổi tuyến giao thông và thời điểm di cư sinh vật.

## 6. Bão, mưa và rủi ro hàng hải

| Hiện tượng | Điều kiện nền | Hệ quả |
|---|---|---|
| Bão nhiệt đới | Biển ấm, độ ẩm cao, điều kiện xoáy thuận phù hợp | Mưa lớn, nước dâng, gió mạnh, mất mùa ven biển |
| Bão ôn đới | Chênh lệch nhiệt và hệ thống áp thấp vĩ độ trung bình/cao | Gió giật, mưa/tuyết, biển động |
| Sương mù ven biển | Không khí ẩm đi qua dòng nước lạnh hoặc chênh nhiệt phù hợp | Giảm tầm nhìn, nguy hiểm hàng hải |
| Nước trồi | Gió và hoàn lưu đẩy nước mặt ra xa bờ, nước sâu giàu dinh dưỡng trồi lên | Ngư trường tốt, nước lạnh, năng suất sinh học cao |
| Dòng xiết qua eo | Eo hẹp, chênh mực nước/áp lực hoặc dòng triều | Xoáy, tàu khó điều khiển, điểm nghẽn giao thương |
| Lũ do mưa địa hình | Gió ẩm gặp sơn mạch | Lũ quét, sạt lở, lũ sông ở hạ lưu |

## 7. Kết nối với lưu vực đại diện

Lưu vực được chọn để nghiên cứu tiếp là một lưu vực ở **C**, nằm trong miền nhiệt đới–cận nhiệt chuyển tiếp, có thượng nguồn tại miền nâng C-1 và cửa thoát ra hải vực phía nam. Đây là lựa chọn PROVISIONAL nhằm tận dụng:
- Cấu hình sông lớn C đã có trong Global World Map.
- Khả năng hình thành mùa mưa/khô và lũ theo mùa.
- Dải sinh thái liên tục từ núi cao xuống đồng bằng, đất ngập nước và cửa sông.
- Điều kiện thuận lợi để kiểm tra nông nghiệp, thủy lợi, giao thương và cộng đồng cư trú.

Mô hình khí hậu làm việc cho lưu vực: mùa nóng, gió ẩm từ hải vực phía nam đi vào đất liền; mùa mưa tăng mạnh khi dải hội tụ dịch chuyển về phía lưu vực và gió mùa mang ẩm vào. Mùa khô hình thành khi dải mưa rút khỏi khu vực và gió nội lục chiếm ưu thế. Đây là giả thuyết cần kiểm tra khi chốt vị trí và hình dạng bờ biển.

## 8. Những điểm chưa chốt
- Trục quay, độ nghiêng, thời lượng mùa và cường độ hoàn lưu.
- Vị trí chính xác các đai áp/gió và hướng gió từng mùa.
- Hình dạng bồn đại dương trung tâm, dòng nóng/lạnh cụ thể và tuần hoàn sâu.
- Cửa biển, eo biển, sống núi ngầm, dòng triều và vùng nước trồi.
- Tần suất/cường độ bão và vùng rủi ro.
- Mức độ tác động của linh khí/ma khí lên khí quyển và đại dương.

**Kết luận:** mô hình này chỉ là nền làm việc để phát triển lưu vực C; chưa phải khí hậu CANON của thế giới.
