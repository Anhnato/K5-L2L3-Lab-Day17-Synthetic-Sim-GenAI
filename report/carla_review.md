# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Xe buýt chắn ngang đường trước dãy nhà góc bo đỏ. Người đi bộ ở nửa phải, giữa vạch vàng và vạch trắng. Trời tối và mặt đường hắt sáng từng mảng, còn mưa khó nhận ra.
- Nhận xét nhãn: Mask xe buýt bám theo thân, bánh và gương phải. Mask người #3 nằm riêng dù hai box chồng lên nhau khi nhìn từ camera. Box người 42×128 px, `visibility` 100%, đủ rõ để giữ.
- Cần cải thiện kịch bản: Giữ bố cục giao lộ này và thử tăng `precipitation` từ 42 lên 65. So sánh ảnh cùng vị trí để kiểm tra hạt mưa và phản xạ trên vạch sơn.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Tán cây phía trên trái che một phần đuôi và nóc xe buýt. Người đi bộ hiện rõ cạnh bánh trước, gần tường đá bên phải. Đèn đường tạo quầng sáng và phản xạ dưới gầm.
- Nhận xét nhãn: Mask vàng chừa vùng lá cây, phù hợp với `visibility` 93,8% của xe buýt. Box người #3 ôm từ đầu đến bàn chân, `visibility` 100%. Giữ ảnh vì nó có che khuất xe buýt mà người vẫn rõ.
- Cần cải thiện kịch bản: Thử đặt điểm dừng xe buýt cách tán cây thêm khoảng 1,5 m dọc theo đường. Lấy cặp ảnh cùng pha sang đường để có cả xe bị lá che và xe lộ toàn bộ.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Xe buýt nằm ngang một giao lộ rộng có nhiều cột đèn. Người đi bộ ở gần vạch vàng đôi, lọt trong vùng sáng. Nền trời tối nhưng mặt đường khá đều sáng, dấu hiệu mưa yếu và giao lộ vắng.
- Nhận xét nhãn: Box xe buýt 569×240 px phủ từ đuôi tới gương. Mask người #3 tách riêng vùng thân và chân chồng lên hình xe, với `visibility` 99,9%. Các cột đèn và vạch sơn ở ngoài mask.
- Cần cải thiện kịch bản: Giữ góc nhìn giao lộ và lấy ảnh ở ba mốc cùng quỹ đạo, khi người vừa rời lề, chạm vạch vàng đôi và vào làn đối diện. Như vậy bộ ảnh thể hiện được diễn tiến sang đường.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Thân cây bên trái che đuôi xe buýt, người đi bộ còn sát lề cùng phía. Xa bên phải có ô tô đỏ trên đoạn cong với đèn rọi mặt đường. Bố cục có thêm xe nền đúng ý S-01.
- Nhận xét nhãn: Mask xe buýt dừng ở biên thân cây, `visibility` 92,6%. Xe đỏ #16 có box 129×39 px và `visibility` 100%. Người #3 tối hơn nền nhưng hình dáng và bàn chân vẫn khớp mask.
- Cần cải thiện kịch bản: Giữ ô tô đỏ ở đoạn cong và dời mốc lấy ảnh của người đi bộ vào sâu thêm 1–2 m tính từ lề trái. Cặp ảnh sát lề và trong làn sẽ rõ hơn về hành vi băng qua.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe buýt chiếm gần hết chiều ngang vùng giữa ảnh, đầu xe sát bồn hoa và vỉa hè phải. Người đi bộ lớn, gần vạch vàng. Ánh đèn làm nền đường sáng đều nên mưa khó thấy, và khoảng cách xe buýt tới lề trông rất hẹp.
- Nhận xét nhãn: Người #3 có box 46×156 px và mask rõ ở cả hai chân. Nhãn `car #4` chỉ là dải 77×5 px dưới thân xe buýt, với 55 pixel và `visibility` 1,2%. Giữ nhãn gốc để truy vết, loại box này khỏi tập nhận diện thông thường.
- Cần cải thiện kịch bản: Dời vị trí đặt xe buýt ra giữa phần đường khoảng 1 m và thử tăng khoảng cách ban đầu tới camera thêm 2 m. Kiểm tra ở khung sau rằng đầu xe tách khỏi mép vỉa hè và người vẫn đủ lớn.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Phía phải có nhà mái đỏ và lan can, phía trái là đoạn đường cong tối hơn. Xe buýt chắn ngang, người đi bộ ở bên phải tâm ảnh. Mặt đường có vùng hắt sáng nhẹ, mưa và xe lưu thông nền đều khó thấy.
- Nhận xét nhãn: Box người #3 là 44×138 px, `visibility` 100%. Mask đỏ giữ đúng đường viền tay đưa ra và chân, mask vàng tách khỏi bóng dưới xe buýt. Cả hai box đều hữu dụng.
- Cần cải thiện kịch bản: Bố trí một ô tô trên nhánh cong bên trái và lấy thêm khung khi đầu xe đã lộ khỏi đuôi xe buýt. Giữ một khung trước đó để so sánh cảnh có và thiếu tín hiệu giao thông nền.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Xe buýt chắn ngang trước dãy nhà đỏ, người đi bộ ở giữa khung. Bên trái có một ô tô xanh sát biên, dưới gầm xe buýt có thêm dải sáng và phản xạ đỏ trên đường. Cảnh có đủ ba lớp mục tiêu.
- Nhận xét nhãn: Box `car #12` chạm biên trái nhưng phần thân và bánh còn rõ, nên giữ. `car #7` dưới gầm có box 82×18 px và `visibility` 18,3%, phù hợp hơn làm ca khó riêng. Mask người giữ được chân dù sát box #7.
- Cần cải thiện kịch bản: Lấy thêm ảnh khi ô tô xanh đã tiến đủ để toàn thân vào khung. Cho xe phía sau buýt tiến tới pha còn lộ khoảng nửa thân để đối chiếu với dải rất hẹp ở ảnh này.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Cảnh trong hầm có tường gạch sáng bên phải và trụ lớn bên trái. Sàn phản chiếu đèn mạnh, người ở gần vùng tối cạnh trụ nhưng vẫn thấy từ đầu tới chân. Bố cục người và buýt đạt S-01, dấu hiệu mưa ngoài trời khó đánh giá ở đây.
- Nhận xét nhãn: Mask của người #3 tách khỏi bánh xe buýt. `car #2` chỉ lộ 38×9 px ở khe dưới gầm cạnh người, `visibility` 3,1%, khó nhận từ RGB. Lọc box này khỏi tập nhận diện thông thường.
- Cần cải thiện kịch bản: Thêm cặp cảnh trong hầm và tại miệng hầm, lấy mốc camera trước và sau miệng hầm khoảng 5 m. Cho người tiến từ rìa bóng trụ vào vùng đèn để kiểm tra chuyển tiếp ánh sáng.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Xe buýt nằm ngang sát dãy nhà sáng màu có nhiều ô cửa bên phải. Người bước qua gần vạch trắng. Nền trời tối, nhưng đường và mặt tiền phản sáng khá đồng đều nên hiệu ứng mưa yếu.
- Nhận xét nhãn: Mask xe buýt bám mái, bánh và gương trong nền sáng. Box người 43×133 px, `visibility` 100%, có biên chân rõ. Các mảng sáng nhìn xuyên cửa kính thiếu hình dáng của một đối tượng giao thông độc lập.
- Cần cải thiện kịch bản: Chạy thêm một cấu hình xe buýt xiên khoảng 65–75° so với trục làn đường, giữ người băng qua cùng vị trí. So sánh mức che phía đường gần tòa nhà với cấu hình gần vuông góc.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Ở đoạn cong có dải cỏ bên phải, xe buýt chắn ngang và phần đầu tới sát dải cỏ. Người đi bộ ở vùng tối cạnh bánh sau. Mặt đường phản sáng nhẹ, tương phản với một số ảnh hầm sáng mạnh.
- Nhận xét nhãn: Người #3 vẫn có `visibility` 100% và box 45×129 px sát dáng dù quần áo tối. Mask xe buýt bao phần bánh còn thấy và chừa mặt đường phía dưới. Giữ ảnh làm ca tương phản thấp.
- Cần cải thiện kịch bản: Giữ địa điểm đường cong, xoay xe buýt còn khoảng 60° so với hướng làn và kiểm tra điểm đặt bánh trên phần đường. Lấy thêm một lượt người băng từ phía dải cỏ.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Dãy tường gạch, cây lá vàng và cột đèn nằm bên phải. Người đi bộ ở gần giữa làn bên phải, cạnh thân xe buýt. Nhiều mảng loang sáng trên mặt đường gợi ý đường ướt; phần không gian sau xe khá vắng.
- Nhận xét nhãn: Bus #1 có `visibility` 98,9%. Box người #3 hơi hẹp (38×115 px) và vẫn đủ thấy đầu, tay và chân. Mask người tách khỏi dải xanh của thân xe và khỏi vùng phản chiếu dưới chân.
- Cần cải thiện kịch bản: Giữ quỹ đạo người, thử hạ góc mặt trời từ −8° xuống −12° và lấy ảnh ở phía sáng lẫn phía tối của cột đèn. So sánh khả năng thấy người khi đường vẫn ướt.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Xe buýt lớn, đuôi sát phía trái trước dãy nhà nhiều tầng và cửa cuốn. Người đi bộ cạnh bánh sau, ở nửa trái vạch vàng đôi. Vệt bóng trên nhựa đường khá rộng nhưng chưa thấy mưa rõ.
- Nhận xét nhãn: Người #3 có box 52×146 px và `visibility` 100%. Mask đỏ bám chân đứng sát bánh, mask vàng vẫn thể hiện đúng ranh giới phần bánh còn thấy. Không thấy ô tô con tách biệt để gán thêm.
- Cần cải thiện kịch bản: Lặp lại bố cục ở khoảng cách camera–xe buýt 10, 12 và 16 m, giữ pha bước của người gần như nhau. Kiểm tra thêm lề trái để tránh lấy tập ảnh chỉ gồm xe buýt kích thước lớn.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Đèn rọi tạo mảng sáng mạnh lên tường đá phải. Phía trái đuôi buýt ló một phần xe có đèn, người đi bộ ở gần giữa hai vạch trắng. Đường ẩm có phản xạ, một phần thân xe chìm trong bóng.
- Nhận xét nhãn: `Car #17` ló bên trái với box 23×29 px, `visibility` 26,5%, còn dấu hiệu nhận dạng nên giữ làm ca che khuất. `Car #2` dưới gầm chỉ 80×6 px và 2,8%, nên lọc khỏi tập nhận diện thường. Mask người và buýt vẫn tách rõ.
- Cần cải thiện kịch bản: Đặt mũi buýt xa tường thêm khoảng 1 m để giảm vùng chói ở sát đầu xe. Lấy thêm khung khi xe #17 lộ khoảng nửa thân và còn thấy người đang băng qua.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Người đi bộ ở gần giữa làn bên trái, xe buýt cắt ngang đầu làn. Xe đỏ lộ rõ bên phải và bị mép ảnh cắt; đèn xe tạo dải sáng chéo trên đường. Cảnh có cả xe lưu thông cạnh tình huống chính.
- Nhận xét nhãn: Box `car #14` rộng 181 px và chạm biên phải; mask bám phần ô tô đỏ còn trong khung. Người #3 có box 48×140 px và mask bám sát chân. Giữ ảnh để có mẫu xe cắt biên.
- Cần cải thiện kịch bản: Thêm một mốc chụp khi xe đỏ còn ở trọn trong ảnh và một mốc sớm hơn trước khi nó vào biên phải. So sánh ảnh cắt biên với ảnh toàn thân trong cùng điều kiện đèn.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Xe buýt nằm ngang giữa vỉa hè trái và tường đá phải. Người đi bộ rất gần bánh trước phía phải nhưng vẫn nhìn rõ dáng. Có vệt đèn trên đường ẩm, còn bối cảnh khá ít đối tượng khác.
- Nhận xét nhãn: Box người #3 chồng phần lớn lên box xe buýt theo hình chiếu. Mask tách người rõ khỏi bánh và thân xe. `Visibility` của người 99,9%, đủ rõ để giữ làm mẫu nhìn thấy gần trọn.
- Cần cải thiện kịch bản: Cho thêm người phụ đi từ sau mũi buýt ra phía lề phải. Lấy ảnh khi người phụ còn bị che nhiều và khi đã lộ khoảng nửa thân, giữ người chính ở gần vị trí hiện tại để so sánh.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Ngoài người đi trước bánh buýt, bên phải có người áo xanh đứng trên vỉa hè cạnh bụi cây được chiếu sáng. Người thứ hai đứng cách sự kiện chính một khoảng rõ ràng. Đường bóng dưới đèn, dấu mưa trong không khí mờ.
- Nhận xét nhãn: Hai mask người độc lập. #3 có box 48×145 px và #7 có box 53×187 px; cả hai có `visibility` từ 99,9%. Box #7 bao đủ giày, màu đỏ của mask dừng trước vùng bụi và vật thể vỉa hè.
- Cần cải thiện kịch bản: Giữ một lượt người áo xanh ở vỉa hè, rồi cho họ bắt đầu đi dọc lề ở lượt khác. Ghi lại quỹ đạo để phân biệt người đang băng qua và người đi song song với đường.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Xe buýt chắn ngang trước hàng rào gạch, người đã ở phía trái vạch vàng đôi và gần bánh sau. Đường có mảng sáng xám bên trái. Mái xe xiên theo góc nhìn, khoảng dưới bánh ở một số điểm cho cảm giác tiếp xúc mặt đường chưa tự nhiên.
- Nhận xét nhãn: Xe buýt có `visibility` 98,4%. Box người 53×148 px bao cả bước chân và mask bám vùng thân còn thấy cạnh bánh. Vùng đường loang sáng dưới bánh nằm ngoài nhãn.
- Cần cải thiện kịch bản: Thử đặt buýt trên đoạn đường phẳng hơn và kiểm tra cao độ đặt xe để cả hai bánh nhìn thấy tiếp xúc với mặt đường. Giữ góc camera chuẩn và so sánh lại bóng tiếp xúc.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Xe buýt chiếm phần lớn vùng giữa ảnh, có hàng rào trắng và cây sáng bên phải. Người đi bộ sải chân sát vạch phân làn, cạnh mũi tên rẽ trên đường có phản xạ đèn. Cảnh trống ngoài hai nhân vật chính.
- Nhận xét nhãn: Box bus 726×292 px và box người 52×163 px đều đủ lớn. Mask đỏ bám dáng người tới bàn chân; mũi tên trắng và phản xạ phía trước ở ngoài mask. Giữ cả hai nhãn.
- Cần cải thiện kịch bản: Lấy thêm lượt buýt đỗ gần lề phải, xoay khoảng 30–45° so với trục làn. Đưa điểm bắt đầu băng qua của người tới vị trí vạch mũi tên để có bố cục khác với buýt đóng ngang toàn đường.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ở giao lộ có đèn tín hiệu đỏ và các dãy nhà hai bên. Vệt phản chiếu nằm gần vạch ngang, xe buýt chắn qua giữa giao lộ. Người chính hiện nghiêng, dáng khá hẹp và khó suy ra hướng di chuyển từ riêng khung này.
- Nhận xét nhãn: Box của #3 chỉ rộng 27 px nhưng cao 126 px, `visibility` 100%, khớp dáng nhìn nghiêng. Mask giữ riêng phần thân và hai chân, còn vùng phản xạ dưới xe vẫn thuộc nền.
- Cần cải thiện kịch bản: Lấy các khung theo thời gian từ lúc người bước vào vạch ngang tới khi ra khỏi làn. Thu thêm lượt qua giao lộ theo hướng ngược lại để thay đổi hình chiếu của người.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Dầm cầu và ánh đèn vàng hiện rõ phía trên buýt. Có trụ tròn sát mũi xe bên phải, người ở trước bánh phía đó. Các vùng ướt sáng rõ dưới nhịp cầu trong khi phía xung quanh tối hơn.
- Nhận xét nhãn: Bus #1 vẫn có `visibility` 98,6%, mask vàng bám phần thân cạnh trụ. Box người #3 là 41×128 px; mask tách rõ người, bánh xe và mặt đường phản sáng. Không thấy xe con đủ rõ ở phần nền.
- Cần cải thiện kịch bản: Thu một đoạn ảnh liên tiếp khi camera đi từ vùng sáng dưới dầm sang phía bóng trụ. Đặt đường đi của người gần chân trụ hơn ở lượt thứ hai để có ví dụ chuyển từ sáng sang tối.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Ô tô sẫm màu nhô ra bên trái đuôi buýt, hai đèn pha hắt xuống mặt đường. Người đi bộ ở nửa trái, trước đoạn xe buýt sát vạch vàng. Ánh sáng có hướng và ba lớp đều xuất hiện.
- Nhận xét nhãn: `Car #4` vẫn nhận diện được qua đầu xe và đèn dù `visibility` 58%, nên giữ box 129×77 px. `Car #2` cạnh người chỉ còn 6×2 px (9 pixel), nên lọc. Mask người #3 bám đúng biên chân cạnh bánh.
- Cần cải thiện kịch bản: Lấy thêm khung khi ô tô bên trái lộ từ 80% trở lên theo mask. Thu cả lượt đèn chiếu gần và lượt ánh đèn mạnh hướng về camera để so sánh ảnh hưởng tới người đi bộ.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Trụ hầm rất lớn ở bên trái che phần đuôi buýt. Tường gạch bên phải được chiếu sáng, người đi bộ còn thấy rõ ở cạnh bánh trước. Sàn hắt sáng nhẹ, phần trụ và khoảng phía sau trụ rất tối.
- Nhận xét nhãn: Xe buýt còn `visibility` 86,2%; mask vàng dừng đúng theo biên trụ. Người #3 đạt 100%, box giữ đủ hai chân. Đây là ca che buýt kết hợp nền tối cho người.
- Cần cải thiện kịch bản: Dịch điểm bắt đầu của người khoảng 1,5 m về phía trụ và lấy một chuỗi khi họ bước ra. Chọn thêm lúc trụ thật sự che một phần tay hoặc chân để có mặt nạ người bị che.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Dầm màu vàng, ghế và hàng cây ở trái, cửa màu xanh lam bên phải tạo nền sáng. Người đi bộ ở gần giữa đường trước thân buýt. Dấu hiệu chập tối có ở nền, còn nhân vật chính sáng khá đều.
- Nhận xét nhãn: Box xe buýt 683×282 px bao cả gương và bánh. Người #3 có box 49×153 px và mask ôm dáng trong vùng sáng, không loang sang mặt đường. Cả hai là mẫu dễ nhận diện.
- Cần cải thiện kịch bản: Giữ điểm camera dưới dầm và thay người chính qua vài bộ trang phục sáng, tối và vóc dáng khác nhau. Lặp đúng một pha bước để đo tác động của tương phản quần áo.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Trụ giữa hầm tách xe buýt thành hai phần nhìn thấy. Dáng người tối sát chân trụ, gần như hòa với nền nếu xem ảnh nhỏ. Dãy đèn bên phải và mặt đường bóng làm chênh sáng trong ảnh rõ rệt.
- Nhận xét nhãn: Mask buýt có hai mảng tách, `visibility` 66%; box chung bao cả khoảng trống do trụ che. Người #3 có `visibility` 100% và box 53×150 px, dù mắt khó nhận vì bóng tối. Giữ cả hai làm mẫu khó.
- Cần cải thiện kịch bản: Giữ trụ ở giữa khung và lấy thêm ảnh sau khi người tiến 1–2 m vào vùng đèn. Dùng hai ảnh để phân biệt giảm tương phản trong bóng với che khuất hình học.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Xe buýt chắn ngang ngay sau vạch sang đường. Người đi bộ sát mép vạch ở nửa phải ảnh. Ảnh ngoài trời khá tối và có vệt đèn trên nhựa đường, một phần ô tô đỏ lộ phía phải buýt. Đây là bố cục hợp với tình huống đêm mưa hơn các khung sáng đều.
- Nhận xét nhãn: Mask người #3 theo đúng dáng tối tới bàn chân. `Car #6` lộ một phần thân và bánh, box 57×36 px và `visibility` 45,7%, nên giữ. `Car #2` còn box 3×3 px với 7 pixel, nên lọc.
- Cần cải thiện kịch bản: Giữ vạch sang đường và thử hai mức mưa 42 và 70 với cùng vị trí xe. Lấy thêm khung có đèn xe đỏ rọi gần vạch để kiểm tra biên người trên nền đường ướt.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Dầm cầu vàng chạy sâu về trái, mặt đường có các vệt loang sáng dọc vạch vàng đôi. Người đi bộ rõ ở gần giữa, xe buýt lớn phủ ngang đường. Điểm xe ở xa phía trái gần như chìm vào nền dưới dầm.
- Nhận xét nhãn: `Car #4` có `visibility` 100% nhưng chỉ 9×4 px (27 pixel), quá nhỏ để nhận dạng ổn định. Giữ nhãn gốc và lọc box khỏi tập nhận diện thường. Hai mask người và buýt bám rõ thân, chân và bánh.
- Cần cải thiện kịch bản: Thêm mốc chụp khi ô tô ở nhánh dưới cầu đã đến đủ gần để cạnh ngắn của box đạt khoảng 20 px. Lưu cả mốc ở xa để đánh giá riêng kích thước vật thể.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Mảng tường tối lớn bên trái khuất một phần xe buýt. Người đi bộ gần mép tường, trông như bóng đen cạnh bánh; mặt đường sẫm chỉ hắt ánh sáng cục bộ. Đây là ca nhận diện người khó vì tương phản thấp.
- Nhận xét nhãn: Mask vàng dừng theo biên tường, `visibility` của buýt 79,7%. Mask #3 có box 29×131 px và `visibility` 100%; dáng người tối trên RGB vẫn khớp vị trí mask đỏ. Giữ ảnh vì giá trị của điều kiện ánh sáng khó.
- Cần cải thiện kịch bản: Thay điểm lấy mẫu khi người còn ở sau mép tường, vừa ló và đã bước hẳn ra vùng có đèn. Dùng mask để kiểm tra mức che người ở ba mốc và lưu thêm ảnh sáng hơn ở cùng vị trí.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Người chính bước gần mũi buýt. Người thứ hai đứng xa hơn bên phải, cạnh mặt tiền tối. Xe buýt phủ hai làn và mặt đường sáng bóng, hai người đều hiện rõ nên chưa thấy pha người phụ khuất sau xe như S-01 gợi ý.
- Nhận xét nhãn: Mask #3 cao 152 px và mask #29 cao 92 px, đều tách riêng. Box #29 ở gần mép phải nhưng vẫn nằm trọn trong khung, `visibility` 99,9%, nên giữ. Không thấy xe con tách biệt trong vùng đường còn lộ.
- Cần cải thiện kịch bản: Cho người thứ hai bắt đầu ở sau mũi buýt và băng theo hướng đối diện người chính. Thêm ảnh lúc cơ thể vừa ló một phần và lúc hai người cùng xuất hiện.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Xe buýt chắn ngang cạnh cột trắng ở phải; có cây và đèn tín hiệu ở trái. Người đi bộ ở trước bánh sau, tương phản vừa với thân xe. Ánh sáng phản chiếu theo vạch làn, nền phía sau khá thoáng.
- Nhận xét nhãn: Box người 40×131 px bao sát dáng, `visibility` 100%. Mask buýt bám viền đầu xe và gương; phần cột trắng và hai đốm sáng trên đường nằm ngoài mask. Giữ làm mẫu có phản xạ gần xe.
- Cần cải thiện kịch bản: Dịch camera ngang khoảng 1 m ở lượt phụ để cột trắng đi vào vùng đầu xe trong hình chiếu. Giữ mốc camera ban đầu làm ảnh đối chiếu hiệu ứng che khuất do cột.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Buýt trông nhỏ hơn phần lớn khung hình, mũi sát tường đá sáng gắt. Người đi bộ ở nửa phải trước bánh trước, còn phía trái dưới xe có một vệt tối mỏng. Mặt đường hắt sáng nhưng hạt mưa khó thấy.
- Nhận xét nhãn: `Car #2` dưới thân xe chỉ có box 81×11 px và `visibility` 9,4%, dễ lẫn với bóng gầm trên RGB. Lọc box này khỏi tập nhận diện thường. Mask người #3 và xe buýt vẫn bám đúng các phần nhìn thấy.
- Cần cải thiện kịch bản: Dời vị trí lấy ảnh theo phương ngang để nhìn được thêm thân ô tô sau buýt, rồi chọn khung khi phần xe lộ cao ít nhất khoảng 20 px. Giữ mốc gốc làm ca che nặng.

## Tổng kết cả lô

Đối soát cả 30 ảnh cho thấy 76 box khớp biên pixel của mask instance (30 `bus`, 32 `person`, 14 `car`). Mã lớp và số pixel nhìn thấy đều khớp giữa `objects.json` và các PNG nhãn. Trong ảnh 24 và 27, người chính đạt `visibility` 100% theo mask nhưng vẫn khó nhận ra trên RGB do bóng tối.

- 3 vấn đề lặp lại nhiều nhất:
  1. **Dấu hiệu mưa yếu.** Nhiều ảnh có mặt đường loang sáng và nền trời tối. Hạt mưa thường khó nhận ra, nhất là ở các khung được đèn rọi đều, như 09, 12 và 23. Các ảnh 08, 22 và 24 trong hầm phù hợp để xét mặt đường và ánh sáng trong hầm.
  2. **Pha sang đường và góc đặt xe ít biến thiên.** Cả 30 ảnh đều có buýt ngang đường và người #3 nhìn thấy gần như toàn bộ (`visibility` 99,9–100%). Chỉ ảnh 16 và 28 có người thứ hai nhìn thấy rõ. Các ảnh 22, 24 và 27 cho thấy cột hoặc tường che xe buýt, trong khi mức che người chính vẫn rất thấp.
  3. **Xe con ít và nhiều box quá nhỏ.** Chỉ 10/30 ảnh có xe con với box nhìn thấy; 8/14 box xe con có ít nhất một cạnh dưới 20 px. Có cả xe bị che nặng (ảnh 05, 21, 25) và xe ở xa còn đủ hình học nhưng chiếm rất ít pixel (ảnh 26). Các xe như #12 ở ảnh 07 và #14 ở ảnh 14 là mẫu cắt biên còn đủ đặc trưng để giữ.
- Tình huống còn thiếu: Cần thêm chuỗi người vừa ló sau đầu hoặc đuôi buýt, người bị che một phần, nhiều vóc dáng và trang phục, tuần tự bước xuống lề–qua làn, xe buýt đỗ sát lề, giao thông hai chiều và mưa đêm có hạt mưa hoặc phản xạ đèn pha dễ thấy. Ưu tiên các khung nhiều người cùng xuất hiện và xe con còn đủ lớn để nhận diện.
- Đề xuất kịch bản cho lần chạy sau: Giữ S-01 làm mốc (mặt trời −8°, mưa 42, khoảng cách buýt 10–12 m). Bổ sung hai mức mưa 65 và 80, thay đổi `wetness` cùng `precipitation_deposits`, rồi kiểm tra RGB ở đoạn đường thoáng, giao lộ và miệng hầm. Trong từng lượt, lấy chuỗi lúc người còn bị che, lộ một phần và nhìn thấy trọn; thử buýt gần vuông góc, buýt xiên và buýt đỗ sát lề. Có thể đổi seed và vị trí camera để tăng độ đa dạng. Báo cáo riêng số ảnh có đủ ba lớp và phân bố kích thước box. Giữ nhãn gốc, đồng thời đánh dấu các box xe có cạnh dưới 20 px để đánh giá riêng hoặc lọc khỏi tập huấn luyện thông thường.
