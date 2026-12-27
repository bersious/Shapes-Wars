# Hắc Quốc Thủ Thành (Shapes Wars)


<p align="center">
  <a href="https://bersious.io.vn/hqtt">
    <img src="https://img.shields.io/badge/CH%C6%A0I_DEMO_3D_NGAY-bersious.io.vn%2Fhqtt-6d28d9?style=for-the-badge&logo=webgl&logoColor=f6d992" alt="Chơi Demo Bản Remastered 3D" />
  </a>
</p>

## Hắc Quốc Thủ Thành Remastered 3D (Web Demo)

- **Chơi thử ngay tại:** [https://bersious.io.vn/hqtt](https://bersious.io.vn/hqtt)
- **Đồ họa Ultra đa chế độ:** Nổi bật với chế độ **3D ĐẲNG CẤP VŨ TRỤ** (bối cảnh riêng từng ải từ Dung Nham tới Hư Không, đổ bóng hốc **N8AO**, khử răng cưa **SMAA**, ánh sáng **HDR Bloom**, bản đồ **Normal/Roughness 512x512**) cùng tùy chọn bộ lọc **Pixel Hắc Ám (2px / 3px / 4px)** tinh chỉnh tương phản sắc nét.
- **Mô hình & Hoạt ảnh Blender 3D:** Toàn bộ 7 đài phòng thủ, 3 lãnh chúa, 6 binh chủng và 20 vật thể bối cảnh được dựng bằng Blender 4.2.9 LTS kèm hoạt ảnh xương (`Idle`, `Walk`, `Attack`, `Cast`) và xoay nòng ngắm mục tiêu theo thời gian thực.
- **Chiến thuật & UI/UX nâng cấp:** Quân Bạch Quốc chia vai trò tập kích tháp canh, thọc sườn pháo binh và vây hãm thành trì; bộ biểu tượng tháp HUD sắc nét, cơ chế nạp tài nguyên đầy đủ trước mỗi ải và Thư Viện Chiến Trường 3D bố cục chữ T tối ưu trên mọi kích thước màn hình.

### Hình ảnh thực tế bản Remastered 3D (Giao Diện Mới & Chế Độ Ultra 3D)

| Sảnh Chính Mới (Vesper UI & 12 Tranh Nền 2.5D) | Bản Đồ Chiến Dịch 10 Ải & Chế Độ Vô Tận |
| :---: | :---: |
| ![Sảnh Chính Remastered 3D](assets/remastered/01-menu-3d.jpg) | ![Bản Đồ Chiến Dịch 10 Ải](assets/remastered/05-world-map.jpg) |
| **Thư Viện 3D: Nữ Hoàng Thanh Hoa (Đại Điện Thạch Anh)** | **Thư Viện 3D: Đại Bác Sấm Đen Cấp 2 (Hồ Thiên Nga)** |
| ![Thư Viện 3D Nữ Hoàng Thanh Hoa](assets/remastered/06-codex-queen.jpg) | ![Thư Viện 3D Đại Bác Sấm Đen](assets/remastered/04-codex-blender.jpg) |
| **Ultra 3D Nguyên Bản: Ải 8 Dung Nham (N8AO + Bloom)** | **Ultra 3D Nguyên Bản: Ải 10 Bạch Quốc Công Thành** |
| ![Ultra 3D Ải 8 Dung Nham](assets/remastered/02-battle-ultra-3d-volcano.jpg) | ![Ultra 3D Nguyên Bản Ải 10](assets/remastered/03-battle-ultra-3d.jpg) |

<p align="center">
  <a href="https://bersious.io.vn/hqtt"><strong>&raquo; Bấm vào đây để vào trang chơi Demo Remastered 3D (bersious.io.vn/hqtt) &laquo;</strong></a>
</p>

---

## Phiên bản gốc (Python + Pygame)


Một game Tower Defense đậm chất ?, được viết hoàn toàn bằng Python + Pygame.

---

## 🎮 Chơi ngay — Hướng dẫn nhanh

### Cách 1: Chạy file .exe (đơn giản nhất)

1. Vào trang [Releases](https://github.com/bersious/Shapes-Wars/releases) trên GitHub
2. Tải file `ShapesWar.zip` mới nhất về
3. Giải nén (nếu có) và chạy `ShapesWar.exe`
4. Xong! Không cần cài Python hay bất kỳ phần mềm nào khác

### Cách 2: Chạy từ source code (dành cho người có Python)

1. Clone repository:
   ```bash
   git clone https://github.com/bersious/Shapes-Wars.git
   ```
2. Mở terminal trong thư mục vừa tải, chạy:
   ```bash
   pip install pygame
   python main.py
   ```

> **Lưu ý:** Nếu muốn phát video intro/logo, cài thêm OpenCV:
> ```bash
> pip install opencv-python
> ```
> và đặt file `assets/video/logo.mp4` / `intro.mp4` vào thư mục `assets/video/`.

> **⚠️ Windows Defender có thể chặn file .exe!**
> Nếu gặp cảnh báo "Windows protected your PC", hãy bấm **"More info"** → **"Run anyway"** để chạy game. File hoàn toàn an toàn, chỉ là chưa có chứng chỉ trả phí nên Defender sẽ cảnh báo.

---

## 📸 Screenshots

| | |
|:--:|:--:|
| ![Menu](assets/demo/01-menu.png) | ![Gameplay](assets/demo/02-gameplay.png) |
| *Menu chính* | *Ending* |
| ![Battle](assets/demo/03-battle.png) | ![Tower Select](assets/demo/04-tower-select.png) |
| *Gameplay* | *Characters* |
| ![Wave Preview](assets/demo/05-wave-preview.png) | ![Victory](assets/demo/06-victory.png) |
| *Story* | *Outro* |

<p align="center">
  <img src="assets/demo/07-chon-phe.jpg" alt="Chọn màu da cho phe của bạn" width="600" />
</p>

---

## Giới thiệu

**Hắc Quốc Thủ Thành** là tựa game Tower Defense chiến thuật kết hợp cấu trúc dữ liệu và giải thuật (DSA), được xây dựng hoàn toàn bằng Python và Pygame. Người chơi vào vai người chỉ huy phòng thủ của Hắc Quốc, bố trí và nâng cấp hệ thống tháp phòng tuyến đa dạng để ngăn chặn các đợt tiến công dồn dập từ quân đoàn xâm lược.

### Bối cảnh & Cốt truyện

Trò chơi lấy cảm hứng từ bối cảnh khoa học viễn tưởng giả tưởng tại Thế giới Hình Khối. Khi hòa ước bị phá vỡ và chiến tranh bùng nổ, Hắc Quốc phải vận dụng tối đa chiến thuật phòng ngự, địa hình chiến trường và tài nguyên hạn hẹp để bảo vệ thành trì trước sức ép tấn công áp đảo.

---

## Tính năng chính

- **8 level campaign** với cốt truyện riêng cho từng màn chơi
- **6 loại tháp phòng thủ** (Ballista, Phalanx, Ignis, Kronos, Ares, Hephaestus, Thanatos) với đặc điểm và chiến thuật riêng
- **6 loại quái vật** (Lurker, Drifter, Brute, Phantom, Ravager, Titan) với sức mạnh tăng dần
- **Hệ thống thùng tiến độ (LinkedList)** — thùng nâng cấp tháp, mở khóa khi chơi đủ số wave
- **Crossfade nhạc nền** — 2 track xen kẽ mượt mà trong gameplay
- **Crossfade đồ họa** giữa các màn chơi
- **Video intro/logo** (nếu có OpenCV)
- **Lưu tiến độ** tự động giữa các lần chơi
- **Tutorial level 0** hướng dẫn người chơi mới

---

## Cấu trúc dữ liệu & giải thuật

| File | Mô tả |
|------|-------|
| `main.py` | Game loop, đồ họa, UI, âm thanh, gameplay chính |
| `entities.py` | Tháp, quái, base, registry, cấu hình sóng |
| `algorithms.py` | BFS tìm đường, đệ quy tính lại đường khi grid thay đổi |
| `data_structures.py` | `LinkedList` (thùng tiến độ), `Queue` (hàng đợi sóng), `PriorityQueue` |

### Giải thuật nổi bật
- **BFS** cho pathfinding của quái vật
- **Recursion + memoization** tính lại tất cả đường khi grid thay đổi
- **Priority Queue** cho thuật toán Dijkstra (nếu dùng)

---

## Điều khiển

| Thao tác | Phím |
|----------|------|
| Di chuyển tháp trên grid | Chuột trái kéo thả |
| Chọn tháp để đặt | Click chuột trái vào tháp trong sidebar |
| Bán / Nâng cấp tháp | Click chuột phải vào tháp đã đặt |
| Xem thông tin tháp | Di chuột qua tháp |
| Bắt đầu wave | Nút **NEXT WAVE** |
| Tạm dừng | Phím **P** |
| Bật/tắt âm thanh | Phím **M** |
| Quay về Menu | Phím **ESC** |

---

## Xây dựng file .exe (tuỳ chọn)

```bash
pip install pyinstaller
pyinstaller main.spec
```

File thực thi sẽ nằm trong thư mục `dist/`.

---

## Changelog

### 💥💥v2.001  2027
- Sửa lại chi tiết mở đầu game chọn màu da vì có góp ý nó gây hiểu lầm (cảm ơn nhiều lắm) 🙏🏻😭..

### 💥💥v2.0  2027
- ✅ **BẢN 3D REMASTERED** (Three.js) - dư token với thấy cái game gốc sợ bị nhà tuyển dụng nhìn vào đánh giá nên mình remaster lại sang 3D, sẵn để mình nghiên cứu thử cái three.js, mở màn lấn sang vọc game/AI blender. (mình vẫn giữ cái cốt truyện từ tiểu thuyết nguyên bản như game gốc nhé, ừm và cả cái pbct 80 đô mua daden mình cũng bê y nguyên lại từ tháng 5)
### v1.2 (Đêm 22/5/2026)
- ✅ **Sửa audio alternation** — nhạc nền luân phiên mượt mà, không bị lặp lại từ đầu khi chuyển state
- ✅ **Sửa Level 0 Tutorial** — quái chỉ spawn Lurker, tự động đi tới tháp ngẫu nhiên, bị bắn khi trong tầm
- ✅ **Shapeswar.exe** — thêm icon, tối ưu hóa, bao gồm tất cả fixes

### v1.0 (18–21/05/2026)
- Game Tower Defense cơ bản với 8 level campaign
- 6 loại tháp, 6 loại quái, hệ thống thùng tiến độ
- Video intro/logo, UI, lưu tiến độ

---

## Credits

- **Người phát triển:** Bersious
- **Hoàn thành:** 18–22/05/2026
