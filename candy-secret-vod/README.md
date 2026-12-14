# 청담캔디언니 5기 시크릿 VOD

정적 페이지입니다. 빌드 과정 없이 그대로 배포됩니다.

## 배포
1. vercel.com → Add New → Project → 이 폴더를 끌어다 놓기 (또는 `npx vercel --prod`)
2. Framework Preset: Other / Build Command: 비움 / Output Directory: 비움(루트)

## 공개 일정 (한국 시간, 자동)
- 1·2편: 12월 14일(월) 공개
- 3편: 12월 15일(화) 12:00
- 4편: 12월 16일(수) 12:00
- 종료: 12월 17일(목) 20:00 (카운트다운 종료 문구로 바뀜)

시각을 바꾸려면 index.html 맨 아래 `<script>`의 `open:` 값과 `END` 값을 고치면 됩니다.

## 카카오톡 미리보기 이미지
배포 후 index.html의 `<meta property="og:image" content="/og.jpg">`를
`https://배포된주소/og.jpg` 처럼 전체 주소로 바꿔 다시 배포하세요.
카톡은 전체 주소일 때 미리보기 이미지를 가장 확실하게 가져옵니다.
이미 공유한 링크의 미리보기가 안 바뀌면 카카오 개발자 사이트의 '공유 디버거'에서 캐시를 초기화하세요.
