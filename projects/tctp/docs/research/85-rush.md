# #85 약진 한 번의 길이

조사일 2026-12-14.

## 확인

- "Each rush should last from 3 to 5 seconds. The rushes are kept short to keep enemy machine gunners or riflemen from tracking you. However, do not stop and hit the ground in the open just because 5 seconds have passed. Always try to hit the ground behind some cover." — FM 21-75, 3장 ([GlobalSecurity 원문 전재](https://www.globalsecurity.org/military/library/policy/army/fm/21-75/Ch3.htm)).
- 조건: 적 사격 아래 개인 이동. 서서 뛰는 시간.

## 못 찾음

- TC 3-21.75 원문 (armypubs PDF 는 글자 추출이 안 됨).

## 반영

- `MOVE.rushSec` = 5 (상한값). 드릴 `rush-long`·`rush-reorder`.
- 반영 안 함: 5초가 지나도 트인 곳이면 엄폐 뒤까지 가서 엎드리라는 단서. #85 수락 기준이 "상한을 넘지 않는다"라서 엄격한 상한으로 했다.
