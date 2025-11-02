# Validation

- Validation Check를 위한 객체

## Constructor

| Parameter |  |  |  |
| --- | --- | --- | --- |
| config | `config` | `optional` |  |

## Instance properties

| Property |  |  |  |
| --- | --- | --- | --- |
| result | `result` |  | * 결과 값 객체 |

## Instance methods

| Method |  |  |  |  |
| --- | --- | --- | --- | --- |
| init |  | `void` |  | * 객체 초기화 |
|  | config | `config` | `optional` | * `Validation` 초기화를 위한 객체 |
| run |  | `void` |  | * `validation`을 실행한다. |
|  | form | `HTMLFormElement` | `require` | * `validation`을 실행 할 `HTMLFormElement` 객체 |