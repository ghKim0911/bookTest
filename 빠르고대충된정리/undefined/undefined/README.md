# 메세지 정의

메세지를 정의해야 함

왜? 무슨일이 생겼을 때 미리 정의 된 메세지들을 뿌려줘야 하니까!



예시 - validation 오류, system 오류, business 오류

`validation_ko.properties`

```properties
# 공통 제약 메시지
javax.validation.constraints.NotNull.message={0} 필수 값이 누락되었습니다.
javax.validation.constraints.Size.message={0}의 길이는 {min}자 이상 {max}자 이하여야 합니다.
javax.validation.constraints.Min.message={0}의 최소값은 {value}입니다.
javax.validation.constraints.Max.message={0}의 최대값은 {value}입니다.
javax.validation.constraints.Pattern.message={0} 형식이 올바르지 않습니다.
javax.validation.constraints.Email.message={0} 형식이 유효한 이메일이 아닙니다.
javax.validation.constraints.Positive.message={0}는 0보다 커야 합니다.
javax.validation.constraints.Negative.message={0}는 0보다 작아야 합니다.

# 필드 별 커스텀 메시지
user.name.notnull=이름은 필수 항목입니다.
user.nickname.size=닉네임은 {min}자 이상 {max}자 이하여야 합니다.
user.email.email=올바른 이메일 주소를 입력해주세요.
user.age.min=나이는 {value}세 이상이어야 합니다.
user.password.pattern=비밀번호는 영문, 숫자, 특수문자를 포함해야 합니다.
```

### `errors_ko.properties`

```properties
# 시스템 공통 에러
error.system=시스템 오류가 발생했습니다. 관리자에게 문의해주세요.
error.unknown=알 수 없는 오류가 발생했습니다.
error.database=데이터베이스 처리 중 오류가 발생했습니다.
error.network=네트워크 통신 중 문제가 발생했습니다.

# 인증/인가 관련
error.auth.unauthorized=인증되지 않은 사용자입니다.
error.auth.forbidden=접근 권한이 없습니다.
error.auth.token.invalid=유효하지 않은 토큰입니다.
error.auth.token.expired=토큰이 만료되었습니다. 다시 로그인해주세요.

# 요청/리소스 관련
error.request.invalid=요청 형식이 잘못되었습니다.
error.resource.notfound=요청한 리소스를 찾을 수 없습니다.
error.file.upload=파일 업로드 중 오류가 발생했습니다.
error.file.size=파일 크기가 제한을 초과했습니다.

# 사용자 정의 비즈니스 예외
error.user.duplicate=이미 등록된 사용자입니다.
error.user.notfound=사용자를 찾을 수 없습니다.
error.user.password.mismatch=비밀번호가 일치하지 않습니다.
```

### `errors_ko.properties`

```properties
# 사용자 관련
error.business.user.duplicate=이미 존재하는 사용자입니다.
error.business.user.inactive=비활성화된 사용자입니다.
error.business.user.notfound=사용자 정보를 찾을 수 없습니다.
error.business.user.password.invalid=비밀번호가 일치하지 않습니다.

# 주문 관련
error.business.order.notfound=해당 주문을 찾을 수 없습니다.
error.business.order.already.completed=이미 완료된 주문입니다.
error.business.order.stock.insufficient=재고가 부족합니다.

# 결제 관련
error.business.payment.failed=결제에 실패했습니다.
error.business.payment.timeout=결제 응답 시간이 초과되었습니다.
error.business.payment.invalid.method=지원하지 않는 결제 수단입니다.

# 쿠폰/이벤트
error.business.coupon.expired=쿠폰이 만료되었습니다.
error.business.coupon.invalid=유효하지 않은 쿠폰입니다.
error.business.event.duplicate=이미 참여한 이벤트입니다.

# 기타
error.business.access.denied=해당 작업에 대한 접근 권한이 없습니다.
error.business.invalid.request=비즈니스 규칙에 맞지 않는 요청입니다.
```
