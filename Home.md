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

[LinkedList의 Unit Test](https://github.com/wonbi92/ios-calculator-app/wiki/%F0%9F%9A%80-%ED%8A%B8%EB%9F%AC%EB%B8%94-%EC%8A%88%ED%8C%85#-linkedlist%EC%9D%98-unit-test)

[NumberFormatter의 적용](https://github.com/wonbi92/ios-calculator-app/wiki/%F0%9F%9A%80-%ED%8A%B8%EB%9F%AC%EB%B8%94-%EC%8A%88%ED%8C%85#-numberformatter%EC%9D%98-%EC%A0%81%EC%9A%A9)

[병합 시 테스트 파일 병합에 대한 고민](https://github.com/wonbi92/ios-calculator-app/wiki/%F0%9F%9A%80-%ED%8A%B8%EB%9F%AC%EB%B8%94-%EC%8A%88%ED%8C%85#-%EB%B3%91%ED%95%A9-%EC%8B%9C-%ED%85%8C%EC%8A%A4%ED%8A%B8-%ED%8C%8C%EC%9D%BC-%EB%B3%91%ED%95%A9%EC%97%90-%EB%8C%80%ED%95%9C-%EA%B3%A0%EB%AF%BC)

[제시된 UML에 포함되지 않았던 View Controller 병합의 어려움](https://github.com/wonbi92/ios-calculator-app/wiki/%F0%9F%9A%80-%ED%8A%B8%EB%9F%AC%EB%B8%94-%EC%8A%88%ED%8C%85#-%EC%A0%9C%EC%8B%9C%EB%90%9C-uml%EC%97%90-%ED%8F%AC%ED%95%A8%EB%90%98%EC%A7%80-%EC%95%8A%EC%95%98%EB%8D%98-view-controller-%EB%B3%91%ED%95%A9%EC%9D%98-%EC%96%B4%EB%A0%A4%EC%9B%80)

# 🏃🏻 기술적 도전
[단방향 연결 리스트(Linked List) 사용](https://github.com/wonbi92/ios-calculator-app/wiki/%F0%9F%8F%83%F0%9F%8F%BB-%EA%B8%B0%EC%88%A0%EC%A0%81-%EB%8F%84%EC%A0%84#%EF%B8%8F-%EB%8B%A8%EB%B0%A9%ED%96%A5-%EC%97%B0%EA%B2%B0-%EB%A6%AC%EC%8A%A4%ED%8A%B8linked-list-%EC%82%AC%EC%9A%A9)

[제네릭의 사용](https://github.com/wonbi92/ios-calculator-app/wiki/%F0%9F%8F%83%F0%9F%8F%BB-%EA%B8%B0%EC%88%A0%EC%A0%81-%EB%8F%84%EC%A0%84#%EF%B8%8F-%EC%A0%9C%EB%84%A4%EB%A6%AD%EC%9D%98-%EC%82%AC%EC%9A%A9)
    
[TDD](https://github.com/wonbi92/ios-calculator-app/wiki/%F0%9F%8F%83%F0%9F%8F%BB-%EA%B8%B0%EC%88%A0%EC%A0%81-%EB%8F%84%EC%A0%84#%EF%B8%8F-tdd)