# affectskill

감정을 동작·표정·체온 등 신체 표현으로 바꾸는 양식 모음. swordskill·danceskill과 같은 스킬 팩 구조로, 엔진이 아니라 어휘다.

- [facial-facs](facial-facs/SKILL.md): 표정 근육(FACS AU), 강도 A–E
- [body-signals](body-signals/SKILL.md): 자세·호흡·홍조·체온·손동작
- [acting-physical](acting-physical/SKILL.md): 연기 신체 기술(Laban Effort, Chekhov 심리적 제스처)
- [emotion-timeline](emotion-timeline/SKILL.md): 감정 연기 물리 분해, 3계층 프롬프트(전역 제어→샷 타임라인→연기 제어), 금지 조건, 대사 상태 전이

원칙: 감정 이름만 선언하지 말고 신체 신호로 번역해 선언한다. 강도는 단계로. 추상어는 지우고 초 단위 타임라인에 물리적 증거와 금지 조건(아직 아님)으로 쓴다. FACS는 보조, 자연어가 먼저다.
한계: 신체 신호는 감정의 증거가 아니라 표현 양식이다. 같은 신호가 다른 감정일 수 있다.

## 연결점

- Choreo: Effort = 물리 다이얼·이징(무게=exaggeration, 시간=속도 곡선, 흐름=궤적 곡률), 떨림=jitter, 자세=골격 각도, 호흡=흉곽 주기. 표정 상태는 샷 연속성 lint 대상.
- stillframe/canvaslint: 홍조·체온 변화는 팔레트 선언 변화로 번역한다. 팔레트 형식은 `[{name?, hex:"#RRGGBB", share, colorspace}]` 공통 스키마를 따른다.
- framecheck: 홍조 등 팔레트 변화는 생성 후 검출 대상이다.
- 판정 결과는 공통 `verdict/1` 스키마를 쓴다: `{schema, tool, passed, lint:[{rule, ok, severity, detail, line?}], errors, warnings}`. severity는 SARIF 2.1.0의 `error|warning|note|none`만 쓴다(`warn` 금지).

## 추적·컴파일·검수 경계 (2026-12-18 보강)

- FACS AU·강도는 choreo `prompt_compile`이 얼굴·신체 묘사로 번역한다. 매핑 없는 AU는 조용히 버리지 않고 `unsupported`에 기록한다.
- 공통: `trace/1` ID(`beat:>shot:>dsl:>frame:>check:`)로 단계 연결, `line`은 힌트일 뿐이다. 재현 메타데이터에는 모델·시드와 함께 스킬 팩 커밋 해시(`skill_packs: repo@<40자리 hex>`)를 기록하고 canvaslint가 검사한다.
- 선언→프롬프트 번역은 choreo `prompt_compile` 층이 맡고, 번역 손실은 `unsupported`로 기록한다. 생성 후 검수는 framecheck 프록시(팔레트·OCR·해상도·색상 마스크 접촉/관통/대형 점유)까지이며, 못 재는 구간은 `human_review`로 표시해 사람 눈이 메운다. 검출→재생성은 자동 루프가 아니라 결정 단계다.

## License

PolyForm Noncommercial License 1.0.0. Noncommercial use only.
Commercial use is permitted only with a K-Prompt purchase receipt and prior written permission from the copyright holder.
상업 이용은 k-prompt 구매 영수증이 있고 저작권자 서면 허가를 받은 경우에만 가능하다. See [LICENSE](LICENSE).
