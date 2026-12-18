# Facial FACS

출처: Ekman & Friesen, Facial Action Coding System (1978). FACS는 감정이 아니라 얼굴 움직임 자체를 Action Unit(AU)으로 기술한다. 강도 A(흔적)~E(최대) 5단계.

## 감정별 AU 조합 (전형 패턴)
- 기쁨: AU6(볼 올리기)+AU12(입꼬리 당기기). 눈까지 닿는 미소
- 놀람: AU1+AU2(눈썹 올리기)+AU5(눈 크게)+AU26(턱 떨어짐)
- 슬픔: AU1+AU4(눈썹 가운데 올리고 모으기)+AU15(입꼬리 내리기)
- 분노: AU4+AU5+AU7(눈꺼풀 긴장)+AU23(입술 조이기)
- 혐오: AU9(코 찡그리기)+AU10/AU15
- 공포: AU1+AU2+AU4+AU5+AU20(입술 가로 당기기)
- 경멸: 한쪽 AU12/AU14 비대칭

## 사용
선언 예: `expression joy intensity=C au=[6,12]`
Choreo 연결: 개체 표정 상태로 선언, 샷 연속성 lint 대상. 강도 급변은 전환 이벤트로.
주의: AU 조합은 전형일 뿐 감정 판독이 아니다.
