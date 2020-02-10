| 필드명                        | R/O | Type        | 필드정의                                                                                 |
|-------------------------------|-----|-------------|------------------------------------------------------------------------------------------|
| 🔑condition_occurrence_id      | R   | bigint      |  일련번호                                                                                |
| person_id                     | R   | bigint      |  일련번호                                                                                |
| condition_concept_id          | R   | integer     |  SNOMED CT 코드에 대한 OMOP<br>  concept_id                                              |
| condition_start_date          | O   | date        |  등록일                                                                                  |
| condition_start_datetime      | R   | datetime    |  등록일시                                                                                |
| condition_end_date            | O   | date        |  null                                                                                    |
| condition_end_datetime        | O   | datetime    |  null                                                                                    |
| condition_type_concept_id     | R   | integer     | - 44786627 : 주진단<br>    - 44786629 : 부진단<br>    - 42894222 : 주호소                |
| stop_reason                   | O   | varchar(20) |  null                                                                                    |
| provider_id                   | O   | integer     |  PROVIDER table에 대한 외래키(진단<br>  등록의사)                                        |
| visit_occurrence_id           | O   | integer     |  VISIT_OCCURRENCE table에<br>  대한 외래키                                               |
| condition_status_concept_id   | R   | integer     | - 확진 유 : 4230359 (Final diagnosis)<br>    - 확진 무 : 4033240 (Preliminary diagnosis) |
| condition_source_value        | O   | varchar(50) |  KCD code                                                                                |
| condition_source_concept_id   | R   | integer     |  ICD10 코드에 대한 OMOP<br>  concept_id                                                  |
| condition_status_source_value | O   | varchar(50) |  확진여부 Y/N으로 표기                                                                   