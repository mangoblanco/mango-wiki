# mango 금고 ↔ Quartz + GitHub Pages

## 경로

| 항목 | 경로 |
|------|------|
| Obsidian vault (mango) | `C:\Users\마케팅\OneDrive\0.old\Desktop\obsidian\mango` |
| Quartz | `C:\Users\마케팅\quartz` |
| `content` 연결 | Windows **디렉터리 junction** (`content` → 위 mango 폴더) |

커맨드로 다시 만들려면 (기존 `content` 폴더 삭제 후):

```bat
rmdir C:\Users\마케팅\quartz\content
mklink /J C:\Users\마케팅\quartz\content C:\Users\마케팅\OneDrive\0.old\Desktop\obsidian\mango
```

(`npx quartz create`의 Symlink 대신 **관리자 없이** 쓰기 쉬운 **`mklink /J`** 를 사용함.)

## 로컬 미리보기

```bat
cd /d C:\Users\마케팅\quartz
npx quartz build --serve
```

브라우저에 표시된 주소(보통 `http://localhost:8080`)로 확인. 종료는 터미널에서 `Ctrl+C`.

- 한 번만 빌드: `npx quartz build` → 출력은 `public\`

## 설정 수정 (배포 전 필수)

1. `quartz.config.ts` 의 **`baseUrl`**
   - 사용자 사이트가 `https://USERNAME.github.io/REPONAME/` 이면  
     `baseUrl: "USERNAME.github.io/REPONAME"` 로 수정 (프로젝트 Pages).
   - 사용자/조직 루트 사이트 `https://USERNAME.github.io/` 이면  
     `baseUrl: "USERNAME.github.io"` (저장소 이름은 보통 `USERNAME.github.io`).
2. 이미 반영된 항목: `pageTitle: "mango"`, `locale: "ko-KR"`, Plausible 제거(`analytics: null`), `.trash` 무시.

금고 루트에 **`index.md`** 를 두어 Quartz 홈 페이지로 쓰도록 추가함.

## GitHub 새 저장소 + Pages

1. **GitHub에서** 새 저장소 생성 (예: `mango-quartz`). README/ .gitignore 추가 여부는 아무거나.
2. 로컬 Quartz는 원래 `jackyzha0/quartz` 클론이므로 원격을 바꿉니다:

   ```bat
   cd /d C:\Users\마케팅\quartz
   git remote rename origin upstream
   git remote add origin https://github.com/당신아이디/새저장소이름.git
   ```

3. **중요:** junction으로 `content`가 금고를 가리키므로, `git add content` 시 금고 안의 마크다운이 저장소에 포함됩니다 (`.obsidian` 등은 `.gitignore`로 제외). 첫 푸시 전 확인:

   ```bat
   git status
   git add -A
   git commit -m "Quartz + mango vault content"
   git push -u origin v4
   ```

   (또는 기본 브랜치를 `main`으로 바꾼 뒤 `main`에 푸시.)

4. GitHub 저장소 **Settings → Pages**:
   - **Source**: GitHub Actions.
5. 워크플로 `.github/workflows/deploy-github-pages.yaml` 이 `main`/`v4` 푸시 시 빌드·배포함. Actions 탭에서 성공 여부 확인.
6. 몇 분 후 `https://USERNAME.github.io/REPONAME/` 접속 (캐시로 늦게 보일 수 있음).

## 참고

- `npx quartz create`에서 막혔던 **Symlink**는 Windows에서 권한/개발자 모드 이슈가 많습니다. **`mklink /J`** 로 동일하게 “기존 폴더를 content로 연결”할 수 있습니다.
- 날짜 경고(`isn't yet tracked by git`)는 Vault 파일이 Quartz 레포에 아직 커밋되지 않을 때 뜹니다. 푸시 후 재빌드하면 완화됩니다.
