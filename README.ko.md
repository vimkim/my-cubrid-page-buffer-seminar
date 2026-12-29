<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/readme/hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/readme/hero-light.svg">
    <img src="./assets/readme/hero-light.svg" width="100%" alt="CUBRID page-buffer 세미나: 한영 강의, 세션 3 발표 대본, 소스 근거 Maintainer Guide">
  </picture>
</p>

<p align="center"><a href="./README.md">English</a> · <strong>한국어</strong></p>

이 저장소는 한영 CUBRID page-buffer 세미나 사이트, 영문 Maintainer Guide, 그리고 이를 뒷받침하는 근거 자료와 작성 기록을 담습니다. 별도 표기가 없는 한 모든 기술 주장은 CUBRID `f799e05d77d5300c6ea5753b4a6cc7caee6d8912` 커밋에 고정되어 있으며, 비교용 PostgreSQL 근거는 `fd2b89854d93d70fe8c9a69d5b8fafd5b9302cfc` 기준입니다.

- [세미나 첫 화면](index.html)을 열거나 [한국어](ko/index.html) 또는 [영문](en/index.html) 페이지로 바로 이동할 수 있습니다.
- 소스 기준 유지보수 작업은 [Maintainer Guide](page-buffer-teaching-material.md)에서 시작합니다.
- 근거 경계는 [소스 목록](source-inventory.md), [불확실성 레지스트리](unresolved-or-version-sensitive-findings.md), [이관 기록](docs/migration/README.md)에 정리되어 있습니다.

## 동작 방식

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/readme/how-it-works-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/readme/how-it-works-light.svg">
    <img src="./assets/readme/how-it-works-light.svg" width="100%" alt="근거 스냅샷, 매니페스트, 한영 페이지, Copyparty 서버, 검증기를 연결하는 my-cubrid-page-buffer-seminar 구조">
  </picture>
</p>

`evidence/my-cubrid-docs/` 아래의 고정 근거 스냅샷 318개와 상태가 변하는 불확실성 레지스트리가 세미나와 Maintainer Guide의 기술 주장을 뒷받침합니다. `teaching-pages.json`(78쌍)과 `session-3-route.json`(12개 장) 매니페스트가 `ko/`, `en/` 사이트와 세션 3 발표 대본 구성을 결정합니다. Copyparty가 포트 3935에서 저장소를 직접 서빙하면 Markdown, 링크, Playwright 브라우저 검증기가 실제 서빙 결과를 검사합니다.

## 빠른 시작

`PATH`에 `copyparty`가 설치되어 있으면 `just`로 사이트를 바로 띄울 수 있고, `just --choose`로 전체 명령을 선택할 수 있습니다.

```sh
just serve-3935
just --choose
```

`just serve-3935`는 `0.0.0.0:3935`에 바인딩하고 한국어와 영문 진입 URL(`http://<host>:3935/ko/index.html`, `http://<host>:3935/en/index.html`)을 출력합니다. `just serve`는 `3935` 이상에서 사용 가능한 첫 포트를 자동으로 고릅니다.

## 세미나 진행 현황

라이브 세미나는 **3시간 + 4시간 + n시간** 세 세션으로 구성되며, 마지막 세 번째 세션 시간은 유동적입니다.

| 세션 | 시간 | 상태 |
| --- | --- | --- |
| 1 | 3시간 | 완료 |
| 2 | 4시간 | 완료 |
| 3 (마지막) | n시간 (유동) | 예정 |

앞선 두 세션에서는 page-buffer 기초, Buffer Control Block(BCB), private/shared LRU 구조를 다뤘습니다. 남은 세션에서는 page-buffer 데몬 세부 동작을 다룹니다. PostgreSQL 버퍼 관리와 교체 전략은 전체 준비 자료에 남아 있습니다.

현재 발표 범위는 **세션 3의 03-07장**만 순서대로 진행하는 구성입니다. 현재 화면 126개, 선수 개념 설명, 데몬 자료구조 다이어그램 4개, 07장 이후 마무리 요약을 포함한 [다섯 장 한국어 발표 대본](my-presentation-script-session-3-03-07.html)을 사용합니다.

전체 12장 발표 자료는 [세션 3 목차](toc.html), [한국어 상세 목차](ko/seminar-3/toc.html), [영문 목차](en/seminar-3/toc.html)에서 볼 수 있습니다. [세션 3 계획](docs/final-session-preparation.md)과 [전체 한국어 구두 대본](my-presentation-script-session-3.html)도 준비 참고 자료로 남아 있습니다. 기존 일곱 개 방어 페이지는 안정된 URL의 보조 입력 자료로 유지되며, [적용 기록](docs/session-3-live-application.md)이 기존 질문 24개, 추가 방어 질문 9개, 독립 상태 트레이스 25개, 실험 제안, 단계별 최종 진단과 새 앵커의 출처를 연결합니다.

## 저장소 구성

Page buffer 저장소는 독립 버전을 유지하며, 추후 `my-cubrid-seminar` 모음 저장소의 `page-buffer` 서브모듈로 추가할 예정입니다.

- `index.html`, `ko/`, `en/`: 언어 선택 화면과 `teaching-pages.json`이 추적하는 한영 HTML 78쌍.
- `toc.html`, `session-3-route.json`, `my-presentation-script-session-3-03-07.html`: 세션 3 장 순서와 발표 대본.
- `page-buffer-teaching-material.md`, `learning/`, `playbooks/`, `advanced/`, `reference/`, `questions/`: 영문 Maintainer Guide 경로.
- `source-inventory.md`, `unresolved-or-version-sensitive-findings.md`, `evidence/my-cubrid-docs/`: 출처 기록, 가변 주장 상태, `vimkim/my-cubrid-docs`에서 추출한 해시 추적 스냅샷 318개.
- `scripts/`: 한영 사이트 검증기, Maintainer Guide 검증기, `*.test.mjs` 테스트 35개.
- `assets/readme/`: 히어로 배너, 코드 근거 Archify 다이어그램 SVG, `source/how-it-works.json`.

## 실습 LRU 데모

`justfile`에는 로컬 CUBRID 데이터베이스와 Volmap으로 private LRU 재사용과 세션 간 공유를 확인하는 선택형 bash 레시피가 들어 있습니다. 기본 Linux 경로는 `LRU_DEMO_ENV`와 `LRU_DEMO_VOLMAP_BIN` 환경 변수로 바꿀 수 있습니다.

- `just demo-lru`: `./demos/lru-topology.sh`로 단계별 실습을 진행합니다.
- `just demo-lru-check`: `--auto` 옵션으로 입력 대기 없이 리허설합니다.
- `just demo-restart-db`: 데모 데이터베이스(기본값 `CBRD_27398_pgbuf_`)를 재시작해 버퍼와 LRU 상태를 초기화합니다.
- `just demo-csql`: 데모 데이터베이스에 `csql`로 접속합니다.
- `just demo-serve-volmap`: 런타임 page-buffer 관찰 기능을 켠 채 `192.168.4.2:7777`에서 Volmap을 실행합니다.

## 개발 및 라이선스

편집 전에 [AGENTS.md](AGENTS.md), [세미나 작성 노트](NOTES.md), [가이드 작성 노트](maintainer-guide-notes.md)를 먼저 읽습니다. 검증에는 Node.js, Python, Copyparty, 지정된 Copyparty Markdown 검사기(`COPYPARTY_MARKDOWN_CHECKER`), Chromium을 포함한 Playwright(`PLAYWRIGHT_MODULE`)가 필요합니다.

지정된 Markdown 렌더러를 켠 Copyparty URL 루트에서 저장소를 서빙한 뒤 검증합니다. 브라우저 테스트의 기본 URL은 `http://127.0.0.1:3935`이며 `SEMINAR_URL`로 바꿀 수 있습니다.

```sh
node scripts/check-maintainer-guide.mjs --copyparty-url http://127.0.0.1:3935
node scripts/check-bilingual-teaching-site.mjs --copyparty-url http://127.0.0.1:3935
SEMINAR_URL=http://127.0.0.1:3935 node --test scripts/*.test.mjs
```

한영 통합 검증에는 사람 검토 게이트가 포함됩니다. `teaching-pages.json`의 항목은 한국어 자연스러움과 의미 대응 검토 기록이 채워질 때까지 `review.state: "pending"`으로 남으며, 자동 검사나 저장소 이관만으로 이 게이트는 닫히지 않습니다.

`assets/readme/source/how-it-works.json`을 수정한 뒤 `assets/readme/how-it-works-{light,dark}.svg`를 다시 만들려면 Archify `finalize architecture`를 `--repo-root . --quality showcase --json`과 임시 HTML 출력 경로로 실행한 다음 `export-svg.mjs`로 `light`, `dark` SVG를 각각 내보냅니다.

이 저장소에는 현재 `LICENSE` 파일이 없습니다.
