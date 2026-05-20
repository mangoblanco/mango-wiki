# mangoblanco/mango-wiki 퍼블리시

- **사이트:** https://mangoblanco.github.io/mango-wiki/
- **`baseUrl`:** `quartz.config.ts` 에 `mangoblanco.github.io/mango-wiki` 반영됨.

## 1) GitHub에서 빈 저장소 만들기

1. https://github.com/new
2. Owner: **mangoblanco**, Repository name: **mango-wiki**
3. **Public**
4. **Add a README / .gitignore / license 는 체크하지 않기** (빈 저장소가 푸시가 쉬움)
5. Create repository

## 2) 로컬에서 푸시 (한 줄 요약)

PowerShell 또는 CMD에서 (`C:\Users\마케팅\quartz`):

```bat
cd /d C:\Users\마케팅\quartz
git remote rename origin upstream
git remote add origin https://github.com/mangoblanco/mango-wiki.git
git add -A
git commit -m "Quartz 4.5.2 + mango vault, GitHub Pages"
git push -u origin v4
```

이미 `origin`이 `mango-wiki`로 잡혀 있으면 `git remote rename` / `add` 단계는 건너뛰고 `git push -u origin v4` 만.

## 3) GitHub Pages 켜기

1. https://github.com/mangoblanco/mango-wiki/settings/pages
2. **Build and deployment → Source:** `GitHub Actions`
3. **Actions** 탭에서 `Deploy Quartz to GitHub Pages` 워크플로가 초록 불 나올 때까지 대기
4. 같은 설정 페이지 상단에 **site 주소** 표시 (보통 위 URL)

## 4) 업스트림 Quartz와 동기화하고 싶을 때

```bat
git fetch upstream
git merge upstream/v4
```

(충돌 나면 `quartz.config.ts` 등 로컬 설정 우선 정리.)
