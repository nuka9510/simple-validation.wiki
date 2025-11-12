# Validation

* Validation Check를 위한 객체

## Constructor

| Parameter |  |  |  |
| --- | --- | --- | --- |
| config | `config` | `optional` |  |

---

## Instance properties

| Property |  |  |  |
| --- | --- | --- | --- |
| result | `result` |  | * 결과 값 객체 |

---

## Instance methods

| Method |  |  |  |  |
| --- | --- | --- | --- | --- |
| init |  | `void` |  | * 객체 초기화 |
|  | config | `config` | `optional` | * `Validation` 초기화를 위한 객체 |
| run |  | `void` |  | * `validation`을 실행한다. |
|  | form | `HTMLFormElement` | `require` | * `validation`을 실행 할 `HTMLFormElement` 객체 |

---

# Phase

* Validation Check 단계를 확인 하기 위한 객체

## Enum constants

| Constant |  |  |
| --- | --- | --- |
| INIT | `Phase` | * `result`초기화 단계 |
| REQUIRED | `Phase` | * `required`확인 단계 |
| MATCH | `Phase` | * `pattern` 또는 `date` 확인 단계 |
| LENGTH | `Phase` | * `length` 확인 단계 |
| DONE | `Phase` | * 완료 단계 |

---

## Instance properties

| Property |  |  |  |
| --- | --- | --- | --- |
| value | `number` | `readonly` | * `Phase`객체 고유 값 |
| name | `string` | `readonly` | * `Phase`명 |

---

## Static methods

| Method |  |  |  |  |
| --- | --- | --- | --- | --- |
| valueOf |  | `Phase` |  | * `value`를 고유 값으로 가지는 `Phase`객체를 반환한다. |
|  | value | `number` | `require` | * `Phase`객체 고유 값 |
| values |  | `Generator<Phase, void, unknown>` |  | * `Phase`객체에 정의된 `enum`들을 `Generator`객체로 반환한다. |