# TECHNICAL ARCHITECTURE

## Deployment
اعتماد Cloud ERP كخيار أساسي:
- تطبيق ويب مركزي.
- Backend API مركزي.
- قاعدة بيانات مركزية.
- وصول آمن للفروع والمستخدمين عبر الإنترنت.
- تصميم يسمح بإضافة تطبيق موبايل أو عميل Desktop لاحقاً.
- لا تفترض Offline Mode في البداية؛ يدرس كميزة مستقلة لاحقاً.

## Technology direction
الخيار المبدئي الموصى به:
- Frontend: Next.js + React + TypeScript.
- Backend: ASP.NET Core Web API + C#.
- ORM: Entity Framework Core.
- Database: PostgreSQL أو SQL Server، ويجب حسم خيار واحد قبل بدء migrations الإنتاجية.
- API: REST.
- Tests: Unit + Integration + End-to-End بحسب الحاجة.

لا تغيّر هذه الخيارات دون ADR (Architecture Decision Record) وموافقة.

## Architectural principles
- Modular Monolith كبداية، وليس Microservices مبكراً.
- فصل Presentation عن Application/Business Logic وInfrastructure.
- وحدات مستقلة منطقياً بحدود واضحة.
- DTOs للـ API وعدم كشف Entities مباشرة.
- Validation في الخادم، وليس الواجهة فقط.
- Database transactions للعمليات المترابطة.
- Idempotency لمنع تكرار تنفيذ الطلبات الحساسة.
- Centralized error handling and logging.
- API versioning عند الحاجة.
- Background jobs للمهام المجدولة عند الحاجة.
- File storage آمن للمرفقات والنسخ الاحتياطية.

## Suggested logical modules
Identity & Access، Company، Localization، Currency، Accounting، Treasury، Inventory، Purchasing، Sales، Reporting، Branches، POS، Assets، HR، Manufacturing، Integrations.

## Environments
- Development.
- Testing/Staging.
- Production.

يجب ألا تستخدم قاعدة بيانات الإنتاج للتجارب. استخدم إعدادات وأسراراً منفصلة لكل بيئة.
