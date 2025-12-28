# 🚀 Task Management System

**Task Management** là nền tảng quản lý dự án và nhiệm vụ thông minh, được xây dựng nhằm tối ưu hóa quy trình làm việc, tự động hóa các tác vụ quản trị và nâng cao hiệu suất cho các doanh nghiệp phần mềm với quy mô vừa và nhỏ.

---

## 🎯 Project Objectives

* **Tự động hóa thông minh:** Ứng dụng AI để tự động hóa quy trình phân công nhân sự và soạn thảo báo cáo.
* **Quyết định dựa trên dữ liệu:** Gợi ý người thực hiện phù hợp nhất dựa trên kỹ năng và khối lượng công việc.
* **Minh bạch trong vận hành:** Tổ chức công việc theo cấu trúc phân tầng chặt chẽ và cơ chế phân quyền.
* **Tối ưu hóa hiệu suất:** Tích hợp vòng đời nhiệm vụ: **Giao việc ➔ Báo cáo ➔ Nhận xét ➔ Đánh giá**.

---

## 🌟 Key Features

### 🤖 Tích hợp AI & Machine Learning
* **Smart Personnel Suggestion:** Mô hình AI phân tích kỹ năng để đề xuất nhân sự tối ưu.
* **Auto-Report Generation:** Tự động tổng hợp dữ liệu thực tế để sinh báo cáo tiến độ.
* **Predictive Analytics:** Dự báo sớm các nguy cơ trễ tiến độ dự án.

### 🏗️ Quản lý công việc phân tầng
Hệ thống tổ chức dữ liệu theo mô hình 4 lớp:
**Project ➔ Phase ➔ Collection ➔ Task**

### 🛡️ Phân quyền chuyên sâu 
* **Admin:** Quản trị tổng thể.
* **Project Manager:** Điều phối nguồn lực.
* **Leader:** Giám sát thực thi.
* **Employee:** Thực hiện và báo cáo.

---

## 🛠 Tech Stack

| Thành phần | Công nghệ |
| :--- | :--- |
| **Backend** | Java 21, Spring Boot 4.0.5, Spring Security 7.0.4 |
| **AI/ML** | [Custom Models: Auto-assignment (ML) & Reporting (Fine-tuned LLM model)](https://github.com/levandung-it03/Task-Management-AI) |
| **Database** | MySQL 8.x |
| **Security** | JJWT (Stateless), BCrypt |
| **Messaging** | Java Mail Sender (Email Notifications) |

---

## 📂 Project Structure

```text
src/main/java/com/ptithcm/intern_project
├── config             # Cấu hình hệ thống & Security
├── controllers        # REST Endpoints
├── dto                # Requests & Responses
├── entities           # Database Models
├── security           # Logic JWT & RBAC
├── services           # Business Logic & AI Orchestration
└── validator          # Custom Validation