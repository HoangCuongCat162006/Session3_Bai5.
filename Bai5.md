# [Xuất sắc] Bài Tập Sáng Tạo - Khởi Tạo Workflow SRS Hoàn Chỉnh

# 1. Phân tích & Thiết kế nghiệp vụ

## Mô tả nghiệp vụ

Khách hàng yêu cầu:

> "Tôi muốn hệ thống tự động gợi ý các sản phẩm liên quan khi người dùng đang xem một món đồ, dựa trên lịch sử mua hàng của họ."

Mục tiêu của chức năng là tăng tỷ lệ mua hàng bằng cách cá nhân hóa danh sách sản phẩm được đề xuất.

## Input

* User ID
* Product ID đang xem
* Lịch sử mua hàng của người dùng
* Danh sách sản phẩm hiện có

## Output

* Danh sách sản phẩm đề xuất
* Mỗi sản phẩm gồm:

    * Product ID
    * Product Name
    * Price
    * Recommendation Score

---

## Luồng xử lý (ASCII Diagram)

```text
User mở trang chi tiết sản phẩm
            |
            v
Lấy Product ID đang xem
            |
            v
Kiểm tra User đã đăng nhập?
       /            \
     Yes            No
      |              |
      v              v
Lấy lịch sử      Gợi ý sản phẩm
mua hàng         cùng danh mục
      |
      v
Phân tích:
- Sản phẩm đã mua
- Danh mục yêu thích
- Tần suất mua
      |
      v
Tính điểm Recommendation Score
      |
      v
Sắp xếp theo điểm giảm dần
      |
      v
Trả về Top N sản phẩm đề xuất
```

---

# 2. Workflow Prompt cho Antigravity

## Prompt 1 - Phân tích nghiệp vụ

```text
Act as a Senior Business Analyst.

Dựa trên yêu cầu thô sau:

"Tôi muốn hệ thống tự động gợi ý các sản phẩm liên quan khi người dùng đang xem một món đồ, dựa trên lịch sử mua hàng của họ."

Hãy:

1. Xác định mục tiêu nghiệp vụ.
2. Xác định Actor.
3. Xác định Input và Output.
4. Xác định các Business Rules.
5. Xác định các Edge Cases.
6. Đề xuất Use Case tổng quát.

Xuất kết quả dưới dạng Business Analysis Report.
```

---

## Prompt 2 - Sinh Use Case Description

```text
Act as a Senior System Analyst.

Từ Business Analysis Report ở trên, hãy xây dựng Use Case Description hoàn chỉnh.

Yêu cầu gồm:

- Use Case ID
- Use Case Name
- Goal
- Primary Actor
- Preconditions
- Trigger
- Main Flow
- Alternative Flow
- Exception Flow
- Post Conditions

Trình bày theo chuẩn SRS.
```

---

## Prompt 3 - Sinh Functional Requirements

```text
Act as a Senior Solution Architect.

Dựa trên Use Case đã tạo.

Hãy sinh Functional Requirements cho module AI Product Recommendation.

Bắt buộc mô tả:

- Recommendation API
- Recommendation Engine
- Recommendation Score Calculation
- Fallback Logic
- Error Handling
- Security Requirements

Mỗi requirement phải có:

- Requirement ID
- Description
- Acceptance Criteria
```

---

## Prompt 4 - Sinh Data Dictionary

```text
Act as a Database Architect.

Hãy xây dựng Data Dictionary sơ bộ cho module AI Product Recommendation.

Bao gồm:

- User
- Product
- PurchaseHistory
- RecommendationResult

Mỗi trường phải mô tả:

- Field Name
- Data Type
- Description
- Example Value
```

---

# 3. Minh chứng thực tế (Text Log)

## User Prompt

```text
Act as a Senior Business Analyst.

Dựa trên yêu cầu:

"Tôi muốn hệ thống tự động gợi ý các sản phẩm liên quan khi người dùng đang xem một món đồ, dựa trên lịch sử mua hàng của họ."

Hãy xác định:
- Mục tiêu nghiệp vụ
- Actor
- Input
- Output
- Business Rules
- Edge Cases
```

## AI Response

```text
Business Goal

Tăng tỷ lệ chuyển đổi mua hàng bằng cách hiển thị sản phẩm phù hợp với sở thích người dùng.

Actor

- Customer
- Recommendation Engine

Inputs

- User ID
- Current Product ID
- Purchase History

Outputs

- Recommended Products

Business Rules

BR-01:
Người dùng đã đăng nhập sẽ nhận đề xuất cá nhân hóa.

BR-02:
Không đề xuất sản phẩm đã mua gần đây.

BR-03:
Ưu tiên sản phẩm cùng danh mục.

BR-04:
Ưu tiên sản phẩm có lịch sử mua chung với sản phẩm hiện tại.

Edge Cases

- User chưa có lịch sử mua hàng.
- Product đang xem đã ngừng kinh doanh.
- User chưa đăng nhập.
- Không đủ dữ liệu để tính Recommendation Score.
```

---

## User Prompt

```text
Hãy chuyển kết quả trên thành Use Case Description chuẩn SRS.
```

## AI Response

```text
Use Case ID:
UC-REC-001

Use Case Name:
Generate Product Recommendation

Primary Actor:
Customer

Preconditions:
- Product tồn tại.
- Recommendation Service hoạt động.

Trigger:
Người dùng mở trang chi tiết sản phẩm.

Main Flow:

1. User mở trang sản phẩm.
2. Hệ thống lấy Product ID.
3. Hệ thống kiểm tra trạng thái đăng nhập.
4. Hệ thống lấy lịch sử mua hàng.
5. Recommendation Engine tính điểm đề xuất.
6. Hệ thống trả về Top 10 sản phẩm phù hợp.

Alternative Flow:

A1:
Người dùng chưa đăng nhập.
→ Hiển thị sản phẩm cùng danh mục.

Exception Flow:

E1:
Recommendation Service lỗi.
→ Trả về danh sách Best Seller.

Post Conditions:

Danh sách sản phẩm đề xuất được hiển thị thành công.
```

---

## User Prompt

```text
Hãy sinh Functional Requirements và Data Dictionary cho Use Case trên.
```

## AI Response

```text
FR-001
Hệ thống phải cung cấp API lấy danh sách sản phẩm đề xuất.

FR-002
Hệ thống phải tính Recommendation Score cho mỗi sản phẩm.

FR-003
Hệ thống phải hỗ trợ fallback sang Best Seller khi Recommendation Engine không khả dụng.

FR-004
Hệ thống phải ghi log các lần sinh đề xuất.

FR-005
Hệ thống chỉ trả về các sản phẩm đang hoạt động.

Data Dictionary

Entity: RecommendationResult

recommendation_id
Type: Long
Description: ID kết quả đề xuất

user_id
Type: Long
Description: Người dùng nhận đề xuất

product_id
Type: Long
Description: Sản phẩm được đề xuất

score
Type: Double
Description: Điểm đề xuất

created_at
Type: Timestamp
Description: Thời điểm sinh kết quả
```

---

# Kết luận

Workflow trên biến một yêu cầu rất thô từ khách hàng thành bộ tài liệu SRS có cấu trúc gồm:

* Business Analysis
* Use Case Description
* Functional Requirements
* Data Dictionary

Đồng thời áp dụng quy trình phân rã yêu cầu theo từng bước để AI duy trì ngữ cảnh và tạo ra tài liệu có chất lượng cao, phù hợp với quy trình BA/SA thực tế.
