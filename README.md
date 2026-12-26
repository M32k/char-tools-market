# char-tools

글을 글자 수 제한에 맞게 줄이고, 글자 수를 코드로 정확히 세는 Claude Code 플러그인입니다.

## 들어 있는 것

- **스킬 `fit-length`**: 글을 제한에 맞게 줄여 새 파일로 저장합니다. "자기소개 300자로 줄여줘"라고 하거나 `/char-tools:fit-length`로 부릅니다. 원본은 고치지 않습니다.
- **MCP 서버 `char-count`**: 공백 포함과 공백 제외 글자 수를 함께 알려 줍니다.
- **알림 훅**: Claude가 답을 마치거나 확인이 필요할 때 데스크톱 알림을 띄웁니다.

## 준비물

- [uv](https://docs.astral.sh/uv/): MCP 서버를 실행합니다. 처음 실행할 때 필요한 패키지를 내려받으므로 인터넷 연결이 필요합니다.
- Python 3: 스킬이 글자 수를 셀 때 씁니다.

## 설치

```bash
claude plugin marketplace add M32k/char-tools-market
```

```bash
claude plugin install char-tools@char-tools-market
```

설치한 뒤 Claude Code를 새로 시작하세요.

## 알아 둘 점

알림은 설치한 사람의 모든 프로젝트에서 뜹니다. Mac과 Windows용이며 Linux에서는 뜨지 않습니다.

## 삭제

```bash
claude plugin uninstall char-tools@char-tools-market
```
