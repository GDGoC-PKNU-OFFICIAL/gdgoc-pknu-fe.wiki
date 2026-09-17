# FE 레포 규칙

## 1. 문서 목적
이 문서는 Frontend Repo의 Git 규칙을 정의한다.
브랜치 전략, Commit 메시지, Pull Request, 리뷰, 병합 방식은 이 문서를 기준으로 통일한다.

---

## 2. 운영 방식(Trunk-Based Dev with Short-Lived Feature Branches)

### 기본 원칙

- `main` 브랜치를 기준 브랜치로 사용
- 기능 단위로 1. Pull Request를 생성 -> 2. 리뷰 -> 3. `main`에 병합
- Frontend와 Backend Repo는 독립적으로 관리

=>  작업 단위를 '작게 유지'하여 충돌(conflict)과 코드 리뷰(review) 부담을 줄인다.

---

## 3. 담당자 

| 역할 | 담당자 |
| --- | --- |
| Frontend | 박선준 |
| Frontend | 이지현 |

### 기본 리뷰 원칙

- 박선준이 작성한 PR은 이지현이 리뷰한다.
- 이지현이 작성한 PR은 박선준이 리뷰한다.
- 작성자는 자신의 PR을 승인하지 않는다.
- 다른 팀원이 승인한 후 병합한다.
- 승인 후 PR 작성자가 직접 병합하는 것은 허용한다.

---

## 4. 브랜치 구조

| 브랜치 | 용도 | 규칙 |
| --- | --- | --- |
| `main` | 최종 통합 및 배포 기준 브랜치 | 직접 push 금지 |
| `feat/*` | 새 기능 개발 | 기능 1개 단위 |
| `fix/*` | 버그 수정 | 버그 1개 단위 |
| `docs/*` | 문서 수정 | 문서 변경만 포함 |
| `refactor/*` | 리팩터링 | 동작 변경 없이 구조 개선 |
| `test/*` | 테스트 추가 및 수정 | 테스트 관련 변경만 포함 |
| `chore/*` | 설정 및 기타 작업 | 의존성, 설정 등 |

---

## 5. 브랜치 이름 규칙

### 형식

```text
<type>/<scope>-<name>
```

### 예시

```text
feat/auth-login-page
feat/project-detail
fix/header-navigation
refactor/api-client
docs/readme-update
test/login-form
chore/eslint-config
```

### 규칙

- 브랜치 이름은 영어 소문자와 하이픈(`-`)을 사용한다.
- 한 브랜치에는 한 가지 목적만 담는다.
- Frontend 전용이므로 `frontend` 접두사는 사용하지 않는다.
- 브랜치 이름만 보고 작업 목적을 알 수 있도록 작성한다.

---

## 6. 커밋 메시지 규칙

### 형식

```text
type(scope): subject
```

### 사용 가능한 type

- `feat`
- `fix`
- `docs`
- `refactor`
- `test`
- `chore`

### 규칙

- 커밋 메시지는 영어로 작성한다.
- `subject`는 현재형 동사로 시작한다.
- 문장 끝에 마침표를 붙이지 않는다.
- 한 커밋에는 하나의 목적만 담는다.
- 리팩터링과 기능 추가를 가능한 한 분리한다.

### 예시

```text
feat(auth): add login form
feat(project): implement project detail page
fix(header): correct mobile navigation
refactor(api): simplify api client
docs(readme): update development guide
```

---

## 7. 커밋 단위 규칙

- 가능한 한 한 커밋에는 한 가지 목적만 담는다.
- 기능 추가와 리팩터링을 한 커밋에 섞지 않는다.
- 문서 변경은 코드 변경과 가능한 한 분리한다.
- 의미 없는 중간 커밋은 PR 병합 전 정리한다.
- 최종 병합은 `Squash and Merge`를 사용하므로 PR 단위의 변경 목적이 명확해야 한다.

---

## 8. Pull Request 규칙

### 생성 기준

- 기능 또는 수정 작업이 완료되면 PR을 생성한다.
- 작업 규모가 크거나 하루 이상 지속될 것으로 예상되는 경우 Draft PR을 생성할 수 있다.
- 하나의 PR에는 하나의 기능 또는 하나의 수정 목적만 포함한다.

### 제목 형식

```text
[TYPE] short summary
```

### 예시

```text
[FEAT] add login page
[FIX] correct project card layout
[DOCS] update frontend setup guide
[REFACTOR] simplify api client
```

### PR 본문에 포함할 내용

- 작업 내용
- 주요 변경 사항
- 확인 방법
- 관련 Issue
- Backend 연동 여부
- API 변경 영향 여부

---

## 9. Backend 연동 규칙

Frontend와 Backend는 별도의 Repository로 관리한다.

따라서 API와 관련된 변경은 다음 규칙을 따른다.

- Backend API 변경이 필요한 경우 관련 Backend Issue 또는 PR을 연결한다.
- API 요청/응답 스키마가 변경된 경우 관련 Backend 변경 사항을 확인한다.
- 필드명, 타입, endpoint가 변경된 경우 Frontend 코드와 API 명세를 함께 확인한다.
- Backend 변경이 아직 병합되지 않은 상태라면 Frontend PR에 의존성을 명시한다.
- API 연동이 필요한 기능은 관련 BE Issue 또는 PR 번호를 PR 본문에 작성한다.

예시:

```text
Related BE Issue: #12
Related BE PR: backend-repository#34
```

---

## 10. 리뷰 규칙

- `main` 브랜치에는 PR을 통해서만 병합한다.
- 작성자는 자신의 PR을 승인하지 않는다.
- 최소 1명의 다른 Frontend 담당자가 승인해야 한다.
- UI 변경은 주요 화면 흐름을 확인한다.
- API 연동 변경은 요청/응답 구조를 확인한다.
- 공통 컴포넌트 변경은 기존 사용 화면에 미치는 영향을 확인한다.
- 상태 관리 또는 전역 설정 변경은 영향 범위를 PR에 명시한다.

### 주요 리뷰 항목

- 기능이 요구사항대로 동작하는가
- 불필요한 중복 코드가 없는가
- 컴포넌트 책임이 과도하게 커지지 않았는가
- API 타입과 실제 응답 구조가 일치하는가
- 반응형 레이아웃이 깨지지 않는가
- 기존 기능에 회귀 문제가 없는가

---

## 11. 병합 규칙

- 병합 방식은 `Squash and Merge`로 통일한다.
- 병합 전 작업 브랜치는 최신 `main` 상태를 반영한다.
- 충돌이 발생하면 해당 브랜치 작성자가 해결한다.
- 최소 1명의 리뷰 승인을 받은 후 병합한다.
- 병합 후 원격 작업 브랜치를 삭제한다.
- 필요 없는 로컬 작업 브랜치도 삭제한다.

---

## 12. 금지 사항

- `main` 직접 push 금지
- 여러 기능을 하나의 PR에 묶는 것 금지
- 리뷰 없이 `main`에 병합하는 것 금지
- 실패하거나 실행되지 않는 코드 상태로 병합 금지
- Backend API 변경을 확인하지 않고 연동 코드만 임의 수정하는 것 금지
- 의미 없는 커밋 메시지 사용 금지

금지 예시:

```text
fix
update
final
test
asdf
```

---

## 13. 운영 원칙

- 브랜치는 가능한 한 짧게 유지한다.
- 작업 완료 후 빠르게 PR을 생성한다.
- 큰 기능은 여러 개의 작은 작업 단위로 나눈다.
- 실험성 변경은 별도 브랜치에서 진행하고 정리된 결과만 PR로 올린다.
- FE와 BE 변경이 모두 필요한 기능은 각 Repository에서 별도의 브랜치와 PR을 생성한다.
- 서로 관련된 FE/BE PR은 반드시 링크한다.

---

## 14. 시작 체크리스트

- [ ] `main` Branch Protection 확인
- [ ] 직접 push 제한 확인
- [ ] 브랜치 이름 규칙 확인
- [ ] 커밋 메시지 규칙 확인
- [ ] PR 템플릿 확인
- [ ] 최소 리뷰 승인 1명 설정 확인
- [ ] `Squash and Merge` 설정 확인
- [ ] 병합 후 브랜치 자동 삭제 설정 확인
