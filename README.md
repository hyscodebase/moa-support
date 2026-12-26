# 모아 가계부 고객 지원

iPhone용 모아 가계부를 사용하다가 도움이 필요하면 [고객 지원](https://hyscodebase.github.io/moa-support/support.html)에서 문의 방법을 확인하세요. 앱이 데이터를 처리하는 방식은 [개인정보 처리방침](https://hyscodebase.github.io/moa-support/privacy.html)에 안내되어 있습니다.

## 페이지 관리

| 페이지 | 편집할 파일 | 미리보기 |
| --- | --- | --- |
| 고객 지원 | [support.html](support.html) | [로컬 지원 페이지](http://127.0.0.1:8000/support.html) |
| 개인정보 처리방침 | [privacy.html](privacy.html) | [로컬 개인정보 처리방침](http://127.0.0.1:8000/privacy.html) |

저장소 최상위 폴더에서 다음 명령을 실행한 뒤 위 표의 미리보기 링크를 엽니다. 별도 빌드 과정은 없습니다.

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

두 페이지를 오가는 링크와 문의용 이메일 링크를 확인하세요. 고객 지원 주소에는 `/support.html`까지 포함합니다.
