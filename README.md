# nagun7908.github.io

## 소개
이것은 GitHub Pages를 이용한 개인 웹사이트입니다.

## GitHub Pages 사용 가이드

### 1. 기본 설정
- 이 저장소의 이름은 `사용자명.github.io` 형식이어야 합니다
- 저장소가 public으로 설정되어 있어야 합니다
- GitHub에서 자동으로 `https://nagun7908.github.io` 주소로 웹사이트가 배포됩니다

### 2. 파일 구조
```
nagun7908.github.io/
├── index.html      # 메인 페이지 (필수)
├── README.md       # 저장소 설명
├── css/            # 스타일시트 폴더 (선택)
├── js/             # 자바스크립트 폴더 (선택)
└── images/         # 이미지 폴더 (선택)
```

### 3. 웹사이트 수정 방법

#### 방법 1: GitHub 웹 인터페이스
1. GitHub 저장소 페이지에서 파일 클릭
2. 연필 아이콘(Edit) 클릭
3. 내용 수정 후 "Commit changes" 클릭
4. 몇 분 후 변경사항이 웹사이트에 반영됩니다

#### 방법 2: Git 명령어 사용
```bash
# 저장소 클론
git clone https://github.com/nagun7908/nagun7908.github.io.git
cd nagun7908.github.io

# 파일 수정 후
git add .
git commit -m "웹사이트 업데이트"
git push origin main
```

### 4. HTML 파일 작성 예시

**index.html** 기본 템플릿:
```html
<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>내 웹사이트</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            max-width: 800px;
            margin: 0 auto;
            padding: 20px;
        }
    </style>
</head>
<body>
    <h1>환영합니다</h1>
    <p>이것은 제 개인 웹사이트입니다.</p>
</body>
</html>
```

### 5. Jekyll 사용하기 (선택사항)

GitHub Pages는 Jekyll을 지원합니다. Jekyll을 사용하면 더 쉽게 블로그를 만들 수 있습니다.

**_config.yml** 파일 생성:
```yaml
title: 내 블로그
description: GitHub Pages로 만든 블로그
theme: minima
```

### 6. 유용한 팁

- **커스텀 도메인**: Settings > Pages에서 자신의 도메인을 연결할 수 있습니다
- **HTTPS**: GitHub Pages는 자동으로 HTTPS를 지원합니다
- **배포 시간**: 변경사항이 반영되기까지 1-10분 정도 걸립니다
- **404 페이지**: `404.html` 파일을 만들어 커스텀 에러 페이지를 만들 수 있습니다

### 7. 참고 자료
- [GitHub Pages 공식 문서](https://docs.github.com/ko/pages)
- [Jekyll 공식 사이트](https://jekyllrb.com/)
- [HTML/CSS 튜토리얼](https://www.w3schools.com/)

## 라이센스
이 프로젝트는 자유롭게 사용하실 수 있습니다.
