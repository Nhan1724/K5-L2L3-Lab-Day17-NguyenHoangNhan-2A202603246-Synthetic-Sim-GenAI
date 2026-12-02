# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Trời xám tối, không có vệt sáng chân trời nên giống đêm hơn là chập tối (mặt trời −8°). Mặt đường chỉ hơi bóng, không thấy hạt mưa hay vệt nước rõ nên chưa nhận ra mưa 42. Xe buýt đứng ngang đường, người mặc đồ kaki đi trước thân xe, không bị che. Đường trống, không xe nào khác, không người nào khuất sau xe buýt. Đúng ý chính S-01 nhưng thiếu mưa và mật độ.
- Nhận xét nhãn: Box bus [224,73,579×242] ôm sát cả thân và gương, vis 0,99. Box person 42×128, vis 1,0, sát người. Không thấy vật thiếu nhãn. Nhãn tốt, dùng làm mẫu sạch.
- Cần cải thiện kịch bản: Tăng mưa 42 → khoảng 70 và thêm độ ướt mặt đường để thấy rõ mưa. Thêm vài xe nền trong tầm nhìn, vì hiện không có xe nào.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Tối, có đèn đường phía trên bên phải, tường đá lát lục giác bên phải. Mặt đường hơi ướt, có phản chiếu nhẹ. Một cái cây chồng lên nóc xe buýt, trông như mọc xuyên qua thân xe nên rất giả. Người đi bộ đứng sát đầu xe buýt gần bánh trước, chưa băng ra giữa đường. Không có xe nào khác.
- Nhận xét nhãn: Box bus [96,52,659×271] vis 0,94, mask phủ cả vùng cây chồng lên nóc nên có vẻ tính cả cây vào xe buýt. Box person 48×145 sát người. Nên kiểm tra mask bus ở chỗ cây, vì có thể làm lệch vùng huấn luyện.
- Cần cải thiện kịch bản: Đặt lại vị trí xe buýt để không dính cây, cột. Thêm kiểm tra va chạm hoặc chồng vật thể khi spawn. Tăng mưa để thấy rõ hơn.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Giao lộ rộng có đèn đường và nhà cao tầng nền. Trời tối đều, mặt đường hơi ẩm nhưng không thấy hạt mưa. Người đi bộ đi trước bánh trước xe buýt, không bị che. Giao thông trống, không có xe con. Xe buýt đặt ngang đúng kịch bản.
- Nhận xét nhãn: Box bus [133,75,569×240] sát. Box person 40×120 sát, vis 0,999. Không thiếu nhãn rõ ràng. Nhãn ổn.
- Cần cải thiện kịch bản: Thêm ít nhất một xe con phía trước như kịch bản yêu cầu (hiện không thấy). Tăng mưa lên khoảng 70.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Vỉa hè bên trái có cái cây che một phần xe buýt. Người đi bộ đứng giữa gốc cây và xe buýt, bị cây che một phần phía trên. Có một xe đỏ đỗ xa bên phải. Trời tối, đường bóng nhẹ nhưng không có hạt mưa. Đây là một tình huống che khuất khá thật.
- Nhận xét nhãn: Box person 44×123 vis 1,0 nhưng vật thực bị cây che, nên vis có thể hơi cao so với thực tế. Box car #16 [774,227,129×39] vis 1,0 sát xe đỏ, đúng. Box bus vis 0,93 hợp lý vì cây che một phần.
- Cần cải thiện kịch bản: Giữ làm ca che khuất. Nên có thêm các frame người đã ló ra nửa thân khỏi gốc cây/xe buýt. Tăng mưa.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe buýt rất to, chiếm gần hết chiều ngang ảnh (713 px) và bị cắt sát mép trái, cho thấy xe đặt gần hơn nhiều so với 10–12 m. Bánh xe buýt có vẻ lơ lửng so với mặt đường. Người đi bộ đi trước thân xe, không bị che. Có chậu hoa và vỉa hè gạch ở bên phải. Không thấy mưa, đường chỉ hơi bóng.
- Nhận xét nhãn: Box bus [20,25,713×316] vis 0,99, sát nhưng bị cắt sát mép ảnh. Box person 46×156 sát. Có một box car rất mỏng #4 [444,295,77×5] vis 0,012, chỉ là vệt dưới gầm xe buýt, nên lọc (nhỏ hơn 20×20 và gần như bị che hoàn toàn).
- Cần cải thiện kịch bản: Lùi xe buýt ra đúng 10–12 m và đảm bảo bánh chạm đất. Lọc nhãn xe có vis dưới khoảng 0,1.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Giao lộ có nhà dân và tường nền. Trời tối, mặt đường xám khô hơn các ảnh khác, không có hạt mưa hay vũng nước. Xe buýt ngang đường, người đi bộ đi trước thân xe không bị che. Hoàn toàn không có xe nào khác. Phần thân xe buýt hơi mờ.
- Nhận xét nhãn: Box bus [180,69,628×255] vis 0,99 sát. Box person 44×138 sát. Không thiếu nhãn. Nhãn sạch.
- Cần cải thiện kịch bản: Đây là một trong những ảnh khô nhất: cần tăng mưa và độ ướt mặt đường, và thêm xe nền.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Giao lộ nhà gạch đỏ bên phải, xe sedan tối đỗ ở góc trái. Trời tối, mặt đường hơi bóng, không thấy hạt mưa. Người đi bộ đi trước thân xe buýt. Dưới gầm xe buýt thấy thoáng một xe khác sau bánh.
- Nhận xét nhãn: Box car #12 [0,233,207×71] vis 0,94 sát, đúng. Box car #7 [428,283,82×18] vis 0,18 chỉ là phần nhìn thấy dưới gầm xe buýt, cao 18 px nên nên lọc. Box bus và person sát.
- Cần cải thiện kịch bản: Có xe nền thật, tốt. Thêm điều kiện lọc: bỏ box có chiều cao dưới 20 px hoặc vis dưới khoảng 0,2.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Cảnh trong hầm hoặc gầm cầu: tường gạch trắng sáng, trụ bê tông lớn bên trái, đèn trần. Mặt đường ướt, có vũng nước phản chiếu rõ, là ảnh trông giống trời mưa nhất. Tuy nhiên ánh sáng nhân tạo trong hầm nên không còn là chập tối ngoài trời. Người đi bộ đứng ở đầu xe buýt phía trái gần trụ.
- Nhận xét nhãn: Box person 49×138 sát. Box bus [190,68,606×260] sát. Có box car #2 [240,286,38×9] vis 0,03 chỉ là vệt dưới gầm xe buýt, nên lọc.
- Cần cải thiện kịch bản: Hạn chế điểm spawn trong hầm vì sai bối cảnh S-01 (tối ngoài trời). Nếu giữ thì chỉ một số ít ảnh để làm ca ánh sáng khó.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Con đường trước nhà trắng nhiều cửa sổ, tường gạch bên phải. Trời tối, mặt đường hơi ướt và có một ít chói đèn, nhưng không thấy hạt mưa. Người đi bộ đi trước bánh trước xe buýt. Không có xe khác. Cảnh nền khá khác, có thêm đa dạng.
- Nhận xét nhãn: Box bus [107,52,614×275] sát. Box person 43×133 sát. Không có vật thiếu nhãn.
- Cần cải thiện kịch bản: Thêm xe nền và tăng mưa. Có thể dùng làm ví dụ nền đa dạng, giữ cảnh nhà trắng này.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Cảnh khu dân cư có bãi cỏ, cây và nhà gạch ở hậu cảnh. Trời tối, đường hơi bóng, không thấy hạt mưa. Người đi bộ đang ở sát bánh trước xe buýt. Cảnh rất trống, tổng chỉ 5 vật thể, không có xe khác.
- Nhận xét nhãn: Box bus [122,67,604×255] vis 0,98 và person 45×129 sát. Không thiếu nhãn. Nhãn tốt.
- Cần cải thiện kịch bản: Mật độ giao thông quá thấp so với yêu cầu 40 xe: cần spawn thêm xe gần camera.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường rộng, cột đèn và cây khô bên phải, tường gạch. Trời tối, mặt đường hơi bóng, không thấy hạt mưa. Xe buýt có vẻ nằm trên mặt phẳng hơi nâng so với đường (bánh phải lơ lửng). Người đi bộ đi trước thân xe. Chỉ 3 vật thể, đường hoàn toàn trống.
- Nhận xét nhãn: Box bus [157,78,544×239] sát. Box person 38×115 sát, vis 1,0. Nhãn đúng, nhưng cảnh quá đơn điệu.
- Cần cải thiện kịch bản: Thêm xe nền; kiểm tra lại cách đặt xe buýt để bánh chạm mặt đường.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Xe buýt rất gần, bị cắt sát mép trái. Tòa nhà nhiều gara bên phải. Trời tối, đường hơi bóng, không thấy mưa rõ. Người đi bộ bước ra từ sau bánh trước, đang che phần bánh và nằm sát thân xe. Gần như không có xe khác.
- Nhận xét nhãn: Box bus [46,32,680×302] vis 0,98, mép trái gần sát khung. Box person 52×146 sát, chân hơi chạm vùng bánh. Nhãn chính xác.
- Cần cải thiện kịch bản: Lùi xe buýt xa hơn cho đúng 10–12 m. Ảnh người ló ra từ bánh xe này là ca hay, nên có thêm biến thể tương tự.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Đường có tường đá bên phải và đèn chói lớn trên tường, đèn đường bên trên. Trời tối, mặt đường ướt nhẹ. Có xe nền ở phía sau bên trái bus (một phần bị bus che) và một vệt xe dưới gầm bus. Người đi bộ đi trước thân xe buýt.
- Nhận xét nhãn: Box car #17 [222,235,23×29] vis 0,27 là một xe bị bus che và nhỏ hơn 30 px, nên giữ với cờ occluded hoặc lọc tùy ngưỡng. Box car #2 [256,284,80×6] vis 0,03 chỉ là vệt dưới gầm, nên lọc. Person 36×113 và bus sát.
- Cần cải thiện kịch bản: Đặt xe nền ở vị trí nhìn rõ hơn. Chọn ngưỡng lọc theo vis và kích thước để dữ liệu huấn luyện không bị nhiễu.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Xe sedan đỏ đỗ bên phải, tường đá có đèn, cột đèn bên trái. Trời tối, đường hơi bóng, không thấy hạt mưa. Người đi bộ đã đi qua khỏi bánh trước, đang ở khoảng trống trước xe buýt. Ảnh có xe nền thật rõ.
- Nhận xét nhãn: Box car #14 [779,227,181×59] vis 0,97 sát, chạm mép phải ảnh. Box person 48×140 và bus sát. Không thiếu nhãn. Nhãn tốt.
- Cần cải thiện kịch bản: Giữ làm ảnh có xe nền. Tăng mưa; thêm xe phía trước ở gần như kịch bản yêu cầu.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Tường đá bên phải, đường chéo, sáng đều. Mặt đường ướt nhẹ, bóng. Người đi bộ đứng ở đầu xe buýt bên phải, sát bánh trước, chưa băng ra. Chỉ có bus và người trong tầm nhìn dù tổng 43 vật thể (hầu hết ngoài khung hình).
- Nhận xét nhãn: Box bus [175,86,564×230] sát. Box person 38×122 sát, vis 0,999. Không thiếu nhãn.
- Cần cải thiện kịch bản: Tổng đối tượng 43 nhưng trong khung gần như không thấy xe: cần spawn xe gần ego hơn để mật độ có ý nghĩa với camera.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Cảnh có hàng rào, ghế đá, thùng rác ở bên phải. Người đi bộ chính đi trước thân xe buýt. Có thêm người thứ hai (nữ, áo xanh) đứng trên vỉa hè bên phải, nằm hoàn toàn trong tầm nhìn, không khuất sau xe buýt như S-01 mô tả. Mặt đường ướt nhẹ, không thấy hạt mưa. Người thứ hai khác kiểu nhân vật nên đa dạng hơn.
- Nhận xét nhãn: Box person #7 [759,187,53×187] vis 1,0 sát người, đúng. Person #3 48×145 và bus sát. Tất cả nhãn đúng.
- Cần cải thiện kịch bản: Đây là ảnh có người thứ hai nhưng chưa phải khuất sau xe buýt. Cần điều khiển người thứ hai đi sau xe buýt rồi ló ra.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Cảnh khu dân cư có tường gạch bên phải, đèn bên trái. Người đi bộ đi sát bánh trước xe buýt về bên trái, ở gần vị trí vạch vàng. Trời tối, đường ướt nhẹ, không thấy hạt mưa. Chỉ 3 vật thể, đường trống.
- Nhận xét nhãn: Box bus [139,39,656×298] sát. Box person 53×148 sát, vis 1,0. Không thiếu nhãn.
- Cần cải thiện kịch bản: Tăng số xe nền và tăng mưa. Ảnh có xe buýt quá lớn, cần lùi xe xa hơn.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Đường có mũi tên rẽ và hàng rào trắng. Mặt đường ướt rõ hơn, có ánh phản chiếu. Người đi bộ đi trước thân xe, không bị che. Không có xe khác trong khung dù tổng 28 vật thể. Xe buýt rất lớn (726 px), gần camera hơn 10–12 m.
- Nhận xét nhãn: Box bus [102,46,726×292] vis 0,99 sát. Box person 52×163 vis 1,0 sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Lùi xe buýt xa hơn; thêm xe nền gần camera.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Giao lộ có đèn tín hiệu đỏ và nhà gạch nền. Trời tối, mặt đường ướt nhẹ. Người đi bộ đi trước thân xe buýt, dáng người hẹp. Không có xe nào khác, đường trống. Cảnh có nhiều chi tiết nền nên đa dạng.
- Nhận xét nhãn: Box person 27×126 (hẹp vì đi nghiêng) sát vật. Bus [215,80,582×237] sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Giao lộ có đèn đỏ nhưng không có xe dừng: cần thêm xe nền để cảnh hợp lý.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Cảnh dưới cầu vượt với cấu trúc thép và cột bê tông bên phải. Ánh sáng đèn vàng. Người đi bộ đi sát bánh trước xe buýt bên phải. Trời tối, đường ướt nhẹ. Không có xe nào khác. Đa dạng nền tốt nhưng ánh sáng trong gầm cầu.
- Nhận xét nhãn: Box bus [150,63,594×258] sát. Box person 41×128 sát, vis 1,0. Không thiếu nhãn.
- Cần cải thiện kịch bản: Giữ vài ảnh gầm cầu làm ca khó, nhưng thêm xe nền và mưa.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Giao lộ có cột đèn tín hiệu, cầu vượt phía xa. Có xe sedan tối ở góc trái (bị đèn pha chói) và người đi bộ đứng cạnh bánh trước xe buýt. Mặt đường có chói đèn, ướt nhẹ. Xe buýt hơi lệch nhưng vẫn ngang đường.
- Nhận xét nhãn: Box car #4 [49,234,129×77] vis 0,58 sát phần thấy, giữ với cờ occluded. Box car #2 [307,294,6×2] vis 0,001 nên lọc. Person 54×154 và bus sát.
- Cần cải thiện kịch bản: Có ca xe nền, giữ. Lọc các box xe có vis dưới 0,1 để tránh nhãn nhiễu.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Cảnh trong hầm có trụ bê tông lớn bên trái che một phần xe buýt, đèn trần, tường trắng. Ánh sáng nhân tạo, không phải chập tối. Mặt đường ướt nhẹ. Người đi bộ đứng sát bánh trước bên phải. Không có xe khác.
- Nhận xét nhãn: Box bus [230,74,552×249] vis 0,86 hợp lý vì trụ che. Box person 44×137 sát. Không thiếu nhãn. Ảnh có ca bus bị che một phần, tốt.
- Cần cải thiện kịch bản: Giữ làm ví dụ che khuất bởi trụ, nhưng nên có thêm nhiều ảnh ngoài trời hơn.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Cảnh dưới cầu vượt, ghế đá và bụi cây bên trái, tòa nhà gạch đỏ bên phải. Đây là ảnh sáng nhất lô, mặt đường bóng rõ, chủ yếu do đèn. Người đi bộ đi trước thân xe buýt, không bị che. Chỉ 3 vật thể, trống. Không giống đêm mưa.
- Nhận xét nhãn: Box bus [159,51,683×282] sát. Box person 49×153 sát, vis 1,0. Không thiếu nhãn.
- Cần cải thiện kịch bản: Ảnh quá sáng so với chập tối: giảm độ sáng nền hoặc đổi vị trí. Thêm xe nền.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Cảnh trong hầm tối, trụ bê tông lớn che giữa thân xe buýt chia xe thành hai đoạn. Người đi bộ đứng sát chân trụ, rất tối, gần như chìm vào bóng. Đây là ca khó thật sự (che khuất và thiếu sáng). Mặt đường ướt nhẹ.
- Nhận xét nhãn: Box bus [109,59,628×274] vis 0,66, box phủ cả hai đoạn qua trụ nên đúng. Box person 53×150 vis 1,0, sát người dù rất tối. Nhãn tốt cho một ca khó. Có nguy cơ model bỏ sót người trong bóng.
- Cần cải thiện kịch bản: Giữ ảnh này. Thêm vài frame với người ló ra nửa phần khỏi trụ để có các mức che khác nhau.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Rất tối (ảnh tối thứ hai), có vạch qua đường ở phía trước camera. Người đi bộ tối, dễ lẫn nền. Có xe đỏ ở phía sau bên phải bus, bị bus che một phần. Mặt đường tối, ít phản chiếu. Chỉ thấy rất ít ánh sáng.
- Nhận xét nhãn: Box car #6 [664,235,57×36] vis 0,46 sát phần thấy, giữ với cờ occluded. Box car #2 [294,283,3×3] vis 0,002 nên lọc. Person 33×117 sát dù tối.
- Cần cải thiện kịch bản: Giữ làm ca tối. Tăng chút sáng nền để không mất hoàn toàn chi tiết, thêm mưa.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Cảnh dưới cầu vượt có kết cấu thép, nền gạch đỏ bên phải. Mặt đường ướt rõ, có phản chiếu. Người đi bộ đi trước thân xe buýt. Có một xe rất nhỏ ở xa phía trái. Không giống chập tối ngoài trời.
- Nhận xét nhãn: Box car #4 [113,230,9×4] vis 1,0 nhưng chỉ 9×4 px, quá nhỏ nên lọc. Box bus [211,52,654×279] và person 48×146 sát. Không thiếu nhãn rõ.
- Cần cải thiện kịch bản: Lọc box nhỏ hơn 20×20 px. Giảm số cảnh gầm cầu.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Rất tối (ảnh tối nhất lô). Bức tường tối chiếm cả nửa trái ảnh, che phần đầu xe buýt. Người đi bộ đứng sát mép tường, rất tối. Mặt đường ướt có ánh phản chiếu. Đây là ca rất khó về thiếu sáng và che khuất.
- Nhận xét nhãn: Box bus [342,78,492×243] vis 0,80 hợp lý vì tường che. Box person 29×131 sát. Nhãn đúng nhưng rất khó nhận diện bằng mắt; nên giữ làm ca khó và đánh dấu occluded.
- Cần cải thiện kịch bản: Giữ vài ảnh như vậy nhưng không nhiều. Thêm đèn hoặc đổi góc để người vẫn còn thấy được.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Đường rộng, tòa nhà nhiều tầng nền. Người đi bộ chính ở đầu xe buýt phía phải, và có người thứ hai (áo kẻ ô) đứng xa phía phải, không khuất sau xe buýt. Trời tối, mặt đường ướt nhẹ. Không có xe khác.
- Nhận xét nhãn: Box person #29 [904,207,40×92] vis 0,999 sát người ở xa. Person #3 53×152 và bus sát. Tất cả nhãn đúng.
- Cần cải thiện kịch bản: Đây là ảnh thứ hai có người thứ hai, nhưng cũng không khuất. Cần cài kịch bản người đi sau xe buýt.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Giao lộ có đèn tín hiệu, cột đèn ở sát mép phải xe buýt, cây tối bên trái. Trời tối, đường ướt nhẹ. Người đi bộ đi sát bánh trước xe buýt. Có đèn đỏ nhỏ trong cửa sổ xe. Không có xe nào khác.
- Nhận xét nhãn: Box bus [227,75,598×245] sát. Box person 40×131 sát, vis 1,0. Không thiếu nhãn.
- Cần cải thiện kịch bản: Giao lộ có đèn tín hiệu mà không có xe: thêm xe nền. Tăng mưa.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Tường đá bên phải có đèn chói, cột đèn và vỉa hè bên trái. Trời tối, đường ướt nhẹ. Người đi bộ ở đầu xe buýt phía phải. Có xe nền ở phía sau bus bên trái, chỉ thấy phần dưới gầm.
- Nhận xét nhãn: Box car #2 [295,278,81×11] vis 0,09 chỉ là vệt dưới gầm xe buýt, cao 11 px nên lọc. Box bus và person 38×117 sát. Không thiếu nhãn rõ.
- Cần cải thiện kịch bản: Lọc box xe có vis dưới 0,1. Đặt xe nền ở vị trí nhìn rõ.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Mưa không thấy rõ.** Trong 30 ảnh, mình không thấy hạt mưa hay vệt mưa ở ảnh nào. Mặt đường chỉ hơi ướt, bóng nhẹ ở nhiều ảnh (rõ nhất ở ảnh 08, 16, 18, 26, 27), còn một số ảnh gần như khô (03, 06, 10, 11). Yêu cầu là mưa 42 nên lô chưa đạt mục tiêu "đêm mưa". Trời cũng tối đều, giống đêm hơn là chập tối (−8°), và 6 ảnh (08, 20, 22, 23, 24, 26) nằm trong hầm hoặc gầm cầu với đèn nhân tạo, làm lệch bối cảnh S-01.
  2. **Giao thông thưa và cảnh quá trống.** Dù tổng số đối tượng trong file nhãn lên tới 43 ở một số ảnh, hầu hết nằm ngoài khung hình hoặc bị che. Chỉ 4 ảnh (04, 07, 14, 21) có xe con nhìn rõ và không ảnh nào có quá 2 xe thấy được, trong khi yêu cầu tối đa 40 xe. Nhiều ảnh chỉ có 3–8 vật thể (ví dụ 11, 17, 23, 24), toàn bộ chỉ là xe buýt và một người.
  3. **Bố cục lặp, xe buýt quá gần, người đi bộ ít đa dạng.** Xe buýt luôn đặt ngang đường, chiếm 533–726 px (khoảng 55–75% chiều ngang ảnh). Với camera FOV 90° và xe dài khoảng 7,5 m, ước lượng thô cho thấy xe cách chỉ khoảng 5–7 m, gần hơn yêu cầu 10–12 m. Người chính luôn cùng một nhân vật mặc đồ kaki, luôn nằm gần mép dưới xe buýt, luôn vis 1,0. Chỉ 2 ảnh có người thứ hai (16, 28) và cả hai đều đứng thoáng giữa đường, không khuất sau xe buýt. Nền cảnh lặp lại: tường đá lục giác (02, 13, 14, 15, 30), hầm gạch trắng (08, 22, 24), cầu vượt (20, 23, 26).

- Tình huống còn thiếu:
  - Người **khuất hẳn sau xe buýt rồi ló ra** (S-01 nói "ở một số frame" nhưng thực tế gần như không có). Các ca che khuất thật chỉ có ảnh 04 (cây), 24 và 27 (trụ, tường), và 22 (trụ che xe buýt), trong đó chưa ca nào là người bị xe buýt che.
  - Nhiều kiểu người đi bộ: trẻ em, người cao tuổi, người mang vật, nhiều người cùng lúc.
  - Mưa nặng nhìn thấy hạt mưa, mặt đường có vũng nước và phản chiếu đèn xe.
  - Xe nền ở nhiều khoảng cách, xe che người, xe dừng sau xe buýt.
  - Bối cảnh Việt Nam (xe máy, ngõ hẹp) hoàn toàn không có, nên cần phần ảnh AI bù vào.

- Nhãn của lô:
  - Nhãn bus và person nhìn chung sát vật, vis cao, không thấy vật rõ ràng thiếu nhãn.
  - 8 ảnh (05, 07, 08, 13, 21, 25, 26, 30) có box xe quá nhỏ hoặc vis rất thấp (ví dụ 3×3 px vis 0,002 ở ảnh 25, 6×2 px ở ảnh 21, 9×4 px ở ảnh 26) chỉ là vệt dưới gầm xe buýt hoặc xe ở rất xa. Nên lọc box nhỏ hơn 20×20 px hoặc vis dưới khoảng 0,1, và giữ các xe bị che một phần (ví dụ ảnh 21 vis 0,58, ảnh 25 vis 0,46) với cờ occluded.
  - Ảnh 02: mask xe buýt có vẻ phủ cả cái cây chồng lên nóc, cần kiểm tra lại.

- Đề xuất kịch bản cho lần chạy sau:
  - Tăng mưa từ 42 lên khoảng 70, tăng độ ướt và vũng nước mặt đường, giữ sương ở mức 12–20.
  - Mặt trời đặt ngẫu nhiên trong khoảng −3° đến −12° thay vì cố định −8°, và loại các điểm spawn trong hầm hoặc gầm cầu (hoặc giới hạn dưới 10% số ảnh).
  - Đặt xe buýt đúng 10–12 m, lệch góc ±15° so với vuông góc đường và kiểm tra bánh chạm đất, tránh cây hoặc cột chồng lên xe.
  - Dùng nhiều mẫu người đi bộ (kể cả trẻ em), và thêm người thứ hai đi từ sau xe buýt ra với độ trễ ngẫu nhiên 0,5–2 giây để có frame người ló ra nửa thân.
  - Spawn thêm xe trong bán kính khoảng 40 m quanh xe có camera để mỗi ảnh có ít nhất 2–3 xe nhìn thấy, và có xe phía trước như kịch bản yêu cầu.
  - Đổi sang nhiều bản đồ hoặc nhiều seed để giảm lặp nền, và áp bộ lọc nhãn nói trên khi xuất dữ liệu.