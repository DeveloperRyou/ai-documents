# chess-shorts

@.claude/RULES.md

대본(`episodes/*.json`)으로 한국어 체스 쇼츠를 만든다. 사용법은 `README.md`.

## 에피소드 작업 흐름

1. 초안: `episodes/<이름>.json`을 쓰고 `python -m chess_shorts.episode preview <이름>`.
2. 사용자에게 영상과 `review.md`를 보내고 **확인을 기다린다**.
3. 수정 지시를 반영해 `preview`를 다시 실행하고 2로 돌아간다.
4. 사용자가 그 버전을 명시적으로 승인했을 때만 `approve <이름>`(업로드)을 실행한다.

- 대본을 쓰기 전에 `docs/STYLE.md`(글꼴, 의미 단위 줄바꿈, 효과음, 배경음악)와 `docs/PLAN.md`의 "채널 방향"을 읽고 따른다.
- 체스에 관한 주장(수, 평가, 위협)은 `facts.json`이나 python-chess로 확인한 것만 대사에 넣는다.
- 사용자가 GPU를 비워 줬다고 하기 전에는 CPU만 쓴다 (`--encoder libx264`, `CHESS_DEVICE=cpu`).
- 영상, 유튜브, 구글 화면을 열 때는 항상 `scripts/open_chrome.py`로 Windows Chrome의 `boardgame` 프로필을 쓴다. 다른 프로필, Edge, WSL 브라우저로 열지 않는다.

## 제작팀

전문 담당(소넷 에이전트)이 있는 일은 허락을 따로 구하지 않고 그 담당에게 맡긴다. 역할, 흐름, 동시 인원 제한은 `docs/TEAM.md`를 따른다.

## Git

- 작업을 커밋할 때는 PR을 만들거나 머지해도 되는지 묻지 않고 `main`에 바로 머지해 푸시한다. 작업 브랜치를 썼다면 끝날 때 `main`에 합친다.
- 유튜브 업로드(`approve`)는 이 규칙과 별개다. 위 4번대로 그 버전의 승인을 받아야 한다.
