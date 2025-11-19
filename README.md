# ĐỀ BÀI HOME TEST BACKEND – IRUKA (8–12 GIỜ)
### Xây dựng tính năng “Buổi Học Cá Nhân Hoá” (MVP)
Dùng NodeJS (Express hoặc NestJS) – tùy bạn chọn.

---

## 1. BỐI CẢNH

Iruka là ứng dụng học tập cho trẻ 4–10 tuổi.  
Mỗi bé có:

- Lộ trình học (Learning Path)  
- Bài học (Lesson)  
- Buổi học (Session)  
- Các hoạt động trong buổi học (Activity)  
- Tiến bộ và thưởng (Progress & Reward)

Nhiệm vụ của bạn là xây dựng **bản đơn giản (MVP)** cho tính năng:

> “Bé bắt đầu 1 buổi học Toán → làm các hoạt động → kết thúc buổi học → parent xem tiến độ trong ngày.”

---

## 2. MỤC TIÊU BÀI TEST

Trong 8–12 giờ, bạn cần:

1. Phân tích bài toán  
2. Thiết kế dữ liệu & module backend  
3. Viết backend API chạy được  
4. Đóng gói tài liệu + demo test  

Không cần hoàn hảo. Quan trọng là **tư duy thiết kế** và **cách bạn tổ chức backend**.

---

## 3. PHẠM VI BÀI TOÁN (SCOPE)

Bạn thực hiện các chức năng sau:

### A. Learning Path – Lấy bài học tiếp theo
- API để lấy *bài học phù hợp tiếp theo* (logic đơn giản, không cần AI).

### B. Session – Tạo & quản lý buổi học
- Tạo 1 buổi học (session).  
- Mỗi session gồm 2–5 activity (ví dụ: warm-up, trắc nghiệm, điền số).  
- Ghi lại kết quả từng activity.

### C. Kết thúc buổi học
- Cập nhật tiến độ (progress).  
- Tính tổng điểm, số đúng/sai.  
- Lưu toàn bộ kết quả session.

### D. Xem tiến độ trong ngày
- Parent xem tổng kết trong ngày.

---

## 4. DELIVERABLES (NHỮNG GÌ CẦN NỘP)

Bạn nộp **3 phần**:

---

### 1) Tài liệu thiết kế (Markdown hoặc PDF)

Gồm:

#### 1.1 Phân tích bài toán
- Các đối tượng chính (Child, Lesson, Session, Activity, Progress…).  
- 5–7 hành động backend cần xử lý.  
- Giới hạn scope (không làm AI, không làm thanh toán...).

#### 1.2 Thiết kế dữ liệu (Database)
Chọn **MongoDB hoặc PostgreSQL**.

Cần có:
- Sơ đồ dữ liệu (entity/table).  
- Các trường quan trọng.  
- Giải thích tại sao chọn NoSQL hoặc SQL.

#### 1.3 Thiết kế module
Mô tả các module chính:

- Auth (Parent/Child)  
- Learning Path  
- Session  
- Activity Log  
- Progress/Reward  

Mỗi module gồm:
- Nhiệm vụ chính  
- Dữ liệu quản lý  
- API (tên + input/output JSON)

#### 1.4 Edge-case dự kiến
Ví dụ:
- Mất mạng khi đang học  
- Gửi activity-log trùng  
- Bé thoát giữa chừng  
- Session chưa kết thúc

---

### 2) Code backend chạy được

Dùng **ExpressJS hoặc NestJS**.

#### Yêu cầu tối thiểu (bắt buộc):

##### 1. GET /path/next-lesson  
→ Trả về bài học tiếp theo.

##### 2. POST /session/start  
→ Tạo session + danh sách activity mẫu.

##### 3. POST /session/:id/activity-log  
→ Ghi kết quả 1 activity.

##### 4. POST /session/:id/finish  
→ Kết thúc buổi học + cập nhật tiến độ.

#### Yêu cầu khuyến khích (không bắt buộc):
- Đăng ký/đăng nhập parent  
- JWT (nếu dùng, giải thích ngắn)  
- Phân quyền đơn giản (parent/child)  
- Upload ảnh reward (Cloudinary)  
- Real-time log (Socket.IO)  
- Redis caching  

---

### 3) Demo test

Chọn **1**:

#### Option A – Postman Collection
- Có sẵn request/response mẫu  
- Có môi trường (environment) để test nhanh

#### Option B – Mini UI đơn giản
- Một trang HTML hoặc React nhỏ  
- Gọi được 2 API: /session/start và /session/finish  
- Không cần đẹp

---

## 5. TIÊU CHÍ CHẤM ĐIỂM (TỐI ĐA 100)

| Hạng mục | Điểm |
|---------|------|
| Phân tích & scope | 20 |
| Thiết kế DB | 15 |
| Thiết kế module & API | 15 |
| Code chạy được | 15 |
| Logic session/activity | 15 |
| Edge-case & xử lý lỗi | 10 |
| Clean code | 10 |
| Bonus (socket, redis, upload) | +5 |

---

## 6. GỢI Ý LÀM BÀI TỐT

- Giữ mọi thứ **đơn giản – rõ ràng – dễ hiểu**.  
- Ưu tiên kiến trúc dễ mở rộng.  
- API phải mạch lạc, dữ liệu sạch.  
- Tài liệu nên gọn và dễ đọc.

---

## 7. CÁCH NỘP BÀI

- Gửi link GitHub repo  
- Gửi file PDF/Markdown thiết kế  
- Gửi Postman Collection hoặc mini UI  
- README.md phải có hướng dẫn chạy

---

Chúc bạn làm bài tốt!
