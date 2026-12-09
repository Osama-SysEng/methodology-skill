---
name: craft-anything
description: Super-powered craft-anything skill — Study any program, then build your version with evidence (clean-room + deep patterns) for AI agents.
version: "2.0.0"
category: crafting
technologies:
  - craft-anything
  - clean-room
  - deep-mode
  - evidence-based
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

# 🎯 Craft-Anything — مهارة الحرف الصناعي الفائقة

## ما يمكن لهذه المهارة أن تفعله في أي وكيل ذكاء اصطناعي

هذه المهارة تحول أي وكيل إلى **صانع تطبيقاتversed** capable من دراسة أي موقع أو تطبيق أو لعبة، ثم بناء نسخة منه بأدلة (نظيفة room أو عميقة)، مع دورة رباعية: دراسة → بناء → فحص → تحسين.

القدرات:
1. دراسة: افحص الأصل بأدوات حقيقية (لقطات شاشة، نص ظاهر، أبعاد وألوان وخطوط مقيسة)
2. بناء: وكيل برمجة ينشئ مشروعاً جديداً باللغة والإطار المطلوبين (كود جديد مكتوب حديثاً، لا منسوخ)
3. فحص: قارن المبنى بالأصل، وأخرج قائمة بعناصر لم تتطابق بعد (الفروق مقاسة، لا انطباعات)
4. تحسين: جولات إصلاح بحسب قائمة الفروق حتى التقارب

---

## 📋 النمطان (Clean Room و Deep)

### Clean Room (الافتراضي)
- لا تقرأ داخل البرنامج: لا كود، لا ملفات، لا مصدر الصفحة
- تعمل من ما يراه الزائر فقط: لقطة شاشة، نص ظاهر، أبعاد وألوان وخطوط مقيسة
- الأداة التي تريد الوصول للداخل تُرفض وتشرح كيفية تفعيل Deep
- قاعدة عرض ورفض في الواجهة، وليست صندوقاً عازلاً لنظام التشغيل

### Deep
- كل الأدوات مسموحة للاستعمال الخاص: قراءة الكود والسكربتات، ومحرك تفكيك مثل Ghidra إن وُجد
- يبقى قرار المستخدم بقرار واضح (نفس حدود مهارة REA)

### القاعدة الحاكمة
- السطح العام افتراضياً، وأي تحليل أعمق يبقى قرار المستخدم

---

## 📋 الدورة الرباعية (القالب الجوهري)

### 1. ادرس (Study)
- افحص الأصل بأدوات حقيقية
- صفحاته على كل عروض الشاشة (موبايل، تابلت، سطح مكتب)
- كوده، ملفاته، وسلوكه
- لقطات متصفح على ثلاثة عروض + جلب HTML/JS + قياس الألوان والخطوط عند الإمكان

### 2. ابنِ (Build)
- وكيل برمجة ينشئ مشروعاً جديداً باللغة والإطار المطلوبين
- الكود الجديد مكتوب حديثاً، لا منسوخ
- دورتنا المثبتة: schema.sql ثم init_db.py عبر مكتبة sqlite3 ثم server.py بواجهات http.server ثم fetch من الواجهة

### 3. افحص (Inspect)
- قارن المبنى بالأصل
- أخرج قائمة بعناصر لم تتطابق بعد
- الفروق مقاسة، لا انطباعات
- مثال: "هنا 12px وهناك 16px"
- خادم حي مفحوص HTTP حقيقياً (بوابة الدخان)

### 4. حسّن (Optimize)
- جولات إصلاح بحسب قائمة الفروق حتى التقارب
- نمط التقارب التدريجي المثبت
- احذر الالتفاف على الفحص: "بناء رأيته ككلام" لا يقبله البوابة

---

## 🧩 هيكل مجلد المشروع (نمط فحص قابل لتقليده)

```
project/
├── craft.json        — الطلب والهدف والحالة والسجل
├── capture/          — ما قيدناه من الأصل (لقطات، HTML، JS)
├── app/              — المشروع المولد (يعمل مستقلاً)
├── checks/           — كل مقارنة بالأصل، وأدلتها
├── investigation.cany/ — سجل الأدلة
└── inbox/            — الأسئلة المفتوحة
```

المشاريع الجديدة توضع افتراضياً في `Documents/Craft Anything`.

---

## 🧩 أمثلة عملية

### مثال 1: ملف craft.json للطلب
```json
{
  "request": "أعد إنشاء موقع التجارة الإلكترونية هذا",
  "target": "https://example-store.com",
  "pattern": "clean_room",
  "status": "studying",
  "created_at": "2026-12-09T10:00:00Z",
  "rounds": 0,
  "evidence": [],
  "checks": []
}
```

### مثال 2: هيكل الت ciclo مع بايثون
```python
# craft_cycle.py
from enum import Enum
from dataclasses import dataclass, field
from typing import List, Optional
from datetime import datetime, timezone
import json

class CraftPhase(str, Enum):
    STUDY = "study"
    BUILD = "build"
    INSPECT = "inspect"
    OPTIMIZE = "optimize"

@dataclass
class CraftCheck:
    element: str
    original_value: str
    built_value: str
    difference: str
    measured: bool  # True إذا كان الفرق مقاساً، لا انطباعاً

@dataclass
class CraftProject:
    name: str
    target_url: str
    pattern: str = "clean_room"  # clean_room أو deep
    phase: CraftPhase = CraftPhase.STUDY
    rounds: int = 0
    checks: List[CraftCheck] = field(default_factory=list)
    evidence_captured: List[str] = field(default_factory=list)
    created_at: str = field(default_factory=lambda: datetime.now(timezone.utc).isoformat())
    
    def add_check(self, element: str, original: str, built: str, measured: bool = True):
        """إضافة فحص مقارنة."""
        difference = self._measure_difference(original, built)
        self.checks.append(CraftCheck(
            element=element,
            original_value=original,
            built_value=built,
            difference=difference,
            measured=measured,
        ))
    
    def _measure_difference(self, original: str, built: str) -> str:
        """قياس الفرق بين الأصل والمبنى."""
        if original == built:
            self._measure_difference = "مطابق"
            return "مطابق"
        
        # قياس بسيط (يمكن تعقيده للأرقام، الألوان، الأبعاد)
        if original.isdigit() and built.isdigit():
            diff = abs(int(original) - int(built))
            return f"فرق {diff} وحدة"
        
        return "غير متطابق"
    
    def get_convergence_status(self) -> dict:
        """حالة التقارب (نسبة الفحوصات المطابقة)."""
        if not self.checks:
            return {"status": "no_checks", "convergence": 0.0}
        
        matching = sum(1 for c in self.checks if c.difference == "مطابق")
        convergence = matching / len(self.checks)
        
        return {
            "status": "converged" if convergence >= 0.95 else "in_progress",
            "convergence": round(convergence, 2),
            "total_checks": len(self.checks),
            "matching": matching,
        }
    
    def export(self, filepath: str):
        """تصدير المشروع إلى ملف JSON."""
        data = {
            "name": self.name,
            "target_url": self.target_url,
            "pattern": self.pattern,
            "phase": self.phase.value,
            "rounds": self.rounds,
            "checks": [
                {
                    "element": c.element,
                    "original": c.original_value,
                    "built": c.built_value,
                    "difference": c.difference,
                    "measured": c.measured,
                }
                for c in self.checks
            ],
            "convergence": self.get_convergence_status(),
            "created_at": self.created_at,
        }
        with open(filepath, "w", encoding="utf-8") as f:
            json.dump(data, f, ensure_ascii=False, indent=2)

# استخدام
project = CraftProject(
    name="متجر إلكتروني شبيه",
    target_url="https://example-store.com",
    pattern="clean_room",
)
project.add_check("لون الهيدر", "#1a1a2e", "#1a1a2e", measured=True)
project.add_check("حجم الخط الرئيسي", "16px", "14px", measured=True)
project.add_check("عدد الأزرار", "3", "3", measured=True)

status = project.get_convergence_status()
print(f"حالة التقارب: {status['status']} ({status['convergence']*100}%)")
project.export("craft_project.json")
```

### مثال 3: أوامر CLI المرجعية (لتفعيل الأداة عند التثبيت)
```bash
# عرض كل الأدوات بحسب المجموعات
craft-anything-cli commands

# تقديم الأدوات عبر MCP لأي عميل
craft-anything-cli mcp

# فحص التثبيت والوكلاء والمحركات
craft-anything-cli doctor

# إعادة بناء موقع
craft-anything-cli rebuild https://example.com "أعد إنشاء هذا الموقع"

# إعادة بناء لعبة
craft-anything-cli rebuild - "لعبة snake بلغة Rust" --rounds 1

# مواصلة rebuild في مجلد موجود
craft-anything-cli rebuild https://example.com "اجعل الهيدر أزرق" --continue-in "./my-project"

# إضافة نموذج تواصل لمشروع موجود
craft-anything-cli rebuild - "أضف نموذج تواصل" --project-folder "./my-project" --existing edit

# ربطه بالوكيل
craft-anything-cli setup

# وضع Deep لجولة واحدة
craft-anything-cli rebuild https://example.com "دراسة عميقة" --deep

# تثبيت دائم لوضع deep
craft-anything-cli settings_set deep_mode true
```

### مثال 4: اختبار المقارنة مع الأصل
```python
# tests/test_craft_inspect.py
import pytest

def test_craft_check_measured():
    """التحقق من أن الفحوصات مقاسة لا انطباعية."""
    from app.core.craft import CraftCheck
    
    check = CraftCheck(
        element="button_color",
        original_value="#ff0000",
        built_value="#ff0000",
        difference="مطابق",
        measured=True,
    )
    
    assert check.measured == True
    assert check.difference == "مطابق"

def test_craft_convergence():
    """التحقق من حساب التقارب."""
    from app.core.craft import CraftProject
    
    project = CraftProject(name="test", target_url="https://example.com")
    project.add_check("elem1", "val1", "val1", measured=True)
    project.add_check("elem2", "val2", "val3", measured=True)
    project.add_check("elem3", "val3", "val3", measured=True)
    
    status = project.get_convergence_status()
    assert status["total_checks"] == 3
    assert status["matching"] == 2
    assert abs(status["convergence"] - 0.67) < 0.01
```

---

## 🔌 دليل التكامل مع الوكلاء

```yaml
description: "Craft-Anything skill — Study + Build + Inspect + Optimize cycle"
mode: edit
permissions: [edit, shell, read]
```

---

## 🧪 testes

```python
# tests/test_craft_skill.py
import pytest

def test_clean_room_default():
    """التحقق من أن النمط الافتراضي هو clean_room."""
    from app.core.craft import CraftProject
    project = CraftProject(name="test", target_url="https://example.com")
    assert project.pattern == "clean_room"

def test_phases_sequence():
    """التحقق من تسلسل مراحل الدورة الرباعية."""
    from app.core.craft import CraftPhase
    phases = [CraftPhase.STUDY, CraftPhase.BUILD, CraftPhase.INSPECT, CraftPhase.OPTIMIZE]
    assert len(phases) == 4
```

---

## 📊 معيار الإنجاز

- [ ] دورة رباعية: دراسة → بناء → فحص → تحسين
- [ ] نمط clean_room كافتراضي (لا قراءة داخل البرنامج)
- [ ] نمط deep للقراءة داخل البرنامج (قرار المستخدم)
- [ ] هيكل مجلد المشروع: craft.json, capture/, app/, checks/, investigation.cany/, inbox/
- [ ] الفروق مقاسة لا انطباعية
- [ ] أوامر CLI للـ rebuild، doctor، setup، settings_set
- [ ] اختبار على أمثلة حية ومقارنة بالمبنى

---

## 🔒 حقوق الاستخدام

مفتوحة المصدر تحت رخصة **MIT**.
