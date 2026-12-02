# EEC New Lab

Tài liệu và báo cáo thí nghiệm môn **EEC** (soạn thảo bằng LaTeX, kết hợp mô phỏng LTSpice).

---

## Quy trình làm việc (4 bước)

### 1. Clone repo về máy

```bash
git clone <link-repo>
cd full_lab
```

### 2. Tạo nhánh mới

Không làm trực tiếp trên `main`. Hãy tạo nhánh riêng cho bạn:

```bash
git checkout -b <ten-cua-minh>
```

_(Ví dụ: `git checkout -b minh-quan`)_

### 3. Làm bài và Commit

Sau khi chỉnh sửa xong, lưu lại thay đổi bằng 2 lệnh:

```bash
git add .
git commit -m "Mô tả ngắn gọn những gì đã làm"
```

### 4. Đẩy lên GitHub

```bash
git push -u origin <ten-nhanh>
```
