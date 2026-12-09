# PetTox: 24시 동물병원 독성 응급 문진 웹앱 (B2B2C · 파트너 펫보험 제휴)

반려견·반려묘가 위험 물질을 섭취했을 때 보호자가 30초 안에 입력하면 Python 결정론적 독성 엔진이 응급도와 골든타임을 판정하고, 수의사 전달용 1장 사전 문진표와 가까운 24시 동물병원 정보를 제공하는 웹앱입니다.

비공개 레포 (로컬 Task 1~5 전체 구현 및 검증 완료, 미커밋)

## 화면·데모

![PetTox 실행 화면](/assets/img/pettox-v3-verification-windows-powershell/app-screen.png)
*그림 1. 품종 선택·사진 인식 보조·24시 동물병원 / 파트너 펫보험 제휴 모드 전환 화면*

![PetTox 최종 전체 검증 출력](/assets/img/pettox-v3-verification-windows-powershell/verify-terminal.png)
*그림 2. 백엔드 pytest 17건과 프론트엔드 lint·build·vitest 5건 통과 출력*

## 만든 이유

야간이나 새벽에 반려동물이 사람 음식이나 약을 먹었을 때 보호자가 인터넷 검색에 의존하면 골든타임을 놓치거나 과산화수소 구토 유도 같은 위험한 자가 처치를 시도하게 된다. 24시 동물병원 입장에서도 비응급 전화 문의가 몰리고 내원 후 섭취량·경과 시간 파악이 늦어진다. 수의사법상 진단·처방 없이 정량 계산과 사전 문진표 정리, 24시 병원 연결만 정확히 해 주는 도구를 목표로 설계했다.

## 주요 기능

- 품종 우선 선택 및 품종별 임상 규칙 (`backend/domain/breed_catalog.py`): 개 14종·고양이 9종 평균 체중 자동 제안, 보더콜리 등 MDR1 약물 민감성 호발 견종 의약품 50% 안전마진 자동 적용, 단두종 기도 흡인·호흡 주의 문구 자동 삽입.
- 사진으로 품종 자동 찾기 (`POST /api/breeds/identify`): 브라우저에서 768px 이하 JPEG로 압축 전송(서버 미저장), OpenAI Vision(`gpt-4o`)으로 종·품종·평균 체중 자동 반영(키 미설정·오류 시 수동 선택 폴백).
- 결정론적 독성 엔진 및 골든타임 평가 (`backend/domain/toxicity_engine.py`): 용량 비례형·무조건 응급형 구분, 복합식품 최악값 승격, 생활 단위 보수적 환산, 섭취 경과 시간 골든타임(`2시간 이내` / `2~6시간` / `6시간 이상`) 판정.
- 이중 안전 가드레일 (`backend/domain/guardrail.py`): 과산화수소·소금물 및 우회 구토 유도 표현을 출력 전 차단하고 수의사법 면책 고지 강제 삽입.
- 실제 24시 동물병원 조회 및 1장 문진표 (`backend/data/clinics_repo.py`, `src/`): 카카오 로컬 API 실시간 조회(미설정 시 샘플 + 좌표 거리 정렬 폴백), 내 주변 찾기(Geolocation), `tel:` 원터치 전화, 지도 길찾기 링크, 1장 문진표 복사/인쇄(`@media print`), B2B2C 채널 전환.

## 기술 스택

- Frontend (React 19, TypeScript 7, Vite 8, `127.0.0.1:3003`): 엄격한 타입 검사와 빠른 HMR 개발 환경을 위해 선택했다.
- UI 검증 (Biome, Vitest 5, Testing Library, `lucide-react`): `--error-on-warnings` 린트와 사용자 관점 컴포넌트 테스트를 유지하기 위해 썼다.
- Backend (Python 3.15, FastAPI, Uvicorn, `127.0.0.1:8003`, Pydantic v2, pytest): 독성 계산을 결정론적으로 수행하고 입출력 경계 검증을 API 스키마에 고정하기 위해 선택했다.

## 구조

![PetTox 최종 구조도](/assets/img/pettox-v3-verification-windows-powershell/architecture.png)
*그림 3. 프론트엔드·백엔드·외부 연동 요청 흐름*

```text
.
├── backend/
│   ├── api/            # FastAPI 진입점(main.py), Pydantic 스키마(schemas.py)
│   ├── data/           # OpenAI 어댑터(llm_client.py), 24시 병원 어댑터(clinics_repo.py)
│   ├── domain/         # 독성 규칙, 품종 카탈로그(breed_catalog.py), 엔진, 가드레일
│   └── tests/          # 독성 엔진·가드레일·품종·병원·API 테스트 (pytest 17건)
├── src/
│   ├── components/     # TriageForm, BreedSelectorPanel, ResultSection, VetSummarySheet, PartnerClinicsPanel
│   ├── data/           # API 클라이언트(triageApi.ts), localStorage 이력(historyStorage.ts)
│   ├── domain/         # 타입(types.ts), 프리셋(triagePresets.ts), 문진표 포맷터(triageSummary.ts)
│   └── App.test.tsx    # 프론트엔드 통합 테스트 (vitest 5건)
├── docs/               # spec.md, PRD.md, compound.md, report.md, quality.md, tasks/
├── DESIGN.md           # Option A 디자인 토큰 정의
└── PROGRESS.md         # 작업 진행 현황
```

## 실행 방법

1. 환경변수 설정 (선택)

`.env.example`을 복사해 `.env`를 만들고 필요한 키를 입력한다. 비워 두어도 로컬 폴백으로 동작한다.
- `OPENAI_API_KEY`: 추가 증상 문진(`gpt-4o-mini`) · 사진 품종 인식(`gpt-4o`)
- `KAKAO_REST_API_KEY`: 카카오맵 실시간 24시 동물병원 조회

2. 백엔드 서버 실행 (`127.0.0.1:8003`)

```bash
python -m pip install -r backend/requirements.txt
python -m uvicorn backend.api.main:app --host 127.0.0.1 --port 8003
```

3. 프론트엔드 개발 서버 실행 (`127.0.0.1:3003`)

```bash
npm install
npm run dev
```

4. 전체 검증 명령 (PowerShell 기준)

```powershell
npm run lint
npm run build
npm test
python -m pytest -v backend/tests
```

## 내가 한 부분

- `docs/spec.md`, `docs/PRD.md`, `DESIGN.md`(Option A), `DECISION.md` 스펙 확정과 품종 우선 선택·실제 병원 연동 방향 결정을 주도했다.
- Task 1~5(`F01`~`F10`)를 WIP=1 규칙으로 구현하고, `biome lint` · `tsc && vite build` · `vitest` · `pytest` 전체 검증과 오답 노트(`docs/compound.md`) 정리를 수행했다.

## 트러블슈팅

- Biome a11y 경고 및 컴포넌트 비대화: 버튼 그룹 `div`의 `aria-label` 경고와 640줄 비대화를 `<fieldset>` 전환 및 `BreedSelectorPanel`·`triagePresets` 분리로 해결해 32개 파일 0에러로 통과했다.
- PowerShell `bash init.sh check` 실패: Windows 기본 PowerShell에 `bash`가 없어 통합 스크립트가 실패했고, `npm run lint/build/test`와 `python -m pytest -v backend/tests`를 직접 실행해 전체 통과를 확인했다.

## 한계와 다음 계획

- `KAKAO_REST_API_KEY` 미설정 시 샘플 병원 목록으로 동작하며 실제 병원 예약·EMR·보험사 청구 API는 연동돼 있지 않다.
- 최종 시연 확인 후 첫 git 커밋과 글 게시를 진행할 예정이다.
