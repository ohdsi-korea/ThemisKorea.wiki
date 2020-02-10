| 필드명                           | R/O | Type         | 필드정의                        |
|-------------------------------|-----|--------------|-----------------------------|
| 🔑care_site_id                | R   | Integer      | 임의번호 생성                     |
| care_site_name                | O   | varchar(255) |  기관 영문명                     |
| place_of_service_concept_id   | R   | Integer      |  8717 (Inpatient Hospital)  |
| location_id                   | O   | Integer      |  LOCATION table 외래키         |
| care_site_source_value        | O   | varchar(50)  |  기관 영문명                     |
| place_of_service_source_value | O   | varchar(50)  |  null                       |