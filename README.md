# Cài đặt thư viện `graphics.h` (WinBGIm)

Hướng dẫn cài đặt thư viện đồ họa **WinBGIm / `graphics.h`** để sử dụng trong C++ trên Windows với Dev-C++ hoặc Code::Blocks.

## 1. Tải thư viện

Tải các tệp thư viện tại repository:

➡️ https://github.com/acsfid/graphics.h

Tải đủ **3 tệp** được cung cấp trong repository.

## 2. Sao chép tệp vào thư mục trình biên dịch

- Sao chép tệp có đuôi `.h` vào thư mục `include`.
- Sao chép tệp có đuôi `.a` vào thư mục `lib`.

> Đặt tệp vào đúng thư mục của bộ compiler đang sử dụng.

## 3. Cấu hình Dev-C++

1. Mở **Tools → Compiler Options**.
2. Chọn compiler phiên bản mới nhất có tên kết thúc bằng **32 Bit Release**.
3. Trong phần **Linker**, dán dòng sau vào ô tùy chọn linker và đánh dấu bật tùy chọn đó:

```text
-lbgi -lgdi32 -lcomdlg32 -luuid -loleaut32 -lole32
```

## 4. Cấu hình Code::Blocks

1. Mở **Settings → Compiler → Linker Settings**.
2. Trong ô **Other linker options**, thêm dòng sau:

```text
-lbgi -lgdi32 -lcomdlg32 -luuid -loleaut32 -lole32
```

### Lưu ý về compiler 32-bit

Nếu bạn sử dụng bộ 3 tệp WinBGIm 32-bit cũ và compiler mặc định là 64-bit:

1. Vào **Compiler settings → Compiler flags**.
2. Tích chọn **Have g++ follow the 32-bit (-m32)**.

## 5. Kiểm tra

Sau khi hoàn tất cấu hình, thử biên dịch chương trình C++ có sử dụng `graphics.h`.

Nếu gặp lỗi liên kết, hãy kiểm tra lại:
- Các tệp `.h` và `.a` đã được đặt đúng thư mục chưa.
- Đường dẫn thư viện có thuộc đúng compiler đang sử dụng không.
- Cấu hình compiler 32-bit có phù hợp với bộ thư viện hay không.

---

**Nguồn thư viện:** [acsfid/graphics.h](https://github.com/acsfid/graphics.h)
