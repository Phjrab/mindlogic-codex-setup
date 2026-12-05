# 2026-12-05 브랜치 정리

원격 브랜치 **5개 → 1개**. 정리 시점의 기본 브랜치는 `main` (`4e19e4dcf0f75b714a621a30425b34d539bae362`)이다. 아래 네 브랜치는 기존 PR을 통해 이미 병합됐다.

| 브랜치 | 분류 | 조치 | 백업 태그 | 관련 PR | 삭제 직전 tip 및 원격 태그 SHA |
|---|---|---|---|---|---|
| `fix/existing-thread-mindlogic-provider` | MERGED | 삭제 | `archive/fix/existing-thread-mindlogic-provider` | [#1](https://github.com/Phjrab/mindlogic-codex-setup/pull/1) | `89ff705011e151e85831ca72da604132a4865313` |
| `feat/native-menu-routing` | MERGED | 삭제 | `archive/feat/native-menu-routing` | [#2](https://github.com/Phjrab/mindlogic-codex-setup/pull/2) | `c1b34e8d0ee31394ee3436723dd59c13d9282a1e` |
| `feat/one-shot-chat-migration` | MERGED | 삭제 | `archive/feat/one-shot-chat-migration` | [#3](https://github.com/Phjrab/mindlogic-codex-setup/pull/3) | `30b731c2267c6215f7e78cf41d6c1ecaa191c47a` |
| `feat/openai-gpt-6-1-sol` | MERGED | 삭제 | `archive/feat/openai-gpt-6-1-sol` | [#4](https://github.com/Phjrab/mindlogic-codex-setup/pull/4) | `6612c55b0867d5196573c08752002190550ae52c` |

## 검증

- `git fetch --all --prune` 후 `git branch -r --merged origin/main`과 `git merge-base --is-ancestor`로 네 tip의 포함 관계를 확인했다.
- 네 태그를 원격에 먼저 push했다. 삭제 직전에 원격 태그와 브랜치의 SHA가 각각 표와 일치하고, 열린 PR이 0건임을 확인했다. 삭제는 각 tip의 SHA를 조건으로 한 번의 atomic push로 실행했다.
- 삭제 직후 `git ls-remote --heads --tags origin`에서 브랜치 `main` 1개와 표의 태그 4개를 확인했다. 이 수치는 보고서용 임시 브랜치 생성 전 기준이다.
- macOS에서 `python3 -B -m unittest discover -v`를 실행했다. 첫 실행은 로컬 소켓 생성 제한으로 실패했다. 소켓을 허용한 재실행에서 37개 통과, Windows 전용 2개 건너뜀, 실패 0개였다. 별도 CI 워크플로나 린트 설정은 없다.

## PR 및 보류

이번 작업의 PR은 [정리 보고서 #5](https://github.com/Phjrab/mindlogic-codex-setup/pull/5) 한 건이다. 병합 후 보고서 브랜치에도 같은 태그 보존 및 삭제 검증 절차를 적용한다. 보류한 브랜치와 추가 결정 사항은 없다.
