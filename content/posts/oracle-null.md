---
title: 분명 같은 값인데 왜 조인이 안 되지? (NULL = NULL)
date: 2026-12-27
tags:
  - SQL
  - Oracle
---

주문 테이블과 배송 테이블을 조인할 일이 있었습니다. 컬럼 네 개만 맞춰 주면 끝.

```sql
SELECT *
  FROM ORDERS o, DELIVERY d
 WHERE o.SHOP_ID   = d.SHOP_ID
   AND o.ORDER_DT  = d.ORDER_DT
   AND o.ORDER_NO  = d.ORDER_NO
   AND o.OPTION_CD = d.OPTION_CD;
```

바로 돌려봤습니다.

**선택된 행 없음.**

네? 데이터가 없나 싶어서 배송 테이블 값을 그대로 뽑아 하드코딩 해 봤습니다.

```sql
SELECT *
  FROM ORDERS o
 WHERE o.SHOP_ID  = 'S001'
   AND o.ORDER_DT = '20261201'
   AND o.ORDER_NO = 1;
```

어? 나옵니다. 값은 멀쩡히 있는데 조인만 안 됩니다;;

## 범인은 NULL

범인은 `OPTION_CD`였습니다. 옵션 없는 주문은 양쪽 다 NULL이었던 거죠.

아니, 둘 다 비어 있으면 같은 거 아닌가? `NULL = NULL`은 당연히 참 아닌가?

바로 돌려봤습니다.

```sql
SELECT * FROM DUAL WHERE NULL = NULL;
```

**선택된 행 없음.**

## 왜 참이 아닌데?

NULL은 0도 공백도 아닌 "**모르는 값**"이기 때문입니다.

모르는 값이랑 모르는 값이 같냐고 물으면? **모릅니다.** 그래서 `NULL = NULL`은 TRUE도 FALSE도 아닌 **UNKNOWN**이 됩니다.

그런데 `WHERE`절은 TRUE인 행만 보여줍니다. 앞의 컬럼 세 개가 다 맞아도 `OPTION_CD`에서 UNKNOWN이 나오는 순간 그 행은 탈락입니다.

```sql
SELECT * FROM DUAL WHERE 1=1;                    -- 1행
SELECT * FROM DUAL WHERE 1=1 AND NULL = NULL;    -- 0행
```

그렇다고 조인 결과가 무조건 전부 사라지는 건 아닙니다. `OPTION_CD`가 NULL이 아니고 값이 같은 행은 정상적으로 나옵니다.

| ORDERS의 OPTION_CD | DELIVERY의 OPTION_CD | 조회 여부 |
|---|---|---|
| `'RED'` | `'RED'` | 나옴 |
| `'RED'` | `'BLUE'` | 안 나옴 |
| NULL | NULL | 안 나옴 |
| `'RED'` | NULL | 안 나옴 |

## 그럼 어떻게 조인할까

저는 `NVL`로 해결했습니다. NULL을 잠깐 다른 값으로 바꿔서 비교하는 겁니다.

```sql
   AND NVL(o.OPTION_CD, 'NONE') = NVL(d.OPTION_CD, 'NONE')
```

이러면 `'NONE' = 'NONE'`이 되니 조인 성공.

단, 실제 데이터에 `'NONE'`이 있으면 엉뚱한 행끼리 붙습니다. 컬럼에 함수를 씌우면 일반 인덱스를 타기도 어려워지고요.

그게 찝찝하다면 조건을 풀어 쓰면 됩니다.

```sql
   AND (o.OPTION_CD = d.OPTION_CD
        OR (o.OPTION_CD IS NULL AND d.OPTION_CD IS NULL))
```

`DECODE`는 특이하게 NULL끼리 같다고 봐주기 때문에 이것도 됩니다.

```sql
   AND DECODE(o.OPTION_CD, d.OPTION_CD, 1, 0) = 1
```

## 그럼 빈 문자열은?

`NAME = ''`랑 `NAME IS NULL`은 같을까요?

다릅니다. Oracle은 `''`를 NULL로 취급합니다. 즉 `NAME = ''`는 `NAME = NULL`이랑 같은 말입니다.

```sql
SELECT * FROM T WHERE NAME = '';    -- 0행
SELECT * FROM T WHERE NAME IS NULL; -- ID 1, 2
```

분명 `''`로 넣었는데 `''`로는 못 찾습니다. 
