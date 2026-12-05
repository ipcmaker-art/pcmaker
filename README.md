# 피씨메이커 (PCMAKER) 소개 페이지 · 영업용 데모

피씨메이커 공식 소개 페이지와 영업용 데모 3종. 정적 파일만으로 동작하며 GitHub Pages에 배포됩니다.

- 배포 주소: https://ipcmaker-art.github.io/pcmaker/
- 소개 페이지: `index.html`
- 데모: `demo-work-photo.html` · `demo-receipt.html` · `demo-erp.html`

## 데모 원칙

- 모든 데모는 **가상 고객사 `한국설비유지보수(주)`** 와 가상 지점(수성점·달서점·북구점·동구점), 가상 직원으로 채워져 있습니다.
- 실제 NAS API, 구글 시트, 실제 상호·데이터를 참조하거나 호출하지 않습니다.
- 데이터는 브라우저 `localStorage`에만 저장되며 서버로 전송되지 않습니다.
- 각 데모 상단의 **[데모 데이터 초기화]** 로 언제든 처음 상태로 되돌릴 수 있습니다.
- 업로드한 사진은 브라우저 안에서 캔버스로 축소되어 표시만 됩니다.

## 배포

GitHub Pages(브랜치 `main`, 경로 `/`)로 배포합니다. 별도 빌드 없이 저장소 루트를 그대로 올리면 됩니다.

## 폴더

- `assets/hero.png` — 히어로 일러스트
- `assets/demo/work-*.jpg` — 데모용 가상 현장 사진(생성 이미지)
- `assets/vendor/xlsx.full.min.js` — 영수증 데모의 엑셀(.xlsx) 내보내기용 SheetJS (엑셀 버튼을 누를 때만 불러옴)
