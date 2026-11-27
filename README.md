# class — 수업 활동 모음

이천세무고등학교 정보 수업에서 쓰는 단일 파일 HTML 활동 모음입니다.
GitHub Pages로 배포됩니다: <https://hevnleedk.github.io/class/>

첫 화면(`index.html`)은 6종 활동을 골라 들어가는 허브 페이지이고, 2048 퍼즐은 `2048.html`로 따로 있습니다.

## 활동 목록

| 파일 | 활동 | 관련 내용 |
| --- | --- | --- |
| `index.html` | 활동 허브 (첫 화면) | 6개 활동을 주제별로 묶어 링크 |
| `2048.html` | 2048 비트 연산 퍼즐 | 2ⁿ 값과 n비트, 바이트 단위 |
| `code_artifact.html` | 이미지 데이터 크기 비교 | 그림판 모사, JPEG·PNG·BMP·GIF 손실/무손실 압축 |
| `water.html` | 물통 미션 (3·5갤런 → 4갤런) | 문제 이해, 입력·출력·조건 |
| `Hanoi.html` | 하노이의 탑 & 알고리즘 조건 | 알고리즘 5조건(입력·출력·수행 가능성·명확성·유한성) |
| `node.html` | 노드 & 간선 실습 | 그래프·트리, 사이클 판별 |
| `QuizMaker.html` | 퀴즈 은행 정리 도구 (교사용) | 문항 붙여넣기 → 빈칸/정답 분리 복사 |

## 접속 주소

- 활동 허브(첫 화면): <https://hevnleedk.github.io/class/>
- 2048 퍼즐: <https://hevnleedk.github.io/class/2048.html>
- 물통 미션: <https://hevnleedk.github.io/class/water.html>
- 하노이의 탑: <https://hevnleedk.github.io/class/Hanoi.html>
- 노드 & 간선: <https://hevnleedk.github.io/class/node.html>
- 이미지 데이터: <https://hevnleedk.github.io/class/code_artifact.html>
- 퀴즈 은행 도구: <https://hevnleedk.github.io/class/QuizMaker.html>

## 사용 환경

- 모든 활동은 파일 하나로 동작하며, 스타일과 폰트는 CDN(Tailwind CSS, Google Fonts, unpkg, jsdelivr)에서 불러옵니다. 인터넷이 막힌 교실에서는 화면이 깨질 수 있습니다.
- 2048 퍼즐은 태블릿 가로 화면에 맞춰져 있고, 나머지 활동은 세로 화면과 PC 모두 사용할 수 있습니다.
- 점수와 응답은 서버로 전송되지 않습니다(2048 최고 점수만 브라우저에 저장). 결과는 활동지에 기록합니다.
