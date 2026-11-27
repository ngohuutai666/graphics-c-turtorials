# Cài đặt thư viện `graphics.h` (WinBGIm)

Hướng dẫn cài đặt thư viện đồ họa **WinBGIm / `graphics.h`** để sử dụng trong C++ trên Windows với Dev-C++ hoặc Code::Blocks.

## 1. Tải thư viện

Tải các tệp thư viện tại file zip trên, sau đó giải nén sẽ nhận được **3 tệp** cần thiết.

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
#include <graphics.h>
#include <cmath>
#include <conio.h>

const double PI = 3.141592653589793;

void drawStemAndLeaves(int cx, int cy) {
    for (int y = cy + 40; y <= cy + 280; y++) {
        int offsetX = (int)(12 * sin((y - cy) * 0.025));
        int x = cx + offsetX;
        
        setcolor(COLOR(20, 110, 30));
        fillellipse(x, y, 4, 4);
        
        putpixel(x - 1, y, COLOR(60, 170, 70));

        if (y == cy + 110 || y == cy + 210) {
            setcolor(COLOR(30, 130, 40));
            setfillstyle(SOLID_FILL, COLOR(30, 130, 40));
            int poly = {x + 3, y - 4, x + 15, y, x + 3, y + 4};
            fillpoly(3, poly);
        }
        delay(2);
    }

    int lx = cx + (int)(12 * sin(130 * 0.025));
    int ly = cy + 130;
    for (double t = 0; t <= 2 * PI; t += 0.005) {
        double r = 55 * sin(2 * t);
        if (sin(t) >= 0 && cos(t) <= 0) {
            int px = lx + (int)(r * cos(t) * 1.4);
            int py = ly - (int)(r * sin(t) * 0.8);
            setcolor(COLOR(34, 150, 50));
            line(lx, ly, px, py);
        }
    }

    int rx = cx + (int)(12 * sin(180 * 0.025));
    int ry = cy + 180;
    for (double t = 0; t <= 2 * PI; t += 0.005) {
        double r = 60 * sin(2 * t);
        if (sin(t) >= 0 && cos(t) >= 0) {
            int px = rx + (int)(r * cos(t) * 1.4);
            int py = ry - (int)(r * sin(t) * 0.8);
            setcolor(COLOR(40, 165, 55));
            line(rx, ry, px, py);
        }
    }
}

void drawRose(int cx, int cy) {
    int totalLayers = 8;
    
    for (int layer = totalLayers; layer >= 1; layer--) {
        double maxRadius = layer * 13.5;
        int petals = (layer > 4) ? 5 : 4;
        double phase = layer * 0.65;

        int red = 130 + (layer * 15);
        if (red > 255) red = 255;
        int green = (layer > 6) ? 15 : 0;
        int blue = 20 + (layer * 4);

        for (double theta = 0; theta < 2 * PI; theta += 0.004) {
            double wave = 0.72 + 0.28 * sin(petals * theta + phase);
            double r = maxRadius * wave;

            int x = cx + (int)(r * cos(theta));
            int y = cy + (int)(r * sin(theta) * 0.88);

            setcolor(COLOR(red, green, blue));
            line(cx, cy, x, y);

            putpixel(x, y, COLOR(255, 90, 110));
        }
        delay(120);
    }

    for (double a = 0; a < 4 * PI; a += 0.05) {
        double r = a * 1.1;
        int x = cx + (int)(r * cos(a));
        int y = cy + (int)(r * sin(a) * 0.88);
        putpixel(x, y, COLOR(90, 0, 15));
    }
}

int main() {
    initwindow(800, 600, "Hoa Hong C++");

    setbkcolor(BLACK);
    cleardevice();

    int centerX = 400;
    int centerY = 210;

    drawStemAndLeaves(centerX, centerY);
    drawRose(centerX, centerY);

    setcolor(COLOR(255, 180, 190));
    settextstyle(TRIPLEX_FONT, HORIZ_DIR, 2);
    outtextxy(centerX - 115, 530, (char*)"Tang ban mot bong hoa!");

    getch();
    closegraph();
    return 0;
}
