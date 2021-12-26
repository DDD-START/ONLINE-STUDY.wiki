

이책은..

- DDD 입문자를 위한 책. 고수 X.
- 추천 대상 독자 
  - 3~4년 개발 경험 
  - JAVA 사용
  - 스프링MVC, JPA
- 1~2장: 도메인 모델이 무엇인지
- 2장: 상위 수준에서 아키텍처의 4 영역과 DIP 패턴 
- 3~5장: Aggregate와 Repository
- 4장: Repository 구현 방법
- 5장: Repository 조회 기능 - 정렬, 페이징 등
- 6장: 응용서비스와 표현 영역
- 7장: 도메인 서비스가 필요한 이유와 구현
- 8장: Aggregate와 Transaction 범위, 애그리거트의 트랜잭션처리를 위해 
- 9장: Bounded Context
- 10장: 이벤트
- 11장: CQRS

# CH01 도메인 모델의 시작 

## 도메인

- 책구매 
  - 목차와 평가 보기, 장바구니담기, 쿠폰찾기, 카드결제/가상계좌입금, 배송추적
- 이러한 기능을 가진 **온라인서점**은 소프트웨어로 해결하고자 하는 도메인 영역이 된다. 
- 도메인은 다시 하위도메인으로
  - 주문
    - 결제, 배송, 혜택, etc
- (경우에 따라) 외부 시스템 이용 
  - 결제 - 외부 PG
  - 배송 - 외부 물류
  - 즉, 도메인 밑에 서브도메인이 필요에 따라 변경이 될 수도 

## 도메인 모델

- 특정 도메인을 개념적으로 표현한 것.

  - UML이든 객체 관계도로 표현하든 개념적으로만 표현하면 된다. 
  - 사례: 주문 도메인
    - 주문수량 설정 -> 배송지 입력 -> 결제수단 선택 후 계산 -> 주문 완료 -> 출발안했음, 배송지 변경 가능

  ![image-20211223110703141](D:\0 Google Drive\03 스터디 모임\DDD\1주차 발표.assets\image-20211223110703141.png)

- ★★ 위 객체 다 설명 ★ ★ 

- 객체 뿐만 아니라 도메인을 나타낼 수 있다면, 다른 대체제도 모두 가능하다. 

  - e.g. 아래 상태 다이어그램 

- 즉, 객체를 이용한 도메인 모델 = 이해와 지식 공유 도움

- 객체로 모델링 뿐만 아니라 상태 다이어그램 이용 가능

![image-20211223111133178](D:\0 Google Drive\03 스터디 모임\DDD\1주차 발표.assets\image-20211223111133178.png)



## 도메인 모델 패턴

- 가장 흔한 Application 아키텍처
  - 4 계층: 표현 - 응용 - 도메인 - 인프라스트럭처(DB)
- 계층별 역할
  - 표현 - UI. 사용자/외부시스템 요청 처리하고 보여준다. 
  - 용 - 사용자 요청 기능 실행. 업무 로직 X. 도메인 계층 조합해서 기능 실행.
  - 도메인 - 도메인 규칙 구현.
  - 인프라 - DB나 메시징 외부 시스템 연동하여 처리
- 어떤 코드가 도메인 계층에?
  - 사례: 주문 도메인 규칙 
    - 규칙1: 출고 전에 배송지 변경 가능
    - 규칙2: 주문 취소는 배송전에만 가능
    - 아래는 반영 코드
      - 주문 상태 5가지 - 결제대기, 상품준비중, 선적중, 배송중, 배송완료
      - 즉, 주문 도메인 일부를 도메인 모델 패턴으로 구현

```java
public class Order {
    private OrderState state;
    private ShippingInfo shippingInfo;
    public void changeShippingInfo(ShippingInfo newShippingInfo) {
        if (!state.isShippingChangeable()) {
            throw new IllegalStateException("can’t change shipping in" + state);
            this. shippingInfo = newShippingInfo;
        }
        public void changeShipped() {
            // 로직 검사 
            this.state = OrderState.SHIPPED;

        }
    }
}

public enum OrderState {
    PAYMENT_WAITING {
        public boolean isShippingChangeable() {
            return true;
        }
    }
    PREPARING {
        public boolean isShippingChangeable() {
            return true;
        }
    },
    SHIPPED, DELIVERING, DELIVERY_COMPLETED;
    public boolean isShippingChangeable() {
        return false;
    }
}
```

- 리팩토링: OrderState는 Order에 속한 데이터이다. 즉, 배송지 변경 가능 여부 판단 코드는 Order로 이동 가능.

```java
public class Order {
    private OrderState state;
    private ShippingInfo shippingInfo;
    public void changeShippingInfo(ShippingInfo newShippingInfo) {
        if (!isShippingChangeable()) {
            throw new IllegalStateException("can’t change shipping in" + state);
        }
        this.shippingInfo = newShippingInfo;
    }
    private boolean isShippingChangeable() {
        return state == OrderState.PAYMENT WAITING ||
            state == OrderState.PREPARING;
    }
}
public enum OrderState {
    PAYMENT_WAITING, PREPARING, SHIPPED, DELIVERING, DELIVERY_COMPLETED;
}

```

- 요약
  - 포인트: 주문과 관련된 중요한 업무 규칙을 주문 도메인 모델인 2개의 객체에서 하고 있다는것.
- 부록
  - 노트 -> 잘 이해 안감 ★
    - 도메인 모델 혼용 사용
      - 도메인 자체 표현하는 개념적인 모델 뿐만 아니라,
      - 계층을 구현할때 사용하는 객체 모델도 도메인 모델로 사용
  - 개념모델 vs 구현모델
    - 문제를 분석하고 개념 모델로 결과물을 뽑아낸 뒤, 구현 모델로 전환한다.

## 도메인 모델 도출

- 모델 도출하기 위해선, 기획서, USE CASE, 사용자 스토리로 초안 만들기.

- 모델링 기본 작업들

  - 핵심 구성 요소
  - 규칙
  - 기능 

- 주문 관련 요구사항

  1. 최 소 한 종 류 이 상 의 상 품 을 주 문 해 야 한 다 .
  2. 한 상 품 을 한 개 이상 주 문 할 수 있 다 .
  3. 총 주 문 금 액 은 각 상 품 의 구 매 가 격 합 을 모 두 더 한 금 액 이 다 .
  4. 각 상 품 의 구 매 가 격 합 은 상 품 가 격 에 구 매 개 수 를 곱 한 값 이 다 .
  5. 주 문 할 때 배 송 지 정 보 를 반 드 시 지 정 해 야 한 다 .
  6. 배 송 지 정 보 는 받 는 사 람 이 름 , 전 화 번 호 , 주 소 로 구 성 된 다 .
  7. 출 고 를 하 면 배 송 지 정 보 를 변 경 할 수 없 다 .
  8. 출 고 전 에 주 문 을 취 소 할 수 있 다 .
  9. 고 객 이 결 제 를 완 료 하 기 전 에 는 상 품 을 준 비 하 지 않 는 다 .

- 이로 알 수 있는 4가지 기능

  - 이 기능들을 메소드로 추가할 경우

  - ```java
    public class Order {
        // 1 출고 상태로 변경하기
        public void changeShipped() { .. } 
        // 2 배송지 정보 변경하기
        public void changeShippingInfo(ShippingInfo newShipping) { .. }
        // 3 주문 취소하기
        public void cancel() { .. }
        // 4 결제완료로 변경하기
        public void completePayment() { .. }
    }
    ```

- 2, 4 요구사항에 의해 주문 항목이 어떤 데이터로 구성될 지 알 수 있다.

  - OrderLine 객체 참고 

```java
public class OrderLine {
    private Product product;
    private int price; // 개당 가격
    private int quantity; // 상품 개수
    private int amounts; // 총금액
    public OrderLine(Product product, int price, int quantity) {
        this.product = product;
        this.price = price;
        this.quantity = quantity;
        this.amounts = calculateAmounts();
    }
    private int calculateAmounts() { // 총 금액 계산 
        return price * quantity;
    }
    public int getAmounts() { ... }
}
```

- 요구사항 1과 3은 Order와 OrderLine의 관계를 보여준다. 따라서 Order를 다음과 같이 변경.

```java
public class Order {
    private List<OrderLine> orderLines;
    private int totalAmounts;
    public Order(List<OrderLine> orderLines) {
        setOrderLines(orderLines);
    }
    private void setOrderLines(List<OrderLine> orderLines) {
        verifyAtLeastOneOrMoreOrderLines(orderLines); // 요구사항 1: 최소 1개 이상
        this.orderLines = orderLines;
        calculateTotalAmounts(); // 요구사항 3: 총 주문 합계 계산
    }
    private void verifyAtLeastOneOrMoeOrderLines(List<OnderLine> orderLines) {
        if (orderLines == null || orderLines.isEmpty()) {
            throw new IllegalArgumentException("no OrderLine");
        }
    }
    private void calculateTotalAmounts() {
        this.totalAmounts = new Money(orderLines.stream()
                                      .mapToInt(x ->
                                                x.getAmounts().getValue()).sum());
    }
    //... 다른 메서드
}

```

- ShippingInfo

```java
public class ShippingInfo {
    private String receiverName;
    private String receiverPhoneNumber;
    private String shippingAddressi;
    private String shippingAddress2;
    private String shippingZipcode;
    //... 다른 메서드
}

```

- 요구사항 5에 따라, Order를 생성 할때 OrderLine 뿐만 아니라 ShippingInfo도 함께 전달해야 한다.
- 생성자에 반영

```java
public class Order {
    private List<OrderLine> orderLines;
    private int totalAmounts;
    public Order(List<OrderLine> orderLines, ShippingInfo shippingInfo) {
        setOrderLines(orderLines);
        setShippingInfo(shippingInfo); // 요구사항5: 배송지 안적으면 에러! = 필수
    }

    private void setShippingInfo(ShippingInfo shippingInfo){
        if(shippingInfo == null) 
            throw new IllegalArguamentException("no shipping info")
            this.shippingInfo = shippingInfo;
    }
    //... 다른 메서드
}

```

- 요구사항 7, 8 (9번도 관련)
  - Enum 이용하여 상태로 표현하기

```java
public enum OrderState {
    PAYMENT_WAITING, PREPARING, SHIPPED, DELIVERING, DELIVERY_COMPLETED;
}
```

- Order에 해당 요구사항을 적용하면,
  - 주목: isShippingChangeable -> verifyNotYetShipped
    - 시간이 흐르며 도메인을 더 잘 알았기에, 리팩토링
      - 배송지 정보 변경와 주문취소가 "출고전에 가능" 이라는 제약조건을 찾게되었기에~

```java
public class Order {
    private OrderState state;
    public void changeShippingInfo(ShippingInfo newShippingInfo) {
        verifyNotYetShipped();
        setShippingInfo(newShippingInfo);
    }
    public void cancel() {
        verifyNotYetShipped();
        this.state = OrderState.CANCELED;
    }
    private void verifyNotYetShipped() { // isShippingChangeable에서 변경 
        if (state != OrderState.PAYMENT_WAITING & state != OrderState.PREPARING)
            throw new IllegalStateException("aleady shipped");
    }
}
```



## Entity와 Value

- 도출한 모델은 엔티티와 밸류로 구분 가능
- 도메인 구현을 위해, 둘의 차이를 명확하게 이해해야 한다.
- 여기선 Value를 '값'으로 사용하지 않을것.

![image-20211223180521665](D:\0 Google Drive\03 스터디 모임\DDD\1주차 발표.assets\image-20211223180521665.png)

### 엔티티

- 식별자를 갖는다.

  - e.g. 주문번호 (orderNumber)
  - 배송지가 바껴도 주문번호가 바뀌지 않으므로, 식별자는 변경 x.
  - 삭제될때 까지 유지

- equals와 hashCode를 구현하면 다음과 같다

- ```java
  public class Order {
      private String orderNumber;
      @Override
      public boolean equals(Object obj) {
          if (this == obj) return true;
          if (obj== null) return false;
          if (obj.getClass() != Order.class) return false;
          Order other = (Order)obj;
          if (this.orderNumber == null) return false;
          return this.orderNumber.equals(other.orderNumber);
      }
      @Override
      public int hashCode() {
          final int prime = 31;
          int result = 1;
          result = prime * result + ((orderunber = null) ? @ : orderNurber.hashCode());
          return result;
      }
  }
  ```

### 엔티티의 식별자 생성

1. 특정 규칙에 따라 생성
2. UUID 
3. 값 직접 입력
4. 일련번호 사용 

- 특정 규칙에 따라 생성

  - 사례: 아마존/알라딘 온라인서점 
    - 주문번호, 운송장번호, 카드번호는 특정 규칙에 따라 생성
  - 흔히 사용 방법
    - 시간과 다른 값을 함께 조합
    - 2015년 05월 29일 09시 46분 44초
      - 20150529094644
    - 같은 시간에 생성시, 같은 식별자 만들어질 수 있으므로, 주의해야 한다.

- UUID

  - e.g. java.util.UUID

  - ```java
    UUID uuid  = UUID.randoUUID();
    String strUuid = uuid.toString();
    ```

- 값 직접 입력

  - e.g. 사용자 아이디나 이메일

- 일련번호

  - e.g.  시퀀스나 DB의 자동 증가 컬럼

    - ```java
      String orderNumber = orderRepository.generate();
      Order order = new Order(orderNumber, ...);
      orderRepository.save(order);
      ```

  - 자동 증가 컬럼의 경우, 데이터를 삽입해야 값을 알수 있기에, 객체 생성시 식별자를 전달할 수 없다. 

    - ```java
      Article Article = new Article(author, title, ...);
      articleRepository.save(article);
      Lond savedArticleId = article.getId(); // 저장 후 식별자 참조 가능
      ```

  - 4장에서 자세히

    

### 밸류 타입

- 밸류 타입 = 개념적으로 완전한 하나를 표현
- 사람과 주소에 대한 데이터

```java
public class ShippingInfo {
    // 아래 2개 - 받는 사람이라는 하나의 개념
    private String receiverName;
    private String receiverPhoneNumber;
    
    // 아래 3개 - 주소라는 하나의 개념
    private String shippingAddressi;
    private String shippingAddress2;
    private String shippingZipcode;

    //... 
}
```

- 밸류 타입에 따라, 쪼갤 경우 

```java
public class Receiver {
    private String name;
    private String phoneNumber;
    public Receiver(String name, String phoneNumber) {
        this.name = name;
        this.phoneNumber = phoneNumber;
    }
    public String getName() {
        return name;
    }
    public String getPhoneNumber() {
        return phoneNumber;
    }
}
```

```java
public class Address{
    private String address1;
    private String address1;
    private String zipcode;
    //... 
}
```

결과적으로 ShippingInfo는 이렇게 바뀐다.

```java
public class ShippingInfo{
    private Receiver receiver;
    private Address address;
}
```

또 다른 사례로 OrderLine에 밸류타입을 활용 해보자. 

```java
// before
public class OrderLine {
    private Product product;
    private int price; // 개당 가격
    private int quantity; // 상품 개수
    private int amounts; // 총금액
    //
}

// after
public class OrderLine {
    private Product product;
    private Money price; // 개당 가격
    private int quantity; // 상품 개수
    private Money amounts; // 총금액
    //..
}

public class Money {
    private int value;
    public Money(int value) {
        this.value = value;
    }
    private int getValue() { 
        return this.value;
    }
}
```

Money타입을 사용했기에 price나 amount가 금액을 의미함을 명확히 알 수 있다. 

밸류 타입의 추가적 장점 - 밸류 타입을 위한 **기능 추가** 가능.

```java
// 사례 - 돈 계산 기능
public class Money {
    private int value;
	// ...
    public Money add(Money money) {
        return new Money(this.value + money.value); // -> 특징: 불변
    }
    public Money multiply(int multiplier) {
        return new Money(value * multiplier);
    }
}
```

요약, 밸류 타입 = 코드의 의미 명확화
특징 - 기존 데이터를 변경하긴 보단, 새로운 객체 생성 선호하는 편임 
불변 = 안전한 코드 작성 가능  

![image-20211223185556800](D:\0 Google Drive\03 스터디 모임\DDD\1주차 발표.assets\image-20211223185556800.png)

line과 price의 값이 다르다. 

![image-20211223185550393](D:\0 Google Drive\03 스터디 모임\DDD\1주차 발표.assets\image-20211223185550393.png)

발생 방지를 위한 추가 조치로

```java
public class OrderLine {
    private Money price;
    public OrderLine(Product product, Money price, int quantity) {
        this.product = product;
        this.price = new Money(price.getValue());
        this.quantity = quantity;
        this.amounts = calculateAmounts();
    }
}
```

다만, Money가 불변이었다면, 이런 코드를 작성할 필요가 없었다. 

엔티티타입 객체 비교는 식별자를 사용했다면, 두 밸류 객체는 모든 속성값들을 비교한다.

```java
public class Receiver { 
    private String name;
    private String phoneNumber;
    public boolean equals(Object other) {
        if (other == null) return false;
        if (this == other) return true; // 메모리 주소값 비교
        if (! (other instanceof Receiver) ) return false;
        Receiver that = (Receiver) other;
        return this.name.equals(that.name) &&
            this.phoneNumber.equals(that.phoneNumber)
    }
    // ...
}
```





### 엔티티 식별자와 밸류 타입

- 식별자는 단순한 문자열이 아니라 도메인에서 특별한 의미를 가지는 경우가 많다. 
  (e.g. 주문 객체의 주문번호) 

```java
// before
private int orderNo;
// after
private OrderNo id; // -> 의미적으로 더 잘표현된다.
```



### 도메인 모델에 set 메서드 넣지 않기

- 고쳐야할것: 습관적 추가 = set 메서드 
- 의미적 차이
  - changeShippingInfo(ShippingInfo shippingInfo): 배송지 정보 새로 변경
  - setShippingInfo(ShippingInfo shippingInfo): 배송지 값을 설정 
- 의미적으로 올바른 메서드명으로 써야한다. 

문제코드

```java
// 생성시점에 필요한 것을 전달해주지 않고, set을 이용하여 처리하려다. orderer를 놓쳤다.
Order order = new Order();
order.setOrderLine(lines);
order.setShippingInfo(shippingInfo);

//orderer를 설정하지 않은 주문 완료 처리
order.setState(OrderState.PREPARING) ;
```

더 나은 코드

- 생성 시점 전달
- 생성자 호출 시점 데이터 유효 검사 가능

```
Order order = new Order(orderer, lines, shippingInfo,OrderState.PREPARING);
```

완성 코드

- 여기서도 set 사용하잖아요!?
  - 접근 범위를 보자: private = 불변 밸류 타입

```java
public class Order {
    public Order(Orderer orderer, List<OrderLine> orderLines,
                 ShippingInfo shippingInfo, OrderState state) {
        setOrderer(orderer);
        setOrderLines(orderLines);
        // ...
    }
    private void setOrderer(Orderer orderer) { 
        if (orderer == null) throw new IllegalArgumentException("no orderer");
        this.orderer = orderer;
    }
    private void setOrderLines(List<OrderLine> orderLines) { 
        verifyAtLeastOneOrMoreOrderLines(orderLines);
        this.orderLines = orderLines;
        calculateTotalAmounts();
    }
    private void verifyAtLeastOneOrMoreOrdert ines(List<Orderiine> orderiines) {
        if (orderLines == null || orderLines.isEmpty()) {
            ‘throw new IllegalArgumentException("no OrderLine");
        }
    }
    private void calculateTotalAmounts() {
        this.totalAmunts = ordertines.stream() .mepToInt(x -> X.getAmounts()).sum();
    }
}
```







## 도메인 용어

- 도메인 용어는 중요하기에 코드를 작성하는데 이를 이용해야 한다.
- 결제대기중, 상품준비중, 출고완료, 배송중, 배송완료, 주문취소
  - 를 아래와 같이 표현하면?

```
public enum OrderState {
	STEP1, STEP2, STEP3, STEP4, STEP5, STEP6
}
```

- 도미노 처럼 
  - 다른 코드도 이상해 진다

```java
// 규칙이 들어나지 X
public class Order {
    public void changeShippingInfo(ShippingInfo newShippingInfo) {
        verifyStep1OrStep2(); 
        setShippingInfo(newShippingInfo);
    }
    private void verifyStep1OrStep2() {
        // 결제대기중, 상품준비중 의미 안드러남
        if (state != OrderState.STEP1 && state != OrderState.STEP2)
            throw new IllegalStateException("aleady shipped");
    }
}
```

- 올바른 단어 선택: state vs status, kind vs type 
- 어렵지만, 시간 들여 찾아 적절한 단어를 고르자.



















































































