# 🚀 GitHub 가입부터 게임 업로드 완전 가이드

## 📝 1단계: GitHub 가입하기

### 1.1 GitHub 웹사이트 접속
1. 브라우저에서 [github.com](https://github.com) 접속
2. 우측 상단의 **"Sign up"** 버튼 클릭

### 1.2 계정 정보 입력
- **Username**: `[your-username]` (예: `jia-banana-game`)
- **Email**: 본인 이메일 주소
- **Password**: 안전한 비밀번호 설정
- **Verify your account**: 이메일 인증 완료

### 1.3 프로필 설정
- **Full name**: 이지아
- **Bio**: "바나나 치킨 사냥 게임 개발자 🍌"
- **Location**: 한국
- **Website**: (선택사항)

---

## 🗂️ 2단계: 새 저장소 만들기

### 2.1 저장소 생성
1. GitHub 메인 페이지에서 **"New"** 버튼 클릭
2. **Repository name**: `banana-chicken-game`
3. **Description**: "마을 주민 바나나의 평화로운 치킨 사냥 게임 🍌"
4. **Public** 선택 (무료)
5. **"Add a README file"** 체크 ✅
6. **"Create repository"** 클릭

### 2.2 저장소 설정
- **Repository name**: `banana-chicken-game`
- **Description**: 마을 주민 바나나의 평화로운 치킨 사냥 게임 🍌
- **Visibility**: Public
- **License**: MIT License

---

## 📁 3단계: 게임 파일 업로드하기

### 3.1 파일 준비
다음 파일들을 준비해주세요:
- `index.html` (메인 게임 파일)
- `README.md` (게임 설명)
- `.github/workflows/deploy.yml` (자동 배포 설정)

### 3.2 파일 업로드 방법

#### 방법 A: 웹에서 직접 업로드 (추천!)
1. 저장소 페이지에서 **"Add file"** → **"Upload files"** 클릭
2. 게임 파일들을 드래그 앤 드롭
3. **"Commit changes"** 클릭

#### 방법 B: Git 명령어 사용 (고급)
```bash
# 로컬에서 Git 설정
git init
git add .
git commit -m "첫 번째 게임 업로드"
git branch -M main
git remote add origin https://github.com/[your-username]/banana-chicken-game.git
git push -u origin main
```

---

## ⚙️ 4단계: GitHub Pages 설정

### 4.1 Pages 설정
1. 저장소 페이지에서 **"Settings"** 탭 클릭
2. 좌측 메뉴에서 **"Pages"** 클릭
3. **Source** 섹션에서:
   - **Deploy from a branch** 선택
   - **Branch**: `gh-pages` 선택
   - **Folder**: `/ (root)` 선택
4. **"Save"** 클릭

### 4.2 자동 배포 확인
- **Actions** 탭에서 배포 진행상황 확인
- 배포 완료까지 2-3분 소요

---

## 🌐 5단계: 게임 공개하기

### 5.1 게임 URL 확인
- 배포 완료 후: `https://[your-username].github.io/banana-chicken-game`
- 예시: `https://jia-banana-game.github.io/banana-chicken-game`

### 5.2 공유하기
- **카카오톡**: 게임 링크 공유
- **인스타그램**: 게임 스크린샷 + 링크
- **블로그**: 게임 소개글 작성

---

## 🎮 6단계: 게임 테스트하기

### 6.1 기능 테스트
- [ ] 게임이 정상적으로 로드되는가?
- [ ] 키보드 조작이 잘 되는가?
- [ ] 사운드가 나오는가?
- [ ] 점수 시스템이 작동하는가?

### 6.2 모바일 테스트
- [ ] 모바일에서도 잘 보이는가?
- [ ] 터치 조작이 가능한가?

---

## 🔧 문제 해결

### "페이지가 안 나와요"
1. **Settings** → **Pages**에서 배포 상태 확인
2. **Actions** 탭에서 오류 메시지 확인
3. 파일명이 `index.html`인지 확인

### "게임이 안 실행돼요"
1. 브라우저 개발자 도구(F12)에서 오류 확인
2. 파일 경로가 올바른지 확인
3. JavaScript 코드에 오류가 없는지 확인

### "사운드가 안 나와요"
1. 브라우저에서 사이트 권한 허용
2. 볼륨이 켜져 있는지 확인
3. 다른 브라우저에서 테스트

---

## 📊 성공 체크리스트

- [ ] GitHub 계정 생성 완료
- [ ] 저장소 생성 완료
- [ ] 게임 파일 업로드 완료
- [ ] GitHub Pages 설정 완료
- [ ] 자동 배포 작동 확인
- [ ] 게임 URL 접속 가능
- [ ] 게임 플레이 테스트 완료
- [ ] 친구들에게 공유 완료

---

## 🎉 완료!

축하합니다! 이제 전 세계 사람들이 당신의 게임을 플레이할 수 있습니다! 🌍🎮

**게임 URL**: `https://[your-username].github.io/banana-chicken-game`

---

## 📞 도움이 필요하시면

- **GitHub 도움말**: [help.github.com](https://help.github.com)
- **GitHub Pages 가이드**: [pages.github.com](https://pages.github.com)
- **게임 개발 질문**: 언제든지 찌낀이에게 물어보세요! 🤖 