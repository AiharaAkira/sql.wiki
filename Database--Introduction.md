# DB(데이터 저장)

​

데이터를 영원히 보관하려면 HDD에 써야되는데..

단순한 txt 파일 같은 경우

​

- 다양한 기능(검색, 수정, 통계, ..) 구현 불편.

- 파일관리 허술

​

​

좀 더 안전한 파일로 : db

아무나 못지우고, 아무나 수정 못하고

다양한 기능( 특정한 데이터를 지운다, 특정 데이터 수정..)

​


# Oracle

​

버전 : Oracle 11g Express Edition

IP : localhost(자기 ip)

포트 : 1521

​

DB이름 : xe

​

저 서버에 접속하려면 instantClient

​


# DBA/DBP/DBU
[DBA] : db 관리자

​

이쯤

[DBP] : db 프로그래머

​

[DBU] : db 유저

​



# [DBA] 관리자가 할 일

​

on/off 확인

1. 내 PC > 관리 > 서비스

​

OracleServiceXE

OracleXETNSListener

얘네 둘이 켜져 있으면 실행 중 인거

​

​

​

# [설치]

​

1. oracle 홈페이지 (www.oracle.com)

2. 소프웨어 다운로드 > 데이터베이스

첫번째꺼 누르고 맨 아래부분

여기서 버전 맞는거 다운

3. 압축 풀어만 놓으시고 설치



​

[원격에서 쓸 수 있는 관리자 계정 만들기]

그 서버라는 컴퓨터는 (현재 내 컴터가 아니라) 서버실에.

사무실에서 원격으로 제어하는게 서버.

-- 현재 우리는 서버실 --

​

# cmd

​

sqlplus : 오라클 db접속 프로그램명

/ : 지금 접속한 OS의 계정을 써서

as sysdba : 관리자 권한으로

​

```
sqlplus / as sysdba

```

​



(원격으로 쓸 수 있는 계정 생성)

```
create user 아이디 identified by 비번;

```

​

이제 그 아이디에 권한을 부여

```

grant connect, resource, dba to 아이디;

```

​

DB파일 저장될 폴더 하나 준비

C:\Users\soldesk\Desktop\myDB

한글있으면 c에다가

C:\mydb

​



[다] 이제 우리가 client / 관리자 계정 권한이 부여된 원격계정

​

OracleDB서버 접속하려면 instantClient가 필요

basic : 기본 프로그램

sqlplus : 접속 프로그램

jdbc : JavaDBConnector

한군데 압축 해제

​

instant 들어가서 cmd

```
sqlplus 아이디/비번@ip주소:1521/DB이름(xe)

create sequence aa_seq;

lsnrctl

```

​

window >show view >other > datamanagement > data source explorer

database connections > oracle

나침반 oracle thin driver 11 , jar list oracle exe(app data)

host:localhost (ipconfig)

servicename: xe

portnumber:1521

username:c##cmw

password:cmw