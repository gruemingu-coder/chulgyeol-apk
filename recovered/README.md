# 복구된 출결 코드

이 폴더는 원본 프로젝트가 사라진 뒤, 아직 살아 있는 배포물에서 다시 꺼낸 코드입니다.

복구 시각: 2026-12-20 (한국 시간)

## 살린 것

- `worker-web/`: Cloudflare Worker가 지금 내려주는 웹 화면 원문
  - `/` 안내 페이지
  - `/download` 앱 다운로드
  - `/app` 관리자·교사 대시보드 (HTML, CSS, 브라우저 JavaScript 포함)
  - `/ops` 휴대폰 서버 관리 화면
  - `/legal/privacy`, `/legal/terms`
  - `/ops/manifest.webmanifest`
- `apps/*.app.config.json`: v1.0.29 APK 안의 Expo 설정
  - allamp (`com.chulgyeol.admin`, 역할 `admin`)
  - Amp student (`com.chulgyeol.student`, 역할 `student`)
  - amp check (`com.chulgyeol.kiosk`, 역할 `kiosk`)
- `api-routes.md`: 웹 화면과 앱 번들에서 확인한 API 경로

`parent.apk`와 `admin.apk`는 v1.0.29에서 같은 파일입니다. 관리자·교사·학부모는 allamp 하나를 씁니다.

## 아직 원본이 아닌 것

- Worker 서버 로직(로그인, 출결, 결제, DB 처리)은 Cloudflare 계정 안에서만 받을 수 있습니다. 공개 주소로는 화면과 API 응답만 보입니다.
- Android 앱의 원래 Expo/React Native 소스(`App.tsx` 등)는 APK에 들어 있지 않습니다. APK 안에는 Hermes 바이트코드만 있습니다.
- 시크릿 값(JWT, 토스, 카카오, 솔라피 키)은 배포물에서 다시 읽을 수 없습니다.

서버 코드를 완전히 살리려면 Cloudflare 대시보드에서 Worker `chulgyeol`의 코드를 받아 이 저장소에 넣으면 됩니다. 운영 데이터는 `/ops`의 JSON 백업으로 따로 보관하세요.

이 폴더의 웹 파일은 기록용 사본입니다. 지금 서비스는 `https://chulgyeol.gruemingu.workers.dev`에서 계속 동작합니다.
