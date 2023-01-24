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

## 상품 재고 업데이트

- ID : G_SHOP05_STOCK01
- 기능 설명 : 상품 수량을 증가, 감소시키는 기능
- 비고 : 품절 처리, 입고 처리
- Chart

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
    server -->> client: code:ERROR 및 message 함께 실패 반환
    else 상품이 존재하지 않는 경우 
    server -->> client: code:ERROR 및 message 함께 실패 반환
    else 이미지가 업로드 되지 않는 경우  
    server -->> client: code:ERROR 및 message 함께 실패 반환
    end
```

## 장바구니 제거

- ID : G_SHOP02_GOODS04
- 기능 설명 : 상품의 변경 가능한 정보를 수정하는 기능
- 비고 : 상품이름, 카테고리, 가격, 상세설명, 옵션, 판매여부

```mermaid
  sequenceDiagram
    autonumber
    client ->> server: 장바구니 제거 요청
    alt 성공한 경우
    server -->> db : 장바구니 제거 요청
    db -->> server : 삭제 성공 반환
    server -->> client: 성공 반환
    else 장바구니에 상품이 존재하지 않는 경우 
    server -->> client: code:ERROR 및 message 함께 실패 반환
    end
```

---