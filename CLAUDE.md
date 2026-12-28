# 작업 규칙 (SACHIL:47)

- **모든 응답은 한국어로 한다**(사용자 지시, 모든 세션 기본값. 대화가 요약된 뒤에도 지킨다). 배포 흐름: 브랜치 `claude/untitled-session-tde5hr`에 커밋 → PR → main 머지(github.io 자동 반영).
- **버전 기록 필수(사용자 요청: 개선·업데이트·보강할 때마다 자동 기록)**: 앱 화면(index.html·sw.js·icons·img)을 바꾸는 반영(PR) 1건 = 1버전.
  1. index.html의 `UPDATES` 배열 **맨 위**에 `{v:'VNN', d:'YYYY-MM-DD', t:['쉬운 말로 바뀐 점', …]}` 추가 → 앱 메뉴 마지막 섹션 '업데이트 내역'에 표시됨
  2. 같은 파일의 `APP_VER`, 바닥글 `Incident Log · vNN`, `server/sachil_server.py`의 `APP_VERSION`을 같은 번호로
  3. `CHANGELOG.md` 3장 표에도 한 줄(근거 = PR 번호)
  3. 서버만 바꾸면 '서버만' 표에 추가, 서버 동작이 바뀌면 `VERSION`도 올리고 `server/SACHIL47-server-update.zip` 다시 묶기
- 공개 저장소: 개인정보가 든 자료(PDF 등)·API 키는 올리지 않는다.
- **"47 AI"와 "41 AI"는 다른 캐릭터다(섞지 않는다).** 47 AI = 이 앱의 SACHIL AI 캐릭터(`img/ai-agent-full.webp`, 기준 test0 `docs/47-ai.md`). 41 AI = 새로 만드는 별도 캐릭터(검정 교관복, 기준 test0 `docs/41-ai.md`). 41 AI 시안을 이 앱 그림에 넣지 않는다(사용자 지시 없이는).
- 메뉴 섹션 순서: '업데이트 내역'(`updates`)은 항상 맨 마지막. 새 섹션은 그 바로 앞에 넣는다.
- **작업 후 서버 새로 띄우기(사용자 지시 2026-12-27, 상시)**: 앱을 올릴 때는 서버 버전도 함께 올리고 zip을 다시 묶는다. **main에 머지한 뒤에는 매번 '47망' 세션에 서버를 새로 띄우라고 지시한다**(`list_sessions`에서 제목 '47망'을 찾아 `send_message`).
  - 보낼 내용: SACHIL 서버 창을 닫고 서버 폴더의 `update-and-start.bat` 실행, `data` 폴더(config.json·chat.db)는 건드리지 않기, 키·코드·config.json 내용은 출력하지 않기, 끝나면 버전을 알려 주기.
  - `elevated_session_untrusted_device`로 거부되면 `confirm_repository_trust`로 사용자에게 허용 카드를 띄운다. `refused_log_too_long`이면 그 세션에서는 다시 해도 같으므로, 사용자에게 붙여 넣을 문장을 준다. 보내지 못했으면 못 보냈다고 알린다.
  - 5~10분 뒤 GitHub Actions **'Server check'**(`.github/workflows/server-check.yml`, workflow_dispatch)나 `/api/me`로 `version`이 새 번호인지 확인하고 사용자에게 알린다. PC 서버의 자동 업데이트(`auto_update`)는 2026-12-26에 15.71에서 멈춘 적이 있으니 그것만 믿지 않는다.
