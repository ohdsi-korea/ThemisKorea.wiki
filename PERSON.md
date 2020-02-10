| 필드명                      | R/O | Type        | 필드정의                                                 |
|-----------------------------|-----|-------------|----------------------------------------------------------|
| 🔑 person_id                 | R   | integer     |  환자 ID 대체키                                          |
| gender_concept_id           | R   | integer     |  8507: MALE       8532: FEMALE                           |
| year_of_birth               | R   | integer     | 생년월일 기준                                            |
| month_of_birth              | O   | integer     | 생년월일 기준                                            |
| day_of_birth                | O   | integer     | 생년월일 기준                                            |
| birth_datetime              | O   | datetime    |  원내에서 태어난 환자의 출생일시                         |
| race_concept_id             | R   | integer     |  - 38003585 : Korean   (내국인)      - 8552 : 0 (외국인) |
| ethnicity_concept_id        | R   | integer     | default 0                                                |
| location_id                 | O   | integer     |  LOCATION table 외래키. [Location mapping table](https://github.com/ohdsi-korea/ThemisKorea/blob/master/location/location_v6.csv)참고|
| provider_id                 | O   | integer     |  null                                                    |
| care_site_id                | O   | integer     |  CARE_SITE table 외래키                                  |
| person_source_value         | O   | varchar(50) | EMR 환자번호 해쉬 혹은 가상의 person_id                  |
| gender_source_value         | O   | varchar(50) |  원내 성별코드                                           |
| gender_source_concept_id    | R   | integer     | default '0'                                              |
| race_source_value           | O   | varchar(50) | 국적코드                                                 |
| race_source_concept_id      | R   | integer     | default '0'                                              |
| ethnicity_source_value      | O   | varchar(50) | null                                                     |
| ethnicity_source_concept_id | R   | integer     | null                                                     |