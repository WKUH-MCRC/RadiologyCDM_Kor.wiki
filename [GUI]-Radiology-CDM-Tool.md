# Radiology CDM Tool
- Radiology CDM Tool은 DICOM VIEW, QueryRetrive SCU, DICOM Search 등 3가자의 탭으로 구성.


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
 * .ini 파일에 작성된 IP주소에 따라 외부 환경으로 인식이 되면 NetDrive기능을 사용할 수 있으며, Netdrive 환경에서 외부 스토리지에 파일 저장경롤글 변경할 수 있습니다.


<p align="center">
  <img src="https://github.com/WKUH-MCRC/RadiologyCDM_Kor/blob/master/image/GUI/GUI_3.png?raw=true">
</p>

## Profile
* Profile 기능은 데이터 셋이 있는 폴더 경로를 지정합니다. 폴더를 지정하게 되면 경로 지정에 따른 Folder Scan Report 결과를 확인할 수 있습니다

<p align="center">
  <img src="https://github.com/WKUH-MCRC/RadiologyCDM_Kor/blob/master/image/GUI/GUI_4.png?raw=true">
</p>