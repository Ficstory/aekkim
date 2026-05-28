# SSAFY 금융망

### 카트 결제

- 설명: 조회한 가맹점에서 카드 결제합니다.

- HTTP URL (HTTP Method: POST)
```
https://finopenapi.ssafy.io/ssafy/api/v1/edu/creditCard/createCreditCardTransaction
```

- 요청 메시지 명세

|변수명|설명|TYPE|필수|비고|
|:---|:---|:---|:---|:---|
|Header|공통|||Y|
|cardNo|카드번호|String|16|Y|
|cvc|카드보안코드|String|3|Y|
|merchantid|가맹점ID|Long||Y|
|paymentBalance|거래금액|Long||Y|

- 요청 메시지 형태
```
{
    "Header": {
        "apiName": "createCreditCardTransaction",
        "transmissionDate": "20240408",
        "transmissionTime": "135600",
        "institutionCode": "00100",
        "fintechAppNo": "001",
        "apiServiceCode": "createCreditCardTransaction",
        "institutionTransactionUniqueNo": "20240215121212123571",
        "apiKey": "21d5e78661d7490895eaebb24f1dfc42",
        "userKey": "4dfb0125-27c9-4ab1-9c72-28772c59894a"
    },
    "cardNo": "1005518816096479",
    "cvc": "725",
    "merchantId": "1",
    "paymentBalance": "500000"
}
```

---
