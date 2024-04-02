메뉴 팀 자료

# 메뉴 이미지 파일
<details open>
<summary>이미지 링크 목록</summary>

|순번|이미지|URL|
|--|---|---|
|1|<img src="https://github.com/HeeHeePresso/Backend/assets/49651099/58dca505-0a34-4926-a0aa-336a91c864c9" height="100">|https://github.com/HeeHeePresso/Backend/assets/49651099/58dca505-0a34-4926-a0aa-336a91c864c9|
|2|<img src="https://github.com/HeeHeePresso/Backend/assets/49651099/2ba003c2-ddd6-41cf-bb7e-e3a18b7e2eec" height="100">|https://github.com/HeeHeePresso/Backend/assets/49651099/2ba003c2-ddd6-41cf-bb7e-e3a18b7e2eec|
|3|<img src="https://github.com/HeeHeePresso/Backend/assets/49651099/d07ac25f-803e-4f0d-bb8a-11af169b6d5c" height="100">|https://github.com/HeeHeePresso/Backend/assets/49651099/d07ac25f-803e-4f0d-bb8a-11af169b6d5c|
|4|<img src="https://github.com/HeeHeePresso/Backend/assets/49651099/44e92102-aac4-47f2-8938-1e53cb38cb69" height="100">|https://github.com/HeeHeePresso/Backend/assets/49651099/44e92102-aac4-47f2-8938-1e53cb38cb69|
|5|<img src="https://github.com/HeeHeePresso/Backend/assets/49651099/e6ecb434-e975-4871-b53e-0699412c8aa6" height="100">|https://github.com/HeeHeePresso/Backend/assets/49651099/e6ecb434-e975-4871-b53e-0699412c8aa6|
|6|<img src="https://github.com/HeeHeePresso/Backend/assets/49651099/f5009c10-9044-4da4-bc9c-6d4fa466bd8a" height="100">|https://github.com/HeeHeePresso/Backend/assets/49651099/f5009c10-9044-4da4-bc9c-6d4fa466bd8a|
|999|<img src="https://github.com/HeeHeePresso/Backend/assets/49651099/7febfe0c-4aa9-47c1-8e74-cac555327349" height="100">|https://github.com/HeeHeePresso/Backend/assets/49651099/7febfe0c-4aa9-47c1-8e74-cac555327349|
</details>

# 메뉴 팀 API 목록
**Menu 팀 API 목록 입니다.**

## 메뉴
- 메뉴 목록 조회 (`GET /menu`)
  - 카테고리별로 조회
- 메뉴 상세 조회 (`GET /menu/{menuId}`)
- 메뉴 정보 등록 (`POST /menu`)
- 메뉴 정보 수정 (`PUT /menu/{menuId}`)
- 메뉴 주문 가능 여부 수정 (`PATCH /menu/{menuId}`)

## 매장 
_지점을 매장으로 용어 변경함_
- 매장 목록 조회 (`GET /store`)
  - 내 위치에서 가까운 순서로 조회
- 매장 정보 등록 (`POST /store`)
- 매장 정보 수정 (`PUT /store/{storeId}`)
- 매장 정보 삭제 (`DELETE /store/{storeId}`)

## 카테고리
- 카테고리 목록 조회 (`GET /category`)

## 검토필요
- 현재 데이터 크기에서 상세 조회가 필요할까?
  - 매장 상세 조회 (`GET /store/{storeId}`)