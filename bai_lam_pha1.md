# BÀI LÀM PHA 1 – HACKATHON 01

- **Mã đề:** 09
- **Họ tên:** Trần Huy Đạt
- **Lớp:**CNTT4
- **Link repository:**
- **Hệ điều hành (Windows/macOS):**Window 10 Pro
- **Phiên bản Python (gõ `python --version`):**

## 4.1. Phân tích độ phức tạp


| Hàm           | Độ phức tạp thời gian (xấu nhất) | Lý do (một câu)                                                                        |
| -------------- | --------------------------------------- | ----------------------------------------------------------------------------------------- |
| tim_khach_tiem | O(n)                                    | Trong trường hợp mã ở cuối hoặc không tồn tại thì phải duyệt hết danh sách |
| loc_trung      | O(n^2)                                  | Vòng lặp ngoài phải chạy vòng lặp trong để kiểm tra mã trùng                  |
| goi_het        | O(n)                                    | Duyệt hết vòng lặp để gọi khách                                                   |

## 4.2. Hàng khách tiêm chờ tiêm

> Chấm trực tiếp trên file vaxpoint/hang_doi.py. Đánh dấu `[x]` vào các mục đã làm để tự kiểm tra.

- [X]  enqueue
- [X]  dequeue (gồm trường hợp hàng rỗng và lấy phần tử cuối cùng)
- [X]  size

## 4.3. Lịch tiêm có nút Hoàn tác

> Chấm trực tiếp trên file vaxpoint/lich_tiem.py.

- [ ]  huy_tiem
- [ ]  hoan_tac

## 4.4. Nút Làm lại

> Chấm trực tiếp trên file vaxpoint/lich_tiem.py.

- [ ]  hoan_tac đẩy thao tác vào _lam_lai
- [ ]  lam_lai
- [ ]  dat_tiem, huy_tiem xoá hết các thao tác chờ làm lại

## 4.5. Đệ quy

> Mục a và phần sửa hàm ở mục b chấm trực tiếp trên file vaxpoint/de_quy.py.

### b) Mã làm hàm la_doi_xung lỗi

```text
if len(ma) <= 1:
        return True
```

### b) Tên lỗi Python báo

```text
       ~~^^
IndexError: string index out of range

```

### b) Nguyên nhân

Khi mà gặp chuỗi chẵn thì khi mà kiểm tra hết chuỗi sẽ là rỗng, thì nó không thỏa mãn if == 1 nên tiếp tục chạy tiếp gây ra lỗi
