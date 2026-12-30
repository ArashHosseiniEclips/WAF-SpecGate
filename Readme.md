<img width="1280" height="820" alt="workflow" src="https://github.com/user-attachments/assets/ec128c66-8d62-45ba-a70b-bc02f19fa371" />

# WAF-SpecGate

**MCP-driven API onboarding for F5 BIG-IP Advanced WAF.**

From a Jira Service Portal request to an approved WAF policy change: validate an OpenAPI 3 JSON specification, generate a standardized Excel workbook for review, and apply the approved change to F5 BIG-IP.

![WAF-SpecGate workflow: Jira intake, MCP tool calls, Python processing, human approval, and F5 WAF deployment. Live traffic follows a separate path through the BIG-IP virtual server.](docs/workflow.gif)

[View the static diagram](docs/workflow.png)

## Reference architecture

The diagram shows the **proposed workflow**. It separates policy management from live API traffic. Product and protocol support should be verified on the target BIG-IP release before deployment.

### Control plane — ticket to approved policy change

1. **Intake.** The requester opens a Jira Service Portal ticket and attaches an OpenAPI 3 JSON file. Jira is the request record; Confluence is the source of runbooks and supporting documentation, not a ticket-routing hop.
2. **Gather context through MCP.** The Analyst Agent runs in an MCP host. An Atlassian MCP connection can read permitted Jira and Confluence context. For Atlassian Cloud, Rovo MCP is one option; verify attachment access separately for your environment.
3. **Process through MCP.** A separate MCP client in the host connects to the SpecGate MCP server. The server exposes scoped tools that invoke Python to validate the input, generate the standardized `.xlsx` workbook, and prepare a proposed policy change. MCP is the tool interface; Python does the validation and transformation. If Python is deployed as a separate service, that backend call can use REST independently of MCP.
4. **Review.** An authorized reviewer checks the workbook, proposed change, and target environment. The deployment service must verify that approval is for that exact change and target. The agent is not the approver.
5. **Apply and verify.** The MCP deploy tool verifies approval before sending the change to the F5 management endpoint through a restricted management firewall. Verify that the WAF policy is associated with the intended virtual server (VIP), then record the outcome and change reference in Jira. The Excel workbook is a review artifact, not an assumed native F5 import format; the F5 adapter uses a format supported by the target deployment.

### Data plane — live API traffic

`API client → BIG-IP virtual server (VIP / load balancing + attached WAF policy) → backend pool`

Jira, Confluence, MCP, the agent, and the management firewall shown above are not hops in this live request path. Any perimeter firewall in your actual network is separate from the management firewall in this diagram. This diagram shows the REST/OpenAPI onboarding path. Native gRPC services typically use Protocol Buffer (`.proto`) definitions; validate HTTP/2 transport and WAF inspection coverage for your exact F5 product, release, and configuration before treating gRPC as supported.

## Deployment safeguards

- Treat ticket text, attachments, and Confluence pages as untrusted data. They should not grant tool permissions or override approval rules.
- Separate read/prepare permissions from deploy permissions. Use least-privilege service credentials and restrict access to the F5 management interface.
- Test in staging, keep the previous policy revision available for rollback, and log the ticket ID, target VIP, and applied policy revision.

=================================================================================================================================================================================================
# 🛡️ WAF-SpecGate
### معماری هوشمند اتوماسیون API Security و مدیریت WAF در F5 BIG-IP با استفاده از MCP و AI Agent

---

## 📌 معرفی پروژه (Overview)

**WAF-SpecGate** یک Reference Architecture برای خودکارسازی فرآیند API Security Onboarding و مدیریت WAF Policy در بستر F5 BIG-IP است.

در این معماری، با ترکیب فناوری‌های **AI Agent، Model Context Protocol (MCP) و Python Automation**، فرآیند دریافت مشخصات API، تحلیل امنیتی، آماده‌سازی تغییرات WAF، بررسی و تأیید انسانی و در نهایت اعمال تغییرات روی F5 BIG-IP به‌صورت ساختاریافته مدیریت می‌شود.

هدف اصلی این معماری، کاهش عملیات دستی، استانداردسازی فرآیند Onboarding API و ایجاد یک مکانیزم کنترل‌شده برای مدیریت تغییرات امنیتی است.

---

## 🏗️ معماری کلی سیستم (Architecture Overview)

معماری WAF-SpecGate از دو بخش اصلی تشکیل شده است:

### 1. Control Plane

مسئول مدیریت فرآیند API Onboarding، تحلیل درخواست‌ها، اعتبارسنجی OpenAPI، آماده‌سازی WAF Policy، دریافت تأییدیه و اعمال تغییرات روی F5 BIG-IP است.

### 2. Data Plane

مسئول پردازش ترافیک واقعی API و اعمال WAF Policy روی درخواست‌های ورودی کاربران است.

### Architecture Diagram

![WAF-SpecGate Architecture](diagrams/waf-specgate-architecture.png)

---

## 🔄 جریان کاری Control Plane (Control Plane Workflow)

فرآیند مدیریت و اعمال تغییرات امنیتی در چند مرحله انجام می‌شود.

### مرحله 1: دریافت درخواست API (Client Request)

فرآیند با دریافت یک API Specification در قالب OpenAPI 3.x JSON آغاز می‌شود.

این فایل شامل اطلاعاتی مانند موارد زیر است:

- API Endpoints
- HTTP Methods
- Request / Response Schemas
- Parameters
- API Paths

این اطلاعات مبنای تحلیل و آماده‌سازی تغییرات امنیتی قرار می‌گیرند.

### مرحله 2: ثبت درخواست در Jira (Jira Service Portal)

درخواست Onboarding از طریق Jira Service Management ثبت می‌شود.

اطلاعات مربوط به درخواست شامل موارد زیر است:

- API Specification
- مستندات فنی
- فایل‌های Attachment
- اطلاعات Change Request

Jira به‌عنوان مرجع ثبت درخواست و مدیریت چرخه تغییرات (Change Management) استفاده می‌شود.

### مرحله 3: تحلیل توسط AI Agent (Analyst Agent)

در این مرحله Analyst Agent به‌عنوان هسته تصمیم‌گیری و Orchestration سیستم فعالیت می‌کند.

وظایف اصلی Agent عبارت‌اند از:

- دریافت اطلاعات Ticket از Jira
- خواندن OpenAPI Specification
- بررسی مستندات موجود در Confluence
- تحلیل ساختار API
- شناسایی نیازمندی‌های امنیتی
- تعیین مراحل موردنیاز برای پردازش
- فراخوانی ابزارهای مرتبط از طریق MCP

Agent مسئول تصمیم‌گیری درباره ترتیب اجرای عملیات است و اجرای پردازش‌های تخصصی را به ابزارهای مربوطه واگذار می‌کند.

### مرحله 4: لایه ارتباطی MCP (MCP Integration Layer)

در این معماری از Model Context Protocol (MCP) برای ایجاد ارتباط استاندارد میان AI Agent و ابزارها و سرویس‌های خارجی استفاده می‌شود.

دو MCP Server اصلی در این معماری در نظر گرفته شده‌اند:

**الف) Atlassian MCP Server**

برای ارتباط با سرویس‌های Jira و Confluence استفاده می‌شود.

قابلیت‌ها:

- دریافت Jira Tickets
- خواندن Attachmentها
- دسترسی به مستندات Confluence
- دریافت Security Runbooks
- بازیابی اطلاعات مربوط به درخواست‌ها

**ب) SpecGate MCP Server**

این Server ابزارهای اختصاصی Automation را در اختیار AI Agent قرار می‌دهد.

قابلیت‌های موردنظر:

- OpenAPI Validation
- Excel Review Bundle Generation
- WAF Change Staging
- Deployment Orchestration

نکته مهم: MCP خودش عملیات پردازش یا Deployment را انجام نمی‌دهد؛ بلکه یک لایه استاندارد برای ارتباط Agent با ابزارهای اجرایی فراهم می‌کند.

### مرحله 5: پردازش با Python (Python Processing Engine)

در این مرحله عملیات فنی و پردازش اطلاعات توسط Python انجام می‌شود.

سه وظیفه اصلی برای این بخش در نظر گرفته شده است:

**1. OpenAPI Validation**

اعتبارسنجی ساختار و محتوای OpenAPI Specification:

- بررسی ساختار JSON
- اعتبارسنجی OpenAPI Specification
- استخراج API Paths و HTTP Methods
- شناسایی اطلاعات ناقص یا ناسازگار

**2. Review Bundle Generation**

تولید فایل Excel برای بررسی امنیتی API:

- استخراج Endpointها
- دسته‌بندی HTTP Methods
- آماده‌سازی اطلاعات موردنیاز Security Review
- تولید گزارش تغییرات پیشنهادی WAF

**3. WAF Change Staging**

آماده‌سازی تغییرات پیشنهادی برای اعمال روی F5:

- آماده‌سازی تغییرات WAF Policy
- اعتبارسنجی ورودی‌های Deployment
- ایجاد خروجی قابل بررسی برای مرحله Approval

### مرحله 6: ایجاد بسته بررسی (Review Bundle)

پس از اتمام پردازش، یک Review Bundle تولید می‌شود.

این بسته شامل اطلاعات موردنیاز برای بررسی و تأیید تغییرات است:

- Excel Review Report
- API Analysis Results
- Proposed WAF Policy Changes
- Change Request Information

### مرحله 7: تأیید انسانی (Human Approval)

قبل از اعمال هرگونه تغییر روی F5 BIG-IP، مرحله Human Approval انجام می‌شود.

در این مرحله مسئول بررسی، موارد زیر را ارزیابی می‌کند:

- صحت تغییرات پیشنهادی
- Target Environment
- پوشش APIها
- تأثیر احتمالی تغییرات روی ترافیک مجاز
- صحت Change Request

تنها تغییرات تأییدشده وارد مرحله Deployment می‌شوند.

### مرحله 8: اعمال تغییرات روی F5 (MCP Deployment Tool)

پس از دریافت Approval، ابزار MCP Deploy فرآیند اعمال تغییرات را مدیریت می‌کند.

جریان Deployment شامل مراحل زیر است:

1. بررسی وضعیت Approval
2. اعتبارسنجی Target Environment
3. برقراری ارتباط از طریق Management Firewall
4. انتقال و Import تغییرات WAF روی F5 BIG-IP

### مرحله 9: ثبت سوابق (Audit Trail)

پس از انجام و Verification تغییرات، وضعیت نهایی عملیات و Change Reference مجدداً در Jira ثبت می‌شود.

این مرحله امکان پیگیری و مستندسازی کامل چرخه تغییرات را فراهم می‌کند.

---

## 🌐 جریان ترافیک Data Plane (Data Plane Workflow)

در مقابل Control Plane، بخش Data Plane مسئول پردازش ترافیک واقعی API است.

در این بخش، ترافیک کاربران مستقیماً از طریق F5 BIG-IP عبور می‌کند.

جریان ترافیک:

```text
API Clients
     |
     v
F5 BIG-IP Virtual Server
     |
     v
Attached WAF Policy
     |
     v
Backend API
```

### نقش F5 BIG-IP

F5 BIG-IP در این معماری به‌عنوان Application Delivery Controller و Web Application Firewall فعالیت می‌کند.

وظایف آن شامل موارد زیر است:

- دریافت API Requests
- پردازش ترافیک در Virtual Server
- اعمال WAF Policy
- بررسی درخواست‌های ورودی
- شناسایی و جلوگیری از درخواست‌های مشکوک بر اساس Policy
- ارسال ترافیک مجاز به Backend API

**نکته معماری:** برخلاف Control Plane، در مسیر پردازش ترافیک واقعی API نیازی به فراخوانی AI Agent، MCP یا Python نیست. این اجزا وظیفه آماده‌سازی و مدیریت Policy را دارند و F5 مسئول Enforcement آن روی ترافیک زنده است.

---

## 🧩 نقش اجزای اصلی سیستم (Core Components)

| Component | Responsibility |
|---|---|
| Analyst Agent | تحلیل درخواست و Workflow Orchestration |
| Atlassian MCP Server | ارتباط با Jira و Confluence |
| SpecGate MCP Server | ارائه ابزارهای Automation |
| Python Processing | اعتبارسنجی و پردازش OpenAPI |
| Jira Service Portal | مدیریت درخواست و Change Management |
| Confluence | مستندات فنی و Security Runbooks |
| Review Bundle | گزارش و بسته بررسی تغییرات |
| Human Approval | تأیید تغییرات قبل از Deployment |
| Management Firewall | کنترل دسترسی مدیریتی |
| F5 BIG-IP | WAF Enforcement و Traffic Management |
| Backend API | سرویس‌های کاربردی |

---

## 🔐 اصول امنیتی و حاکمیتی (Security & Governance)

این معماری بر اساس چند اصل کلیدی طراحی شده است:

- **Human-in-the-Loop:** هیچ تغییر پیشنهادی بدون تأیید انسانی نباید وارد مرحله Production Deployment شود.
- **Separation of Concerns:** تفکیک مسئولیت‌های Control Plane و Data Plane.
- **Controlled Management Access:** محدودسازی دسترسی مدیریتی به F5 از طریق Management Firewall.
- **Auditability:** ثبت وضعیت عملیات و Change Reference در Jira.
- **Specification-Driven Onboarding:** استفاده از OpenAPI به‌عنوان مبنای فرآیند API Onboarding.
- **Controlled Deployment:** اعمال تغییرات از طریق Workflow مشخص و قابل کنترل.

---

## 🎯 اهداف معماری (Design Goals)

اهداف اصلی WAF-SpecGate عبارت‌اند از:

1. خودکارسازی فرآیند API Security Onboarding.
2. کاهش فعالیت‌های دستی در بررسی و آماده‌سازی API.
3. استانداردسازی OpenAPI Validation.
4. یکپارچه‌سازی مستندات امنیتی با فرآیند تحلیل.
5. خودکارسازی آماده‌سازی WAF Policy Changes.
6. ایجاد فرآیند کنترل‌شده برای Approval و Deployment.
7. افزایش قابلیت Traceability و Audit در مدیریت تغییرات امنیتی.

---

## ⚙️ فناوری‌های مورد استفاده (Technology Stack)

| Technology | Usage |
|---|---|
| OpenAPI 3.x | API Specification |
| Model Context Protocol | Agent-to-Tool Communication |
| AI Agent | Analysis & Orchestration |
| Python | Processing & Automation |
| Jira Service Management | Request & Change Management |
| Confluence | Documentation & Runbooks |
| Microsoft Excel | Security Review Bundle |
| F5 BIG-IP | WAF & Application Delivery |

---

## 📁 ساختار پیشنهادی Repository

```text
WAF-SpecGate/
│
├── README.md
│
├── docs/
│   ├── architecture.md
│   ├── control-plane.md
│   ├── data-plane.md
│   └── security-workflow.md
│
├── diagrams/
│   └── waf-specgate-architecture.png
│
├── src/
│   ├── agent/
│   ├── mcp-server/
│   ├── python-processing/
│   └── f5-integration/
│
├── examples/
│   ├── openapi-example.json
│   └── review-bundle-example.xlsx
│
└── LICENSE
```

---

## 📌 وضعیت پروژه (Project Status)

**Reference Architecture / Conceptual Design**

این Repository معماری مرجع و جریان کاری پیشنهادی WAF-SpecGate را مستند می‌کند.

جزئیات پیاده‌سازی MCP Tools، ماژول‌های Python، یکپارچه‌سازی با F5 API و مکانیزم Deployment وابسته به محیط اجرایی و Scope پیاده‌سازی خواهند بود.

---

## ⚠️ Disclaimer

این پروژه یک Reference Architecture برای API Security Automation و مدیریت WAF Policy در F5 BIG-IP است و به‌عنوان محصول رسمی یا مورد تأیید F5 یا Atlassian ارائه نمی‌شود.

قبل از اعمال هرگونه تغییر روی Production، لازم است WAF Policy در محیط Non-Production بررسی و اعتبارسنجی شود.

---

## 🛡️ Architecture Summary

**WAF-SpecGate = AI Agent + MCP + Python Automation + Human Approval + F5 BIG-IP**

یک رویکرد هوشمند و ساختاریافته برای خودکارسازی API Security Onboarding، مدیریت تغییرات WAF و اعمال کنترل‌شده Security Policy روی ترافیک واقعی API.


- [Model Context Protocol: Architecture overview](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture)
- [Atlassian Rovo MCP: Jira and Confluence integration](https://developer.atlassian.com/cloud/rovo-mcp/)
- [F5: Associating an Advanced WAF policy with a virtual server](https://clouddocs.f5.com/products/orchestration/terraform/latest/BIG-IP/awaf-integration/awaf-policybuildersingle.html)
- [F5: gRPC Support on BIG-IP](https://my.f5.com/manage/s/article/K61517014)

