# SmartInvest — ربط نموذج الكيانات بقاعدة البيانات (ERD → Relational Mapping)

مولَّد آليًا من `AppDbContextModelSnapshot.cs`، فهو يطابق قاعدة البيانات الفعلية.

- عدد الجداول: **52**
- عدد العلاقات (مفاتيح أجنبية): **57**
- قاعدة البيانات: **SQL Server** عبر EF Core (Code First)

> جداول ASP.NET Identity الداخلية (AspNetRoles / AspNetUserRoles / AspNetUserClaims / AspNetUserLogins / AspNetUserTokens / AspNetRoleClaims) مستبعدة من المخططات، ويُعرَض منها جدول المستخدمين `AspNetUsers` فقط.

---

## 1) قواعد الترجمة المتبعة

| القاعدة | التطبيق في المشروع |
| --- | --- |
| كل كيان (Entity) ← جدول | `SubProject` ← جدول `SubProjects` |
| السمة البسيطة ← عمود | `SubProjectName` ← `nvarchar(max) NOT NULL` |
| المعرّف ← مفتاح أساسي `IDENTITY` | `SubProjectId INT IDENTITY PRIMARY KEY` |
| علاقة 1:N ← مفتاح أجنبي في طرف المتعدد | `SubProjects.MainProjectId → MainProjects.MainProjectId` |
| علاقة 1:1 ← مفتاح أجنبي **فريد** في الطرف التابع | `TenderDocuments.SubProjectId` بفهرس `UNIQUE` |
| علاقة M:N ← جدول وسيط | `SubProject × FinancialYear` ← `SubProjectFinancialYear` |
| السمة المركّبة (Owned Type) ← أعمدة مسطَّحة ببادئة | `StoredFile` ← `X_FileName`, `X_FileExtension`, `X_FileSize`, `X_Content` |
| التعداد (enum) ← عمود `int` | `PlanStatus`, `ContractingMethod`, `SiteHandoverMode` |
| السمة المشتقة ← غير مخزَّنة (`[NotMapped]`) | `SubProject.TotalCost = BankFunding + SelfFunding` |

---

## 2) الكيانات ← الجداول

| الموديول | الكيان | الجدول الفعلي | المفتاح الأساسي | عدد الأعمدة |
| --- | --- | --- | --- | --- |
| البرامج والمشروعات | البرنامج الرئيسي (`MainProgram`) | `MainPrograms` | `ProgramId` | 2 |
| البرامج والمشروعات | المشروع الرئيسي (`MainProject`) | `MainProjects` | `MainProjectId` | 6 |
| البرامج والمشروعات | مواصفات المشروع (`ProjectSpecification`) | `ProjectSpecification` | `Id` | 5 |
| البرامج والمشروعات | البرنامج الفرعي (`SubProgram`) | `SubPrograms` | `SubProgramId` | 3 |
| البرامج والمشروعات | المشروع الفرعي (`SubProject`) | `SubProjects` | `SubProjectId` | 28 |
| الخطط والسنوات المالية والإتاحات | الإتاحة البنكية (`BankAvailability`) | `BankAvailabilities` | `BankAvailabilityId` | 7 |
| الخطط والسنوات المالية والإتاحات | مستند الإتاحة (`BankAvailabilityDocument`) | `BankAvailabilityDocuments` | `BankAvailabilityDocumentId` | 6 |
| الخطط والسنوات المالية والإتاحات | السنة المالية (`FinancialYear`) | `FinancialYears` | `FinancialYearId` | 6 |
| الخطط والسنوات المالية والإتاحات | الخطة الاستثمارية (`Plan`) | `Plans` | `PlanId` | 9 |
| الخطط والسنوات المالية والإتاحات | إشعار اعتماد الخطة (`PlanApprovalNotification`) | `PlanApprovalNotifications` | `PlanApprovalNotificationId` | 22 |
| الخطط والسنوات المالية والإتاحات | مستقبِلو الإشعار (`PlanApprovalNotificationRecipient`) | `PlanApprovalNotificationRecipients` | `PlanApprovalNotificationRecipientId` | 11 |
| الخطط والسنوات المالية والإتاحات | مشروعات الخطة (`PlanProject`) | `PlanProjects` | `PlanProjectId` | 3 |
| الخطط والسنوات المالية والإتاحات | ربط المشروع بالسنة المالية (`SubProjectFinancialYear`) | `SubProjectFinancialYear` | `SubProjectFinancialYearId` | 3 |
| القياسات المخصصة | القياس (`Measurement`) | `Measurements` | `Id` | 2 |
| القياسات المخصصة | قياسات البرنامج الفرعي (`MeasurementSubProgram`) | `MeasurementSubProgram` | `Id` | 3 |
| القياسات المخصصة | وحدات القياس المتاحة (`MeasurementUnit`) | `MeasurementUnit` | `Id` | 3 |
| القياسات المخصصة | قيمة القياس للمشروع (`SubProjectMeasurementValue`) | `SubProjectMeasurementValue` | `Id` | 5 |
| القياسات المخصصة | وحدة القياس (`Unit`) | `Units` | `Id` | 2 |
| دورة التعاقدات (الطرح) | الإعلان (`Announcement`) | `Announcements` | `Id` | 15 |
| دورة التعاقدات (الطرح) | إصدار الإعلان (`AnnouncementVersion`) | `AnnouncementVersions` | `Id` | 19 |
| دورة التعاقدات (الطرح) | العقد والترسية (`ContractAward`) | `ContractAwards` | `Id` | 28 |
| دورة التعاقدات (الطرح) | إصدار العقد والترسية (`ContractAwardVersion`) | `ContractAwardVersions` | `Id` | 19 |
| دورة التعاقدات (الطرح) | التقييم المالي (`FinancialEvaluation`) | `FinancialEvaluations` | `Id` | 14 |
| دورة التعاقدات (الطرح) | إصدار التقييم المالي (`FinancialEvaluationVersion`) | `FinancialEvaluationVersions` | `Id` | 19 |
| دورة التعاقدات (الطرح) | فتح المظاريف (`OpeningEnvelopes`) | `OpeningEnvelopes` | `Id` | 14 |
| دورة التعاقدات (الطرح) | إصدار فتح المظاريف (`OpeningEnvelopesVersion`) | `OpeningEnvelopesVersions` | `Id` | 11 |
| دورة التعاقدات (الطرح) | مذكرة العرض (`PresentationMemo`) | `PresentationMemos` | `Id` | 9 |
| دورة التعاقدات (الطرح) | مشروعات المذكرة (`PresentationMemoSubProject`) | `PresentationMemoSubProjects` | `Id` | 6 |
| دورة التعاقدات (الطرح) | إصدار المذكرة (`PresentationMemoVersion`) | `PresentationMemoVersions` | `Id` | 16 |
| دورة التعاقدات (الطرح) | التقييم الفني (`TechnicalEvaluation`) | `TechnicalEvaluations` | `Id` | 14 |
| دورة التعاقدات (الطرح) | إصدار التقييم الفني (`TechnicalEvaluationVersion`) | `TechnicalEvaluationVersions` | `Id` | 19 |
| دورة التعاقدات (الطرح) | كراسة الشروط (`TenderDocument`) | `TenderDocuments` | `Id` | 14 |
| دورة التعاقدات (الطرح) | إصدار الكراسة (`TenderDocumentVersion`) | `TenderDocumentVersions` | `Id` | 11 |
| التنفيذ والمتابعة | نوع العقد (`ContractType`) | `ContractType` | `ContractTypeId` | 2 |
| التنفيذ والمتابعة | المقاول (`Contractor`) | `Contractor` | `ContractorId` | 10 |
| التنفيذ والمتابعة | ملاحظات المقاول (`ContractorNote`) | `ContractorNotes` | `ContractorNoteId` | 6 |
| التنفيذ والمتابعة | سبب التأخير (`DelayReason`) | `DelayReason` | `Id` | 2 |
| التنفيذ والمتابعة | مرحلة التنفيذ (`ExecutionStage`) | `ExecutionStages` | `ExecutionStageId` | 27 |
| التنفيذ والمتابعة | الجهة التنفيذية (`ExecutiveAgency`) | `ExecutiveAgency` | `ExecutiveAgencyId` | 6 |
| التنفيذ والمتابعة | إسناد المشروع (`ProjectAssignment`) | `ProjectAssignment` | `AssignmentId` | 12 |
| التنفيذ والمتابعة | مرفق المتابعة (`ProjectAttachment`) | `ProjectAttachment` | `AttachmentId` | 6 |
| التنفيذ والمتابعة | متابعة المشروع (`ProjectFollowUp`) | `ProjectFollowUp` | `FollowUpId` | 7 |
| القوائم المرجعية والنظام | الوحدة الحسابية (`AccountingUnit`) | `AccountingUnits` | `Id` | 2 |
| القوائم المرجعية والنظام | سجل التغييرات (`AuditLog`) | `AuditLogs` | `AuditLogId` | 8 |
| القوائم المرجعية والنظام | المكوّن العيني (`ComponentType`) | `ComponentTypes` | `Id` | 2 |
| القوائم المرجعية والنظام | المحافظة (`Governorate`) | `Governorate` | `GovernorateId` | 2 |
| القوائم المرجعية والنظام | المركز (`Markaz`) | `Markaz` | `MarkazId` | 3 |
| القوائم المرجعية والنظام | مستوى المشروع (`ProjectLevel`) | `ProjectLevels` | `Id` | 2 |
| القوائم المرجعية والنظام | أولوية المشروع (`ProjectPriority`) | `ProjectPriority` | `Id` | 2 |
| القوائم المرجعية والنظام | حالة المشروع (`ProjectStatus`) | `ProjectStatus` | `StatusId` | 2 |
| القوائم المرجعية والنظام | القرية (`Village`) | `Village` | `VillageId` | 3 |
| القوائم المرجعية والنظام | المستخدم (`ApplicationUser`) | `AspNetUsers` | `Id` | 20 |

---

## 3) العلاقات ← المفاتيح الأجنبية

| الجدول التابع (Child) | العمود | الجدول الأصل (Parent) | النوع | إلزامية | سلوك الحذف |
| --- | --- | --- | --- | --- | --- |
| `Announcements` | `SubProjectId` | `SubProjects` | 1 : 1 | إلزامية | Restrict |
| `AnnouncementVersions` | `AnnouncementId` | `Announcements` | 1 : N | إلزامية | Restrict |
| `BankAvailabilities` | `FinancialYearId` | `FinancialYears` | 1 : N | إلزامية | Restrict |
| `BankAvailabilityDocuments` | `BankAvailabilityId` | `BankAvailabilities` | 1 : N | إلزامية | Restrict |
| `ContractAwards` | `ProjectAssignmentId` | `ProjectAssignment` | 1 : N | اختيارية | Restrict |
| `ContractAwards` | `SubProjectId` | `SubProjects` | 1 : 1 | إلزامية | Restrict |
| `ContractAwardVersions` | `ContractAwardId` | `ContractAwards` | 1 : N | إلزامية | Restrict |
| `ContractorNotes` | `ContractorId` | `Contractor` | 1 : N | إلزامية | Cascade |
| `ContractorNotes` | `SubProjectId` | `SubProjects` | 1 : N | اختيارية | Restrict |
| `ExecutionStages` | `SubProjectFinancialYearId` | `SubProjectFinancialYear` | 1 : N | اختيارية | Restrict |
| `ExecutionStages` | `SubProjectId` | `SubProjects` | 1 : N | إلزامية | Restrict |
| `FinancialEvaluations` | `SubProjectId` | `SubProjects` | 1 : 1 | إلزامية | Restrict |
| `FinancialEvaluationVersions` | `FinancialEvaluationId` | `FinancialEvaluations` | 1 : N | إلزامية | Restrict |
| `MainProjects` | `SubProgramId` | `SubPrograms` | 1 : N | إلزامية | Cascade |
| `Markaz` | `GovernorateId` | `Governorate` | 1 : N | إلزامية | Cascade |
| `MeasurementSubProgram` | `MeasurementId` | `Measurements` | 1 : N | إلزامية | Cascade |
| `MeasurementSubProgram` | `SubProgramId` | `SubPrograms` | 1 : N | إلزامية | Cascade |
| `MeasurementUnit` | `MeasurementId` | `Measurements` | 1 : N | إلزامية | Cascade |
| `MeasurementUnit` | `UnitId` | `Units` | 1 : N | إلزامية | Cascade |
| `OpeningEnvelopes` | `SubProjectId` | `SubProjects` | 1 : 1 | إلزامية | Restrict |
| `OpeningEnvelopesVersions` | `OpeningEnvelopesId` | `OpeningEnvelopes` | 1 : N | إلزامية | Restrict |
| `PlanApprovalNotificationRecipients` | `NotificationId` | `PlanApprovalNotifications` | 1 : N | إلزامية | Cascade |
| `PlanApprovalNotifications` | `PlanId` | `Plans` | 1 : N | إلزامية | Restrict |
| `PlanProjects` | `PlanId` | `Plans` | 1 : N | إلزامية | Restrict |
| `PlanProjects` | `SubProjectId` | `SubProjects` | 1 : N | إلزامية | Restrict |
| `Plans` | `FinancialYearId` | `FinancialYears` | 1 : N | إلزامية | Cascade |
| `PresentationMemos` | `FinancialYearId` | `FinancialYears` | 1 : N | اختيارية | Restrict |
| `PresentationMemoSubProjects` | `PresentationMemoId` | `PresentationMemos` | 1 : N | إلزامية | Restrict |
| `PresentationMemoSubProjects` | `SubProjectId` | `SubProjects` | 1 : N | إلزامية | Restrict |
| `PresentationMemoVersions` | `PresentationMemoId` | `PresentationMemos` | 1 : N | إلزامية | Restrict |
| `ProjectAssignment` | `ContractTypeId` | `ContractType` | 1 : N | إلزامية | Restrict |
| `ProjectAssignment` | `ContractorId` | `Contractor` | 1 : N | اختيارية | Restrict |
| `ProjectAssignment` | `SubProjectId` | `SubProjects` | 1 : N | إلزامية | Restrict |
| `ProjectAttachment` | `FollowUpId` | `ProjectFollowUp` | 1 : N | إلزامية | Cascade |
| `ProjectFollowUp` | `DelayReasonId` | `DelayReason` | 1 : N | اختيارية | ClientSetNull |
| `ProjectFollowUp` | `StatusId` | `ProjectStatus` | 1 : N | إلزامية | Restrict |
| `ProjectFollowUp` | `SubProjectFinancialYearId` | `SubProjectFinancialYear` | 1 : N | إلزامية | Restrict |
| `ProjectSpecification` | `SubProjectId` | `SubProjects` | 1 : N | إلزامية | Cascade |
| `SubPrograms` | `ProgramId` | `MainPrograms` | 1 : N | إلزامية | Cascade |
| `SubProjectFinancialYear` | `FinancialYearId` | `FinancialYears` | 1 : N | إلزامية | Restrict |
| `SubProjectFinancialYear` | `SubProjectId` | `SubProjects` | 1 : N | إلزامية | Restrict |
| `SubProjectMeasurementValue` | `MeasurementId` | `Measurements` | 1 : N | إلزامية | Cascade |
| `SubProjectMeasurementValue` | `SubProjectId` | `SubProjects` | 1 : N | إلزامية | Cascade |
| `SubProjectMeasurementValue` | `UnitId` | `Units` | 1 : N | إلزامية | Cascade |
| `SubProjects` | `AccountingUnitId` | `AccountingUnits` | 1 : N | إلزامية | Restrict |
| `SubProjects` | `ComponentTypeId` | `ComponentTypes` | 1 : N | إلزامية | Restrict |
| `SubProjects` | `ExecutiveAgencyId` | `ExecutiveAgency` | 1 : N | اختيارية | Restrict |
| `SubProjects` | `MainProjectId` | `MainProjects` | 1 : N | إلزامية | Restrict |
| `SubProjects` | `MarkazId` | `Markaz` | 1 : N | إلزامية | Restrict |
| `SubProjects` | `PriorityId` | `ProjectPriority` | 1 : N | إلزامية | Restrict |
| `SubProjects` | `ProjectLevelId` | `ProjectLevels` | 1 : N | إلزامية | Restrict |
| `SubProjects` | `StatusId` | `ProjectStatus` | 1 : N | إلزامية | Restrict |
| `TechnicalEvaluations` | `SubProjectId` | `SubProjects` | 1 : 1 | إلزامية | Restrict |
| `TechnicalEvaluationVersions` | `TechnicalEvaluationId` | `TechnicalEvaluations` | 1 : N | إلزامية | Restrict |
| `TenderDocuments` | `SubProjectId` | `SubProjects` | 1 : 1 | إلزامية | Restrict |
| `TenderDocumentVersions` | `TenderDocumentId` | `TenderDocuments` | 1 : N | إلزامية | Restrict |
| `Village` | `MarkazId` | `Markaz` | 1 : N | إلزامية | Cascade |

> `Restrict` مستخدَم عمدًا في أغلب العلاقات لمنع الحذف المتسلسل الذي قد يمحو بيانات التخطيط، ولتفادي أخطاء المسارات المتعددة للحذف في SQL Server.

---

## 4) الجداول الوسيطة (علاقات M:N)

| الجدول الوسيط | يربط بين | القيد الفريد |
| --- | --- | --- |
| `SubProjectFinancialYear` | `SubProjects` × `FinancialYears` | (SubProjectId, FinancialYearId) |
| `PlanProjects` | `Plans` × `SubProjects` | (PlanId, SubProjectId) |
| `PresentationMemoSubProjects` | `PresentationMemos` × `SubProjects` | (PresentationMemoId, SubProjectId) |
| `MeasurementSubProgram` | `Measurements` × `SubPrograms` | — |
| `MeasurementUnit` | `Measurements` × `Units` | — |
| `SubProjectMeasurementValue` | `SubProjects` × `Measurements` × `Units` (+ قيمة) | — |

---

## 5) الملفات المخزَّنة داخل قاعدة البيانات (Owned Type)

`StoredFile` ليس جدولًا مستقلًا، بل نوع مملوك يُسطَّح داخل جدول المالك بأربعة أعمدة لكل ملف:

```
<Prefix>_FileName       nvarchar(255)
<Prefix>_FileExtension  nvarchar(20)
<Prefix>_FileSize       bigint
<Prefix>_Content        varbinary(max)
```

| الجدول | الملفات المخزَّنة داخله |
| --- | --- |
| `AnnouncementVersions` | `CompetentAuthorityApproval`, `NewspaperAdvertisement`, `PortalAdvertisement` |
| `BankAvailabilityDocuments` | `File` |
| `ContractAwards` | `SiteHandoverProof` |
| `ContractAwardVersions` | `AdvancePaymentProof`, `AwardOrder`, `Contract` |
| `ExecutionStages` | `BankFundingProof`, `PhysicalProgressProof`, `SelfFundingProof` |
| `FinancialEvaluationVersions` | `EstimatedCostSheet`, `FinancialBidOpeningMinutes`, `FinancialEvaluationReport` |
| `OpeningEnvelopesVersions` | `File` |
| `PresentationMemoVersions` | `File`, `LegalAffairsDecision` |
| `TechnicalEvaluationVersions` | `FinalTechnicalEvaluationReport`, `FirstCommitteeReport`, `SecondCommitteeReport` |
| `TenderDocumentVersions` | `File` |

---

## 6) تفصيل الأعمدة لكل جدول

### البرامج والمشروعات

#### `MainPrograms` — البرنامج الرئيسي

| المفتاح | العمود | النوع | NULL |
| --- | --- | --- | --- |
| PK | `ProgramId` | `int` | لا |
|  | `ProgramName` | `nvarchar(max)` | لا |

#### `MainProjects` — المشروع الرئيسي

| المفتاح | العمود | النوع | NULL |
| --- | --- | --- | --- |
| PK | `MainProjectId` | `int` | لا |
| FK | `SubProgramId` | `int` | لا |
|  | `ExecutingAgency` | `nvarchar(max)` | لا |
|  | `IsApproved` | `bit` | لا |
|  | `MainProjectCode` | `nvarchar(50)` | نعم |
|  | `MainProjectName` | `nvarchar(max)` | لا |

#### `ProjectSpecification` — مواصفات المشروع

| المفتاح | العمود | النوع | NULL |
| --- | --- | --- | --- |
| PK | `Id` | `int` | لا |
| FK | `SubProjectId` | `int` | لا |
|  | `SpecificationName` | `nvarchar(max)` | لا |
|  | `SpecificationValue` | `nvarchar(max)` | لا |
|  | `Unit` | `nvarchar(max)` | لا |

#### `SubPrograms` — البرنامج الفرعي

| المفتاح | العمود | النوع | NULL |
| --- | --- | --- | --- |
| PK | `SubProgramId` | `int` | لا |
| FK | `ProgramId` | `int` | لا |
|  | `SubProgramName` | `nvarchar(max)` | لا |

#### `SubProjects` — المشروع الفرعي

| المفتاح | العمود | النوع | NULL |
| --- | --- | --- | --- |
| PK | `SubProjectId` | `int` | لا |
| FK | `AccountingUnitId` | `int` | لا |
| FK | `ComponentTypeId` | `int` | لا |
| FK | `ExecutiveAgencyId` | `int` | نعم |
| FK | `MainProjectId` | `int` | لا |
| FK | `MarkazId` | `int` | لا |
| FK | `PriorityId` | `int` | لا |
| FK | `ProjectLevelId` | `int` | لا |
| FK | `StatusId` | `int` | لا |
|  | `ApprovalCancellationReason` | `nvarchar(1000)` | نعم |
|  | `ApprovalCancelledAt` | `datetime2` | نعم |
|  | `ApprovedAt` | `datetime2` | نعم |
|  | `BankFunding` | `decimal(18,2)` | لا |
|  | `EconomicImpact` | `nvarchar(max)` | نعم |
|  | `EnvironmentalImpact` | `nvarchar(max)` | نعم |
|  | `ExecutionCompletedAt` | `datetime2` | نعم |
|  | `GreenInvestmentLink` | `nvarchar(max)` | نعم |
|  | `IsApproved` | `bit` | لا |
|  | `Latitude` | `float` | نعم |
|  | `Longitude` | `float` | نعم |
|  | `OverrunPercentage` | `decimal(18,2)` | نعم |
|  | `ProjectDescription` | `nvarchar(max)` | نعم |
|  | `ProjectGoal` | `nvarchar(max)` | نعم |
|  | `ProjectNature` | `nvarchar(max)` | لا |
|  | `SelfFunding` | `decimal(18,2)` | لا |
|  | `SocialImpact` | `nvarchar(max)` | نعم |
|  | `SubProjectCode` | `nvarchar(50)` | نعم |
|  | `SubProjectName` | `nvarchar(450)` | لا |

قيود فريدة: `(MainProjectId, SubProjectName)`

### الخطط والسنوات المالية والإتاحات

#### `BankAvailabilities` — الإتاحة البنكية

| المفتاح | العمود | النوع | NULL |
| --- | --- | --- | --- |
| PK | `BankAvailabilityId` | `int` | لا |
| FK | `FinancialYearId` | `int` | لا |
|  | `Amount` | `decimal(18,2)` | لا |
|  | `CreatedAt` | `datetime2` | لا |
|  | `CreatedByUserId` | `nvarchar(450)` | نعم |
|  | `Notes` | `nvarchar(1000)` | نعم |
|  | `ReceivedDate` | `datetime2` | لا |

#### `BankAvailabilityDocuments` — مستند الإتاحة

| المفتاح | العمود | النوع | NULL |
| --- | --- | --- | --- |
| PK | `BankAvailabilityDocumentId` | `int` | لا |
| FK | `BankAvailabilityId` | `int` | لا |
|  | `File_Content` | `varbinary(max)` | لا |
|  | `File_FileExtension` | `nvarchar(20)` | لا |
|  | `File_FileName` | `nvarchar(255)` | لا |
|  | `File_FileSize` | `bigint` | لا |

#### `FinancialYears` — السنة المالية

| المفتاح | العمود | النوع | NULL |
| --- | --- | --- | --- |
| PK | `FinancialYearId` | `int` | لا |
|  | `Budget` | `decimal(18,2)` | نعم |
|  | `EndDate` | `datetime2` | لا |
|  | `IsClosed` | `bit` | لا |
|  | `Name` | `nvarchar(max)` | لا |
|  | `StartDate` | `datetime2` | لا |

#### `Plans` — الخطة الاستثمارية

| المفتاح | العمود | النوع | NULL |
| --- | --- | --- | --- |
| PK | `PlanId` | `int` | لا |
| FK | `FinancialYearId` | `int` | لا |
|  | `ApprovalDate` | `datetime2` | نعم |
|  | `EndDate` | `datetime2` | لا |
|  | `IsClosed` | `bit` | لا |
|  | `PlanName` | `nvarchar(max)` | لا |
|  | `PlanStatus` | `int` | لا |
|  | `StartDate` | `datetime2` | لا |
|  | `SuggestionDate` | `datetime2` | لا |

#### `PlanApprovalNotifications` — إشعار اعتماد الخطة

| المفتاح | العمود | النوع | NULL |
| --- | --- | --- | --- |
| PK | `PlanApprovalNotificationId` | `int` | لا |
| FK | `PlanId` | `int` | لا |
|  | `AiGenerationUsed` | `bit` | لا |
|  | `ApprovedByName` | `nvarchar(200)` | لا |
|  | `ApprovedByUserId` | `nvarchar(450)` | لا |
|  | `AttemptCount` | `int` | لا |
|  | `AvailableFunding` | `decimal(18,2)` | لا |
|  | `BankFunding` | `decimal(18,2)` | لا |
|  | `CompletedAtUtc` | `datetime2` | نعم |
|  | `CreatedAtUtc` | `datetime2` | لا |
|  | `EventType` | `nvarchar(80)` | لا |
|  | `HtmlBody` | `nvarchar(max)` | نعم |
|  | `LastError` | `nvarchar(2000)` | نعم |
|  | `LockedUntilUtc` | `datetime2` | نعم |
|  | `NextAttemptAtUtc` | `datetime2` | نعم |
|  | `PlainTextBody` | `nvarchar(max)` | نعم |
|  | `ProcessingStartedAtUtc` | `datetime2` | نعم |
|  | `ProjectCount` | `int` | لا |
|  | `RowVersion` | `rowversion` | لا |
|  | `SelfFunding` | `decimal(18,2)` | لا |
|  | `Status` | `int` | لا |
|  | `Subject` | `nvarchar(300)` | نعم |

قيود فريدة: `(PlanId, EventType)`

#### `PlanApprovalNotificationRecipients` — مستقبِلو الإشعار

| المفتاح | العمود | النوع | NULL |
| --- | --- | --- | --- |
| PK | `PlanApprovalNotificationRecipientId` | `int` | لا |
| FK | `NotificationId` | `int` | لا |
|  | `AttemptCount` | `int` | لا |
|  | `Email` | `nvarchar(256)` | لا |
|  | `FullName` | `nvarchar(200)` | لا |
|  | `LastError` | `nvarchar(2000)` | نعم |
|  | `NormalizedEmail` | `nvarchar(256)` | لا |
|  | `Role` | `nvarchar(80)` | لا |
|  | `SentAtUtc` | `datetime2` | نعم |
|  | `Status` | `int` | لا |
|  | `UserId` | `nvarchar(450)` | لا |

قيود فريدة: `(NotificationId, NormalizedEmail)`

#### `PlanProjects` — مشروعات الخطة

| المفتاح | العمود | النوع | NULL |
| --- | --- | --- | --- |
| PK | `PlanProjectId` | `int` | لا |
| FK | `PlanId` | `int` | لا |
| FK | `SubProjectId` | `int` | لا |

قيود فريدة: `(PlanId, SubProjectId)`

#### `SubProjectFinancialYear` — ربط المشروع بالسنة المالية

| المفتاح | العمود | النوع | NULL |
| --- | --- | --- | --- |
| PK | `SubProjectFinancialYearId` | `int` | لا |
| FK | `FinancialYearId` | `int` | لا |
| FK | `SubProjectId` | `int` | لا |

قيود فريدة: `(SubProjectId, FinancialYearId)`

### القياسات المخصصة

#### `Measurements` — القياس

| المفتاح | العمود | النوع | NULL |
| --- | --- | --- | --- |
| PK | `Id` | `int` | لا |
|  | `Name` | `nvarchar(max)` | لا |

#### `MeasurementSubProgram` — قياسات البرنامج الفرعي

| المفتاح | العمود | النوع | NULL |
| --- | --- | --- | --- |
| PK | `Id` | `int` | لا |
| FK | `MeasurementId` | `int` | لا |
| FK | `SubProgramId` | `int` | لا |

#### `MeasurementUnit` — وحدات القياس المتاحة

| المفتاح | العمود | النوع | NULL |
| --- | --- | --- | --- |
| PK | `Id` | `int` | لا |
| FK | `MeasurementId` | `int` | لا |
| FK | `UnitId` | `int` | لا |

#### `SubProjectMeasurementValue` — قيمة القياس للمشروع

| المفتاح | العمود | النوع | NULL |
| --- | --- | --- | --- |
| PK | `Id` | `int` | لا |
| FK | `MeasurementId` | `int` | لا |
| FK | `SubProjectId` | `int` | لا |
| FK | `UnitId` | `int` | لا |
|  | `Value` | `decimal(18,2)` | لا |

#### `Units` — وحدة القياس

| المفتاح | العمود | النوع | NULL |
| --- | --- | --- | --- |
| PK | `Id` | `int` | لا |
|  | `Name` | `nvarchar(max)` | لا |

### دورة التعاقدات (الطرح)

#### `Announcements` — الإعلان

| المفتاح | العمود | النوع | NULL |
| --- | --- | --- | --- |
| PK | `Id` | `int` | لا |
| FK | `SubProjectId` | `int` | لا |
|  | `AnnouncementDate` | `datetime2` | نعم |
|  | `CreatedAt` | `datetime2` | لا |
|  | `CurrentVersionNumber` | `int` | لا |
|  | `DurationDays` | `int` | نعم |
|  | `DurationSetAt` | `datetime2` | نعم |
|  | `FailedAt` | `datetime2` | نعم |
|  | `FailureReason` | `nvarchar(max)` | نعم |
|  | `IsCompleted` | `bit` | لا |
|  | `IsDeleted` | `bit` | لا |
|  | `IsSkipped` | `bit` | لا |
|  | `SkipReason` | `nvarchar(max)` | نعم |
|  | `SkippedAt` | `datetime2` | نعم |
|  | `UpdatedAt` | `datetime2` | نعم |

قيود فريدة: `(SubProjectId)`

#### `AnnouncementVersions` — إصدار الإعلان

| المفتاح | العمود | النوع | NULL |
| --- | --- | --- | --- |
| PK | `Id` | `int` | لا |
| FK | `AnnouncementId` | `int` | لا |
|  | `CreatedAt` | `datetime2` | لا |
|  | `IsDeleted` | `bit` | لا |
|  | `Notes` | `nvarchar(1000)` | نعم |
|  | `UpdatedAt` | `datetime2` | نعم |
|  | `VersionNumber` | `int` | لا |
|  | `CompetentAuthorityApproval_Content` | `varbinary(max)` | لا |
|  | `CompetentAuthorityApproval_FileExtension` | `nvarchar(20)` | لا |
|  | `CompetentAuthorityApproval_FileName` | `nvarchar(255)` | لا |
|  | `CompetentAuthorityApproval_FileSize` | `bigint` | لا |
|  | `NewspaperAdvertisement_Content` | `varbinary(max)` | لا |
|  | `NewspaperAdvertisement_FileExtension` | `nvarchar(20)` | لا |
|  | `NewspaperAdvertisement_FileName` | `nvarchar(255)` | لا |
|  | `NewspaperAdvertisement_FileSize` | `bigint` | لا |
|  | `PortalAdvertisement_Content` | `varbinary(max)` | لا |
|  | `PortalAdvertisement_FileExtension` | `nvarchar(20)` | لا |
|  | `PortalAdvertisement_FileName` | `nvarchar(255)` | لا |
|  | `PortalAdvertisement_FileSize` | `bigint` | لا |

قيود فريدة: `(AnnouncementId, VersionNumber)`

#### `ContractAwards` — العقد والترسية

| المفتاح | العمود | النوع | NULL |
| --- | --- | --- | --- |
| PK | `Id` | `int` | لا |
| FK | `ProjectAssignmentId` | `int` | نعم |
| FK | `SubProjectId` | `int` | لا |
|  | `AdvancePaymentBankAmount` | `decimal(18,2)` | نعم |
|  | `AdvancePaymentDone` | `bit` | لا |
|  | `AdvancePaymentPercentage` | `decimal(5,2)` | نعم |
|  | `AdvancePaymentSelfAmount` | `decimal(18,2)` | نعم |
|  | `CreatedAt` | `datetime2` | لا |
|  | `CurrentVersionNumber` | `int` | لا |
|  | `DurationDays` | `int` | نعم |
|  | `DurationSetAt` | `datetime2` | نعم |
|  | `ExecutionDurationDays` | `int` | نعم |
|  | `ExecutionDurationMonths` | `int` | نعم |
|  | `FailedAt` | `datetime2` | نعم |
|  | `FailureReason` | `nvarchar(max)` | نعم |
|  | `IsCompleted` | `bit` | لا |
|  | `IsDeleted` | `bit` | لا |
|  | `IsSkipped` | `bit` | لا |
|  | `PenaltyAmount` | `decimal(18,2)` | نعم |
|  | `SiteHandoverDate` | `datetime2` | نعم |
|  | `SiteHandoverMode` | `int` | نعم |
|  | `SkipReason` | `nvarchar(max)` | نعم |
|  | `SkippedAt` | `datetime2` | نعم |
|  | `UpdatedAt` | `datetime2` | نعم |
|  | `SiteHandoverProof_Content` | `varbinary(max)` | لا |
|  | `SiteHandoverProof_FileExtension` | `nvarchar(20)` | لا |
|  | `SiteHandoverProof_FileName` | `nvarchar(255)` | لا |
|  | `SiteHandoverProof_FileSize` | `bigint` | لا |

قيود فريدة: `(SubProjectId)`

#### `ContractAwardVersions` — إصدار العقد والترسية

| المفتاح | العمود | النوع | NULL |
| --- | --- | --- | --- |
| PK | `Id` | `int` | لا |
| FK | `ContractAwardId` | `int` | لا |
|  | `CreatedAt` | `datetime2` | لا |
|  | `IsDeleted` | `bit` | لا |
|  | `Notes` | `nvarchar(1000)` | نعم |
|  | `UpdatedAt` | `datetime2` | نعم |
|  | `VersionNumber` | `int` | لا |
|  | `AdvancePaymentProof_Content` | `varbinary(max)` | لا |
|  | `AdvancePaymentProof_FileExtension` | `nvarchar(20)` | لا |
|  | `AdvancePaymentProof_FileName` | `nvarchar(255)` | لا |
|  | `AdvancePaymentProof_FileSize` | `bigint` | لا |
|  | `AwardOrder_Content` | `varbinary(max)` | لا |
|  | `AwardOrder_FileExtension` | `nvarchar(20)` | لا |
|  | `AwardOrder_FileName` | `nvarchar(255)` | لا |
|  | `AwardOrder_FileSize` | `bigint` | لا |
|  | `Contract_Content` | `varbinary(max)` | لا |
|  | `Contract_FileExtension` | `nvarchar(20)` | لا |
|  | `Contract_FileName` | `nvarchar(255)` | لا |
|  | `Contract_FileSize` | `bigint` | لا |

قيود فريدة: `(ContractAwardId, VersionNumber)`

#### `FinancialEvaluations` — التقييم المالي

| المفتاح | العمود | النوع | NULL |
| --- | --- | --- | --- |
| PK | `Id` | `int` | لا |
| FK | `SubProjectId` | `int` | لا |
|  | `CreatedAt` | `datetime2` | لا |
|  | `CurrentVersionNumber` | `int` | لا |
|  | `DurationDays` | `int` | نعم |
|  | `DurationSetAt` | `datetime2` | نعم |
|  | `FailedAt` | `datetime2` | نعم |
|  | `FailureReason` | `nvarchar(max)` | نعم |
|  | `IsCompleted` | `bit` | لا |
|  | `IsDeleted` | `bit` | لا |
|  | `IsSkipped` | `bit` | لا |
|  | `SkipReason` | `nvarchar(max)` | نعم |
|  | `SkippedAt` | `datetime2` | نعم |
|  | `UpdatedAt` | `datetime2` | نعم |

قيود فريدة: `(SubProjectId)`

#### `FinancialEvaluationVersions` — إصدار التقييم المالي

| المفتاح | العمود | النوع | NULL |
| --- | --- | --- | --- |
| PK | `Id` | `int` | لا |
| FK | `FinancialEvaluationId` | `int` | لا |
|  | `CreatedAt` | `datetime2` | لا |
|  | `IsDeleted` | `bit` | لا |
|  | `Notes` | `nvarchar(1000)` | نعم |
|  | `UpdatedAt` | `datetime2` | نعم |
|  | `VersionNumber` | `int` | لا |
|  | `EstimatedCostSheet_Content` | `varbinary(max)` | لا |
|  | `EstimatedCostSheet_FileExtension` | `nvarchar(20)` | لا |
|  | `EstimatedCostSheet_FileName` | `nvarchar(255)` | لا |
|  | `EstimatedCostSheet_FileSize` | `bigint` | لا |
|  | `FinancialBidOpeningMinutes_Content` | `varbinary(max)` | لا |
|  | `FinancialBidOpeningMinutes_FileExtension` | `nvarchar(20)` | لا |
|  | `FinancialBidOpeningMinutes_FileName` | `nvarchar(255)` | لا |
|  | `FinancialBidOpeningMinutes_FileSize` | `bigint` | لا |
|  | `FinancialEvaluationReport_Content` | `varbinary(max)` | لا |
|  | `FinancialEvaluationReport_FileExtension` | `nvarchar(20)` | لا |
|  | `FinancialEvaluationReport_FileName` | `nvarchar(255)` | لا |
|  | `FinancialEvaluationReport_FileSize` | `bigint` | لا |

قيود فريدة: `(FinancialEvaluationId, VersionNumber)`

#### `OpeningEnvelopes` — فتح المظاريف

| المفتاح | العمود | النوع | NULL |
| --- | --- | --- | --- |
| PK | `Id` | `int` | لا |
| FK | `SubProjectId` | `int` | لا |
|  | `CreatedAt` | `datetime2` | لا |
|  | `CurrentVersionNumber` | `int` | لا |
|  | `DurationDays` | `int` | نعم |
|  | `DurationSetAt` | `datetime2` | نعم |
|  | `FailedAt` | `datetime2` | نعم |
|  | `FailureReason` | `nvarchar(max)` | نعم |
|  | `IsCompleted` | `bit` | لا |
|  | `IsDeleted` | `bit` | لا |
|  | `IsSkipped` | `bit` | لا |
|  | `SkipReason` | `nvarchar(max)` | نعم |
|  | `SkippedAt` | `datetime2` | نعم |
|  | `UpdatedAt` | `datetime2` | نعم |

قيود فريدة: `(SubProjectId)`

#### `OpeningEnvelopesVersions` — إصدار فتح المظاريف

| المفتاح | العمود | النوع | NULL |
| --- | --- | --- | --- |
| PK | `Id` | `int` | لا |
| FK | `OpeningEnvelopesId` | `int` | لا |
|  | `CreatedAt` | `datetime2` | لا |
|  | `IsDeleted` | `bit` | لا |
|  | `Notes` | `nvarchar(1000)` | نعم |
|  | `UpdatedAt` | `datetime2` | نعم |
|  | `VersionNumber` | `int` | لا |
|  | `File_Content` | `varbinary(max)` | لا |
|  | `File_FileExtension` | `nvarchar(20)` | لا |
|  | `File_FileName` | `nvarchar(255)` | لا |
|  | `File_FileSize` | `bigint` | لا |

قيود فريدة: `(OpeningEnvelopesId, VersionNumber)`

#### `PresentationMemos` — مذكرة العرض

| المفتاح | العمود | النوع | NULL |
| --- | --- | --- | --- |
| PK | `Id` | `int` | لا |
| FK | `FinancialYearId` | `int` | نعم |
|  | `ContractingMethod` | `int` | نعم |
|  | `CreatedAt` | `datetime2` | لا |
|  | `CurrentVersionNumber` | `int` | لا |
|  | `IsCompleted` | `bit` | لا |
|  | `IsDeleted` | `bit` | لا |
|  | `Title` | `nvarchar(300)` | لا |
|  | `UpdatedAt` | `datetime2` | نعم |

#### `PresentationMemoSubProjects` — مشروعات المذكرة

| المفتاح | العمود | النوع | NULL |
| --- | --- | --- | --- |
| PK | `Id` | `int` | لا |
| FK | `PresentationMemoId` | `int` | لا |
| FK | `SubProjectId` | `int` | لا |
|  | `CreatedAt` | `datetime2` | لا |
|  | `IsDeleted` | `bit` | لا |
|  | `UpdatedAt` | `datetime2` | نعم |

قيود فريدة: `(PresentationMemoId, SubProjectId)`

#### `PresentationMemoVersions` — إصدار المذكرة

| المفتاح | العمود | النوع | NULL |
| --- | --- | --- | --- |
| PK | `Id` | `int` | لا |
| FK | `PresentationMemoId` | `int` | لا |
|  | `CreatedAt` | `datetime2` | لا |
|  | `IsDeleted` | `bit` | لا |
|  | `LegalAffairsDecisionUploadedAt` | `datetime2` | نعم |
|  | `Notes` | `nvarchar(1000)` | نعم |
|  | `UpdatedAt` | `datetime2` | نعم |
|  | `VersionNumber` | `int` | لا |
|  | `File_Content` | `varbinary(max)` | لا |
|  | `File_FileExtension` | `nvarchar(20)` | لا |
|  | `File_FileName` | `nvarchar(255)` | لا |
|  | `File_FileSize` | `bigint` | لا |
|  | `LegalAffairsDecision_Content` | `varbinary(max)` | لا |
|  | `LegalAffairsDecision_FileExtension` | `nvarchar(20)` | لا |
|  | `LegalAffairsDecision_FileName` | `nvarchar(255)` | لا |
|  | `LegalAffairsDecision_FileSize` | `bigint` | لا |

قيود فريدة: `(PresentationMemoId, VersionNumber)`

#### `TechnicalEvaluations` — التقييم الفني

| المفتاح | العمود | النوع | NULL |
| --- | --- | --- | --- |
| PK | `Id` | `int` | لا |
| FK | `SubProjectId` | `int` | لا |
|  | `CreatedAt` | `datetime2` | لا |
|  | `CurrentVersionNumber` | `int` | لا |
|  | `DurationDays` | `int` | نعم |
|  | `DurationSetAt` | `datetime2` | نعم |
|  | `FailedAt` | `datetime2` | نعم |
|  | `FailureReason` | `nvarchar(max)` | نعم |
|  | `IsCompleted` | `bit` | لا |
|  | `IsDeleted` | `bit` | لا |
|  | `IsSkipped` | `bit` | لا |
|  | `SkipReason` | `nvarchar(max)` | نعم |
|  | `SkippedAt` | `datetime2` | نعم |
|  | `UpdatedAt` | `datetime2` | نعم |

قيود فريدة: `(SubProjectId)`

#### `TechnicalEvaluationVersions` — إصدار التقييم الفني

| المفتاح | العمود | النوع | NULL |
| --- | --- | --- | --- |
| PK | `Id` | `int` | لا |
| FK | `TechnicalEvaluationId` | `int` | لا |
|  | `CreatedAt` | `datetime2` | لا |
|  | `IsDeleted` | `bit` | لا |
|  | `Notes` | `nvarchar(1000)` | نعم |
|  | `UpdatedAt` | `datetime2` | نعم |
|  | `VersionNumber` | `int` | لا |
|  | `FinalTechnicalEvaluationReport_Content` | `varbinary(max)` | لا |
|  | `FinalTechnicalEvaluationReport_FileExtension` | `nvarchar(20)` | لا |
|  | `FinalTechnicalEvaluationReport_FileName` | `nvarchar(255)` | لا |
|  | `FinalTechnicalEvaluationReport_FileSize` | `bigint` | لا |
|  | `FirstCommitteeReport_Content` | `varbinary(max)` | لا |
|  | `FirstCommitteeReport_FileExtension` | `nvarchar(20)` | لا |
|  | `FirstCommitteeReport_FileName` | `nvarchar(255)` | لا |
|  | `FirstCommitteeReport_FileSize` | `bigint` | لا |
|  | `SecondCommitteeReport_Content` | `varbinary(max)` | لا |
|  | `SecondCommitteeReport_FileExtension` | `nvarchar(20)` | لا |
|  | `SecondCommitteeReport_FileName` | `nvarchar(255)` | لا |
|  | `SecondCommitteeReport_FileSize` | `bigint` | لا |

قيود فريدة: `(TechnicalEvaluationId, VersionNumber)`

#### `TenderDocuments` — كراسة الشروط

| المفتاح | العمود | النوع | NULL |
| --- | --- | --- | --- |
| PK | `Id` | `int` | لا |
| FK | `SubProjectId` | `int` | لا |
|  | `CreatedAt` | `datetime2` | لا |
|  | `CurrentVersionNumber` | `int` | لا |
|  | `DurationDays` | `int` | نعم |
|  | `DurationSetAt` | `datetime2` | نعم |
|  | `FailedAt` | `datetime2` | نعم |
|  | `FailureReason` | `nvarchar(max)` | نعم |
|  | `IsCompleted` | `bit` | لا |
|  | `IsDeleted` | `bit` | لا |
|  | `IsSkipped` | `bit` | لا |
|  | `SkipReason` | `nvarchar(max)` | نعم |
|  | `SkippedAt` | `datetime2` | نعم |
|  | `UpdatedAt` | `datetime2` | نعم |

قيود فريدة: `(SubProjectId)`

#### `TenderDocumentVersions` — إصدار الكراسة

| المفتاح | العمود | النوع | NULL |
| --- | --- | --- | --- |
| PK | `Id` | `int` | لا |
| FK | `TenderDocumentId` | `int` | لا |
|  | `CreatedAt` | `datetime2` | لا |
|  | `IsDeleted` | `bit` | لا |
|  | `Notes` | `nvarchar(1000)` | نعم |
|  | `UpdatedAt` | `datetime2` | نعم |
|  | `VersionNumber` | `int` | لا |
|  | `File_Content` | `varbinary(max)` | لا |
|  | `File_FileExtension` | `nvarchar(20)` | لا |
|  | `File_FileName` | `nvarchar(255)` | لا |
|  | `File_FileSize` | `bigint` | لا |

قيود فريدة: `(TenderDocumentId, VersionNumber)`

### التنفيذ والمتابعة

#### `ContractType` — نوع العقد

| المفتاح | العمود | النوع | NULL |
| --- | --- | --- | --- |
| PK | `ContractTypeId` | `int` | لا |
|  | `ContractName` | `nvarchar(max)` | لا |

#### `Contractor` — المقاول

| المفتاح | العمود | النوع | NULL |
| --- | --- | --- | --- |
| PK | `ContractorId` | `int` | لا |
|  | `Address` | `nvarchar(max)` | لا |
|  | `Category` | `nvarchar(max)` | لا |
|  | `CompanyType` | `nvarchar(max)` | لا |
|  | `ContractorName` | `nvarchar(max)` | لا |
|  | `Email` | `nvarchar(max)` | لا |
|  | `IsActive` | `bit` | لا |
|  | `NationalIdOrCommercialRegister` | `nvarchar(max)` | لا |
|  | `PhoneNumber` | `nvarchar(max)` | لا |
|  | `WillWorkAgain` | `bit` | نعم |

#### `ContractorNotes` — ملاحظات المقاول

| المفتاح | العمود | النوع | NULL |
| --- | --- | --- | --- |
| PK | `ContractorNoteId` | `int` | لا |
| FK | `ContractorId` | `int` | لا |
| FK | `SubProjectId` | `int` | نعم |
|  | `CreatedAt` | `datetime2` | لا |
|  | `IsAiGenerated` | `bit` | لا |
|  | `Text` | `nvarchar(2000)` | لا |

#### `DelayReason` — سبب التأخير

| المفتاح | العمود | النوع | NULL |
| --- | --- | --- | --- |
| PK | `Id` | `int` | لا |
|  | `Reason` | `nvarchar(max)` | لا |

#### `ExecutionStages` — مرحلة التنفيذ

| المفتاح | العمود | النوع | NULL |
| --- | --- | --- | --- |
| PK | `ExecutionStageId` | `int` | لا |
| FK | `SubProjectFinancialYearId` | `int` | نعم |
| FK | `SubProjectId` | `int` | لا |
|  | `BankFundingSpent` | `decimal(18,2)` | لا |
|  | `CompletedAt` | `datetime2` | نعم |
|  | `CreatedAt` | `datetime2` | لا |
|  | `Deadline` | `datetime2` | نعم |
|  | `IsCompleted` | `bit` | لا |
|  | `IsFinalDelivery` | `bit` | لا |
|  | `Name` | `nvarchar(250)` | لا |
|  | `Notes` | `nvarchar(2000)` | نعم |
|  | `PenaltyAmount` | `decimal(18,2)` | نعم |
|  | `PenaltyPaid` | `bit` | لا |
|  | `PhysicalProgressPercent` | `decimal(5,2)` | لا |
|  | `SelfFundingSpent` | `decimal(18,2)` | لا |
|  | `BankFundingProof_Content` | `varbinary(max)` | لا |
|  | `BankFundingProof_FileExtension` | `nvarchar(20)` | لا |
|  | `BankFundingProof_FileName` | `nvarchar(255)` | لا |
|  | `BankFundingProof_FileSize` | `bigint` | لا |
|  | `PhysicalProgressProof_Content` | `varbinary(max)` | لا |
|  | `PhysicalProgressProof_FileExtension` | `nvarchar(20)` | لا |
|  | `PhysicalProgressProof_FileName` | `nvarchar(255)` | لا |
|  | `PhysicalProgressProof_FileSize` | `bigint` | لا |
|  | `SelfFundingProof_Content` | `varbinary(max)` | لا |
|  | `SelfFundingProof_FileExtension` | `nvarchar(20)` | لا |
|  | `SelfFundingProof_FileName` | `nvarchar(255)` | لا |
|  | `SelfFundingProof_FileSize` | `bigint` | لا |

قيود فريدة: `(SubProjectFinancialYearId, IsFinalDelivery)`

#### `ExecutiveAgency` — الجهة التنفيذية

| المفتاح | العمود | النوع | NULL |
| --- | --- | --- | --- |
| PK | `ExecutiveAgencyId` | `int` | لا |
|  | `Address` | `nvarchar(max)` | لا |
|  | `AgencyName` | `nvarchar(max)` | لا |
|  | `Email` | `nvarchar(max)` | لا |
|  | `IsActive` | `bit` | لا |
|  | `Phone` | `nvarchar(max)` | لا |

#### `ProjectAssignment` — إسناد المشروع

| المفتاح | العمود | النوع | NULL |
| --- | --- | --- | --- |
| PK | `AssignmentId` | `int` | لا |
| FK | `ContractTypeId` | `int` | لا |
| FK | `ContractorId` | `int` | نعم |
| FK | `SubProjectId` | `int` | لا |
|  | `AssignmentDate` | `datetime2` | لا |
|  | `ContractDate` | `datetime2` | نعم |
|  | `ContractNumber` | `nvarchar(max)` | نعم |
|  | `ContractValue` | `decimal(18,2)` | نعم |
|  | `ExpectedEndDate` | `datetime2` | لا |
|  | `ExpectedStartDate` | `datetime2` | لا |
|  | `IsLocked` | `bit` | لا |
|  | `Notes` | `nvarchar(max)` | نعم |

#### `ProjectAttachment` — مرفق المتابعة

| المفتاح | العمود | النوع | NULL |
| --- | --- | --- | --- |
| PK | `AttachmentId` | `int` | لا |
| FK | `FollowUpId` | `int` | لا |
|  | `FileName` | `nvarchar(max)` | لا |
|  | `FilePath` | `nvarchar(max)` | لا |
|  | `FileType` | `nvarchar(max)` | لا |
|  | `UploadDate` | `datetime2` | لا |

#### `ProjectFollowUp` — متابعة المشروع

| المفتاح | العمود | النوع | NULL |
| --- | --- | --- | --- |
| PK | `FollowUpId` | `int` | لا |
| FK | `DelayReasonId` | `int` | نعم |
| FK | `StatusId` | `int` | لا |
| FK | `SubProjectFinancialYearId` | `int` | لا |
|  | `FollowUpDate` | `datetime2` | لا |
|  | `Notes` | `nvarchar(max)` | نعم |
|  | `ProgressPercentage` | `decimal(18,2)` | لا |

### القوائم المرجعية والنظام

#### `AccountingUnits` — الوحدة الحسابية

| المفتاح | العمود | النوع | NULL |
| --- | --- | --- | --- |
| PK | `Id` | `int` | لا |
|  | `Name` | `nvarchar(max)` | لا |

#### `AuditLogs` — سجل التغييرات

| المفتاح | العمود | النوع | NULL |
| --- | --- | --- | --- |
| PK | `AuditLogId` | `int` | لا |
|  | `ChangedAt` | `datetime2` | لا |
|  | `ChangedByUserId` | `nvarchar(max)` | لا |
|  | `EntityId` | `int` | لا |
|  | `EntityName` | `nvarchar(100)` | لا |
|  | `FieldName` | `nvarchar(100)` | لا |
|  | `NewValue` | `nvarchar(max)` | نعم |
|  | `OldValue` | `nvarchar(max)` | نعم |

#### `ComponentTypes` — المكوّن العيني

| المفتاح | العمود | النوع | NULL |
| --- | --- | --- | --- |
| PK | `Id` | `int` | لا |
|  | `Name` | `nvarchar(max)` | لا |

#### `Governorate` — المحافظة

| المفتاح | العمود | النوع | NULL |
| --- | --- | --- | --- |
| PK | `GovernorateId` | `int` | لا |
|  | `GovernorateName` | `nvarchar(max)` | لا |

#### `Markaz` — المركز

| المفتاح | العمود | النوع | NULL |
| --- | --- | --- | --- |
| PK | `MarkazId` | `int` | لا |
| FK | `GovernorateId` | `int` | لا |
|  | `MarkazName` | `nvarchar(max)` | لا |

#### `ProjectLevels` — مستوى المشروع

| المفتاح | العمود | النوع | NULL |
| --- | --- | --- | --- |
| PK | `Id` | `int` | لا |
|  | `Name` | `nvarchar(max)` | لا |

#### `ProjectPriority` — أولوية المشروع

| المفتاح | العمود | النوع | NULL |
| --- | --- | --- | --- |
| PK | `Id` | `int` | لا |
|  | `Priority` | `nvarchar(max)` | لا |

#### `ProjectStatus` — حالة المشروع

| المفتاح | العمود | النوع | NULL |
| --- | --- | --- | --- |
| PK | `StatusId` | `int` | لا |
|  | `StatusName` | `nvarchar(max)` | لا |

#### `Village` — القرية

| المفتاح | العمود | النوع | NULL |
| --- | --- | --- | --- |
| PK | `VillageId` | `int` | لا |
| FK | `MarkazId` | `int` | لا |
|  | `VillageName` | `nvarchar(max)` | لا |

#### `AspNetUsers` — المستخدم

| المفتاح | العمود | النوع | NULL |
| --- | --- | --- | --- |
| PK | `Id` | `nvarchar(450)` | نعم |
|  | `AvatarContent` | `varbinary(max)` | نعم |
|  | `AvatarContentType` | `nvarchar(max)` | نعم |
|  | `CreatedAt` | `datetime2` | لا |
|  | `Email` | `nvarchar(256)` | نعم |
|  | `FullName` | `nvarchar(max)` | لا |
|  | `IsActive` | `bit` | لا |
|  | `PhoneNumber` | `nvarchar(max)` | نعم |
|  | `UserName` | `nvarchar(256)` | نعم |

قيود فريدة: `(NormalizedUserName)`
