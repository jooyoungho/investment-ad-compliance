# investment-ad-compliance 🇰🇷

**한국 투자광고 컴플라이언스 체크 Claude Skill**

> 증권사·자산운용사·투자자문사의 마케팅 문안·배너·SMS·푸시·유튜브 스크립트·랜딩페이지·이벤트 공지를 **금융소비자보호법 §22 / 금융투자회사의 영업 및 업무에 관한 규정 §2-35~§2-51 / 별표 9·10** 기준으로 3단계(🔴/🟡/🟢) 진단하고, 상품별 표준 의무표시 문구까지 채워서 제시합니다.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)
[![Claude Skill](https://img.shields.io/badge/Claude-Skill-purple.svg)](https://claude.ai)

## 이 스킬이 하는 일

- 투자광고 **해당 여부 판단** (비해당도 근거 제시)
- 금지행위 21개 카테고리 + 별표 10 **레드플래그 진단**
- 상품별·매체별 **의무표시 누락 체크** (공통 9종 + 상품별 특화)
- 매체별 **축약 허용 매트릭스** 적용 (라디오/SMS/배너/TV 등)
- **수익률·운용실적 표시 기준** 검증 (§2-40, §2-41)
- **유형별 패턴 분류** — 쟁점별로 어떤 금지행위·의무표시 이슈인지 설명
- 전체형·축약형 **표준 문구** 삽입 제안

## 지원하는 상품·매체

**상품**: 주식, 채권/RP, 펀드(MMF/ETF/레버리지/부동산/ELF), ELS·DLS, ELB·DLB, ETN, ELW, 선물·옵션, FX마진, CFD, 랩, 신탁, ISA, 신용융자·주식담보대출, DB/DC/IRP, 연금저축, CMA, 발행어음, 투자자문, 로보어드바이저, KRX금, 크라우드펀딩 중개

**매체**: TV, 라디오, 동영상(유튜브 포함), 신문·잡지, 전단, 현수막·포스터, 인터넷 배너, 팝업, 푸시메시지, SMS·LMS·MMS, 카카오톡, 이메일, 홈페이지, 검색광고, 이용후기(블로거·유튜버 협찬), 홈쇼핑

## 설치

### Claude.ai / Claude Desktop

1. [Releases](../../releases) 페이지에서 최신 `.skill` 파일 다운로드
2. Claude 설정 → Skills → Upload
3. `.skill` 파일 업로드

### Claude Code CLI

```bash
# 프로젝트별
mkdir -p .claude/skills && cd .claude/skills
git clone https://github.com/jooyoungho/investment-ad-compliance.git

# 글로벌
mkdir -p ~/.claude/skills && cd ~/.claude/skills
git clone https://github.com/jooyoungho/investment-ad-compliance.git
```

## 사용 예

```
나: 이 카피 봐줘 - "1분만에 비대면 계좌개설! 업계 최저 수수료 0원! 
    하루 1,000원으로 연 10% 수익률 추구"

Claude: [스킬 자동 트리거]
       - 상품유형/매체/대상 질문
       - 3단계 진단 (🔴 4개: '1분만에', '업계 최저', '수수료 0원', '하루 1,000원')
       - 근거 조문 인용
       - 수정안 + 표준 의무표시 문구 삽입
```

## 스킬 구조

```
investment-ad-compliance/
├─ SKILL.md                          # 메인 워크플로우
├─ references/
│  ├─ 00_overview.md                 # 투자광고 정의/해당여부
│  ├─ 10_prohibited_acts.md          # §2-38 21개 금지행위 + 별표 10/별표 2
│  ├─ 20_mandatory_common.md         # 공통 의무표시 + 매체별 축약 매트릭스
│  ├─ 30_product_stocks.md           # 주식·채권·RP
│  ├─ 31_product_funds.md            # 펀드 (ELF/부동산펀드 포함)
│  ├─ 32_product_derivatives.md      # ELS/DLS/ELB/DLB/ETN/ELW
│  ├─ 33_product_futures.md          # 선물/옵션/FX마진/CFD
│  ├─ 34_product_wrap_trust.md       # 랩/신탁/ISA
│  ├─ 35_product_loan.md             # 신용융자/주식담보대출
│  ├─ 36_product_others.md           # 연금/CMA/발행어음/투자자문/로보/KRX금
│  ├─ 40_yield_display.md            # 운용실적·수익률 표시 규제
│  ├─ 50_online_ad.md                # 온라인·SNS·이용후기·검색·푸시
│  ├─ 60_appendices.md               # 별첨 1~11 (이벤트/절세/CFD/사모 등)
│  └─ 99_case_index.md               # 대표 쟁점 유형 인덱스
├─ assets/
│  └─ standard_phrases.json          # 상품별 표준 의무표시 문구 (전체형·축약형)
├─ scripts/
│  └─ extract_red_flags.py           # 레드플래그 키워드 1차 스캐너 (보조 도구)
├─ tests/
│  └─ sample_cases.md                # 샘플 광고 카피 테스트 케이스
├─ LICENSE                           # MIT + 면책조항
├─ CONTRIBUTING.md                   # 기여 가이드
└─ README.md
```

## 근거 법령·규정

- **금융소비자보호법** §22, 시행령 §17·§18, 감독규정 §17·§19
- **자본시장과 금융투자업에 관한 법률** 광고 관련 조문
- **금융투자회사의 영업 및 업무에 관한 규정** §2-35 ~ §2-51, 별표 9·10
- **집합투자증권 투자매매·투자중개 투자광고 지침** 별표 2 (펀드 광고 전용)
- **금융감독원** 투자광고 관련 공문
- **공정거래위원회** 추천·보증 등에 관한 표시·광고 심사지침

## 면책 사항

⚠️ **이 스킬은 교육·검토 보조 도구이며, 금융투자협회 공식 심사를 대체하지 않습니다.**

- 실제 광고 집행 전 **준법감시인 승인 및 협회 심사**를 반드시 거쳐야 합니다
- 레퍼런스는 작성 시점 기준이며, 이후 법령·협회규정 개정사항이 있을 수 있습니다
- 중대 쟁점은 최신 법령·협회규정 및 심사 실무를 **직접 확인**하세요
- 본 스킬의 진단 결과에 따라 발생한 어떠한 손해에도 **책임지지 않습니다**

자세한 면책 조항은 [LICENSE](./LICENSE) 참조.

## 유지보수·기여

[CONTRIBUTING.md](./CONTRIBUTING.md) 참조.

- 법령·협회규정 개정사항, 새로운 쟁점 유형 추가 → **Issue / PR 환영**
- 각 reference 파일은 조문 기준으로 구성되어 있어 **섹션 단위 업데이트 용이**
- 새로운 상품 카테고리(예: STO/토큰증권) 추가 시 `references/37_product_*.md` 형식으로 확장 가능

## 확장 로드맵 (아이디어)

- [ ] **보험업법**·**은행법** 광고 규제 별도 모듈
- [ ] **가상자산 이용자 보호법** 광고 규제 모듈
- [ ] **STO/토큰증권** 광고 규제 (입법 진행 중)
- [ ] 광고 이미지·비디오 시각적 평가 (디자인 1/3 규칙, 글자 크기 등)
- [ ] 다국어 지원 (영문 컴플라이언스 보고서 생성)
- [ ] eval set 확장 — 실제 과거 심사 반려 사례 기반 자동 평가

## 라이선스

**MIT License** — 자유롭게 사용·수정·재배포 가능. 출처 표기 시 감사합니다.

## Author

Made with ❤️ for the Korean financial industry compliance community.

Contributions welcome via Issues and PRs.

---

*투자광고 관련 법령·규정은 공공재 성격이 강함에도 각 증권사·자산운용사 내부에만 체계적으로 정리돼 있던 관행을 오픈소스로 공개합니다. 업계 전체의 컴플라이언스 품질이 올라가기를 바랍니다.*
