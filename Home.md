# 효율적이고 재밌는 스터디를 위한 가이드라인

[Source](https://www.youtube.com/watch?v=RMiN59x3uH0&list=PLB6lc7nQ1n4iS5p-IezFFgqP6YvAJy84U&index=1)

## 강좌 수강 방법 안내
### 강의 수강 및 코드 작성
1. **강의 시작 전에 반드시 {lecture-해당 강의 번호} branch에서 새로운 branch를 생성한 후 진행해주세요**(ex: `lecture-01`)
2. 새로 만드는 branch 네이밍 {닉네임-lec강의번호} (ex: `devkang-lec01`, `gape-lec03` 등)
3. 강의 수강 후에 이 이슈에 PR을 남겨주세요. reviewer는 @DevKang 을 제외한 수강생 전원입니다.

### 강의 수강 시 주의사항
해당 강의는 Flutter 버전1을 기준으로 작성되었습니다. 따라서 직접 코드를 작성하다보면 강의에서 작성한 코드가 동작하지 않는 경우가 많습니다.
특히, pubspec.yaml을 통해 라이브러리를 추가하는 경우 강의에서 사용된 버저닝을 따르면 대부분 성공하지 못합니다. 지금까지 경험한 바로는 아래와 같은 프로세스를 거치면 대부분 해결할 수 있었습니다.
1. 라이브러리를 추가할 때는 [pub.dev](https://pub.dev)에서 직접 라이브러리 검색 후 `null-safety` 태그가 붙은 버전을 사용합니다(prerelease라도 상관없습니다)
2. 라이브러리의 활용법이 다른 경우도 많습니다. 해당 강의 유튜브 댓글들을 보면 해결 방법을 찾은 사람들이 올린 댓글을 참조하시면 좋습니다.

하지만 제일 우선적으로는 

**간단한 질문은 슬랙에 쓰레드로**
**복잡한 질문은 [Discourse](https://forum.idevkang.io)로 올려서 다른 분들이 도움받을 수 있도록 해주세요 :)

## 커뮤니케이션 채널
[Gather](https://gather.town/app/YSeaauQla97IJh2G/oomool-creative)

[Discourse](https://forum.idevkang.io)
