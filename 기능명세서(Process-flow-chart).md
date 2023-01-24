# TOC

1. [OAuth 인가]()
2. \[(관리자) 상품 수정\]
3. \[상품 바로 주문\]
4. \[상품 주문 전체 취소\]
5. \[(관리자) 재고 업데이트\]
6. \[(관리자) 상품 예약 기능\]
7. \[장바구니 추가\]
8. \[장바구니 제거\]
9. \[장바구니 자동 삭제\]

---

# 주요 기능별 로직 설명
## 상품 재고 업데이트

- ID : G_SHOP05_STOCK01
- 기능 설명 : 상품 수량을 증가, 감소시키는 기능
- 비고 : 품절 처리, 입고 처리
- Chart

```mermaid
  sequenceDiagram
    autonumber
    client ->> server: 재고 수량 증가/감소 요청
    server -->> db : 상품 조회
    alt 상품이 존재 하는 경우
    server -->> db : 아이탬 개수 업데이트
    server -->> client : 200 성공 반환
    else 아이탬이 없는 경우
    server -->> client : 400 ERROR 실패 반환
    end
```
---
## 상품수정

- ID : G_SHOP02_GOODS04
- 기능 설명 : 상품의 변경 가능한 정보를 수정하는 기능
- 비고 : 상품이름, 카테고리, 가격, 상세설명, 옵션, 판매여부

```mermaid
  sequenceDiagram
    autonumber
    client ->> server: 상품 수정 요청
    alt 성공한 경우
    server -->> db : 상품 수정 요청
    db -->> server : 수정 성공 반환
    server -->> client: 성공 반환
    else 관리자가 아닌 경우  
    server -->> client: 401 ERROR 실패 반환
    else 상품이 존재하지 않는 경우 
    server -->> client: 400 ERROR 실패 반환
    else 이미지가 업로드 되지 않는 경우  
    server -->> client: 500 ERROR 실패 반환
    end
```
---
## 장바구니 제거

- ID : G_SHOP07_BASKET02
- 기능 설명 : 장바구니에서 선택한 상품을 제거하는 기능
- 비고 : 복수 선택 가능

```mermaid
  sequenceDiagram
    autonumber
    client ->> server: 장바구니 제거 요청
    alt 성공한 경우
    server -->> db : 장바구니 제거 요청
    db -->> server : 삭제 성공 반환
    server -->> client: 성공 반환
    else 장바구니에 상품이 존재하지 않는 경우 
    server -->> client: 200 ERROR 실패 반환
    end
```
---
## 장바구니 자동 삭제
- ID : G_SHOP07_BASKET03
- 기능 설명 : 장바구니에 있는 품목을 자동으로 삭제하는 기능
- 비고 : 장바구니 품목을 자동으로 삭제하는 기능이다. 이때, 마지막으로 장바구니가 업데이트 된 시점을 기점으로 24시간동안 장바구니 품목을 유지하고 제거한다. 이때 redis DB를 사용해서 자동으로 데이터를 유지하고 제거한다.
    - 1. 장바구니에 품목을 추가
    - 2. 기존 회원 장바구니에 있는 품목들을 redis DB에서 조회
    - 3. 해당 품목들의 expiretime을 24시간으로 업데이트
- Chart
```mermaid
  sequenceDiagram
    autonumber
    client ->> server: 장바구니 품목 등록
    server -->> db : 상품 조회
    alt 상품이 존재 하는 경우
    server -->> Redis : 상품 조회
    Redis -->> server : 장바구니 품목 데이터
    server -->> Redis : expire time 24시간으로 업데이트
    server -->> client : 200 성공 반환
    else 상품이 없는 경우
    server -->> client : 400 ERROR 실패 반환
    end
```