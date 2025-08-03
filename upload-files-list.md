# 📁 GitHub 업로드 파일 목록

## 🎮 메인 게임 파일
- `index.html` - 바나나 치킨 사냥 게임 (메인 파일)

## 📝 설명 파일들
- `README.md` - 게임 소개 및 조작법
- `github-setup-guide.md` - GitHub 설정 가이드

## ⚙️ 자동 배포 설정
- `.github/workflows/deploy.yml` - GitHub Pages 자동 배포

## 📋 업로드 순서

### 1단계: 메인 파일 업로드
1. GitHub 저장소 페이지에서 **"Add file"** → **"Upload files"** 클릭
2. `index.html` 파일을 드래그 앤 드롭
3. **"Commit changes"** 클릭

### 2단계: README 파일 업로드
1. 다시 **"Add file"** → **"Upload files"** 클릭
2. `README.md` 파일을 드래그 앤 드롭
3. **"Commit changes"** 클릭

### 3단계: 자동 배포 설정
1. **"Add file"** → **"Create new file"** 클릭
2. 파일명: `.github/workflows/deploy.yml`
3. 내용을 복사해서 붙여넣기
4. **"Commit new file"** 클릭

---

## 🎯 완료 후 확인사항

### GitHub Pages 설정
1. 저장소 페이지에서 **"Settings"** 탭 클릭
2. 좌측 메뉴에서 **"Pages"** 클릭
3. **Source** 섹션에서:
   - **Deploy from a branch** 선택
   - **Branch**: `gh-pages` 선택
   - **Folder**: `/ (root)` 선택
4. **"Save"** 클릭

### 게임 URL 확인
- 배포 완료 후: `https://jia1207.github.io/jjikin`
- 배포까지 2-3분 소요

---

## 🎉 성공 체크리스트
- [ ] index.html 업로드 완료
- [ ] README.md 업로드 완료
- [ ] deploy.yml 업로드 완료
- [ ] GitHub Pages 설정 완료
- [ ] 게임 URL 접속 가능
- [ ] 게임 플레이 테스트 완료 