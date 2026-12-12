# Phân tích lỗi: hàng yêu cầu hỗ trợ dùng deque

## 1. Chạy tay kịch bản (mã hiện tại)

| Thao tác | waiting (trái → phải) | Trả về |
|---|---|---|
| add YC01 | YC01 | |
| add YC02 | YC01 YC02 | |
| add YC03 | YC01 YC02 YC03 | |
| add_urgent GAP1 | YC01 YC02 YC03 GAP1 | |
| serve | YC01 YC02 YC03 | GAP1 |
| serve | YC01 YC02 | YC03 |
| serve | YC01 | YC02 |
| add YC04 | YC01 YC04 | |
| serve | YC01 | YC04 |
| serve | (rỗng) | YC01 |
| serve | (rỗng) | IndexError |

ADT đang hoạt động: ngăn xếp (LIFO), vì add và serve cùng làm việc ở đầu phải.

## 2. Vì sao GAP1 vẫn ra đầu tiên

add_urgent chỉ append vào cuối giống add, không hề ưu tiên. GAP1 ra đầu tiên chỉ vì serve dùng pop() lấy từ cuối (LIFO). Hai lỗi che nhau: nếu chỉ sửa serve mà chưa sửa add_urgent thì GAP1 sẽ ra cuối.

## 3. Sửa serve, add_urgent; hai yêu cầu gấp

def add_urgent(self, code):
    self.waiting.appendleft(code)

def serve(self):
        if not self.waiting:
            return None
        code = self.waiting.popleft()
        self.recent.appendleft(code)
        return code

## 4. Hàng rỗng

Mã cũ báo IndexError: pop from an empty deque. Thêm ở đầu serve (Có thể xem ở phần 3 ở trên)

## 5. recent với maxlen

Không cần sửa. appendleft vào deque có maxlen=3 khi đầy sẽ tự bỏ phần tử bên phải (cũ nhất), nên recent luôn giữ 3 mã mới nhất, mới nhất ở đầu. test_gan_nhat fail ở mã cũ chỉ do serve sai thứ tự.

## 6. Bộ dữ liệu thử

| Chuỗi thao tác | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| add A, B, C; serve ×3 | A, B, C | A, B, C |
| add A, B; add_urgent G1, G2; serve ×4 | G2, G1, A, B | G2, G1, A, B |
| add A; serve; serve | A, None | A, None |
| add A..E; serve ×5; recent_list | E, D, C | E, D, C |
