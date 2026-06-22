# 미국 메디컬 스파 전용 EMR SaaS 웹앱 구축 — 제안 분석 로그

> 생성일: 2026-06-22
> 공고 URL: https://www.wishket.com/project/156158/

## 1. 공고 파싱 결과

```yaml
job:
  title: "미국 메디컬 스파 전용 EMR SaaS 웹앱 구축"
  category: "웹 · SaaS/솔루션 · 병원/헬스케어 · 기타(IT 서비스 구축)"
  budget_range: "100,000,000원 (BOOST 현황: 최저 70M / 평균 87.2M / 최고 100M)"
  duration: "120일 (착수 후 4개월 내 오픈, 2026.07.01 킥오프 필수)"
  tech_stack: [AWS, FastAPI, Node.js, PostgreSQL, React, WebSocket]
  description: >
    미국 보톡스·필러 클리닉(메디컬 스파) 전용 HIPAA 준수 EMR SaaS 웹앱(PWA).
    멀티 디바이스(iPad·PC·모바일) 지원. 본 개발 전 1·2차 유료 PoC 선행.
  requirements:
    - "1차 PoC: SVG 기반 시술 차팅 (좌표 유지·복원·오버레이)"
    - "2차 PoC: WebSocket LIVEOPS 실시간 동기화 (재연결·격리·충돌 처리)"
    - "환자·예약 관리 (전자 동의서 서명·PDF 아카이빙)"
    - "시술 차팅·재고 관리 (SVG 마킹·사용량 계산·바코드 Lot 추적·전후 사진)"
    - "실시간 대시보드·6역할 RBAC·매출/시술 통계"
    - "SaaS 어드민·구독 결제·멀티테넌시·HIPAA 감사 로그·암호화"
    - "비기능: PWA 반응형, HIPAA, 세션 타임아웃"
  client_questions:
    - "React PWA 기반 웹앱 개발 경험 (포트폴리오/레퍼런스)"
    - "미국 헬스케어/HIPAA 경험 (없으면 이해도 설명)"
    - "WebSocket 실시간 대시보드 또는 SVG/Canvas 인터랙티브 UI 구현 경험"
  deadline: "2026년 06월 26일"
  job_post_url: "https://www.wishket.com/project/156158/"
  urls: []
  images: ["[PitchDeck]PhiVision.pdf (위시켓 첨부, 로그인 필요로 접근 불가)"]
  priority: "1)산출물 완성도 2)금액 3)일정"
  client_team: "자사 PM 1명, 테크 리드 1명 (산출물 검수·기술 자문)"
```

## 2. URL/이미지 분석

- 공고 본문에 외부 참고 URL 없음. 공고 URL은 파트너 전용 비공개 영역(WebFetch 확인), 사용자 붙여넣은 전문이 텍스트 소스.
- 첨부 자료: `[PitchDeck]PhiVision.pdf` (6.4MB, 23p) — **사용자가 이후 직접 제공**하여 전량 분석 완료.
  - 추출 방식: 이미지 기반 PDF(텍스트 레이어 없음)로 poppler 미설치 → Read 이미지 모드 실패, pdfjs 텍스트 추출 공백. **pdfjs-dist + node-canvas(isolated temp install)로 23p를 PNG 렌더링 후 이미지 판독**.
  - 정체: 클라이언트 제품 **"PhiVision"** EMR 프로토타입(phi-pitch.vercel.app 호스팅)의 23개 화면 스크린샷 투어. 와이어프레임이 아니라 실제 동작 수준으로 구체화됨.

### PhiVision 프로토타입 화면 인벤토리 (23p)
| # | 화면 | 핵심 |
|---|------|------|
| 1, 22-23 | 인증 | PhiVision 골드/다크 럭셔리 테마, Provider 계정(이름·역할·Clinic ID·라이선스·이메일), Apple/Google 로그인, FAIS 브랜딩 |
| 2-3 | Master Client List | Total/신규 N·재방문 R 배지, Client ID=이니셜+지역번호+전화끝4자리, 편집 모달(이름·전화·DOF·"Registered on Phi"·Delete→Archive), 30일 아카이브 |
| 4 | 캘린더 | 주/일/월, 멀티 프로바이더 색상 구분(Dr.Kang/Dr.Chen/NP Sheppard) |
| 5 | Today's Schedule | 프로바이더별 그룹, Tx/PHI앱/Selfie/Photo/Consent/Seen 체크, Start Charting, Simulate Phi Signup |
| 6 | Prep Queue | 브랜드별(Botox/Dysport/Xeomin/Jeuveau/Daxxify) 바이알, Lot#·Exp·Reconstituted, Ready/Mark used/Mark Reconstituted |
| 7 | 바코드 캡처 | 바이알 박스 바코드 촬영 → Lot#·유효기간 |
| 8 | 수기 바이알 입력 | Add Photo·Lot#·Exp·Reconstitution(Now/Date&Time)·Notes |
| 9 | Vial Archive | 사용 바이알 30일 보관 후 자동 삭제, 임상 추적성 |
| 10 | New Client 차팅 | 인테이크 요약(알레르기·복용약·금기·주관심부위·시술목표), Step1 Neurotoxin/Both/Filler |
| 11,13,14 | **SVG 시술 차팅** | 얼굴 사진 위 주입 포인트+부위별 BEU, BOTOX/DYSPORT 탭, 부위 프리셋(Frontalis·Glabella·Lat Brow·Nasalis·Lip Flip·DAO·Platysma·Custom), 이전 패턴 오버레이, 실시간 $ 합산, Restart/Lot#/Notes/Confirm |
| 12 | 재방문 인텐트 | Repeat Same/+Add Area/+Adjust Dose/+Dose+Area, Touch-Up/Follow-Up/Correction, Filler Repeat/Modify/New/Dissolve |
| 15-19 | 클리닉 설정 | Overview, Neurotoxin 차팅 리스트(TX코드·BEU환산 Botox1:1·Dysport3:1·per-BEU/area 가격), Filler 리스트(HA: Juvederm·Restylane·Revanesse·RHA·Belotero / Biostim·PMMA: Sculptra·Radiesse·Bellafill), Dilution Ratios 프리셋, Clinic Info(멀티로케이션·영업시간·Medical Director+라이선스=캘리포니아 규정·USD) |
| 21 | **LIVEOPS 실시간 보드** | 다크 풀스크린, 프로바이더 컬럼, 환자 상태(Check In→Numbing→Ready→In Treatment→Post-Tx Care→Tx Done), 룸 1-12·A/B/C 배정, Numbing 타이머, Help(긴급)·Quick Note·To Queue·Check Out |

- **제안 반영**: 1차 PoC=11/13/14(SVG BEU 차팅), 2차 PoC=21(LIVEOPS 환자동선 동기화)로 PoC 범위 즉시 확정. PRD에 BEU 용량체계·희석비·Lot 추적·방문 인텐트·멀티로케이션·Medical Director 규정·환자 컴패니언 앱 반영. 제안서 overview에 "첨부 프로토타입(PhiVision) 분석 결과" 섹션 추가하여 분석 역량·도메인 이해도 어필.
- 렌더링 산출물: `tmp/phivision-pages/page_01~23.png` (감사 추적용).

## 3. 실현 가능성 분석 (내부용)

- **프로젝트 유형**: 풀스택 멀티테넌트 SaaS + 복잡한 실시간(WebSocket) + 헬스케어 규제(HIPAA) + 결제/구독 → 복합 고난도("주의" 등급).
- **기간 버퍼**: +20~25% (실시간 + 규제 영역).
- **기본 공수(AI 미반영)**: 약 245 M/D
  - 기획 25 / 디자인 30 / PoC(1·2차) 30 / FE 50 / BE 55 / DB 12 / 인프라 20 / QA 23
- **효율 반영 공수**: 약 120~135 M/D (검증 컴포넌트·아키텍처 재활용)
- **클라이언트 예상 기간 vs 산정**: 클라이언트 120일. 1인 기준으론 빠듯하나 **다수 인력 병행 투입**(PoC→기획·디자인→본 개발→QA 단계 압축) 시 120일 유지 가능. 클라이언트도 "타이트한 일정"으로 명시 → 기간 유지가 적절.
- **판정**: 진행 가능. 단, 1·2차 PoC를 명시적 통과 게이트로 두어 본 개발 리스크 선제 차단. 기간 120일 유지.

## 4. 포트폴리오 매칭

매칭 우선순위(기술 40 / 도메인 30 / 기능 20 / 규모 10) 적용:

| 순위 | 프로젝트 | 매칭 근거 | 점수 |
|------|----------|-----------|------|
| 1 | Harmony Link (시니어 주간보호 관리) | 헬스케어 멀티테넌트 SaaS, 케어/투약 의료기록, 전자서명, 클리닉별 데이터 격리, 6 플랫폼 → EMR/멀티테넌시 직결 | ★★★★★ |
| 2 | Series-B (펀드 관리 SaaS) | CRDT 실시간 공동편집(WebSocket 동시성), 5계층 보안+DLP+GeoIP(HIPAA급), 규제 양식, 대시보드 → 실시간+보안규제 직결 | ★★★★★ |
| 3 | EZ-Approve (전자결재 SaaS) | 7역할·6계층 RBAC(6역할 접근제어 직결), 실시간 공동편집, 전자서명/도장, 어드민, 외부 포탈 → RBAC+어드민+전자서명 | ★★★★☆ |

> 클라이언트 노출 산출물에서는 회사명·제품 실명을 일반 명칭("시니어 주간보호 관리 플랫폼", "엔터프라이즈 펀드 관리 SaaS", "전자결재 B2B SaaS 포탈")으로 표기.

## 5. 최종 제안 요약

- **지원 금액**: 85,000,000원 (VAT 별도) — 클라이언트 예상 100M 대비 85%, BOOST 평균(87.2M) 바로 아래로 가격 경쟁력 확보. (사용자 확정)
- **지원 기간**: 120일 (클라이언트 예상 유지, 다수 인력 병행).
- **핵심 제안 포인트**:
  1. 2단계 PoC 우선 — 리스크(SVG 좌표 정확도·WebSocket 동기화) 본 개발 전 분리 검증, 외부 검수 게이트.
  2. 헬스케어 멀티테넌트 SaaS 실전 경험 (의료기록·동의서·테넌트 격리).
  3. 실시간 동기화 + 고강도 보안(감사 로그·암호화·접근제어) 아키텍처 역량.
  4. 멀티 디바이스 SVG 정규 좌표 모델로 줌·재로그인 후 정확 복원·오버레이.
  5. 6역할 RBAC + SaaS 어드민 구축 경험.

## 6. 최종 산출물 (8단계 출력 전문)

### 제안서 사이트 URL
https://proposal-router.claude-ai-b27.workers.dev/proposal-us-medspa-emr-saas/

### 지원 금액 (복사용)
85,000,000원 (VAT 별도)

### 지원 기간 (복사용)
120일

### 클라이언트 질문 답변 (복사용)

**Q1. React PWA 기반 웹앱 개발 경험이 있으신가요? 관련 포트폴리오나 레퍼런스를 공유해주세요.**
네, React/Next.js 기반 웹앱과 멀티플랫폼 서비스를 다수 구축해 왔습니다. 헬스케어 멀티테넌트 SaaS(케어/투약 기록, 전자서명, 6개 플랫폼 지원, 133K+ LOC), 엔터프라이즈 SaaS 포탈(50+ 페이지, 실시간 협업) 등 React 계열로 PC·태블릿·모바일 반응형을 동시 대응한 경험이 있습니다. 본 프로젝트는 React PWA로 오프라인 캐싱, 홈 화면 설치, 멀티 디바이스 반응형을 구현하며, 상세 레퍼런스는 제안서 페이지와 위시켓 포트폴리오에서 확인 가능합니다.

**Q2. 미국 헬스케어 또는 HIPAA 관련 프로젝트 경험이 있으신가요? 없다면 HIPAA 요구사항에 대해 어느 정도 이해하고 계신지 설명해주세요.**
미국 HIPAA 인증 프로젝트 직접 수행 이력은 없으나, 헬스케어 멀티테넌트 SaaS(의료 기록·투약·전자 동의서, 테넌트별 데이터 격리)와 규제 산업용 고강도 보안 SaaS(5계층 보안, DLP/GeoIP, 불변 감사 로그)를 구축한 경험으로 이해도가 높음. 대응: PHI 전송(TLS)·저장 암호화, 최소 권한 RBAC + 테넌트 격리, append-only 불변 감사 로그, 세션 타임아웃, BAA 체결 가능 AWS 서비스 구성. 공식 인증 심사·법률 자문은 별도 영역, 아키텍처·기술 대응은 책임 설계·구현.

**Q3. WebSocket 기반 실시간 대시보드 또는 SVG/Canvas를 활용한 인터랙티브 UI 구현 경험이 있으신가요?**
두 영역 모두 경험. WebSocket·CRDT 실시간 동기화·충돌 처리·자동 재연결·상태 복구를 규제 SaaS에서 구현, 실시간 대시보드·통계 시각화 구축. SVG/Canvas는 좌표계 변환 기반으로 다뤄왔으며, 1차 PoC는 이미지 기준 정규 좌표(0~1) 저장 모델로 확대·축소·재로그인 후 정확 복원·오버레이 설계. 첨부 PhiVision 프로토타입의 SVG BEU 차팅 화면과 LIVEOPS 환자동선 보드를 각각 1·2차 유료 PoC 대상으로 확정하여 선검증 후 본 개발 착수.

> **추가**: 사용자 제공 PhiVision 프로토타입 PDF(23p) 전량 분석 완료 → overview "첨부 프로토타입 분석 결과" 섹션 + PRD(BEU·희석비·Lot·방문인텐트·멀티로케이션·Medical Director·환자 컴패니언 앱) 반영하여 제안서 보강·재배포.

### 지원 내용 (전체 텍스트)
(상단 form 출력과 동일 — 제안서 링크 + 위시켓 포트폴리오 → 프로젝트 분석 → 4단계 일정 → 마일스톤 → 미팅 협의사항 → 유사 프로젝트 3건 → 사용 기술/툴)

### 관련 포트폴리오 추천
1. 시니어 주간보호 관리 플랫폼 (Harmony Link) — 헬스케어 멀티테넌트 SaaS, 의료기록·전자서명·테넌트 격리
2. 엔터프라이즈 펀드 관리 SaaS (Series-B) — WebSocket 실시간 동기화 + 고강도 보안·감사·암호화
3. 전자결재 B2B SaaS 포탈 (EZ-Approve) — 6+역할 RBAC·어드민·전자서명
