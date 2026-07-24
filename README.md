# ACM — All Communication Max

![version](https://img.shields.io/badge/version-0.1.0-1949a3)
![license](https://img.shields.io/badge/license-MIT-d5251f)
![claude code](https://img.shields.io/badge/Claude%20Code-plugin-f4c400)

광고 운영 클라이언트 커뮤니케이션 초안을 상황별 톤으로 잡아주는 Claude Code 플러그인.
성과 데이터·상황만 주면 바로 검토 가능한 메일 초안이 나온다. **발송은 안 함 — 초안만.**

## 구성

| 요소 | 이름 | 역할 |
|---|---|---|
| 에이전트 | `acm` | "우리 톤"을 일관되게 유지하는 AE 페르소나. 초안 작성 전담 |
| 슬래시 명령 | `/report` | 정기 성과 보고 (핵심요약→잘된점→아쉬운점→다음액션) |
| 슬래시 명령 | `/budget` | 예산 조정 제안 (근거→제안→기대효과) |
| 슬래시 명령 | `/issue` | 이슈·리스크 공유 (사실→원인→조치→계획) |

## 사용 예

```
/report ./data/client-a-june.csv 6월
/budget A캠페인 ROAS 좋아서 20% 증액 제안
/issue 메타 계정 심사로 3일간 광고 중단
```

각 명령이 `acm` 에이전트를 불러 초안을 만든다. 초안은 터미널에 출력되고,
끝에 `.md`로 저장할지 물어본다.

## 설치

이 레포는 마켓플레이스로 등록해 설치한다. Claude Code에서:

```
/plugin marketplace add oochii-c/acm-plugin
/plugin install acm@acm-marketplace
```

설치되면 `/report` `/budget` `/issue` 명령과 `acm` 에이전트가 로드된다.

로컬 개발 시엔 경로로도 추가할 수 있다:

```
/plugin marketplace add ./acm-plugin
```

## 원칙 / 제약

- **자동 발송 금지.** 초안 생성까지만. 사람이 검토·발송.
- **수치 지어내기 금지.** 데이터에 없으면 `[확인 필요]`로 표시.
- 클라이언트 실명·계약 정보는 저장소·예시에 넣지 않는다.
- 톤 샘플(기존 잘 나간 메일)을 `agents/acm.md`에 추가하면 초안 품질이 올라간다.

## 다음 단계 (2차 여지)

- `/followup` — 회의 후속 정리
- 톤 가이드가 길어지면 `client-tone` 스킬로 분리
- 리포트 생성 시 자동 로그 훅
- 광고 플랫폼 API 연동 (범위 밖)
