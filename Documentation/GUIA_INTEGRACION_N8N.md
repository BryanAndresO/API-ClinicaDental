# 🔗 Guía de Integración con n8n - Automatización de Workflows

**Proyecto:** Sistema SaaS Multi-Tenant  
**Herramienta:** n8n (Workflow Automation)  
**Fecha:** 27 de Noviembre, 2025  
**Versión:** 2.0

---

## 📋 ÍNDICE

1. [¿Qué es n8n?](#qué-es-n8n)
2. [Arquitectura de Integración](#arquitectura-de-integración)
3. [Preparación del Backend](#preparación-del-backend)
4. [Webhooks](#webhooks)
5. [Eventos Internos](#eventos-internos)
6. [Ejemplos de Workflows](#ejemplos-de-workflows)
7. [Mejores Prácticas](#mejores-prácticas)

---

## 🤖 ¿QUÉ ES N8N?

**n8n** es una herramienta de automatización de workflows open-source que permite conectar diferentes aplicaciones y servicios sin código.

### Ventajas para este Proyecto

✅ **Open Source:** Sin límites de workflows o ejecuciones  
✅ **Self-hosted:** Control total de datos (importante para HIPAA/GDPR)  
✅ **Visual:** Editor drag-and-drop para workflows  
✅ **Extensible:** Webhooks, API calls, custom nodes  
✅ **Escalable:** Puede ejecutar miles de workflows  

### Casos de Uso

1. **Recordatorios Automáticos:**
   - Enviar SMS/Email 24h antes de una cita
   - Recordatorio de pago de suscripción

2. **Sincronización de Datos:**
   - Exportar pacientes a Google Sheets
   - Backup automático a Dropbox

3. **Notificaciones:**
   - Notificar al doctor cuando llega un paciente
   - Alertas de suscripción próxima a vencer

4. **Integraciones:**
   - Conectar con WhatsApp Business API
   - Integrar con sistemas de facturación externos

---

## 🏗️ ARQUITECTURA DE INTEGRACIÓN

```
┌─────────────────────────────────────────────────────────┐
│                    APLICACIÓN                           │
│                                                         │
│  ┌──────────────┐         ┌──────────────┐            │
│  │   Frontend   │         │   Backend    │            │
│  │   (Next.js)  │◄───────►│   (NestJS)   │            │
│  └──────────────┘         └──────┬───────┘            │
│                                   │                     │
└───────────────────────────────────┼─────────────────────┘
                                    │
                                    │ Webhooks / API REST
                                    │
                    ┌───────────────▼────────────────┐
                    │                                │
                    │          n8n Server            │
                    │    (Workflow Automation)       │
                    │                                │
                    └───────────────┬────────────────┘
                                    │
                    ┌───────────────┼────────────────┐
                    │               │                │
            ┌───────▼──────┐  ┌────▼─────┐  ┌──────▼──────┐
            │   SendGrid   │  │ WhatsApp │  │   Stripe    │
            │   (Email)    │  │   API    │  │  (Pagos)    │
            └──────────────┘  └──────────┘  └─────────────┘
```

### Flujo de Integración

1. **Backend → n8n (Webhooks):**
   - Backend envía eventos a n8n cuando ocurre algo importante
   - Ejemplo: "Nueva cita creada" → n8n envía recordatorio

2. **n8n → Backend (API REST):**
   - n8n consulta/modifica datos vía API
   - Ejemplo: n8n obtiene lista de citas del día

3. **n8n → Servicios Externos:**
   - n8n se conecta con SendGrid, WhatsApp, etc.
   - Ejemplo: Enviar email de recordatorio

---

## 🔧 PREPARACIÓN DEL BACKEND

### 1. API REST Limpia y Documentada

**Requisitos:**
- ✅ Endpoints RESTful estándar
- ✅ Documentación Swagger completa
- ✅ Autenticación con API Keys (para n8n)
- ✅ Rate limiting
- ✅ Respuestas consistentes

**Ejemplo de Endpoint Documentado:**

```typescript
// src/modules/appointments/appointments.controller.ts
import { Controller, Get, Query, UseGuards } from '@nestjs/common';
import { ApiTags, ApiBearerAuth, ApiOperation, ApiQuery } from '@nestjs/swagger';
import { AppointmentsService } from './appointments.service';
import { JwtAuthGuard } from '../../common/guards/jwt-auth.guard';
import { TenantGuard } from '../../common/guards/tenant.guard';
import { CurrentTenant } from '../../common/decorators/current-tenant.decorator';

@ApiTags('appointments')
@ApiBearerAuth()
@Controller('tenants/:tenantId/appointments')
@UseGuards(JwtAuthGuard, TenantGuard)
export class AppointmentsController {
  constructor(private readonly appointmentsService: AppointmentsService) {}

  @Get('today')
  @ApiOperation({ 
    summary: 'Obtener citas del día',
    description: 'Retorna todas las citas programadas para hoy. Útil para workflows de n8n.'
  })
  @ApiQuery({ name: 'status', required: false, enum: ['scheduled', 'confirmed', 'completed'] })
  async getTodayAppointments(
    @CurrentTenant() tenant: any,
    @Query('status') status?: string,
  ) {
    return this.appointmentsService.getTodayAppointments(tenant.schemaName, status);
  }

  @Get('upcoming')
  @ApiOperation({ 
    summary: 'Obtener próximas citas',
    description: 'Retorna citas de las próximas 24 horas. Para enviar recordatorios automáticos.'
  })
  async getUpcomingAppointments(@CurrentTenant() tenant: any) {
    return this.appointmentsService.getUpcomingAppointments(tenant.schemaName);
  }
}
```

### 2. Autenticación con API Keys

**Para que n8n pueda acceder a la API:**

```typescript
// src/common/guards/api-key.guard.ts
import { Injectable, CanActivate, ExecutionContext, UnauthorizedException } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';

@Injectable()
export class ApiKeyGuard implements CanActivate {
  constructor(private readonly configService: ConfigService) {}

  canActivate(context: ExecutionContext): boolean {
    const request = context.switchToHttp().getRequest();
    const apiKey = request.headers['x-api-key'];

    if (!apiKey) {
      throw new UnauthorizedException('API Key is required');
    }

    const validApiKey = this.configService.get('API_KEY');

    if (apiKey !== validApiKey) {
      throw new UnauthorizedException('Invalid API Key');
    }

    return true;
  }
}
```

```typescript
// Uso en controladores para n8n
@Controller('api/public/appointments')
@UseGuards(ApiKeyGuard)  // ← Autenticación con API Key
export class PublicAppointmentsController {
  @Get('upcoming')
  async getUpcoming() {
    // n8n puede acceder con API Key
  }
}
```

---

## 📨 WEBHOOKS

### 1. WebhooksModule

```typescript
// src/modules/webhooks/webhooks.module.ts
import { Module } from '@nestjs/common';
import { WebhooksController } from './webhooks.controller';
import { WebhooksService } from './webhooks.service';

@Module({
  controllers: [WebhooksController],
  providers: [WebhooksService],
  exports: [WebhooksService],
})
export class WebhooksModule {}
```

### 2. WebhooksService

```typescript
// src/modules/webhooks/webhooks.service.ts
import { Injectable, Logger } from '@nestjs/common';
import axios from 'axios';

@Injectable()
export class WebhooksService {
  private readonly logger = new Logger(WebhooksService.name);

  /**
   * Enviar evento a n8n
   */
  async sendToN8n(webhookUrl: string, event: string, data: any) {
    try {
      const payload = {
        event,
        data,
        timestamp: new Date().toISOString(),
      };

      await axios.post(webhookUrl, payload, {
        headers: {
          'Content-Type': 'application/json',
        },
      });

      this.logger.log(`Webhook sent: ${event}`);
    } catch (error) {
      this.logger.error(`Failed to send webhook: ${error.message}`);
      // No lanzar error para no romper el flujo principal
    }
  }

  /**
   * Enviar evento de nueva cita
   */
  async sendAppointmentCreated(appointment: any) {
    const webhookUrl = process.env.N8N_WEBHOOK_URL_APPOINTMENT_CREATED;
    
    if (!webhookUrl) {
      this.logger.warn('N8N_WEBHOOK_URL_APPOINTMENT_CREATED not configured');
      return;
    }

    await this.sendToN8n(webhookUrl, 'appointment.created', appointment);
  }

  /**
   * Enviar evento de cita próxima (24h antes)
   */
  async sendAppointmentReminder(appointment: any) {
    const webhookUrl = process.env.N8N_WEBHOOK_URL_APPOINTMENT_REMINDER;
    
    if (!webhookUrl) {
      return;
    }

    await this.sendToN8n(webhookUrl, 'appointment.reminder', appointment);
  }
}
```

### 3. Integrar Webhooks en Servicios

```typescript
// src/modules/appointments/appointments.service.ts
import { Injectable } from '@nestjs/common';
import { WebhooksService } from '../webhooks/webhooks.service';

@Injectable()
export class AppointmentsService {
  constructor(
    private readonly webhooksService: WebhooksService,
  ) {}

  async create(schemaName: string, dto: CreateAppointmentDto) {
    // Crear cita en base de datos
    const appointment = await this.createInDatabase(schemaName, dto);

    // Enviar webhook a n8n
    await this.webhooksService.sendAppointmentCreated(appointment);

    return appointment;
  }
}
```

---

## 📢 EVENTOS INTERNOS

### 1. EventEmitter (Alternativa a RxJS)

```typescript
// src/modules/appointments/appointments.service.ts
import { Injectable } from '@nestjs/common';
import { EventEmitter2 } from '@nestjs/event-emitter';

@Injectable()
export class AppointmentsService {
  constructor(
    private readonly eventEmitter: EventEmitter2,
  ) {}

  async create(schemaName: string, dto: CreateAppointmentDto) {
    const appointment = await this.createInDatabase(schemaName, dto);

    // Emitir evento interno
    this.eventEmitter.emit('appointment.created', appointment);

    return appointment;
  }
}
```

### 2. Event Listeners

```typescript
// src/modules/webhooks/webhooks.listener.ts
import { Injectable } from '@nestjs/common';
import { OnEvent } from '@nestjs/event-emitter';
import { WebhooksService } from './webhooks.service';

@Injectable()
export class WebhooksListener {
  constructor(private readonly webhooksService: WebhooksService) {}

  @OnEvent('appointment.created')
  async handleAppointmentCreated(appointment: any) {
    await this.webhooksService.sendAppointmentCreated(appointment);
  }

  @OnEvent('appointment.cancelled')
  async handleAppointmentCancelled(appointment: any) {
    // Enviar notificación de cancelación
  }

  @OnEvent('subscription.expired')
  async handleSubscriptionExpired(tenant: any) {
    // Notificar al tenant que su suscripción expiró
  }
}
```

### 3. Configurar EventEmitter

```bash
npm install @nestjs/event-emitter
```

```typescript
// src/app.module.ts
import { Module } from '@nestjs/common';
import { EventEmitterModule } from '@nestjs/event-emitter';

@Module({
  imports: [
    EventEmitterModule.forRoot(),
    // ... otros módulos
  ],
})
export class AppModule {}
```

---

## 🔄 EJEMPLOS DE WORKFLOWS EN N8N

### Workflow 1: Recordatorio de Citas (24h antes)

```
┌─────────────────┐
│   Cron Trigger  │  ← Ejecutar cada hora
│   (Every hour)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   HTTP Request  │  ← GET /api/appointments/upcoming
│   (Get upcoming │
│   appointments) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   Filter        │  ← Solo citas en 24h
│   (24h window)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   SendGrid      │  ← Enviar email
│   (Send email)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   Twilio        │  ← Enviar SMS (opcional)
│   (Send SMS)    │
└─────────────────┘
```

**Configuración en n8n:**

1. **Cron Trigger:**
   - Interval: Every 1 hour

2. **HTTP Request:**
   - Method: GET
   - URL: `https://tu-api.com/api/v1/tenants/{tenantId}/appointments/upcoming`
   - Authentication: Bearer Token (JWT)

3. **Filter:**
   - Condition: `{{ $json.date }} === {{ $now.plus({ hours: 24 }).toISO() }}`

4. **SendGrid:**
   - To: `{{ $json.patientEmail }}`
   - Subject: "Recordatorio de cita"
   - Body: Template con datos de la cita

---

### Workflow 2: Sincronización de Pacientes a Google Sheets

```
┌─────────────────┐
│  Webhook        │  ← Recibir evento "patient.created"
│  (n8n webhook)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Google Sheets  │  ← Agregar fila con datos del paciente
│  (Append row)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Slack          │  ← Notificar al equipo (opcional)
│  (Send message) │
└─────────────────┘
```

**Configuración:**

1. **Webhook:**
   - URL: `https://n8n.tu-dominio.com/webhook/patient-created`
   - Method: POST

2. **Google Sheets:**
   - Spreadsheet: "Pacientes"
   - Sheet: "Hoja1"
   - Columns: Nombre, Email, Teléfono, Fecha de registro

---

### Workflow 3: Notificación de Suscripción Próxima a Vencer

```
┌─────────────────┐
│   Cron Trigger  │  ← Ejecutar diariamente
│   (Daily 9am)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   HTTP Request  │  ← GET /api/subscriptions/expiring-soon
│   (Get expiring │
│   subscriptions)│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   Filter        │  ← Solo suscripciones en 7 días
│   (7 days)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   SendGrid      │  ← Enviar email al tenant
│   (Send email)  │
└─────────────────┘
```

---

## ✅ MEJORES PRÁCTICAS

### 1. Seguridad

✅ **Autenticación:**
- Usar API Keys para endpoints públicos de n8n
- JWT para endpoints internos
- Validar origen de webhooks

✅ **Rate Limiting:**
```typescript
@Throttle(100, 60)  // 100 requests por minuto
@Controller('api/public')
export class PublicController {}
```

✅ **Validación de Payloads:**
```typescript
@Post('webhooks/n8n')
async handleN8nWebhook(@Body() payload: N8nWebhookDto) {
  // Validar con class-validator
}
```

### 2. Manejo de Errores

✅ **No romper flujo principal:**
```typescript
async sendWebhook(url: string, data: any) {
  try {
    await axios.post(url, data);
  } catch (error) {
    this.logger.error('Webhook failed:', error);
    // NO lanzar error
  }
}
```

✅ **Retry automático:**
```typescript
async sendWebhookWithRetry(url: string, data: any, retries = 3) {
  for (let i = 0; i < retries; i++) {
    try {
      await axios.post(url, data);
      return;
    } catch (error) {
      if (i === retries - 1) throw error;
      await this.sleep(1000 * (i + 1)); // Backoff exponencial
    }
  }
}
```

### 3. Logging

✅ **Registrar todos los webhooks:**
```typescript
async sendWebhook(url: string, event: string, data: any) {
  this.logger.log(`Sending webhook: ${event} to ${url}`);
  
  try {
    await axios.post(url, data);
    this.logger.log(`Webhook sent successfully: ${event}`);
  } catch (error) {
    this.logger.error(`Webhook failed: ${event}`, error);
  }
}
```

### 4. Testing

✅ **Endpoint de prueba:**
```typescript
@Post('webhooks/test')
async testWebhook(@Body() payload: any) {
  this.logger.log('Test webhook received:', payload);
  return { success: true, received: payload };
}
```

### 5. Documentación

✅ **Documentar todos los webhooks en Swagger:**
```typescript
@ApiOperation({
  summary: 'Webhook para n8n',
  description: `
    Este endpoint recibe eventos de n8n.
    
    Eventos soportados:
    - appointment.created
    - appointment.cancelled
    - patient.created
    
    Payload esperado:
    {
      "event": "appointment.created",
      "data": { ... },
      "timestamp": "2025-11-27T00:00:00Z"
    }
  `
})
```

---

## 📊 VARIABLES DE ENTORNO

```bash
# .env

# n8n Webhooks URLs
N8N_WEBHOOK_URL_APPOINTMENT_CREATED=https://n8n.tu-dominio.com/webhook/appointment-created
N8N_WEBHOOK_URL_APPOINTMENT_REMINDER=https://n8n.tu-dominio.com/webhook/appointment-reminder
N8N_WEBHOOK_URL_SUBSCRIPTION_EXPIRING=https://n8n.tu-dominio.com/webhook/subscription-expiring

# API Key para n8n
API_KEY=your-super-secret-api-key-for-n8n
```

---

## 🎯 CHECKLIST DE IMPLEMENTACIÓN

### Fase 1: Preparación (Semana 1)

- [ ] Documentar API con Swagger
- [ ] Implementar autenticación con API Keys
- [ ] Crear endpoints públicos para n8n
- [ ] Configurar rate limiting

### Fase 2: Webhooks (Semana 2)

- [ ] Implementar `WebhooksModule`
- [ ] Implementar `WebhooksService`
- [ ] Integrar webhooks en servicios
- [ ] Configurar variables de entorno

### Fase 3: Eventos (Semana 3)

- [ ] Instalar `@nestjs/event-emitter`
- [ ] Implementar event listeners
- [ ] Emitir eventos en servicios
- [ ] Testing de eventos

### Fase 4: n8n Setup (Semana 4)

- [ ] Instalar n8n (self-hosted o cloud)
- [ ] Crear workflows de prueba
- [ ] Conectar con API
- [ ] Testing end-to-end

### Fase 5: Workflows Productivos (Mes 2-3)

- [ ] Recordatorios de citas
- [ ] Sincronización de datos
- [ ] Notificaciones
- [ ] Integraciones externas

---

## 🚀 PRÓXIMOS PASOS

1. **Implementar endpoints públicos** para n8n
2. **Configurar webhooks** en servicios críticos
3. **Instalar n8n** (self-hosted recomendado)
4. **Crear primer workflow** de prueba
5. **Documentar workflows** para el equipo

---

**Preparado por:** Arquitectura de Software  
**Última actualización:** 27 de Noviembre, 2025
