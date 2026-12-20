# 확인된 API 경로

웹 대시보드, `/ops` 화면, v1.0.29 앱 번들에서 문자열로 확인한 경로입니다. 서버 구현 코드는 포함되어 있지 않습니다.

기준 서버: `https://chulgyeol.gruemingu.workers.dev`

## 웹 대시보드

- `POST /auth/admin/login`
- `POST /auth/admin/register`
- `POST /auth/teacher/login`
- `POST /auth/teacher/register`
- `GET /academies/search?client=dashboard`
- `GET /admin/me`
- `GET /teacher/me`
- `GET /admin/overview`
- `GET /admin/students`
- `POST /admin/students`
- `PATCH /admin/students/:id`
- `DELETE /admin/students/:id`
- `GET /admin/groups`
- `POST /admin/groups`
- `GET /admin/classes`
- `GET /admin/classes?from=`
- `POST /admin/classes`
- `DELETE /admin/classes/:id`
- `GET /admin/attendance?date=`
- `POST /admin/attendance/proxy`
- `POST /admin/attendance/checkout-all`
- `GET /admin/payments`
- `POST /admin/payments`
- `GET /admin/reports`
- `POST /admin/ai`

## 서버 관리 `/ops`

- `POST /ops/api/login`
- `GET /ops/api/overview`
- `GET /ops/api/accounts`
- `GET /ops/api/accounts?role=`
- `POST /ops/api/accounts`
- `GET /ops/api/academies`
- `POST /ops/api/academies/:id/toggle`
- `GET /ops/api/limits`
- `POST /ops/api/limits`
- `POST /ops/api/reset`
- `POST /ops/api/expire-sessions`
- `POST /ops/api/announce`
- `GET /ops/api/backup`
- `GET /ops/api/search?phone=`

## 앱 번들

앱 세 개의 번들에 아래 경로가 함께 들어 있습니다. 역할별 화면은 `extra.appRole`로 갈립니다.

### 인증

- `/auth/config`
- `/auth/business/lookup`
- `/auth/invite/verify`
- `/auth/verify/send`
- `/auth/verify/check`
- `/auth/password`
- `/auth/delete`

### 관리자

- `/admin/me`
- `/admin/overview`
- `/admin/students`
- `/admin/groups`
- `/admin/classes`
- `/admin/class/end`
- `/admin/attendance`
- `/admin/attendance/mark`
- `/admin/attendance/proxy`
- `/admin/attendance/checkout-all`
- `/admin/hours`
- `/admin/holidays`
- `/admin/makeups`
- `/admin/notices`
- `/admin/notifications`
- `/admin/invite`
- `/admin/settings`
- `/admin/nfc-register`
- `/admin/payments`
- `/admin/payments/nudge`
- `/admin/payments/orders/`
- `/admin/payments/terminal`
- `/admin/payment-items`
- `/admin/payment-schedules`
- `/admin/reports?month=`
- `/admin/kakao-settings`
- `/admin/terminal-settings`
- `/admin/ai`

### 학부모

- `/parent/me`
- `/parent/attendance`
- `/parent/classes`
- `/parent/makeups`
- `/parent/notices`
- `/parent/notifications`
- `/parent/notifications/read`
- `/parent/check-qr`
- `/parent/nfc-prompt`
- `/parent/nfc-register`
- `/parent/payment-items`
- `/parent/payments`
- `/parent/payments/prepare`

### 교사

- `/teacher/me`

### 키오스크

- `/kiosk/info?academyId=`
- `/kiosk/lookup?pin=`
- `/kiosk/check`
- `/kiosk/qr?academyId=`
- `/kiosk/nfc-check`
- `/kiosk/nfc-pending?academyId=`
- `/kiosk/payments/terminal`
- `/meta?academyId=`

### 기타

- `GET /health`
- `/legal/privacy`
- `/legal/terms`
