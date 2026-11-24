# 매크로와 API

월드가 준비되면 `game.modules.get("rutz-chronicle").api`를 씁니다.

| 호출 | |
|---|---|
| `open()` | GM: [내보내기 창](내보내기-창)을 엽니다. 다른 사람에게는 "GM만 사용할 수 있습니다." 경고가 나옵니다. |
| `guide(lang)` | 셋업 가이드를 엽니다. `lang`: `"ko"`, `"en"`, `"ja"`. 빼면 Foundry 언어(셋 중 없으면 영어). |
| `online()` | GM: [온라인 설정](설정#온라인-설정)을 엽니다. |
| `mark(title)` | `/장면 제목`처럼 장면 표시를 올립니다. 제목은 120자까지, 빈 제목이면 아무것도 하지 않습니다. |

예시 — 지금 씬 이름으로 장면 표시:
```js
game.modules.get("rutz-chronicle").api.mark(canvas.scene?.name ?? "새 장면");
```

## 채팅 명령
| 명령 | |
|---|---|
| `/기록`, `/chronicle`, `/記録` | 내보내기 창을 엽니다. |
| `/장면 제목`, `/scene 제목`, `/chapter 제목` | 장면 표시를 올립니다. |
