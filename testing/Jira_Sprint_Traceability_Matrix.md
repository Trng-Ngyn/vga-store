# Ma Trận Truy Xuất Jira — GitHub — Postman — White-Box/E2E (VGA Store)

**Jira Workspace:** `https://kiemchungphanmem.atlassian.net` (Project Key: `KAN`)  
**GitHub Repository:** `https://github.com/Trng-Ngyn/vga-store`  
**Postman Cloud Workspace:** `https://go.postman.co/workspace/97d41b05-8dbd-40a6-8967-289c37e31fed`

## Bảng phân công 36 Task bổ sung (6 task / thành viên — tổng 55 tasks `KAN-1..KAN-68`)

| Thành viên | Branch / Commit chính | Các Jira Task phụ trách (`KAN-33..KAN-68`) | Minh chứng thực thi & Tài liệu |
| :--- | :--- | :--- | :--- |
| **Trần Đình Trọng** | `DinhTrong`, `trong/kan-33-45-auth-bva` | `KAN-33`, `KAN-39`, `KAN-45`, `KAN-51`, `KAN-57`, `KAN-63` | `RegisterRequest.java` (5-12, 8-16), `OrderServiceWhiteBoxTest.java`, `SecurityConfig.java` (`BUG-02`), `CartService.java` (`BUG-01`), JaCoCo `75.8%` |
| **Ngô Hữu Phước** | `ngohuophuoc`, `phuoc/kan-46-54-67-postman-cloud` | `KAN-34`, `KAN-40`, `KAN-46`, `KAN-54`, `KAN-61`, `KAN-67` | `generate_postman_collection.py` (56 req / 8 folders), `AdminServiceWhiteBoxTest.java`, `ControllersAndSecurityWhiteBoxTest.java`, Postman Cloud Run |
| **Minh Hiếu Lê** | `minhhieu`, `hieu/kan-35-58-65-cfg-auth-wb` | `KAN-35`, `KAN-41`, `KAN-47`, `KAN-55`, `KAN-58`, `KAN-65` | `AuthServiceWhiteBoxTest.java`, `JwtUtilWhiteBoxTest.java`, Vitest (`5/5` + `3/3`), `FTR_Static_Analysis_And_WhiteBox.md`, `fig_06_cfg_whitebox.png` |
| **Phan Khôi** | `khoiphan`, `khoi/kan-36-52-68-e2e-report` | `KAN-36`, `KAN-42`, `KAN-48`, `KAN-52`, `KAN-60`, `KAN-68` | `CatalogServicesWhiteBoxTest.java`, `06_decision_table_and_state_transition_test.js`, E2E `20/20`, Qodana Cloud, `Bao_Cao_Du_An_Va_Kiem_Chung_Phan_Mem_VGA_Store.docx` |
| **Nguyễn Văn Huy** | `vanhuy`, `huy/kan-37-49-64-security-fixes` | `KAN-37`, `KAN-43`, `KAN-49`, `KAN-53`, `KAN-59`, `KAN-64` | Postman Folder 8 (`SQLi, XSS, Tampered JWT`), `07_admin_security_and_portal_test.js`, `CartServiceWhiteBoxTest.java`, `ProductDetail.jsx` (`BUG-03`), `Profile.jsx` (`BUG-04`), ESLint 9 |
| **Duy Vũ** | `duyvu`, `vu/kan-38-50-66-datadriven-jacoco` | `KAN-38`, `KAN-44`, `KAN-50`, `KAN-56`, `KAN-62`, `KAN-66` | Data-Driven CSV (`42 + 40 + 36` req), `PaymentUtilsWhiteBoxTest.java`, `performance_load_test.py` (`790` req), JUnit 5 (`64/64` Pass) |
