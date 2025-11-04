# Mission Apps - GitHub Pages

개인정보처리방침 및 앱 정보 페이지

## 📁 파일 구조

```
github_pages/
├── index.html                          # 메인 페이지 (자동 리다이렉트)
├── privacy-policy.html                 # 개인정보처리방침 - Mission 100 (한국어)
├── privacy-policy-en.html              # Privacy Policy - Mission 100 (English)
├── privacy-policy-universal.html       # 개인정보처리방침 - 모든 Mission Apps (한국어) ⭐ 권장
├── privacy-policy-universal-en.html    # Privacy Policy - All Mission Apps (English) ⭐ 권장
└── README.md                           # 이 파일
```

## ⭐ 권장 설정 (모든 앱에 하나의 URL 사용)

**추천 저장소 이름**: `mission-apps-privacy` 또는 `mission-100-apps`

**사용할 파일**: `privacy-policy-universal.html`

**장점**:
- ✅ 8개 모든 앱에 동일한 URL 사용 가능
- ✅ 한 번만 설정하면 끝
- ✅ 모든 앱이 명시되어 있어 전문적
- ✅ 나중에 앱 추가 시 페이지만 수정하면 됨

**URL 예시**:
```
https://khy0425.github.io/mission-apps-privacy/privacy-policy-universal.html
```

모든 앱의 Play Console에 이 URL 하나를 입력!

---

## 🚀 GitHub Pages 설정 방법

### 1. GitHub 저장소 생성
1. GitHub에 로그인
2. New Repository 클릭
3. Repository name: `mission-apps-privacy` ⭐ 권장 (또는 `misson-100`)
4. Public 선택
5. Create repository 클릭

### 2. 파일 업로드
```bash
# 현재 디렉토리로 이동
cd E:\Projects\mission_apps\github_pages

# Git 초기화
git init

# 파일 추가
git add .

# 커밋
git commit -m "Add privacy policy pages"

# GitHub 저장소와 연결 (YOUR_USERNAME을 실제 사용자명으로 변경)
git remote add origin https://github.com/khy0425/misson-100.git

# GitHub에 푸시
git branch -M main
git push -u origin main
```

### 3. GitHub Pages 활성화
1. GitHub 저장소 페이지로 이동
2. Settings 탭 클릭
3. 왼쪽 메뉴에서 "Pages" 클릭
4. Source: "Deploy from a branch" 선택
5. Branch: "main" 선택, 폴더: "/ (root)" 선택
6. Save 클릭

### 4. URL 확인
약 1-2분 후 다음 URL에서 확인 가능:

**권장 URL (모든 앱 공통)**:
- https://khy0425.github.io/mission-apps-privacy/privacy-policy-universal.html ⭐

**개별 앱용 URL**:
- https://khy0425.github.io/misson-100/privacy-policy.html

## ✅ Play Console 업데이트 (모든 8개 앱에 적용)

GitHub Pages 활성화 후:
1. Play Console 접속
2. 각 앱 선택 (Mission Pushup 100, Squat 100, 등)
3. 스토어 설정 > 기본 스토어 등록정보
4. 개인정보처리방침 URL 입력:
   ```
   https://khy0425.github.io/mission-apps-privacy/privacy-policy-universal.html
   ```
5. 저장 및 변경사항 제출
6. **8개 모든 앱에 동일한 URL 사용!**

### Play Console에서 설정할 앱 목록:
- ✅ Mission Pushup 100 (com.reaf.misson100)
- ✅ Mission Squat 100 (com.reaf.squat100)
- ✅ Mission Plank 100 (com.reaf.plank100)
- ✅ Mission Burpee 100 (com.reaf.burpee100)
- ✅ Mission Pullup 100 (com.reaf.pullup100)
- ✅ Mission Lunge 100 (com.reaf.lunge100)
- ✅ Mission Situp 100 (com.reaf.situp100)
- ✅ Mission Jumping Jack 100 (com.reaf.jumpingjack100)

## 🔄 향후 앱 추가 시

**범용 버전 사용 시 (권장)**:
- ✅ 새 앱 추가 시 `privacy-policy-universal.html` 파일만 수정
- ✅ 앱 목록에 새 앱 이름 추가
- ✅ 모든 앱이 동일한 URL 계속 사용
- ✅ 별도 저장소나 파일 생성 불필요!

**개별 페이지 필요 시**:
```
mission-apps-privacy/
├── privacy-policy-universal.html   # 모든 앱 공통 (권장)
├── pushup/
│   └── privacy-policy.html        # Pushup 전용
├── squat/
│   └── privacy-policy.html        # Squat 전용
└── ...
```

## 📝 참고사항

### 필수 요구사항
- ✅ 개인정보처리방침은 앱 출시 전 반드시 필요
- ✅ Play Store 심사 시 404 오류가 나면 거부됨
- ✅ URL은 항상 활성 상태여야 함 (GitHub Pages는 안정적)
- ✅ HTTPS 필수 (GitHub Pages는 자동 제공)

### 장점
- 💰 완전 무료 (GitHub Pages)
- 🚀 빠른 로딩
- 🌍 전 세계 어디서나 접근 가능
- 📱 모바일 친화적
- 🔒 HTTPS 보안
- 🎨 언어 전환 기능 (한국어/English)

### 업데이트 방법
1. GitHub 저장소에서 파일 수정
2. 변경사항 커밋 및 푸시
3. 1-2분 후 자동 반영
4. Play Console에서 URL 변경 불필요 (동일 URL 유지)
