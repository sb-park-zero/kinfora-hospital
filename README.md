# 킨포라 for Vet 홈페이지 (hospital.kinfora.ai)

빌드 과정이 없는 정적 홈페이지입니다. 이 저장소의 `main` 브랜치가 그대로 https://hospital.kinfora.ai 에 올라갑니다.
`main`에 커밋하면 GitHub Pages가 자동으로 배포하고, 보통 1~2분 뒤 사이트에 반영됩니다.

## 폴더 구성

| 위치 | 내용 |
|---|---|
| `index.html` 외 7개 | 한국어 페이지 (메인, about, evidence, faq, how-it-works, pricing, security, setup) |
| `en/` | 영어 페이지. 한국어와 파일 이름이 같습니다 (`faq.html` ↔ `en/faq.html`) |
| `assets/` | 이미지, 로고, 아이콘 |
| `assets/kx-ko/` | 한국어 페이지 폰 화면 그림 |
| `assets/kx/`, `assets/sx/` | 영어 페이지 폰 화면 그림 |
| `assets/app-en/` | 영어 작동 원리 페이지 앱 화면 |
| `CNAME` | 도메인 연결 파일. **지우거나 고치지 마세요** (사이트 주소가 끊깁니다) |
| `assets/email/` | 회사 메일 서명이 불러 쓰는 로고. **지우거나 이름을 바꾸지 마세요** |

## 고치는 방법

### 글자 고치기 (브라우저에서 바로)
1. 저장소에서 고칠 html 파일을 엽니다.
2. 오른쪽 위 연필 아이콘(Edit this file)을 누릅니다.
3. `Ctrl+F`로 바꿀 문장을 찾아 고칩니다.
4. 오른쪽 위 **Commit changes** → 무엇을 고쳤는지 한 줄 적고 → **Commit changes**.
5. 1~2분 뒤 사이트에서 확인합니다. 바로 안 보이면 `Ctrl+Shift+R`(강력 새로고침)을 누르세요.

### 이미지 바꾸기
- 같은 자리에 같은 이름으로 올리면 html을 고치지 않아도 됩니다.
- 이미지가 있는 폴더로 들어가 **Add file → Upload files** → 새 파일을 끌어다 놓고 → **Commit changes**.
- 크기(가로·세로 비율)가 원래와 다르면 화면이 어긋날 수 있으니 원본과 같은 비율로 만들어 주세요.
- 새 이름으로 올렸다면 html에서 `assets/파일이름`을 찾아 함께 바꿉니다.

### 여러 파일을 한꺼번에 고칠 때
[GitHub Desktop](https://desktop.github.com/)으로 저장소를 PC에 받아(Clone) 고친 뒤 Commit → Push 하면 편합니다.
html 파일은 VS Code 같은 편집기로 열면 됩니다. 파일을 더블클릭하면 브라우저에서 미리 볼 수 있습니다.

## 꼭 지켜 주세요

- **한국어와 영어는 따로 고칩니다.** 한국어 파일을 고쳤으면 `en/`의 같은 파일도 확인해 주세요.
- 각 html 맨 위 `<head>` 안의 **언어 자동 전환 스크립트**(`kf_lang`이 들어간 부분)는 지우지 마세요. 브라우저 언어에 따라 한국어/영어 페이지로 보내 주는 장치입니다.
- **상담 신청 폼**은 구글 Apps Script로 접수되어 vet@limpid.co.kr 로 메일이 갑니다. html 안의 `FORM_ENDPOINT` 주소와 폼 입력칸의 `name` 값은 바꾸지 마세요. 바꾸면 신청이 접수되지 않습니다.
- 글꼴은 Pretendard입니다.
- 링크 공유 때 뜨는 미리보기 이미지는 `assets/og-ko.png`(한국어), `assets/og-en.png`(영어)입니다.

## 되돌리기

잘못 올렸을 때는 파일을 열고 **History**에서 이전 내용을 확인해 그 내용으로 다시 고쳐 커밋하면 됩니다.
GitHub Desktop을 쓰면 History에서 해당 커밋을 오른쪽 클릭 → **Revert changes in commit**으로 한 번에 되돌릴 수 있습니다.

## 배포 확인

저장소 위쪽 **Actions** 탭의 `pages build and deployment`가 초록 체크면 배포가 끝난 것입니다. 빨간 X면 다시 커밋해 보거나 관리자에게 알려 주세요.

## 담당

- 저장소 소유: 박상범 (sb-park-zero)
- 도메인(DNS): 카페24, `hospital` CNAME → `sb-park-zero.github.io`
