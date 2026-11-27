# Automated Valet Parking — Hướng dẫn chạy code

Dự án mô phỏng xe tự động tìm đường và đỗ xe trong môi trường có vật cản. Chương trình đọc kịch bản CSV, tính quỹ đạo và xuất dữ liệu, ảnh PNG cùng ảnh động GIF.

Quy trình: **Hybrid A* → Tối ưu đường đi → Nội suy cubic → Lập kế hoạch vận tốc → Tối ưu quỹ đạo bằng Pyomo/IPOPT**.

## 1. Cài đặt trên Windows

Sử dụng **Python 3.10 64-bit** và PowerShell. Mở terminal tại **thư mục chứa `main.py`**; tất cả lệnh dưới đây chạy từ thư mục này vì code dùng đường dẫn tương đối.

### Môi trường Python

```powershell
py -3.10 -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install -r requirements-windows.txt
```

Nếu đã có `.venv` dùng Python 3.10, bỏ qua lệnh tạo môi trường. Các lệnh gọi trực tiếp Python trong `.venv`, không cần chạy `Activate.ps1`.

### Bộ giải IPOPT

IPOPT là chương trình thực thi riêng, cần cho bước tối ưu quỹ đạo ở `--mode 0`. Cài thư viện Python chưa đồng nghĩa với việc đã có IPOPT.

Trên Windows, code tìm bộ giải theo thứ tự:

1. Đường dẫn trong biến môi trường `IPOPT_EXECUTABLE`, nếu đã đặt.
2. File `.tools/ipopt/bin/ipopt.exe` trong dự án.
3. Lệnh `ipopt` trong `PATH`.

Nếu thư mục dự án đã có bộ giải, kiểm tra bằng:

```powershell
.\.tools\ipopt\bin\ipopt.exe -v
```

Nếu chưa có, chuẩn bị bản IPOPT cho Windows có `ipopt.exe` và các DLL đi kèm. Giữ nguyên các DLL trong thư mục `bin`, đặt thư mục này tại `.tools/ipopt/bin/`, hoặc chỉ định vị trí thực tế bằng biến môi trường. Ví dụ nếu đã giải nén vào `C:\Tools\Ipopt`:

```powershell
$env:IPOPT_EXECUTABLE = "C:\Tools\Ipopt\bin\ipopt.exe"
& $env:IPOPT_EXECUTABLE -v
```

Biến trên chỉ có hiệu lực trong phiên PowerShell hiện tại. `.venv/` và `.tools/` được bỏ qua trong `.gitignore`, nên bản tải từ kho mã có thể chưa có hai thư mục này.

## 2. Chạy chương trình

### Tính quỹ đạo và tạo mô phỏng

Chạy kịch bản `BenchmarkCases/Case2.csv`:

```powershell
.\.venv\Scripts\python.exe main.py --case_name Case2 --mode 0
```

Chương trình tìm đường, tối ưu quỹ đạo, ghi dữ liệu và tạo PNG/GIF. Khi hoàn tất, terminal in `trajectory_time`, `pre_optimization_time` và `solved`. Thời gian xử lý phụ thuộc kịch bản và cấu hình.

Để đổi kịch bản, thay tên case, **không thêm đuôi `.csv`**:

```powershell
.\.venv\Scripts\python.exe main.py --case_name Case1 --mode 0
.\.venv\Scripts\python.exe main.py --case_name Case3 --mode 0
```

Thư mục `BenchmarkCases/` có các kịch bản từ `Case1.csv` đến `Case20.csv`; khả năng tìm được nghiệm phụ thuộc kịch bản và tham số.

### Vẽ đồ thị từ kết quả đã lưu

Sau khi chạy thành công mode 0 cho một case:

```powershell
.\.venv\Scripts\python.exe main.py --case_name Case2 --mode 1
```

Chế độ này cần **cả hai file** `solution/Solution_Case2.csv` và `solution_preopt/Solution_Case2.csv`. Chương trình vẽ vận tốc, gia tốc, góc lái và tốc độ thay đổi góc lái theo thời gian. Đóng cửa sổ đồ thị hiện tại để tiếp tục sang đồ thị tiếp theo.

**Lưu ý:** Chạy `main.py` không truyền tham số sẽ dùng `--case_name Case2 --mode 1 --config_name config`. Muốn tính quỹ đạo mới, phải thêm `--mode 0`.

### Tham số dòng lệnh

| Tham số | Mặc định | Ý nghĩa |
| --- | --- | --- |
| `--case_name` | `Case2` | Tên kịch bản trong `BenchmarkCases/`, bỏ đuôi `.csv` |
| `--mode` | `1` | `0`: tính quỹ đạo và xuất mô phỏng; `1`: đọc kết quả và vẽ đồ thị |
| `--config_name` | `config` | Tên cấu hình trong `config/`, bỏ đuôi `.yaml` |

Xem trợ giúp:

```powershell
.\.venv\Scripts\python.exe main.py --help
```

## 3. Kết quả được lưu ở đâu?

Với `Case2` và cấu hình mặc định:

| Đường dẫn | Nội dung |
| --- | --- |
| `solution/Solution_Case2.csv` | Dữ liệu quỹ đạo |
| `solution_preopt/Solution_Case2.csv` | Dữ liệu dùng cho đường so sánh `pre_opt` |
| `pictures/Case2/Case2.png` | Ảnh đường đi và quỹ đạo |
| `pictures/Case2/Case2.gif` | Ảnh động mô phỏng xe |
| `pictures/Case2/v-t.png` | Đồ thị vận tốc, tạo bởi mode 1 |
| `pictures/Case2/a-t.png` | Đồ thị gia tốc, tạo bởi mode 1 |
| `pictures/Case2/sigma-t.png` | Đồ thị góc lái, tạo bởi mode 1 |
| `pictures/Case2/omega-t.png` | Đồ thị tốc độ thay đổi góc lái, tạo bởi mode 1 |

File kết quả có các cột `x, y, theta, v, a, sigma, omega, t`, kèm cột chỉ số do pandas ghi ra. Dù có đuôi `.csv`, dữ liệu dùng **ký tự tab** để phân tách. Ví dụ đọc kết quả:

```python
import pandas as pd

data = pd.read_csv("solution/Solution_Case2.csv", sep="\t", index_col=0)
print(data.head())
```

Trong `main.py` hiện tại, hai lệnh ghi vào `solution/` và `solution_preopt/` đều nhận `final_ocp_path`. Vì vậy hai đường `opt` và `pre_opt` có thể trùng nhau khi vẽ dữ liệu vừa tạo.

Chạy lại cùng case sẽ ghi đè các file kết quả tương ứng.

## 4. Thay đổi cấu hình và thêm kịch bản

File mặc định là `config/config.yaml`.

| Mục | Ý nghĩa |
| --- | --- |
| `Benchmark_path` | Thư mục kịch bản, mặc định `BenchmarkCases` |
| `map_discrete_size` | Độ phân giải bản đồ, đơn vị mét |
| `trajectory_dt` | Bước thời gian dùng để kiểm tra va chạm |
| `collision_check` | Phương pháp kiểm tra va chạm |
| `safe_side_dis`, `safe_fr_dis` | Khoảng cách an toàn quanh xe |
| `save_path` | Thư mục dữ liệu, mặc định `./solution` |
| `pic_path` | Thư mục ảnh và GIF, mặc định `./pictures` |

Có thể sao chép `config/config.yaml` thành `config/my_config.yaml`, chỉnh tham số rồi chạy:

```powershell
.\.venv\Scripts\python.exe main.py --case_name Case2 --mode 0 --config_name my_config
```

Nên giữ `save_path` mặc định để thuận tiện đọc kết quả và vẽ đồ thị.

Để thêm kịch bản, đặt CSV vào `BenchmarkCases/`. Dữ liệu gồm tư thế đầu `(x0, y0, theta0)`, tư thế đích `(xf, yf, thetaf)`, số vật cản, số đỉnh của từng vật cản và các cặp tọa độ đỉnh. Tham khảo định dạng các file case có sẵn; góc hướng dùng radian.

## 5. Chạy trên Ubuntu

Môi trường gốc của dự án dùng Python 3.8 và Ubuntu 20.04, với thư viện trong `requirements.txt`. Nếu sử dụng Conda:

```bash
conda create -n valet-parking python=3.8 -y
conda activate valet-parking
python -m pip install -r requirements.txt
python -m pip install pillow
conda install -c conda-forge ipopt
ipopt -v
python main.py --case_name Case2 --mode 0
python main.py --case_name Case2 --mode 1
```

Code ưu tiên `IPOPT_EXECUTABLE`, sau đó tìm `ipopt` trong `PATH`; trên hệ điều hành khác Windows, nếu không tìm thấy sẽ dùng đường dẫn dự phòng `optimization/ipopt`.

## 6. Xử lý lỗi thường gặp

| Hiện tượng | Cách xử lý |
| --- | --- |
| Không tìm thấy Python 3.10 | Cài Python 3.10 64-bit, kiểm tra bằng `py -3.10 --version` |
| `ModuleNotFoundError` | Cài requirements bằng đúng Python dùng để chạy; trên Windows dùng `.\.venv\Scripts\python.exe` |
| `IPOPT was not found` hoặc bộ giải không chạy | Kiểm tra đường dẫn, DLL đi kèm và thử `ipopt.exe -v`; kiểm tra cả `IPOPT_EXECUTABLE` nếu đã đặt |
| Không tìm thấy `BenchmarkCases/...csv` | Chạy từ thư mục chứa `main.py`, kiểm tra `--case_name` và `Benchmark_path` |
| Mode 1 báo thiếu `Solution_...csv` | Chạy mode 0 cho cùng case trước; cần dữ liệu ở cả `solution/` và `solution_preopt/` |
| Chỉ hiện đồ thị, không tính đường đi | Thêm `--mode 0`; chương trình mặc định dùng mode 1 |
| Mode 1 dừng ở một cửa sổ đồ thị | Đóng cửa sổ đó để tiếp tục vì code gọi `plt.show()` cho từng đồ thị |

## 7. Cấu trúc chính

```text
main.py                   Điểm chạy chương trình
requirements-windows.txt  Thư viện cho Python 3.10 trên Windows
requirements.txt          Thư viện của môi trường gốc
BenchmarkCases/           Kịch bản bãi đỗ xe
config/                   Cấu hình YAML và hàm đọc cấu hình
map/                      Mô hình xe và bản đồ
path_plan/                Hybrid A* và đường cong Reeds–Shepp
collision_check/          Kiểm tra va chạm
optimization/             Tối ưu đường đi và quỹ đạo
interpolation/            Nội suy đường đi
velocity_plan/            Lập kế hoạch vận tốc
animation/                Xuất ảnh, GIF, dữ liệu và đồ thị
solution/                 Dữ liệu quỹ đạo
solution_preopt/          Dữ liệu dùng để so sánh trên đồ thị
pictures/                 Ảnh và GIF theo từng case
docs/                     Tài liệu kiến trúc
```

Ảnh minh họa:

![Quỹ đạo đỗ xe Case2](pictures/Case2/Case2.png)

![Mô phỏng đỗ xe Case2](pictures/Case2/Case2.gif)

Giấy phép: xem [LICENSE](LICENSE).
"# Automatic-Parking" 
