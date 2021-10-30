# 테이블 만들기

```
CREATE TABLE 테이블명 (

필드명(열) 자료형 옵션,

필드명(열) 자료형 옵션

...

);


```


​

## 데이터 삽입

```
insert into person values ('kim', 20);

insert into person values ('lee', 30);

```

## 조회

```
select * from person;

```

​

## 테이블 삭제 

```
drop table person cascade constraint

purge;


```


# 글자 (String)

글자수 자리에

3 > 3bytes

한글 : 1글자 3바이트

영어 : 1글자 1바이트

​

char(글자 수) - 불변

char(3 char) > 무조건 3글자

​

varchar2(글자 수) - 가변

varchar2(10char) > 실제 글자 수 만큼만

3글자만 저장하면 남는 공간은 반환



​

# 숫자 

number(자리수)

number(3) : 최대 3자리 정수

number(5, 2) : 전체가 5자리 소수점이하 2자리 

123.45

​



# 날짜

​

date

sysdate 



#  테이블 생성

```
CREATE TABLE product (

p_name varchar2(30 char),

p_price number(7),

​

);


```
​

# 값 넣기 Create rud

```
CREATE TABLE product (

p_name varchar2(30 char),

p_price number(7),

​

);


```

​

# 조회 c Read ud

```
select * from product

```

​

# 테이블 삭제 

```
drop table product cascade constrain purge;

```

# cf)

--여러줄 블록지정 >> alt + x

-- 한줄 실행 : alt + s(그줄에 커서 놓고)

​

-- 오라클 대소문자 구분 x 다 대문자

-- DBA : 서버 전원관리, 백업/복구, 계정관리 

-- DBP : CRUD (create read update delete)

-- sql (Structured Query Language) : DB를 제어하는 언어

--문장끝 ;

​

​