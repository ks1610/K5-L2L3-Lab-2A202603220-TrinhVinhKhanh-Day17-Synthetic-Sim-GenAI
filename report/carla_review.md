# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Bối cảnh trời tối, mặt đường ẩm ướt nhưng hoàn toàn không thấy hạt mưa rơi hay sương mù. Trong khung hình chỉ có 1 xe buýt nằm ngang đường và 1 người đi bộ băng qua ngay phía trước xe buýt. So với kịch bản S-01, ảnh thiếu hẳn xe con phía trước và các xe chạy tự do xung quanh khiến đường quá trống trải; ngoài ra xe buýt không bật đèn pha/đèn định vị vào ban đêm nên trông thiếu tự nhiên.
- Nhận xét nhãn: Cả bus #1 và person #3 đều có bounding box và mask ôm rất sát vật thể (bao gồm cả gương chiếu hậu xe buýt), độ hiển thị gần như tối đa nên giữ lại toàn bộ để huấn luyện. Không có vật thể nào bị sót nhãn.
- Cần cải thiện kịch bản: Tăng thông số mưa (hoặc điều chỉnh hiệu ứng hạt mưa) để thấy rõ mưa trong khung hình; bổ sung thêm xe con/xe chạy tự do spawn ở khu vực gần camera để đúng với yêu cầu mật độ; bật hệ thống đèn chiếu sáng cho xe buýt khi chạy ở điều kiện chập tối.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Bối cảnh trời tối, mặt đường ẩm ướt nhưng không thấy hạt mưa rơi hay sương mù. Trong khung hình có 1 xe buýt nằm ngang đường và 1 người đi bộ đang băng qua ngay phía trước cửa xe. Điểm trông rất không thật là lỗi va chạm vật lý: phần đuôi xe buýt leo lên vỉa hè và đâm xuyên thẳng qua thân và tán một cái cây bên đường. So với kịch bản S-01, ảnh vẫn thiếu xe con phía trước và các xe chạy tự do xung quanh.
- Nhận xét nhãn: Cả bus #1 và person #3 đều có bounding box và mask bám rất sát vật thể (phần tán cây xuyên qua xe buýt được tách khỏi mask). Không có vật thể nào bị sót nhãn. Tuy nhiên, vì xe buýt bị lỗi xuyên cây phi thực tế, nên cân nhắc lọc bỏ ảnh này khỏi tập huấn luyện chính thức.
- Cần cải thiện kịch bản: Điều chỉnh lại tọa độ/vị trí spawn xe buýt (hoặc chọn đoạn đường thoáng hơn, tránh lề đường có cây) để không xảy ra lỗi xuyên vật thể; tăng thông số mưa để thấy rõ hạt mưa; bổ sung thêm xe con phía trước và xe chạy tự do gần camera để đảm bảo đúng mật độ của kịch bản S-01.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Bối cảnh trời tối, mặt đường ẩm ướt phản chiếu ánh đèn đường và có vài vệt mưa rơi rất mờ ở góc dưới bên trái nhưng nhìn chung mưa vẫn chưa rõ. Trong khung hình tại khu vực ngã tư có 1 xe buýt nằm ngang đường và 1 người đi bộ đang băng qua ngay phía trước thân xe (không bị che khuất). Điểm thiếu tự nhiên là xe buýt không bật đèn chiếu sáng vào ban đêm. So với kịch bản S-01, ảnh thiếu hẳn xe con phía trước và các xe chạy tự do xung quanh nên đường quá vắng.
- Nhận xét nhãn: Cả bus #1 (vis=0.99) và person #3 (vis=1.00) đều có bounding box và mask ôm sát vật thể (bao gồm cả gương chiếu hậu xe buýt), độ hiển thị gần như tối đa nên giữ lại để huấn luyện. Không có vật thể nào trong khung hình bị sót nhãn.
- Cần cải thiện kịch bản: Tăng thông số mưa để thấy rõ hạt mưa rơi; bổ sung xe con phía trước và các xe chạy tự do gần khu vực camera để đạt đúng mật độ của kịch bản S-01; bật hệ thống đèn cho xe buýt khi mô phỏng điều kiện chập tối.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Bối cảnh trời tối, mặt đường ẩm ướt phản chiếu ánh đèn nhưng vẫn chưa thấy rõ hạt mưa rơi hay sương mù. Trong khung hình có 1 xe buýt nằm ngang đường, 1 người đi bộ đang bước qua phía trước phần thân sau của xe buýt (gần sát lề đường), và 1 xe con ở phía trước bên phải đang bật đèn pha. Điểm chưa thật là xe buýt không bật đèn chiếu sáng vào ban đêm, đồng thời phần đuôi xe đỗ sát/chờm nhẹ lên vỉa hè. So với kịch bản S-01, ảnh này đã có thêm xe con phía trước, nhưng mật độ xe chạy tự do xung quanh vẫn còn thưa.
- Nhận xét nhãn: Cả bus #1 (vis=0.93), person (vis=1.00) và car #16 (vis=1.00) đều có bounding box và mask ôm rất sát vật thể; phần tán cây phía trước góc trên bên trái xe buýt được tách khỏi mask nên độ hiển thị của xe buýt giảm nhẹ xuống 0.93. Tất cả các nhãn đều có độ hiển thị cao và chính xác, nên giữ lại toàn bộ để huấn luyện. Không có vật thể nào bị sót nhãn.
- Cần cải thiện kịch bản: Tăng thông số mưa để thấy rõ hạt mưa rơi trong khung hình; bật hệ thống đèn cho xe buýt khi mô phỏng điều kiện chập tối; bổ sung thêm các xe chạy tự do gần khu vực camera để tăng mật độ giao thông đúng với kịch bản S-01.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Bối cảnh trời tối, mặt đường ẩm ướt phản chiếu ánh đèn nhưng vẫn chưa thấy rõ hạt mưa rơi hay sương mù. Trong khung hình có 1 xe buýt nằm ngang đường và 1 người đi bộ đang băng qua ngay phía trước thân xe (không bị che khuất). Điểm chưa thật là xe buýt không bật đèn chiếu sáng vào ban đêm và bánh trước bên phải hơi chờm sát mép vỉa hè gần chậu hoa. So với kịch bản S-01, ảnh vẫn thiếu xe con phía trước và các xe chạy tự do xung quanh nên đường khá vắng. 
- Nhận xét nhãn: Cả bus #1 (vis=0.99) và person #3 (vis=1.00) đều có bounding box và mask ôm sát vật thể, độ hiển thị gần như tối đa nên giữ lại để huấn luyện. Tuy nhiên, có một nhãn xe con (khung màu xanh dương) bị che khuất hoàn toàn phía sau gầm xe buýt với diện tích siêu nhỏ (chỉ lộ một vệt mỏng dưới gầm xe), cần lọc bỏ nhãn này vì gần như không thể nhìn thấy bằng mắt thường. Ngoài ra, ở phía xa bên phải (gần chậu hoa) có một xe buýt/xe tải màu đỏ nhưng không thấy được gắn nhãn.
- Cần cải thiện kịch bản: Tăng thông số mưa để thấy rõ hạt mưa rơi; bật hệ thống đèn cho xe buýt khi mô phỏng điều kiện chập tối; lọc bỏ các nhãn bị che khuất quá mức (visibility quá thấp) và bổ sung thêm xe con phía trước cùng các xe chạy tự do gần camera để đạt đúng mật độ của kịch bản S-01.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Bối cảnh trời tối, mặt đường có độ bóng nhẹ nhưng hoàn toàn không thấy hạt mưa rơi hay sương mù. Trong khung hình tại đoạn đường cong có 1 xe buýt nằm ngang đường và 1 người đi bộ đang băng qua ngay phía trước thân xe (không bị che khuất). Điểm chưa thật là xe buýt không bật đèn chiếu sáng vào ban đêm. So với kịch bản S-01, ảnh thiếu hẳn xe con phía trước và các xe chạy tự do xung quanh nên đường quá trống trải.
- Nhận xét nhãn: Cả bus #1 (vis=0.98) và person #3 (vis=1.00) đều có bounding box và mask ôm rất sát vật thể (bao gồm cả gương chiếu hậu xe buýt), độ hiển thị gần như tối đa nên giữ lại toàn bộ để huấn luyện. Không có vật thể nào trong khung hình bị sót nhãn.
- Cần cải thiện kịch bản: Tăng thông số mưa để thấy rõ hạt mưa rơi; bổ sung xe con phía trước và các xe chạy tự do gần khu vực camera để đạt đúng mật độ của kịch bản S-01; bật hệ thống đèn cho xe buýt khi mô phỏng điều kiện chập tối.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Bối cảnh trời tối, mặt đường có độ bóng phản chiếu ánh đèn nhưng vẫn chưa thấy rõ hạt mưa rơi hay sương mù. Trong khung hình có 1 xe buýt nằm ngang đường, 1 người đi bộ đang băng qua ngay phía trước thân xe (không bị che khuất), 1 xe con (car #12) ở làn đường bên trái và 1 xe con khác bị khuất phía sau gầm xe buýt (thấy ánh đèn hậu hắt xuống mặt đường). Điểm chưa thật là xe buýt không bật đèn chiếu sáng vào ban đêm và phần đuôi xe hơi chờm nhẹ lên mép vỉa hè bên trái. So với kịch bản S-01, ảnh đã có thêm xe con xung quanh nhưng mật độ giao thông chung vẫn còn thưa.
- Nhận xét nhãn: Các nhãn bus #1 (vis=0.99), person #3 (vis=1.00) và car #12 (vis=0.94) đều có bounding box và mask ôm rất sát vật thể, độ hiển thị cao nên giữ lại để huấn luyện. Riêng nhãn car #7 (vis=0.18) nằm khuất sau xe buýt, chỉ lộ một phần rất nhỏ dưới gầm xe nên cần lọc bỏ do độ hiển thị quá thấp. Không có vật thể nào trong khung hình bị sót nhãn. 
- Cần cải thiện kịch bản: Tăng thông số mưa để thấy rõ hạt mưa rơi; bật hệ thống đèn cho xe buýt khi mô phỏng điều kiện chập tối; điều chỉnh vị trí đặt xe buýt để không chờm lên vỉa hè và bổ sung thêm xe chạy tự do gần camera để đạt đúng mật độ của kịch bản S-01.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Bối cảnh diễn ra bên trong đường hầm với ánh sáng đèn hầm khá rõ, mặt đường ẩm ướt phản chiếu ánh đèn nhưng không thấy mưa rơi hay sương mù. Trong khung hình có 1 xe buýt nằm ngang chắn gần hết bề rộng đường hầm, 1 người đi bộ đang băng qua phía trước phần thân sau của xe (không bị che khuất), và 1 xe con bị khuất phía sau gầm xe buýt (thấy ánh đèn hậu đỏ hắt ra bên trái). Điểm thiếu thực tế là xe buýt nằm chắn ngang trong hầm hẹp sát cột và tường, đồng thời không bật đèn chiếu sáng. So với kịch bản S-01, ảnh vẫn thiếu xe con phía trước và các xe chạy tự do xung quanh.
- Nhận xét nhãn: Cả bus #1 (vis=0.99) và person #3 (vis=1.00) đều có bounding box và mask ôm rất sát vật thể, độ hiển thị gần như tối đa nên giữ lại để huấn luyện. Riêng nhãn car (vis=0.03) nằm khuất sau gầm xe buýt, chỉ lộ một vệt siêu nhỏ dưới gầm bên trái nên cần lọc bỏ vì độ hiển thị quá thấp. Không có vật thể nào trong khung hình bị sót nhãn.
- Cần cải thiện kịch bản: Loại trừ các vị trí đường hầm hẹp khi chọn điểm spawn kịch bản xe buýt chắn ngang đường; tăng thông số mưa ở các cảnh ngoài trời để thấy rõ hạt mưa; bật hệ thống đèn cho xe buýt và bổ sung thêm xe con phía trước cùng các xe chạy tự do gần camera để đạt đúng mật độ của kịch bản S-01.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Bối cảnh trời tối, mặt đường có độ bóng phản chiếu ánh đèn nhưng vẫn không thấy hạt mưa rơi hay sương mù. Trong khung hình có 1 xe buýt nằm ngang đường và 1 người đi bộ đang băng qua ngay phía trước đầu xe (không bị che khuất). Điểm chưa thật là xe buýt không bật đèn chiếu sáng vào ban đêm và phần đầu xe đỗ sát/hơi chờm lên mép vỉa hè bên phải. So với kịch bản S-01, ảnh thiếu hẳn xe con phía trước và các xe chạy tự do xung quanh nên đường quá trống trải.
- Nhận xét nhãn: Cả bus #1 (vis=0.99) và person #3 (vis=1.00) đều có bounding box và mask ôm rất sát vật thể (bao gồm cả gương chiếu hậu xe buýt), độ hiển thị gần như tối đa nên giữ lại toàn bộ để huấn luyện. Không có vật thể nào trong khung hình bị sót nhãn.
- Cần cải thiện kịch bản: Tăng thông số mưa (hiện tại là 42) để thấy rõ hạt mưa rơi; bật hệ thống đèn cho xe buýt khi mô phỏng điều kiện chập tối; điều chỉnh vị trí đặt xe buýt để không chờm lên vỉa hè và bổ sung thêm xe con phía trước cùng các xe chạy tự do gần camera để đạt đúng mật độ của kịch bản S-01.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Bối cảnh trời tối, mặt đường có độ bóng nhẹ nhưng hoàn toàn không thấy hạt mưa rơi hay sương mù. Trong khung hình tại đoạn đường cong có 1 xe buýt nằm ngang đường và 1 người đi bộ đang băng qua phía trước phần thân sau của xe (không bị che khuất). Điểm chưa thật là xe buýt không bật đèn chiếu sáng vào ban đêm và phần đầu xe đỗ sát mép đường/bãi cỏ bên phải. So với kịch bản S-01, ảnh thiếu hẳn xe con phía trước và các xe chạy tự do xung quanh nên đường quá trống trải.
- Nhận xét nhãn: Cả bus #1 (vis=0.98) và person #3 (vis=1.00) đều có bounding box và mask ôm rất sát vật thể (bao gồm cả gương chiếu hậu xe buýt), độ hiển thị gần như tối đa nên giữ lại toàn bộ để huấn luyện. Không có vật thể nào trong khung hình bị sót nhãn.
- Cần cải thiện kịch bản:Tăng thông số mưa để thấy rõ hạt mưa rơi; bật hệ thống đèn cho xe buýt khi mô phỏng điều kiện chập tối; bổ sung xe con phía trước và các xe chạy tự do gần khu vực camera để đạt đúng mật độ của kịch bản S-01.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Bối cảnh trời tối, mặt đường có độ bóng phản chiếu ánh đèn tạo cảm giác ẩm ướt nhưng hoàn toàn không thấy hạt mưa rơi hay sương mù. Trong khung hình có 1 xe buýt nằm ngang đường và 1 người đi bộ đang băng qua ngay phía trước thân xe (không bị che khuất). Điểm chưa thật là xe buýt không bật đèn chiếu sáng vào ban đêm. So với kịch bản S-01, ảnh thiếu hẳn xe con phía trước và các xe chạy tự do xung quanh nên đường quá trống trải.
- Nhận xét nhãn: Cả bus #1 (vis=0.99) và person #3 (vis=1.00) đều có bounding box và mask ôm rất sát vật thể (bao gồm cả gương chiếu hậu xe buýt), độ hiển thị gần như tối đa nên giữ lại toàn bộ để huấn luyện. Không có vật thể nào trong khung hình bị sót nhãn.
- Cần cải thiện kịch bản: Tăng thông số mưa để thấy rõ hạt mưa rơi; bật hệ thống đèn cho xe buýt khi mô phỏng điều kiện chập tối; bổ sung xe con phía trước và các xe chạy tự do gần khu vực camera để đạt đúng mật độ của kịch bản S-01.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Bối cảnh trời tối, mặt đường có độ bóng nhẹ nhưng hoàn toàn không thấy hạt mưa rơi hay sương mù. Trong khung hình có 1 xe buýt nằm ngang đường và 1 người đi bộ đang băng qua ngay phía trước phần bánh sau của xe (không bị che khuất). Điểm chưa thật là xe buýt không bật đèn chiếu sáng vào ban đêm. So với kịch bản S-01, ảnh vẫn thiếu hẳn xe con phía trước và các xe chạy tự do xung quanh nên đường quá trống trải.
- Nhận xét nhãn: Cả bus #1 (vis=0.98) và person #3 (vis=1.00) đều có bounding box và mask ôm rất sát vật thể (bao gồm cả gương chiếu hậu xe buýt), độ hiển thị gần như tối đa nên giữ lại toàn bộ để huấn luyện. Không có vật thể nào trong khung hình bị sót nhãn.
- Cần cải thiện kịch bản: Tăng thông số mưa (hiện tại là 42) để thấy rõ hạt mưa rơi; bật hệ thống đèn cho xe buýt khi mô phỏng điều kiện chập tối; bổ sung xe con phía trước và các xe chạy tự do gần khu vực camera để đạt đúng mật độ của kịch bản S-01.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Bối cảnh trời tối, mặt đường ẩm ướt phản chiếu ánh đèn nhưng vẫn không thấy rõ hạt mưa rơi hay sương mù. Trong khung hình có 1 xe buýt nằm ngang đường (đã bật đèn pha chiếu sáng vào bức tường bên phải), 1 người đi bộ đang băng qua ngay phía trước thân xe (không bị che khuất) và xe con bị khuất phía sau đuôi xe buýt bên trái. Điểm thiếu thực tế là xe buýt đỗ sát bức tường lớn bên phải, chắn ngang hoàn toàn lòng đường. So với kịch bản S-01, ảnh vẫn thiếu xe con phía trước và mật độ xe chạy tự do xung quanh còn quá thưa.
- Nhận xét nhãn: Cả bus #1 (vis=0.99) và person #3 (vis=1.00) đều có bounding box và mask ôm rất sát vật thể, độ hiển thị gần như tối đa nên giữ lại để huấn luyện. Phía sau xe buýt có hai nhãn xe con màu xanh dương bị che khuất nhiều: một nhãn chỉ lộ phần nhỏ góc xe bên trái đuôi xe buýt và một nhãn chỉ lộ vệt siêu nhỏ dưới gầm xe, nên lọc bỏ các nhãn có độ hiển thị quá thấp này. Không có vật thể nào trong khung hình bị sót nhãn.
- Cần cải thiện kịch bản: Tăng thông số mưa (hiện tại là 42) để thấy rõ hạt mưa rơi; điều chỉnh vị trí spawn xe buýt tránh các đoạn đường hẹp sát tường chắn; bổ sung thêm xe con phía trước và các xe chạy tự do gần camera để đạt đúng mật độ của kịch bản S-01.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Bối cảnh trời tối, mặt đường có độ bóng nhẹ nhưng vẫn không thấy rõ hạt mưa rơi hay sương mù. Trong khung hình có 1 xe buýt nằm ngang đường, 1 người đi bộ đang băng qua ngay phía trước thân xe (không bị che khuất) và 1 xe con màu đỏ (car #14) ở phía trước bên phải đang bật đèn pha. Điểm chưa thật là xe buýt không bật đèn chiếu sáng vào ban đêm và phần đuôi xe đỗ sát mép vỉa hè bên trái. So với kịch bản S-01, ảnh đã có xe con phía trước nhưng mật độ xe chạy tự do xung quanh vẫn còn thưa.
- Nhận xét nhãn: Cả bus #1 (vis=0.99), person #3 (vis=1.00) và car #14 (vis=0.97) đều có bounding box và mask ôm rất sát vật thể (bao gồm cả gương chiếu hậu xe buýt), độ hiển thị cao nên giữ lại toàn bộ để huấn luyện. Không có vật thể nào trong khung hình bị sót nhãn.
- Cần cải thiện kịch bản: Tăng thông số mưa để thấy rõ hạt mưa rơi; bật hệ thống đèn cho xe buýt khi mô phỏng điều kiện chập tối; bổ sung thêm các xe chạy tự do gần khu vực camera để tăng mật độ giao thông đúng với kịch bản S-01.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Bối cảnh trời tối, mặt đường có độ bóng phản chiếu ánh đèn nhưng vẫn không thấy hạt mưa rơi hay sương mù. Trong khung hình có 1 xe buýt nằm ngang đường và 1 người đi bộ đang băng qua ngay phía trước phần đầu xe (không bị che khuất). Điểm chưa thật là xe buýt không bật đèn chiếu sáng vào ban đêm, phần đuôi xe hơi chờm lên mép vỉa hè bên trái và đầu xe đỗ khá sát bức tường bên phải. So với kịch bản S-01, ảnh thiếu hẳn xe con phía trước và các xe chạy tự do xung quanh nên đường quá trống trải.
- Nhận xét nhãn: Cả bus #1 (vis=0.98) và person #3 (vis=1.00) đều có bounding box và mask ôm rất sát vật thể (bao gồm cả gương chiếu hậu xe buýt), độ hiển thị gần như tối đa nên giữ lại toàn bộ để huấn luyện. Không có vật thể nào trong khung hình bị sót nhãn.
- Cần cải thiện kịch bản: Tăng thông số mưa để thấy rõ hạt mưa rơi; bật hệ thống đèn cho xe buýt khi mô phỏng điều kiện chập tối; điều chỉnh vị trí đặt xe buýt để không chờm lên vỉa hè và bổ sung thêm xe con phía trước cùng các xe chạy tự do gần camera để đạt đúng mật độ của kịch bản S-01.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Bối cảnh trời tối, mặt đường có độ bóng nhẹ nhưng vẫn không thấy hạt mưa rơi hay sương mù. Trong khung hình có 1 xe buýt nằm ngang đường, 1 người đi bộ đang băng qua ngay phía trước bánh trước của xe (không bị che khuất) và thêm 1 người đi bộ khác đứng trên vỉa hè bên phải. Điểm chưa thật là xe buýt không bật đèn chiếu sáng vào ban đêm. So với kịch bản S-01, ảnh vẫn thiếu hẳn xe con phía trước và các xe chạy tự do xung quanh nên đường quá trống trải.
- Nhận xét nhãn: Cả bus #1 (vis=0.98), person #3 (vis=1.00) và person #7 (vis=1.00) đều có bounding box và mask ôm rất sát vật thể (bao gồm cả gương chiếu hậu xe buýt), độ hiển thị gần như tối đa nên giữ lại toàn bộ để huấn luyện. Không có vật thể nào trong khung hình bị sót nhãn.
- Cần cải thiện kịch bản: Tăng thông số mưa để thấy rõ hạt mưa rơi; bật hệ thống đèn cho xe buýt khi mô phỏng điều kiện chập tối; bổ sung xe con phía trước và các xe chạy tự do gần khu vực camera để đạt đúng mật độ của kịch bản S-01.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Bối cảnh trời tối, mặt đường có độ bóng nhẹ nhưng hoàn toàn không thấy hạt mưa rơi hay sương mù. Trong khung hình có 1 xe buýt nằm ngang đường và 1 người đi bộ đang băng qua ngay phía trước phần thân sau của xe (không bị che khuất). Điểm chưa thật là xe buýt không bật đèn chiếu sáng vào ban đêm. So với kịch bản S-01, ảnh thiếu hẳn xe con phía trước và các xe chạy tự do xung quanh nên đường quá trống trải.
- Nhận xét nhãn: Cả bus #1 (vis=0.98) và person #3 (vis=1.00) đều có bounding box và mask ôm rất sát vật thể (bao gồm cả gương chiếu hậu xe buýt), độ hiển thị gần như tối đa nên giữ lại toàn bộ để huấn luyện. Không có vật thể nào trong khung hình bị sót nhãn.
- Cần cải thiện kịch bản: Tăng thông số mưa để thấy rõ hạt mưa rơi; bật hệ thống đèn cho xe buýt khi mô phỏng điều kiện chập tối; bổ sung xe con phía trước và các xe chạy tự do gần khu vực camera để đạt đúng mật độ của kịch bản S-01.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Bối cảnh trời tối, mặt đường có độ bóng phản chiếu ánh đèn nhưng hoàn toàn không thấy hạt mưa rơi hay sương mù. Trong khung hình có 1 xe buýt nằm ngang đường và 1 người đi bộ đang băng qua ngay phía trước thân xe (không bị che khuất). Điểm chưa thật là xe buýt không bật đèn chiếu sáng vào ban đêm và phần đuôi xe hơi chờm sát mép vỉa hè bên trái. So với kịch bản S-01, ảnh thiếu hẳn xe con phía trước và các xe chạy tự do xung quanh nên đường quá trống trải.
- Nhận xét nhãn: Cả bus #1 (vis=0.99) và person #3 (vis=1.00) đều có bounding box và mask ôm rất sát vật thể (bao gồm cả gương chiếu hậu xe buýt), độ hiển thị gần như tối đa nên giữ lại toàn bộ để huấn luyện. Không có vật thể nào trong khung hình bị sót nhãn.
- Cần cải thiện kịch bản: Tăng thông số mưa (hiện tại là 42) để thấy rõ hạt mưa rơi; bật hệ thống đèn cho xe buýt khi mô phỏng điều kiện chập tối; điều chỉnh vị trí đặt xe buýt để không chờm lên vỉa hè và bổ sung thêm xe con phía trước cùng các xe chạy tự do gần khu vực camera để đạt đúng mật độ của kịch bản S-01.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Bối cảnh trời tối tại khu vực ngã tư có đèn tín hiệu giao thông (đèn đỏ đang bật), mặt đường có độ bóng phản chiếu ánh đèn nhưng hoàn toàn không thấy hạt mưa rơi hay sương mù. Trong khung hình có 1 xe buýt nằm ngang đường và 1 người đi bộ đang băng qua ngay phía trước thân xe (không bị che khuất). Điểm chưa thật là xe buýt không bật đèn chiếu sáng vào ban đêm. So với kịch bản S-01, ảnh thiếu hẳn xe con phía trước và các xe chạy tự do xung quanh nên đường quá trống trải.
- Nhận xét nhãn: Cả bus #1 (vis=0.99) và person #3 (vis=1.00) đều có bounding box và mask ôm rất sát vật thể (bao gồm cả gương chiếu hậu xe buýt), độ hiển thị gần như tối đa nên giữ lại toàn bộ để huấn luyện. Không có vật thể nào trong khung hình bị sót nhãn.
- Cần cải thiện kịch bản: Tăng thông số mưa (hiện tại là 42) để thấy rõ hạt mưa rơi; bật hệ thống đèn cho xe buýt khi mô phỏng điều kiện chập tối; bổ sung xe con phía trước và các xe chạy tự do gần khu vực camera để đạt đúng mật độ của kịch bản S-01.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Bối cảnh trời tối dưới gầm cầu vượt, mặt đường có độ bóng phản chiếu ánh đèn nhưng hoàn toàn không thấy hạt mưa rơi hay sương mù. Trong khung hình có 1 xe buýt nằm ngang đường và 1 người đi bộ đang băng qua ngay phía trước phần đầu xe (không bị che khuất). Điểm chưa thật là xe buýt không bật đèn chiếu sáng vào ban đêm và phần đầu xe đỗ sát ngay chân cột cầu vượt bên phải. So với kịch bản S-01, ảnh thiếu hẳn xe con phía trước và các xe chạy tự do xung quanh nên đường quá trống trải.
- Nhận xét nhãn: Cả bus #1 (vis=0.99) và person #3 (vis=1.00) đều có bounding box và mask ôm rất sát vật thể (bao gồm cả gương chiếu hậu xe buýt), độ hiển thị gần như tối đa nên giữ lại toàn bộ để huấn luyện. Không có vật thể nào trong khung hình bị sót nhãn.
- Cần cải thiện kịch bản: Tăng thông số mưa (hiện tại là 42) để thấy rõ hạt mưa rơi; bật hệ thống đèn cho xe buýt khi mô phỏng điều kiện chập tối; điều chỉnh vị trí đặt xe buýt tránh quá sát trụ cầu và bổ sung thêm xe con phía trước cùng các xe chạy tự do gần camera để đạt đúng mật độ của kịch bản S-01.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Bối cảnh trời tối, mặt đường có độ bóng phản chiếu ánh đèn nhưng vẫn không thấy hạt mưa rơi hay sương mù. Trong khung hình tại khu vực ngã tư có 1 xe buýt nằm ngang đường, 1 người đi bộ đang băng qua ngay phía trước phần thân sau của xe (không bị che khuất) và 1 xe con ở phía bên trái bị đuôi xe buýt che khuất một phần (đang bật đèn pha). Điểm chưa thật là xe buýt không bật đèn chiếu sáng vào ban đêm. So với kịch bản S-01, ảnh đã có thêm xe con nhưng mật độ giao thông xung quanh vẫn còn thưa.
- Nhận xét nhãn: Các nhãn bus #1 (vis=0.98) và person #3 (vis=1.00) có bounding box và mask ôm sát vật thể, nên giữ lại để huấn luyện. Nhãn car #4 (vis=0.58) bị đuôi xe buýt che khuất một phần nhưng vẫn thấy rõ phần đầu xe, phù hợp giữ lại làm ca che khuất. Riêng nhãn car #2 (vis=0.00) bị che khuất hoàn toàn phía sau xe buýt, gần như không nhìn thấy bằng mắt thường nên cần lọc bỏ. Không có vật thể nào trong khung hình bị sót nhãn.
- Cần cải thiện kịch bản: Tăng thông số mưa (hiện tại là 42) để thấy rõ hạt mưa rơi; bật hệ thống đèn cho xe buýt khi mô phỏng điều kiện chập tối; bổ sung thêm các xe chạy tự do gần khu vực camera để đạt đúng mật độ của kịch bản S-01. 

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Bối cảnh diễn ra bên trong đường hầm với ánh sáng từ đèn trần hầm, mặt đường có độ bóng nhẹ nhưng không thấy mưa rơi hay sương mù. Trong khung hình có 1 xe buýt nằm ngang chắn gần hết bề rộng lòng đường (phần đuôi xe bị trụ bê tông lớn bên trái che khuất một phần, phần đầu sát tường gạch bên phải) và 1 người đi bộ đang băng qua ngay phía trước cửa xe (không bị che khuất). Điểm thiếu thực tế là xe buýt nằm chắn ngang trong hầm hẹp và không bật đèn chiếu sáng. So với kịch bản S-01, ảnh vẫn thiếu xe con phía trước và các xe chạy tự do xung quanh.
- Nhận xét nhãn: Cả bus #1 (vis=0.86, phần bị trụ bê tông che khuất được tách khỏi mask chính xác) và person #3 (vis=1.00) đều có bounding box và mask ôm rất sát vật thể, độ hiển thị cao nên giữ lại toàn bộ để huấn luyện. Không có vật thể nào trong khung hình bị sót nhãn. 
- Cần cải thiện kịch bản: Loại trừ các vị trí đường hầm hẹp khi chọn điểm spawn kịch bản xe buýt chắn ngang đường; tăng thông số mưa (hiện tại là 42) ở các cảnh ngoài trời để thấy rõ hạt mưa; bật hệ thống đèn cho xe buýt và bổ sung thêm xe con phía trước cùng các xe chạy tự do gần camera để đạt đúng mật độ của kịch bản S-01. 

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Bối cảnh trời tối dưới gầm cầu vượt, mặt đường có độ bóng phản chiếu ánh đèn nhưng vẫn không thấy hạt mưa rơi hay sương mù. Trong khung hình có 1 xe buýt nằm ngang đường và 1 người đi bộ đang băng qua ngay phía trước thân xe (không bị che khuất). Điểm chưa thật là xe buýt không bật đèn chiếu sáng vào ban đêm và phần đầu xe hơi chờm lên mép vỉa hè bên phải. So với kịch bản S-01, ảnh thiếu hẳn xe con phía trước và các xe chạy tự do xung quanh nên đường quá trống trải. 
- Nhận xét nhãn: Cả bus #1 (vis=0.98) và person #3 (vis=1.00) đều có bounding box và mask ôm rất sát vật thể (bao gồm cả gương chiếu hậu xe buýt), độ hiển thị gần như tối đa nên giữ lại toàn bộ để huấn luyện. Không có vật thể nào trong khung hình bị sót nhãn. 
- Cần cải thiện kịch bản: Tăng thông số mưa để thấy rõ hạt mưa rơi; bật hệ thống đèn cho xe buýt khi mô phỏng điều kiện chập tối; điều chỉnh vị trí đặt xe buýt để không chờm lên vỉa hè và bổ sung thêm xe con phía trước cùng các xe chạy tự do gần camera để đạt đúng mật độ của kịch bản S-01.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Bối cảnh diễn ra bên trong đường hầm với ánh sáng từ đèn trần, mặt đường có độ bóng nhẹ nhưng không thấy mưa rơi hay sương mù. Điểm lỗi nghiêm trọng và phi thực tế là chiếc xe buýt bị đâm xuyên thẳng qua một trụ bê tông lớn của đường hầm (trụ bê tông nằm chắn ngay giữa thân xe), đồng thời xe buýt không bật đèn chiếu sáng. Người đi bộ (person #3) đứng ngay sát phần trụ bê tông tối màu nên khá chìm vào nền. So với kịch bản S-01, ảnh sai hoàn toàn về mặt vật lý và thiếu xe con phía trước cùng các xe chạy tự do xung quanh. 
- Nhận xét nhãn: Cả bus #1 (vis=0.66, phần bị trụ bê tông che khuất được tách khỏi mask) và person #3 (vis=1.00) đều có bounding box và mask ôm sát vật thể. Không có vật thể nào bị sót nhãn. Tuy nhiên, do xe buýt bị lỗi xuyên qua cột bê tông phi thực tế, cần lọc bỏ ảnh này khỏi tập dữ liệu huấn luyện. 
- Cần cải thiện kịch bản: Loại trừ hoàn toàn các vị trí đường hầm có cột chống khi chọn điểm spawn kịch bản xe buýt chắn ngang đường; tăng thông số mưa ở các cảnh ngoài trời để thấy rõ hạt mưa; bật hệ thống đèn cho xe buýt và bổ sung thêm xe con phía trước cùng các xe chạy tự do gần camera để đạt đúng mật độ của kịch bản S-01.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Bối cảnh trời tối tại khu vực ngã tư có vạch kẻ đường cho người đi bộ, mặt đường có độ bóng phản chiếu ánh đèn nhưng vẫn không thấy hạt mưa rơi hay sương mù. Trong khung hình có 1 xe buýt nằm ngang đường, 1 người đi bộ đang băng qua trên vạch kẻ đường ngay phía trước phần đầu xe (không bị che khuất) và 1 xe con màu đỏ ở phía trước bên phải bị đầu xe buýt che khuất một phần (đang bật đèn pha). Điểm chưa thật là xe buýt không bật đèn chiếu sáng vào ban đêm. So với kịch bản S-01, ảnh đã có xe con nhưng mật độ xe chạy tự do xung quanh vẫn còn thưa.
- Nhận xét nhãn: Cả bus #1 (vis=0.99) và person #3 (vis=1.00) đều có bounding box và mask ôm sát vật thể, nên giữ lại để huấn luyện. Nhãn car #6 (vis=0.46) bị đầu xe buýt che khuất một phần nhưng vẫn thấy rõ phần đầu xe, phù hợp giữ lại làm ca che khuất. Riêng nhãn car #2 (vis=0.00) bị che khuất hoàn toàn phía sau xe buýt nên cần lọc bỏ. Không có vật thể nào trong khung hình bị sót nhãn.
- Cần cải thiện kịch bản: Tăng thông số mưa (hiện tại là 42) để thấy rõ hạt mưa rơi; bật hệ thống đèn cho xe buýt khi mô phỏng điều kiện chập tối; bổ sung thêm các xe chạy tự do gần khu vực camera để đạt đúng mật độ của kịch bản S-01.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Bối cảnh trời tối dưới khu vực cầu vượt, mặt đường có độ bóng phản chiếu ánh đèn nhưng hoàn toàn không thấy hạt mưa rơi hay sương mù. Trong khung hình có 1 xe buýt nằm ngang đường, 1 người đi bộ đang băng qua ngay phía trước thân xe (không bị che khuất) và 1 xe con ở rất xa phía bên trái dưới gầm cầu. Điểm chưa thật là xe buýt không bật đèn chiếu sáng vào ban đêm và phần đầu xe hơi chờm sát mép vỉa hè bên phải. So với kịch bản S-01, ảnh thiếu xe con phía trước và mật độ xe chạy tự do xung quanh còn quá thưa.
- Nhận xét nhãn: Cả bus #1 (vis=0.99) và person #3 (vis=1.00) đều có bounding box và mask ôm rất sát vật thể (bao gồm cả gương chiếu hậu xe buýt), độ hiển thị gần như tối đa nên giữ lại để huấn luyện. Riêng nhãn car #4 (vis=1.00) nằm ở quá xa bên trái với kích thước siêu nhỏ, nên cân nhắc lọc bỏ vì quá nhỏ để học đặc trưng. Không có vật thể nào trong khung hình bị sót nhãn.
- Cần cải thiện kịch bản: Tăng thông số mưa (hiện tại là 42) để thấy rõ hạt mưa rơi; bật hệ thống đèn cho xe buýt khi mô phỏng điều kiện chập tối; điều chỉnh vị trí đặt xe buýt để không chờm lên vỉa hè và bổ sung thêm xe con phía trước cùng các xe chạy tự do gần camera để đạt đúng mật độ của kịch bản S-01.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Bối cảnh trời tối tại đoạn đường hẹp kẹp giữa hai bức tường lớn, mặt đường có độ bóng phản chiếu ánh đèn nhưng hoàn toàn không thấy hạt mưa rơi hay sương mù. Trong khung hình có 1 xe buýt nằm ngang chắn gần hết lòng đường (phần đuôi xe bị bức tường lớn bên trái che khuất một phần) và 1 người đi bộ đang đứng ngay phía trước phần thân sau của xe, sát bức tường tối màu. Điểm chưa thật là xe buýt không bật đèn chiếu sáng vào ban đêm và vị trí đặt xe quá sát tường chắn hai bên. So với kịch bản S-01, ảnh thiếu hẳn xe con phía trước và các xe chạy tự do xung quanh nên đường quá trống trải.
- Nhận xét nhãn: Cả bus #1 (vis=0.80, phần bị bức tường bên trái che khuất được tách khỏi mask chính xác) và person #3 (vis=1.00) đều có bounding box và mask ôm rất sát vật thể (bao gồm cả gương chiếu hậu xe buýt), độ hiển thị cao nên giữ lại toàn bộ để huấn luyện. Không có vật thể nào trong khung hình bị sót nhãn.
- Cần cải thiện kịch bản: Tăng thông số mưa để thấy rõ hạt mưa rơi; bật hệ thống đèn cho xe buýt khi mô phỏng điều kiện chập tối; loại trừ các đoạn đường hẹp có tường chắn sát hai bên khi chọn điểm spawn xe buýt và bổ sung thêm xe con phía trước cùng các xe chạy tự do gần camera để đạt đúng mật độ của kịch bản S-01.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Bối cảnh trời tối, mặt đường có độ bóng phản chiếu ánh đèn nhưng vẫn không thấy hạt mưa rơi hay sương mù. Trong khung hình có 1 xe buýt nằm ngang đường, 1 người đi bộ đang băng qua ngay phía trước bánh trước của xe (không bị che khuất) và thêm 1 người đi bộ khác đứng trên vỉa hè bên phải. Điểm chưa thật là xe buýt không bật đèn chiếu sáng vào ban đêm. So với kịch bản S-01, ảnh thiếu hẳn xe con phía trước và các xe chạy tự do xung quanh nên đường quá trống trải.
- Nhận xét nhãn: Cả bus #1 (vis=0.98), person #3 (vis=1.00) và người đi bộ đứng trên vỉa hè bên phải đều có bounding box và mask ôm rất sát vật thể (bao gồm cả gương chiếu hậu xe buýt), độ hiển thị gần như tối đa nên giữ lại toàn bộ để huấn luyện. Không có vật thể nào trong khung hình bị sót nhãn.
- Cần cải thiện kịch bản: Tăng thông số mưa (hiện tại là 42) để thấy rõ hạt mưa rơi; bật hệ thống đèn cho xe buýt khi mô phỏng điều kiện chập tối; bổ sung xe con phía trước và các xe chạy tự do gần khu vực camera để đạt đúng mật độ của kịch bản S-01.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Bối cảnh trời tối tại khu vực ngã tư có đèn tín hiệu giao thông, mặt đường có độ bóng phản chiếu ánh đèn nhưng vẫn không thấy hạt mưa rơi hay sương mù. Trong khung hình có 1 xe buýt nằm ngang đường và 1 người đi bộ đang băng qua ngay phía trước phần thân xe (không bị che khuất). Điểm chưa thật là xe buýt không bật đèn chiếu sáng vào ban đêm và phần đầu xe đỗ sát mép vỉa hè, ngay gần cột đèn tín hiệu bên phải. So với kịch bản S-01, ảnh thiếu hẳn xe con phía trước và các xe chạy tự do xung quanh nên đường quá trống trải.
- Nhận xét nhãn: Cả bus #1 (vis=0.98) và person #3 (vis=1.00) đều có bounding box và mask ôm rất sát vật thể (bao gồm cả gương chiếu hậu xe buýt), độ hiển thị gần như tối đa nên giữ lại toàn bộ để huấn luyện. Không có vật thể nào trong khung hình bị sót nhãn.
- Cần cải thiện kịch bản: Tăng thông số mưa (hiện tại là 42) để thấy rõ hạt mưa rơi; bật hệ thống đèn cho xe buýt khi mô phỏng điều kiện chập tối; điều chỉnh vị trí đặt xe buýt tránh sát mép vỉa hè/cột đèn và bổ sung thêm xe con phía trước cùng các xe chạy tự do gần camera để đạt đúng mật độ của kịch bản S-01. 

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Bối cảnh trời tối, mặt đường có độ bóng nhẹ nhưng vẫn không thấy hạt mưa rơi hay sương mù. Trong khung hình có 1 xe buýt nằm ngang đường (đã bật đèn pha chiếu sáng vào bức tường bên phải), 1 người đi bộ đang băng qua ngay phía trước phần đầu xe (không bị che khuất) và 1 xe con bị khuất phía sau gầm đuôi xe buýt bên trái (thấy ánh đèn hậu đỏ hắt xuống mặt đường). Điểm chưa thật là phần đầu xe buýt đỗ sát mép vỉa hè và bức tường lớn bên phải. So với kịch bản S-01, ảnh vẫn thiếu xe con phía trước và các xe chạy tự do xung quanh nên đường khá trống trải.
- Nhận xét nhãn: Cả bus #1 (vis=0.98) và person #3 (vis=1.00) đều có bounding box và mask ôm rất sát vật thể (bao gồm cả gương chiếu hậu xe buýt), độ hiển thị gần như tối đa nên giữ lại để huấn luyện. Riêng nhãn xe con màu xanh dương nằm khuất sau gầm đuôi xe buýt bên trái chỉ lộ một vệt siêu nhỏ, cần lọc bỏ vì độ hiển thị quá thấp. Không có vật thể nào trong khung hình bị sót nhãn.
- Cần cải thiện kịch bản: Tăng thông số mưa (hiện tại là 42) để thấy rõ hạt mưa rơi; điều chỉnh vị trí đặt xe buýt tránh quá sát tường chắn và mép vỉa hè; bổ sung thêm xe con phía trước cùng các xe chạy tự do gần khu vực camera để đạt đúng mật độ của kịch bản S-01.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất: 
```
Hiệu ứng thời tiết không rõ: Dù kịch bản thiết lập mưa 42 và sương 12 vào lúc chập tối (−8°), hầu hết các ảnh chỉ thấy mặt đường có độ bóng nhẹ, hoàn toàn không thấy hạt mưa rơi hay sương mù rõ rệt.

Xe buýt không bật đèn vào ban đêm: Đa số khung hình xe buýt tắt toàn bộ đèn pha và đèn định vị trong điều kiện trời tối, gây thiếu tự nhiên (chỉ một vài ảnh như 659549ba.png, f49a4e3a.png có bật đèn).

Lỗi vị trí spawn và va chạm vật lý: Xe buýt thường xuyên đỗ chờm lên vỉa hè, kẹt trong đường hầm hẹp hoặc sát tường chắn; nghiêm trọng nhất là lỗi đâm xuyên cây (097fbf54.png) và xuyên trụ bê tông (ba18d40f.png) cần phải loại bỏ khỏi tập huấn luyện. Ngoài ra, các nhãn xe con bị khuất sâu dưới gầm/sau thân xe buýt (visibility rất thấp hoặc bằng 0.00) xuất hiện rải rác ở nhiều ảnh cần được lọc bỏ.
```
- Tình huống còn thiếu: 
```
Thiếu hẳn xe con phía trước và mật độ các phương tiện chạy tự do xung quanh (phần lớn khung hình đường quá trống trải, chỉ có xe buýt và người đi bộ).
```
- Đề xuất kịch bản cho lần chạy sau: 
```
Tăng thông số mưa và sương mù lên mức cao hơn để thể hiện rõ hạt mưa rơi và độ mù trong khung hình.

Bật bắt buộc hệ thống đèn chiếu sáng (đèn pha, đèn hậu) cho toàn bộ phương tiện khi chạy ở thời điểm chập tối (−8°).

Loại trừ các vị trí đường hầm hẹp, đoạn có cột chống hoặc vỉa hè sát tường khi chọn điểm spawn xe buýt; đồng thời bổ sung xe con phía trước và tăng mật độ xe chạy tự do ở khu vực gần camera để khớp với kịch bản S-01.
```
