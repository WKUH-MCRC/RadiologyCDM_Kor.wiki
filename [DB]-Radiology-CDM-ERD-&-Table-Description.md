# Radiology CDM ERD 
### 1.	Radiology CDM ERD
-	Radiology CDM Table은 11개의 테이블로 구성되어 있습니다. 
-	대표적으로 Radiology_Occurence , Radiology_Image 테이블은 DICOM Tag 정보를 기반으로 추출하여 표준 데이터 값으로 변환하여 데이터를 저장합니다.
-	Radiology_persion_position, Radiology_condition, Radiology_modality, Radiology_units, Radiology_Hospital 테이블은 ETL정의서를 기반으로 정의된 Radiology CDM 데이터로 변환하기 위해 미리 정의된 테이블 입니다.



<p align="center">
  <img src="https://github.com/WKUH-MCRC/RadiologyCDM_Kor/blob/master/image/ERD/ERD_1.png">
</p>

# Radiology CDM Table Configuration
- Description에 저장된 text값과 value 값은 사용자가 자유롭게 수정이 가능합니다.

### 1.	Radiology_Hospital
-  병원 코드 정보

<p align="center">
  <img src="https://github.com/WKUH-MCRC/RadiologyCDM_Kor/blob/master/image/ERD/ERD_2.png?raw=true">
</p>

### 2.	Radiology_Units
-  영상 촬영 정보

<p align="center">
  <img src="https://github.com/WKUH-MCRC/RadiologyCDM_Kor/blob/master/image/ERD/ERD_10.png?raw=true">
</p>

### 3.	Radiology_Condition
-  질병 코드

<p align="center">
  <img src="https://github.com/WKUH-MCRC/RadiologyCDM_Kor/blob/master/image/ERD/ERD_6.png?raw=true">
</p>

### 4.	Radiology_Position
-  촬영 위치

<p align="center">
  <img src="https://github.com/WKUH-MCRC/RadiologyCDM_Kor/blob/master/image/ERD/ERD_3.png?raw=true">
</p>

### 5.  Radiology_Modality
-  촬영 장비

<p align="center">
  <img src="https://github.com/WKUH-MCRC/RadiologyCDM_Kor/blob/master/image/ERD/ERD_7.png?raw=true">
</p>

### 6.  Radiology_Protocol
-  영상 프로토콜

<p align="center">
  <img src="https://github.com/WKUH-MCRC/RadiologyCDM_Kor/blob/master/image/ERD/ERD_8.png?raw=true">
</p>

### 7.  Radiology_Dose_Units
-  영상 촬영 단위

<p align="center">
  <img src="https://github.com/WKUH-MCRC/RadiologyCDM_Kor/blob/master/image/ERD/ERD_4.png?raw=true">
</p>

### 7.  Radiology_Exposure_Units
-  촬영 노출 시간 단위

<p align="center">
  <img src="https://github.com/WKUH-MCRC/RadiologyCDM_Kor/blob/master/image/ERD/ERD_5.png?raw=true">
</p>

### 8.  Radiology_Device
-  영장 촬영 장비 정보

<p align="center">
  <img src="https://github.com/WKUH-MCRC/RadiologyCDM_Kor/blob/master/image/ERD/ERD_9.png?raw=true">
</p>

