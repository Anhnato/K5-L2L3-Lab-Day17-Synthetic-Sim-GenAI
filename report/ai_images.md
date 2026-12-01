# Ảnh sinh bằng AI

## Model và cách chạy

Dùng Stable Diffusion v1.5 (`stable-diffusion-v1-5/stable-diffusion-v1-5`) qua `StableDiffusionPipeline` của Hugging Face Diffusers và PyTorch. Mỗi ảnh có kích thước **768 × 432 px** và dùng 50 bước suy luận. [Notebook ban đầu](../run.ipynb) chạy trên CPU với `float32`. [Notebook chạy tiếp](../run-resume.ipynb) dùng RTX 3050 Laptop GPU với `float16`, giữ 13 ảnh đã lưu và tạo 12 ảnh còn thiếu. Hai notebook dùng cùng năm prompt và không đặt seed cố định.

## Prompt và số ảnh giữ lại

| Nhóm | Prompt đã dùng | Số ảnh giữ |
| --- | --- | ---: |
| G1 | `dashcam photo, Vietnamese residential street, child stepping out from behind a parked bus` | 5 |
| G2 | `dashcam photo, Hanoi street at night, heavy rain, pedestrian crossing, wet road reflections` | 5 |
| G3 | `dashcam photo, narrow Vietnamese alley, parked cars, people walking, daytime` | 5 |
| G4 | `dashcam photo, Vietnamese road in dense fog, bus and cars ahead, person on roadside` | 5 |
| G5 | `dashcam photo, crowded Vietnamese city street at rush hour, buses, cars, pedestrians` | 5 |

Có **ít nhất 28 ảnh được sinh và lưu** qua các lượt chạy. Bộ hiện tại giữ **25 ảnh**. Ba bản cũ của `g1_00.png` đến `g1_02.png` bị ghi đè khi chạy lại. Nhật ký không ghi nhận lượt loại ảnh riêng theo chất lượng. [Thư mục ảnh](../ai_images/)

Tệp XML có mục tương ứng cho cả 25 ảnh. Trong đó, 19 ảnh có box, với **80 box `car`**, **13 box `person`** và **0 box `bus`**. Sáu ảnh có mục XML nhưng chưa có box. Các số này phản ánh nhãn hiện có. [Nhãn XML](../ai_images/boxes.xml)

## Lỗi thường gặp

- **Thiếu đối tượng hoặc hành động trong prompt.** Ở G1, trẻ em và xe có thể cùng xuất hiện nhưng vị trí của trẻ không thể hiện rõ pha vừa ló sau xe đỗ. G4 thể hiện sương mù rõ, song có ảnh đường gần như trống và khó thấy người bên lề. [G1 – trẻ và xe ở hai phía đường](../ai_images/g1_02.png), [G4 – đường trong sương](../ai_images/g4_03.png)
- **Góc máy lệch và đối tượng khó nhận diện.** G2 thường cho góc sát mặt đường, đèn nhòe và phản xạ chiếm nhiều diện tích. Hạt mưa và đường ướt hiện rõ ở một số ảnh, nhưng không thấy rõ người băng qua. Một số ảnh G5 lại nhìn từ trên cao, lệch góc camera gắn trên xe. [G2 – mưa đêm](../ai_images/g2_04.png), [G5 – góc nhìn từ trên cao](../ai_images/g5_04.png)
- **Biến dạng và chi tiết giả.** Một số xe ở G5 có đầu hoặc thân méo, dễ lẫn với xe bên cạnh khi cảnh đông. G1 có ảnh xuất hiện cụm ký tự giả ở góc ảnh. [G5 – xe biến dạng ở tiền cảnh](../ai_images/g5_02.png), [G1 – ký tự ở góc phải dưới](../ai_images/g1_02.png)

## So sánh với CARLA

- **Ảnh AI bổ sung bối cảnh và điều kiện nhìn.** G3 có ngõ hẹp, nhà sát đường và xe máy. G5 thể hiện mật độ giao thông cao. G2 có hạt mưa và phản xạ đèn màu nổi bật hơn trong nhiều ảnh CARLA đã rà. [Ngõ hẹp G3](../ai_images/g3_03.png), [Giờ tan tầm G5](../ai_images/g5_01.png), [Mưa đêm G2](../ai_images/g2_04.png)
- **CARLA kiểm soát kịch bản và nhãn tốt hơn.** Trong lô S-01, camera gắn trên xe cho góc nhìn nhất quán, xe buýt và người sang đường xuất hiện rõ. Mask theo từng đối tượng và số liệu phần nhìn thấy hỗ trợ kiểm tra box khi hai đối tượng chồng lên nhau. Ảnh AI khó giữ đồng thời góc máy, vị trí người và hình dạng xe. Box được gán thủ công theo phần nhìn thấy, và lô này còn thiếu nhãn `bus`. [Ảnh S-01](../data/class_pack/road/qc/rgb/0043cbf5.png), [Báo cáo CARLA](carla_review.md)
