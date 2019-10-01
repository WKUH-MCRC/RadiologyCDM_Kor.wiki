# [PostgreSQL] PgAdmin Install
####  PostgreSQL을 사용하기 위해 Web기반의 PostgreSQL 관리 시스템인 Management tool을 설치해야 합니다.
#### [URL] https://www.postgresql.org/ftp/pgadmin3/pgadmin4/v1.1/windows/

#### 1.	PgAdmin 
- PgAmin은 웹기반의 관리자 툴입니다. 
- 설치를 완료하면 그림과 같은 결과 화면을 웹에서 확인할 수 있습니다.

<p align="center">
  <img src="https://github.com/WKUH-MCRC/RadiologyCDM_Kor/blob/master/image/pgAdmin/pg_admin_1.png?raw=true">
</p>

#### 2.	PgAdmin Server Setting
- PgAdmin을 사용하기 위해 몇가지의 Server 구성 환경 구축이 필요하며 다음과 같이 설정해주시면 됩니다.
<p align="center">
  <img src="https://github.com/WKUH-MCRC/RadiologyCDM_Kor/blob/master/image/pgAdmin/pg_admin_2.png?raw=true">
</p>

#### 3.	Server Setting
- Host의 IP Address, Username, Password 입력.
- Host의 IP Address는 현재 PostgreSQL이 설치된 환경의 IP Address

<p align="center">
  <img src="https://github.com/WKUH-MCRC/RadiologyCDM_Kor/blob/master/image/pgAdmin/pg_admin_3.png?raw=true">
</p>

## [PostgreSQL] Radiology CDM Table Setting
PostgreSQL 설치가 완료되면 소프트웨어를 실행하기 전에 테이블 생성 및 기초 데이터를 입력해야 합니다

- Radiology CDM 테이블 생성 및 기초 데이터 입력
- Radiology CDM Query문을 그림과 같이 Radiology CDM 테이블 생성 및 데이터 입력
- [Query File]
   https://github.com/WKUH-MCRC/RadiologyCDM_Kor/blob/master/Query/RCDMQuery_SemiFinal.cs 

<p align="center">
  <img src="https://github.com/WKUH-MCRC/RadiologyCDM_Kor/blob/master/image/pgAdmin/pg_admin_4.png?raw=true">
</p>
