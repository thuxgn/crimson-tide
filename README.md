# Crimson Tide

![Unity 6000.6.3f1](https://img.shields.io/badge/Unity-6000.6.3f1-222222)
![C#](https://img.shields.io/badge/C%23-512BD4)
![Windows](https://img.shields.io/badge/PC-Windows-0078D4)
![Kinh dị sinh tồn](https://img.shields.io/badge/Kinh_d%E1%BB%8B-sinh_t%E1%BB%93n-941B2D)

**Crimson Tide** là game kinh dị sinh tồn với đồ họa pixel art 2D và góc nhìn từ trên xuống. Trong vai một tuần tra viên mắc kẹt trên đảo, bạn phải tìm lại ba đồng đội giữa lúc nguồn tiếp tế cạn dần và những người nhiễm bệnh vẫn lang thang trong bóng tối.

[Chạy game trong Unity](#chay-game) · [Điều khiển](#phim-tat) · [Thành viên](#nhom-4)

## Cốt truyện

Bốn tháng trước, những vệt nước đỏ theo thủy triều tràn vào bến cảng. Ngư dân và công nhân tại bến là những người đầu tiên phát bệnh. Khi dịch lan sâu vào khu dân cư, người trên đảo bắt đầu gọi căn bệnh ấy là “Thủy Triều Đỏ”. Rồi mọi liên lạc với đất liền chìm vào im lặng.

Trong chuyến tuần tra, bạn là người cuối cùng nghe thấy giọng của cả ba đồng đội trước khi tín hiệu bị cắt. Giờ đây, chiếc bộ đàm là hy vọng lớn nhất để tìm lại họ.

## Tính năng nổi bật

- **Khám phá trong bóng tối** — Dùng đèn pin để dò đường. Tường và vật cản che khuất ánh sáng, khiến bạn khó quan sát phía sau những góc khuất.
- **Sinh tồn** — Theo dõi sức khỏe, mức đói và cơn khát. Dùng thức ăn, nước uống và vật tư y tế khi cần.
- **Quản lý hành trang** — Thu thập vật phẩm, cất đồ vào rương và sắp xếp những món cần dùng nhanh trên thanh phím tắt.
- **Chế tạo** — Tận dụng nguyên liệu tìm được để làm băng gạc, bộ sơ cứu và đạn súng lục.
- **Chiến đấu** — Dùng rìu khi áp sát hoặc giữ khoảng cách bằng súng lục. Mỗi phát bắn đều tiêu tốn số đạn bạn mang theo.

<a name="chay-game"></a>

## Cài đặt và chạy game

Cần có **Git**, **Unity Hub** và **Unity Editor 6000.6.3f1**. Đảm bảo Unity có thể gọi Git và máy có kết nối mạng để tải các gói phụ thuộc trong lần mở đầu tiên.

1. Tải mã nguồn về máy.

   ```bash
   git clone https://github.com/thuxgn/crimson-tide.git
   cd crimson-tide
   ```

2. Trong Unity Hub, chọn **Projects → Add → Add project from disk** và mở thư mục `crimson-tide` chứa `Assets`, `Packages` và `ProjectSettings`.
3. Mở dự án bằng Unity **6000.6.3f1**. Chờ Unity tải các gói và nhập xong tài nguyên.
4. Trong cửa sổ **Project**, mở [MainMenu.unity](Assets/Scenes/MainMenu.unity). Nhấn nút **▶ Play** trên thanh công cụ của Unity.
5. Trong cửa sổ **Game**, chọn **PLAY** để vào màn chơi [SampleScene36.unity](Assets/Scenes/SampleScene36.unity).

<a name="phim-tat"></a>

## Điều khiển

| Phím / chuột | Thao tác |
| --- | --- |
| `W` `A` `S` `D` | Di chuyển |
| Giữ `Shift trái` khi di chuyển | Chạy |
| `E` | Tương tác với đối tượng gần nhất trong tầm hoặc đóng rương đang mở |
| `F` | Bật hoặc tắt đèn pin |
| `I` | Mở hoặc đóng túi đồ |
| `1` / `2` | Rút hoặc cất rìu / súng lục |
| Các phím số | Chọn ô tương ứng trên thanh phím tắt |
| Chuột trái | Tấn công bằng vũ khí đang cầm |
| `R` | Nạp đạn cho súng |
| Chuột phải | Dùng thức ăn, nước uống hoặc vật tư y tế đang chọn |
| `Q` | Thả vật phẩm đang chọn, trừ các ô cố định |
| `Esc` | Tạm dừng hoặc tiếp tục chơi |

## Công nghệ sử dụng

| Công cụ | Vai trò |
| --- | --- |
| Unity 6000.6.3f1 và C# | Xây dựng màn chơi và lập trình các cơ chế trong game |
| Universal Render Pipeline (URP) 2D | Hiển thị đồ họa và ánh sáng 2D |
| Unity Input System | Xử lý thao tác bàn phím và chuột |
| Aseprite và Affinity | Thiết kế đồ họa, hình ảnh pixel art và giao diện |

## Cấu trúc dự án

| Thư mục | Nội dung |
| --- | --- |
| [Assets/Scenes](Assets/Scenes/) | Menu chính, màn chơi và các cảnh thử nghiệm |
| [Assets/Scripts](Assets/Scripts/) | Mã điều khiển nhân vật, chiến đấu, ánh sáng và hệ thống túi đồ |
| [Assets/Items](Assets/Items/) và [Assets/Recipes](Assets/Recipes/) | Dữ liệu vật phẩm và công thức chế tạo |
| [Assets/Prefabs](Assets/Prefabs/) | Các đối tượng được cấu hình sẵn để tái sử dụng |
| [Assets/Sprites](Assets/Sprites/) và [Assets/animation](Assets/animation/) | Hình ảnh 2D và hoạt ảnh |
| [Assets/UI-UX](Assets/UI-UX/) | Tài nguyên giao diện người dùng |
| [Assets/Audio](Assets/Audio/) | Tài nguyên âm thanh |
| [Packages](Packages/) và [ProjectSettings](ProjectSettings/) | Các gói phụ thuộc và cấu hình dự án Unity |

## Thành viên thực hiện

<!-- readme: collaborators,contributors -start -->
<table>
	<tbody>
		<tr>
            <td align="center">
                <a href="https://github.com/Na-Ca-Sa">
                    <img src="https://avatars.githubusercontent.com/u/192059379?v=4" width="100;" alt="Na-Ca-Sa"/>
                    <br />
                    <sub><b>Na-Ca-Sa</b></sub>
                </a>
            </td>
            <td align="center">
                <a href="https://github.com/thuxgn">
                    <img src="https://avatars.githubusercontent.com/u/197101876?v=4" width="100;" alt="thuxgn"/>
                    <br />
                    <sub><b>Thuc</b></sub>
                </a>
            </td>
            <td align="center">
                <a href="https://github.com/nguyendangs2006-wq">
                    <img src="https://avatars.githubusercontent.com/u/366930925?v=4" width="100;" alt="nguyendangs2006-wq"/>
                    <br />
                    <sub><b>nguyendangs2006-wq</b></sub>
                </a>
            </td>
            <td align="center">
                <a href="https://github.com/tranvupro55-create">
                    <img src="https://avatars.githubusercontent.com/u/331637772?v=4" width="100;" alt="tranvupro55-create"/>
                    <br />
                    <sub><b>tranvupro55-create</b></sub>
                </a>
            </td>
            <td align="center">
                <a href="https://github.com/tet21575-sys">
                    <img src="https://avatars.githubusercontent.com/u/316846141?v=4" width="100;" alt="tet21575-sys"/>
                    <br />
                    <sub><b>tet21575-sys</b></sub>
                </a>
            </td>
            <td align="center">
                <a href="https://github.com/va-aethetic">
                    <img src="https://avatars.githubusercontent.com/u/189944815?v=4" width="100;" alt="va-aethetic"/>
                    <br />
                    <sub><b>Nguyen Viet Anh</b></sub>
                </a>
            </td>
		</tr>
		<tr>
            <td align="center">
                <a href="https://github.com/donwit1711">
                    <img src="https://avatars.githubusercontent.com/u/133959545?v=4" width="100;" alt="donwit1711"/>
                    <br />
                    <sub><b>Dôn Wít</b></sub>
                </a>
            </td>
            <td align="center">
                <a href="https://github.com/nguyengiaphu5926-eng">
                    <img src="https://avatars.githubusercontent.com/u/341766481?v=4" width="100;" alt="nguyengiaphu5926-eng"/>
                    <br />
                    <sub><b>nguyengiaphu5926-eng</b></sub>
                </a>
            </td>
		</tr>
	</tbody>
</table>
<!-- readme: collaborators,contributors -end -->