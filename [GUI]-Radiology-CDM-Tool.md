# Radiology CDM Tool
- Radiology CDM Tool은 DICOM VIEW, QueryRetrive SCU, DICOM Search 등 3가자의 탭으로 구성되어 있습니다.
- Radiology CDM Tool을 실행하기전에 DB Table이 구축되어 있어야 합니다.


## DICOM Data Read & Input 
-	Folder Scan 및 Classification
-	Network 및 환경설정 지원
-	Radiology CDM 변환 및 저장


##  Controller 
- Condition : Radiology_Condition Add
- Profile : DICOM Dataset 폴더 경로 설정
- Folder Scan : DICOM Dataset Pre-Classification 
- Setting : DB Connect & NetDrvie Connect
- DB Input : DIOCOM Dataset Generator 

##  DICOM VIEW GUI 

<p align="center">
  <img src="https://github.com/WKUH-MCRC/RadiologyCDM_Kor/blob/master/image/GUI/GUI_1.png?raw=true">
</p>


## Setting - Local Environment
 * 초기 DB 환경 설정은 .ini 파일에 작성합니다. IP 주소가 localhost 또는 127.0.01이면 로컬 환경으로 인식하며 다른 주소로 설정하게 되면 외부 환경으로 인식됩니다.

<p align="center">
  <img src="https://github.com/WKUH-MCRC/RadiologyCDM_Kor/blob/master/image/GUI/GUI_2.png?raw=true">
</p>

## Setting - External Environment & NetDrive
 * .ini 파일에 작성된 IP주소에 따라 외부 환경으로 인식이 되면 NetDrive기능을 사용할 수 있으며, Netdrive 환경에서 외부 스토리지에 파일 저장경로를 변경할 수 있습니다.


<p align="center">
  <img src="https://github.com/WKUH-MCRC/RadiologyCDM_Kor/blob/master/image/GUI/GUI_3.png?raw=true">
</p>

## Profile
* Profile 기능은 데이터 셋이 있는 폴더 경로를 지정합니다. 폴더를 지정하게 되면 경로 지정에 따른 Folder Scan Report 결과를 확인할 수 있습니다

<p align="center">
  <img src="https://github.com/WKUH-MCRC/RadiologyCDM_Kor/blob/master/image/GUI/GUI_4.png?raw=true">
</p>

## Condition
* 미리 정의된 Codition 값이 없을 경우 사용자가 직접 Condition을 추가하여 DB에 저장하여 사용할 수 있습니다

<p align="center">
  <img src="https://github.com/WKUH-MCRC/RadiologyCDM_Kor/blob/master/image/GUI/GUI_5.png?raw=true">
</p>


## Folder Scan
* Profile 기능으로 DICOM Dataset을 불러온 경우 사전에 Folder 안에 들어있는 파일들을 스캔할수 있으며 DIOCM  Tag정보에 대해 미리 확인할 수 있습니다.

<p align="center">
  <img src="https://github.com/WKUH-MCRC/RadiologyCDM_Kor/blob/master/image/GUI/GUI_6.png?raw=true">
</p>

## DB Input
* DB Input 버튼을 클릭하면 Radiology CDM ETL정의서 기반의 Radiology CDM 데이터 셋 변환을 진행 합니다. 
* DICOM Tag정보는 ETL 정의서에 따라 Radiology CDM 데이터로 변환 및 DB에 저장되며 DICOM File은 지정된 Storage에 저장됩니다.
* 실시간으로 Progressbar를 통해 진행률을 확인할 수 있으며,, 실시간으로 Report 창으로 통해 예외처리 된 파일을 확인 및 Exception Folder에 저장합니다.


<p align="center">
  <img src="https://github.com/WKUH-MCRC/RadiologyCDM_Kor/blob/master/image/GUI/GUI_7.png?raw=true">
</p>
