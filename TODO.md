좋아. **NestJS + Prisma**로 “이직용 표준 스택” 한 번에 만들 수 있게, **그대로 따라치면 돌아가는** 형태로 정리해줄게. (PostgreSQL + JWT + Redis Cache + Docker Compose + GitHub Actions CI)

아래는 **최소 기능** 기준이야:

* User CRUD
* Auth (JWT: access token)
* PostgreSQL + Prisma
* Redis 캐시(예: user 조회 캐싱)
* Docker Compose로 앱+DB+Redis
* GitHub Actions로 lint/test/build


---

## 0) 프로젝트 생성 & 기본 실행

```bash
npm i -g @nestjs/cli
nest new nest-prisma-starter
cd nest-prisma-starter
npm run start:dev
```

---

## 1) Prisma + PostgreSQL 붙이기

### 패키지 설치

```bash
npm i prisma @prisma/client
npx prisma init
```

### `.env` 설정 (로컬)

`prisma init`가 만든 `.env`에 아래처럼:

```env
DATABASE_URL="postgresql://postgres:postgres@localhost:5432/app?schema=public"
JWT_SECRET="dev_secret_change_me"
JWT_EXPIRES_IN="3600s"
REDIS_URL="redis://localhost:6379"
```

### Prisma 모델 작성: `prisma/schema.prisma`

```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

model User {
  id        String   @id @default(uuid())
  email     String   @unique
  name      String?
  password  String
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}
```

### 마이그레이션

```bash
npx prisma migrate dev --name init
```

---

## 2) Nest 모듈 생성 (Users/Auth)

```bash
nest g module prisma
nest g service prisma

nest g module users
nest g controller users
nest g service users

nest g module auth
nest g controller auth
nest g service auth
```

---

## 3) PrismaService 만들기

`src/prisma/prisma.service.ts`

```ts
import { INestApplication, Injectable, OnModuleInit } from '@nestjs/common';
import { PrismaClient } from '@prisma/client';

@Injectable()
export class PrismaService extends PrismaClient implements OnModuleInit {
  async onModuleInit() {
    await this.$connect();
  }

  async enableShutdownHooks(app: INestApplication) {
    this.$on('beforeExit', async () => {
      await app.close();
    });
  }
}
```

`src/prisma/prisma.module.ts`

```ts
import { Global, Module } from '@nestjs/common';
import { PrismaService } from './prisma.service';

@Global()
@Module({
  providers: [PrismaService],
  exports: [PrismaService],
})
export class PrismaModule {}
```

---

## 4) Users CRUD (DTO + Service + Controller)

### DTO

`src/users/dto/create-user.dto.ts`

```ts
import { IsEmail, IsOptional, IsString, MinLength } from 'class-validator';

export class CreateUserDto {
  @IsEmail()
  email: string;

  @IsOptional()
  @IsString()
  name?: string;

  @IsString()
  @MinLength(8)
  password: string;
}
```

`src/users/dto/update-user.dto.ts`

```ts
import { IsOptional, IsString, MinLength } from 'class-validator';

export class UpdateUserDto {
  @IsOptional()
  @IsString()
  name?: string;

  @IsOptional()
  @IsString()
  @MinLength(8)
  password?: string;
}
```

### UsersService

`src/users/users.service.ts`

```ts
import { BadRequestException, Injectable, NotFoundException } from '@nestjs/common';
import * as bcrypt from 'bcryptjs';
import { PrismaService } from '../prisma/prisma.service';
import { CreateUserDto } from './dto/create-user.dto';
import { UpdateUserDto } from './dto/update-user.dto';

@Injectable()
export class UsersService {
  constructor(private readonly prisma: PrismaService) {}

  async create(dto: CreateUserDto) {
    const exists = await this.prisma.user.findUnique({ where: { email: dto.email } });
    if (exists) throw new BadRequestException('Email already exists');

    const passwordHash = await bcrypt.hash(dto.password, 12);

    const user = await this.prisma.user.create({
      data: { email: dto.email, name: dto.name, password: passwordHash },
      select: { id: true, email: true, name: true, createdAt: true, updatedAt: true },
    });
    return user;
  }

  async findAll() {
    return this.prisma.user.findMany({
      select: { id: true, email: true, name: true, createdAt: true, updatedAt: true },
      orderBy: { createdAt: 'desc' },
    });
  }

  async findOne(id: string) {
    const user = await this.prisma.user.findUnique({
      where: { id },
      select: { id: true, email: true, name: true, createdAt: true, updatedAt: true },
    });
    if (!user) throw new NotFoundException('User not found');
    return user;
  }

  async findByEmailWithPassword(email: string) {
    return this.prisma.user.findUnique({ where: { email } }); // includes password
  }

  async update(id: string, dto: UpdateUserDto) {
    const exists = await this.prisma.user.findUnique({ where: { id } });
    if (!exists) throw new NotFoundException('User not found');

    const data: any = { ...dto };
    if (dto.password) data.password = await bcrypt.hash(dto.password, 12);

    return this.prisma.user.update({
      where: { id },
      data,
      select: { id: true, email: true, name: true, createdAt: true, updatedAt: true },
    });
  }

  async remove(id: string) {
    const exists = await this.prisma.user.findUnique({ where: { id } });
    if (!exists) throw new NotFoundException('User not found');

    await this.prisma.user.delete({ where: { id } });
    return { ok: true };
  }
}
```

### UsersController

`src/users/users.controller.ts`

```ts
import { Body, Controller, Delete, Get, Param, Patch, Post } from '@nestjs/common';
import { CreateUserDto } from './dto/create-user.dto';
import { UpdateUserDto } from './dto/update-user.dto';
import { UsersService } from './users.service';

@Controller('users')
export class UsersController {
  constructor(private readonly users: UsersService) {}

  @Post()
  create(@Body() dto: CreateUserDto) {
    return this.users.create(dto);
  }

  @Get()
  findAll() {
    return this.users.findAll();
  }

  @Get(':id')
  findOne(@Param('id') id: string) {
    return this.users.findOne(id);
  }

  @Patch(':id')
  update(@Param('id') id: string, @Body() dto: UpdateUserDto) {
    return this.users.update(id, dto);
  }

  @Delete(':id')
  remove(@Param('id') id: string) {
    return this.users.remove(id);
  }
}
```

### ValidationPipe 활성화

`src/main.ts`

```ts
import { ValidationPipe } from '@nestjs/common';
import { NestFactory } from '@nestjs/core';
import { AppModule } from './app.module';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  app.useGlobalPipes(new ValidationPipe({ whitelist: true, forbidNonWhitelisted: true, transform: true }));
  await app.listen(3000);
}
bootstrap();
```

설치 필요:

```bash
npm i class-validator class-transformer bcryptjs
```

---

## 5) JWT 인증 (로그인/가드/프로필)

설치:

```bash
npm i @nestjs/jwt @nestjs/passport passport passport-jwt
npm i -D @types/passport-jwt
```

### Auth DTO

`src/auth/dto/login.dto.ts`

```ts
import { IsEmail, IsString } from 'class-validator';

export class LoginDto {
  @IsEmail()
  email: string;

  @IsString()
  password: string;
}
```

### JwtStrategy

`src/auth/jwt.strategy.ts`

```ts
import { Injectable } from '@nestjs/common';
import { PassportStrategy } from '@nestjs/passport';
import { ExtractJwt, Strategy } from 'passport-jwt';

@Injectable()
export class JwtStrategy extends PassportStrategy(Strategy) {
  constructor() {
    super({
      jwtFromRequest: ExtractJwt.fromAuthHeaderAsBearerToken(),
      secretOrKey: process.env.JWT_SECRET!,
    });
  }

  async validate(payload: { sub: string; email: string }) {
    return { userId: payload.sub, email: payload.email };
  }
}
```

### JwtAuthGuard

`src/auth/jwt-auth.guard.ts`

```ts
import { Injectable } from '@nestjs/common';
import { AuthGuard } from '@nestjs/passport';

@Injectable()
export class JwtAuthGuard extends AuthGuard('jwt') {}
```

### AuthService

`src/auth/auth.service.ts`

```ts
import { Injectable, UnauthorizedException } from '@nestjs/common';
import * as bcrypt from 'bcryptjs';
import { JwtService } from '@nestjs/jwt';
import { UsersService } from '../users/users.service';

@Injectable()
export class AuthService {
  constructor(private readonly users: UsersService, private readonly jwt: JwtService) {}

  async login(email: string, password: string) {
    const user = await this.users.findByEmailWithPassword(email);
    if (!user) throw new UnauthorizedException('Invalid credentials');

    const ok = await bcrypt.compare(password, user.password);
    if (!ok) throw new UnauthorizedException('Invalid credentials');

    const accessToken = await this.jwt.signAsync(
      { sub: user.id, email: user.email },
      { expiresIn: process.env.JWT_EXPIRES_IN ?? '3600s' },
    );

    return { accessToken };
  }
}
```

### AuthController

`src/auth/auth.controller.ts`

```ts
import { Body, Controller, Get, Post, Request, UseGuards } from '@nestjs/common';
import { AuthService } from './auth.service';
import { LoginDto } from './dto/login.dto';
import { JwtAuthGuard } from './jwt-auth.guard';

@Controller('auth')
export class AuthController {
  constructor(private readonly auth: AuthService) {}

  @Post('login')
  login(@Body() dto: LoginDto) {
    return this.auth.login(dto.email, dto.password);
  }

  @UseGuards(JwtAuthGuard)
  @Get('me')
  me(@Request() req: any) {
    return req.user; // { userId, email }
  }
}
```

### AuthModule

`src/auth/auth.module.ts`

```ts
import { Module } from '@nestjs/common';
import { JwtModule } from '@nestjs/jwt';
import { UsersModule } from '../users/users.module';
import { AuthController } from './auth.controller';
import { AuthService } from './auth.service';
import { JwtStrategy } from './jwt.strategy';

@Module({
  imports: [
    UsersModule,
    JwtModule.register({
      secret: process.env.JWT_SECRET,
    }),
  ],
  controllers: [AuthController],
  providers: [AuthService, JwtStrategy],
})
export class AuthModule {}
```

---

## 6) Redis 캐시 (user 조회 캐싱 예시)

설치:

```bash
npm i @nestjs/cache-manager cache-manager ioredis
```

`src/app.module.ts`에 CacheModule 등록 (전역)

```ts
import { CacheModule } from '@nestjs/cache-manager';
import { Module } from '@nestjs/common';
import { AppController } from './app.controller';
import { AppService } from './app.service';
import { AuthModule } from './auth/auth.module';
import { UsersModule } from './users/users.module';

@Module({
  imports: [
    CacheModule.register({
      isGlobal: true,
      ttl: 30, // seconds
    }),
    UsersModule,
    AuthModule,
  ],
  controllers: [AppController],
  providers: [AppService],
})
export class AppModule {}
```

Redis 연결은 cache-manager store 플러그인 방식이 버전에 따라 다른데, **가장 안정적으로는 직접 ioredis로 캐시 레이어를 붙이는 방식**이 실무에서 많이 씀.

`src/cache/redis.client.ts` (간단 버전)

```ts
import Redis from 'ioredis';

export const redis = new Redis(process.env.REDIS_URL ?? 'redis://localhost:6379');
```

`UsersService`에서 findOne에 캐싱 적용(예시)

```ts
// users.service.ts 상단에
import { redis } from '../cache/redis.client';

// findOne 내부를 이렇게
async findOne(id: string) {
  const key = `user:${id}`;
  const cached = await redis.get(key);
  if (cached) return JSON.parse(cached);

  const user = await this.prisma.user.findUnique({
    where: { id },
    select: { id: true, email: true, name: true, createdAt: true, updatedAt: true },
  });
  if (!user) throw new NotFoundException('User not found');

  await redis.set(key, JSON.stringify(user), 'EX', 30);
  return user;
}
```

(업데이트/삭제 시에는 해당 key를 `del` 해주면 됨)

---

## 7) Docker화 (Postgres + Redis + App)

### `docker-compose.yml`

```yaml
version: "3.9"
services:
  db:
    image: postgres:16
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: app
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data

  redis:
    image: redis:7
    ports:
      - "6379:6379"

volumes:
  pgdata:
```

앱은 로컬에서 띄우고 DB/Redis만 compose로 띄워도 되고,
나중에 앱까지 컨테이너로 묶고 싶으면 `Dockerfile` 추가하면 돼.

일단 DB/Redis 실행:

```bash
docker compose up -d
npx prisma migrate dev
npm run start:dev
```

---

## 8) 간단 CI (GitHub Actions)

### eslint / test / build 한 번에

`.github/workflows/ci.yml`

```yaml
name: CI

on:
  push:
    branches: [ "main" ]
  pull_request:

jobs:
  ci:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: "npm"

      - run: npm ci
      - run: npm run lint
      - run: npm run test
      - run: npm run build
```

---

## 9) 테스트 해보기 (curl)

### 유저 생성

```bash
curl -X POST localhost:3000/users \
  -H "Content-Type: application/json" \
  -d '{"email":"a@a.com","password":"password123","name":"Alice"}'
```

### 로그인

```bash
curl -X POST localhost:3000/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"a@a.com","password":"password123"}'
```

### me

```bash
curl localhost:3000/auth/me \
  -H "Authorization: Bearer <TOKEN>"
```

---

# 다음 확장(이직용 임팩트 상승)

원하면 바로 이어서 붙여줄 수 있는 것들:

* Refresh Token + Rotating(보안 포인트)
* Role 기반 인가(ADMIN/USER)
* Swagger(OpenAPI)
* DB 트랜잭션/에러코드 표준화
* 캐시 무효화 전략(업데이트 시 del)
* Prisma middleware로 soft delete / audit

원하는 도메인 정하자:
**“게시판(Posts/Comments)”**가 제일 무난하고, 인증/권한/캐시/쿼리 튜닝 보여주기 좋음.
아니면 네 경력에 맞게 **“대용량 이벤트 로그 수집 API(Kafka producer)”** 붙여도 임팩트 커.
