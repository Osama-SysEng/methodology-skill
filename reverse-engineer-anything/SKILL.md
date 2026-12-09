---
name: reverse-engineer-anything
description: Super-powered reverse-engineering skill — REA methodology for studying binaries, packages, firmware, browsers, and building agent environments from live evidence for AI agents.
version: "2.0.0"
category: reverse-engineering
technologies:
  - rea
  - reverse-engineering
  - binary-analysis
  - evidence-ledger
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

# 🔍 Reverse-Engineer-Anything (REA) — مهارة الهندسة العكسية الفائقة

## ما يمكن لهذه المهارة أن تفعله في أي وكيل ذكاء اصطناعي

هذه المهارة تحول أي وكيل إلى **مهندس عكسية محترف** capable من دراسة أي برنامج (ثنائي، حزمة، Firmware، متصفح، GGUF، safetensors، APK، PE، ELF، Mach-O، SQLite، pyc، BEAM، إلخ) باستخدام منهجية REA (الأدلة → الاستنتاج → إعادة البناء) مع سجل أدلة كامل وتصنيف المرصود/المستنتج/المجهول.

القدرات:
1. دراسة الثنائيات الأصلية، المدارة، Electron/JavaScript، المغلقة، firmware، والمتصفحات
2. بناء AgentEnv bundles من تطبيق ويب مباشر أو captura
3. استخدام أدلة الشحن أو أدلة وقت التشغيل المطلوبة لشرح الميزات، مقارنة النسخ، تفكيك الكود، أو توجيه إعادة البناء
4. سجل الأدلة (Evidence Ledger): مرصود/مستنتج/مجهول
5. الملخص أولاً ثم الصفحات: استدعاء مرجعي للتفاصيل فقط عند الحاجة
6. خط إعادة البناء: تدقيق الهدف → نقاط إثبات → إعادة بناء مستقلة → اختبار على أمثلة حية → قياس الفروق

---

## 📋 المنهجية الجوهرية (REA Methodology)

### 1. وجه الهدف أولاً
اختر الأسلوب من نوع الهدف:
- موقع ويب ← أدوات المتصفح
- ASAR/JS ← تحليل الحزمة
- APK ← manifest + classes
- GGUF ← رأس الملف
- PE ← جداول الاستيراد
- SQLite ← المخطط (schema)

لا تشغّل تشخيصاً قبل كل استدعاء.

### 2. سجل الأدلة (Evidence Ledger)
كل استنتاج مصنف بدقة:
- **مرصود (observed)**: ما قرأته فعلاً من بايتات أو شبكة أو لقطات شاشة
- **مستنتج (inferred)**: أُبنى فوق مرصود لكنه ليس ظاهراً بذاته
- **مجهول (unknown)**: فجوة معلنة بصراحة مع الدليل الذي يحتاجها ليُحسم — إخفاء المجهول زور

### 3. الملخص أولاً ثم الصفحات
انطلق بالملخص المختصر، ثم أعمق فقط في الجزء الذي يجيب سؤالك. لا تكرر نداءً بلا تغيير في المدخلات.

### 4. سجّل المجهول
أي سؤال في انتظار عمل آخر يُدوَّن في السجل بدلاً من الافتراض.

### 5. التحقق على أمثلة حية
إعادة البناء تخضع لاختبار تُقارن فيه استجابات المبنى بالاستجابات الحقلية للهدف الأصلي — النجاح برقم مقاس لا بقول.

### 6. خلاصة صادقة
كل بند إما حُسِم بدليله أو قرر أنه مجهول بسبب معلن — "مكتمل" والفجاحات مفتوحة كذب.

---

## 📋 جدول الأهداف → الأسلوب

| الهدف | الأسلوب/الأداة | ملاحظة |
|-------|--------------|--------|
| موقع ويب | أدوات المتصفح + لقطات شاشة | السكربتات تُقرأ بتحليل JS |
| ASAR / تطبيق Electron | `analyze_javascript_application` (CLI بلا محرك) | وحدات + IPC + خريطة الاعتمادات |
| APK أندرويد | فحص مشحون static + أداة تفكيك منفصلة | manifest/classes/توقيع |
| Native (exe/dll) | محرك تحليل (Hopper/IDA/Ghidra/Kuna) | غير مثبت على الجهاز اليوم |
| GGUF / safetensors | رأس الملف ببايثون stdlib | البنية وخريطة التنسورات |
| .pyc | marshal بالبايثون stdlib | يُقرأ ولا يُفكَ كوداً |
| SQLite | sqlite3 stdlib | schema + جدول + صفوف |
| .NET assembly | فحص static للmetadata وCIL | بلا تنفيذ |
| Electron fuses | فحص راية التشغيل قبل --inspect | راية معطلة = يتجاهلها |

---

## 🧩 أمثلة عملية

### مثال 1: تحليل ملف Python pyc
```python
# scripts/analyze_pyc.py
import struct
import marshal
import dis
import sys
from pathlib import Path
from datetime import datetime

def analyze_pyc(filepath: str) -> dict:
    """تحليل ملف Python .pyc واستخراج معلوماته."""
    path = Path(filepath)
    if not path.exists():
        raise FileNotFoundError(f"الملف غير موجود: {filepath}")
    
    with open(path, "rb") as f:
        data = f.read()
    
    result = {
        "file": str(path),
        "size": len(data),
        "magic": None,
        "timestamp": None,
        "code_objects": [],
        "strings": [],
    }
    
    # قراءة الرمز السحري (4 بايتات أولى في Python 3.7+)
    if len(data) >= 4:
        magic = struct.unpack("<H", data[:2])[0]
        result["magic"] = f"0x{magic:04x}"
    
    # في Python 3.7+: البايتات 4-8 = flags، 8-12 = timestamp أو hash
    if len(data) >= 16:
        flags = struct.unpack("<I", data[4:8])[0]
        result["flags"] = flags
        
        if flags & 1:  # hash-based pyc
            result["hash"] = data[8:16].hex()
        else:  # timestamp-based
            timestamp = struct.unpack("<I", data[8:12])[0]
            result["timestamp"] = datetime.fromtimestamp(timestamp).isoformat()
            result["file_size"] = struct.unpack("<I", data[12:16])[0]
    
    # محاولة استخراج كائنات الكود (marshal)
    try:
        # تخطي الرأس (16 بايت في 3.7+)
        code = marshal.loads(data[16:])
        result["has_code_object"] = True
        result["code_type"] = type(code).__name__
        
        # تفكيك الأوامر (bytecode)
        instructions = list(dis.get_instructions(code))
        result["instruction_count"] = len(instructions)
        result["opcodes"] = list(set(instr.opname for instr in instructions))
        
        # استخراج السلاسل النصية
        for instr in instructions:
            if isinstance(instr.argval, str):
                result["strings"].append(instr.argval)
    except Exception as e:
        result["marshal_error"] = str(e)
        result["has_code_object"] = False
    
    return result

# استخدام
# result = analyze_pyc("app/module.cpython-314.pyc")
# print(json.dumps(result, ensure_ascii=False, indent=2))
```

### مثال 2: تحليل قاعدة بيانات SQLite
```python
# scripts/analyze_sqlite.py
import sqlite3
import json
from pathlib import Path
from typing import Dict, Any, List

def analyze_sqlite(filepath: str) -> Dict[str, Any]:
    """تحليل ملف قاعدة بيانات SQLite واستخراج المخطط والجداول."""
    path = Path(filepath)
    if not path.exists():
        raise FileNotFoundError(f"الملف غير موجود: {filepath}")
    
    result = {
        "file": str(path),
        "size": path.stat().st_size,
        "tables": [],
        "schema": {},
        "indexes": [],
    }
    
    conn = sqlite3.connect(str(path))
    cursor = conn.cursor()
    
    # جلب جميع الجداول
    cursor.execute("SELECT name, sql FROM sqlite_master WHERE type='table'")
    tables = cursor.fetchall()
    
    for table_name, create_sql in tables:
        table_info = {
            "name": table_name,
            "create_sql": create_sql,
            "columns": [],
            "row_count": 0,
        }
        
        # جلب الأعمدة
        cursor.execute(f"PRAGMA table_info({table_name})")
        columns = cursor.fetchall()
        for col in columns:
            table_info["columns"].append({
                "cid": col[0],
                "name": col[1],
                "type": col[2],
                "notnull": col[3],
                "default": col[4],
                "pk": col[5],
            })
        
        # عدد الصفوف
        cursor.execute(f"SELECT COUNT(*) FROM {table_name}")
        table_info["row_count"] = cursor.fetchone()[0]
        
        result["tables"].append(table_info)
        result["schema"][table_name] = create_sql
    
    # جلب الفهارس
    cursor.execute("SELECT name, tbl_name, sql FROM sqlite_master WHERE type='index'")
    indexes = cursor.fetchall()
    for idx_name, idx_table, idx_sql in indexes:
        result["indexes"].append({
            "name": idx_name,
            "table": idx_table,
            "sql": idx_sql,
        })
    
    conn.close()
    return result

# استخدام
# result = analyze_sqlite("app.db")
# print(json.dumps(result, ensure_ascii=False, indent=2))
```

### مثال 3: تحليل ملف PE (Imports)
```python
# scripts/analyze_pe_imports.py
import struct
from pathlib import Path
from typing import List, Dict

def analyze_pe_imports(filepath: str) -> Dict[str, List[str]]:
    """تحليل جداول الاستيراد لملف PE (نافذ windows)."""
    path = Path(filepath)
    if not path.exists():
        raise FileNotFoundError(f"الملف غير موجود: {filepath}")
    
    # هذا مثال توضيحي مبسط — في الإنتاج استخدم pefile أو lief
    result = {
        "file": str(path),
        "imports": {},
        "note": "تحليل PE كامل يتطلب مكتبة pefile أو lief",
    }
    
    with open(path, "rb") as f:
        data = f.read()
    
    # التحقق من توقيع PE
    if data[:2] != b"MZ":
        result["error"] = "ليس ملف PE صالح"
        return result
    
    # في تطبيق حقيقي، استخدم:
    # import pefile
    # pe = pefile.PE(filepath)
    # for entry in pe.DIRECTORY_ENTRY_IMPORT:
    #     result["imports"][entry.dll.decode()] = [imp.name.decode() for imp in entry.imports if imp.name]
    
    return result

# استخدام
# result = analyze_pe_imports("program.exe")
# print(json.dumps(result, ensure_ascii=False, indent=2))
```

### مثال 4: سجل الأدلة (Evidence Ledger)
```python
# scripts/evidence_ledger.py
from datetime import datetime, timezone
from enum import Enum
from typing import List, Optional
from pydantic import BaseModel
import json

class EvidenceType(str, Enum):
    OBSERVED = "observed"
    INFERRED = "inferred"
    UNKNOWN = "unknown"

class EvidenceEntry(BaseModel):
    id: str
    timestamp: str
    evidence_type: EvidenceType
    description: str
    source: str  # الملف، العنوان، الأداة المستخدمة
    confidence: float  # 0.0 إلى 1.0
    details: dict
    limitations: List[str] = []

class EvidenceLedger:
    """سجل الأدلة للهندسة العكسية."""
    
    def __init__(self):
        self.entries: List[EvidenceEntry] = []
        self.counter = 0
    
    def add(
        self,
        evidence_type: EvidenceType,
        description: str,
        source: str,
        confidence: float = 1.0,
        details: dict = None,
        limitations: List[str] = None,
    ) -> EvidenceEntry:
        """إضافة دليل إلى السجل."""
        self.counter += 1
        entry = EvidenceEntry(
            id=f"EV-{self.counter:04d}",
            timestamp=datetime.now(timezone.utc).isoformat(),
            evidence_type=evidence_type,
            description=description,
            source=source,
            confidence=confidence,
            details=details or {},
            limitations=limitations or [],
        )
        self.entries.append(entry)
        return entry
    
    def get_by_type(self, evidence_type: EvidenceType) -> List[EvidenceEntry]:
        """الحصول على الأدلة حسب النوع."""
        return [e for e in self.entries if e.evidence_type == evidence_type]
    
    def get_summary(self) -> dict:
        """ملخص السجل."""
        return {
            "total": len(self.entries),
            "observed": len(self.get_by_type(EvidenceType.OBSERVED)),
            "inferred": len(self.get_by_type(EvidenceType.INFERRED)),
            "unknown": len(self.get_by_type(EvidenceType.UNKNOWN)),
            "entries": [e.id for e in self.entries],
        }
    
    def export(self, filepath: str):
        """تصدير السجل إلى ملف JSON."""
        data = {
            "summary": self.get_summary(),
            "entries": [e.model_dump() for e in self.entries],
        }
        with open(filepath, "w", encoding="utf-8") as f:
            json.dump(data, f, ensure_ascii=False, indent=2)

# استخدام
ledger = EvidenceLedger()

# دليل مرصود
ledger.add(
    evidence_type=EvidenceType.OBSERVED,
    description="ملف PE يحتوي على جدول استيراد لـ kernel32.dll",
    source="program.exe",
    confidence=0.95,
    details={"dll": "kernel32.dll", "functions": ["CreateFile", "ReadFile"]},
)

# دليل مستنتج
ledger.add(
    evidence_type=EvidenceType.INFERRED,
    description="البرنامج يعالج ملفات محلية بناءً على استيراد CreateFile",
    source="استنتاج من جدول الاستيراد",
    confidence=0.7,
    limitations["لا يثبت أن CreateFile يُستخدم فعلياً في وقت التشغيل"],
)

# دليل مجهول
ledger.add(
    evidence_type=EvidenceType.UNKNOWN,
    description="هل يستخدم البرنامج التشفير؟",
    source="غير محدد",
    confidence=0.0,
    limitations=["need to analyze .rdata section or strings for crypto APIs"],
)

print(ledger.get_summary())
ledger.export("evidence_ledger.json")
```

---

## 🔌 دليل التكامل مع الوكلاء

```yaml
description: "Reverse-Engineer-Anything skill — REA methodology for binary analysis"
mode: edit
permissions: [edit, shell, read]
```

---

## 🧪 testes

```python
# tests/test_rea_skill.py
import pytest

def test_evidence_classification():
    """التحقق من تصنيف الأدلة."""
    from app.core.rea import EvidenceLedger, EvidenceType
    ledger = EvidenceLedger()
    
    entry = ledger.add(
        evidence_type=EvidenceType.OBSERVED,
        description="test",
        source="test.py",
        confidence=0.9,
    )
    
    assert entry.evidence_type == EvidenceType.OBSERVED
    assert entry.id == "EV-0001"
    assert 0.0 <= entry.confidence <= 1.0

def test_ledger_summary():
    """التحقق من ملخص السجل."""
    from app.core.rea import EvidenceLedger, EvidenceType
    ledger = EvidenceLedger()
    
    ledger.add(EvidenceType.OBSERVED, "obs1", "src1")
    ledger.add(EvidenceType.INFERRED, "inf1", "src2")
    ledger.add(EvidenceType.UNKNOWN, "unk1", "src3")
    
    summary = ledger.get_summary()
    assert summary["total"] == 3
    assert summary["observed"] == 1
    assert summary["inferred"] == 1
    assert summary["unknown"] == 1
```

---

## 📊 معيار الإنجاز

- [ ] منهجية REA مطبقة (الأدلة → الاستنتاج → إعادة البناء)
- [ ] سجل الأدلة مع تصنيف المرصود/المستنتج/المجهول
- [ ] الملخص أولاً ثم الصفحات
- [ ] تسجيل المجهول بدلاً من الافتراض
- [ ] التحقق على أمثلة حية
- [ ] خلاصة صادقة (لا "مكتمل" مع فجوات مفتوحة)
- [ ] جدول الأهداف → الأسلوب موثق
- [ ] أمثلة عملية: pyc, SQLite, PE imports, سجل الأدلة

---

## 🔒 حقوق الاستخدام

مفتوحة المصدر تحت رخصة **MIT**.
