# 🌱 Green Tech Hub – GTH-Project-2026

**Nền tảng kết nối các giải pháp công nghệ bảo vệ môi trường**

---

## 📋 Thông tin dự án

| Trường | Giá trị |
|---|---|
| Project Name | Green Tech Hub (GTH) |
| Project Type | Scrum Software Project |
| Key | GTH |
| Repo | GTH-Project-2026 |
| Năm | 2026 |

---

## 🗂️ Cấu trúc thư mục

```
green-tech-hub/
├── index.html        # Landing Page chính
├── .gitignore        # Bỏ qua .vscode, node_modules, dist
└── README.md         # Tài liệu dự án
```

---

## 🔄 Git Flow – Quy trình làm việc

### Khởi tạo project
```bash
git init
git remote add origin https://github.com/<username>/GTH-Project-2026.git
```

### Cấu trúc nhánh
```
main              ← Nhánh chính (code ổn định, production)
├── feature/landing-page    ← Giao diện Hero + Solutions
└── feature/contact-form    ← Form liên hệ + Validation
```

### Quy trình commit chuẩn (kèm mã Jira)
```bash
# Làm việc trên feature branch
git checkout -b feature/landing-page
git add .
git commit -m "GTH-1: init project structure and gitignore"
git commit -m "GTH-3: add hero section with green theme"
git commit -m "GTH-4: add solutions section with 3 cards"
git push origin feature/landing-page

# Tạo Pull Request trên GitHub → Review → Merge vào main
git checkout -b feature/contact-form
git commit -m "GTH-2: add contact form with HTML structure"
git commit -m "GTH-2: add email validation and error/success states"
git push origin feature/contact-form
# → Pull Request → Merge vào main
```

### Workflow Jira
```
To Do → In Progress → Code Review → Testing → Done
```

---

## 🌐 Nội dung Website

### Sections
1. **Hero Section** – Thông điệp "Technology for a Greener Future"
2. **Solutions Section** – 3 giải pháp:
   - ☀️ Solar Energy
   - ♻️ Waste Management
   - 💧 Smart Irrigation
3. **About Section** – Thông tin về sứ mệnh
4. **Contact Form** – Thu thập thông tin đối tác (GTH-02)

### Form Validation (GTH-02)
- Kiểm tra Họ tên: tối thiểu 2 ký tự
- Kiểm tra Email: định dạng `name@domain.com`
- Kiểm tra Lời nhắn: tối thiểu 10 ký tự
- CSS Success/Error states tích hợp

---

## 🐛 Bug & Risk Log (Jira Issues)

| Loại | Mô tả | Priority | Liên kết |
|---|---|---|---|
| Bug | Form liên hệ không nhận ký tự tiếng Việt | High | Relates to GTH-02 |
| Risk | Xung đột mã nguồn khi Merge | Cao | Pull Request & Code Review |
| Risk | Giao diện vỡ trên Mobile | Trung bình | CSS Media Queries |

---

## 🛠️ Công nghệ sử dụng

- HTML5 + CSS3 (thuần, không framework)
- Google Fonts (Syne + DM Sans)
- Vanilla JavaScript (Form Validation)
- Git + GitHub

---

*© 2026 Green Tech Hub · Môn: Công cụ và Môi trường Phát triển Phần mềm*
