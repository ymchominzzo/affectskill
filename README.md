# affectskill

감정을 동작·표정·체온 등 신체 표현으로 바꾸는 양식 모음. swordskill·danceskill과 같은 스킬 팩 구조로, 엔진이 아니라 어휘다.

- [facial-facs](facial-facs/SKILL.md): 표정 근육(FACS AU), 강도 A–E
- [body-signals](body-signals/SKILL.md): 자세·호흡·홍조·체온·손동작
- [acting-physical](acting-physical/SKILL.md): 연기 신체 기술(Laban Effort, Chekhov 심리적 제스처)

원칙: 감정 이름만 선언하지 말고 신체 신호로 번역해 선언한다. 강도는 단계로.
한계: 신체 신호는 감정의 증거가 아니라 표현 양식이다. 같은 신호가 다른 감정일 수 있다.

## 연결점

- Choreo: Effort = 물리 다이얼·이징(무게=exaggeration, 시간=속도 곡선, 흐름=궤적 곡률), 떨림=jitter, 자세=골격 각도, 호흡=흉곽 주기. 표정 상태는 샷 연속성 lint 대상.
- stillframe/canvaslint: 홍조·체온 변화는 팔레트 선언 변화로 번역한다. 팔레트 형식은 `[{name?, hex:"#RRGGBB", share, colorspace}]` 공통 스키마를 따른다.
- framecheck: 홍조 등 팔레트 변화는 생성 후 검출 대상이다.
- 판정 결과는 공통 `verdict/1` 스키마를 쓴다: `{schema, tool, passed, lint:[{rule, ok, severity, detail, line?}], errors, warnings}`. severity는 SARIF 2.1.0의 `error|warning|note|none`만 쓴다(`warn` 금지).

## License

PolyForm Noncommercial License 1.0.0. Noncommercial use only.
Commercial use is permitted only with a K-Prompt purchase receipt and prior written permission from the copyright holder.
상업 이용은 k-prompt 구매 영수증이 있고 저작권자 서면 허가를 받은 경우에만 가능하다. See [LICENSE](LICENSE).
