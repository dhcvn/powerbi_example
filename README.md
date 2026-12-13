# Power BI Dashboard Examples

Thư mục này tổng hợp **2 dự án Power BI Dashboard mẫu** về dữ liệu y tế công cộng và dịch tễ học, được xây dựng theo kiến trúc **Star Schema** kèm file nguồn dữ liệu đã chuẩn hóa (`.xlsx`) và file báo cáo hoàn chỉnh (`.pbix`).

---

## 1. Vietnam TB Epidemiology Dashboard (`TB_VN_epidemiology/`)

Dashboard giám sát dịch tễ học bệnh **Lao tại Việt Nam** (3 trang) sử dụng dữ liệu từ **WHO Global Tuberculosis Programme** (ban hành tháng 11/2026).

- **Phạm vi dữ liệu:** Gánh nặng & tử vong (`2000–2025`), thông báo ca bệnh (`1980–2025`), cấu trúc tuổi–giới & yếu tố nguy cơ (`2025`), Lao kháng thuốc MDR/RR-TB & dự phòng TPT (`2015–2025`), kết quả điều trị (`2012–2024`).
- **Tài liệu & file chính:**
  - Báo cáo Power BI: [`TB_VN_epidemiology/VNM_TBdashboard.pbix`](./TB_VN_epidemiology/VNM_TBdashboard.pbix)
  - Dữ liệu Star Schema: [`TB_VN_epidemiology/tb_vietnam_star_schema.xlsx`](./TB_VN_epidemiology/tb_vietnam_star_schema.xlsx)
  - Chi tiết dự án: [`TB_VN_epidemiology/README.md`](./TB_VN_epidemiology/README.md)
- **Ảnh xem trước:**

| Page 1 — Burden & Surveillance | Page 2 — Demographics & Risk | Page 3 — MDR-TB & Outcomes |
| :---: | :---: | :---: |
| ![TB Page 1](./TB_VN_epidemiology/img/page01.png) | ![TB Page 2](./TB_VN_epidemiology/img/page02.png) | ![TB Page 3](./TB_VN_epidemiology/img/page03.png) |

---

## 2. Global Age-Specific Mortality Dashboard (`global_mortality_2010/`)

Dashboard điều hành **1 trang (One-Page Executive Dashboard)** phân tích **tử vong toàn cầu theo nhóm tuổi và giới tính (1970–2010)** tại **187 quốc gia** từ nghiên cứu **IHME Global Burden of Disease Study 2010 (GBD 2010)**.

- **Phạm vi dữ liệu:** `1970, 1980, 1990, 2000, 2010` × `187 quốc gia` × `20 nhóm tuổi` × `Nam/Nữ`.
- **Điểm nổi bật (2010 vs. 1970):** Tổng số ca tử vong tăng lên `52,64 triệu` do dân số tăng gần gấp đôi, nhưng **tỷ suất tử vong thô (CDR)** giảm mạnh **-34,8%** (từ `1.174,7` xuống `766,0` / 100.000 dân); tỷ trọng tử vong dưới 5 tuổi giảm từ **37,9%** xuống **13,0%**, trong khi nhóm cao tuổi (70+) tăng từ **22,4%** lên **42,8%**.
- **Tài liệu & file chính:**
  - Báo cáo Power BI: [`global_mortality_2010/global_mortality_2010.pbix`](./global_mortality_2010/global_mortality_2010.pbix)
  - Dữ liệu Star Schema: [`global_mortality_2010/global_mortality_star_schema.xlsx`](./global_mortality_2010/global_mortality_star_schema.xlsx)
  - Dữ liệu gốc CSV: [`global_mortality_2010/IHME_GBD_2010_MORTALITY_AGE_SPECIFIC_BY_COUNTRY_1970_2010.csv`](./global_mortality_2010/IHME_GBD_2010_MORTALITY_AGE_SPECIFIC_BY_COUNTRY_1970_2010.csv)
- **Ảnh xem trước:**

![Global Mortality Page 1](./global_mortality_2010/img/page1.png)

---
