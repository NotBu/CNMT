# Trắc nghiệm EN1003 – Con người và Môi trường (Chương 1–4)

Ứng dụng web luyện thi trắc nghiệm môn **Con người và Môi trường (EN1003)** hoàn toàn bằng tiếng Việt, chạy trực tiếp trên trình duyệt (single-file HTML, không cần cài đặt server hay thư viện ngoài).

## ✨ Tính năng chính

- **Ngân hàng 443 câu hỏi tiếng Việt** bao phủ đầy đủ Chương 1 đến Chương 4.
- **Chấm điểm tức thì** kèm giải thích ngắn gọn và nguồn đề cho từng câu.
- **Lưu ý đáp án:** Gắn thẻ cảnh báo riêng cho những câu có đáp án đề cũ gây tranh cãi hoặc suy luận lại theo bài giảng.
- **Bộ lọc linh hoạt:** Lọc theo Chương, Mục kiến thức, Nguồn đề, câu chưa làm, câu làm sai, câu đã đánh dấu, hoặc câu có lưu ý đáp án.
- **Đánh dấu xem lại & Trộn đề:** Dễ dàng gom các câu hay sai để ôn tập lại.
- **Thống kê tiến độ:** Hiển thị số câu đã làm, đúng/sai, thanh tiến độ và tỉ lệ đúng theo từng mục.
- **Tự động lưu tiến độ:** Lưu trực tiếp trên trình duyệt bằng `localStorage` (khóa `en1003-ch14-vi-v2`).
- **Hỗ trợ giao diện Sáng / Tối** tự động theo cài đặt hệ thống.

## 📚 Nguồn câu hỏi (443 câu)

| Nguồn | Số lượng | Ghi chú |
| :--- | :---: | :--- |
| Các đề ôn cũ (`Review_for_final_exam_01`, `Review-1`, `Review_2`, `cnmtquizfinal`) | 292 câu | Đã Việt hóa sát thuật ngữ môn học |
| `Đề thi thử CN&MT CK212.pdf` | 50 câu | Có ghi chú các câu đáp án hệ thống cũ |
| `221_CNMT_FinalExam_2211_F (1).pdf` | 70 câu | Khớp bảng đáp án chính thức mã đề 2211 |
| `CÂU HỎI ÔN MỚI(NEW NEW NEW).pdf` | 31 câu | Bổ sung giải thích ngắn |

## 🚀 Cách sử dụng

### Chạy trực tiếp trên máy
1. Clone repository này về máy hoặc tải file `Trac_nghiem_EN1003_chuong_1_4_VN.html`.
2. Nhấp đúp vào file `.html` để mở bằng trình duyệt bất kỳ (Chrome, Edge, Safari, Firefox...).

### Deploy lên GitHub Pages
1. Đổi tên `Trac_nghiem_EN1003_chuong_1_4_VN.html` thành `index.html` (nếu muốn vào thẳng trang chủ).
2. Vào **Settings → Pages** trên repository GitHub.
3. Chọn branch `main` và thư mục `/ (root)` rồi bấm **Save**.

## ⌨️ Phím tắt

- `A` – `H`: Chọn đáp án tương ứng.
- `←` / `→`: Chuyển câu trước / câu tiếp theo.
- `M`: Đánh dấu / bỏ đánh dấu câu hiện tại.
- `Enter`: Chấm điểm (đối với câu hỏi chọn nhiều đáp án).

## 📁 Cấu trúc thư mục

```text
.
├── Trac_nghiem_EN1003_chuong_1_4_VN.html   # Toàn bộ giao diện, logic và dữ liệu 443 câu hỏi
└── README.md                               # Tài liệu hướng dẫn
```

## 📝 Lưu ý

- Tiến độ làm bài được lưu cục bộ trên từng trình duyệt; nếu đổi trình duyệt hoặc xóa dữ liệu web thì tiến độ sẽ được đặt lại.
- Một số câu hỏi từ đề cũ có đáp án khác nhẹ so với giáo trình mới đều đã được gắn thẻ **Lưu ý đáp án** để người học cân nhắc khi đi thi.
