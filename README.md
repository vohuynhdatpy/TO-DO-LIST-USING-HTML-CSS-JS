<div align="center">

# ✅ To-Do List

**Ứng dụng quản lý công việc đơn giản — HTML, CSS & JavaScript thuần**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![License: MIT](https://img.shields.io/badge/license-MIT-green?style=flat-square)

</div>

---

## 📝 Giới thiệu

Một ứng dụng To-Do List tối giản, xây dựng hoàn toàn bằng **HTML, CSS và JavaScript thuần** (không dùng framework hay thư viện ngoài). Dự án phù hợp để luyện tập các kỹ năng JavaScript cơ bản: thao tác DOM, xử lý sự kiện, và tạo phần tử động.

## 🌟 Tính năng

- ➕ **Thêm task** — nhập nội dung và nhấn "Add" (hoặc cảnh báo nếu để trống ô nhập).
- ✔️ **Đánh dấu hoàn thành** — click vào task để gạch ngang và đổi icon checkbox.
- ❌ **Xoá task** — click vào dấu "×" bên phải mỗi task để xoá khỏi danh sách.
- 🎨 Giao diện thẻ bo tròn, nền gradient, được canh giữa và responsive cơ bản theo chiều rộng màn hình.

## 🔧 Công nghệ sử dụng

| Công nghệ | Vai trò |
|---|---|
| HTML5 | Cấu trúc giao diện (`index.html`) |
| CSS3 | Giao diện, layout, gradient, hiệu ứng hover (`style.css`) |
| JavaScript (Vanilla) | Logic thêm/xoá/đánh dấu task, thao tác DOM (`script.js`) |

> Không sử dụng framework, build tool hay package manager — chỉ cần mở file HTML trên trình duyệt là chạy được ngay.

## 🚀 Cách sử dụng

Vì đây là dự án thuần HTML/CSS/JS, không cần cài đặt dependency nào:

```bash
# 1. Clone dự án
git clone https://github.com/vohuynhdatpy/TO-DO-LIST-USING-HTML-CSS-JS.git
cd TO-DO-LIST-USING-HTML-CSS-JS

# 2. Mở trực tiếp file index.html trên trình duyệt
```

Hoặc dùng tiện ích **Live Server** (VS Code extension) để có tính năng tự tải lại khi sửa code.

## 📂 Cấu trúc thư mục

```
TO-DO-LIST-USING-HTML-CSS-JS/
├── index.html        # Cấu trúc giao diện chính
├── style.css         # Toàn bộ style cho ứng dụng
├── script.js         # Logic thêm / xoá / đánh dấu hoàn thành task
├── images/
│   ├── icon.png         # Icon tiêu đề
│   ├── checked.png      # Icon checkbox khi task hoàn thành
│   └── unchecked.png    # Icon checkbox khi task chưa hoàn thành
├── To-Do-Img.zip      # Ảnh chụp giao diện / tài nguyên minh hoạ
├── LICENSE
└── README.md
```

## ⚠️ Lưu ý hiện tại

Trong `script.js` đã có sẵn hàm `saveData()` / `showTask()` để lưu danh sách vào `localStorage`, nhưng `saveData()` **chưa được gọi** ở bất kỳ sự kiện nào (thêm, xoá, hay đánh dấu task). Vì vậy danh sách hiện tại sẽ **mất khi tải lại trang**. Đây là điểm có thể sửa nhanh bằng cách gọi `saveData()` ngay sau mỗi hành động thay đổi danh sách.

## 📚 Hướng phát triển tiếp theo

- [ ] Gọi `saveData()` sau khi thêm, xoá, hoặc toggle task để dữ liệu được lưu lại qua `localStorage` đúng như mục đích ban đầu.
- [ ] Thêm chức năng sửa nội dung task đã tạo.
- [ ] Thêm bộ lọc hiển thị: Tất cả / Đã hoàn thành / Chưa hoàn thành.
- [ ] Thêm animation khi thêm/xoá task để trải nghiệm mượt hơn.
- [ ] Tối ưu responsive cho màn hình điện thoại nhỏ.

## 📄 License

Dự án phát hành theo giấy phép [MIT](./LICENSE).

## 👤 Tác giả

**Võ Huỳnh Đạt**

🔗 [github.com/vohuynhdatpy](https://github.com/vohuynhdatpy)

---

<div align="center">

Nếu thấy dự án hữu ích, hãy cho một ⭐ trên GitHub nhé!

</div>

