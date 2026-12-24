## 한눈·해요 공통 개발 기준 (작업 전 필수 참조)

- 모든 신규 개발·수정·검토 작업을 시작하기 전에 [중앙 AGENTS.md](https://github.com/softm/hannun-development-standards/blob/main/AGENTS.md), [COMMON-LIBRARIES.md](https://github.com/softm/hannun-development-standards/blob/main/COMMON-LIBRARIES.md), [library-inventory.json](https://github.com/softm/hannun-development-standards/blob/main/library-inventory.json), [WEB-MAP.md](https://github.com/softm/hannun-development-standards/blob/main/WEB-MAP.md) 및 해당 분야의 세부 지침을 우선 확인한다.
- 대상 서비스 최신 main과 현재 적용된 공통 라이브러리의 실제 버전/commit, 공개 API, 호환성 및 중복 구현을 먼저 확인한다. 재사용 기능은 독립 공통 모듈을 우선 사용하며 전체 앱 템플릿이나 공통 소스를 복제하지 않는다.
- 중앙 기준을 접근할 수 없으면 해당 사실을 기록하고 기존 pin과 서비스 동작을 유지한다. 사용자 최신 지시 및 서비스별 승인된 예외를 우선하며 고유 기능·데이터·테마·운영 설정은 보존한다.
- 공통 라이브러리 변경은 호환성, 고정 버전, 검증 및 롤백을 기록한다. main 병합·운영 배포·릴리스·앱 게시·광고/인증 변경은 별도 요청 범위에서만 수행한다.

# 치매안심 작업 기준

- 설명은 한국어로 한다. 서비스 이름은 치매안심, 대표 주소는 `https://dementia.designboard.net/`이다.
- 돌봄한눈과 저장소·프론트엔드를 분리한다. 별도 백엔드와 DB를 도입하지 않는다.
- 공개 JSON의 유일한 MASTER는 `../homecare-nationwide-care-services-map`이다. 치매 원본·수집·정규화도 MASTER에서 관리한다.
- 이 저장소의 `data/`와 `dist/`는 동기화·빌드 결과다. 직접 편집하거나 Git에 추가하지 않는다.
- 초기 페이지는 치매 인덱스만 로드하고 상세는 센터 선택 후 로드한다. 전체 돌봄 데이터는 배포에 포함하되 미리 요청하지 않는다.
- MASTER 수정은 데이터 파이프라인과 서비스 연결에 필요한 최소 범위로 제한한다. 기존 돌봄 기능을 재구성하지 않는다.
- 완료 전 `npm run check`, `npm run build`, 실제 브라우저 검색·지도·모바일 검증을 수행한다.
- 센터명·통계·프로그램·좌표를 예제로 지어내지 않는다. 정보가 없으면 미확인으로 표시한다.
- 사용자의 기본 선호(2026-10-01): 작업을 완료하고 검증을 통과하면 별도 요청 없이 관련 변경을 커밋하고 원격 저장소에 푸시한다. 사용자가 현재 작업에서 커밋·푸시를 하지 말라고 하면 그 지시를 우선한다.
- 커밋은 실행일의 `yyyymmdd_` 접두어로 실제 부모 디렉터리별 관련 변경만 나눈다. 무관한 작업 중 변경은 포함하지 않는다. `.DS_Store`와 30 MiB 이상 파일은 제외한다.

- 개인정보처리방침은 public/의 `privacy.html`·`privacy.css`에서 관리한다. 웹과 `net.softm.care.dementia` Android WebView 앱에 공통 적용하며 지도·광고·저장소·문의 처리 변경 때 방침도 갱신한다. 개인정보 안내 페이지에는 광고·분석 스크립트를 넣지 않는다. <!-- SOFTM-PRIVACY 날짜:20261001 : 실제 데이터 처리와 Play 선언의 불일치 방지 -->
