| 필드명                      | R/O | Type         | 필드정의                                     |
|-----------------------------|-----|--------------|----------------------------------------------|
| 🔑procedure_occurrence_id    | R   | integer      |  일련번호                                    |
| person_id                   | R   | integer      |  환자번호 대체키                             |
| procedure_concept_id        | R   | integer      |  SNOMED CT 코드에 대한 OMOP concept_id       |
| procedure_date              | O   | date         |  검사 시행일                                 |
| procedure_datetime          | R   | datetime     |  검사 시행일시                               |
| procedure_type_concept_id   | R   | integer      |  default 3800275 (EHR<br>  order list entry) |
| modifier_concept_id         | R   | integer      |  null                                        |
| quantity                    | O   | integer      |  default 1                                   |
| provider_id                 | O   | integer      | PROVIDER<br>  table에 대한 외래키            |
| visit_occurrence_id         | O   | integer      |  VISIT_OCCURRENCE table에<br>  대한 외래키   |
| procedure_source_value      | O   | varchar(50)  |  원내 검사코드                               |
| procedure_source_concept_id | R   | integer      | EDI 사용시 EDI 코드에 대한 OMOP concept_id; 그 외의 경우 0|
| qualifier_source_value      | O   | varchar(500) |  null                                        |