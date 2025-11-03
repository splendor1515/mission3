# 중고마켓 & 자유게시판 프로젝트

## 프로젝트 개요

- PostgreSQL 기반의 중고마켓 및 자유게시판 API
- 댓글, 이미지 업로드, 유효성 검증 포함
- Render.com 배포

## 요구사항 구현

### 공통

- [x] PostgreSQL 사용
- [x] 데이터 모델 관계에 onDelete 설정
- [x] 데이터베이스 시딩 코드 작성
- [x] 각 API 상태 코드 및 에러 처리

### 중고마켓

- Product 모델: id, name, description, price, tags, createdAt, updatedAt
- 상품 등록, 상세 조회, 수정(PATCH), 삭제
- 상품 목록 조회: offset pagination, 최신순 정렬, 검색

### 자유게시판

- Article 모델: id, title, content, createdAt, updatedAt
- 게시글 등록, 상세 조회, 수정, 삭제
- 게시글 목록 조회: offset pagination, 최신순 정렬, 검색

### 댓글

- 중고마켓/자유게시판 댓글 등록, 수정(PATCH), 삭제
- 댓글 목록 조회: cursor pagination

### 유효성 검증

- 상품/게시글 등록 시 필수 필드 검증 미들웨어

### 이미지 업로드

- Multer를 사용한 이미지 업로드 API
- 업로드 경로 response 반환

### 에러 처리

- 400 시리즈 사용자 입력 오류
- 404 리소스 없음
- 500 서버 오류

### 라우트 구조

- 중복 라우트 제거: `app.route()`
- 기능별 라우트 모듈 분리: `express.Router()`
