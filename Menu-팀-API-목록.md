**Menu 팀 API 목록 입니다.**

# 메뉴
- 메뉴 목록 조회 (`GET /menu`)
  - 카테고리별로 조회
- 메뉴 정보 등록 (`POST /menu`)
- 메뉴 정보 수정 (`PUT /menu/{menuId}`)
- 메뉴 주문 가능 여부 수정 (`PATCH /menu/{menuId}`)

# 매장 
_지점을 매장으로 용어 변경함_
- 매장 목록 조회 (`GET /store`)
  - 내 위치에서 가까운 순서로 조회
- 매장 정보 등록 (`POST /store`)
- 매장 정보 수정 (`PUT /store/{storeId}`)
- 매장 정보 삭제 (`DELETE /store/{storeId}`)

# 카테고리
- 카테고리 목록 조회 (`GET /category`)

# 검토필요
- 현재 데이터 크기에서 상세 조회가 필요할까?
  - 메뉴 상세 조회 (`GET /menu/{menuId}`)
  - 매장 상세 조회 (`GET /store/{storeId}`)