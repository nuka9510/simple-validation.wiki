# result

- 결과 값 객체

| Property |  |  |  |
| --- | --- | --- | --- |
| flag | `boolean` |  | * #default `true` |
| alertMsg | `string` \| `null` |  | * #default `null` |
| el | `InputElement` \| `null` |  | * #default `null` |

---

# dateEl

| Property |  |  |  |
| --- | --- | --- | --- |
| S | `InputElement` | `optional` |  |
| E | `InputElement` | `optional` |  |

---

# el

- validation check할 Element를 담는 객체

| Property |  |  |  |
| --- | --- | --- | --- |
| el | `InputElement[]` | `optional` |  |
| date | `{ [date: string]: dateEl }` | `optional` |  |

---

# radio

| Property |  |  |  |
| --- | --- | --- | --- |
| `[required: string]` | `InputElement[]` |  |  |

---

# regex

- validation에 사용할 정규식을 담은 객체

| Property |  |  |  |
| --- | --- | --- | --- |
| `[pattern: string]` | `RegExp` |  |  |

---

# config

- validation 초기화를 위한 객체

| Property |  |  |  |
| --- | --- | --- | --- |
| regex | `regex` | `optional` |  |