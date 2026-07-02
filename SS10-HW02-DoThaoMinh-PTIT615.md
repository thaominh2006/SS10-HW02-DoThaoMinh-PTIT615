# Bài 2: Tối Ưu Hóa Prompt Đặc Tả Yêu Cầu Chức Năng

**Module:** Authentication (Đăng nhập) - Shop AI
**Công nghệ:** JWT, RBAC

---

## 1. Prompt Tối Ưu (5 thành phần: Vai trò - Mục tiêu - Ngữ cảnh - Ràng buộc - Định dạng)

```
[VAI TRÒ]
Bạn là một Business Analyst (BA) cấp cao, có hơn 10 năm kinh nghiệm đặc tả
yêu cầu phần mềm cho các hệ thống thương mại điện tử có yêu cầu bảo mật cao.
Bạn thông thạo các chuẩn tài liệu SRS/FRS theo IEEE 830 và có kinh nghiệm
thực chiến với JWT (JSON Web Token) và RBAC (Role-Based Access Control).

[MỤC TIÊU]
Viết tài liệu Functional Requirements (FR) đầy đủ, chi tiết, có thể dùng
trực tiếp để triển khai và kiểm thử, cho chức năng Đăng nhập (Login) của
module Authentication thuộc dự án Shop AI.

[NGỮ CẢNH]
- Dự án: Shop AI - hệ thống thương mại điện tử.
- Module: Authentication.
- Cơ chế xác thực: JWT (access token + refresh token).
- Cơ chế phân quyền: RBAC với tối thiểu 3 vai trò - Customer, Seller, Admin.
- Người dùng đăng nhập bằng email và mật khẩu.
- Sau khi đăng nhập thành công, hệ thống trả về access token (thời hạn
  ngắn) và refresh token (thời hạn dài) để duy trì phiên làm việc.

[RÀNG BUỘC - BẮT BUỘC ĐẶC TẢ 3 TRƯỜNG HỢP NGOẠI LỆ SAU]
Tài liệu bắt buộc phải có mục Exception Handling mô tả chi tiết cách hệ
thống xử lý các trường hợp sau, mỗi trường hợp phải nêu rõ: điều kiện kích
hoạt, hành vi hệ thống, mã lỗi/HTTP status trả về, và thông báo hiển thị
cho người dùng:

1. Người dùng nhập sai mật khẩu quá 5 lần liên tiếp (trong một khoảng
   thời gian xác định) - hệ thống phải mô tả cơ chế khóa tạm thời
   (temporary lockout), thời gian khóa, và cách mở khóa.
2. Token JWT hết hạn (expired) trong lúc phiên làm việc của người dùng
   đang diễn ra (người dùng đang thao tác giữa chừng) - hệ thống phải mô
   tả cơ chế refresh token tự động hoặc yêu cầu đăng nhập lại, và trải
   nghiệm người dùng khi điều này xảy ra.
3. Tài khoản người dùng đang ở trạng thái khóa (Inactive/Locked) nhưng
   vẫn cố tình thực hiện đăng nhập bằng thông tin đúng (đúng email, đúng
   mật khẩu) - hệ thống phải mô tả việc từ chối đăng nhập dù thông tin
   xác thực đúng, và nội dung thông báo phản hồi.

Không được bỏ qua bất kỳ trường hợp nào trong 3 trường hợp trên. Không suy
diễn thêm các trường hợp ngoài phạm vi đã liệt kê trừ khi được yêu cầu.

[ĐỊNH DẠNG ĐẦU RA]
Trình bày theo cấu trúc Markdown với các mục sau, theo đúng thứ tự:
1. Overview (Mô tả tổng quan chức năng)
2. Actors (Các vai trò liên quan)
3. Pre-conditions (Điều kiện tiên quyết)
4. Main Flow (Luồng xử lý chính, dạng danh sách bước đánh số)
5. Exception Handling (Xử lý ngoại lệ - bắt buộc đủ 3 trường hợp nêu trên,
   trình bày dạng bảng gồm các cột: Mã lỗi, Điều kiện kích hoạt, Hành vi hệ
   thống, HTTP Status, Thông báo cho người dùng)
6. Business Rules (Các quy tắc nghiệp vụ liên quan đến JWT và RBAC)
7. Post-conditions (Trạng thái hệ thống sau khi xử lý thành công)

Không dùng emoji hoặc icon Unicode trong tài liệu. Sử dụng ký hiệu văn bản
thuần (ví dụ: [PASS]/[FAIL]) nếu cần đánh dấu trạng thái.
```

---

## 2. Tài Liệu Functional Requirements Do AI Sinh Ra

```markdown
# Functional Requirements - Chuc nang Dang nhap (Login)
## Module: Authentication - Du an: Shop AI

### 1. Overview
Chuc nang Dang nhap cho phep nguoi dung xac thuc danh tinh bang email va
mat khau de truy cap vao he thong Shop AI. Sau khi xac thuc thanh cong, he
thong cap phat JWT access token va refresh token, dong thoi ap dung co che
phan quyen RBAC de gioi han pham vi truy cap theo vai tro cua nguoi dung.

### 2. Actors
- Customer: nguoi mua hang, dang nhap de xem don hang, gio hang, thong tin
  ca nhan.
- Seller: nguoi ban hang, dang nhap de quan ly san pham, don hang cua shop.
- Admin: quan tri vien he thong, dang nhap de quan ly toan bo du lieu va
  nguoi dung.

### 3. Pre-conditions
- Nguoi dung da co tai khoan hop le trong he thong.
- Tai khoan o trang thai Active (khong bi khoa).
- Nguoi dung cung cap dung dinh dang email va mat khau theo yeu cau input
  validation cua he thong.

### 4. Main Flow
1. Nguoi dung nhap email va mat khau tren giao dien Dang nhap.
2. He thong kiem tra dinh dang du lieu dau vao (email hop le, mat khau
   khong rong).
3. He thong tra cuu tai khoan theo email trong co so du lieu.
4. He thong kiem tra trang thai tai khoan (Active/Inactive).
5. He thong so sanh mat khau nguoi dung nhap voi mat khau da ma hoa (hash)
   luu trong he thong.
6. Neu xac thuc thanh cong, he thong sinh JWT access token (thoi han
   ngan, vi du 15 phut) va refresh token (thoi han dai, vi du 7 ngay).
7. He thong gan thong tin vai tro (role) cua nguoi dung vao payload cua
   JWT de phuc vu co che phan quyen RBAC.
8. He thong tra ve access token, refresh token va thong tin co ban cua
   nguoi dung cho client.
9. Client luu token va su dung access token trong header Authorization
   cho cac request tiep theo.

### 5. Exception Handling

| Ma loi | Dieu kien kich hoat | Hanh vi he thong | HTTP Status | Thong bao cho nguoi dung |
|---|---|---|---|---|
| AUTH_001 | Nguoi dung nhap sai mat khau lien tiep qua 5 lan trong khoang thoi gian xac dinh (vi du 15 phut) | He thong khoa tam thoi tai khoan (temporary lockout) trong mot khoang thoi gian co dinh (vi du 15-30 phut), ghi nhan so lan thu sai va thoi diem khoa; sau thoi gian khoa, bo dem so lan sai duoc reset ve 0 | 429 Too Many Requests | "Tai khoan cua ban da bi khoa tam thoi do nhap sai mat khau qua nhieu lan. Vui long thu lai sau [X] phut hoac dat lai mat khau." |
| AUTH_002 | JWT access token het han trong luc phien lam viec dang dien ra (nguoi dung dang thao tac giua chung) | He thong tra ve loi token het han khi nhan request voi access token khong con hieu luc; client tu dong goi API refresh token bang refresh token con hieu luc de lay access token moi ma khong yeu cau nguoi dung dang nhap lai; neu refresh token cung het han hoac khong hop le, nguoi dung bi chuyen ve man hinh dang nhap | 401 Unauthorized (kem ma loi TOKEN_EXPIRED) | "Phien lam viec cua ban da het han. He thong dang tu dong gia han..." (neu refresh thanh cong thi khong hien thong bao nay cho nguoi dung); neu refresh that bai: "Phien lam viec da het han, vui long dang nhap lai." |
| AUTH_003 | Tai khoan dang o trang thai Inactive/Locked nhung nguoi dung van thuc hien dang nhap voi email va mat khau dung | He thong tu choi cap token du xac thuc thong tin dang nhap la chinh xac; khong tiet lo chi tiet ly do khoa (tranh lo thong tin nghiep vu) neu khong can thiet, hoac hien thi ly do khoa neu chinh sach cho phep | 403 Forbidden | "Tai khoan cua ban hien dang bi khoa. Vui long lien he bo phan ho tro de duoc ho tro." |

### 6. Business Rules
- Access token co thoi han ngan (khuyen nghi 15 phut) de giam rui ro neu
  token bi lo.
- Refresh token co thoi han dai hon (khuyen nghi 7 ngay) va phai duoc luu
  tru an toan (vi du: HttpOnly Cookie), khong luu trong localStorage neu
  co the tranh duoc.
- Payload cua JWT phai chua thong tin vai tro (role) de Middleware/Filter
  co the kiem tra quyen truy cap (RBAC) ma khong can truy van lai co so
  du lieu cho moi request.
- Moi lan sinh token moi (bao gom qua co che refresh), he thong nen ghi
  log de phuc vu audit va phat hien hanh vi bat thuong.
- Bo dem so lan dang nhap sai phai duoc gan theo tung tai khoan (khong
  gan theo IP) de tranh anh huong nham nguoi dung khac dung chung mang.
- Chinh sach khoa tai khoan (Inactive) chi duoc thay doi boi Admin hoac
  quy trinh nghiep vu rieng, khong tu dong mo khoa khi nguoi dung dang
  nhap lai bang thong tin dung.

### 7. Post-conditions
- Neu dang nhap thanh cong: nguoi dung nhan duoc access token, refresh
  token hop le va duoc dieu huong den trang chinh tuong ung voi vai tro
  cua ho.
- Neu dang nhap that bai (bat ky ly do nao trong muc Exception Handling):
  khong co token nao duoc cap phat, phien lam viec khong duoc khoi tao,
  va he thong ghi nhan su kien that bai (neu ap dung) de phuc vu giam sat
  bao mat.
```

---

## 3. Ghi Chú

- Prompt tuân thủ đầy đủ cấu trúc 5 thành phần: Vai trò, Mục tiêu, Ngữ cảnh, Ràng buộc, Định dạng.
- Ba trường hợp ngoại lệ bắt buộc đã được cài cắm rõ ràng trong phần [RÀNG BUỘC] và được thể hiện đầy đủ trong bảng Exception Handling (AUTH_001, AUTH_002, AUTH_003) của tài liệu FR sinh ra.
- So với prompt thô sơ ban đầu (chỉ nêu "viết FR cho module Đăng nhập, dùng JWT và RBAC"), prompt tối ưu đã loại bỏ rủi ro AI tự suy diễn hời hợt hoặc bỏ sót các edge case quan trọng về bảo mật.
