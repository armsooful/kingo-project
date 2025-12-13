# 🚀 kingo-project

한국 주식 지수 모니터링 시스템 + 소액 투자 포트폴리오 추천 앱

## 📋 프로젝트 개요

### Phase 1: 한국 주식 지수 모니터링 시스템 (완료)
- KOSPI, KOSDAQ, KOSPI200 실시간 데이터 수집
- 웹 대시보드를 통한 실시간 차트 표시
- Flask + SQLite + Chart.js 스택

**상태**: ✅ MVP 완성 (로컬 테스트 중)

### Phase 2: AI 기반 포트폴리오 추천 앱 (계획 중)
- 개인 투자자를 위한 맞춤형 포트폴리오 추천
- 주식, 채본, 금현물, CP, RP, CMA, 은행적금 등 통합
- B2C 개인 고객 → B2B 기업 고객 (은행/증권사) 확장

**상태**: 📋 기획서 작성 완료

---

## 🛠 기술 스택

### Phase 1 (주식 지수 모니터링)
| 항목 | 기술 |
|------|------|
| **Backend** | Python 3.11, Flask |
| **Database** | SQLite |
| **Frontend** | HTML, CSS, JavaScript, Chart.js |
| **Data Source** | yfinance (Yahoo Finance API) |
| **Scheduling** | Python Schedule 라이브러리 |
| **Deployment** | Render.com (예정) |

### Phase 2 (포트폴리오 추천 앱)
| 항목 | 기술 |
|------|------|
| **Frontend Web** | React 18, TypeScript |
| **Frontend Mobile** | React Native 또는 Flutter |
| **Backend** | Node.js (Express) 또는 Python (FastAPI) |
| **Database** | PostgreSQL, Redis |
| **AI/ML** | Python (scikit-learn, TensorFlow) |
| **Deployment** | Docker, Kubernetes, AWS/GCP |

---

## 📁 프로젝트 구조
```
kingo-project/
├── docs/
│   └── FinPortfolio_ProjectPlan.md    # Phase 2 프로젝트 계획서
├── templates/
│   └── index.html                      # Phase 1 웹 대시보드
├── main.py                             # Phase 1 Flask 앱 + 스케줄러
├── stock_data.db                       # Phase 1 SQLite 데이터베이스
├── requirements.txt                    # Phase 1 Python 의존성
├── runtime.txt                         # Python 버전 (3.11.8)
├── Procfile                            # Render.com 배포 설정
├── .gitignore                          # Git 제외 파일
├── README.md                           # 프로젝트 문서
└── venv/                               # Python 가상환경
```

---

## ✨ Phase 1: 주식 지수 모니터링 시스템

### 기능
- ✅ KOSPI, KOSDAQ, KOSPI200 실시간 데이터 수집
- ✅ yfinance를 통한 Yahoo Finance API 연동
- ✅ SQLite 데이터베이스 저장 및 이력 관리
- ✅ Flask REST API (4개 엔드포인트)
- ✅ 웹 대시보드 (실시간 차트)
- ✅ 백그라운드 스케줄러 (1분 단위 자동 수집)

### 사용 방법

#### 설치
```bash
# 저장소 클론
git clone https://github.com/armsooful/kingo-project.git

cd kingo-project

# 가상환경 생성 (Mac/Linux)
python3 -m venv venv
source venv/bin/activate

# 또는 Windows
python -m venv venv
venv\Scripts\activate

# 패키지 설치
pip install -r requirements.txt
```

#### 실행
```bash
python main.py
```

#### 웹 접속
```
http://localhost:5000
```

#### 주요 API 엔드포인트
| 엔드포인트 | 설명 |
|-----------|------|
| `GET /` | 메인 웹 대시보드 |
| `GET /api/indices` | 모든 지수 최신 데이터 |
| `GET /api/index/<name>` | 특정 지수 이력 (최대 100개) |
| `GET /api/stats` | 데이터베이스 통계 |

### 응답 예시
```json
// GET /api/indices
[
  {
    "name": "KOSPI",
    "ticker": "1001",
    "price": 4150.25,
    "collected_at": "2025-12-12 11:53:20"
  },
  {
    "name": "KOSDAQ",
    "ticker": "1002",
    "price": 937.50,
    "collected_at": "2025-12-12 11:53:21"
  },
  {
    "name": "KOSPI200",
    "ticker": "1020",
    "price": 586.42,
    "collected_at": "2025-12-12 11:53:21"
  }
]
```

---

## 📋 Phase 2: 소액 투자 포트폴리오 추천 앱 (FinPortfolio)

### 개요
- **프로젝트명**: FinPortfolio
- **목표**: AI 기반 맞춤형 포트폴리오 추천
- **타겟**: 개인 소액 투자자 (1000만원 이하)
- **확장**: B2C (개인) → B2B (은행/증권사)

### 핵심 기능
- 📊 투자성향 진단 (5-10분 설문)
- 🤖 AI 기반 포트폴리오 자동 추천
- 🎨 개인화 커스터마이징
- 📈 실시간 성과 추적
- 🔄 자동 리밸런싱
- 💼 통합 자산 관리

### 포트폴리오 구성 (예시)

#### 보수형 (연 4-5% 수익률)
- 은행적금: 30%
- CMA: 25%
- RP(역레포): 20%
- 채권: 15%
- 금현물/ETF: 10%

#### 중도형 (연 6-8% 수익률)
- 주식(국내/해외): 35%
- 채권: 25%
- CMA: 20%
- 금현물/ETF: 15%
- CP/RP: 5%

#### 적극형 (연 9-12% 수익률)
- 주식(국내/해외): 50%
- 채권: 15%
- 금현물/ETF: 15%
- CMA: 15%
- CP/RP: 5%

### 개발 로드맵

| Phase | 기간 | 목표 | 산출물 |
|-------|------|------|--------|
| **Phase 1** | 3개월 | MVP 개인용 앱 | 웹/모바일 앱, 5,000명 사용자 |
| **Phase 2** | 3개월 | 고도화 & 기업 준비 | 다중 API 연동, 50,000명 사용자 |
| **Phase 3** | 3개월+ | B2B 엔터프라이즈 | 화이트라벨, 은행/증권사 계약 |

### 수익 모델

**B2C (개인 고객)**
- 월 구독료: 2,900원 (기본), 9,900원 (프리미엄)
- 제휴 상품 커미션: 0.5-1%
- 광고 수익

**B2B (기업 고객)**
- 화이트라벨 솔루션: 연 1-3억원/건
- API 임대: 월 5,000만원/건

### KPI 목표

| 마일스톤 | 사용자 | AUM | 수익 |
|---------|--------|-----|------|
| 6개월 | 5,000명 | - | - |
| 12개월 | 50,000명 | 2,500억원 | - |
| 24개월 | 500,000명 | 2.5조원 | 100억원+ |

### 상세 계획서
자세한 내용은 [📋 FinPortfolio 프로젝트 계획서](docs/FinPortfolio_ProjectPlan.md)를 참조하세요.

---

## 🔧 주요 해결 과제

### Phase 1 (주식 지수 모니터링)
| 과제 | 상태 | 해결 방법 |
|------|------|----------|
| yfinance API 404 오류 | ✅ 해결 | 데이터 수집 재시도 |
| 포트 5000 충돌 (Mac) | ✅ 해결 | AirPlay 비활성화 또는 포트 변경 |
| Python 버전 호환성 | ✅ 해결 | Python 3.11 사용 |
| 스케줄러 미실행 | ✅ 해결 | 스케줄러 로직 재구성 |

### Phase 2 (포트폴리오 추천)
| 과제 | 상태 | 계획 |
|------|------|------|
| 금융 규제 (금감원) | ⏳ 예정 | 초기부터 금융감독청 상담 |
| 증권사/은행 API 연동 | ⏳ 예정 | MOU 체결 및 테스트 |
| 보안 & 개인정보 | ⏳ 예정 | ISMS 인증, 정기 보안 감시 |
| AI 추천 알고리즘 | ⏳ 예정 | scikit-learn, TensorFlow 활용 |

---

## 📊 개발 환경

### Mac (현재)
```bash
# Python 버전
python3 --version   # Python 3.11.x

# 가상환경 활성화
source venv/bin/activate

# 패키지 설치
pip install -r requirements.txt

# 앱 실행
python main.py
```

### Windows
```bash
# 가상환경 활성화
venv\Scripts\activate

# 앱 실행
python main.py
```

---

## 📦 의존성 (requirements.txt)
```
Flask==3.0.0
yfinance>=0.2.35
pandas>=1.3.0
schedule==1.2.0
Werkzeug==3.0.1
requests>=2.31.0
lxml>=4.9.0
numpy>=1.20.0
```

---

## 🚀 배포 (Render.com)
```bash
# Git 푸시
git add .
git commit -m "Update: Add Phase 2 project plan"
git push origin main

# Render.com 자동 배포 (GitHub 연동)
```

---

## 📞 문의 & 이슈

GitHub Issues를 통해 문제를 보고하세요:
```
https://github.com/armsooful/kingo-project/issues
```

---

## 📜 라이선스

MIT License

---

## 📝 커밋 히스토리
```
2025-12-13: Add Phase 2 FinPortfolio project plan and documentation
2025-12-13: Fix scheduler and implement yfinance data collection
2025-12-12: Migrate from Windows to Mac environment
2025-12-12: Implement Flask web dashboard and real-time charts
2025-12-12: Set up SQLite database and scheduling system
```

---

**현재 상태**: 🔄 Phase 1 완성 (로컬 테스트) + Phase 2 계획 완료  
**마지막 업데이트**: 2025년 12월 13일

---

### 🎯 다음 단계

1. ✅ Phase 1 로컬 테스트 완료
2. ⏳ Phase 1 Render 배포
3. ⏳ Phase 2 팀 구성 및 개발 시작
4. ⏳ Phase 2 MVP 개발 (3개월)
5. ⏳ Phase 2 베타 테스트 (100명)
6. ⏳ Phase 2 공식 출시

---

**함께 성장하는 프로젝트입니다!** 🚀