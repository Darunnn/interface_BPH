# ConHIS_Service_XPHL7

โปรแกรม Windows Forms (ชื่อหน้าจอ **ConHIS Service - Drug Dispense Monitor**) อ่านข้อมูลใบสั่งยารูปแบบ HL7 จากฐานข้อมูล MySQL ทั้ง IPD และ OPD แปลงเป็น JSON แล้วส่งไปยัง Drug Dispenser API

## เทคโนโลยี

- C# / WinForms บน .NET Framework 4.7.2
- Visual Studio 2022 (solution: `ConHIS_Service_XPHL7.sln`)
- MySQL ผ่าน `MySql.Data` 9.4.0
- `Newtonsoft.Json`

## การติดตั้งและ Build

1. เปิด `ConHIS_Service_XPHL7.sln`
2. Restore NuGet packages ตาม `packages.config`
3. ตรวจสอบ reference ของ `Newtonsoft.Json` ปัจจุบันชี้ไปที่โฟลเดอร์ `Downloads` นอกโปรเจกต์ และไม่อยู่ใน `packages.config` เครื่องอื่นอาจต้องติดตั้งผ่าน NuGet ก่อน
4. Build แล้วสร้างไฟล์เชื่อมต่อฐานข้อมูลในโฟลเดอร์เดียวกับ `.exe`

## การตั้งค่า

ตั้งค่าได้จากปุ่ม **Settings** หรือแก้ไฟล์โดยตรง

### ฐานข้อมูล

| ไฟล์ | ใช้กับ |
|---|---|
| `Connection\connectdatabase.ini` | OPD (จำเป็นต้องมี) |
| `Connection\connectdatabase_ipd.ini` | IPD (ถ้าไม่มีหรือว่าง จะใช้ค่าของ OPD) |

ตัวอย่าง:

```ini
Server=<host>;
Database=<database>;
User Id=<user>;
Password=<password>;
Charset=UTF8;
```

`Charset` ใช้เลือกการถอดรหัสข้อมูล HL7 รองรับ `UTF8` และ `TIS-620` แยกกันระหว่าง OPD และ IPD

### API และการประมวลผล: `Config\appsettings.ini`

ถ้าไม่มีไฟล์ โปรแกรมจะสร้างค่าเริ่มต้นให้

| Key | ค่าเริ่มต้น | หมายเหตุ |
|---|---|---|
| `ApiEndpoint` | `https://localhost:8080/api/conHIS/insertPrescription` | จำเป็นต้องมี และห้ามมีเครื่องหมาย `=` ในค่า |
| `ProcessingIntervalSeconds` | `5` | รอบการตรวจสอบข้อมูลใหม่ |
| `ApiTimeoutSeconds` | `30` | อ่านค่าแล้วแต่ยังไม่ได้ใช้ (timeout กำหนดตายตัว 30 วินาที) |
| `ApiRetryAttempts` | `3` | ยังไม่ได้ใช้ |
| `ApiRetryDelaySeconds` | `5` | ยังไม่ได้ใช้ |
| `MaxProcessingBatchSize` | `20` | ยังไม่ได้ใช้ (query ดึงสูงสุด 500 รายการ) |
| `AutoStart` | `true` | ยังไม่ได้ใช้ (เริ่มอัตโนมัติเสมอเมื่อพบตาราง) |

การกด Save ในหน้า Settings จะเขียนไฟล์ใหม่ โดยกำหนด `ProcessingIntervalSeconds=30`, `MaxProcessingBatchSize=50`, `AutoStart=true` และลบคอมเมนต์เดิม

หลังเปลี่ยนการเชื่อมต่อฐานข้อมูลหรือ API Endpoint ควร **ปิดและเปิดโปรแกรมใหม่**

### การเก็บ Log: `App.config`

`LogRetentionDays` ค่าเริ่มต้น 30 วัน

## ฐานข้อมูล

ใช้ตาราง `drug_dispense_ipd` และ `drug_dispense_opd`

| คอลัมน์ | ความหมาย |
|---|---|
| `drug_dispense_ipd_id` / `drug_dispense_opd_id` | รหัสรายการ |
| `presc_id` | เลขใบสั่งยา |
| `drug_request_msg_type` | ประเภทข้อความ |
| `hl7_data` | ข้อมูล HL7 (binary) |
| `drug_dispense_datetime` | วันเวลาของรายการ |
| `recieve_status` | `N` รอประมวลผล, `Y` สำเร็จ, `F` ล้มเหลว |
| `recieve_status_datetime` | วันเวลาที่อัปเดตสถานะ |
| `recieve_order_type` | ประเภทคำสั่ง (OPD ใช้ก่อนค่าใน HL7) |

ชื่อคอลัมน์สะกดว่า `recieve` ตามที่โค้ดใช้งานจริง

## ขั้นตอนการทำงาน

1. ดึงรายการที่ `recieve_status = 'N'` เรียงตามเวลา
2. ถอดรหัสตาม Charset แล้ว parse HL7
3. บันทึก HL7 ดิบ, ข้อมูลที่ parse แล้ว และ JSON request
4. ตรวจ Order Control

| Order Control | IPD | OPD |
|---|---|---|
| `NW` (สั่งใหม่) | ส่ง API | ส่ง API |
| `RP` (แทนที่) | ส่ง API | ไม่ส่ง และบันทึกเป็น `F` |
| อื่น ๆ | บันทึกเป็น `F` | บันทึกเป็น `F` |

IPD อ่าน Order Control จาก HL7 (ORC-1) ส่วน OPD ใช้ `recieve_order_type` ก่อน ถ้าว่างจึงใช้ ORC-1

5. ส่ง `POST` เป็น JSON รูปแบบ `{ "data": [ ... ] }` หนึ่ง element ต่อยาหนึ่งรายการ
6. API ตอบกลับเป็น array ของ `{ UniqID, Status, Message }` โดยโปรแกรมตรวจ `Status` ของรายการแรก แล้วอัปเดตเป็น `Y` หรือ `F`

## HL7 Segments ที่รองรับ

`MSH`, `PID`, `PV1`, `ORC`, `AL1`, `RXE`, `RXD`, `RXR`, `NTE` (segment อื่นจะถูกข้าม)

- `RXE` และ `RXD` เก็บรวมเป็นรายการยาชุดเดียวกัน
- ถ้า field 7 ถูกตัดด้วย `|` โปรแกรมจะพยายามรวมกลับ
- ปีที่มากกว่า 2400 (พ.ศ.) จะถูกลบ 543 ก่อนส่ง API (ยกเว้นเครื่องที่ใช้ปฏิทินพุทธศักราช)

## ความต่างของ JSON ระหว่าง IPD และ OPD

| Field | IPD | OPD |
|---|---|---|
| `f_orderitemnameTH` | ชื่อส่วนที่ 2 ของ RXD-2.5 (DrugNamePrint) | ชื่อส่วนที่ 3 (DrugNameThai) |
| `f_instructiondesc` | RXD-33 | บรรทัดวิธีใช้จาก RXD-7 |
| `f_dosage` | แยกตัวเลขจากข้อความวิธีใช้ภาษาไทย | RXD-10 |
| `f_drugallergy` | จาก AL1 (ไม่เกิน 200 ตัวอักษร) | ไม่ส่ง |
| `f_comment` | ORC-4.1 | ไม่ส่ง |
| `f_dispensestatus` | `2` ถ้าแยกขนาดยาไม่ได้หรือเป็น 0, นอกนั้น `0` | `0` |
| `f_io_flag` | `I` | `O` |

`f_status` เป็น `0` สำหรับ `NW` และ `1` สำหรับ `RP`

การเลือกเครื่อง (`f_tomachineno`):

- **IPD:** ถ้าวิธีใช้มีคำว่า "มีอาการ" เป็น `0` ถัดมาถ้า ORC-4.1 เป็น `BCH` เป็น `2` จากนั้นใช้ค่า RXR-3 ถ้าไม่มี RXR และ RXD-8 มีคำว่า `proud` เป็น `2` นอกนั้น `0`
- **OPD:** ใช้ค่า RXR-3 ถ้าไม่มี RXR และ RXD-8 มีคำว่า `proud` เป็น `2` นอกนั้น `0`

## การใช้งานหน้าจอ

- เปิดโปรแกรมแล้ว service IPD/OPD เริ่มอัตโนมัติเมื่อเชื่อมต่อได้และพบตาราง
- **Start/Stop IPD, OPD** ควบคุมแยกกัน
- **Manual Check** ตรวจสอบรายการค้างทันที
- **Export HL7** บันทึกข้อมูล HL7 ของแถวที่เลือกเป็น `.bin` หรือ `.hl7`
- ค้นหาตามวันที่ และ Order No / HN
- การ์ดสรุป (ทั้งหมด, สำเร็จ, ล้มเหลว, IPD, OPD) คลิกเพื่อกรองได้
- ปุ่ม **View** เปิดรายละเอียด HL7 แยกแท็บตาม segment พร้อมแท็บ Logs
- ตรวจการเชื่อมต่อทุก 5 วินาที หยุด service เมื่อหลุด และเริ่มใหม่เมื่อกลับมา

## โฟลเดอร์ Log

อยู่ในโฟลเดอร์เดียวกับ `.exe`

| ตำแหน่ง | เนื้อหา |
|---|---|
| `log\yyyy-MM-dd.log` | log ทั่วไป |
| `logreaderror\yyyy-MM-dd\` | ข้อผิดพลาด |
| `hl7_raw_ipd\`, `hl7_raw_opd\` | HL7 ดิบ |
| `hl7_parsed_ipd\`, `hl7_parsed_opd\` | ข้อมูลหลัง parse (JSON) |
| `api_json_request\ipd\`, `api_json_request\opd\` | JSON ที่ส่ง API |
| `Connection\yyyy-MM-dd\` | สถานะการเชื่อมต่อ |

โฟลเดอร์ย่อยตามวันที่จะถูกลบเมื่อมีการเขียน log ใหม่ในโฟลเดอร์นั้น ส่วนไฟล์ใน `log\` จะถูกลบเมื่อบันทึก Settings

## โครงสร้างโปรเจกต์

```
ConHIS_Service_XPHL7/
├── Program.cs
├── App.config, packages.config, ConHIS_Service_XPHL7.csproj
├── Configuration/AppConfig.cs
├── Models/        DatabaseModels.cs, HL7Models.cs, HL7ModelsIPD.cs
├── PagesFrom/     Form1, HL7DetailForm, SettingFrom (.cs, .Designer.cs, .resx)
├── Services/      ApiService, DatabaseService, DrugDispenseProcessor,
│                  HL7Service, HL7ServiceIPD, Encodeing
├── Utils/LogManager.cs
└── Properties/    AssemblyInfo, Resources, Settings
```

ลำดับการเรียกหลัก: `Form1` (timer) → `DrugDispenseProcessor` → `DatabaseService` → `EncodingService` → `HL7Service` → `ApiService` → อัปเดตสถานะใน DB

## จะแก้เรื่องไหน ไปที่ไหน

| ต้องการแก้ | ไฟล์ / ฟังก์ชัน |
|---|---|
| ค่าที่ส่งไป API | `DrugDispenseProcessor` → `CreatePrescriptionBodyIPD` (IPD), `CreatePrescriptionBody` (OPD) |
| การแยกขนาดยาจากข้อความ | `DrugDispenseProcessor` → `DosagePatterns`, `ExtractDosage*` |
| การอ่าน HL7 | `HL7Service` → `ParseXXX` และโมเดลใน `HL7Models.cs` |
| หน่วยยาที่รู้จัก | `HL7Service` → `knownUnits` (มีทั้งใน `ParseRXE` และ `ParseRXD`) |
| คำสั่ง NW / RP | `ProcessSingleOrder` (IPD), `ProcessSingleOpdOrder` (OPD) |
| SQL | `DatabaseService` |
| หน้าจอหลัก | `Form1.cs`, `Form1.Designer.cs` |
| ค่าตั้งค่า | `AppConfig.cs` และ `SettingFrom.cs` (แก้คู่กัน) |
| Log | `LogManager.cs` |

## รายละเอียดแต่ละไฟล์

### Program.cs

| ฟังก์ชัน | หน้าที่ |
|---|---|
| `Main` | กันเปิดโปรแกรมซ้ำด้วย Mutex, ตั้ง exception handler แล้วเปิด `Form1` |
| `Application_ThreadException` | บันทึกข้อผิดพลาดจาก UI thread |
| `CurrentDomain_UnhandledException` | บันทึกข้อผิดพลาดระดับ AppDomain |
| `TaskScheduler_UnobservedTaskException` | บันทึกข้อผิดพลาดจาก Task และป้องกันโปรแกรมปิด |

### Configuration/AppConfig.cs

| ฟังก์ชัน | หน้าที่ |
|---|---|
| `LoadConfiguration`, `ReloadConfiguration` | โหลดหรือโหลดใหม่ทั้งการเชื่อมต่อและค่า API |
| `LoadConnectionString` | อ่านไฟล์ `.ini` ของ OPD และ IPD |
| `LoadAppSettings` | อ่าน `appsettings.ini` |
| `CreateDefaultConfig` | สร้าง `appsettings.ini` ค่าเริ่มต้น |
| `GetConfigurationSummary` | สรุปค่าตั้งค่าเป็นข้อความ |
| `GetServerFromConnectionString`, `GetDatabaseFromConnectionString` | ดึงชื่อ Server / Database |

### Models

| ไฟล์ | เนื้อหา |
|---|---|
| `DatabaseModels.cs` | `DrugDispenseipd`, `DrugDispenseopd` ตรงกับแถวในตาราง |
| `HL7Models.cs` | `HL7Message` และคลาสของแต่ละ segment (ใช้งานจริง) |
| `HL7ModelsIPD.cs` | ชุดคลาสลงท้าย `_IPD` ใช้กับ `HL7ServiceIPD` เท่านั้น (ยังไม่ถูกเรียกใช้) |

### Services/DrugDispenseProcessor.cs

| ฟังก์ชัน | หน้าที่ |
|---|---|
| `ProcessPendingOrders` / `ProcessPendingOpdOrders` | วนประมวลผลรายการค้างของ IPD / OPD |
| `ProcessSingleOrder` / `ProcessSingleOpdOrder` | ถอดรหัส, parse, แยก NW/RP และอัปเดตสถานะหนึ่งรายการ |
| `ProcessNewOrder` | สร้าง JSON, ส่ง API และตรวจผลของคำสั่ง NW |
| `ProcessReplaceOrder` | เหมือนข้างบน สำหรับ RP (โค้ดเกือบซ้ำกัน) |
| `CreatePrescriptionBody` / `CreatePrescriptionBodyIPD` | แปลง HL7 เป็น JSON ของ OPD / IPD |
| `ExtractDosage` | หาขนาดยาจากข้อความ "ครั้งละ ..." |
| `ExtractDosageFallbackFront` | หาจำนวนเม็ดตัวแรกในข้อความ |
| `ExtractDosageCombined` | รวมสองวิธีข้างบน ใช้จริงกับ IPD |

### Services/DatabaseService.cs

| ฟังก์ชัน | หน้าที่ |
|---|---|
| `TestConnection` / `TestIPDConnection` | ทดสอบการเชื่อมต่อ OPD / IPD |
| `CheckTableExists`, `CheckTableExistsOnConnection` | ตรวจว่ามีตาราง |
| `GetPendingDispenseData` / `GetPendingDispenseOpdData` | ดึงรายการสถานะ `N` ของ IPD / OPD |
| `GetPendingDispenseDataByOrderType` | เลือกดึงตามประเภท (แปลง OPD เป็นโมเดล IPD) |
| `UpdateReceiveStatus` / `UpdateReceiveOpdStatus` | อัปเดตสถานะ `Y` / `F` |
| `GetAllDispenseDataByDate` | ดึงประวัติ `Y`, `F` ตามวันที่ |
| `GetAllDispenseDataByDateAndSearch` | เหมือนข้างบน พร้อมค้นข้อความใน HL7 |
| `GetHL7DataByOrderNoAndType` | ดึง HL7 ล่าสุดของ Order No สำหรับ Export |
| `ReadDrugDispenseFromReader`, `ReadStatusChar`, `SafeGet*` | อ่านค่าจาก reader อย่างปลอดภัย |

### Services/HL7Service.cs

| ฟังก์ชัน | หน้าที่ |
|---|---|
| `ParseHL7Message` | แยกบรรทัดและเรียก parser ตาม segment |
| `ParseMSH`, `ParsePID`, `ParsePV1`, `ParseORC` | ข้อมูลข้อความ, ผู้ป่วย, การเข้ารับบริการ, คำสั่ง |
| `ParseAL1`, `ParseRXR`, `ParseNTE` | แพ้ยา, ทางให้ยา, หมายเหตุ |
| `ParseRXE`, `ParseRXD` | รายการยา (โค้ดซ้ำกัน แก้ต้องแก้ทั้งคู่) |
| `IsValidField8OrLater` | ตัดสินว่า field ยังเป็นส่วนต่อของ field 7 หรือไม่ |
| `GetField`, `GetComponent`, `ParseDateTime`, `ParseInt` | ตัวช่วยอ่านค่า |

### Services ไฟล์อื่น

| ไฟล์ | ฟังก์ชันและหน้าที่ |
|---|---|
| `HL7ServiceIPD.cs` | โครงสร้างคล้าย `HL7Service` แต่รวม logic ยาไว้ที่ `ParseRXDOrRXE` และมี `BuildAdjustedFields` (ยังไม่ถูกเรียกใช้) |
| `ApiService.cs` | `SendToMiddlewareWithResponse` ส่ง JSON แบบ POST และคืนข้อความตอบกลับ, `Dispose` ปิด HttpClient |
| `Encodeing.cs` | `FromConnectionConfig` อ่าน Charset, `DecodeHl7Data` แปลง byte เป็นข้อความ, `GetEncodingFromConnectionString` |

### PagesFrom/Form1.cs (หน้าจอหลัก)

| กลุ่ม | ฟังก์ชัน |
|---|---|
| เริ่มต้น / ปิด | `Form1_Load`, `InitializeDataTable`, `InitializePanelPaintEvents`, `InitializeExportButton`, `Form1_FormClosing` |
| ตรวจการเชื่อมต่อ | `StartConnectionMonitor`, `StopConnectionMonitor`, `ConnectionCheckCallback` (หยุด/เริ่ม service เมื่อหลุดหรือกลับมา), `ResetNotificationFlags`, `CheckTableExists` |
| Service | `StartIPDService`, `StartOPDService`, `StopIPDService`, `StopOPDService`, `IPDTimerCallback`, `OPDTimerCallback` |
| ประมวลผล | `CheckPendingOrders`, `ProcessOrderResult` (เพิ่มผลลงตาราง) |
| โหลด / ค้นหา / กรอง | `LoadDataBySelectedDate`, `ApplyFilter` (กด Enter), `ApplyStatusFilter`, `ApplyOrderTypeFilter` |
| ปุ่มและ event | `StartStop*Button_Click`, `ManualCheckButton_Click`, `SearchButton_Click`, `RefreshButton_Click`, `SettingsButton_Click`, `DateTimePicker_ValueChanged`, `SearchTextBox_KeyDown`, `*Panel_Click` |
| ตารางข้อมูล | `AddRowToGrid`, `AddRowToGridDirect`, `AddViewButtonColumn`, `ApplyRowColors`, `DataGridView_CellClick` (เปิดรายละเอียด), `DataGridView_SelectionChanged`, `DataGridView_ColumnHeaderMouseClick` |
| Export | `ExportButton_Click`, `SanitizeFileName`, `FormatFileSize` |
| อัปเดตหน้าจอ | `UpdateStatus`, `UpdateLastCheck`, `UpdateLastFound`, `UpdateLastSuccess`, `UpdateConnectionStatus`, `UpdateStatusSummary`, `UpdatePanelStyles`, `DrawPanelTopBar`, `UpdateStatusFilterButtons`, `UpdateButtonState`, `UpdateServiceStatus`, `UpdateServiceButtonStates`, `ShowAutoCloseMessageBox` |

ปุ่ม Search ดึงข้อมูลจาก DB ใหม่ ส่วนการกด Enter กรองเฉพาะข้อมูลในตาราง

### PagesFrom/HL7DetailForm.cs

| ฟังก์ชัน | หน้าที่ |
|---|---|
| `LoadData` | สร้างตารางในแต่ละแท็บ segment |
| `LoadObject`, `LoadObjectProperties`, `LoadCollection` | แสดง property อัตโนมัติ (เพิ่ม field ในโมเดลแล้วจะแสดงเอง) |
| `LoadOrderLogs`, `GetLogsForOrder` | ค้นหา log ของ Order No |
| `GetLogFilesWithDateFolder`, `ParseLogEntry` | หาไฟล์ log และแยกรายการ |
| `BtnRefreshLogs_Click`, `BtnExportLogs_Click` | รีเฟรชและส่งออก log |
| `CreateDataGridView`, `CreateFieldValueTable`, `IsSimpleType`, `IsCollection` | ตัวช่วย |

### PagesFrom/SettingFrom.cs

| ฟังก์ชัน | หน้าที่ |
|---|---|
| `LoadCurrentSettings` และ `Load*Settings` | อ่านค่า OPD, IPD, API และ Log มาแสดง |
| `CopyOPDToIPDFields`, `UpdateSameAsOPDCheckbox`, `ChkSameAsOPD_CheckedChanged` | ตัวเลือก IPD ใช้ค่าเดียวกับ OPD |
| `BtnTestConnection_Click`, `BtnTestConnectionIPD_Click`, `TestConnection` | ทดสอบการเชื่อมต่อ |
| `BtnSave_Click` และ `Save*Settings` | บันทึกลงไฟล์ |
| `ValidateInputs`, `ValidateDatabaseInputs`, `Show` | ตรวจข้อมูลก่อนบันทึก |
| `BtnCancel_Click` | ยืนยันการยกเลิก |

### Utils/LogManager.cs

| ฟังก์ชัน | หน้าที่ |
|---|---|
| `LogInfo`, `LogWarning`, `LogToFile` | log ทั่วไป |
| `LogError`, `LogReadError` | log ข้อผิดพลาด |
| `LogRawHL7Data`, `LogParsedHL7Data`, `LogApiJsonRequest` | เก็บ HL7 ดิบ, ผล parse และ JSON ที่ส่ง |
| `LogConnectDatabase` | สถานะการเชื่อมต่อ |
| `CleanOldLogs`, `CleanOldLogFolders`, `CleanOldLogFiles` | ลบ log เก่า |
| `ReloadLogRetentionDays`, `LoadLogRetentionDaysFromConfig` | อ่านจำนวนวันที่เก็บ |
| `SanitizeFileName` | ทำชื่อไฟล์ให้ปลอดภัย |

### ไฟล์ประกอบ

- `*.Designer.cs` และ `*.resx` เป็น layout และ resource ของฟอร์ม ควรแก้ผ่าน Visual Studio Designer
- `App.config` เก็บ `LogRetentionDays` และ binding redirect
- `Properties/` เป็นข้อมูล assembly และไฟล์ที่ระบบสร้างให้

## ข้อควรทราบ / ปัญหาที่พบจากโค้ด

- `Form1_Load` ถูกผูก event สองครั้ง (ใน constructor และ Designer) ทำให้การเริ่มต้นทำงานซ้ำ ควรแก้ก่อนใช้งานจริง
- แท็บ Logs ค้นหา `hl7_raw\hl7_data_raw_*.log` แต่โปรแกรมบันทึกเป็น `hl7_raw_ipd|opd\...\hl7_raw_*.log` จึงไม่พบ HL7 ดิบ
- ควรตรวจสอบค่า `recieve_order_type` ของตาราง OPD ถ้าเก็บเป็น `OPD` แทน `NW`/`RP` รายการจะถูกบันทึกเป็น `F`
- รหัสผ่านฐานข้อมูลเก็บเป็นข้อความธรรมดา และ log มีข้อมูลผู้ป่วย ควรจำกัดสิทธิ์การเข้าถึงโฟลเดอร์โปรแกรม