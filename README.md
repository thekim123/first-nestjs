# first-nestjs

NestJS + Prisma(PostgreSQL) 기반 사용자(User) CRUD 예제입니다.

## 1) 현재 스택/버전
- Node.js: 권장 LTS (18+ 또는 20+)
- NestJS: `^11.0.1`
- Prisma CLI: `^7.4.0`
- Prisma Client: `^7.4.0`
- TypeScript: `^5.7.3`
- DB: PostgreSQL

실제 의존성 버전은 `package.json` 기준으로 관리됩니다.

## 2) Prisma 생성 설정 (중요)
`prisma/schema.prisma`:

```prisma
generator client {
  provider = "prisma-client"
  output   = "../generated/prisma"
}
```

이 설정은 Prisma Client를 `@prisma/client` 기본 경로 대신 `generated/prisma`에 생성합니다.

그래서 타입 사용 방식도 버전에 따라 달라집니다.

- 예전/다른 예제에서 자주 보이는 방식:
  - `Prisma.UserUpdateInput`
- 이 프로젝트(Prisma 7 + `provider = "prisma-client"`)에서 안전한 방식:
  - `import type { UserUpdateInput } from '../../generated/prisma/models/User';`

즉, `Prisma.UserUpdateInput`을 값처럼 쓰거나(`const x = Prisma.UserUpdateInput`) 네임스페이스 경로를 잘못 잡으면 타입 에러가 발생할 수 있습니다.

## 3) 이번에 반영한 변경 사항
`src/users/users.service.ts` 기준:

1. 잘못된 타입 사용 제거
- 기존 문제 코드(예):
  - `const updateData = Prisma.UserUpdateInput = {};`
- 수정:
  - `const data: UserUpdateInput = {};`

2. mass-assignment 패턴 완화
- 기존: `const data: any = { ...dto };`
- 수정: 허용 필드만 명시적으로 매핑
  - `name`은 있을 때만 반영
  - `password`는 있을 때만 bcrypt 해시 후 반영

3. 존재 여부 체크 로직 정정
- `if (!exist) throw new NotFoundException(...)` 형태로 정리

## 4) 실행 방법
1. 의존성 설치
```bash
npm install
```

2. Prisma Client 생성
```bash
npx prisma generate
```

3. 개발 서버 실행
```bash
npm run start:dev
```

4. 빌드 확인
```bash
npm run build
```

## 5) API 개요
`src/users/user.controller.ts`

- `POST /users` : 유저 생성
- `GET /users/:id` : 단건 조회
- `PUT /users/:id` : 수정(name/password)
- `DELETE /users/:id` : 삭제

## 6) DTO/검증
`src/main.ts`에서 글로벌 ValidationPipe 적용:

- `whitelist: true`
- `forbidNonWhitelisted: true`
- `transform: true`

`UpdateUserDto`에서 현재 허용 필드:
- `name?: string`
- `password?: string` (최소 길이 8)

## 7) 보안 주의사항 (중요)
현재 `PUT /users/:id`는 인증/인가 가드가 없습니다.

의미:
- ID를 아는 요청자가 비밀번호 변경을 시도할 수 있습니다.

권장 개선:
1. 인증 가드 적용(JWT 등)
2. 비밀번호 변경 API 분리(`/users/me/password`)
3. 현재 비밀번호 검증(`currentPassword`) 후 변경

## 8) 트러블슈팅
### Q. `UserUpdateInput` 자동완성이 안 보이거나 import가 안 됨
확인 순서:
1. `prisma/schema.prisma`의 generator/provider 확인
2. 타입 import 경로가 현재 생성 경로와 맞는지 확인
3. `npx prisma generate` 재실행
4. IDE TypeScript Server 재시작

### Q. 빌드 에러로 `Property 'UserUpdateInput' does not exist on type 'typeof Prisma'`가 뜸
원인:
- Prisma 네임스페이스에서 해당 타입이 기대대로 노출되지 않는 버전/생성 조합

해결:
- `generated/prisma/models/User`에서 타입 직접 import

## 9) 참고 파일
- `prisma/schema.prisma`
- `src/prisma/prisma.service.ts`
- `src/users/users.service.ts`
- `src/users/user.controller.ts`
- `src/users/dto/update-user.dto.ts`
- `src/main.ts`
