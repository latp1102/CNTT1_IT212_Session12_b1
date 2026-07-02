# BÀI TẬP 01: PHÂN TÍCH YÊU CẦU NGHIỆP VỤ MỞ TÀI KHOẢN NGÂN HÀNG TRỰC TUYẾN (eKYC)

## HỆ THỐNG eKYC - ABC BANK

---

## 1. ACTORS (CÁC TÁC NHÂN THAM GIA HỆ THỐNG)

### 1.1. Primary Actors (Tác nhân chính)

| ID | Actor | Mô tả vai trò |
|----|-------|---------------|
| A-01 | Khách hàng (Customer) | Người dùng cuối muốn mở tài khoản ngân hàng trực tuyến thông qua ứng dụng di động |
| A-02 | Hệ thống eKYC (eKYC System) | Hệ thống tự động xử lý quy trình mở tài khoản, xác minh danh tính |

### 1.2. Secondary Actors (Tác nhân phụ)

| ID | Actor | Mô tả vai trò |
|----|-------|---------------|
| A-03 | Hệ thống Cơ sở dữ liệu Quốc gia về Dân cư (National Population Database) | Cung cấp dữ liệu để xác minh thông tin CCCD/CMND |
| A-04 | Hệ thống OCR Engine | Xử lý nhận dạng văn bản từ ảnh CCCD |
| A-05 | Hệ thống Face Recognition Engine | Xử lý nhận diện khuôn mặt và liveness check |
| A-06 | Hệ thống Core Banking | Quản lý tài khoản ngân hàng và giao dịch |
| A-07 | Hệ thống Anti-Fraud (Chống gian lận) | Phát hiện các hành vi gian lận hoặc rủi ro |
| A-08 | Giao dịch viên (Transaction Officer) | Theo dõi các trường hợp ngoại lệ (chỉ can thiệp khi cần thiết) |

---

## 2. BUSINESS FLOW (LUỒNG NGHIỆP VỤ)

### 2.1. Main Flow (Luồng chính - Happy Path)

```
Bước 1: Khách hàng tải và cài đặt ứng dụng ABC Bank Mobile
  ↓
Bước 2: Khách hàng mở ứng dụng, chọn "Mở tài khoản mới"
  ↓
Bước 3: Khách hàng nhập thông tin cơ bản (Số điện thoại, Email)
  ↓
Bước 4: Hệ thống gửi OTP xác thực về số điện thoại
  ↓
Bước 5: Khách hàng nhập OTP để xác thực số điện thoại
  ↓
Bước 6: Khách hàng chụp ảnh mặt trước của CCCD/CMND
  ↓
Bước 7: Hệ thống OCR trích xuất thông tin từ ảnh CCCD
  ↓
Bước 8: Khách hàng chụp ảnh mặt sau của CCCD/CMND
  ↓
Bước 9: Hệ thống OCR trích xuất thông tin từ mặt sau CCCD
  ↓
Bước 10: Hệ thống hiển thị thông tin trích xuất, khách hàng xác nhận/chỉnh sửa
  ↓
Bước 11: Khách hàng thực hiện Liveness check (quét khuôn mặt theo hướng dẫn)
  ↓
Bước 12: Hệ thống Face Recognition so sánh khuôn mặt thực tế với ảnh trên CCCD
  ↓
Bước 13: Hệ thống đối chiếu thông tin với Cơ sở dữ liệu Quốc gia về Dân cư
  ↓
Bước 14: Hệ thống Anti-Fraud kiểm tra rủi ro (blacklist, device fingerprint, location)
  ↓
Bước 15: Hệ thống tự động phê duyệt nếu tất cả kiểm tra đều hợp lệ
  ↓
Bước 16: Hệ thống Core Banking cấp số tài khoản tự động
  ↓
Bước 17: Khách hàng thiết lập PIN/Password cho tài khoản
  ↓
Bước 18: Hệ thống gửi thông báo thành công và thông tin tài khoản
  ↓
Bước 19: Quy trình hoàn tất - Khách hàng có thể sử dụng tài khoản ngay lập tức
```

### 2.2. Exception Flows (Luồng ngoại lệ)

#### EF-01: OTP không hợp lệ hoặc hết hạn
- Hệ thống cho phép gửi lại OTP tối đa 3 lần
- Sau 3 lần thất bại, yêu cầu khách hàng đợi 30 phút hoặc liên hệ tổng đài

#### EF-02: Ảnh CCCD không rõ nét hoặc không hợp lệ
- Hệ thống yêu cầu chụp lại ảnh
- Sau 3 lần thất bại, hướng dẫn khách hàng liên hệ tổng đài hoặc đến quầy giao dịch

#### EF-03: Liveness check thất bại
- Hệ thống yêu cầu thực hiện lại
- Sau 3 lần thất bại, yêu cầu khách hàng đến quầy giao dịch để xác thực trực tiếp

#### EF-04: Khuôn mặt không khớp với ảnh CCCD
- Hệ thống từ chối tự động
- Khách hàng được hướng dẫn đến quầy giao dịch để xác thực thủ công

#### EF-05: Thông tin không khớp với Cơ sở dữ liệu Quốc gia
- Hệ thống từ chối tự động
- Khách hàng được yêu cầu cập nhật thông tin tại cơ quan công an trước khi mở tài khoản

#### EF-06: Phát hiện rủi ro gian lận (trong blacklist, thiết bị đáng ngờ)
- Hệ thống đánh dấu cần review thủ công
- Giao dịch viên sẽ xem xét và quyết định

#### EF-07: Khách hàng dưới 18 tuổi
- Hệ thống từ chối và thông báo yêu cầu người giám hộ hợp pháp

#### EF-08: Kết nối hệ thống bên ngoài thất bại
- Hệ thống hiển thị thông báo lỗi
- Khách hàng được yêu cầu thử lại sau hoặc đến quầy giao dịch

---

## 3. FUNCTIONAL REQUIREMENTS (YÊU CẦU CHỨC NĂNG)

### 3.1. Đăng ký và Xác thực Người dùng

| ID | Yêu cầu chức năng |
|----|------------------|
| FR-01 | Hệ thống phải cho phép khách hàng tải và cài đặt ứng dụng từ App Store/Google Play |
| FR-02 | Hệ thống phải cho phép khách hàng đăng ký số điện thoại mới |
| FR-03 | Hệ thống phải gửi OTP qua SMS để xác thực số điện thoại |
| FR-04 | Hệ thống phải xác thực OTP nhập vào trong thời gian 5 phút |
| FR-05 | Hệ thống phải giới hạn số lần nhập OTP sai tối đa 3 lần |
| FR-06 | Hệ thống phải cho phép gửi lại OTP sau 30 giây |

### 3.2. Thu thập và Xác minh CCCD

| ID | Yêu cầu chức năng |
|----|------------------|
| FR-07 | Hệ thống phải cho phép chụp ảnh mặt trước CCCD/CMND |
| FR-08 | Hệ thống phải cho phép chụp ảnh mặt sau CCCD/CMND |
| FR-09 | Hệ thống phải sử dụng OCR để trích xuất thông tin từ ảnh CCCD |
| FR-10 | Hệ thống phải trích xuất: Họ tên, Ngày sinh, Giới tính, Quốc tịch, Số CCCD, Ngày cấp, Nơi cấp |
| FR-11 | Hệ thống phải hiển thị thông tin trích xuất để khách hàng xác nhận |
| FR-12 | Hệ thống phải cho phép khách hàng chỉnh sửa thông tin nếu OCR sai |
| FR-13 | Hệ thống phải kiểm tra định dạng và tính hợp lệ của số CCCD |
| FR-14 | Hệ thống phải kiểm tra CCCD chưa hết hạn |
| FR-15 | Hệ thống phải chỉ chấp nhận CCCD/CMND chip hoặc CCCD 12 số theo quy định |

### 3.3. Liveness Check (Kiểm tra sống)

| ID | Yêu cầu chức năng |
|----|------------------|
| FR-16 | Hệ thống phải hướng dẫn khách hàng thực hiện các动作 (动作: nháy mắt, quay trái, quay phải) |
| FR-17 | Hệ thống phải ghi nhận video khuôn mặt trong quá trình liveness check |
| FR-18 | Hệ thống phải phát hiện và từ chối ảnh tĩnh, video quay lại, hoặc deepfake |
| FR-19 | Hệ thống phải phát hiện và từ chối mặt nạ, 3D mask |
| FR-20 | Hệ thống phải cho phép thực hiện lại liveness check tối đa 3 lần |

### 3.4. Đối chiếu Dữ liệu

| ID | Yêu cầu chức năng |
|----|------------------|
| FR-21 | Hệ thống phải so sánh khuôn mặt thực tế với ảnh trên CCCD (Face Matching) |
| FR-22 | Hệ thống phải kết nối với Cơ sở dữ liệu Quốc gia về Dân cư để xác minh thông tin |
| FR-23 | Hệ thống phải đối chiếu: Họ tên, Ngày sinh, Số CCCD, Giới tính |
| FR-24 | Hệ thống phải trả về kết quả đối chiếu (Khớp/Không khớp) |
| FR-25 | Hệ thống phải ghi log tất cả các yêu cầu đối chiếu dữ liệu |

### 3.5. Chống Gian lận (Anti-Fraud)

| ID | Yêu cầu chức năng |
|----|------------------|
| FR-26 | Hệ thống phải kiểm tra thiết bị của khách hàng (Device Fingerprinting) |
| FR-27 | Hệ thống phải kiểm tra vị trí địa lý (Geolocation) |
| FR-28 | Hệ thống phải kiểm tra IP address và phát hiện VPN/Proxy |
| FR-29 | Hệ thống phải kiểm tra khách hàng trong blacklist (nếu có) |
| FR-30 | Hệ thống phải phát hiện các hành vi bất thường (nhiều tài khoản từ cùng thiết bị) |
| FR-31 | Hệ thống phải tính điểm rủi ro (Risk Score) cho từng yêu cầu mở tài khoản |

### 3.6. Cấp Tài khoản Tự động

| ID | Yêu cầu chức năng |
|----|------------------|
| FR-32 | Hệ thống phải tự động phê duyệt nếu Risk Score dưới ngưỡng cho phép |
| FR-33 | Hệ thống phải tự động cấp số tài khoản từ Core Banking |
| FR-34 | Hệ thống phải tạo tài khoản thanh toán mặc định |
| FR-35 | Hệ thống phải gửi thông báo thành công qua SMS và Email |
| FR-36 | Hệ thống phải cho phép khách hàng thiết lập PIN/Password |
| FR-37 | Hệ thống phải kích hoạt tài khoản ngay lập tức sau khi hoàn tất |

### 3.7. Quản lý Hồ sơ

| ID | Yêu cầu chức năng |
|----|------------------|
| FR-38 | Hệ thống phải lưu trữ ảnh CCCD (mặt trước, mặt sau) |
| FR-39 | Hệ thống phải lưu trữ video liveness check |
| FR-40 | Hệ thống phải lưu trữ thông tin khách hàng đã xác minh |
| FR-41 | Hệ thống phải lưu trữ lịch sử các lần mở tài khoản (bao gồm cả thất bại) |
| FR-42 | Hệ thống phải cho phép giao dịch viên xem hồ sơ khi cần thiết |
| FR-43 | Hệ thống phải tự động xóa dữ liệu tạm sau quy trình hoàn tất |

### 3.8. Xử lý Ngoại lệ

| ID | Yêu cầu chức năng |
|----|------------------|
| FR-44 | Hệ thống phải hiển thị thông báo lỗi rõ ràng, dễ hiểu |
| FR-45 | Hệ thống phải cung cấp hướng dẫn xử lý cho từng lỗi |
| FR-46 | Hệ thống phải cho phép chuyển sang quy trình thủ công khi cần thiết |
| FR-47 | Hệ thống phải ghi log tất cả các lỗi ngoại lệ |

---

## 4. NON-FUNCTIONAL REQUIREMENTS (YÊU CẦU PHI CHỨC NĂNG)

### 4.1. Bảo mật (Security)

| ID | Yêu cầu phi chức năng |
|----|----------------------|
| NFR-01 | Tất cả dữ liệu truyền tải phải được mã hóa bằng TLS 1.3 |
| NFR-02 | Dữ liệu nhạy cảm (CCCD, khuôn mặt) phải được mã hóa khi lưu trữ (AES-256) |
| NFR-03 | Hệ thống phải tuân thủ tiêu chuẩn bảo mật ISO 27001 |
| NFR-04 | Hệ thống phải tuân thủ quy định về bảo mật dữ liệu cá nhân của Việt Nam (Nghị định 13/2023/NĐ-CP) |
| NFR-05 | Hệ thống phải có cơ chế xác thực đa yếu tố (MFA) cho các thao tác nhạy cảm |
| NFR-06 | Hệ thống phải thực hiện penetration test định kỳ 6 tháng/lần |
| NFR-07 | Hệ thống phải có firewall và WAF để bảo vệ khỏi các cuộc tấn công |
| NFR-08 | Hệ thống phải ghi log tất cả các thao tác của người dùng và admin |
| NFR-09 | Hệ thống phải có cơ chế phát hiện và ngăn chặn tấn công DDoS |
| NFR-10 | Khóa bí mật (API keys, encryption keys) phải được quản lý bằng HSM hoặc Key Management Service |

### 4.2. Hiệu năng (Performance)

| ID | Yêu cầu phi chức năng |
|----|----------------------|
| NFR-11 | Thời gian phản hồi của ứng dụng < 2 giây cho các thao tác cơ bản |
| NFR-12 | Thời gian xử lý OCR cho 1 ảnh CCCD < 3 giây |
| NFR-13 | Thời gian xử lý liveness check < 5 giây |
| NFR-14 | Thời gian đối chiếu với Cơ sở dữ liệu Quốc gia < 10 giây |
| NFR-15 | Tổng thời gian hoàn tất quy trình eKYC < 3 phút |
| NFR-16 | Hệ thống phải hỗ trợ 1,000 yêu cầu đồng thời (concurrent requests) |
| NFR-17 | Hệ thống phải có uptime 99.9% |
| NFR-18 | Thời gian gửi OTP < 5 giây |

### 4.3. Độ tin cậy (Reliability)

| ID | Yêu cầu phi chức năng |
|----|----------------------|
| NFR-19 | Tỷ lệ thành công của OCR > 95% |
| NFR-20 | Tỷ lệ thành công của Face Matching > 98% |
| NFR-21 | Tỷ lệ phát hiện gian lận (True Positive Rate) > 99% |
| NFR-22 | Tỷ lệ false positive (chỉnh sai người tốt) < 0.1% |
| NFR-23 | Hệ thống phải có cơ chế backup dữ liệu hàng ngày |
| NFR-24 | Hệ thống phải có Disaster Recovery Plan với RTO < 4 giờ, RPO < 15 phút |

### 4.4. Khả năng mở rộng (Scalability)

| ID | Yêu cầu phi chức năng |
|----|----------------------|
| NFR-25 | Hệ thống phải có khả năng scale theo nhu cầu (horizontal scaling) |
| NFR-26 | Hệ thống phải sử dụng microservices architecture để dễ scale |
| NFR-27 | Hệ thống phải hỗ trợ load balancing |
| NFR-28 | Hệ thống phải có khả năng xử lý 10,000 tài khoản mới/ngày |

### 4.5. Tính sẵn sàng (Availability)

| ID | Yêu cầu phi chức năng |
|----|----------------------|
| NFR-29 | Hệ thống phải có sẵn sàng 99.9% (downtime tối đa 8.76 giờ/năm) |
| NFR-30 | Hệ thống phải có cơ chế failover tự động |
| NFR-31 | Hệ thống phải được triển khai trên nhiều availability zones |

### 4.6. Trải nghiệm người dùng (Usability)

| ID | Yêu cầu phi chức năng |
|----|----------------------|
| NFR-32 | Giao diện phải thân thiện, dễ sử dụng cho người không rành công nghệ |
| NFR-33 | Hệ thống phải hỗ trợ tiếng Việt |
| NFR-34 | Hệ thống phải có hướng dẫn rõ ràng từng bước |
| NFR-35 | Hệ thống phải hỗ trợ cả iOS và Android |
| NFR-36 | Ứng dụng phải hoạt động tốt trên các thiết bị từ RAM 3GB trở lên |
| NFR-37 | Hệ thống phải hỗ trợ Dark Mode |

### 4.7. Tuân thủ quy định (Compliance)

| ID | Yêu cầu phi chức năng |
|----|----------------------|
| NFR-38 | Hệ thống phải tuân thủ Thông tư 23/2021/TT-NHNN về eKYC |
| NFR-39 | Hệ thống phải tuân thủ Luật Giao dịch điện tử |
| NFR-40 | Hệ thống phải tuân thủ Luật An ninh mạng |
| NFR-41 | Hệ thống phải được Ngân hàng Nhà nước phê duyệt trước khi triển khai |
| NFR-42 | Hệ thống phải có báo cáo định kỳ cho Ngân hàng Nhà nước |

---

## 5. ASSUMPTIONS (GIẢ ĐỊNH)

| ID | Giả định |
|----|----------|
| AS-01 | Khách hàng có smartphone với camera và kết nối internet |
| AS-02 | Khách hàng có CCCD/CMND hợp lệ còn hiệu lực |
| AS-03 | Cơ sở dữ liệu Quốc gia về Dân cư có sẵn và sẵn sàng kết nối |
| AS-04 | Khách hàng đồng ý chia sẻ dữ liệu cá nhân theo quy định |
| AS-05 | Khách hàng có số điện thoại đăng ký chính chủ |
| AS-06 | ABC Bank đã có hệ thống Core Banking hoạt động |
| AS-07 | ABC Bank đã có API kết nối với các hệ thống bên ngoài |
| AS-08 | Khách hàng đủ 18 tuổi |
| AS-09 | Khách hàng chưa có tài khoản tại ABC Bank (hoặc có thể mở thêm) |
| AS-10 | Mạng internet của khách hàng ổn định trong quá trình eKYC |

---

## 6. BUSINESS RULES (QUY TẮC NGHIỆP VỤ)

### 6.1. Quy tắc về Khách hàng

| ID | Quy tắc nghiệp vụ |
|----|-------------------|
| BR-01 | Khách hàng phải từ đủ 18 tuổi trở lên |
| BR-02 | Khách hàng phải có CCCD/CMND còn hiệu lực (chưa hết hạn) |
| BR-03 | Khách hàng phải là công dân Việt Nam |
| BR-04 | Mỗi khách hàng chỉ được mở tối đa 1 tài khoản eKYC/tháng (trừ khi được phê duyệt đặc biệt) |
| BR-05 | Khách hàng trong blacklist không được mở tài khoản eKYC |

### 6.2. Quy tắc về Giấy tờ Tùy thân

| ID | Quy tắc nghiệp vụ |
|----|-------------------|
| BR-06 | Chỉ chấp nhận CCCD 12 số hoặc CCCD gắn chip |
| BR-07 | Không chấp nhận CMND 9 số (đã hết hạn theo quy định) |
| BR-08 | Giấy tờ phải rõ nét, không bị mờ, rách, hoặc tẩy xóa |
| BR-09 | Ảnh phải được chụp trực tiếp từ camera, không được upload từ thư viện |
| BR-10 | Thông tin trên CCCD phải khớp với Cơ sở dữ liệu Quốc gia |

### 6.3. Quy tắc về Xác thực

| ID | Quy tắc nghiệp vụ |
|----|-------------------|
| BR-11 | OTP có hiệu lực trong 5 phút |
| BR-12 | OTP chỉ được gửi lại tối đa 3 lần trong 30 phút |
| BR-13 | Nhập sai OTP 3 lần sẽ bị khóa tạm thời 30 phút |
| BR-14 | Liveness check phải đạt độ tương đồng > 85% mới được chấp nhận |
| BR-15 | Face matching phải đạt độ tương đồng > 90% mới được chấp nhận |

### 6.4. Quy tắc về Phê duyệt

| ID | Quy tắc nghiệp vụ |
|----|-------------------|
| BR-16 | Risk Score < 30: Tự động phê duyệt |
| BR-17 | Risk Score 30-70: Review thủ công bởi giao dịch viên |
| BR-18 | Risk Score > 70: Từ chối tự động |
| BR-19 | Thời gian review thủ công tối đa 24 giờ làm việc |
| BR-20 | Nếu tất cả các kiểm tra đều pass, tài khoản được kích hoạt ngay lập tức |

### 6.5. Quy tắc về Tài khoản

| ID | Quy tắc nghiệp vụ |
|----|-------------------|
| BR-21 | Tài khoản eKYC mặc định có hạn mức giao dịch thấp hơn tài khoản mở tại quầy |
| BR-22 | Hạn mức chuyển khoản ngày: 5 triệu VNĐ (có thể tăng sau khi xác thực thêm) |
| BR-23 | Hạn mức số dư: Không giới hạn |
| BR-24 | Tài khoản phải được thiết lập PIN/Password trước khi sử dụng |
| BR-25 | Tài khoản eKYC có thể được nâng cấp hạn mức sau khi đến quầy xác thực |

### 6.6. Quy tắc về Lưu trữ Dữ liệu

| ID | Quy tắc nghiệp vụ |
|----|-------------------|
| BR-26 | Ảnh CCCD được lưu trữ tối thiểu 5 năm theo quy định |
| BR-27 | Video liveness check được lưu trữ tối thiểu 2 năm |
| BR-28 | Log giao dịch được lưu trữ tối thiểu 10 năm |
| BR-29 | Dữ liệu phải được xóa an toàn khi hết hạn lưu trữ |

### 6.7. Quy tắc về Hỗ trợ

| ID | Quy tắc nghiệp vụ |
|----|-------------------|
| BR-30 | Tổng đài hỗ trợ phải hoạt động 24/7 |
| BR-31 | Thời gian phản hồi khiếu nại tối đa 24 giờ |
| BR-32 | Khách hàng có thể yêu cầu xóa tài khoản bất cứ lúc nào |

---

## 7. USER STORIES

### US-01: Tải và Cài đặt Ứng dụng
**ID:** US-01  
**Title:** Tải ứng dụng ABC Bank Mobile  
**Description:** As a khách hàng mới, I want to tải và cài đặt ứng dụng ABC Bank Mobile, so that tôi có thể bắt đầu quy trình mở tài khoản trực tuyến.  
**Acceptance Criteria:**
- [ ] Ứng dụng có sẵn trên App Store và Google Play
- [ ] Ứng dụng tương thích với iOS 12+ và Android 8+
- [ ] Quá trình cài đặt hoàn tất trong vòng 2 phút
- [ ] Ứng dụng yêu cầu các quyền cần thiết (camera, storage)
**Priority:** High

### US-02: Đăng ký Số điện thoại
**ID:** US-02  
**Title:** Đăng ký số điện thoại mới  
**Description:** As a khách hàng mới, I want to đăng ký số điện thoại của tôi, so that hệ thống có thể xác thực danh tính của tôi.  
**Acceptance Criteria:**
- [ ] Form nhập số điện thoại hiển thị rõ ràng
- [ ] Hệ thống kiểm tra định dạng số điện thoại Việt Nam
- [ ] OTP được gửi trong vòng 5 giây
- [ ] OTP có hiệu lực trong 5 phút
**Priority:** High

### US-03: Xác thực OTP
**ID:** US-03  
**Title:** Nhập OTP để xác thực  
**Description:** As a khách hàng, I want to nhập OTP nhận được qua SMS, so rằng tôi có thể xác minh số điện thoại thuộc về tôi.  
**Acceptance Criteria:**
- [ ] Form nhập OTP gồm 6 số
- [ ] Hệ thống đếm ngược thời gian hiệu lực của OTP
- [ ] Cho phép gửi lại OTP sau 30 giây
- [ ] Hiển thị thông báo khi OTP sai hoặc hết hạn
**Priority:** High

### US-04: Chụp ảnh CCCD Mặt trước
**ID:** US-04  
**Title:** Chụp ảnh mặt trước CCCD  
**Description:** As a khách hàng, I want to chụp ảnh mặt trước CCCD của tôi, so rằng hệ thống có thể trích xuất thông tin cá nhân.  
**Acceptance Criteria:**
- [ ] Camera tự động mở khi chọn chức năng
- [ ] Hệ thống hiển thị khung hướng dẫn để căn chỉnh CCCD
- [ ] Hệ thống tự động chụp khi CCCD nằm trong khung và đủ sáng
- [ ] Cho phép xem lại và chụp lại nếu không hài lòng
**Priority:** High

### US-05: Chụp ảnh CCCD Mặt sau
**ID:** US-05  
**Title:** Chụp ảnh mặt sau CCCD  
**Description:** As a khách hàng, I want to chụp ảnh mặt sau CCCD của tôi, so rằng hệ thống có thể trích xuất ngày cấp và nơi cấp.  
**Acceptance Criteria:**
- [ ] Camera tự động mở sau khi chụp mặt trước
- [ ] Hệ thống hiển thị khung hướng dẫn tương tự
- [ ] Hệ thống tự động chụp khi CCCD nằm trong khung
- [ ] Cho phép chụp lại nếu cần
**Priority:** High

### US-06: Xác nhận Thông tin Trích xuất
**ID:** US-06  
**Title:** Xác nhận thông tin từ CCCD  
**Description:** As a khách hàng, I want to xem và xác nhận thông tin được trích xuất từ CCCD, so rằng tôi có thể đảm bảo thông tin chính xác.  
**Acceptance Criteria:**
- [ ] Hệ thống hiển thị tất cả thông tin trích xuất
- [ ] Cho phép chỉnh sửa thông tin nếu OCR sai
- [ ] Các trường bắt buộc được đánh dấu rõ ràng
- [ ] Nút "Tiếp tục" chỉ active khi thông tin hợp lệ
**Priority:** High

### US-07: Thực hiện Liveness Check
**ID:** US-07  
**Title:** Thực hiện kiểm tra khuôn mặt sống  
**Description:** As a khách hàng, I want to thực hiện các动作 theo hướng dẫn để chứng minh tôi là người thật, so rằng hệ thống có thể ngăn chặn gian lận.  
**Acceptance Criteria:**
- [ ] Hệ thống hiển thị hướng dẫn rõ ràng bằng tiếng Việt
- [ ] Hệ thống yêu cầu thực hiện 3动作 khác nhau (nháy mắt, quay trái, quay phải)
- [ ] Hệ thống cung cấp phản hồi thời gian thực
- [ ] Cho phép thực hiện lại nếu thất bại
**Priority:** High

### US-08: Nhận Kết quả Phê duyệt
**ID:** US-08  
**Title:** Nhận kết quả mở tài khoản  
**Description:** As a khách hàng, I want to nhận kết quả phê duyệt ngay lập tức, so rằng tôi biết quy trình thành công hay thất bại.  
**Acceptance Criteria:**
- [ ] Hệ thống hiển thị kết quả trong vòng 10 giây sau khi hoàn tất
- [ ] Thành công: Hiển thị số tài khoản và hướng dẫn tiếp theo
- [ ] Thất bại: Hiển thị lý do và hướng dẫn xử lý
- [ ] Gửi thông báo qua SMS và Email
**Priority:** High

### US-09: Thiết lập PIN/Password
**ID:** US-09  
**Title:** Thiết lập mật khẩu tài khoản  
**Description:** As a khách hàng, I want to thiết lập PIN hoặc Password cho tài khoản của tôi, so rằng tôi có thể bảo vệ tài khoản.  
**Acceptance Criteria:**
- [ ] Hệ thống yêu cầu nhập PIN 6 số hoặc Password
- [ ] Hệ thống yêu cầu xác nhận lại PIN/Password
- [ ] Hệ thống kiểm tra độ mạnh của Password
- [ ] Hệ thống hiển thị hướng dẫn đặt mật khẩu an toàn
**Priority:** High

### US-10: Bắt đầu Sử dụng Tài khoản
**ID:** US-10  
**Title:** Sử dụng tài khoản ngay lập tức  
**Description:** As a khách hàng, I want có thể sử dụng tài khoản ngay sau khi mở thành công, so rằng tôi có thể thực hiện giao dịch ngay.  
**Acceptance Criteria:**
- [ ] Tài khoản được kích hoạt ngay lập tức
- [ ] Khách hàng có thể đăng nhập ngay
- [ ] Khách hàng có thể xem số dư
- [ ] Khách hàng có thể chuyển khoản trong hạn mức cho phép
**Priority:** High

### US-11: Xử lý Lỗi Kết nối
**ID:** US-11  
**Title:** Xử lý khi kết nối thất bại  
**Description:** As a khách hàng, I want nhận thông báo rõ ràng khi kết nối thất bại, so rằng tôi biết phải làm gì.  
**Acceptance Criteria:**
- [ ] Hệ thống hiển thị thông báo lỗi thân thiện
- [ ] Hệ thống cung cấp nút "Thử lại"
- [ ] Hệ thống cung cấp số tổng đài hỗ trợ
- [ ] Hệ thống lưu trạng thái hiện tại để khách hàng tiếp tục sau
**Priority:** Medium

### US-12: Liên hệ Hỗ trợ
**ID:** US-12  
**Title:** Liên hệ tổng đài hỗ trợ  
**Description:** As a khách hàng gặp khó khăn, I want có thể liên hệ tổng đài hỗ trợ trực tiếp từ ứng dụng, so rằng tôi được giúp đỡ kịp thời.  
**Acceptance Criteria:**
- [ ] Nút "Liên hệ hỗ trợ" hiển thị trên mọi màn hình
- [ ] Cho phép gọi điện trực tiếp
- [ ] Cho phép chat trực tiếp
- [ ] Hiển thị số tổng đài 24/7
**Priority:** Medium

---

## 8. USE CASES

### UC-01: Mở Tài khoản eKYC
**ID:** UC-01  
**Name:** Mở tài khoản eKYC  
**Actor:** Khách hàng, Hệ thống eKYC, Hệ thống Core Banking  
**Description:** Khách hàng thực hiện quy trình mở tài khoản ngân hàng hoàn toàn trực tuyến thông qua eKYC  

**Pre-conditions:**
- Khách hàng đã cài đặt ứng dụng ABC Bank Mobile
- Khách hàng có CCCD/CMND hợp lệ
- Khách hàng có kết nối internet
- Khách hàng đủ 18 tuổi

**Main Flow:**
1. Khách hàng mở ứng dụng và chọn "Mở tài khoản mới"
2. Khách hàng nhập số điện thoại
3. Hệ thống gửi OTP về số điện thoại
4. Khách hàng nhập OTP để xác thực
5. Hệ thống xác thực OTP thành công
6. Khách hàng chụp ảnh mặt trước CCCD
7. Hệ thống OCR trích xuất thông tin từ mặt trước
8. Khách hàng chụp ảnh mặt sau CCCD
9. Hệ thống OCR trích xuất thông tin từ mặt sau
10. Hệ thống hiển thị thông tin trích xuất
11. Khách hàng xác nhận thông tin
12. Khách hàng thực hiện liveness check
13. Hệ thống face matching so sánh khuôn mặt
14. Hệ thống đối chiếu với Cơ sở dữ liệu Quốc gia
15. Hệ thống kiểm tra rủi ro (Anti-Fraud)
16. Hệ thống đánh giá Risk Score
17. Nếu Risk Score < 30, hệ thống tự động phê duyệt
18. Hệ thống gọi Core Banking cấp tài khoản
19. Core Banking trả về số tài khoản
20. Khách hàng thiết lập PIN/Password
21. Hệ thống kích hoạt tài khoản
22. Hệ thống gửi thông báo thành công

**Alternative Flows:**
- **A1:** OTP không hợp lệ - Quay lại bước 3, tối đa 3 lần
- **A2:** Ảnh CCCD không rõ nét - Yêu cầu chụp lại, tối đa 3 lần
- **A3:** Liveness check thất bại - Yêu cầu thực hiện lại, tối đa 3 lần
- **A4:** Face matching không khớp - Từ chối, hướng dẫn đến quầy
- **A5:** Thông tin không khớp Cơ sở dữ liệu - Từ chối, yêu cầu cập nhật
- **A6:** Risk Score 30-70 - Chuyển sang review thủ công
- **A7:** Risk Score > 70 - Từ chối tự động

**Post-conditions:**
- Tài khoản được tạo và kích hoạt (nếu thành công)
- Hồ sơ khách hàng được lưu trữ
- Thông báo được gửi cho khách hàng

---

### UC-02: Gửi và Xác thực OTP
**ID:** UC-02  
**Name:** Gửi và xác thực OTP  
**Actor:** Khách hàng, Hệ thống eKYC  
**Description:** Hệ thống gửi OTP về số điện thoại và khách hàng nhập để xác thực  

**Pre-conditions:**
- Khách hàng đã nhập số điện thoại hợp lệ

**Main Flow:**
1. Hệ thống tạo OTP 6 số ngẫu nhiên
2. Hệ thống gửi OTP qua SMS
3. Khách hàng nhận OTP
4. Khách hàng nhập OTP vào ứng dụng
5. Hệ thống kiểm tra OTP có hợp lệ
6. Hệ thống kiểm tra OTP chưa hết hạn
7. Hệ thống xác thực thành công

**Alternative Flows:**
- **A1:** OTP sai - Hiển thị thông báo, cho phép nhập lại
- **A2:** OTP hết hạn - Yêu cầu gửi lại OTP
- **A3:** Nhập sai 3 lần - Khóa tạm thời 30 phút

**Post-conditions:**
- Số điện thoại được xác thực
- Khách hàng được phép tiếp tục quy trình

---

### UC-03: Xác minh CCCD
**ID:** UC-03  
**Name:** Xác minh CCCD  
**Actor:** Khách hàng, Hệ thống eKYC, Hệ thống OCR  
**Description:** Khách hàng chụp ảnh CCCD và hệ thống trích xuất thông tin  

**Pre-conditions:**
- Khách hàng đã xác thực số điện thoại

**Main Flow:**
1. Hệ thống mở camera
2. Hệ thống hiển thị khung hướng dẫn
3. Khách hàng chụp ảnh mặt trước CCCD
4. Hệ thống OCR trích xuất thông tin mặt trước
5. Khách hàng chụp ảnh mặt sau CCCD
6. Hệ thống OCR trích xuất thông tin mặt sau
7. Hệ thống hợp nhất thông tin
8. Hệ thống hiển thị thông tin để xác nhận
9. Khách hàng xác nhận thông tin

**Alternative Flows:**
- **A1:** Ảnh không rõ nét - Yêu cầu chụp lại
- **A2:** OCR thất bại - Yêu cầu chụp lại
- **A3:** Thông tin không hợp lệ - Yêu cầu chỉnh sửa

**Post-conditions:**
- Thông tin CCCD được trích xuất và xác nhận
- Ảnh CCCD được lưu trữ

---

### UC-04: Liveness Check
**ID:** UC-04  
**Name:** Kiểm tra khuôn mặt sống  
**Actor:** Khách hàng, Hệ thống eKYC, Hệ thống Face Recognition  
**Description:** Khách hàng thực hiện các动作 để chứng minh là người thật  

**Pre-conditions:**
- Khách hàng đã xác minh CCCD

**Main Flow:**
1. Hệ thống mở camera mặt trước
2. Hệ thống hiển thị hướng dẫn动作 1 (nháy mắt)
3. Khách hàng thực hiện动作 1
4. Hệ thống ghi nhận và kiểm tra
5. Hệ thống hiển thị hướng dẫn动作 2 (quay trái)
6. Khách hàng thực hiện动作 2
7. Hệ thống ghi nhận và kiểm tra
8. Hệ thống hiển thị hướng dẫn动作 3 (quay phải)
9. Khách hàng thực hiện动作 3
10. Hệ thống ghi nhận và kiểm tra
11. Hệ thống xác nhận liveness check thành công

**Alternative Flows:**
- **A1:** Khách hàng không thực hiện đúng - Yêu cầu thực hiện lại
- **A2:** Phát hiện ảnh/video - Từ chối, yêu cầu thực hiện lại
- **A3:** Thất bại 3 lần - Hướng dẫn đến quầy giao dịch

**Post-conditions:**
- Video liveness check được lưu trữ
- Khuôn mặt được xác nhận là người thật

---

### UC-05: Face Matching
**ID:** UC-05  
**Name:** So sánh khuôn mặt  
**Actor:** Hệ thống eKYC, Hệ thống Face Recognition  
**Description:** Hệ thống so sánh khuôn mặt thực tế với ảnh trên CCCD  

**Pre-conditions:**
- Liveness check đã thành công
- Ảnh CCCD đã được trích xuất

**Main Flow:**
1. Hệ thống lấy ảnh khuôn mặt từ liveness check
2. Hệ thống lấy ảnh từ CCCD
3. Hệ thống thực hiện face matching
4. Hệ thống tính toán độ tương đồng
5. Nếu độ tương đồng > 90%, chấp nhận
6. Nếu độ tương đồng < 90%, từ chối

**Alternative Flows:**
- **A1:** Độ tương đồng 85-90% - Yêu cầu thực hiện lại liveness check
- **A2:** Độ tương đồng < 85% - Từ chối, hướng dẫn đến quầy

**Post-conditions:**
- Kết quả face matching được ghi nhận
- Quy trình tiếp tục hoặc dừng tùy kết quả

---

### UC-06: Đối chiếu Cơ sở dữ liệu Quốc gia
**ID:** UC-06  
**Name:** Đối chiếu dữ liệu quốc gia  
**Actor:** Hệ thống eKYC, Cơ sở dữ liệu Quốc gia về Dân cư  
**Description:** Hệ thống đối chiếu thông tin khách hàng với Cơ sở dữ liệu Quốc gia  

**Pre-conditions:**
- Thông tin CCCD đã được trích xuất
- Face matching đã thành công

**Main Flow:**
1. Hệ thống chuẩn bị request với thông tin CCCD
2. Hệ thống gọi API Cơ sở dữ liệu Quốc gia
3. Cơ sở dữ liệu Quốc gia trả về thông tin
4. Hệ thống so sánh: Họ tên, Ngày sinh, Số CCCD, Giới tính
5. Nếu tất cả khớp, chấp nhận
6. Nếu có trường không khớp, từ chối

**Alternative Flows:**
- **A1:** Kết nối thất bại - Yêu cầu thử lại sau
- **A2:** Thông tin không tồn tại - Từ chối, yêu cầu kiểm tra CCCD
- **A3:** Timeout - Yêu cầu thử lại sau

**Post-conditions:**
- Kết quả đối chiếu được ghi nhận
- Quy trình tiếp tục hoặc dừng tùy kết quả

---

### UC-07: Kiểm tra Rủi ro (Anti-Fraud)
**ID:** UC-07  
**Name:** Kiểm tra rủi ro gian lận  
**Actor:** Hệ thống eKYC, Hệ thống Anti-Fraud  
**Description:** Hệ thống đánh giá rủi ro của yêu cầu mở tài khoản  

**Pre-conditions:**
- Đối chiếu dữ liệu quốc gia thành công

**Main Flow:**
1. Hệ thống thu thập device fingerprint
2. Hệ thống kiểm tra vị trí địa lý
3. Hệ thống kiểm tra IP address
4. Hệ thống kiểm tra blacklist
5. Hệ thống kiểm tra hành vi bất thường
6. Hệ thống tính toán Risk Score
7. Hệ thống phân loại: Low/Medium/High risk

**Alternative Flows:**
- **A1:** Trong blacklist - Từ chối ngay lập tức
- **A2:** Device đáng ngờ - Tăng Risk Score
- **A3:** VPN/Proxy detected - Tăng Risk Score

**Post-conditions:**
- Risk Score được xác định
- Quy trình tiếp tục theo Risk Score

---

### UC-08: Cấp Tài khoản Tự động
**ID:** UC-08  
**Name:** Cấp tài khoản tự động  
**Actor:** Hệ thống eKYC, Hệ thống Core Banking  
**Description:** Hệ thống tự động cấp tài khoản khi tất cả kiểm tra pass  

**Pre-conditions:**
- Risk Score < 30 (Low risk)
- Tất cả các kiểm tra khác thành công

**Main Flow:**
1. Hệ thống chuẩn bị request mở tài khoản
2. Hệ thống gọi API Core Banking
3. Core Banking tạo tài khoản mới
4. Core Banking cấp số tài khoản
5. Core Banking trả về thông tin tài khoản
6. Hệ thống lưu thông tin tài khoản
7. Hệ thống thông báo cho khách hàng

**Alternative Flows:**
- **A1:** Core Banking lỗi - Thử lại tối đa 3 lần
- **A2:** Timeout - Thử lại sau

**Post-conditions:**
- Tài khoản được tạo
- Số tài khoản được cấp

---

### UC-09: Review Thủ công
**ID:** UC-09  
**Name:** Review thủ công bởi giao dịch viên  
**Actor:** Giao dịch viên, Hệ thống eKYC  
**Description:** Giao dịch viên review các trường hợp rủi ro trung bình  

**Pre-conditions:**
- Risk Score 30-70 (Medium risk)

**Main Flow:**
1. Hệ thống đánh dấu yêu cầu cần review
2. Hệ thống gửi thông báo cho giao dịch viên
3. Giao dịch viên xem hồ sơ
4. Giao dịch viên kiểm tra các thông tin
5. Giao dịch viên quyết định: Phê duyệt hoặc Từ chối
6. Giao dịch viên ghi nhận lý do
7. Hệ thống cập nhật trạng thái

**Alternative Flows:**
- **A1:** Phê duyệt - Tiếp tục quy trình cấp tài khoản
- **A2:** Từ chối - Thông báo cho khách hàng lý do

**Post-conditions:**
- Quyết định được ghi nhận
- Khách hàng nhận thông báo

---

### UC-10: Thiết lập Bảo mật Tài khoản
**ID:** UC-10  
**Name:** Thiết lập PIN/Password  
**Actor:** Khách hàng, Hệ thống eKYC, Hệ thống Core Banking  
**Description:** Khách hàng thiết lập bảo mật cho tài khoản mới  

**Pre-conditions:**
- Tài khoản đã được cấp

**Main Flow:**
1. Hệ thống yêu cầu khách hàng thiết lập PIN/Password
2. Khách hàng nhập PIN/Password
3. Khách hàng xác nhận lại PIN/Password
4. Hệ thống kiểm tra khớp
5. Hệ thống kiểm tra độ mạnh
6. Hệ thống gửi yêu cầu đến Core Banking
7. Core Banking thiết lập bảo mật
8. Hệ thống kích hoạt tài khoản

**Alternative Flows:**
- **A1:** PIN/Password không khớp - Yêu cầu nhập lại
- **A2:** Password quá yếu - Yêu cầu đặt password mạnh hơn

**Post-conditions:**
- Tài khoản được bảo vệ
- Tài khoản sẵn sàng sử dụng

---

## 9. KẾT LUẬN

Tài liệu này đã phân tích toàn diện hệ thống eKYC cho ABC Bank, bao gồm:
- 8 tác nhân tham gia hệ thống
- Luồng nghiệp vụ chính và 8 luồng ngoại lệ
- 47 yêu cầu chức năng
- 42 yêu cầu phi chức năng
- 10 giả định hệ thống
- 32 quy tắc nghiệp vụ
- 12 User Stories
- 10 Use Cases

Hệ thống được thiết kế với mục tiêu "Zero manual operation", giảm thiểu tối đa sự can thiệp của giao dịch viên, đồng thời đảm bảo bảo mật, tuân thủ quy định và mang lại trải nghiệm tốt cho khách hàng.

---

**Người thực hiện:** [Tên sinh viên]  
**Ngày thực hiện:** [Ngày tháng năm]  
**Môn học:** [Tên môn học]
