| 필드명                      | R/O | Type         | 필드정의                        |
|-----------------------------|-----|--------------|---------------------------------|
| 🔑provider_id                | R   | Integer      | 일련번호                        |
| provider_name               | O   | varchar(255) |  null                           |
| npi                         | O   | varchar(20)  |  null                           |
| dea                         | O   | varchar(20)  |  null                           |
| specialty_concept_id        | R   | Integer      | 하기 specialty_concept_id 참고  |
| care_site_id                | O   | Integer      | CARE_SITE table 외래키          |
| year_of_birth               | O   | Integer      |  null                           |
| gender_concept_id           | R   | Integer      |  8507: MALE,       8532: FEMALE |
| provider_source_value       | O   | varchar(50)  |  provider_id와 동일하게입력     |
| specialty_source_value      | O   | varchar(50)  |  진료과 원내코드                |
| specialty_source_concept_id | R   | integer      |  default '0'                    |
| gender_source_value         | O   | varchar(50)  |  null                           |
| gender_source_concept_id    | R   | integer      |  default '0'                    |


PROVIDER table 작성시 하기의 원칙을 준수하여 specialty_concept_id 를 작성해주시기 바랍니다.

1. 가급적 하기에 권고하는 concept ID 를 specialty_concept_id 로써 사용하시기 바랍니다
2. 하기 리스트에 없는 분과 매핑시, 가급적 상위개념 (예를들어, 입원전담내과라면 일반 내과(internal medicine)에 준하여 매핑을 우선적으로 사용)으로 매핑하시기 바랍니다 (의사인 경우 최상위 concept ID는 32577, Physician)
3. 하기 리스트에 없는 분과에 대해 매핑을 추가하고 싶으시다면 [THEMIS-Korea issue](https://github.com/ohdsi-korea/Themiskorea/issues)에 먼저 원하는 분과와 concept ID를 제시해주시기 바랍니다. 

하기의 리스트는 다음의 원칙에 따라 분당서울대/ 가톨릭대 병원 선생님들의 도움으로 만들어졌습니다.

1. 매핑시 domain이 ‘provider’이며, standard vocabulary로 mapping 한다
2. Vocabulary 중 'Medicare Specialty’에 우선적으로 매핑하고, 없을 시 ’NUCC’ 를 찾아본다.
3. 두 개의 specialty가 결합된 과로 결합된 concept ID 있는 경우 (예, Hematology/Oncology) 그대로 매핑하고, 결합된 concept이 존재하지 않는 경우 임의의 1개의 과를 선정하여 mapping 한다 (예, 혈관이식외과 -> transplant surgery).
4. 매핑 시 ancestor/descendant 관계를 확인하여 가급적 relationship이 잘 구현되어 있는 concept을 선정한다.


| 한글이름  | 영문이름     | Concept ID| Concept Name| Vocabulary|
|----------------|------------|-----------|-----------------------|----------|
| 의사      | Physician | 32577   | Physician  | Provider               |
| 가정의학과      | Family Medicine                     | 38003851   | Family Medicine                      | NUCC               |
| 내과         | Internal Medicine                   | 38004456   | Internal Medicine                    | Medicare Specialty |
| 소화기내과      | Gastroenterology                    | 38004455   | Gastroenterology                     | Medicare Specialty |
| 순환기내과/심장내과 | Cardiology                          | 38004451   | Cardiology                           | Medicare Specialty |
| 호흡기내과      | Pulmonology                         | 38004472   | Pulmonary Disease                    | Medicare Specialty |
| 내분비내과      | Endocrinology                       | 38004485   | Endocrinology                        | Medicare Specialty |
| 신장내과       | Nephrology                          | 38004479   | Nephrology                           | Medicare Specialty |
| 혈액종양내과     | Hematology & medical oncology       | 38004502   | Hematology/Oncology                  | Medicare Specialty |
|종양내과 | Medical oncology | 38004507 | Medical Oncology| Medicare Specialty |
|혈액내과 | Clinical hematology | 38004501 | Hematology| Medicare Specialty |
| 알레르기내과     | Allergy and Clinical Immunology     | 38004448   | Allergy/Immunology                   | Medicare Specialty |
| 류마티스내과     | Rheumatology                        | 38004491   | Rheumatology                         | Medicare Specialty |
| 감염내과       | Infectious Disease                  | 38004484   | Infectious Disease                   | Medicare Specialty |
| 마취통증의학과    | Anesthesiology                      | 38004450   | Anesthesiology                       | Medicare Specialty |
| 방사선종양학과    | Therapeutic Radiology               | 38004509   | Radiation Oncology                   | Medicare Specialty |
| 병리과        | Pathology                           | 38004466   | Pathology                            | Medicare Specialty |
| 비뇨기과       | Urology                             | 38004474   | Urology                              | Medicare Specialty |
| 산부인과       | Obstetrics and Gynecology           | 38004461   | Obstetrics/Gynecology                | Medicare Specialty |
| 성형외과       | Plastic & Reconstructive Surgery    | 38004467   | Plastic And Reconstructive Surgery   | Medicare Specialty |
| 안과         | Ophthalmology                       | 38004463   | Ophthalmology                        | Medicare Specialty |
| 영상의학과      | Diagnostic Radiology                | 38004675   | Physician/Diagnostic Radiology       | Medicare Specialty |
| 응급의학과      | Emergency Medicine                  | 38004510   | Emergency Medicine                   | Medicare Specialty |
| 이비인후과      | Otorhinolaryngology                 | 38004449   | Otolaryngology                       | Medicare Specialty |
| 재활의학과      | Rehabilitation Medicine             | 38004468   | Physical Medicine And Rehabilitation | Medicare Specialty |
| 정신건강의학과    | Neuropsychiatry                     | 38004505   | Neuropsychiatry                      | Medicare Specialty |
| 정형외과       | Orthopedic Surgery                  | 38004465   | Orthopedic Surgery                   | Medicare Specialty |
| 진단검사의학과    | Laboratory Medicine                 | 38004692   | Clinical Laboratory                  | Medicare Specialty |
| 신경과        | Neurology                           | 38004458   | Neurology                            | Medicare Specialty |
| 신경외과       | Neurosurgery                        | 38004459   | Neurosurgery                         | Medicare Specialty |
| 피부과        | Dermatology                         | 38004452   | Dermatology                          | Medicare Specialty |
| 핵의학과       | Nuclear Medicine                    | 38004476   | Nuclear Medicine                     | Medicare Specialty |
| 소아청소년과     | Pediatrics                          | 38004477   | Pediatric Medicine                   | Medicare Specialty |
|예방의학과 | Preventive medicine | 38004503 | Preventive Medicine| Medicare Specialty |
|완화의학과 | Palliative medicine | 45756777| Hospice and Palliative Medicine| ABMS |
|직업환경의학과 | Occupational and Environmental medicine | 38003974 | Preventive Medicine/Occupational Environmental Medicine| NUCC|
|임상약리과 | Clinical pharmacology and Therapeutics | 38004025 | Clinical pharmacology| NUCC|
|치과 | Dental medicine specialties | 903277 | Dentistry| Medicare Specialty |
| 외과         | General Surgery    | 38004447   | General Surgery | Medicare Specialty |
|대장항문외과 | Colorectal surgery | 38004471 | Colorectal Surgery| Medicare Specialty |
|소아외과 | Pediatric surgery | 45756819 | Pediatric Surgery| ABMS |
|이식외과 | Transplant surgery | 38003827| Transplant Surgery | NUCC |
|심혈관외과 | Cardiac Surgery | 38004497| Cardiac Surgery | Medicare Specialty |
|흉부외과 | Thoracic Surgery | 38004473| Thoracic Surgery | Medicare Specialty |
|흉부/심혈관외과  | Thoracic and Cardiovascular Surgery | 45756830| Thoracic and Cardiac Surgery | ABMS |
|위장관외과 | Stomach surgery | 44777669| Upper gastrointestinal surgery | HES Specialty |
|유방외과 | Breast surgery | 44777667| Breast surgery (includes suspected neoplasms, cysts etc, does not include cosmetic surgery) | HES Specialty |
|간담췌외과 | Pancreatobiliary surgery | 44777668 | Hepatobiliary & pancreatic surgery (includes liver surgery but excludes liver transplantation see transplantation surgery) | HES Specialty |
|외상외과 | Trauma Surgery | 38004016 | Trauma Surgery| NUCC |