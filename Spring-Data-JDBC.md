자료 : 

https://docs.spring.io/spring-data/relational/reference/index.html

https://www.youtube.com/watch?v=cflK7FTGPlg

# Entity 클래스의 설계와 퍼시스턴스 프레임워크의 활용

## 패턴과 이름
- Java Beans
- vo
- dto
- entity

## VO vs DTO vs ENTITY
VO (value object) : 값이 같으면 동일하다고 간주되는, 식별성이 없는 작은 객체 (Ex: Money, Color)

DTO (data transfer object) : 레이어간 데이터를 전달하는 객체?, Data Holder

ENTITY 
- 실체, DB테이블과 대응되는 객체
- 연속성과 식별성의 맥락에서 정의되는 객체

## ENTITY를 감추기
외부 노출용 DTO 만들기 👍 
- ENTITY -> DTO 변환 로직은 컴파일 타임에 체크된다
- DTOc 는 비교적 단순한 구조로 가져갈 수 있다
- 여러 ENTITY 를 조합할 수 있는 여지가 생긴다

## AGGREGATE로 ENTITY 끊기
AGGREGATE? : 하나의 단위로 취급되는 연관된 객체군, 객체망
- ENTITY와 VO의 묶음
- 엄격한 데이터 일관성, 제약사항이 유지되어야 할 단위
- Transaction, Lock의 필수 범위
- 불변식이 적용되는 단위 (데이터가 변경될 때마다 유지돼야 하는 규칙)
- Document DB와 어울림 

AGGREGATE 1개당 REPOSITORY 1개

AGGREGATE는 직접 참조하지 않고 아이디를 참조하기

# Spring Data JDBC
