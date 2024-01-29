## 001. 유즈케이스
### 사용자 인증
- 소셜 로그인 (최초 로그인 사용자 정보 저장)

### 사용자 프로필
- 사용자 닉네임 관리

### 집밥 레시피
- 레시피 작성
- 레시피 목록 조회
- 레시피 상세 조회

### 집밥 레시피 관리
- 레시피 스크랩/좋아요 기능
- 레시피 댓글 남기기

## 002. API
### 사용자 인증
- OAuth2 소셜 로그인 (Refresh Token 발급) `GET /api/v1/oauth/login/{socialId}`
- 소셜 로그아웃 (Access/Refresh Token 만료) `GET /api/v1/oauth/logout`
- Access Token 재발급 `POST /api/v1/oauth/token`

### 사용자 프로필
- 사용자 프로필 조회 `GET /api/v1/users/{userId}`
- 사용자 닉네임 변경 `PUT /api/v1/users/{userId}/nickname`

### 집밥 레시피
- 레시피 작성 `POST /api/v1/recipes/create`
- 레시피 목록 조회 `GET /api/v1/recipes`
- 레시피 상세 조회 `GET /api/v1/recipes/{recipeId}`
- 레시피 수정 `PUT /api/v1/recipes/{recipeId}`
- 레시피 삭제 `DELETE /api/v1/recipes/{recipeId}`

### 집밥 레시피 코드 조회
- 레시피 카테고리 조회 `GET /api/v1/code/category`
- 레시피 재료 코드 조회 `GET /api/v1/code/ingredient`

### 집밥 레시피 스크랩/추천
- 스크랩한 레시피 조회 `GET /api/v1/clipping`
- 레시피 스크랩 `POST /api/v1/clipping/{recipeId}`
- 스크랩한 레시피 삭제 `DELETE /api/v1/clipping/{recipeId}`
- 레시피 추천(좋아요) `POST /api/v1/recommend/{recipeId}`
- 레시피 추천(좋아요) 취소 `DELETE /api/v1/recommend/{recipeId}`

### 집밥 레시피 댓글(코멘트)
- 레시피 댓글 작성 `POST /api/v1/comment/{recipeId}/create`
- 레시피 댓글 조회 `GET /api/v1/comment/{recipeId}`
- 레시피 댓글 수정 `PUT /api/v1/comment/{recipeId}/{commentId}`
- 레시피 댓글 삭제 `DELETE /api/v1/comment/{recipeId}/{commentId}`