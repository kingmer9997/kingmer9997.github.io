---
title: "FastAPI·React 19 응급 문진 웹앱(PetTox)에서 Windows PowerShell 검증과 v3 확장을 통과시킨 과정"
date: 2026-12-09
tags: [fastapi, react, pytest, vitest, biome]
---

24시 동물병원 독성 응급 문진 웹앱(PetTox)을 Task 1부터 Task 5까지 구현하고 검증하는 과정에서 세 차례 막혔다.
Biome 접근성·CSS 규칙에 걸렸고, PowerShell에 `bash`가 없어 `init.sh check`가 멈췄으며, 품종·사진 인식 기능을 추가하다 컴포넌트가 640줄까지 불어났다.
검증 명령을 분리 실행하고 UI를 하위 컴포넌트로 쪼개 `pytest` 17건, `vitest` 5건, `biome lint` 32개 파일 0에러, `tsc && vite build` 통과를 확인했다.

## 배경

반려동물이 초콜릿이나 포도, 진통제를 먹었을 때 보호자가 밤중에 정확한 독성 용량을 계산하기는 어렵다. 야간 24시 동물병원에는 단순 문의 전화가 몰리고 내원 후 섭취량 전달도 빠지기 쉽다. 이를 풀려고 Python 결정론적 독성 엔진과 품종·골든타임 판정, 수의사 전달용 1장 문진표, 24시 병원 조회까지 묶은 웹앱을 구현했다. 이 글은 구현 뒤 전체 검증 루프에서 겪은 문제와 해결 과정을 정리한다.

![PetTox 최종 구조도](/assets/img/pettox-v3-verification-windows-powershell/architecture.png)
*그림 1. PetTox 프론트엔드·백엔드·외부 연동 구조도*

## 환경

- OS: Windows (PowerShell)
- Backend: Python 3.15, FastAPI, Uvicorn(`127.0.0.1:8003`), Pydantic v2, pytest 9.2
- Frontend: React 19, TypeScript 7, Vite 8(`127.0.0.1:3003`), Vitest 5, Testing Library, Biome
- 규모: 프론트엔드 32개 파일, 백엔드 테스트 17건, 프론트엔드 테스트 5건

## 문제 해결 과정

### 문제 1. 화면 기능 확장 뒤 Biome a11y 경고와 640줄 비대화

증상: 결과 카드·1장 문진표(F04)와 품종 선택·경과 시간 칩·병원 권역 필터(F08)를 추가한 뒤 `biome lint --error-on-warnings .`를 돌리자 `lint/a11y/useAriaPropsSupportedByRole` 3건과 `lint/complexity/useOptionalChain` 1건으로 멈췄다. `TriageForm.tsx`도 640줄까지 커져 파일 300줄 기준을 넘겼다.

시도: 기능 테스트(`vitest`)는 통과했지만 경고를 끄지 않고 원인 코드를 직접 확인했다.

원인: 버튼 묶음에 `<div aria-label="...">`을 써서 비시맨틱 요소 경고가 났고, 품종 선택·사진 리사이즈·프리셋 상수가 한 파일에 몰려 있었다.

해결: 버튼 그룹을 `<fieldset className="preset-row reset-fieldset" aria-label="...">`로 바꾸고, `BreedSelectorPanel.tsx`와 `triagePresets.ts`로 책임을 분리했다.

결과: `biome lint --error-on-warnings .`에서 32개 파일 에러 0건, 경고 0건을 확인했고 `tsc && vite build`도 879ms 만에 통과했다.

### 문제 2. PowerShell 환경에서 bash init.sh check 실행 불가

증상: 통합 검증에서 `bash init.sh check`를 실행하자 아래 에러가 뜨며 멈췄다.

```text
PS> bash init.sh check
bash : The term 'bash' is not recognized as the name of a cmdlet,
function, script file, or operable program. Check the spelling of
the name, or if a path was included, verify that the path is correct
and try again.
    + CategoryInfo          : ObjectNotFound: (bash:String) [], CommandNotFoundException
    + FullyQualifiedErrorId : CommandNotFoundException
```

시도: `init.sh`를 그대로 호출하려 했지만 기본 PowerShell PATH에 `bash`가 없었다.

원인: 템플릿의 `init.sh`가 Unix 셸 기준으로 작성돼 Windows PowerShell에서 단일 진입점으로 실행할 수 없었다.

해결: 검증 단계를 분리해 `npm run lint`, `npm run build`, `npm test`, `python -m pytest -v backend/tests`를 순서대로 직접 실행했다.

![검증 명령 실패 전후 비교](/assets/img/pettox-v3-verification-windows-powershell/compare-verify.png)
*그림 2. PowerShell에서 bash init.sh check 실패 화면과 개별 검증 명령 통과 비교*

결과: 백엔드 17건(2.82초), `biome lint` 32개 파일(13ms), `vite build`(879ms), `vitest` 5건(255ms)이 모두 통과했다.

## 결과

- `python -m pytest -v backend/tests`: 17 passed (2.82s), 독성 엔진(고위험 50% 마진·복합식품·MDR1·단두종·골든타임) + API(품종 인식·병원 좌표 정렬·폴백)
- `npm run lint`: 32 files checked, 0 errors, 0 warnings
- `npm run build`: `tsc` 타입 검사 + Vite 2221 modules 빌드 통과
- `npm test`: `vitest run` 5 passed

![PetTox 최종 전체 검증 출력](/assets/img/pettox-v3-verification-windows-powershell/verify-terminal.png)
*그림 3. 백엔드 pytest 17건 및 프론트엔드 lint·build·vitest 5건 통과 출력*

![PetTox 실행 화면](/assets/img/pettox-v3-verification-windows-powershell/app-screen.png)
*그림 4. 품종 선택·사진 인식 보조·B2B2C 채널 전환을 지원하는 PetTox 화면*

## 배운 점

1. `vite build`만으로는 TypeScript 오류가 가려지므로 `tsc && vite build`로 묶어 돌려야 안전하다.
2. 버튼 묶음에 `aria-label`을 붙일 때는 처음부터 `<fieldset>`을 쓰고, 기능이 늘면 300줄을 넘기 전에 하위 컴포넌트로 나누는 편이 검증 루프를 줄인다.
3. Unix 셸용 `init.sh`가 있어도 각 도구의 독립 명령을 유지해야 OS가 달라도 검증이 멈추지 않는다.

## 남은 것

- 미커밋 상태라 최종 확인 뒤 첫 커밋을 남길 예정이다.
- `.env`에 `KAKAO_REST_API_KEY`를 넣으면 카카오맵 실시간 24시 병원 조회가 활성화되며, 비워 두면 샘플 목록과 좌표 거리 정렬로 폴백한다.
