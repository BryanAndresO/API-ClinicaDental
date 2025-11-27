# 🔧 Guía de Implementación del Backend - NestJS Multi-Tenant

**Proyecto:** Sistema SaaS Multi-Tenant  
**Framework:** NestJS 11 + Prisma 5 + PostgreSQL 15+  
**Fecha:** 27 de Noviembre, 2025  
**Versión:** 2.0 (Sin Programación Reactiva)

---

## 📋 ÍNDICE

1. [Estructura de Carpetas](#estructura-de-carpetas)
2. [Configuración Inicial](#configuración-inicial)
3. [Prisma Schema](#prisma-schema)
4. [Módulos Core](#módulos-core)
5. [AOP (Guards, Interceptors, Filters, Pipes)](#aop)
6. [Patrones de Desarrollo](#patrones-de-desarrollo)
7. [Checklist de Implementación](#checklist-de-implementación)

---

## 📁 ESTRUCTURA DE CARPETAS

```
API-ClinicaDental/
├── prisma/
│   ├── schema.prisma              # Schema de tablas globales
│   ├── tenant-schema.sql          # Plantilla SQL para schemas de tenant
│   └── migrations/                # Migraciones de Prisma
│
├── src/
│   ├── main.ts                    # Entry point
│   ├── app.module.ts              # Módulo raíz
│   │
│   ├── config/                    # Configuración
│   │   ├── configuration.ts       # Variables de entorno
│   │   └── validation.schema.ts   # Validación de env vars
│   │
│   ├── database/                  # Capa de datos
│   │   ├── prisma.service.ts      # Servicio de Prisma
│   │   └── tenant-prisma.service.ts  # Queries con schema dinámico
│   │
│   ├── modules/                   # Módulos de negocio
│   │   │
│   │   ├── auth/                  # Autenticación
│   │   │   ├── auth.module.ts
│   │   │   ├── auth.controller.ts
│   │   │   ├── auth.service.ts
│   │   │   ├── strategies/
│   │   │   │   └── jwt.strategy.ts
│   │   │   └── dto/
│   │   │       ├── login.dto.ts
│   │   │       └── register.dto.ts
│   │   │
│   │   ├── tenants/               # Gestión de tenants
│   │   │   ├── tenants.module.ts
│   │   │   ├── tenants.controller.ts
│   │   │   ├── tenants.service.ts
│   │   │   ├── dto/
│   │   │   │   ├── create-tenant.dto.ts
│   │   │   │   └── update-tenant.dto.ts
│   │   │   └── entities/
│   │   │       └── tenant.entity.ts
│   │   │
│   │   ├── tenant-context/        # Contexto de tenant
│   │   │   ├── tenant-context.module.ts
│   │   │   ├── tenant-context.service.ts
│   │   │   └── tenant.guard.ts
│   │   │
│   │   ├── users/                 # Gestión de usuarios
│   │   │   ├── users.module.ts
│   │   │   ├── users.controller.ts
│   │   │   ├── users.service.ts
│   │   │   └── dto/
│   │   │
│   │   ├── patients/              # Gestión de pacientes
│   │   │   ├── patients.module.ts
│   │   │   ├── patients.controller.ts
│   │   │   ├── patients.service.ts
│   │   │   └── dto/
│   │   │
│   │   ├── appointments/          # Gestión de citas
│   │   │   ├── appointments.module.ts
│   │   │   ├── appointments.controller.ts
│   │   │   ├── appointments.service.ts
│   │   │   └── dto/
│   │   │
│   │   ├── medical-records/       # Historias clínicas
│   │   │   ├── medical-records.module.ts
│   │   │   ├── medical-records.controller.ts
│   │   │   ├── medical-records.service.ts
│   │   │   └── dto/
│   │   │
│   │   ├── subscriptions/         # Suscripciones
│   │   │   ├── subscriptions.module.ts
│   │   │   ├── subscriptions.controller.ts
│   │   │   ├── subscriptions.service.ts
│   │   │   └── dto/
│   │   │
│   │   └── webhooks/              # Webhooks (Stripe, n8n)
│   │       ├── webhooks.module.ts
│   │       ├── webhooks.controller.ts
│   │       └── webhooks.service.ts
│   │
│   ├── common/                    # Código compartido
│   │   │
│   │   ├── decorators/            # Decoradores personalizados
│   │   │   ├── current-user.decorator.ts
│   │   │   ├── current-tenant.decorator.ts
│   │   │   └── roles.decorator.ts
│   │   │
│   │   ├── guards/                # Guards (seguridad)
│   │   │   ├── jwt-auth.guard.ts
│   │   │   ├── roles.guard.ts
│   │   │   └── tenant.guard.ts
│   │   │
│   │   ├── interceptors/          # Interceptors (AOP)
│   │   │   ├── logging.interceptor.ts
│   │   │   ├── transform.interceptor.ts
│   │   │   └── timeout.interceptor.ts
│   │   │
│   │   ├── filters/               # Exception filters
│   │   │   ├── http-exception.filter.ts
│   │   │   └── prisma-exception.filter.ts
│   │   │
│   │   ├── pipes/                 # Pipes (validación)
│   │   │   └── validation.pipe.ts
│   │   │
│   │   ├── middleware/            # Middleware
│   │   │   └── tenant.middleware.ts
│   │   │
│   │   ├── interfaces/            # Interfaces compartidas
│   │   │   └── request-with-user.interface.ts
│   │   │
│   │   └── utils/                 # Utilidades
│   │       ├── slug.util.ts
│   │       └── date.util.ts
│   │
│   └── types/                     # Tipos TypeScript globales
│       └── index.d.ts
│
├── test/                          # Tests E2E
│   ├── app.e2e-spec.ts
│   └── jest-e2e.json
│
├── .env                           # Variables de entorno (NO commitear)
├── .env.example                   # Ejemplo de variables
├── .gitignore
├── docker-compose.yml             # PostgreSQL local
├── nest-cli.json
├── package.json
├── tsconfig.json
└── README.md
```

---

## ⚙️ CONFIGURACIÓN INICIAL

### 1. Instalar Dependencias

```bash
cd API-ClinicaDental

# Dependencias de producción
npm install @nestjs/common @nestjs/core @nestjs/platform-express
npm install @nestjs/config
npm install @nestjs/jwt @nestjs/passport passport passport-jwt
npm install @prisma/client
npm install bcrypt
npm install class-validator class-transformer

# Dependencias de desarrollo
npm install --save-dev @nestjs/cli @nestjs/schematics
npm install --save-dev @types/node @types/passport-jwt @types/bcrypt
npm install --save-dev prisma
npm install --save-dev typescript ts-node
```

### 2. Configurar Docker Compose

```yaml
# docker-compose.yml
version: '3.8'

services:
  postgres:
    image: postgres:15-alpine
    container_name: clinica-dental-db
    restart: always
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: clinica_dental
    ports:
      - '5432:5432'
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

```bash
# Levantar PostgreSQL
docker-compose up -d
```

### 3. Variables de Entorno

```bash
# .env
DATABASE_URL="postgresql://postgres:postgres@localhost:5432/clinica_dental?schema=public"
JWT_SECRET="your-super-secret-jwt-key-change-in-production"
JWT_EXPIRATION="7d"
PORT=3001
NODE_ENV="development"
ALLOWED_ORIGINS="http://localhost:3000"
```

```bash
# .env.example (commitear este)
DATABASE_URL="postgresql://user:password@localhost:5432/database?schema=public"
JWT_SECRET="change-me-in-production"
JWT_EXPIRATION="7d"
PORT=3001
NODE_ENV="development"
ALLOWED_ORIGINS="http://localhost:3000"
```

### 4. Configuración de NestJS

```typescript
// src/config/configuration.ts
export default () => ({
  port: parseInt(process.env.PORT, 10) || 3001,
  nodeEnv: process.env.NODE_ENV || 'development',
  database: {
    url: process.env.DATABASE_URL,
  },
  jwt: {
    secret: process.env.JWT_SECRET,
    expiresIn: process.env.JWT_EXPIRATION || '7d',
  },
  cors: {
    origins: process.env.ALLOWED_ORIGINS?.split(',') || ['http://localhost:3000'],
  },
});
```

```typescript
// src/config/validation.schema.ts
import * as Joi from 'joi';

export const validationSchema = Joi.object({
  DATABASE_URL: Joi.string().required(),
  JWT_SECRET: Joi.string().required(),
  JWT_EXPIRATION: Joi.string().default('7d'),
  PORT: Joi.number().default(3001),
  NODE_ENV: Joi.string().valid('development', 'production', 'test').default('development'),
  ALLOWED_ORIGINS: Joi.string().required(),
});
```

```typescript
// src/app.module.ts
import { Module } from '@nestjs/common';
import { ConfigModule } from '@nestjs/config';
import configuration from './config/configuration';
import { validationSchema } from './config/validation.schema';

@Module({
  imports: [
    ConfigModule.forRoot({
      isGlobal: true,
      load: [configuration],
      validationSchema,
    }),
    // ... otros módulos
  ],
})
export class AppModule {}
```

### 5. Configurar main.ts

```typescript
// src/main.ts
import { NestFactory } from '@nestjs/core';
import { ValidationPipe } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';
import { DocumentBuilder, SwaggerModule } from '@nestjs/swagger';
import { AppModule } from './app.module';
import { HttpExceptionFilter } from './common/filters/http-exception.filter';
import { LoggingInterceptor } from './common/interceptors/logging.interceptor';
import { TransformInterceptor } from './common/interceptors/transform.interceptor';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  const configService = app.get(ConfigService);

  // Global prefix
  app.setGlobalPrefix('api/v1');

  // CORS
  app.enableCors({
    origin: configService.get('cors.origins'),
    credentials: true,
  });

  // Global pipes
  app.useGlobalPipes(
    new ValidationPipe({
      whitelist: true,
      forbidNonWhitelisted: true,
      transform: true,
      transformOptions: {
        enableImplicitConversion: true,
      },
    }),
  );

  // Global filters
  app.useGlobalFilters(new HttpExceptionFilter());

  // Global interceptors
  app.useGlobalInterceptors(
    new LoggingInterceptor(),
    new TransformInterceptor(),
  );

  // Swagger documentation
  const config = new DocumentBuilder()
    .setTitle('Clínica Dental API')
    .setDescription('API REST para gestión de clínicas de salud')
    .setVersion('1.0')
    .addBearerAuth()
    .addTag('auth', 'Autenticación y autorización')
    .addTag('tenants', 'Gestión de tenants')
    .addTag('users', 'Gestión de usuarios')
    .addTag('patients', 'Gestión de pacientes')
    .addTag('appointments', 'Gestión de citas')
    .build();

  const document = SwaggerModule.createDocument(app, config);
  SwaggerModule.setup('api/docs', app, document);

  const port = configService.get('port');
  await app.listen(port);

  console.log(`🚀 Application running on: http://localhost:${port}`);
  console.log(`📚 Swagger docs: http://localhost:${port}/api/docs`);
}

bootstrap();
```

---

## 🗄️ PRISMA SCHEMA

### 1. Schema de Tablas Globales

```prisma
// prisma/schema.prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

// ============================================
// ENUMS
// ============================================

enum TenantType {
  DENTAL_CLINIC
  MEDICAL_OFFICE
  VETERINARY_CLINIC
  PHYSIOTHERAPY_CENTER
  PSYCHOLOGY_PRACTICE
  AESTHETIC_CENTER
}

enum SubscriptionStatus {
  TRIAL
  ACTIVE
  PAST_DUE
  SUSPENDED
  CANCELLED
}

enum SubscriptionPlan {
  STARTER
  PROFESSIONAL
  BUSINESS
  ENTERPRISE
}

enum UserRole {
  SUPER_ADMIN
  TENANT_ADMIN
  DOCTOR
  STAFF
  PATIENT
}

// ============================================
// TABLAS GLOBALES (Schema: public)
// ============================================

model Tenant {
  id                    String              @id @default(uuid())
  name                  String
  slug                  String              @unique
  type                  TenantType
  
  // Contacto
  email                 String              @unique
  phone                 String
  address               String?
  city                  String?
  country               String              @default("PE")
  timezone              String              @default("America/Lima")
  
  // Suscripción
  subscriptionStatus    SubscriptionStatus  @default(TRIAL)
  subscriptionPlan      SubscriptionPlan    @default(STARTER)
  subscriptionStartedAt DateTime            @default(now())
  subscriptionExpiresAt DateTime
  trialEndsAt           DateTime?
  
  // Multi-tenancy
  subdomain             String?             @unique
  customDomain          String?             @unique
  customDomainVerified  Boolean             @default(false)
  schemaName            String              @unique
  
  // Configuración (JSON)
  settings              Json
  
  // Metadata
  createdAt             DateTime            @default(now())
  updatedAt             DateTime            @updatedAt
  isActive              Boolean             @default(true)
  
  // Propietario
  ownerId               String
  ownerName             String
  ownerEmail            String
  
  // Relaciones
  users                 User[]
  subscriptions         Subscription[]
  
  @@index([slug])
  @@index([subdomain])
  @@index([customDomain])
  @@index([subscriptionStatus])
  @@map("tenants")
}

model User {
  id                String      @id @default(uuid())
  email             String      @unique
  password          String
  name              String
  role              UserRole
  
  // Relación con tenant (NULL para SUPER_ADMIN)
  tenantId          String?
  tenant            Tenant?     @relation(fields: [tenantId], references: [id], onDelete: Cascade)
  
  // Metadata
  isActive          Boolean     @default(true)
  lastLoginAt       DateTime?
  createdAt         DateTime    @default(now())
  updatedAt         DateTime    @updatedAt
  
  @@index([tenantId])
  @@index([email])
  @@map("users")
}

model Subscription {
  id                    String              @id @default(uuid())
  tenantId              String
  tenant                Tenant              @relation(fields: [tenantId], references: [id], onDelete: Cascade)
  
  plan                  SubscriptionPlan
  status                SubscriptionStatus
  amount                Decimal             @db.Decimal(10, 2)
  currency              String              @default("USD")
  
  startDate             DateTime
  endDate               DateTime
  
  // Integración con Stripe
  stripeSubscriptionId  String?             @unique
  stripeCustomerId      String?
  
  createdAt             DateTime            @default(now())
  updatedAt             DateTime            @updatedAt
  
  @@index([tenantId])
  @@index([status])
  @@map("subscriptions")
}
```

### 2. Plantilla SQL para Schemas de Tenant

```sql
-- prisma/tenant-schema.sql
-- Plantilla para crear tablas en cada schema de tenant
-- {SCHEMA} será reemplazado dinámicamente

-- ============================================
-- PACIENTES
-- ============================================
CREATE TABLE {SCHEMA}.patients (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  first_name VARCHAR(255) NOT NULL,
  last_name VARCHAR(255) NOT NULL,
  email VARCHAR(255) UNIQUE NOT NULL,
  phone VARCHAR(50),
  identification_number VARCHAR(50) UNIQUE NOT NULL,
  date_of_birth DATE NOT NULL,
  gender CHAR(1) NOT NULL CHECK (gender IN ('M', 'F')),
  address TEXT,
  city VARCHAR(100),
  
  -- Contacto de emergencia
  emergency_contact_name VARCHAR(255),
  emergency_contact_phone VARCHAR(50),
  emergency_contact_relationship VARCHAR(100),
  
  -- Metadata
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),
  is_active BOOLEAN DEFAULT TRUE
);

-- ============================================
-- CITAS
-- ============================================
CREATE TABLE {SCHEMA}.appointments (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  patient_id UUID REFERENCES {SCHEMA}.patients(id) ON DELETE CASCADE,
  doctor_id UUID NOT NULL,  -- Referencia a users (tabla global)
  
  date DATE NOT NULL,
  time TIME NOT NULL,
  duration_minutes INT DEFAULT 30,
  reason TEXT,
  status VARCHAR(20) DEFAULT 'scheduled' CHECK (status IN ('scheduled', 'confirmed', 'completed', 'cancelled', 'no_show')),
  notes TEXT,
  
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- ============================================
-- HISTORIAS CLÍNICAS
-- ============================================
CREATE TABLE {SCHEMA}.medical_records (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  patient_id UUID REFERENCES {SCHEMA}.patients(id) ON DELETE CASCADE,
  record_number VARCHAR(50) UNIQUE NOT NULL,
  
  -- Motivo de consulta
  consultation_reason TEXT,
  
  -- Anamnesis
  symptoms TEXT,
  medical_history JSONB,
  allergies JSONB,
  
  -- Examen físico
  vital_signs JSONB,
  physical_examination JSONB,
  
  -- Diagnóstico
  diagnosis JSONB,
  
  -- Plan de tratamiento
  treatment_plan TEXT,
  
  -- Odontograma (para clínicas dentales)
  odontogram JSONB,
  
  -- Metadata
  created_by UUID NOT NULL,  -- Referencia a users
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- ============================================
-- SESIONES DE TRATAMIENTO
-- ============================================
CREATE TABLE {SCHEMA}.treatment_sessions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  medical_record_id UUID REFERENCES {SCHEMA}.medical_records(id) ON DELETE CASCADE,
  session_number INT NOT NULL,
  date DATE NOT NULL,
  
  procedures_performed TEXT,
  notes TEXT,
  prescriptions JSONB,
  
  doctor_id UUID NOT NULL,
  doctor_signature TEXT,
  
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- ============================================
-- FACTURAS
-- ============================================
CREATE TABLE {SCHEMA}.invoices (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  patient_id UUID REFERENCES {SCHEMA}.patients(id) ON DELETE CASCADE,
  invoice_number VARCHAR(50) UNIQUE NOT NULL,
  
  date DATE NOT NULL,
  due_date DATE NOT NULL,
  
  items JSONB NOT NULL,
  subtotal DECIMAL(10, 2) NOT NULL,
  tax DECIMAL(10, 2) NOT NULL,
  total DECIMAL(10, 2) NOT NULL,
  
  status VARCHAR(20) DEFAULT 'pending' CHECK (status IN ('pending', 'paid', 'overdue', 'cancelled')),
  payment_method VARCHAR(50),
  paid_at TIMESTAMP,
  
  notes TEXT,
  
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- ============================================
-- ÍNDICES PARA PERFORMANCE
-- ============================================
CREATE INDEX idx_patients_email ON {SCHEMA}.patients(email);
CREATE INDEX idx_patients_identification ON {SCHEMA}.patients(identification_number);
CREATE INDEX idx_patients_active ON {SCHEMA}.patients(is_active);

CREATE INDEX idx_appointments_patient ON {SCHEMA}.appointments(patient_id);
CREATE INDEX idx_appointments_doctor ON {SCHEMA}.appointments(doctor_id);
CREATE INDEX idx_appointments_date ON {SCHEMA}.appointments(date);
CREATE INDEX idx_appointments_status ON {SCHEMA}.appointments(status);

CREATE INDEX idx_medical_records_patient ON {SCHEMA}.medical_records(patient_id);
CREATE INDEX idx_medical_records_number ON {SCHEMA}.medical_records(record_number);

CREATE INDEX idx_treatment_sessions_record ON {SCHEMA}.treatment_sessions(medical_record_id);
CREATE INDEX idx_treatment_sessions_date ON {SCHEMA}.treatment_sessions(date);

CREATE INDEX idx_invoices_patient ON {SCHEMA}.invoices(patient_id);
CREATE INDEX idx_invoices_number ON {SCHEMA}.invoices(invoice_number);
CREATE INDEX idx_invoices_status ON {SCHEMA}.invoices(status);
CREATE INDEX idx_invoices_date ON {SCHEMA}.invoices(date);
```

### 3. Ejecutar Migraciones

```bash
# Generar migración inicial
npx prisma migrate dev --name init

# Generar cliente de Prisma
npx prisma generate

# Ver base de datos en Prisma Studio
npx prisma studio
```

---

## 🔐 MÓDULOS CORE

### 1. PrismaService

```typescript
// src/database/prisma.service.ts
import { Injectable, OnModuleInit, OnModuleDestroy } from '@nestjs/common';
import { PrismaClient } from '@prisma/client';

@Injectable()
export class PrismaService extends PrismaClient implements OnModuleInit, OnModuleDestroy {
  async onModuleInit() {
    await this.$connect();
    console.log('✅ Prisma connected to database');
  }

  async onModuleDestroy() {
    await this.$disconnect();
    console.log('👋 Prisma disconnected from database');
  }
}
```

### 2. TenantPrismaService

```typescript
// src/database/tenant-prisma.service.ts
import { Injectable } from '@nestjs/common';
import { PrismaService } from './prisma.service';

@Injectable()
export class TenantPrismaService {
  constructor(private readonly prisma: PrismaService) {}

  /**
   * Ejecuta una query en el schema del tenant
   */
  async executeInTenantSchema<T>(
    schemaName: string,
    callback: () => Promise<T>,
  ): Promise<T> {
    // Cambiar al schema del tenant
    await this.prisma.$executeRawUnsafe(`SET search_path TO ${schemaName}`);
    
    try {
      // Ejecutar callback
      const result = await callback();
      return result;
    } finally {
      // Volver al schema public
      await this.prisma.$executeRawUnsafe(`SET search_path TO public`);
    }
  }

  /**
   * Query raw en schema de tenant
   */
  async queryRaw<T>(schemaName: string, query: string, params: any[] = []): Promise<T> {
    return this.executeInTenantSchema(schemaName, async () => {
      return this.prisma.$queryRawUnsafe<T>(query, ...params);
    });
  }
}
```

### 3. AuthModule

```typescript
// src/modules/auth/auth.service.ts
import { Injectable, UnauthorizedException } from '@nestjs/common';
import { JwtService } from '@nestjs/jwt';
import { PrismaService } from '../../database/prisma.service';
import * as bcrypt from 'bcrypt';
import { LoginDto } from './dto/login.dto';
import { RegisterDto } from './dto/register.dto';

@Injectable()
export class AuthService {
  constructor(
    private readonly prisma: PrismaService,
    private readonly jwtService: JwtService,
  ) {}

  async login(dto: LoginDto) {
    // Buscar usuario
    const user = await this.prisma.user.findUnique({
      where: { email: dto.email },
      include: { tenant: true },
    });

    if (!user) {
      throw new UnauthorizedException('Credenciales inválidas');
    }

    // Verificar password
    const isPasswordValid = await bcrypt.compare(dto.password, user.password);
    if (!isPasswordValid) {
      throw new UnauthorizedException('Credenciales inválidas');
    }

    // Verificar que el tenant esté activo
    if (user.tenant && !user.tenant.isActive) {
      throw new UnauthorizedException('Tenant inactivo');
    }

    if (user.tenant && user.tenant.subscriptionStatus !== 'ACTIVE' && user.tenant.subscriptionStatus !== 'TRIAL') {
      throw new UnauthorizedException('Suscripción inactiva');
    }

    // Actualizar último login
    await this.prisma.user.update({
      where: { id: user.id },
      data: { lastLoginAt: new Date() },
    });

    // Generar JWT
    const payload = {
      sub: user.id,
      email: user.email,
      role: user.role,
      tenantId: user.tenantId,
    };

    const accessToken = this.jwtService.sign(payload);

    return {
      accessToken,
      user: {
        id: user.id,
        email: user.email,
        name: user.name,
        role: user.role,
        tenantId: user.tenantId,
      },
      tenant: user.tenant ? {
        id: user.tenant.id,
        name: user.tenant.name,
        slug: user.tenant.slug,
        type: user.tenant.type,
      } : null,
    };
  }

  async register(dto: RegisterDto) {
    // Verificar que el email no exista
    const existingUser = await this.prisma.user.findUnique({
      where: { email: dto.email },
    });

    if (existingUser) {
      throw new UnauthorizedException('Email ya registrado');
    }

    // Hashear password
    const hashedPassword = await bcrypt.hash(dto.password, 10);

    // Crear usuario
    const user = await this.prisma.user.create({
      data: {
        email: dto.email,
        password: hashedPassword,
        name: dto.name,
        role: 'PATIENT', // Por defecto
      },
    });

    // Generar JWT
    const payload = {
      sub: user.id,
      email: user.email,
      role: user.role,
      tenantId: user.tenantId,
    };

    const accessToken = this.jwtService.sign(payload);

    return {
      accessToken,
      user: {
        id: user.id,
        email: user.email,
        name: user.name,
        role: user.role,
      },
    };
  }

  async validateUser(userId: string) {
    return this.prisma.user.findUnique({
      where: { id: userId },
      include: { tenant: true },
    });
  }
}
```

```typescript
// src/modules/auth/strategies/jwt.strategy.ts
import { Injectable, UnauthorizedException } from '@nestjs/common';
import { PassportStrategy } from '@nestjs/passport';
import { ExtractJwt, Strategy } from 'passport-jwt';
import { ConfigService } from '@nestjs/config';
import { AuthService } from '../auth.service';

@Injectable()
export class JwtStrategy extends PassportStrategy(Strategy) {
  constructor(
    private readonly configService: ConfigService,
    private readonly authService: AuthService,
  ) {
    super({
      jwtFromRequest: ExtractJwt.fromAuthHeaderAsBearerToken(),
      ignoreExpiration: false,
      secretOrKey: configService.get('jwt.secret'),
    });
  }

  async validate(payload: any) {
    const user = await this.authService.validateUser(payload.sub);
    
    if (!user) {
      throw new UnauthorizedException();
    }

    return {
      id: user.id,
      email: user.email,
      role: user.role,
      tenantId: user.tenantId,
      tenant: user.tenant,
    };
  }
}
```

### 4. TenantsModule

```typescript
// src/modules/tenants/tenants.service.ts
import { Injectable, ConflictException } from '@nestjs/common';
import { PrismaService } from '../../database/prisma.service';
import { CreateTenantDto } from './dto/create-tenant.dto';
import * as fs from 'fs';
import * as path from 'path';
import * as bcrypt from 'bcrypt';

@Injectable()
export class TenantsService {
  constructor(private readonly prisma: PrismaService) {}

  async create(dto: CreateTenantDto) {
    // Generar slug único
    const slug = this.generateSlug(dto.name);
    
    // Verificar que el slug no exista
    const existingTenant = await this.prisma.tenant.findUnique({
      where: { slug },
    });

    if (existingTenant) {
      throw new ConflictException('Ya existe un tenant con ese nombre');
    }

    // Generar nombre de schema
    const schemaName = `tenant_${slug.replace(/-/g, '_')}`;

    // Crear tenant en tabla global
    const tenant = await this.prisma.tenant.create({
      data: {
        name: dto.name,
        slug,
        type: dto.type,
        email: dto.email,
        phone: dto.phone,
        schemaName,
        ownerId: dto.ownerId,
        ownerName: dto.ownerName,
        ownerEmail: dto.ownerEmail,
        subscriptionStatus: 'TRIAL',
        subscriptionPlan: 'STARTER',
        subscriptionExpiresAt: this.calculateTrialExpiration(),
        settings: this.getDefaultSettings(dto.type),
      },
    });

    try {
      // Crear schema en PostgreSQL
      await this.createTenantSchema(schemaName);

      // Crear tablas en el nuevo schema
      await this.createTenantTables(schemaName);

      // Crear usuario admin para el tenant
      await this.createTenantAdmin(tenant);

      return tenant;
    } catch (error) {
      // Rollback si algo falla
      await this.prisma.tenant.delete({ where: { id: tenant.id } });
      throw error;
    }
  }

  private async createTenantSchema(schemaName: string) {
    await this.prisma.$executeRawUnsafe(
      `CREATE SCHEMA IF NOT EXISTS ${schemaName}`
    );
  }

  private async createTenantTables(schemaName: string) {
    // Leer plantilla SQL
    const sqlTemplate = fs.readFileSync(
      path.join(__dirname, '../../../prisma/tenant-schema.sql'),
      'utf-8'
    );

    // Reemplazar {SCHEMA} con el nombre real
    const sql = sqlTemplate.replace(/\{SCHEMA\}/g, schemaName);

    // Ejecutar SQL
    await this.prisma.$executeRawUnsafe(sql);
  }

  private async createTenantAdmin(tenant: any) {
    const hashedPassword = await bcrypt.hash('admin123', 10);

    await this.prisma.user.create({
      data: {
        email: tenant.ownerEmail,
        password: hashedPassword,
        name: tenant.ownerName,
        role: 'TENANT_ADMIN',
        tenantId: tenant.id,
      },
    });
  }

  private getDefaultSettings(type: string) {
    return {
      language: 'es',
      currency: 'USD',
      dateFormat: 'DD/MM/YYYY',
      features: {
        appointments: true,
        medicalRecords: true,
        invoicing: true,
        inventory: false,
        reports: false,
        multiLocation: false,
        apiAccess: false,
        whiteLabel: false,
      },
      limits: {
        maxUsers: 5,
        maxPatients: 100,
        maxStorageGB: 1,
        maxApiCallsPerMonth: 1000,
      },
    };
  }

  private generateSlug(name: string): string {
    return name
      .toLowerCase()
      .normalize('NFD')
      .replace(/[\u0300-\u036f]/g, '')
      .replace(/[^a-z0-9]+/g, '-')
      .replace(/^-+|-+$/g, '');
  }

  private calculateTrialExpiration(): Date {
    const date = new Date();
    date.setDate(date.getDate() + 30); // 30 días de prueba
    return date;
  }
}
```

### 5. TenantGuard

```typescript
// src/common/guards/tenant.guard.ts
import { Injectable, CanActivate, ExecutionContext, ForbiddenException } from '@nestjs/common';
import { PrismaService } from '../../database/prisma.service';

@Injectable()
export class TenantGuard implements CanActivate {
  constructor(private readonly prisma: PrismaService) {}

  async canActivate(context: ExecutionContext): Promise<boolean> {
    const request = context.switchToHttp().getRequest();
    const user = request.user;

    // Super admin puede acceder a todo
    if (user.role === 'SUPER_ADMIN') {
      return true;
    }

    // Extraer tenantId del request
    const tenantId = this.extractTenantId(request);

    if (!tenantId) {
      throw new ForbiddenException('Tenant ID is required');
    }

    // Validar que el usuario pertenece al tenant
    if (user.tenantId !== tenantId) {
      throw new ForbiddenException('Access denied to this tenant');
    }

    // Obtener tenant y validar estado
    const tenant = await this.prisma.tenant.findUnique({
      where: { id: tenantId },
    });

    if (!tenant) {
      throw new ForbiddenException('Tenant not found');
    }

    if (!tenant.isActive) {
      throw new ForbiddenException('Tenant is inactive');
    }

    if (tenant.subscriptionStatus !== 'ACTIVE' && tenant.subscriptionStatus !== 'TRIAL') {
      throw new ForbiddenException('Tenant subscription is not active');
    }

    // Inyectar tenant en el request
    request.tenant = tenant;

    return true;
  }

  private extractTenantId(request: any): string | null {
    // Opción 1: Header
    if (request.headers['x-tenant-id']) {
      return request.headers['x-tenant-id'];
    }

    // Opción 2: Parámetro de ruta
    if (request.params.tenantId) {
      return request.params.tenantId;
    }

    // Opción 3: Del usuario autenticado
    if (request.user?.tenantId) {
      return request.user.tenantId;
    }

    return null;
  }
}
```

---

## 🎭 AOP (GUARDS, INTERCEPTORS, FILTERS, PIPES)

### 1. Guards

```typescript
// src/common/guards/jwt-auth.guard.ts
import { Injectable } from '@nestjs/common';
import { AuthGuard } from '@nestjs/passport';

@Injectable()
export class JwtAuthGuard extends AuthGuard('jwt') {}
```

```typescript
// src/common/guards/roles.guard.ts
import { Injectable, CanActivate, ExecutionContext } from '@nestjs/common';
import { Reflector } from '@nestjs/core';
import { UserRole } from '@prisma/client';

@Injectable()
export class RolesGuard implements CanActivate {
  constructor(private reflector: Reflector) {}

  canActivate(context: ExecutionContext): boolean {
    const requiredRoles = this.reflector.getAllAndOverride<UserRole[]>('roles', [
      context.getHandler(),
      context.getClass(),
    ]);

    if (!requiredRoles) {
      return true;
    }

    const { user } = context.switchToHttp().getRequest();
    return requiredRoles.some((role) => user.role === role);
  }
}
```

### 2. Interceptors

```typescript
// src/common/interceptors/logging.interceptor.ts
import { Injectable, NestInterceptor, ExecutionContext, CallHandler, Logger } from '@nestjs/common';
import { Observable } from 'rxjs';
import { tap } from 'rxjs/operators';

@Injectable()
export class LoggingInterceptor implements NestInterceptor {
  private readonly logger = new Logger(LoggingInterceptor.name);

  intercept(context: ExecutionContext, next: CallHandler): Observable<any> {
    const request = context.switchToHttp().getRequest();
    const method = request.method;
    const url = request.url;
    const now = Date.now();

    return next.handle().pipe(
      tap(() => {
        const responseTime = Date.now() - now;
        this.logger.log(`${method} ${url} - ${responseTime}ms`);
      }),
    );
  }
}
```

```typescript
// src/common/interceptors/transform.interceptor.ts
import { Injectable, NestInterceptor, ExecutionContext, CallHandler } from '@nestjs/common';
import { Observable } from 'rxjs';
import { map } from 'rxjs/operators';

export interface Response<T> {
  success: boolean;
  data: T;
  timestamp: string;
}

@Injectable()
export class TransformInterceptor<T> implements NestInterceptor<T, Response<T>> {
  intercept(context: ExecutionContext, next: CallHandler): Observable<Response<T>> {
    return next.handle().pipe(
      map(data => ({
        success: true,
        data,
        timestamp: new Date().toISOString(),
      })),
    );
  }
}
```

### 3. Filters

```typescript
// src/common/filters/http-exception.filter.ts
import { ExceptionFilter, Catch, ArgumentsHost, HttpException, HttpStatus, Logger } from '@nestjs/common';
import { Response } from 'express';

@Catch(HttpException)
export class HttpExceptionFilter implements ExceptionFilter {
  private readonly logger = new Logger(HttpExceptionFilter.name);

  catch(exception: HttpException, host: ArgumentsHost) {
    const ctx = host.switchToHttp();
    const response = ctx.getResponse<Response>();
    const request = ctx.getRequest();
    const status = exception.getStatus();
    const exceptionResponse = exception.getResponse();

    const errorResponse = {
      success: false,
      statusCode: status,
      timestamp: new Date().toISOString(),
      path: request.url,
      method: request.method,
      message: typeof exceptionResponse === 'string' 
        ? exceptionResponse 
        : (exceptionResponse as any).message || exception.message,
      error: typeof exceptionResponse === 'object' 
        ? (exceptionResponse as any).error 
        : 'Error',
    };

    this.logger.error(
      `${request.method} ${request.url} - Status: ${status} - Message: ${errorResponse.message}`,
    );

    response.status(status).json(errorResponse);
  }
}
```

### 4. Decoradores Personalizados

```typescript
// src/common/decorators/current-user.decorator.ts
import { createParamDecorator, ExecutionContext } from '@nestjs/common';

export const CurrentUser = createParamDecorator(
  (data: unknown, ctx: ExecutionContext) => {
    const request = ctx.switchToHttp().getRequest();
    return request.user;
  },
);
```

```typescript
// src/common/decorators/current-tenant.decorator.ts
import { createParamDecorator, ExecutionContext } from '@nestjs/common';

export const CurrentTenant = createParamDecorator(
  (data: unknown, ctx: ExecutionContext) => {
    const request = ctx.switchToHttp().getRequest();
    return request.tenant;
  },
);
```

```typescript
// src/common/decorators/roles.decorator.ts
import { SetMetadata } from '@nestjs/common';
import { UserRole } from '@prisma/client';

export const Roles = (...roles: UserRole[]) => SetMetadata('roles', roles);
```

---

## 📝 PATRONES DE DESARROLLO

### Ejemplo Completo: PatientsModule

```typescript
// src/modules/patients/patients.controller.ts
import { Controller, Get, Post, Put, Delete, Body, Param, UseGuards } from '@nestjs/common';
import { ApiTags, ApiBearerAuth, ApiOperation } from '@nestjs/swagger';
import { PatientsService } from './patients.service';
import { CreatePatientDto } from './dto/create-patient.dto';
import { UpdatePatientDto } from './dto/update-patient.dto';
import { JwtAuthGuard } from '../../common/guards/jwt-auth.guard';
import { TenantGuard } from '../../common/guards/tenant.guard';
import { RolesGuard } from '../../common/guards/roles.guard';
import { Roles } from '../../common/decorators/roles.decorator';
import { CurrentUser } from '../../common/decorators/current-user.decorator';
import { CurrentTenant } from '../../common/decorators/current-tenant.decorator';

@ApiTags('patients')
@ApiBearerAuth()
@Controller('tenants/:tenantId/patients')
@UseGuards(JwtAuthGuard, TenantGuard, RolesGuard)
export class PatientsController {
  constructor(private readonly patientsService: PatientsService) {}

  @Post()
  @Roles('TENANT_ADMIN', 'DOCTOR', 'STAFF')
  @ApiOperation({ summary: 'Crear nuevo paciente' })
  async create(
    @Body() dto: CreatePatientDto,
    @CurrentTenant() tenant: any,
  ) {
    return this.patientsService.create(tenant.schemaName, dto);
  }

  @Get()
  @Roles('TENANT_ADMIN', 'DOCTOR', 'STAFF')
  @ApiOperation({ summary: 'Listar todos los pacientes' })
  async findAll(@CurrentTenant() tenant: any) {
    return this.patientsService.findAll(tenant.schemaName);
  }

  @Get(':id')
  @Roles('TENANT_ADMIN', 'DOCTOR', 'STAFF')
  @ApiOperation({ summary: 'Obtener paciente por ID' })
  async findOne(
    @Param('id') id: string,
    @CurrentTenant() tenant: any,
  ) {
    return this.patientsService.findOne(tenant.schemaName, id);
  }

  @Put(':id')
  @Roles('TENANT_ADMIN', 'DOCTOR', 'STAFF')
  @ApiOperation({ summary: 'Actualizar paciente' })
  async update(
    @Param('id') id: string,
    @Body() dto: UpdatePatientDto,
    @CurrentTenant() tenant: any,
  ) {
    return this.patientsService.update(tenant.schemaName, id, dto);
  }

  @Delete(':id')
  @Roles('TENANT_ADMIN')
  @ApiOperation({ summary: 'Eliminar paciente' })
  async remove(
    @Param('id') id: string,
    @CurrentTenant() tenant: any,
  ) {
    return this.patientsService.remove(tenant.schemaName, id);
  }
}
```

```typescript
// src/modules/patients/patients.service.ts
import { Injectable, NotFoundException } from '@nestjs/common';
import { TenantPrismaService } from '../../database/tenant-prisma.service';
import { CreatePatientDto } from './dto/create-patient.dto';
import { UpdatePatientDto } from './dto/update-patient.dto';

@Injectable()
export class PatientsService {
  constructor(private readonly tenantPrisma: TenantPrismaService) {}

  async create(schemaName: string, dto: CreatePatientDto) {
    const query = `
      INSERT INTO ${schemaName}.patients (
        first_name, last_name, email, phone, identification_number,
        date_of_birth, gender, address, city
      ) VALUES ($1, $2, $3, $4, $5, $6, $7, $8, $9)
      RETURNING *
    `;

    const result = await this.tenantPrisma.queryRaw<any[]>(schemaName, query, [
      dto.firstName,
      dto.lastName,
      dto.email,
      dto.phone,
      dto.identificationNumber,
      dto.dateOfBirth,
      dto.gender,
      dto.address,
      dto.city,
    ]);

    return result[0];
  }

  async findAll(schemaName: string) {
    const query = `
      SELECT * FROM ${schemaName}.patients
      WHERE is_active = true
      ORDER BY created_at DESC
    `;

    return this.tenantPrisma.queryRaw<any[]>(schemaName, query);
  }

  async findOne(schemaName: string, id: string) {
    const query = `
      SELECT * FROM ${schemaName}.patients
      WHERE id = $1 AND is_active = true
    `;

    const result = await this.tenantPrisma.queryRaw<any[]>(schemaName, query, [id]);

    if (result.length === 0) {
      throw new NotFoundException('Paciente no encontrado');
    }

    return result[0];
  }

  async update(schemaName: string, id: string, dto: UpdatePatientDto) {
    const query = `
      UPDATE ${schemaName}.patients
      SET first_name = $1, last_name = $2, email = $3, phone = $4,
          address = $5, city = $6, updated_at = NOW()
      WHERE id = $7 AND is_active = true
      RETURNING *
    `;

    const result = await this.tenantPrisma.queryRaw<any[]>(schemaName, query, [
      dto.firstName,
      dto.lastName,
      dto.email,
      dto.phone,
      dto.address,
      dto.city,
      id,
    ]);

    if (result.length === 0) {
      throw new NotFoundException('Paciente no encontrado');
    }

    return result[0];
  }

  async remove(schemaName: string, id: string) {
    // Soft delete
    const query = `
      UPDATE ${schemaName}.patients
      SET is_active = false, updated_at = NOW()
      WHERE id = $1
      RETURNING *
    `;

    const result = await this.tenantPrisma.queryRaw<any[]>(schemaName, query, [id]);

    if (result.length === 0) {
      throw new NotFoundException('Paciente no encontrado');
    }

    return { message: 'Paciente eliminado correctamente' };
  }
}
```

```typescript
// src/modules/patients/dto/create-patient.dto.ts
import { IsString, IsEmail, IsNotEmpty, IsDateString, IsIn, IsOptional } from 'class-validator';
import { ApiProperty } from '@nestjs/swagger';

export class CreatePatientDto {
  @ApiProperty({ example: 'Juan' })
  @IsString()
  @IsNotEmpty()
  firstName: string;

  @ApiProperty({ example: 'Pérez' })
  @IsString()
  @IsNotEmpty()
  lastName: string;

  @ApiProperty({ example: 'juan.perez@example.com' })
  @IsEmail()
  email: string;

  @ApiProperty({ example: '+51 999 888 777' })
  @IsString()
  phone: string;

  @ApiProperty({ example: '12345678' })
  @IsString()
  @IsNotEmpty()
  identificationNumber: string;

  @ApiProperty({ example: '1990-01-15' })
  @IsDateString()
  dateOfBirth: string;

  @ApiProperty({ example: 'M', enum: ['M', 'F'] })
  @IsIn(['M', 'F'])
  gender: string;

  @ApiProperty({ example: 'Av. Principal 123', required: false })
  @IsOptional()
  @IsString()
  address?: string;

  @ApiProperty({ example: 'Lima', required: false })
  @IsOptional()
  @IsString()
  city?: string;
}
```

---

## ✅ CHECKLIST DE IMPLEMENTACIÓN

### Fase 0: Setup (Semana 1)

- [ ] Instalar dependencias
- [ ] Configurar Docker Compose
- [ ] Crear `.env` y `.env.example`
- [ ] Configurar `configuration.ts` y `validation.schema.ts`
- [ ] Configurar [main.ts](file:///c:/REPOSITORIOS%20GITHUB/Clinica%20Dental/API-ClinicaDental/src/main.ts) con pipes, filters, interceptors
- [ ] Crear `PrismaService`
- [ ] Crear schema de Prisma (tablas globales)
- [ ] Ejecutar primera migración
- [ ] Crear `tenant-schema.sql`

### Fase 1: Auth y Tenants (Semana 2)

- [ ] Implementar `AuthModule`
  - [ ] `AuthService` con login/register
  - [ ] `JwtStrategy`
  - [ ] `JwtAuthGuard`
  - [ ] DTOs de login/register
- [ ] Implementar `TenantsModule`
  - [ ] `TenantsService` con creación de schemas
  - [ ] `TenantsController`
  - [ ] DTOs de create/update tenant
- [ ] Implementar `TenantPrismaService`
- [ ] Implementar `TenantGuard`
- [ ] Implementar `RolesGuard`
- [ ] Crear decoradores (`@CurrentUser`, `@CurrentTenant`, `@Roles`)

### Fase 2: Módulos de Negocio (Semanas 3-4)

- [ ] Implementar `PatientsModule`
  - [ ] Controller con CRUD
  - [ ] Service con queries en schema de tenant
  - [ ] DTOs
- [ ] Implementar `AppointmentsModule`
- [ ] Implementar `MedicalRecordsModule`
- [ ] Implementar `InvoicesModule`

### Fase 3: Suscripciones (Semana 5)

- [ ] Implementar `SubscriptionsModule`
- [ ] Webhooks de Stripe
- [ ] Validación de estado de suscripción

### Fase 4: Testing y Deploy (Semana 6)

- [ ] Tests unitarios
- [ ] Tests E2E
- [ ] Documentación Swagger
- [ ] CI/CD con GitHub Actions
- [ ] Deploy a Render/Railway

---

**Preparado por:** Arquitectura de Software  
**Última actualización:** 27 de Noviembre, 2025
