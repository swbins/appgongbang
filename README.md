# AppGongbang (앱공방)

**Pick a template, get a working business app — or a website — and export it as an .exe or .apk.** A single Windows exe that turns a template — leave requests, approvals, inventory, bookings, quotes and 13 more — into a small web app for your team: kanban approval flows, forms that build themselves from the fields, calendars, and a phone-friendly page for staff or customers.

![AppGongbang demo: creating a leave-request app with a kanban approval board, then editing a restaurant website and exporting it as an .exe and .apk](images/demo.gif)

**Install:** download `AppGongbang.exe` from [Releases](https://github.com/swbins/appgongbang/releases/latest) (Windows 10/11, single file, no installer). It opens in your browser.

- **18 templates** — leave & approvals, e-approval, attendance, bookings, clinic, club, construction site, small ERP, freelance, help desk, hiring, intranet wiki, inventory, orders, quotes, online-shop orders, company car log, stock ledger
- **Approval flows** — stages on a kanban board, who may move a card, signatures, comments and an inbox
- **Staff / customer page** — on the same Wi-Fi, a submit-only form or per-account "my items", add it to the phone home screen
- **Online-shop orders** — import order spreadsheets, combine shipments, tracking numbers, barcode check, returns
- **Security** — two-step login, HTTPS for Wi-Fi sharing, per-field permissions
- **Website builder** — 6 starters, 5 layouts, click text to edit, link buttons to your own booking/request forms, export plain files for any free static host
- **Export as an app** — a standalone Windows program (.exe) or Android app (.apk) with your own name and icon; no SDK to install
- **Change anything** — tables, fields, views, dashboards and automations from the screen, or describe it to an AI chatbot you already use
- **Your data stays on your PC** — SQLite in a local folder (MySQL/MariaDB optional), backup to one zip file

Free. No account, no telemetry (a once-a-day check for new releases can be turned off). The UI is in Korean.

[한국어 설명 ↓](#한국어)

---

## 한국어

**앱공방 — 업무 앱도 홈페이지도, 틀 고르면 바로**

휴가 신청은 메신저로, 재고는 엑셀로, 예약은 수첩에 적고 계신가요? 앱공방은 **틀 하나를 고르면 우리 회사 업무 앱이 바로 생기는** 프로그램입니다.
결재 칸반 · 입력 창 · 달력 · 폰 신청서까지 한 번에 생기고, 표와 칸은 화면에서 마음대로 고칩니다. **무료**이고, 데이터는 내 PC 에만 있습니다.

![휴가·결재 앱 — 결재함 칸반](images/templates/leave.png)

![첫 화면 — 서랍장 하나가 앱 하나](images/home.png)

## 받기

👉 **[최신 판 받기 (Releases)](https://github.com/swbins/appgongbang/releases/latest)** — `AppGongbang.exe` 하나, 설치 과정 없음

- **Windows 10 / 11** — 실행하면 기본 브라우저로 열립니다(주소 `http://127.0.0.1:8700`).
- 처음 실행할 때 **「Windows의 PC 보호」** 창이 뜰 수 있습니다. 코드 서명을 하지 않은 개인 앱이라 그렇습니다 —
  **「추가 정보」 → 「실행」** 을 누르면 열립니다. 걱정되면 아래 SHA256 값과 받은 파일을 비교하거나 [VirusTotal](https://www.virustotal.com/) 에 올려 보세요.
- 받은 파일 확인(PowerShell): `Get-FileHash .\AppGongbang.exe` → 릴리스 노트의 SHA256 과 같으면 그대로 받은 것입니다.
- 처음 열면 관리자 비밀번호를 정합니다. 끄려면 첫 화면의 「앱공방 끄기」.

## 업무 틀 18개

| 틀 | 들어 있는 것 |
|---|---|
| 휴가·결재 | 직원 · 휴가 신청, 신청 → 팀장 확인 → 대표 승인 |
| 전자결재 | 기안 문서 · 결재선 |
| 근태 관리 | 출퇴근 기록 · 휴가·연차 · 연장 근무 신청 |
| 예약 관리 | 예약 항목 · 예약 · 예약 달력 |
| 의원 운영 | 진료 예약 · 직원 · 소모품 재고 · 근무표 |
| 동호회 운영 | 회원 · 모임 일정 · 회비 · 출석 |
| 시공 현장 관리 | 현장 · 공정 칸반 · 자재 발주 · 작업 일지 |
| 소규모 ERP | 거래처 · 품목 · 창고 · 수주 · 발주 · 세금계산서 · 입출금 |
| 프리랜서 일 관리 | 의뢰 문의 · 프로젝트 · 청구 · 미수금 |
| 민원·요청 접수 | 접수 → 처리 → 답변 |
| 채용·지원자 | 공고 · 서류 → 면접 → 합격 |
| 사내 게시판·위키 | 공지 · 문서(마크다운) |
| 재고 관리 | 매입처 · 품목 · 입출고, 부족 여부 표시 |
| 고객·주문 관리 | 고객 · 상품 · 주문 흐름 |
| 쇼핑몰 주문 모으기 | 쇼핑몰마다 받은 주문서를 한 표로 · 합포장 · 송장 · 검수 · 반품 |
| 견적 관리 | 견적 요청 · 견적서 인쇄 · 수주 |
| 법인차 운행기록부 | 차량 · 운행 기록 · 주유·정비 비용 |
| 증권 기록장 | 종목 · 매매 · 배당 · 보유 평가 |

틀은 시작점일 뿐입니다 — 표 · 칸 · 화면을 더하고 빼고, 틀 없이 처음부터 만들 수도 있습니다.

![틀 갤러리 — 시공 현장 관리 공정 칸반](images/templates/construction.png)

![쇼핑몰 주문 모으기 — 주문 흐름](images/templates/mallorders.png)

## 홈페이지 만들기

가게 · 회사 · 학원 · 작업실 · 모임 · 행사 틀 여섯 개에서 골라 여러 쪽 홈페이지를 만듭니다. 글은 화면에서 눌러 고치고, 사진은 자리를 눌러 넣습니다.
예약 · 신청 단추를 앱공방 업무 앱에 이을 수 있고, 다 되면 파일(.zip)로 받아 무료 호스팅에 올립니다.

![홈페이지 고치기 화면](images/site.png)

## 앱으로 만들기

만든 업무 앱이나 홈페이지를 이름과 아이콘을 정해 뽑습니다. 개발 도구를 따로 깔지 않습니다.

| | 업무 앱 | 홈페이지 |
|---|---|---|
| **PC 프로그램(.exe)** | 그 앱만 담은 프로그램. 자료는 받은 사람 PC 에 따로 쌓임 | 인터넷 없이 창으로 열림 |
| **안드로이드 앱(.apk)** | 앱공방이 켜진 PC(같은 와이파이)나 인터넷 주소에 연결 | 통째로 담아 인터넷 없이 열림 |
| **아이폰** | 「홈 화면에 추가」 | 「홈 화면에 추가」 |

- 서명이 없는 exe 라 처음 열 때 윈도우가 막을 수 있습니다(「추가 정보」 → 「실행」). apk 는 폰에서 「출처를 알 수 없는 앱」을 한 번 허용해야 깔립니다(안드로이드 7 이상).
- apk 는 플레이 스토어에 올릴 수 없습니다. 고쳐서 다시 뽑은 것은 덮어 깔립니다 — 데이터 폴더의 `apk-key.pem` 을 잃어버리지 마세요.

![앱으로 만들기 화면](images/make.png)

## 할 수 있는 것

- **결재 흐름** — 단계를 칸반으로, 누가 넘길 수 있는지(역할 · 사람 칸), 결재함에서 한꺼번에, 대리 결재 · 회수 · 참조, 서명 칸, 댓글 · 멘션 · 알림함
- **쇼핑몰 주문** — 주문서 엑셀을 칸 맞춰 넣기, 합포장, 송장 파일, 바코드 검수, 반품, 바깥 API 로 주문 가져오기 · 송장 보내기 · 재고 맞추기
- **보안** — 2단계 로그인, 와이파이 공유 https, 칸마다 「보기만」·「숨김」, 비밀번호 · API 키 잠가 두기
- **화면** — 목록 · 칸반 · 달력(월 · 주, 끌어 옮기기) · 대시보드 · 인쇄(결재란 · 신청서 모양)
- **사용자 화면** — 같은 와이파이의 폰 · 다른 PC 에서 신청서만, 또는 직원 · 고객 계정으로 「내 것만」. 폰 홈 화면에 바로가기(https 로 열면 앱처럼 설치)
- **팀 메신저 · 알림** — 앱 안 메신저, 메일 알림(내 지메일 · 네이버 계정으로), 웹 푸시(https 로 열 때)
- **자동화 · 연결** — 값이 바뀌면 알림 · 다른 표에 쓰기, 바깥 API 부르기, 바깥에서 부를 API 키
- **고치기** — 표 · 칸 · 화면을 화면에서, 또는 쓰시는 AI 챗봇(무료판도 됨)에 부탁을 붙여 넣어서. 이 PC 에 Claude Code · Ollama 가 있으면 바로 받기
- **자료** — 엑셀(CSV) 내보내기 · 가져오기, 이력 · 되돌리기, 휴지통, 하루 한 번 자동 백업, 백업 파일 하나로 통째 옮기기
- **데이터 저장소** — 기본은 SQLite(파일 하나), 원하면 MySQL · MariaDB

## 내 데이터

모든 표 · 자료 · 첨부 파일은 **내 PC 안**(`%LOCALAPPDATA%\AppGongbang`)에만 있습니다. 계정 가입 · 사용 통계 · 광고가 없고, 만든 사람에게 아무것도 보내지 않습니다. 새 판이 나왔는지만 하루 한 번 GitHub 에서 읽습니다(끌 수 있음).
지우려면 실행 파일과 그 폴더를 지우면 됩니다.

- [개인정보 처리 안내](PRIVACY.md)
- [이용 약관](TERMS.md)
- [서드파티 고지](THIRD-PARTY-NOTICES.md)

## 문의 · 버그 알리기

[Issues](https://github.com/swbins/appgongbang/issues) 에 남겨 주세요. 회사 자료 · 고객 이름 · 연락처는 올리지 마세요.

---

앱공방은 개인이 만든 독립 앱입니다. 이 저장소에는 실행 파일과 안내 문서만 있습니다(소스 비공개).
