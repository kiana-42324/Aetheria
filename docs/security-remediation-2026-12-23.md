# 2026-12-23 개발 의존성 보안 조치

## 변경 내용

- Vite 개발/빌드 의존성을 6.4.6으로 갱신.
- 간접 개발 의존성 semver를 6.3.2로 갱신.
- 기존 버전 범위 및 애플리케이션 코드, 게임 데이터, 저장 형식은 유지했다. 변경은 `package-lock.json`의 두 항목에 한정된다.
- 검증 기준: `7045d132b87e25da54b32fe978105c2a25c330d7`.
- 적용 커밋: [08bdb9c](https://github.com/kiana-42324/Aetheria/commit/08bdb9c0e93164cbff8c73d2d7e277245247b922).

## 검증 결과

2026-12-23, 원본 기준 커밋의 새 체크아웃에 SecureFlow에서 검증한 패치를 적용한 뒤 동일 소스 트리를 재검사했다.

| 검사 | 결과 |
|---|---|
| OSV-Scanner 2.8.1 (npm lockfile) | 기준 3건 → 수정 후 0건 |
| Semgrep CE 1.190.0 (3개 제한 규칙) | 기준 0건 → 수정 후 0건 |
| SecureFlow 신규 위험 정책 검사 (SAST/SCA) | 둘 다 PASS |
| `npm ci` | PASS |
| `npm test` (엔진, 144개 생애) 및 나머지 10개 테스트 파일 | 11/11 PASS |
| `npm run build` | TypeScript 검사 및 Vite 6.4.6 빌드 PASS |
| 로컬 정적 산출물 HTTP 확인 | index, JS, CSS 모두 200 |

재현: `npm ci`, `npm test`, 각 `src/*.test.ts` 파일을 `node --import tsx <파일>`로 실행, `npm run build`.

스캔 결과는 검사 시점·DB·규칙 범위에 한정되며 모든 취약점의 부재를 증명하지 않는다. 개발/빌드 의존성에 대한 조치이며, 운영 서비스가 실제 취약한 상태였다는 판단은 하지 않았다. 이 변경으로 운영 서버에 대한 공격 검증이나 별도 운영 배포는 수행하지 않았다.
