

8 애그리거트 트랜잭션 관리



# 이 장에서 다룰 내용 

- 애그리거트의 트랜잭션 
- 애그리거트 잠금 기법

# 애그리거트와 트랜잭션

한 애그리거트(주문)를 두 사용자가 거의 동시에 변경할 때 트랜잭션이 필요하다.

문제점: 메모리 캐시 사용 안 하면, 다른 객체를 구해온다.

운영자는 배송중 상태로 변경했는데 그 사이 고객은 배송지 정보를 변경할 수도 있게 된다. (일관성 x)

![image](https://user-images.githubusercontent.com/49010295/154797356-eb8a399d-6f89-4206-89d1-f39f9d19ff95.png)

트랜잭션을 이용한 해결 방법 

- 운영자가 변경하는 동안 고객이 애그리거트를 수정 못하게 하던가,
- 운영자가 조회한 이후 고객이 정보를 변경하면 운영자가 (애그리거트를) 다시 조회한 뒤 수정하도록 한다.

가능하게 하는 트랜잭션 종류

- 선점 (Pessimistic) 
- 비선점 (Optimistic) 

# 선점 잠금

- 사용이 끝날 때까지 다른 스레드가 해당 애그리거트를 수정하는 것을 막는 방식
- 보통 DBMS가 제공하는 행 (row) 단위 잠금을 사용한다

스레드 2가 블로킹 되었다

![image](https://user-images.githubusercontent.com/49010295/154797384-671a53a3-ff76-42f4-8708-156656e8040a.png)

앞에 예제에 적용시

- 고객은 "이미 배송이 시작되어 배송지 를 변경할 수 없습니다" 안내 문구 확인

![image](https://user-images.githubusercontent.com/49010295/154797380-87344102-1583-4e08-a3d7-8fc2cec35a94.png)

JPA 에서 Pessimistic Lock 사용시 `PESSIMISTIC_WRITE`

```java
Order order = entityManager.find(Order.class, orderNo, LockModeType.PESSIMISTIC_WRITE);
```

## 선점 잠금과 교착 상태 (Deadlock)

선점 잠근을 사용하면 데드락 발생가능성이 있다 (특히 사용자 많을때).

데드락 발생 시나리오

- 스레드1: A 애그리거트에 대한 선점 잠금 구함  
- 스레드2: B 애그리거트에 대한 선점 잠금 구함  
- 스레드1: B 애그리거트에 대한 선점 잠금 시도 
- 스레드2: A 애그리거트에 대한 선점 잠금 시도

서로 잠그고 있는 자원을 기다리고 있다. 

```java
// 해결방법: Time Out 설정
Map<String, Object> hints = new HashMap<>();
hints.put("javax.persistence.lock.timeout", 2000); // 2초
Order order = entityManager.find( Order.class, orderNo, LockModeType.PESSIMISTIC_WRITE, hints);
```

> 주의
>
> DBMS에 따라 힌트가 적용되지 않을 수 있다. 벤더에 따라, 대기 시간을 처리하는 방법 확인 후 사용하기. 

# 비선점 잠금

- 잠금을 해서 동시에 접근하는 것을 막는 대신 변경한 데이터를 실제 DBMS에 반영하는 시점에 변경 가능 여부를 확인하는 방식이다.

선점 방식으로 해결할 수 없는 시나리오

![image](https://user-images.githubusercontent.com/49010295/154800025-3f524dda-0e2e-406f-b816-cf205546c902.png)

문제점: 운영자는 다른 배송지로 물건을 발송하게 되고, 배송은 엉뚱한 곳으로~

구현 방법 

```java
// 버전 사용: 1씩 증가
UPDATE aggtable SET version = version + 1, colx = ?, coly = ?
WHERE aggid = ? and version = 현재 버전
```

서로 같은 애그리거트 수정시 

![image](https://user-images.githubusercontent.com/49010295/154797390-2fc8a2dd-2c64-4b9c-b273-2abfe381e319.png)

JPA의 `@Version` 사용시 

```java
@Entity
@Table(name = "purchase_order")
@Access(AccessType.FIELD)
public class Order {
    @EmbeddedId
    private OrderNo number;
    @Version // UPDATE 쿼리 실행 버전 UP
    private long version;
    //...
}
```

쿼리

```sql
UPDATE purchase_order SET ...생략, version = version + 1
WHERE number = ? and version = 10
```

컨트롤러와 응용 서비스 코드 

```java
@Controller
public class OrderController {
    private ChangeShippingService changeShippingService;
    @RequestMapping(value = "/changeshipping", method = RequestMethod.POST)
    public String changeShipping(ChangeShippingRequest changeReq) {
        try {
            ChangeShippingService.changeShipping(changeReq);
            return "changeShippingSuccess";
        } catch(OptimisticLockingFailureException ex) {
            // 트랜잭션 충돌 메시지
            return "changeShippingTxConflict";
        }
        //...
    }
}

public class ChangeShippingService {
    @Transactional
    public void changeShipping(ChangeShippingRequest changeReq) {
        Order order = orderRepository.findById(new OrderNo(changeReq. getNumber()));
        checkNoOrder(order);
        order.changeShippingInfo(changeReq.getShippingInfo()); // 트랜잭션이 충돌시 여기서 OptimisticLockingFailureException 예외 발생 (아래코드확인)
    }
    //...
}
```

이전 사례에 적용시 시퀀스 다이어그램

![image](https://user-images.githubusercontent.com/49010295/154797481-dcf60b55-ca4f-4fee-b234-5f04cf5f828c.png)

비선점 잠금 방식을 여러 트랜잭션으로 확장하려면 버전 정보도 화면 뷰에 전달한다. 

```java
<!-- 애그리거트 정보를 보여줄 때 뷰 코드는 버전 값을 함께 전송한다. ->
<form action="startShipping" method="post">
    < input type="hidden" name="version" value="${orderDto.version}" > // 버전 
    <input type="text" name="orderNumber" value="${orderDto.orderNumber}"
    readonly>
    //....
    <input type="submit" value="배송 상태로 변경하기">
</form>
```

사용자 요청 처리 데이터 받을때

```java
public class StartShippingRequest {
    private String orderNumber;
    private long version;
    //...생성자, getter
}
```

운영자가 배송 상태 변경 컨트롤러와 서비스 

- 2 종류 예외: 개발자에게 트랜잭션 충돌이 발생한 시점이 다른 것을 명확히 알 수 있게 한다. 
  - VersionConflictExcepton = 이미 누군가가 애그리거트를 수정했다는 것을 의미
  - OptimisticLockingFailureException = 누군가가 거의 동시에 애그리거트를 수정했다는 것

```java
@Controller
public class OrderAdminController {
    private StartShippingService startShippingService;
    @RequestMapping(value = "/startShipping", method = RequestMethod.POST)
    public String startshipping(StartShippingRequest startReq) {
        try {
            startShippingService.startShipping(startReq);
            return "shippingstarted";
        } catch(OptimisticLockingFailureException | VersionConflictException ex) {
            return "startShippingTxConflict";
        }
    }
    //...
}

public class StartShippingService {
    @PreAuthorize("hasRole('ADMIN')")
    @Transactional
    public void startShipping(StartShippingRequest req) {
        Order order = orderRepository.findById(new OrderNo(req.getOrderNumber()));
        checkOrder(order);
        // 애그리거트의 버전과 일치하는 경우만 배송 상태 (출발로) 변경
        if (!order.matchversion(req.getVersion())){
            throw new VersionConflictException(); // 표현 계층으로 넘긴다 
        }
        order.startShipping();
    }
    //..
}

```

버전 충돌 상황에 대한 확인이 명시적으로 필요 없다면 응용 서비스에서 프레임워크용 익셉션만 발생시키도록 구현한다.

```java
public void startShipping(StartShippingRequest req) {
    Order order = oNerRepository.findById(new OrderNo(req.gettrOrderNumber()));
    checkOrder(order);
    if (!order.matchversion(req.getVersion())) {
        // 프레임워크가 제공하는 비선점 트랜잭션 충돌 관련 익셉션 사용
        throw new OptimisticLockingFailureException("version conflict");
    }
    order.startShipping();
}
```

## 강제 버전 증가

루트가 아닌 다른 엔티티의 값만 변경될 경우, (루트 엔티티 자체의 값이 바뀌는게 없기에) JPA는 루트 엔티티의 버전 값을 증가하지 않는다.

하지만, 애그리거트의 구성요소 중 일부 값이 바뀌면 논리적으로 바뀐것이다. 

```java
// PTIMISTIC_FORCE_INCREMENT 사용해 강제로 증가 처리
// 루트 엔티티가 아닌 다른 엔티티나 밸류가 변경되더라도 버전 값을 증가시킬 수 있다.
@Repository
public class JpaOrderRepository implements OrderRepository {
    @PersistenceContext
    private EntityManager entityManager;
    @Override
    public Order findByIdOptimisticLockMode(OrderNo id) {
        return entityManager.find(
            Order.class, id, LockModeType.OPTIMISTIC_FORCE_INCREMENT);
    }
    //...
}
```

# 오프라인 선점 잠금

더 엄격하게 데이터 충돌을 막고 싶다면, 누군가 수정 화면을 보고 있을 때 수정 화면 자체를 실행하지 못하도록 해야 한다. **한 트랜잭션 범위에서만 적용되는 선점 잠금 방식이나, 나중에 버전 충돌을 확인하는 비선점 잠금 방식으로는 이를 구현할 수 없다.** 이때 필요한 것이 오프라인 선점 잠금 방식이다. 

:question: 궁금- 선점하고 비슷한거 아닌가 :question:

단일 트랜잭션에서 동시 변경을 막는 선점 잠금 방식과 달리 오프라인 선점 잠금은 여러 트랜잭션에 걸쳐 동시 변경을 막는다. 

시퀀스 다이어그램

- 사용자 A가 수정하지 않을 경우 대비해, TimeOut을 설정해야 한다. 

![image](https://user-images.githubusercontent.com/49010295/154797511-09b2e399-b7bb-47c3-86f8-f13dcadebd4a.png)



## 오프라인 선점 잠금을 위한 LockManager 인터페이스와 관련 클래스

오프라인 선점 잠금 4가지 기능 

- 선점 시도
- 잠금 확인
- 잠금 해제
- 락 유효 시간 연장

```java
public interface LockManager {
    LockId tryLock(String type, String id) throws LockException;
    void checkLock(LockId lockId) throws LockException;
    void releaseLock(LockId lockId) throws LockException;
    void extendLockExpiration(LockId lockId, long inc) throws LockException;
}

public class LockId {
    private String value;
    // 생성자, getter
}
```

지라의 컨퍼런스 사례

- 페이지를 수정하는 동안 다른 사람도 수정이 가능하다. 다만, Merge 과정을 거쳐줘야 한다. 

![image](https://user-images.githubusercontent.com/49010295/154797908-ea1f9868-f5e0-48a1-b27b-a867496f887e.png)

HTML 뷰와 컨트롤러

```java
// 데이터 수정 폼에 동시에 접근하는 것을 제어하는 코드의 예 
@RequestMapping("/some/edit/{id}")
public String editForm(@PathVariable("id") Long id, ModelMap model) {
    // 1. 오프라인 선점 잠금 시도
    LockId lockId = lockManager.tryLock("data", id);
    // 2. 기능 실행
    Data data = someDao.select(id);
    model.addAttribute("data", data);
    // 3. 잠금 해제에 사용할 LockId를 모델에 추가
    model.addAttribute("lockId", lockId);
    return "editForm"
}
```

잠금을 해제하는 코드

```java
<form action="/some/edit/${data.id}" method="post">
    ...
	<input type="hidden" name="lid" value="${lockId.value}">
    ...
</form>
// ------------------------------------------------
@RequestMapping(value = "/some/edit/{id}", method = RequestMethod.POST)
public String edit(@PathVariable("id") Long id,
                   @ModelAttribute("editReq") EditRequest editReq,
                   @RequestParam("lid") String lockIdValue) {
    editReq.setId(id);
    // 1. 잠금 선점 확인
    LockId lockId = new LockId(lockIdValue);
    lockManager.checkLock(lockId);
    // 2. 기능 실행
    someEditService.edit(editReq);
    model.addAttribute("data", data);
    // 3. 잠금 해제
    lockManager.releaseLock(lockId);

    return "editSuccess";
}
```

각종 Lock 유효성 검사 RULE들 예시

- 잠금의 유효 시간이 지났으면 이미 다른 사용자가 잠금을 선점한다. 
- 잠금을 선점하지 않은 사용자가 기능을 실행했다면 기능 실행을 막아야 한다

## DB를 이용한 LockManager 구현

잠금에 대한 정보를 저장할 테이블과 인덱스 생성 

주요키 목적: 동시에 두사용자가 특정 타입의 데이터에 대한 잠금을 구하는 것을 방지

```sql
// MySQL 사용 예시
create table locks (
    'type' varchar(255), 
    id varchar(255),
    lockid varchar(255),
    expiration_time datetime, // 잠금의 유효 시간
    primary key ('type', id) 
) character set utf8;

create unique index locks_idx ON locks (lockid);
```

애그리거트에 대한 잠금을 요청시

```sql
insert into locks values （'Order','1', '생성한：lockid', '2016-03-28 09:10:00'）;
```

LockData 클래스

```java
public class LockData {
    private String type;
    private String id;
    private String lockid;
    private long expirationTime;
   
    public LockData(String type, String id, String lockId, long expirationTime) {
        this.type = type;
        this.id = id;
        this.lockId = lockId;
        this.expirationTime= expirationTime;
    }

    public String getType() {
        return type;
    }

    public String getId() {
        return id;
    }

    public String getLockId() {
        return lockId;
    }

    public long getExpirationTime() {
        return expirationTime;
    }

    // 유효 시간이 지났는지 확인
    public boolean isExpired() {
        return expirationTime < System.currentTimeMillis();
    }
}
```

스프링 JdbcTemplate을 이용한 SpringLockManager의 tryLock() 구현

```java
@Component
public class SpringLockManager implements LockManager {
    private int lockTimeout = 5 * 60 * 1000;
    private DdbcTemplate jdbcTemplate;
    private RowMapper<LockData> lockDataRowMapper = (rs3 rowNum) ->
        new LockData(rs.getString(1), rs.getString(2),
                     rs.getString(3), rs.getTimestamp(4).getTime());
    @Transactional
    @Override
    public LockId tryLock(String type, String id) throws LockException {
        checkAlreadyLocked(type, id);
        LockId lockId = new LockId(UUID.randomUUID().toString());
        locking(type, id, lockId);
        return lockId;
    }

    private void checkAlreadyLocked(String type, String id) {
        List<LockData> locks = jdbcTemplate.query(
            "select * from locks where type = ? and id = ?",
            lockDataRowMapper, type, id);
        Optional<LockData> lockData = handleExpiration(locks);
        if (lockData.isPresent()) throw new AlreadyLockedException();
    }

    private Optional<LockData> handleExpiration(List<LockData> locks) {
        if (locks.isEmptyO) return Optional.empty();
        LockData lockData = locks.get(0);
        if (lockData.isExpired()) {
            jdbcTemplate.update(
                "delete from locks where type = ? and id = ?",
                lockData.getType(), lockData.getId());
            return Optional.empty();
        } else {
            return Optional.of(lockData);
        }
    }

    private void locking(String type. String id, LockId lockId) {
        try {
            int updatedCount = jdbcTemplate.update(
                "insert into locks values (?,?,?,?)",
                type, id, lockId.getValue(), new Timestamp(getExpirationTime()));
            if (updatedCount == 0) throw new LockingFailException();
        } catch (DuplicateKeyException e) {
            throw new LockingFailException(e);
        }
    }

    private long getExpirationTime() {
        return System.currentTimeMillis() + lockTimeout;
    }

    @Override
    public void checkLock(Lockid lockid) throws LockException {
        Optional<LockData> lockData = getLockData(lockid);
        if (!lockData.isPresent()) throw new NoLockException();
    }

    private Optional<LockData> getLockData(Lockid lockid) {
        List<LockData> locks = jdbcTemplate.query(
            "select * from locks where lockid =
            lockDataRowMapper, lockid.getValue());
        return handleExpiration(locks);
    }

    @Transactional
    @Override
    public void extendLockExpiration(Lockid lockId, long inc) throws LockException {
        Optional<LockData> lockDataOpt = getLockData(lockid);
        LockData lockData =
            lockDataOpt.orElseThrow(() -> new NoLockException());
        jdbcTemplate.update(
            "update locks set expiration_time = ? where type = ? AND id = ?",
            new Timestamp(lockData.getTimestamp() + inc),
            lockData.getType(), lockData.getId());
    }

    @Transactional
    @Override
    public void releaseLock(LockId lockId) throws LockException {
        jdbcTemplate.update("delete from locks where lockid = ?", lockId.getValue());
    }

    @Autowired
    public void setJdbcTemplate(JdbcTemplate jdbcTemplate) {
        this.jdbcTemplate = jdbcTemplate;
    }
}
```

JdbcTemplate을 이용한 SpringLockManager의 나머지 구현 코드

```java

```

