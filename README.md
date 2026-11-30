# 투두 퀘스트 - 안드로이드 APK 만들기

컴퓨터에 아무것도 설치하지 않고, GitHub에서 자동으로 APK를 만들어요.

1. github.com 가입 후 새 저장소(Repository)를 만들어요. 공개 범위는 **Private** 추천이에요.
2. 이 폴더 안의 파일을 모두 업로드해요 (Add file > Upload files).
   - `.github` 폴더가 안 보이면 숨김 파일 표시를 켜세요 (맥: Cmd+Shift+.).
   - 그래도 안 되면 Add file > Create new file에서 파일 이름에 `.github/workflows/build-apk.yml`을 입력하고 내용을 붙여넣으세요.
3. 저장소의 Actions 탭 > Build APK > Run workflow를 눌러요. 5~10분 걸려요.
4. 끝나면 실행 결과 화면 맨 아래 Artifacts의 `todo-quest-apk`를 받아요. 압축을 풀면 `app-debug.apk`가 있어요.
5. APK를 폰으로 옮겨 설치해요. "출처를 알 수 없는 앱" 허용이 필요해요.
6. 처음 실행할 때 알림 권한을 허용해요. 알림이 늦으면 설정 > 앱 > 투두 퀘스트 > 배터리를 "제한 없음"으로 바꿔요.

## 앱 고치기
`www/index.html`을 GitHub에서 수정하고 저장(Commit)하면 자동으로 새 APK가 만들어져요.
같은 서명키를 쓰기 때문에 기존 앱 위에 그대로 덮어 설치돼요. 그래도 업데이트 전에는 앱 안의 💾 백업을 해 두세요.
