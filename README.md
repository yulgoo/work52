# 52시간 근무 관리

주 52시간 근무시간을 기록하고 남은 시간을 보여주는 개인용 웹앱입니다.

- 로그인하지 않으면 기록은 사용하는 브라우저에만 저장됩니다.
- Google로 로그인하면 Firebase(Firestore)에 본인 계정 기록으로 저장되어 폰과 PC에서 같은 기록을 봅니다.
- `firestore.rules`는 Firebase 콘솔의 Firestore 규칙에 붙여 넣어 사용합니다.
