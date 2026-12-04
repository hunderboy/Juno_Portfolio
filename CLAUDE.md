# CLAUDE.md — juno-portfolio

Juno(이성훈)의 개인 포트폴리오 사이트. 한 페이지(single page) 구성이고 한국어/영어를 지원한다.

- 배포: Vercel (`main` push → 자동 배포) — https://juno-portfolio-three.vercel.app/
- 저장소: `git@github.com:hunderboy/Juno_Portfolio.git`
- 사이트 주인: Flutter(주력) · Android 개발자, 2019년~. 사이트 내용은 이력서(`public/resume/resume-juno-ko.pdf`)와 항상 일치해야 한다.

## 명령어

패키지 매니저는 **pnpm**이다 (`pnpm-lock.yaml`). README에는 npm 예시가 남아 있지만 pnpm을 쓴다.

```bash
pnpm install
pnpm dev     # next dev --turbopack, http://localhost:3000
pnpm build   # next build --turbopack — 수정 후 반드시 통과 확인
pnpm lint    # eslint (next/core-web-vitals + next/typescript)
```

테스트 코드는 없다. 검증 방법은 `pnpm build`와 `pnpm lint` 통과, 그리고 `/`(ko)와 `/en` 화면 확인이다.

## 기술 스택

- Next.js 15.5 (App Router, Turbopack) · React 19 · TypeScript (strict)
- next-intl 4: 다국어(`ko` 기본, `en`)
- Tailwind CSS v4 (`src/app/globals.css`, 별도 tailwind.config 없음) · tw-animate-css
- shadcn/ui (new-york 스타일, Radix 기반) + Magic UI / Aceternity 레지스트리 컴포넌트
- motion (Framer Motion), embla-carousel, next-themes (다크 모드), dayjs, ts-pattern
- 아이콘: lucide-react, react-icons, `public/icons/*.svg` (기술 스택 로고)
- @vercel/analytics

## 디렉터리 구조

```
src/
├── app/
│   ├── layout.tsx            # 루트: children만 반환
│   ├── page.tsx              # '/' → '/ko' redirect
│   └── [locale]/
│       ├── layout.tsx        # html/body, Provider(Theme → Intl → Sidebar), 사이드바·도크·SEO 메타
│       └── page.tsx          # 섹션 조립 (Hero → Career → Project → Activity → Experience)
├── feature/portfolio/ui/     # 포트폴리오 섹션 컴포넌트 (도메인 UI는 여기에)
├── components/
│   ├── ui/                   # shadcn / magicui / aceternity 컴포넌트 (생성 코드, 가급적 직접 수정 금지)
│   └── *.tsx                 # 공용 위젯: bottom-dock(이력서 다운로드), LocaleSwitcher, scroll-to-top, stack-chip
├── shared/ui/app-sidebar.tsx # 좌측 사이드바 (섹션 내비게이션)
├── hooks/                    # use-major-section-id(현재 섹션 추적), use-mobile, use-scroll-position
├── i18n/                     # next-intl 설정 (routing, request, navigation, types)
├── lib/                      # utils(cn), dayUtils
└── middleware.ts             # next-intl 로케일 미들웨어
public/
├── i18n/messages/{ko,en}.json  # ★ 모든 화면 텍스트
├── images/{company,project,intro}/
├── icons/                    # 기술 스택 아이콘
└── resume/resume-juno-ko.pdf
```

경로 별칭: `@/*` → `src/*`, `@/public/*` → `public/*`

## 콘텐츠 구조 (가장 자주 수정하는 부분)

콘텐츠가 **두 곳에 나뉘어 있다.** 수정할 때는 두 곳을 함께 확인한다.

1. **텍스트**: `public/i18n/messages/ko.json`, `en.json`
   - 최상위 키: `seo`, `footer`, `hero`, `Career`, `Project`, `Activity`, `Achievements`, `Experience`
   - `Experience`는 `연도 → 분기(1Q~4Q) → { title, details, extra1~3 }` 구조
2. **메타데이터**: 각 섹션 컴포넌트 안의 배열에 하드코딩되어 있다
   - `career-section.tsx`: role, period, links, thumbnail
   - `project-section.tsx`, `activity-section.tsx`: 링크, 이미지
   - `experience-section.tsx`의 `DATA` 배열: 어떤 연도·분기를 보여줄지. **JSON에 키를 추가해도 이 배열에 넣지 않으면 화면에 나오지 않는다**
   - `tech-stack-card.tsx`의 `groups`: 기술 스택 목록

### 콘텐츠 수정 규칙

- `ko.json`과 `en.json`의 키 구조는 항상 같아야 한다. 한쪽만 수정하지 않는다.
  타입은 `ko.json`에서 추론되므로(`src/i18n/types.ts`), 키가 빠지면 빌드나 런타임에서 깨진다.
- 경력, 기간, 역할, 수치는 이력서 PDF와 일치시킨다. 근거 없는 수치는 만들지 않는다.
- 이미지 파일명은 영어 snake_case로 한다 (예: `quickarchive_project.png`).
- 새 분기 Experience를 추가할 때: 두 JSON에 키 추가 → `experience-section.tsx`의 `DATA`에 항목 추가 → 빌드로 확인.

## 코드 컨벤션

- 섹션 컴포넌트는 `'use client'` + `useTranslations('<Namespace>')` 패턴을 쓴다. 레이아웃·메타데이터는 서버 컴포넌트에서 `getTranslations`를 쓴다.
- 섹션 래퍼는 `section-layout.tsx` / `labeled-section.tsx`를 재사용한다.
- 클래스 병합은 `cn()`(`@/lib/utils`)으로 한다.
- 애니메이션은 `motion/react`를 쓰고, `useReducedMotion`을 존중한다.
- 링크 이동은 `@/i18n/navigation`의 `Link`/`useRouter`를 쓴다 (로케일 유지). 외부 링크는 `next/link`나 `<a>`를 쓴다.
- 기존 코드에는 Next.js 개념을 설명하는 **한국어 학습용 주석**이 많다. 지우지 말고 유지한다.
- 새 UI 컴포넌트는 shadcn CLI(`components.json` 레지스트리: shadcn, @magicui, @aceternity)로 추가하는 것을 우선한다.

## Git

- 커밋 메시지 형식: `refactor: "변경 내용 요약"` (한국어)
- `main`에 push하면 바로 운영에 배포된다. push 전에 `pnpm build`가 통과하는지 확인한다.
- 커밋과 push는 사용자 확인 후에만 한다.

## 알려진 이슈 / TODO

- `bottom-dock.tsx`가 `/resume/resume-en.pdf`를 여는데, 이 파일이 `public/resume/`에 없다.
- `[locale]/layout.tsx`의 OG 이미지 `/images/intro/character_op.png`가 없다 (`intro/`에는 `logo.png`만 있음).
- `AchievementsSection`은 `page.tsx`에서 주석 처리되어 있다 (의도적으로 비활성).
- GA, Search Console 메타 태그는 TODO 상태다.
- `.claude/launch.json`은 `npm run dev`를 쓴다 (pnpm으로 맞추는 것을 고려).

## 사이트의 방향 (콘텐츠 작성 시 참고)

사이트 주인의 커리어 목표:
1. Flutter 개발자 → Native(Android/iOS) 역량을 갖춘 모바일 개발자
2. Fullstack 역량 확장
3. 더 큰 규모의 회사로 이직

콘텐츠를 쓸 때는 "AI 에이전트를 활용해 혼자서 전체 개발을 해내는 개발자"라는 포지셔닝과, 위 방향에 맞는 역량(네이티브, 아키텍처, 풀스택, 리딩 경험)이 드러나도록 한다.
