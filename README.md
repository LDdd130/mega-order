# ☕ 메가커피 단체 주문 시스템

모바일 친화적인 메가커피 단체 주문 취합 웹앱입니다.

---

## 파일 구성

| 파일 | 설명 |
|------|------|
| `index.html` | 학생용 주문 페이지 |
| `admin.html` | 교수님용 관리 페이지 |

---

## 1단계 — Supabase 테이블 & RLS 설정

Supabase 대시보드 → **SQL Editor** 에서 아래 SQL을 실행하세요.

```sql
-- 테이블 생성
create table if not exists orders (
  id         uuid primary key default gen_random_uuid(),
  created_at timestamptz default now(),
  name       text not null,
  menu       text not null,
  options    text
);

-- RLS 활성화
alter table orders enable row level security;

-- anon 사용자에게 모든 권한 허용
create policy "allow_all" on orders
  for all
  to anon
  using (true)
  with check (true);
```

> **주의**: 프로덕션 환경에서는 정책을 더 엄격하게 설정하세요.  
> 이 앱은 수업 내 단기 사용을 목적으로 하므로 위 설정으로 충분합니다.

---

## 2단계 — GitHub Pages 배포

### Git 초기화 & 업로드

```bash
git init
git add .
git commit -m "메가커피 단체주문 앱"
git remote add origin https://github.com/[내 아이디]/[저장소명].git
git push -u origin main
```

### GitHub Pages 활성화

1. GitHub 저장소 → **Settings** 탭
2. 왼쪽 사이드바 → **Pages**
3. **Source**: `Deploy from a branch`
4. **Branch**: `main` / `/ (root)` 선택 후 **Save**
5. 1~2분 뒤 URL 생성됨

---

## 접속 주소

```
학생용:  https://[아이디].github.io/[저장소명]/
관리자:  https://[아이디].github.io/[저장소명]/admin.html
```

---

## 주요 기능

### 학생용 (index.html)
- 이름 입력 후 메뉴 30종 카드에서 선택
- HOT/ICED, 얼음 조절 등 옵션 빠른 선택 + 자유 입력
- 실시간 전체 주문 현황 표시
- 본인 주문만 수정 / 취소 가능

### 관리자 (admin.html)
- 총 주문 수 · 메뉴 종류 수 실시간 표시
- 메뉴별 집계 (`아메리카노 3잔`, `바닐라라떼 1잔` …)
- 전체 주문 목록 (개별 삭제 가능)
- **전체 초기화** 버튼
