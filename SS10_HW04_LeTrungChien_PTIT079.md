# BÀI 4: XÂY DỰNG YÊU CẦU PHI CHỨC NĂNG (NFR)

## 1. Prompt thiết kế cho Antigravity

```text
Role:
Bạn là Senior Solution Architect và System Analyst với kinh nghiệm thiết kế kiến trúc hệ thống thương mại điện tử có lưu lượng truy cập lớn.

Objective:
Xây dựng tài liệu Non-Functional Requirements (NFR) cho hệ thống Guai-api nhằm đáp ứng yêu cầu vận hành trong các đợt traffic cao.

Context:
- Hệ thống Guai-api sử dụng Spring Boot.
- Cơ sở dữ liệu sử dụng MySQL.
- Xác thực người dùng bằng JWT.
- Hệ thống cung cấp API tra cứu sản phẩm.
- Hệ thống dự kiến phục vụ lượng truy cập lớn trong các sự kiện khuyến mãi.

Constraints:
1. Phân tích và đưa ra chỉ tiêu kỹ thuật cụ thể cho:
   - Response Time của các API tra cứu sản phẩm.
   - Hiệu năng cơ sở dữ liệu MySQL.
   - Độ trễ và bảo mật của JWT Authentication.

2. Đối với Database:
   - Đề xuất chiến lược Indexing.
   - Xác định các cột nên tạo Index.
   - Đưa ra mục tiêu truy vấn.

3. Đối với JWT:
   - Đưa ra thời gian xác thực.
   - Quy định thời gian hết hạn token.
   - Đề xuất cơ chế bảo mật.

4. Các chỉ tiêu phải đo lường được.
5. Viết theo chuẩn SRS.
6. Không viết code.

Output Format:
Xuất kết quả dưới dạng bảng Markdown gồm:
- ID
- Category
- Requirement
- Metric
- Acceptance Criteria
```

---

# 2. Bảng tài liệu NFR

| ID     | Category        | Requirement                                    | Metric                       | Acceptance Criteria                        |
| ------ | --------------- | ---------------------------------------------- | ---------------------------- | ------------------------------------------ |
| NFR-01 | Performance     | API tra cứu sản phẩm phải phản hồi nhanh       | ≤ 2 giây                     | 95% request hoàn thành dưới 2 giây         |
| NFR-02 | Performance     | API tìm kiếm sản phẩm phải hỗ trợ tải cao      | 500 request/giây             | Không vượt quá thời gian phản hồi quy định |
| NFR-03 | Scalability     | Hệ thống phải xử lý đồng thời nhiều người dùng | 1000 người dùng đồng thời    | Không xảy ra lỗi quá tải                   |
| NFR-04 | Database        | Bảng Product phải được đánh Index              | Index trên product_id        | Thời gian truy vấn dưới 100 ms             |
| NFR-05 | Database        | Các trường name, category_id phải được Index   | Index đơn hoặc Index kết hợp | Tối ưu truy vấn tìm kiếm                   |
| NFR-06 | Database        | Truy vấn MySQL phải được tối ưu                | ≤ 100 ms                     | 95% truy vấn đạt yêu cầu                   |
| NFR-07 | Security        | JWT phải được xác thực trước mọi request       | 100% API bảo vệ              | Không cho phép truy cập trái phép          |
| NFR-08 | Security        | Thời gian xác thực JWT phải thấp               | ≤ 50 ms                      | Không gây chậm API                         |
| NFR-09 | Security        | JWT phải có thời gian hết hạn                  | 15–30 phút                   | Token hết hạn phải bị từ chối              |
| NFR-10 | Security        | Refresh Token phải được hỗ trợ                 | 7 ngày                       | Người dùng có thể cấp token mới            |
| NFR-11 | Availability    | Hệ thống phải hoạt động ổn định                | Uptime ≥ 99.9%               | Không gián đoạn dịch vụ                    |
| NFR-12 | Logging         | Các sự kiện bảo mật phải được ghi log          | 100% sự kiện xác thực        | Hỗ trợ kiểm tra và giám sát                |
| NFR-13 | Reliability     | Hệ thống phải xử lý lỗi an toàn                | Không lộ thông tin hệ thống  | Trả về mã lỗi phù hợp                      |
| NFR-14 | Maintainability | Cấu hình JWT và Database phải dễ thay đổi      | Thông qua file cấu hình      | Không cần sửa mã nguồn                     |

---

## Kết luận

Các NFR trên giúp hệ thống Guai-api:

* Đảm bảo tốc độ phản hồi khi lượng truy cập tăng cao.
* Tối ưu hiệu suất MySQL thông qua chiến lược Indexing.
* Giảm độ trễ xác thực JWT.
* Tăng cường bảo mật và tính sẵn sàng của hệ thống.
* Đáp ứng yêu cầu vận hành trong các sự kiện có lưu lượng lớn.
