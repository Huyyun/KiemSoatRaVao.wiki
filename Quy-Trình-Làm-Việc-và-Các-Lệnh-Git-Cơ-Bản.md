# 🚀 Quy Trình Làm Việc và Các Lệnh Git Cơ Bản

Tài liệu này tóm tắt các lệnh Git và quy tắc làm việc cốt lõi cho dự án.

---

## ⚠️ QUY TẮC CẦN TUÂN THỦ (CỰC KỲ QUAN TRỌNG)

1.  **❌ KHÔNG CODE TRỰC TIẾP VÀO NHÁNH `main`:**
    * Tuyệt đối không viết code, thêm file, hoặc commit trực tiếp trên nhánh `main`.
    * Mọi tính năng, sửa lỗi đều phải thực hiện trên một **nhánh riêng**.
2.  **📌 LUÔN KIỂM TRA NHÁNH HIỆN TẠI:**
    * Mỗi khi bắt đầu làm việc, hãy đảm bảo bạn đang đứng ở nhánh của mình.
    * Sử dụng lệnh: `git branch` (nhánh hiện tại sẽ có dấu `*`).
    * **Lưu ý:** Sau khi `pull` hoặc `merge` xong, Git **rất có thể sẽ tự động quay về nhánh `main`**. Hãy chuyển lại nhánh làm việc của bạn ngay lập tức.

---

## ⚙️ Các Lệnh Git Cơ Bản

### 1. Tạo và Chuyển Đổi Nhánh

| Mục đích | Lệnh Git | Giải thích |
| :--- | :--- | :--- |
| **Tạo và chuyển nhánh mới** | `git checkout -b tênnhánh` | Lệnh tắt để tạo **`tênnhánh`** và chuyển sang nhánh đó ngay lập định. |
| **Chuyển sang nhánh đã có** | `git checkout tênnhánh` | Chuyển đến một nhánh làm việc khác (bao gồm cả `main`). |

### 2. Đưa Code Lên Repository (Push)

Sau khi code xong và muốn lưu lại công việc (commit), hãy thực hiện tuần tự các bước sau:

1.  **Thêm các thay đổi:**
    ```bash
    git add .
    ```
2.  **Tạo bản ghi (commit):**
    ```bash
    git commit -m "Nội dung commit của bạn"
    ```
3.  **Đẩy code lên Remote Repository:**
    | Tình huống | Lệnh Git |
    | :--- | :--- |
    | **Lần đầu tiên push nhánh này** | `git push -u origin tênnhánh` |
    | **Các lần push sau** | `git push` |

### 3. Hợp Nhất Code (Merge)

Khi đã hoàn thành tính năng và sẵn sàng hợp nhất code vào nhánh chính (`main`), làm theo các bước sau:

1.  **Chuyển về nhánh `main`:**
    ```bash
    git checkout main
    ```
2.  **Cập nhật nhánh `main` mới nhất:**
    ```bash
    git pull origin main
    ```
3.  **Hợp nhất code từ nhánh của bạn vào `main`:**
    ```bash
    git merge tênnhánh-của-bạn
    ```
4.  **Đẩy kết quả merge lên máy chủ:**
    ```bash
    git push origin main
    ```
5.  **QUAY LẠI NHÁNH CỦA BẠN** để tiếp tục công việc (hoặc tạo nhánh mới):
    ```bash
    git checkout tênnhánh-của-bạn
    ```

---
