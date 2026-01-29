# Telecom Customer Churn Prediction Using Random Forest & XGBoost On Unbalanced Data

### 1. Sumber dan Deskripsi Dataset
* Judul: "Customer Churn Dataset containing real records from a leading Bulgarian telecom operator, specifically for business customers, including small, medium, and large companies"
* Penyedia: Mendeley Data
* Link Dataset: https://data.mendeley.com/datasets/nrb55gr66h/1<br>
Dataset ini berisi data pelanggan bisnis dari operator telekomunikasi terkemuka di Bulgaria, mencakup perusahaan kecil, menengah, dan besar. Tujuannya adalah untuk memprediksi churn pelanggan.

### 2. Dimensi Data
*   **Jumlah Baris:** 8453 entri
*   **Jumlah Kolom Awal:** 14 kolom

### 3. Tipe Data dan Informasi Kolom
Setelah proses *loading* dan *preprocessing* awal (sebelum *feature engineering* dan *encoding*):

| Kolom                    | Non-Null Count | Tipe Data |
|:-------------------------|:---------------|:----------|
| PID                      | 8453           | object    |
| CRM_PID_Value_Segment    | 8448           | object    |
| EffectiveSegment         | 8453           | object    |
| Billing_ZIP              | 8451           | float64   |
| KA_name                  | 8453           | object    |
| Active_subscribers       | 8453           | int64     |
| Not_Active_subscribers   | 4304           | float64   |
| Suspended_subscribers    | 352            | float64   |
| Total_SUBs               | 8453           | int64     |
| AvgMobileRevenue         | 8453           | float64   |
| AvgFIXRevenue            | 8453           | float64   |
| TotalRevenue             | 8453           | float64   |
| ARPU                     | 8452           | float64   |
| CHURN                    | 8453           | object    |

### 4. Penanganan Missing Values (Awal)
Beberapa kolom memiliki *missing values*:
*   `Not_Active_subscribers`: 4149 missing values
*   `Suspended_subscribers`: 8101 missing values
*   `CRM_PID_Value_Segment`: 5 missing values
*   `Billing_ZIP`: 2 missing values
*   `ARPU`: 1 missing value

**Penanganan yang Telah Dilakukan:**
*   `Not_Active_subscribers` dan `Suspended_subscribers` diisi dengan `0` (diasumsikan tidak ada subscriber jika NaN).
*   Baris dengan *missing values* pada `CRM_PID_Value_Segment`, `ARPU`, dan `Billing_ZIP` dihapus karena jumlahnya sedikit.
*   Kolom `PID` dihapus karena tidak relevan untuk analisis.

### 5. Statistik Deskriptif (Setelah Preprocessing)
Setelah *preprocessing* (termasuk *handling missing values*, *feature engineering* `Percent_Active`, dan *encoding* variabel kategorikal), dataset memiliki statistik deskriptif sebagai berikut:

*   **Rata-rata:** `Active_subscribers` (7.77), `Not_Active_subscribers` (2.12), `Suspended_subscribers` (0.06), `Total_SUBs` (9.96), `AvgMobileRevenue` (148.01), `AvgFIXRevenue` (0.82), `TotalRevenue` (148.83), `ARPU` (24.44), `Percent_Active` (0.839).
*   **Standar Deviasi:** `Total_SUBs` (10.25), `AvgMobileRevenue` (102.59), `ARPU` (22.83) menunjukkan variasi yang signifikan dalam kolom-kolom ini.
*   **Minimum/Maksimum:** Beberapa kolom seperti `Suspended_subscribers` dan `AvgFIXRevenue` memiliki nilai minimum 0 yang menunjukkan bahwa banyak pelanggan tidak memiliki aktivitas di kategori tersebut. `Total_SUBs` mencapai 235, `AvgMobileRevenue` mencapai 499.83, dan `ARPU` mencapai 462.83.

### 6. Jumlah Nilai Unik per Kolom

| Kolom                    | Jumlah Nilai Unik |
|:-------------------------|:------------------|
| CRM_PID_Value_Segment    | 9                 |
| EffectiveSegment         | 6                 |
| Billing_ZIP              | 456               |
| KA_name                  | 12                |
| Active_subscribers       | 61                |
| Not_Active_subscribers   | 61                |
| Suspended_subscribers    | 14                |
| Total_SUBs               | 89                |
| AvgMobileRevenue         | 2149              |
| AvgFIXRevenue            | 106               |
| TotalRevenue             | 2162              |
| ARPU                     | 3063              |
| CHURN                    | 2                 |
| Percent_Active           | 368               |

Kolom `AvgMobileRevenue`, `TotalRevenue`, dan `ARPU` memiliki banyak nilai unik, mengindikasikan mereka adalah variabel kontinu. Kolom kategorikal seperti `CRM_PID_Value_Segment`, `EffectiveSegment`, dan `KA_name` memiliki jumlah nilai unik yang lebih sedikit.

### 7. Distribusi Variabel Target (CHURN)
*   **Churn:** 0 (No Churn) dan 1 (Churn)
*   **Distribusi:** Dataset ini sangat *imbalance*, dengan jumlah pelanggan yang tidak *churn* (kelas 0) jauh lebih banyak dibandingkan pelanggan yang *churn* (kelas 1). Hal ini akan ditangani dengan teknik *undersampling* pada *training set*.
