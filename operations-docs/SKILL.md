---
name: operations-docs
description: Super-powered operations-docs skill — Imports, Document control, versioning, audit trails, and operational documentation for AI agents.
version: "2.0.0"
category: operations
technologies:
  - documentation
  - versioning
  - audit
  - excel
agent_compatible:
  - OpenCode
  - Claude-Code
  - Cline
  - Hermes-agent
permissions_needed:
  - edit
  - shell
  - read
---

# 📋 Operations-Docs — مهارة التشغيل والتوثيق الفائقة

## ما يمكن لهذه المهارة أن تفعله في أي وكيل ذكاء اصطناعي

هذه المهارة تحول أي وكيل إلى **أخصائي تشغيل وتوثيق** capable من إدارة الواردات، التحكم في المستندات، ترقيم الإصدارات، الاعتماد، الأرشفة، وسجلات流程 مع تدقيق كامل.

القدرات:
1. الواردات/العمليات: سجل استلام + فحص + حالات + ربط بالمخزون
2. المستندات: ترقيم إصدارات + اعتماد + أرشفة
3. دفتر دخول/خروج المركبات: سجل مغلق زمنياً بلا فجوات
4. Excel التشغيل: قوالب مقفلة الصيغ + تحقق إدخال + نسخ احتياطي يومي

---

## 📋 القواعد الجوهرية (إلزامية)

### 1. الواردات/العمليات
- سجل استلام + فحص + حالات (سليم/ناقص/مرفوض)
- ربط بالمخزون (راجع درس HR supply-chain)

### 2. المستندات
- ترقيم إصدارات + اعتماد + أرشفة

### 3. دفتر دخول/خروج
- سجل مغلق زمنياً بلا فجوات

### 4. Excel التشغيل
- قوالب مقفلة الصيغ
- تحقق إدخال
- نسخ احتياطي يومي

---

## 🧩 أمثلة عملية

### مثال 1: سجل استلام وفحص الواردات
```python
from datetime import datetime, timezone
from enum import Enum
from typing import List, Optional
from pydantic import BaseModel

class ItemCondition(str, Enum):
    GOOD = "سليم"
    DAMAGED = "ناقص"
    REJECTED = "مرفوض"

class IncomingItem(BaseModel):
    item_id: str
    item_name: str
    quantity: int
    condition: ItemCondition
    received_at: datetime
    inspected_by: str
    notes: Optional[str] = None
    linked_inventory_id: Optional[str] = None

class IncomingLog:
    def __init__(self):
        self.items: List[IncomingItem] = []
    
    def receive_item(self, item: IncomingItem) -> IncomingItem:
        """تسجيل استلام عنصر مع فحص."""
        item.received_at = datetime.now(timezone.utc)
        self.items.append(item)
        return item
    
    def get_items_by_condition(self, condition: ItemCondition) -> List[IncomingItem]:
        """البحث عن العناصر حسب حالتها."""
        return [item for item in self.items if item.condition == condition]
    
    def link_to_inventory(self, item_id: str, inventory_id: str):
        """ربط عنصر بالمخزون."""
        for item in self.items:
            if item.item_id == item_id:
                item.linked_inventory_id = inventory_id
                break

# استخدام
log = IncomingLog()
item = IncomingItem(
    item_id="INV-001",
    item_name="خادم Dell PowerEdge",
    quantity=2,
    condition=ItemCondition.GOOD,
    received_at=datetime.now(timezone.utc),
    inspected_by="المهندس أحمد",
)
log.receive_item(item)
log.link_to_inventory("INV-001", "WH-A-01-05")
```

### مثال 2: إدارة المستندات مع ترقيم الإصدارات
```python
from datetime import datetime, timezone
from typing import Optional
from pydantic import BaseModel
import hashlib

class Document(BaseModel):
    doc_id: str
    title: str
    version: str = "1.0.0"
    status: str = "draft"  # draft, under_review, approved, archived
    approved_by: Optional[str] = None
    created_at: datetime
    updated_at: datetime
    file_hash: str
    content: str

class DocumentControl:
    def __init__(self):
        self.documents: dict = {}
    
    def create_document(self, doc_id: str, title: str, content: str) -> Document:
        """إنشاء مستند جديد."""
        file_hash = hashlib.sha256(content.encode("utf-8")).hexdigest()
        now = datetime.now(timezone.utc)
        doc = Document(
            doc_id=doc_id,
            title=title,
            content=content,
            file_hash=file_hash,
            created_at=now,
            updated_at=now,
        )
        self.documents[doc_id] = doc
        return doc
    
    def submit_for_review(self, doc_id: str, reviewer: str):
        """إرسال للمراجعة."""
        doc = self.documents[doc_id]
        doc.status = "under_review"
        doc.updated_at = datetime.now(timezone.utc)
    
    def approve_document(self, doc_id: str, approver: str):
        """اعتماد المستند."""
        doc = self.documents[doc_id]
        doc.status = "approved"
        doc.approved_by = approver
        doc.updated_at = datetime.now(timezone.utc)
    
    def archive_document(self, doc_id: str):
        """أرشفة المستند."""
        doc = self.documents[doc_id]
        doc.status = "archived"
        doc.updated_at = datetime.now(timezone.utc)
    
    def new_version(self, doc_id: str, new_content: str) -> Document:
        """إصدار جديد من المستند."""
        old = self.documents[doc_id]
        major, minor, patch = map(int, old.version.split("."))
        new_version = f"{major}.{minor + 1}.0"
        
        file_hash = hashlib.sha256(new_content.encode("utf-8")).hexdigest()
        now = datetime.now(timezone.utc)
        
        new_doc = Document(
            doc_id=doc_id,
            title=old.title,
            version=new_version,
            status="draft",
            created_at=old.created_at,
            updated_at=now,
            file_hash=file_hash,
            content=new_content,
        )
        self.documents[doc_id] = new_doc
        return new_doc

# استخدام
control = DocumentControl()
doc = control.create_document(
    doc_id="DOC-001",
    title="دليل تشغيل النظام",
    content="المحتوى الأولي..."
)
control.submit_for_review(doc.doc_id, "المدير technical")
control.approve_document(doc.doc_id, "المدير العام")
```

### مثال 3: دفتر دخول/خروج مركبات مع سجل مغلق زمنياً
```python
from datetime import datetime, timezone
from typing import List, Optional
from pydantic import BaseModel

class VehicleEntry(BaseModel):
    entry_id: str
    vehicle_plate: str
    driver_name: str
    entry_time: datetime
    exit_time: Optional[datetime] = None
    purpose: str
    authorized_by: str
    is_closed: bool = False

class VehicleLog:
    def __init__(self):
        self.entries: List[VehicleEntry] = []
        self.entry_counter = 0
    
    def record_entry(self, vehicle_plate: str, driver_name: str, purpose: str, authorized_by: str) -> VehicleEntry:
        """تسجيل دخول مركبة."""
        self.entry_counter += 1
        entry = VehicleEntry(
            entry_id=f"VEH-{self.entry_counter:06d}",
            vehicle_plate=vehicle_plate,
            driver_name=driver_name,
            entry_time=datetime.now(timezone.utc),
            purpose=purpose,
            authorized_by=authorized_by,
        )
        self.entries.append(entry)
        return entry
    
    def record_exit(self, entry_id: str):
        """تسجيل خروج مركبة."""
        for entry in self.entries:
            if entry.entry_id == entry_id and not entry.is_closed:
                entry.exit_time = datetime.now(timezone.utc)
                entry.is_closed = True
                return entry
        raise ValueError(f"لا يوجد دخول مفتوح للمعرف: {entry_id}")
    
    def get_open_entries(self) -> List[VehicleEntry]:
        """الحصول على المداخل غير المغلقة (فجوات في السجل)."""
        return [e for e in self.entries if not e.is_closed]
    
    def verify_no_gaps(self) -> bool:
        """التحقق من عدم وجود فجوات في السجل."""
        open_entries = self.get_open_entries()
        return len(open_entries) == 0

# استخدام
vehicle_log = VehicleLog()
entry = vehicle_log.record_entry(
    vehicle_plate="ABC-123",
    driver_name="محمد علي",
    purpose="تسليم مواد",
    authorized_by="المسؤول عن المستودع",
)
vehicle_log.record_exit(entry.entry_id)
assert vehicle_log.verify_no_gaps() == True
```

### مثال 4: قالب Excel مع تحقق إدخال
```python
# scripts/create_excel_template.py
import openpyxl
from openpyxl.styles import Protection, Font, PatternFill
from openpyxl.worksheet.datavalidation import DataValidation

def create_operations_template(filepath: str):
    """إنشاء قالب تشغيل مع تحقق إدخال وصيغ مقفلة."""
    wb = openpyxl.Workbook()
    ws = wb.active
    ws.title = "الواردات"
    
    # العناوين
    headers = ["رقم العنصر", "اسم العنصر", "الكمية", "الحالة", "تاريخ الاستلام", "ملاحظات"]
    for col, header in enumerate(headers, 1):
        cell = ws.cell(row=1, column=col, value=header)
        cell.font = Font(bold=True, color="FFFFFF")
        cell.fill = PatternFill(start_color="1F4E79", end_color="1F4E79", fill_type="solid")
    
    # تحقق إدخال للحالة
    dv = DataValidation(type="list", formula1='"سليم,ناقص,مرفوض"', allow_blank=False)
    dv.error = "يرجى اختيار حالة صحيحة"
    dv.errorTitle = "حالة غير صالحة"
    ws.add_data_validation(dv)
    dv.add(f"D2:D1000")
    
    # قفل الصيغ (إذا وُجدت)
    for row in ws.iter_rows(min_row=2, max_row=1000):
        for cell in row:
            cell.protection = Protection(locked=False)  # الخلايا القابلة للتحرير
    
    # حماية الورقة (الصيغ مقفلة)
    ws.protection.sheet = True
    ws.protection.password = "CHANGE-ME"
    
    wb.save(filepath)

# استخدام
create_operations_template("templates/operations_template.xlsx")
```

---

## 🔌 دليل التكامل مع الوكلاء

```yaml
description: "Operations-Docs skill — Imports + Document control"
mode: edit
permissions: [edit, shell, read]
```

---

## 🧪 testes

```python
# tests/test_operations_skill.py
import pytest

def test_vehicle_log_no_gaps():
    """التحقق من عدم وجود فجوات في دفتر المركبات."""
    from app.core.operations import VehicleLog
    log = VehicleLog()
    entry = log.record_entry("ABC-123", "سائق", "غرض", "مؤذن")
    log.record_exit(entry.entry_id)
    assert log.verify_no_gaps() == True

def test_document_versioning():
    """التحقق من ترقيم إصدارات المستندات."""
    from app.core.operations import DocumentControl
    control = DocumentControl()
    doc = control.create_document("DOC-001", "اختبار", "المحتوى")
    assert doc.version == "1.0.0"
    new_doc = control.new_version("DOC-001", "المContent المحدث")
    assert new_doc.version == "1.1.0"
```

---

## 📊 معيار الإنجاز

- [ ] سجل استلام + فحص + حالات (سليم/ناقص/مرفوض)
- [ ] ربط بالمخزون
- [ ] ترقيم إصدارات + اعتماد + أرشفة للمستندات
- [ ] سجل مغلق زمنياً بدون فجوات لدخول/خروج المركبات
- [ ] قوالب Excel مع صيغ مقفلة + تحقق إدخال + نسخ احتياطي يومي

---

## 🔒 حقوق الاستخدام

مفتوحة المصدر تحت رخصة **MIT**.
