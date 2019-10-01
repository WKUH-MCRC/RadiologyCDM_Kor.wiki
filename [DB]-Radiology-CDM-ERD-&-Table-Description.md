# Radiology CDM ERD 
### 1.	Radiology CDM ERD
-	Radiology CDM Table은 7개의 테이블로 구성되어 있습니다. 
-	대표적으로 Radiology_Occurence , Radiology_Image 테이블은 DICOM Tag 정보를 기반으로 추출하여 표준 데이터 값으로 변환하여 데이터를 저장합니다.
-	Radiology_persion_position, Radiology_condition, Radiology_modality, Radiology_units, Radiology_Hospital 테이블은 ETL정의서를 기반으로 정의된 Radiology CDM 데이터로 변환하기 위해 미리 정의된 테이블 입니다.



<p align="center">
  <img src="https://github.com/WKUH-MCRC/RadiologyCDM_Kor/blob/master/image/pgAdmin/pg_admin_1.png?raw=true">
</p>