# 한끗

> 중요한 날, 우리 동네 금손에게 받는 메이크업
>
> Find a makeup artist in your neighborhood for the days that matter.

면접이나 졸업식을 앞두고 메이크업이 필요한 이웃과 뷰티·스타일링을 도와줄 ‘금손’을 연결합니다. 작업 사진과 후기를 보고 금손에게 예약을 신청하거나, 원하는 날짜와 예산을 올려 먼저 제안을 받을 수 있습니다.

[App Store에서 한끗 보기](https://apps.apple.com/kr/app/id6819593450)

| 한끗 | 가입 | 내 동네 설정 |
| :---: | :---: | :---: |
| <img src="../docs/images/intro.png" width="210" alt="한끗 브랜드와 앱 소개"> | <img src="../docs/images/start.png" width="210" alt="Apple과 카카오 로그인 선택"> | <img src="../docs/images/neighborhood.png" width="210" alt="현재 위치에서 동네를 확인하는 화면"> |

## 동네 금손과 약속 잡기

가까운 공고에서 작업 사진과 가격을 비교하고 원하는 회차를 신청하면 금손이 예약을 확정합니다. 먼저 원하는 스타일, 일정, 예산을 올릴 수도 있습니다. 이때는 이웃이 금손들의 제안을 비교해 한 사람을 선택합니다.

| 금손 탐색 | 공고 상세 | 채팅과 약속 |
| :---: | :---: | :---: |
| <img src="../docs/images/home.png" width="210" alt="작업 사진이 나란히 보이는 동네 공고 목록"> | <img src="../docs/images/service.png" width="210" alt="작업 사진과 가격, 예약 신청 버튼"> | <img src="../docs/images/chat.png" width="210" alt="금손과 일정과 조건을 확인하는 대화"> |

## 약속 챙기고 뷰티 팁 모으기

확정한 일정은 캘린더에 모입니다. 비용은 당사자가 직접 주고받고, 만남을 마치면 사진과 별점으로 후기를 남길 수 있습니다. 뷰티 피드에서는 사진에 태그된 제품을 확인하고 다시 보고 싶은 피드와 제품을 개인 폴더에 저장합니다.

| 약속 캘린더 | 뷰티 피드 |
| :---: | :---: |
| <img src="../docs/images/calendar.png" width="210" alt="약속 날짜와 선택한 날의 일정"> | <img src="../docs/images/feed.png" width="210" alt="사용한 제품을 소개하는 피드 상세"> |

## 팀 역할

| 이름 | 역할 |
| --- | --- |
| 백지우 | 프로젝트 관리 |
| 박민정 | 백엔드 · 인프라 · 관리자 웹 · UI/UX |
| 이창섭 | 사용자 앱 프론트엔드 |
| 김하영 · 남지연 | 마케팅 |

## 시스템 구성

```text
이용자 앱 ──────────────────────┐
                               ▼
운영자 웹 · Vercel ── /api ──▶ Caddy · 서울
                               │
                               ▼
                        Spring Boot API
                               │
                               ▼
                           MySQL 8.4
```

| 저장소 | 담당 범위 | 주요 기술 |
| --- | --- | --- |
| [backend](https://github.com/nextblue-2026/backend) | 동네 공고·도움 요청, 실시간 채팅, 예약·후기와 관리자 API | Java 21, Spring Boot, MySQL, Flyway |
| [infra](https://github.com/nextblue-2026/infra) | 서울 운영 환경, API 배포와 HTTPS, 도쿄 백업·복구 | Vultr, Terraform, Docker Compose, Caddy |
| [admin-frontend2](https://github.com/nextblue-2026/admin-frontend2) | 자격증 심사, 신고·회원 조치, 제품 사전 검수를 위한 운영자 웹 | React, TypeScript, Vite, Vercel |
