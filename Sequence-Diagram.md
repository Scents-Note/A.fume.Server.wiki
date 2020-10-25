## 개요

본 Sequence Diagram은 **향수 전문 정보 서비스인 A.fume의 각각의 User Case 별로 객체 상호작용**을 나타내기 위하여 작성한다.

### 목적

본 Sequence Diagram의 주요 목적은 다음과 같다

* A.fume Project의 주요 기능을 정의
* Use Case를 기반으로 각각의 객체의 상호작용을 나타낼 수 있다.
* 이 Sequence Diagram에서 발생한 메소드들을 활용하여 Class Diagram을 작성한다.

## Sequence Diagram Name Format

* FUM-SEQ-000-000-XXXX

	| Key   | 설명 |
	|-------| :-- |
	| FUM   | 프로젝트 코드 |
	| SEQ   | Sequence Diagram 코드 |
	| 000   | 대분류 번호 |
	| 000   | 소분류 번호 |
	| XXXX  | Usecase 이름 |


## Usecases 별 Sequence Diagram

> 000: 사용자

* [FUM-SEQ-000-001-사용자 회원가입](https://github.com/A-fume/A.fume.Server/wiki/FUM-SEQ-000-001-사용자_회원가입)

* [FUM-SEQ-000-002-사용자 로그인](https://github.com/A-fume/A.fume.Server/wiki/FUM-SEQ-000-002-사용자_로그인)

* [FUM-SEQ-000-003-사용자 프로필설정](https://github.com/A-fume/A.fume.Server/wiki/FUM-SEQ-000-003-사용자_프로필설정)

* [FUM-SEQ-000-004-사용자 아이디찾기](https://github.com/A-fume/A.fume.Server/wiki/FUM-SEQ-000-004-사용자_아이디찾기)

* [FUM-SEQ-000-005-사용자 비밀번호찾기](https://github.com/A-fume/A.fume.Server/wiki/FUM-SEQ-000-005-사용자_비밀번호찾기)

* [FUM-SEQ-000-006-사용자 로그아웃](https://github.com/A-fume/A.fume.Server/wiki/FUM-SEQ-000-006-사용자_로그아웃)

* [FUM-SEQ-000-007-사용자 회원탈퇴](https://github.com/A-fume/A.fume.Server/wiki/FUM-SEQ-000-007-사용자_회원탈퇴)

> 001: 향수 정보

* [FUM-SEQ-001-001-향수 검색](https://github.com/A-fume/A.fume.Server/wiki/FUM-SEQ-001-001-향수_검색)

* [FUM-SEQ-001-002-향수 정보 조회](https://github.com/A-fume/A.fume.Server/wiki/FUM-SEQ-001-002-향수_정보_조회)

* [FUM-SEQ-001-003-향수 추천](https://github.com/A-fume/A.fume.Server/wiki/FUM-SEQ-001-003-향수_추천)

_TODO:  후기 or 시향기에 대한 내용 구체적으로 정해진 이후에 아래 내용 수정 필요_

* [FUM-SEQ-001-004-향수 후기 작성](https://github.com/A-fume/A.fume.Server/wiki/FUM-SEQ-001-004-향수_후기_작성) 

* [FUM-SEQ-001-005-향수 후기 좋아요](https://github.com/A-fume/A.fume.Server/wiki/FUM-SEQ-001-005-향수_후기_좋아요)

* [FUM-SEQ-001-006-향수 후기 댓글 작성](https://github.com/A-fume/A.fume.Server/wiki/FUM-SEQ-001-006-향수_후기_댓글_작성)


> 002: 위시리스트

* [FUM-SEQ-002-001-위시리스트 추가](https://github.com/A-fume/A.fume.Server/wiki/FUM-SEQ-002-001-위시리스트_추가)

* [FUM-SEQ-002-002-위시리스트 순서 바꾸기](https://github.com/A-fume/A.fume.Server/wiki/FUM-SEQ-002-002-위시리스트_순서_바꾸기)

* [FUM-SEQ-002-003-위시리스트 삭제](https://github.com/A-fume/A.fume.Server/wiki/FUM-SEQ-002-003-위시리스트_삭제)

> 003: 시향노트

* [FUM-SEQ-003-001-시향 노트 작성](https://github.com/A-fume/A.fume.Server/wiki/FUM-SEQ-003-001-시향노트_작성)

* [FUM-SEQ-003-002-시향 노트 조회](https://github.com/A-fume/A.fume.Server/wiki/FUM-SEQ-003-002-시향노트_조회)

> 004: 컬렉션

* [FUM-SEQ-004-001-컬렉션 조회](https://github.com/A-fume/A.fume.Server/wiki/FUM-SEQ-004-001-컬렉션_조회)

* [FUM-SEQ-004-002-컬렉션 등록](https://github.com/A-fume/A.fume.Server/wiki/FUM-SEQ-004-002-컬렉션_등록)

* [FUM-SEQ-004-003-컬렉션 수정](https://github.com/A-fume/A.fume.Server/wiki/FUM-SEQ-004-003-컬렉션_수정)

* [FUM-SEQ-004-004-컬렉션 삭제](https://github.com/A-fume/A.fume.Server/wiki/FUM-SEQ-004-004-컬렉션_삭제)

* [FUM-SEQ-004-005-향수 취향 분석](https://github.com/A-fume/A.fume.Server/wiki/FUM-SEQ-004-004-향수_취향_분석)


> 005: 설정


> 006: 커뮤니티

> 007: shop


> [Reference link](https://github.com/mc500/smv/blob/master/docs/Overview.md)