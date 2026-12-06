# CLAUDE.md — WorkProof Chain v2 (wpt)

텔레그램 봇 2개(관리자·근무자) + DB + Polygon 블록체인으로 행사 인력 모집·출퇴근·급여명세서를 처리하는 **초기 WorkProof** 저장소. 이후 "Work OS" 웹앱(FastAPI + React)과 WPT 토큰·NFT·게임화 기능이 덧붙었다. 현재 운영 중인 근태·정산 SaaS 는 별도 저장소 `workproof-saas` 다 — 새 기능 요청이면 어느 저장소 작업인지 먼저 확인한다.

## ⚠️ 개인정보 — 최우선 규칙

이 저장소는 **공개(public)** 다. 급여명세서·행사보고서 엑셀(이름·생년월일·계좌번호·연락처)과 근무자 사진은 **절대 커밋하지 않는다.** `exports/`, `data/exports/`, `data/photos/`, `*.db` 는 `.gitignore` 대상이다 — `git add -f` 로 넣지 않는다. 이미 커밋된 파일의 정리(삭제·기록 제거·비공개 전환)는 저장소 주인이 결정한다. 테스트 데이터도 실존 인물 정보 대신 가짜 값을 쓴다.

## 구성

| 위치 | 내용 |
|---|---|
| `src/admin_bot.py`, `src/worker_bot.py` | 텔레그램 관리자 봇(행사 등록·지원자 관리·출석 코드·엑셀) / 근무자 봇(등록·전자근로계약·지원·출퇴근·근무 로그) |
| `src/parser.py` | 자유 형식 행사 공지 → 표준 모집글 파싱 |
| `src/db.py`, `src/models.py` | DB 접근 (workers, events, applications, attendance, chain_logs, payroll_exports, admin_users) |
| `src/payroll.py` | 급여명세서 엑셀 (3.3% 원천징수 공제 계산) |
| `src/chain.py`, `src/contract_sender.py`, `src/wpt_service.py` | Polygon 기록·근로계약 발송·WPT 토큰 |
| `src/api/` | Work OS FastAPI (`src.api.main:app`) — auth(JWT·텔레그램), events, applications, attendance, workers, credits, badges, nft, gamification, ai_matching, bigdata … |
| `src/batch/` | 통계 배치 |
| `backend/app/` | 별도 FastAPI 백엔드 골격 (멀티테넌트 org/admin/worker 라우터, Docker) |
| `web/` | Work OS 웹앱 — React + Vite (`npm run dev`, `build`, `lint`) |
| `contracts/` | Hardhat — `WorkLogRegistry.sol`, `WorkProofToken.sol`, amoy 배포 기록 |
| `database/schema.sql`, `migrations/`, `migrate_db.py` | 스키마·마이그레이션 |
| `systemd/` | `workproof-admin`, `workproof-worker`, `workproof-api` 서비스 (서버 경로 `/home/ubuntu/workproof-chain-v2`) |
| `docs/` | API 레퍼런스, 기술 명세, 멀티테넌트 명세, 토크노믹스, QA 체크리스트 |

## 명령어

```bash
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
cp config/.env.example config/.env           # 봇 토큰, ADMIN_TELEGRAM_IDS, DATABASE_URL, POLYGON_*, SALT_SECRET
python3 src/admin_bot.py & python3 src/worker_bot.py &     # 로컬 실행
python3 -m uvicorn src.api.main:app --port 8000            # Work OS API
./bot-control.sh start|stop|restart|status                 # 서버의 systemd 봇 제어

cd web && npm install && npm run dev                       # 웹앱
cd contracts && npm install && npm run compile && npm test # 컨트랙트
docker compose -f docker-compose.dev.yml up -d             # 개발용 DB 등
```

## 규칙

- 블록체인에는 **해시만** 올리고 원본 개인정보는 오프체인에 둔다 (`SALT_SECRET` 사용). 이 원칙을 깨는 기록을 추가하지 않는다.
- `POLYGON_PRIVATE_KEY`, 봇 토큰, JWT 비밀은 `config/.env` 에만. 컨트랙트 배포(`deploy:polygon`, 메인넷)는 사용자가 지시할 때만 한다 — 기본은 amoy 테스트넷.
- 급여 계산(3.3% 공제)과 출퇴근 근무시간(worked_minutes) 로직을 바꾸면 기존 명세서와 금액이 일치하는지 확인한다.
