# Vietnam Tuberculosis (TB) Situation & Epidemiological Surveillance Dashboard

---

## Executive Summary

This project delivers an executive **Epidemiological Surveillance Dashboard** analyzing the tuberculosis epidemic in **Viet Nam (ISO3 = VNM, WHO Western Pacific Region)** using official datasets from the **World Health Organization (WHO) Global Tuberculosis Programme** (**2026-08-25** release; provisional monthly notifications **2026-11-10**).

- **Data Coverage:**
  - **Burden & Mortality Estimates:** `2000–2025`
  - **Case Notifications:** `1980–2025` (harmonized across pre-2013, 2013–2024, and 2025+ WHO schemas)
  - **Age-Sex & Attributable Risk Factors:** `2025` (strictly `risk_factor = "all"` across 7 mutually exclusive age bands + 5 risk factors)
  - **MDR/RR-TB Burden & TPT Prevention (LTBI):** `2015–2025`
  - **Treatment Outcomes:** `2012–2024` (DS-TB & TB-HIV through `2024`; MDR/RR-TB through `2023`)
  - **Provisional Monthly Notifications:** `2020–2026 (Jan–Sep / M09)`


## Vietnam TB Star Schema Data Architecture

The semantic model connects to [`/tb_vietnam_star_schema.xlsx`](./tb_vietnam_star_schema.xlsx) (or directly to the raw WHO CSV files in `tb_vnm/data/` via Power Query M) across **9 relational tables**:

```mermaid
erDiagram
    Dim_Calendar ||--o{ Fact_TBBurden : "Year (1 to Many)"
    Dim_Calendar ||--o{ Fact_TBNotifications : "Year (1 to Many)"
    Dim_Calendar ||--o{ Fact_TBAgeSex : "Year (1 to Many)"
    Dim_Calendar ||--o{ Fact_TBRiskFactors : "Year (1 to Many)"
    Dim_Calendar ||--o{ Fact_TBDrugResistance : "Year (1 to Many)"
    Dim_Calendar ||--o{ Fact_TBPrevention : "Year (1 to Many)"
    Dim_Calendar ||--o{ Fact_TBOutcomes : "Year (1 to Many)"
    Dim_Calendar ||--o{ Fact_TBProvisionalNotif : "Year (1 to Many)"

    Dim_Calendar {
        int Year PK
        string Decade
        string Strategic_Period
        string COVID_Impact
    }

    Fact_TBBurden {
        int Year FK
        int Population
        float Estimated_Incident_Cases
        float Incidence_Rate_per_100k
        float Total_TB_Deaths
        float Total_Mortality_Rate_100k
        float TB_HIV_Coinfection_Rate_Pct
    }

    Fact_TBNotifications {
        int Year FK
        float Total_New_and_Relapse_Notifications
        float New_Pulmonary_LabConf
        float New_Pulmonary_ClinDx
        float Extrapulmonary_Total_NewRel
        float Relapse_Notifications
        float Rapid_Diagnostics_Tested
    }

    Fact_TBAgeSex {
        int Year FK
        string Age_Group
        string Gender
        float Estimated_Cases
        float Cases_Low_Estimate
        float Cases_High_Estimate
    }

    Fact_TBRiskFactors {
        int Year FK
        string Risk_Factor
        float Attributable_Cases
        float Cases_Low_Estimate
        float Cases_High_Estimate
    }

    Fact_TBDrugResistance {
        int Year FK
        float MDR_RR_Rate_New_Cases_Pct
        float MDR_RR_Rate_Retreatment_Pct
        float Estimated_Incident_MDR_RR_Cases
    }

    Fact_TBPrevention {
        int Year FK
        float Average_Household_Size
        float Estimated_Household_Contacts
        float Contacts_Started_on_TPT
        float Children_0_4_Started_on_TPT
    }

    Fact_TBOutcomes {
        int Year FK
        float DS_TB_Cohort
        float DS_TB_Success_Rate_Pct
        float TBHIV_Success_Rate_Pct
        float MDR_RR_Success_Rate_Pct
    }

    Fact_TBProvisionalNotif {
        int Year FK
        int Month
        float Provisional_Notifications
    }
```

---

Dashboard page 1: [`/img/page01.png`](./img/page01.png)
Dashboard page 2: [`/img/page02.png`](./img/page02.png)
Dashboard page 3: [`/img/page03.png`](./img/page03.png)