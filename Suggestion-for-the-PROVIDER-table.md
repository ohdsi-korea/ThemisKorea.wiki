PROVIDER table 작성시 하기의 원칙을 준수하여 specialty_concept_id 를 작성해주시기 바랍니다.

1. 가급적 하기에 권고하는 concept ID 를 specialty_concept_id 로써 사용하시기 바랍니다
2. 하기 리스트에 없는 분과 매핑시, 가급적 상위개념 (예를들어, 입원전담내과라면 일반 내과(internal medicine)에 준하여 매핑을 우선적으로 사용)으로 매핑하시기 바랍니다. 
3. 하기 리스트에 없는 분과에 대해 매핑을 추가하고 싶으시다면 [THEMIS-Korea issue](https://github.com/ohdsi-korea/Themiskorea/issues)에 먼저 원하는 분과와 concept ID를 제시해주시기 바랍니다. 

하기의 리스트는 다음의 원칙에 따라 분당서울대병원 선생님들의 도움으로 만들어졌습니다.

1. 매핑시 domain이 ‘provider’이며, standard vocabulary로 mapping 한다
2. Vocabulary 중 'Medicare Specialty’에 우선적으로 매핑하고, 없을 시 ’NUCC’ 를 찾아본다.


| 한글이름  | 영문이름     | Concept ID| Concept Name| Vocabulary| Domain| Standard |
|----------------|------------|-----------|-----------------------|----------|----------|----|
| 가정의학과      | Family Medicine                     | 38003851   | Family Medicine                      | NUCC               | Provider | S        |
| 내과         | Internal Medicine                   | 38004456   | Internal Medicine                    | Medicare Specialty | Provider | S        |
| 소화기내과      | Gastroenterology                    | 38004455   | Gastroenterology                     | Medicare Specialty | Provider | S        |
| 순환기내과/심장내과 | Cardiology                          | 38004451   | Cardiology                           | Medicare Specialty | Provider | S        |
| 호흡기내과      | Pulmonology                         | 38004472   | Pulmonary Disease                    | Medicare Specialty | Provider | S        |
| 내분비내과      | Endocrinology                       | 38004485   | Endocrinology                        | Medicare Specialty | Provider | S        |
| 신장내과       | Nephrology                          | 38004479   | Nephrology                           | Medicare Specialty | Provider | S        |
| 혈액종양내과     | Hematology & medical oncology       | 38004502   | Hematology/Oncology                  | Medicare Specialty | Provider | S        |
| 알레르기내과     | Allergy and Clinical Immunology     | 38004448   | Allergy/Immunology                   | Medicare Specialty | Provider | S        |
| 류마티스내과     | Rheumatology                        | 38004491   | Rheumatology                         | Medicare Specialty | Provider | S        |
| 감염내과       | Infectious Disease                  | 38004484   | Infectious Disease                   | Medicare Specialty | Provider | S        |
| 마취통증의학과    | Anesthesiology                      | 38004450   | Anesthesiology                       | Medicare Specialty | Provider | S        |
| 방사선종양학과    | Therapeutic Radiology               | 38004509   | Radiation Oncology                   | Medicare Specialty | Provider | S        |
| 병리과        | Pathology                           | 38004466   | Pathology                            | Medicare Specialty | Provider | S        |
| 비뇨기과       | Urology                             | 38004474   | Urology                              | Medicare Specialty | Provider | S        |
| 산부인과       | Obstetrics and Gynecology           | 38004461   | Obstetrics/Gynecology                | Medicare Specialty | Provider | S        |
| 성형외과       | Plastic & Reconstructive Surgery    | 38004467   | Plastic And Reconstructive Surgery   | Medicare Specialty | Provider | S        |
| 안과         | Ophthalmology                       | 38004463   | Ophthalmology                        | Medicare Specialty | Provider | S        |
| 영상의학과      | Diagnostic Radiology                | 38004675   | Physician/Diagnostic Radiology       | Medicare Specialty | Provider | S        |
| 응급의학과      | Emergency Medicine                  | 38004510   | Emergency Medicine                   | Medicare Specialty | Provider | S        |
| 이비인후과      | Otorhinolaryngology                 | 38004449   | Otolaryngology                       | Medicare Specialty | Provider | S        |
| 재활의학과      | Rehabilitation Medicine             | 38004468   | Physical Medicine And Rehabilitation | Medicare Specialty | Provider | S        |
| 정신건강의학과    | Neuropsychiatry                     | 38004505   | Neuropsychiatry                      | Medicare Specialty | Provider | S        |
| 정형외과       | Orthopedic Surgery                  | 38004465   | Orthopedic Surgery                   | Medicare Specialty | Provider | S        |
| 진단검사의학과    | Laboratory Medicine                 | 38004692   | Clinical Laboratory                  | Medicare Specialty | Provider | S        |
| 신경과        | Neurology                           | 38004458   | Neurology                            | Medicare Specialty | Provider | S        |
| 신경외과       | Neurosurgery                        | 38004459   | Neurosurgery                         | Medicare Specialty | Provider | S        |
| 피부과        | Dermatology                         | 38004452   | Dermatology                          | Medicare Specialty | Provider | S        |
| 핵의학과       | Nuclear Medicine                    | 38004476   | Nuclear Medicine                     | Medicare Specialty | Provider | S        |
| 흉부외과       | Thoracic and Cardiovascular Surgery | 38004473   | Thoracic Surgery                     | Medicare Specialty | Provider | S        |
| 소아청소년과     | Pediatrics                          | 38004477   | Pediatric Medicine                   | Medicare Specialty | Provider | S        |
| 외과         | General Surgery                     | 38004447   | General Surgery                      | Medicare Specialty | Provider | S        |