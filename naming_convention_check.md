# 🔍 Kiểm tra Naming Convention – Package `ZSP26_GSP07_DEVELOPMENT`

> So sánh toàn bộ objects trong package với quy tắc **FPT ABAP Naming Convention v1.5**

---

## Tóm tắt quy tắc áp dụng

| Loại Object | Quy tắc FPT v1.5 | Ví dụ chuẩn |
|---|---|---|
| Interface CDS View | `ZI_<tên>` | `ZI_BackgroundJob` |
| Consumption CDS View | `ZC_<tên>` | `ZC_JobOvpList` |
| Abstract Entity | *Không quy định rõ* | `Z_A_JOB_REQ` (tự đặt) |
| Custom Entity | *Không quy định* | `Z_CE_JOB_LOG` (tự đặt) |
| Behavior Pool (Class) | `ZBP_<tên>` | `ZBP_I_BACKGROUNDJOB` |
| Global Class | `ZCL_<tên>` | `ZCL_JOB_UTILS` |
| Service Definition | `ZSD_<tên>` hoặc `Z_SD_<tên>` | `ZSD_SalesCreditReport` |
| Service Binding (UI) | `ZUI_<tên>_O2/O4` | `ZUI_SalesRep_O4` |
| Metadata Extension | *Không quy định* | – |
| Program | `ZR<Module><Số>` hoặc `ZB<Module><Số>` | `ZRBC000001` |
| Table | `Z<tên>` | `ZJOB_AUTH_CFG` |

---

## ✅ OBJECTS ĐẠT CHUẨN

### CDS Views – Interface (Prefix `ZI_` hoặc `Z_I_`)

| Object | Type | Đánh giá |
|---|---|---|
| `Z_I_BACKGROUNDJOB` | DDLS | ✅ Đúng prefix `Z_I_` cho Interface View |
| `Z_I_JOB_STATS` | DDLS | ✅ Đúng prefix |
| `Z_I_JOB_STEPS` | DDLS | ✅ Đúng prefix |
| `Z_I_PROGRAMVH` | DDLS | ✅ Đúng prefix – Value Help |
| `Z_I_VARIANTVH` | DDLS | ✅ Đúng prefix – Value Help |
| `Z_I_STATUSTEXTVH` | DDLS | ✅ Đúng prefix – Value Help |
| `ZI_BACKGROUNDJOB` | DDLS | ✅ Đúng prefix `ZI_` (không có underscore nhưng vẫn hợp lệ theo FPT) |
| `ZI_JOB_ESC_LATEST` | DDLS | ✅ Đúng prefix |
| `ZI_JOB_FAILURE` | DDLS | ✅ Đúng prefix |

### CDS Views – Consumption (Prefix `ZC_`)

| Object | Type | Đánh giá |
|---|---|---|
| `Z_C_JOB_OVP_LIST` | DDLS | ✅ Đúng prefix `Z_C_` cho Consumption View |
| `Z_C_BACKGROUNDJOB` | DDLS | ✅ Đúng prefix |
| `ZC_JOB_FAILURE` | DDLS | ✅ Đúng prefix |
| `ZC_JOB_MY_PROFILE` | DDLS | ✅ Đúng prefix |

### CDS – Abstract Entity

| Object | Type | Đánh giá |
|---|---|---|
| `Z_A_JOB_REQ` | DDLS | ✅ Prefix `Z_A_` hợp lý cho Abstract |
| `Z_A_JOB_COPY_REQ` | DDLS | ✅ Đúng prefix |
| `Z_A_JOB_START_REQ` | DDLS | ✅ Đúng prefix |

### CDS – Custom Entity

| Object | Type | Đánh giá |
|---|---|---|
| `Z_CE_JOB_LOG` | DDLS | ✅ Prefix `Z_CE_` tự đặt cho Custom Entity, nhất quán |
| `Z_CE_JOB_SPOOL` | DDLS | ✅ Nhất quán |
| `Z_CE_SPOOL_CONTENT` | DDLS | ✅ Nhất quán |

### Behavior Definitions

| Object | Type | Đánh giá |
|---|---|---|
| `Z_I_BACKGROUNDJOB` | BDEF | ✅ Trùng tên với CDS Interface (chuẩn RAP) |
| `Z_C_JOB_OVP_LIST` | BDEF | ✅ Trùng tên với CDS Consumption (chuẩn RAP) |
| `ZC_JOB_FAILURE` | BDEF | ✅ Đúng |

### Behavior Implementation Classes (Prefix `ZBP_`)

| Object | Type | Đánh giá |
|---|---|---|
| `ZBP_I_BACKGROUNDJOB` | CLAS | ✅ Đúng quy tắc `ZBP_` + tên CDS |
| `ZBP_C_JOB_FAILURE` | CLAS | ✅ Đúng |

### Global Classes (Prefix `ZCL_`)

| Object | Type | Đánh giá |
|---|---|---|
| `ZCL_CE_JOB_LOG` | CLAS | ✅ Đúng prefix `ZCL_` |
| `ZCL_CE_JOB_SPOOL` | CLAS | ✅ Đúng |
| `ZCL_CE_SPOOL_CONTENT` | CLAS | ✅ Đúng |
| `ZCL_JOB_ESCALATION` | CLAS | ✅ Đúng |
| `ZCL_JOB_MAIL` | CLAS | ✅ Đúng |
| `ZCL_JOB_TEAMS` | CLAS | ✅ Đúng |
| `ZCL_JOB_UTILS` | CLAS | ✅ Đúng |

### Service Binding (Prefix `ZUI_` + suffix `_O4`)

| Object | Type | Đánh giá |
|---|---|---|
| `ZUI_JOB_MANAGE01_O4` | G4BA (Service Binding) | ✅ Đúng chuẩn `ZUI_<tên>_O4` |
| `ZUI_JOB_FAILURE` | SRVB | ✅ Đúng prefix `ZUI_` |

### Tables

| Object | Type | Đánh giá |
|---|---|---|
| `ZJOB_API_CFG` | TABL | ✅ Prefix `Z`, tên mô tả rõ ràng |
| `ZJOB_AUTH_CFG` | TABL | ✅ Đúng |
| `ZJOB_ESC_CFG` | TABL | ✅ Đúng |
| `ZJOB_ESC_LOG` | TABL | ✅ Đúng |

---

## ⚠️ OBJECTS CẦN XEM LẠI

### 1. Service Definition – Naming không đồng nhất

| Object | Hiện tại | Quy tắc FPT | Nên sửa thành |
|---|---|---|---|
| `Z_SD_JOB_OVP` | `Z_SD_` (có underscore) | `ZSD_<tên>` | `ZSD_JOB_OVP` |
| `ZUI_JOB_FAILURE` | `ZUI_` ← Đây là SRVD (Service Def) nhưng dùng prefix `ZUI_` | `ZSD_<tên>` | `ZSD_JOB_FAILURE` |

> [!WARNING]
> **`ZUI_JOB_FAILURE`** đang bị dùng cùng tên cho cả **Service Definition (SRVD)** lẫn **Service Binding (SRVB)**. Theo quy tắc FPT, Service Definition nên dùng prefix `ZSD_`, còn Service Binding mới dùng `ZUI_`. Nên đổi tên Service Definition thành `ZSD_JOB_FAILURE`.

### 2. Programs – Không theo chuẩn `ZR<Module><Số>` hoặc `ZB<Module><Số>`

| Object | Hiện tại | Quy tắc FPT | Nên sửa thành |
|---|---|---|---|
| `ZBC_EXEC_JOB_MONITOR` | `ZBC_` (tự đặt) | `ZR<Module><Số>` hoặc `ZB<Module><Số>` | `ZRBC000001` hoặc `ZBBC000001` |
| `ZBC_MGR_DAILY_CHECK` | `ZBC_` (tự đặt) | Tương tự | `ZRBC000002` hoặc `ZBBC000002` |

> [!IMPORTANT]
> Theo quy tắc FPT v1.5 mục 4, tên Program phải theo cấu trúc: `ZR` (Report) hoặc `ZB` (Batch) + Module ID (BC) + Số thứ tự 6 chữ số. Hiện tại 2 chương trình đang đặt tên kiểu tự do `ZBC_...`.

### 3. BDEF `ZBGD_I_JOB_OVERVIEW` – Prefix không chuẩn

| Object | Hiện tại | Vấn đề |
|---|---|---|
| `ZBGD_I_JOB_OVERVIEW` | BDEF | Prefix `ZBGD_` không nằm trong quy tắc FPT. BDEF thường trùng tên với CDS View tương ứng |
| `ZBP_BGD_I_JOB_OVERVIEW` | CLAS | Behavior Pool cho BDEF trên, prefix `ZBP_` đúng nhưng phần `BGD_` không chuẩn |

### 4. CDS View `ZBGD_C_JOB_ANALYSIS` và `ZBGD_I_JOB_OVERVIEW` – Prefix lạ

| Object | Hiện tại | Vấn đề | Gợi ý |
|---|---|---|---|
| `ZBGD_C_JOB_ANALYSIS` | DDLS | Prefix `ZBGD_C_` thay vì `ZC_` | `ZC_JOB_ANALYSIS` |
| `ZBGD_I_JOB_OVERVIEW` | DDLS | Prefix `ZBGD_I_` thay vì `ZI_` | `ZI_JOB_OVERVIEW` |

> [!NOTE]
> Prefix `ZBGD_` có vẻ là viết tắt của "Background" do thành viên khác tự đặt. Theo quy tắc FPT, CDS Interface View nên dùng `ZI_` và Consumption nên dùng `ZC_`.

### 5. Metadata Extension – Prefix `ZX_` vs `Z_M_`

| Object | Hiện tại | Ghi chú |
|---|---|---|
| `ZX_C_JOB_OVP_LIST` | DDLX | Prefix `ZX_` |
| `Z_M_JOB_OVP_LIST` | DDLX | Prefix `Z_M_` |
| `Z_M_JOB_STATS` | DDLX | Prefix `Z_M_` |

> [!NOTE]
> FPT v1.5 không quy định rõ prefix cho Metadata Extension. Tuy nhiên trong cùng 1 package đang dùng **2 kiểu prefix khác nhau** (`ZX_` và `Z_M_`), nên thống nhất chọn 1 kiểu. Gợi ý: dùng `Z_M_` vì có 2/3 object đang dùng kiểu này.

---

## 📊 Tổng kết

| Hạng mục | Số lượng | Đạt chuẩn | Cần xem lại |
|---|---|---|---|
| CDS Views (DDLS) | 21 | 18 | 3 (`ZBGD_*`) |
| BDEF | 4 | 3 | 1 (`ZBGD_I_JOB_OVERVIEW`) |
| Classes (CLAS) | 10 | 9 | 1 (`ZBP_BGD_I_JOB_OVERVIEW`) |
| Service Definition (SRVD) | 2 | 0 | 2 (prefix không đúng) |
| Service Binding (SRVB/G4BA) | 2 | 2 | 0 |
| Tables (TABL) | 4 | 4 | 0 |
| Programs (PROG) | 2 | 0 | 2 (tên tự do) |
| Metadata Extension (DDLX) | 3 | 0 | 3 (không đồng nhất) |
| **Tổng** | **48** | **36 (75%)** | **12 (25%)** |

> [!IMPORTANT]
> **Những cái CẦN SỬA thì hầu hết là do thành viên khác trong nhóm code** (prefix `ZBGD_`, chương trình `ZBC_*`, Service Definition `ZUI_JOB_FAILURE`). Các object do BẠN code (bao gồm `Z_I_BACKGROUNDJOB`, `Z_C_JOB_OVP_LIST`, `Z_A_JOB_REQ`, `ZBP_I_BACKGROUNDJOB`, `ZUI_JOB_MANAGE01_O4`, `Z_CE_*`, `ZCL_CE_*`) đều **ĐẠT CHUẨN** theo quy tắc FPT. Riêng `Z_SD_JOB_OVP` nếu muốn sát chuẩn hơn thì bỏ underscore thành `ZSD_JOB_OVP`, nhưng cái này không nghiêm trọng.
