# Ảnh sinh bằng AI

## Model / công cụ

Bộ ảnh được tạo bằng hai công cụ, trong đó Gemini là nguồn chính:

- **Gemini** (giao diện chat, tạo ảnh từ mô tả văn bản) – [ghi tên/phiên bản model hiển thị trong giao diện]. Mỗi prompt được viết thành câu mô tả hoàn chỉnh, kèm yêu cầu góc nhìn dashcam và tỷ lệ 16:9.
- **Stable Diffusion v1.5** (`stable-diffusion-v1-5/stable-diffusion-v1-5`), chạy bằng thư viện `diffusers` trên Google Colab (GPU T4, float16), kích thước ảnh 768×432, mỗi prompt sinh một ảnh, có dùng negative prompt `cartoon, illustration, deformed, extra limbs, blurry faces, text, watermark`.

Stable Diffusion được dùng trước, nhưng ảnh sinh ra thiếu chân thực và hay bị biến dạng người, xe. Vì vậy phần lớn ảnh giữ lại được tạo bằng Gemini.

## Prompt đã dùng

### A. Prompt dùng với Stable Diffusion v1.5

**G1: Trẻ em xuất hiện từ sau xe buýt đang đỗ**
1. dashcam photo, Vietnamese residential street, child stepping out from behind a parked bus, daytime, overcast
2. dashcam photo, Hanoi suburb street, small child in school uniform running out from behind a parked coach bus, afternoon
3. dashcam photo, Vietnamese street near a school, kid with backpack emerging from behind a stopped city bus, motorbikes parked on sidewalk
4. dashcam photo, narrow Vietnamese road, young child half visible beside the front of a parked yellow school bus, morning light
5. dashcam photo, Ho Chi Minh City side street, child stepping onto the road from behind a parked minibus, cars parked along the curb
6. dashcam photo, Vietnamese residential area, two children crossing behind a parked bus, partially hidden by the bus body, sunny day

**G2: Đêm mưa, người băng qua đường**
1. dashcam photo, Hanoi street at night, heavy rain, pedestrian crossing, wet road reflections
2. dashcam photo, Vietnamese city road at night, pedestrian with a raincoat crossing, streetlights reflecting on wet asphalt
3. dashcam photo, Hanoi night rain, person holding an umbrella crossing in front of the car, blurry headlights of oncoming traffic
4. dashcam photo, rainy night in Vietnam, pedestrian in a poncho crossing near a parked bus, wet road, windshield raindrops
5. dashcam photo, Ho Chi Minh City at night, downpour, pedestrian running across the road, motorbikes with headlights, puddles
6. dashcam photo, Vietnamese highway edge at night, light rain, person walking across the road, dim lighting, reflections on the road

**G3: Ngõ hẹp ban ngày, nhiều người và xe đỗ**
1. dashcam photo, narrow Vietnamese alley, parked cars, people walking, daytime
2. dashcam photo, Hanoi old quarter alley, parked cars on both sides, pedestrians walking in the middle of the lane, daytime
3. dashcam photo, narrow residential alley in Vietnam, parked SUV and van, elderly person and a child walking, sunny
4. dashcam photo, tight Vietnamese lane, delivery truck parked, people standing near shop fronts, power lines overhead, daytime
5. dashcam photo, Ho Chi Minh City alley, parked cars, pedestrians carrying shopping bags, cluttered street stalls, afternoon
6. dashcam photo, Vietnamese village lane, narrow road, parked minibus and cars, group of people walking toward the camera, daytime

**G4: Sương mù hoặc ngược sáng**
1. dashcam photo, Vietnamese road in dense fog, bus and cars ahead, person on roadside
2. dashcam photo, Sa Pa mountain road in thick fog, bus ahead with taillights, pedestrian on the shoulder
3. dashcam photo, Hanoi street at early morning fog, low visibility, cars and a bus ahead, person standing by the road
4. dashcam photo, Vietnamese road facing low sun, strong backlight and lens flare, bus and car silhouettes, pedestrian on the roadside
5. dashcam photo, Vietnamese highway at sunset, sun glare on the windshield, silhouette of a person near the road, cars ahead
6. dashcam photo, misty Vietnamese town road at dawn, soft fog, coach bus in the distance, people walking along the curb

**G5: Giờ tan tầm đông đúc**
1. dashcam photo, crowded Vietnamese city street at rush hour, buses, cars, pedestrians
2. dashcam photo, Hanoi rush hour, heavy traffic jam, city bus and cars in lanes, pedestrians crossing between vehicles, evening
3. dashcam photo, Ho Chi Minh City main road at rush hour, dense traffic, buses and trucks, people waiting at a bus stop
4. dashcam photo, Vietnamese intersection at rush hour, crowded with cars and buses, pedestrians on the crosswalk, late afternoon
5. dashcam photo, busy Hanoi boulevard in the evening, stop-and-go traffic, bus ahead, many pedestrians on the sidewalk, street vendors
6. dashcam photo, Vietnamese city street after work hours, packed traffic, minibus and cars, people crossing in front, golden hour

### B. Prompt dùng với Gemini

**G1: Trẻ em xuất hiện từ sau xe buýt đang đỗ**
1. A realistic dashcam photograph taken from inside a car on a Vietnamese residential street in the daytime under overcast sky. A city bus is parked on the right side of the road, and a small child in a school uniform is just stepping out from behind the bus into the car's lane. Wide-angle windshield view, slightly low quality dashcam look, 16:9.
2. A realistic dashcam image of a narrow Vietnamese road near a school in the morning. A yellow school bus is parked on the left, and a young child is half hidden behind it, about to cross the road. Few other cars, soft morning light. First-person windshield view, 16:9.
3. A realistic dashcam photo of a Ho Chi Minh City side street. A minibus is parked along the curb, cars parked behind it, and a child steps onto the road from behind the minibus. Tropical trees and shop fronts in the background, sunny daytime. Car-mounted camera perspective, 16:9.

**G2: Đêm mưa, người băng qua đường**
1. A realistic dashcam photograph of a Hanoi street at night in heavy rain. A pedestrian is crossing the road in front of the car. Wet asphalt with reflections of streetlights and headlights, raindrops on the windshield. Forward-facing dashcam view, 16:9.
2. A realistic dashcam photo of a Vietnamese city road at night. A pedestrian wearing a raincoat is crossing the street, streetlights reflecting on the wet road surface. Light rain, dark surroundings, shop signs glowing in the background. Car camera perspective, 16:9.
3. A realistic dashcam photograph on a rainy night in Vietnam. A pedestrian in a plastic poncho crosses the road next to a parked bus. Wet pavement, puddles, dim lighting, water droplets on the windshield. Wide-angle dashcam view, 16:9.
4. A realistic dashcam photo of Ho Chi Minh City at night during a downpour. A pedestrian is running across the road, motorbike riders with headlights in the distance, large puddles on the road. Forward-facing car camera view, 16:9.

**G3: Ngõ hẹp ban ngày, nhiều người và xe đỗ**
1. A realistic dashcam photograph of a narrow Vietnamese alley in the daytime. Cars are parked along both sides and several people are walking along the lane. Overhead power lines, houses closely packed together. Forward-facing car camera view, 16:9.
2. A realistic dashcam photo of a Hanoi old quarter alley in the daytime. Parked cars on both sides, pedestrians walking in the middle of the lane, small shops open on the ground floor. Wide-angle dashcam perspective, 16:9.

**G4: Sương mù hoặc ngược sáng**
1. A realistic dashcam photograph of a Vietnamese road in dense fog. A bus and several cars are visible ahead with their taillights on, and a person stands on the roadside. Very low visibility, muted colors. Forward-facing dashcam view, 16:9.
2. A realistic dashcam image of a Hanoi street in early morning fog. Cars and a city bus are visible ahead in the haze, and a person stands by the road. Soft diffused light, low contrast. Windshield view, 16:9.
3. A realistic dashcam photo of a Sa Pa mountain road in thick fog. A bus is ahead with red taillights glowing, and a pedestrian walks on the road shoulder. Winding road, damp asphalt. Car camera perspective, 16:9.
4. A realistic dashcam photo of a Vietnamese highway at sunset. Intense sun glare ahead, a person near the road shown as a dark silhouette, cars driving in front. Orange sky, dusty windshield. Car-mounted camera view, 16:9.

**G5: Giờ tan tầm đông đúc**
1. A realistic dashcam photograph of a crowded Vietnamese city street at rush hour. Buses, cars and many pedestrians are visible, dense traffic filling the road. Forward-facing car camera view, 16:9.
2. A realistic dashcam photo of Hanoi at rush hour in the evening. Heavy traffic jam with a city bus and cars in the lanes, pedestrians crossing between the vehicles. Wide-angle windshield view, 16:9.
3. A realistic dashcam image of a main road in Ho Chi Minh City at rush hour. Dense traffic with buses and trucks, people waiting at a bus stop on the sidewalk. Car-mounted camera perspective, 16:9.
4. A realistic dashcam photo of a Vietnamese city street after work hours in golden hour light. Packed traffic with a minibus and cars, people crossing in front of the car, street vendors on the sidewalk. First-person windshield view, 16:9.

## Số lượng ảnh

- Số ảnh sinh ra: 43
- Số ảnh loại bỏ: 22
- Số ảnh giữ lại: 21

| Nhóm | Kịch bản | Số ảnh giữ lại |
|---|---|---|
| G1 | Trẻ em xuất hiện từ sau xe buýt đang đỗ | 5 |
| G2 | Đêm mưa, người băng qua đường | 4 |
| G3 | Ngõ hẹp ban ngày, nhiều người và xe đỗ | 4 |
| G4 | Sương mù hoặc ngược sáng | 4 |
| G5 | Giờ tan tầm đông đúc | 4 |
| **Tổng** | | **21** |

<!-- TODO: G5 mới có 3 ảnh, đề yêu cầu mỗi nhóm tối thiểu 4 ảnh. Bổ sung ảnh, gán nhãn và cập nhật bảng này. -->

Tiêu chí loại ảnh: người hoặc xe bị biến dạng (thừa hoặc thiếu chi, mặt méo, xe dính vào nhau); không đúng góc nhìn camera trên xe; nội dung không khớp kịch bản của nhóm; ảnh quá mờ hoặc quá tối khiến không thể xác định ranh giới vật thể để gán nhãn.

## Lỗi thường gặp ở ảnh AI

- Hình dạng người và phương tiện đôi khi sai: thừa hoặc thiếu chi, bánh xe và thân xe méo, các xe dính vào nhau.
- Chữ trên biển hiệu, biển số bị vô nghĩa hoặc sai chính tả.
- Ánh sáng quá đẹp, giống ảnh quảng cáo, chưa giống chất lượng ảnh của camera hành trình.
- Một số ảnh không đúng góc nhìn dashcam (quá cao hoặc nhìn nghiêng).
- Kích thước và độ phân giải giữa các ảnh không đồng đều do dùng nhiều công cụ và nhiều lần tạo.
- Chi tiết bối cảnh Việt Nam (xe máy, biển hiệu, kiến trúc) chưa luôn chính xác.

## So với ảnh CARLA, ảnh AI hơn gì và kém gì

**Ảnh AI hơn:**
- Hình ảnh gần với thực tế hơn: ánh sáng, vật liệu, mặt đường ướt, sương mù và chi tiết phố phường tự nhiên hơn.
- Mô tả được bối cảnh Việt Nam (ngõ hẹp, giờ tan tầm, xe máy) và các tình huống mà lô CARLA còn thiếu như trẻ em xuất hiện từ sau xe buýt.
- Tạo nhanh nhiều cảnh khác nhau chỉ bằng thay đổi mô tả.

**Ảnh AI kém:**
- Không có nhãn sẵn, phải gán box thủ công cho từng ảnh.
- Hình dạng vật thể đôi khi sai, nên phải loại một phần ảnh (22/43 ảnh bị loại).
- Khó kiểm soát chính xác từng tham số (vị trí xe buýt, mật độ giao thông, mức mưa) như trong CARLA, và kết quả không lặp lại được.

**Ảnh CARLA hơn:**
- Vị trí, kích thước vật thể và nhãn chính xác tuyệt đối vì lấy trực tiếp từ trình mô phỏng.
- Điều chỉnh được từng tham số kịch bản (thời tiết, mật độ, camera, vị trí vật) và tái lập được bằng seed.

**Ảnh CARLA kém:**
- Hình ảnh còn giả, cảnh lặp lại do chỉ dùng một bản đồ (Town03).