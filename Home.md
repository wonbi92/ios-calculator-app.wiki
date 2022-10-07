# 🤙 Ground Rule

## 🧑‍🤝‍🧑 Rules
매일 9시 시작

## ⏰ 스크럼
- 당일 컨디션 공유, 특이사항
- 오늘 할일 공유
- 매일 정리하자!

## 📝 Commit convention (Karma Style)
> feat: 새로운 기능 추가<br>
fix: 버그 수정<br>
docs: 문서 수정<br>
refactor: 코드 리팩토링<br>
style: 코드 포맷팅 (코드 변경이 없는 경우)<br>
test: 테스트 코드 작성<br>
chore: 소스 코드를 건들지 않는 작업(빌드 업무 수정)<br>
merge: 메서드 혹은 타입 이름 from 사용자
>

# ⛓ 브랜치 전략
<image width = 900px, src = "https://i.imgur.com/HcWqpf8.png">

- 이번 프로젝트는 각자 구현한 코드를 하나의 프로젝트로 병합하는 과정이 필요했기 때문에 병합 전, Github Flow를 기반으로 아래와 같은 브랜치 전략을 따르도록 설계하였습니다.
  - 메인 브랜치 `calculatorII-main`를 생성하여 해당 브랜치의 log를 각자의 로컬로 받아와 한명씩 메서드 혹은 타입 단위로 병합 작업을 진행합니다.
  - 작업 후, 개인 브랜치의 원격 저장소(`Ash`와 `Wonbi`)로 push합니다.
  - 깃허브에서 메인 브랜치에 PR을 보낸 후 이를 merge합니다.
  - 이후 다음 사람은 병합 작업을 위해서 개인 브랜치에 메인 브랜치를 merge 합니다.

# 📝 일일 스크럼
[일일 스크럼](https://github.com/wonbi92/ios-calculator-app/wiki/%F0%9F%93%9D-%EC%9D%BC%EC%9D%BC-%EC%8A%A4%ED%81%AC%EB%9F%BC)

# 🚀 트러블 슈팅

# 🏃🏻 기술적 도전