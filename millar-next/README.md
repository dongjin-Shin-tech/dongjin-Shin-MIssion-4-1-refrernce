# Millar K-Cosmetic

Next.js(App Router) 기반 Millar 브랜드 사이트. 메인 랜딩 페이지와 스킨로션·퍼퓸 상세 페이지로 구성됩니다.

## 실행

```bash
npm install
npm run dev
```

- `/`: 랜딩 페이지
- `/products/skin-lotion`: 스킨로션 상세
- `/products/perfume`: 퍼퓸 상세

아이콘: `@phosphor-icons/react`.

**중요:** 현재 문의 양식은 UI 시연용입니다. 입력값은 전송·저장되지 않으며 실제 구매 문의 접수를 위해 API 또는 이메일 서비스를 연결해야 합니다. 후기 섹션에는 임의의 실사용자 후기를 만들지 않고 안내 문구를 표시합니다.

설계 기준: 디자인 1920px, 콘텐츠 최대 너비 1280px, 데스크톱 좌우 패딩 80px, 반응형 구현. 이미지는 원본 참고 이미지의 색과 레이아웃을 복제하지 않은 CSS 제품 렌더링입니다.

## 이 환경에서의 확인 내역

- `preview.html`을 Chromium Playwright에 주입하여 1920×1080, 768×1024, 390×844 기준 시각적 렌더링 점검 수행.
- 세 화면 모두 수평 오버플로 없음, 제품 카드 2개 및 문의 양식 표시 확인.
- 모바일 메뉴 열기와 데모 폼 상태 표시 확인.
- 이 실행 환경은 npm 레지스트리 및 GitHub 연결이 차단되어 Next.js 패키지 설치와 `npm run dev` / `npm run build` 실 실행은 **완료하지 못함**.
- Playwright 브라우저 직접 URL 접근도 차단되어 `page.set_content`로 로컬 정적 미리보기 점검을 수행함.
- `gpt-taste/ref1`, `ref2` 원본 폴더 파일은 이 실행 환경에 마운트되지 않아 직접 비교하지 못함. 프로젝트 대화에서 확인 가능한 레퍼런스 이미지 설명과 AGENTS.md를 토대로 독립적인 편집형 디자인 구성.
