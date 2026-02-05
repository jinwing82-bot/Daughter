# 자녀 모바일 기기 관리 앱 기능 명세 (MVP)

## 1) 목표
부모가 자녀의 모바일 기기에서 **앱별 일일 사용 시간**을 확인하고,
특정 앱에 대해 **하루 사용 가능 시간(제한 시간)**을 설정하여 제한 시간 도달 시 실행을 차단하는 것을 목표로 한다.

---

## 2) 핵심 기능 요구사항

### A. 인증/보안
1. 앱 시작 시 비밀번호 입력 후 로그인.
2. 최초 접속 시 비밀번호 설정.
3. 비밀번호 재설정(현재 비밀번호 확인 후 변경).
4. 비밀번호는 평문 저장 금지(해시 + 솔트 저장).

### B. 메뉴 1: 사용량 리포트
1. 앱별 일일 사용 시간 실시간 표시.
2. 사용량 데이터는 최근 31일 보관.
3. 날짜 선택 시 선택일 기준 앱 사용량 조회.
4. 31일 범위를 벗어난 데이터는 자동 삭제(또는 집계 후 삭제).

### C. 메뉴 2: 앱별 사용 시간 제한
1. 특정 앱에 대해 일일 허용 시간 설정(예: YouTube 60분/일).
2. 사용 시간이 제한에 도달하면 앱 실행 차단.
3. 자정(로컬 타임존) 기준으로 사용량 및 제한 상태 리셋.
4. 제한 예외(임시 10분 추가 등) 기능은 확장 항목으로 분리.

---

## 3) 플랫폼 구현 고려사항

## Android (권장 우선 개발)
- 사용량 수집: `UsageStatsManager`
- 앱 실행 감지/차단: 접근성 서비스(`AccessibilityService`) + 오버레이/차단 화면
- 자동 시작/백그라운드 유지: 제조사별 배터리 최적화 예외 안내 필요
- 보안: 생체인증 추가 가능

## iOS (제한적 가능)
- 일반 앱 권한만으로는 타 앱 강제 차단이 매우 제한적.
- Screen Time / Family Controls 관련 프레임워크는 정책/권한 제약이 큼.
- 실서비스 목표라면 Android 먼저 출시 후 iOS는 조회 중심 또는 MDM/B2B 방식 검토.

---

## 4) 정보 구조(IA)

### 로그인 흐름
- 최초 실행: 비밀번호 설정 화면
- 이후 실행: 비밀번호 입력 화면
- 설정 > 비밀번호 변경

### 메인 탭
1. **사용량 리포트**
   - 상단: 날짜 선택기 (최근 31일)
   - 본문: 앱 리스트(아이콘, 앱명, 사용 시간, 제한 대비 진행률)
2. **사용 제한 설정**
   - 앱 검색/선택
   - 일일 제한 시간 입력(분 단위)
   - 저장/해제 토글

---

## 5) 데이터 모델 (예시)

## `user_auth`
- `id` (PK)
- `password_hash`
- `password_salt`
- `created_at`
- `updated_at`

## `app_usage_daily`
- `id` (PK)
- `date` (YYYY-MM-DD)
- `package_name`
- `app_name`
- `usage_seconds`
- `updated_at`
- 인덱스: (`date`, `package_name`)

## `app_limit`
- `id` (PK)
- `package_name` (UNIQUE)
- `daily_limit_seconds`
- `is_enabled`
- `updated_at`

## `block_event_log` (선택)
- `id` (PK)
- `package_name`
- `blocked_at`
- `reason` (LIMIT_REACHED 등)

### 데이터 보관 정책
- 앱 시작 또는 1일 1회 작업 시 `today - 31일` 이전 `app_usage_daily` 데이터 삭제.

---

## 6) 실시간 처리 로직 (Android 기준)

1. 백그라운드에서 현재 foreground 앱을 주기적으로 감지.
2. 감지된 앱의 누적 사용 시간을 `app_usage_daily`에 반영.
3. 해당 앱에 제한(`app_limit`)이 있는지 확인.
4. `usage_seconds >= daily_limit_seconds` 이면 차단 화면 Activity 실행.
5. 차단 화면에서 부모 비밀번호 입력 시 일시 해제(옵션).

---

## 7) API/모듈 경계 (로컬 우선)

MVP는 오프라인 동작을 위해 **로컬 DB(Room/SQLite)** 중심으로 구현 권장.

### AuthService
- `setupPassword(newPassword)`
- `verifyPassword(inputPassword)`
- `changePassword(currentPassword, newPassword)`

### UsageService
- `syncTodayUsage()`
- `getUsageByDate(date)`
- `pruneUsageOlderThan31Days()`

### LimitService
- `setAppLimit(packageName, seconds)`
- `disableAppLimit(packageName)`
- `getAllLimits()`
- `isBlocked(packageName, currentUsageSeconds)`

---

## 8) 화면별 수용 기준 (Acceptance Criteria)

### 로그인/비밀번호
- 최초 실행 시 비밀번호 미설정 상태에서는 리포트/제한 메뉴 진입 불가.
- 비밀번호 5회 실패 시 30초 대기(브루트포스 완화).

### 사용량 리포트
- 오늘 날짜 포함 최근 31일 내 임의 날짜 선택 가능.
- 선택 날짜 앱별 사용 시간 합계가 0 이상으로 표시됨.
- 데이터 없는 날짜는 “데이터 없음” 상태 표시.

### 앱 제한
- 제한 시간 저장 즉시 반영.
- 제한 시간 도달 후 해당 앱 재실행 시 차단.
- 자정 이후 앱 사용 가능 상태 자동 복구.

---

## 9) 권한 및 사용자 안내 문구 (Android)
- Usage Access 권한 필요
- Accessibility 권한 필요
- Overlay(다른 앱 위에 표시) 권한 필요
- 배터리 최적화 제외 권장

권한 거부 시 각 기능은 비활성화되며, 설정 이동 딥링크를 제공한다.

---

## 10) 단계별 개발 로드맵

### Phase 1 (MVP)
- 비밀번호 설정/로그인/변경
- 사용량 리포트(31일)
- 앱 제한 설정/차단
- 로컬 DB 저장

### Phase 2
- 부모 긴급 해제 시간(예: 10분)
- 주간/월간 통계 차트
- 차단 로그 리포트

### Phase 3
- 원격 보호자 앱 연동(클라우드)
- 다자녀/다기기 관리
- 푸시 알림(제한 도달, 권한 해제 감지)

---

## 11) 기술 스택 제안
- 앱: Kotlin + Jetpack Compose (Android 우선)
- DB: Room
- DI: Hilt
- 백그라운드: WorkManager + Foreground Service
- 보안: Android Keystore + PBKDF2/Argon2 기반 해시

---

## 12) 리스크 및 대응
1. 제조사별 백그라운드 정책으로 감지 누락 가능
   - 대응: 권한/설정 가이드 강화 + 상태 진단 화면 제공
2. iOS 정책 한계
   - 대응: Android 중심 기능 완성 후 iOS는 제한적 기능으로 분리 전략
3. 과도한 배터리 소모
   - 대응: 폴링 주기 최적화 및 이벤트 기반 수집 우선

