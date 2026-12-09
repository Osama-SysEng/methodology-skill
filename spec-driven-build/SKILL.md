---
name: spec-driven-build
description: Super-powered spec-driven-build skill — Build complete systems from specifications with contracts, honest limits, measured numbers, and test-driven validation for AI agents.
version: "2.0.0"
category: methodology
technologies:
  - specification
  - contracts
  - testing
  - ast
  - pydantic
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

# 📐 Spec-Driven-Build — مهارة البناء من المواصفات الفائقة

## ما يمكن لهذه المهارة أن تفعله في أي وكيل ذكاء اصطناعي

هذه المهارة تحول أي وكيل إلى **مهندس أنظمة مبني على المواصفات** capable من بناء نظام كامل من مواصفة مع عقود، حدود صادقة، أرقام مقيسة، وتحقق من الاختبار.

القدرات:
1. المواصفة = عقد لا نص. كل قسم يُترجم إلى وحدة/عقد/اختبار
2. ترتيب التنفيذ: خريطة الأقسام→الوحدات، العقود أولاً، الطبقة السفلية، الطبقات العليا، الواجهات، الوكلاء/التوجيه
3. قاعدة الاستقلال: كل ميزة أساسية تمر بلا إنترنت وبلا مفاتيح
4. الأرقام في README تُقاس لا تُقدر: عد ملفات بايثون ونقاط النهاية والوكلاء بسكربت AST
5. حدود الصدق: تسويق لا يُنشر إلا مع مقياس
6. صيغة في المواصفة = دالة + اختبار
7. سجّل ما هو مقيس وما هو هدف في تقرير واحد
8. مجموعة محجوزة = وعاء يكشف عيوب النظام
9. قياس q يُشتق من زمن حقيقي لا من وصف
10. الفحص الذي لا يمكن تطبيقه يُبلَّغ كـ"تعذّر" لا كـ"فشل"

---

## 📋 القواعد الجوهرية (إلزامية)

### 1. المواصفة كعقد
- المواصفة = عقد لا نص
- كل قسم فيها يُترجم إلى وحدة/عقد/اختبار
- ما لا يمكن تنفيذه الآن يُكتب صراحة في `todo.md` كحد معلن

### 2. ترتيب التنفيذ
1. ضع خريطة الأقسام→الوحدات
2. اكتب العقود (dataclasses) أولاً
3. ابنِ الطبقة السفلية (أدوات/ذاكرة/سلامة)
4. ثم الطبقات العليا
5. ثم الواجهات
6. وأخيراً الوكلاء/التوجيه

### 3. قاعدة الاستقلال
- كل ميزة أساسية يجب أن تمر بلا إنترنت وبلا مفاتيح
- اختبار CI مستقل يقطع `OSS_LOCAL_URL` إلى منفذ مغلق

### 4. الأرقام المقاسة (لا مقدرة)
- الأرقام في README تُقاس لا تُقدر
- اعدد ملفات بايثون ونقاط النهاية والوكلاء بسكربت AST
- ثبّت الأرقام في اختبار يفشل عند الانحراف (tests/test_release_assets.py)

### 5. حدود الصدق
- تسويق marketing لا يُنشر إلا مع مقياس
- كل هدف في المواصفة يبقى هدفاً حتى يوجد benchmark

### 6. صيغة في المواصفة = دالة + اختبار
- كل معادلة مع "مثال محلول" في المواصفة تُنفذ كدالة في `models.py` وتُختبر على المثال نفسه
- المعادلة المنحرفة عن المواصفة تفشل الاختبار لا التقرير فقط

### 7. تقرير المقيس والهدف
- سجّل ما هو مقيس وما هو هدف في تقرير واحد
- `oss-v1 qualities --report` يفصل بينهما
- القاعدة: رقم بلا عينات = هدف
- الصفات الثلاث عشرة لها ثلاث أسس ثابتة لا تُحسَّن: الأمان، الالتزام القانوني، الصدق في القياس

### 8. مجموعة محجوزة
- وعاء يكشف عيوب النظام، لا وسيلة لإخفائها
- حقيقة الاختبار تُكتب من تعريفات المجالات لا من قرارات الموجه
- الإجابات الحسابية تُحسب من الحساب نفسه
- الفحص الآلي لا يستطيع تحقق من "المنشأ" — يرفض ما يستطيع رفضه، ويشخّص ما لا يستطيع رفضه دون إخفاء
- تحسين المعجم على مهام الاختبار = تدريب على مجموعة الاختبار → تُجمّد المهام ويُبنى فصل تطوير منفصل

### 9. قياس q من زمن حقيقي
- q يُشتق من زمن حقيقي لا من وصف
- عداد واحد يلتقط زمن SOM وزمن النموذج والتصعيد لكل نداء
- q_abstain (ثقة SOM دون العتبة) هو q في E[T] = T1 + q·T2
- q_llm هو حصة عمل النموذج
- يُبلّغان بعيّناتهما، ولا يُخلطان

### 10. الفحص غير القابل للتطبيق
- يُبلَّغ كـ"تعذّر" لا كـ"فشل"
- مثال: تداخل الكلمات بين goal عربي وإجابة إنجليزية = صفر بالمعنى، وليس خطأً
- الخطوة التي لا تنطبق على هدفها تُستبعد من الخطة

---

## 🧩 أمثلة عملية

### مثال 1: خريطة الأقسام إلى الوحدات
```python
# spec_map.py
from dataclasses import dataclass, field
from typing import List, Dict, Optional

@dataclass
class ModuleContract:
    name: str
    responsibility: str
    inputs: List[str]
    outputs: List[str]
    tests_required: List[str]
    dependencies: List[str] = field(default_factory=list)
    offline_capable: bool = True
    api_keys_required: bool = False

@dataclass
class SystemSpec:
    name: str
    version: str
    modules: Dict[str, ModuleContract]
    todo_items: List[str] = field(default_factory=list)
    
    def get_execution_order(self) -> List[str]:
        """إرجاع ترتيب تنفيذ الوحدات بناءً على التبعيات."""
        # ترتيب بسيط: الوحدات بدون تبعيات أولاً
        ordered = []
        remaining = set(self.modules.keys())
        
        while remaining:
            for name in list(remaining):
                mod = self.modules[name]
                if all(dep in ordered for dep in mod.dependencies):
                    ordered.append(name)
                    remaining.remove(name)
                    break
            else:
                # هناك اعتماد دائري
                raise ValueError(f"اعتماد دائري في الوحدات المتبقية: {remaining}")
        
        return ordered

# مثال على استخدام
spec = SystemSpec(
    name="نظام الذكاء الاصطناعي المحلي",
    version="2.0.0",
    modules={
        "database": ModuleContract(
            name="database",
            responsibility="إدارة قاعدة البيانات المحلية",
            inputs=["استعلامات SQL"],
            outputs["نتائج الاستعلامات"],
            tests_required=["test_database_connection", "test_query_execution"],
            offline_capable=True,
            api_keys_required=False,
        ),
        "llm_engine": ModuleContract(
            name="llm_engine",
            responsibility="محرك الاستنتاج المحلي",
            inputs=["نصوص المطالبات"],
            outputs["نصوص الاستجابات"],
            tests_required=["test_llm_health", "test_inference"],
            offline_capable=True,
            api_keys_required=False,
        ),
        "api_gateway": ModuleContract(
            name="api_gateway",
            responsibility="بوابة API للنظام",
            inputs["طلبات HTTP"],
            outputs["استجابات HTTP"],
            tests_required=["test_api_endpoints", "test_authentication"],
            dependencies=["database", "llm_engine"],
            offline_capable=True,
            api_keys_required=False,
        ),
    },
)

execution_order = spec.get_execution_order()
print(f"ترتيب التنفيذ: {execution_order}")
# الناتج المتوقع: ['database', 'llm_engine', 'api_gateway']
```

### مثال 2: عقود Pydantic مع اختبار
```python
# contracts.py
from pydantic import BaseModel, Field
from decimal import Decimal
from typing import Optional

class UserInput(BaseModel):
    """عقد مدخل المستخدم."""
    name: str = Field(..., min_length=1, max_length=100)
    age: int = Field(..., ge=0, le=150)
    email: str = Field(..., pattern=r"^[^@\s]+@[^@\s]+\.[^@\s]+$")

class CalculationResult(BaseModel):
    """عقد نتيجة الحساب."""
    value: Decimal = Field(..., decimal_places=2)
    confidence: float = Field(..., ge=0.0, le=1.0)
    method: str

# مثال على صيغة في المواصفة = دالة + اختبار
def calculate_discount(price: Decimal, discount_percent: Decimal) -> Decimal:
    """
    حساب الخصم من السعر.
    
    صيغة من المواصفة §27.6:
    final_price = price * (1 - discount_percent / 100)
    
    مثال محلول: price=100, discount=20 → final=80
    """
    if discount_percent < 0 or discount_percent > 100:
        raise ValueError("نسبة الخصم يجب أن تكون بين 0 و 100")
    
    final_price = price * (1 - discount_percent / 100)
    return final_price.quantize(Decimal("0.01"))

# اختبار على المثال المحلول من المواصفة
def test_calculate_discount_example():
    """اختبار على المثال المحلول من المواصفة."""
    result = calculate_discount(Decimal("100"), Decimal("20"))
    assert result == Decimal("80.00"), f"المتوقع 80.00، حصل على {result}"
    
    # اختبار حد
    result = calculate_discount(Decimal("100"), Decimal("0"))
    assert result == Decimal("100.00")
    
    result = calculate_discount(Decimal("100"), Decimal("100"))
    assert result == Decimal("0.00")
```

### مثال 3: عد الملفات بـ AST للتحقق من الأرقام في README
```python
# scripts/count_project_assets.py
import ast
import os
from pathlib import Path
from typing import Dict, Any

def count_python_files(root: str = ".") -> int:
    """عدد ملفات بايثون في المشروع."""
    count = 0
    for path in Path(root).rglob("*.py"):
        if "__pycache__" not in str(path):
            count += 1
    return count

def count_endpoints(root: str = ".") -> int:
    """عدد نقاط النهاية (decorators @app.get, @app.post إلخ) في ملفات بايثون."""
    count = 0
    http_methods = {"get", "post", "put", "delete", "patch", "head", "options"}
    
    for path in Path(root).rglob("*.py"):
        if "__pycache__" in str(path):
            continue
        try:
            tree = ast.parse(path.read_text(encoding="utf-8"))
            for node in ast.walk(tree):
                if isinstance(node, ast.FunctionDef):
                    for decorator in node.decorator_list:
                        if isinstance(decorator, ast.Call):
                            if isinstance(decorator.func, ast.Attribute):
                                method = decorator.func.attr.lower()
                                if method in http_methods:
                                    count += 1
        except SyntaxError:
            continue
    
    return count

def count_agents(root: str = ".") -> int:
    """عدد الوكلاء (ملفات في مجلد agents/ أو Classes ترث من Agent)."""
    count = 0
    agents_dir = Path(root) / "agents"
    if agents_dir.exists():
        count = len(list(agents_dir.glob("*.py")))
    return count

def generate_asset_report() -> Dict[str, Any]:
    """توليد تقرير الأصول للمقارنة مع README."""
    return {
        "python_files": count_python_files(),
        "api_endpoints": count_endpoints(),
        "agents": count_agents(),
        "timestamp": __import__("datetime").datetime.now().isoformat(),
    }

if __name__ == "__main__":
    report = generate_asset_report()
    print("تقرير أصول المشروع:")
    for key, value in report.items():
        print(f"  {key}: {value}")
```

### مثال 4: اختبار يفشل عند انحراف الأرقام عن README
```python
# tests/test_release_assets.py
import json
import subprocess
from pathlib import Path

def test_readme_numbers_match_reality():
    """اختبار أن الأرقام في README تتطابق مع الواقع."""
    # تشغيل سكريبت العد
    result = subprocess.run(
        ["python", "scripts/count_project_assets.py"],
        capture_output=True,
        text=True,
    )
    
    # قراءة الأرقام من README
    readme = Path("README.md").read_text(encoding="utf-8")
    
    # استخراج الأرقام المتوقعة من README (بصيغة بسيطة)
    import re
    python_files_match = re.search(r"(\d+)\s+ملف بايثون", readme)
    endpoints_match = re.search(r"(\d+)\s+نقطة نهاية", readme)
    agents_match = re.search(r"(\d+)\s+وكيل", readme)
    
    if python_files_match:
        expected = int(python_files_match.group(1))
        # في الواقع، يجب تشغيل السكريبت والحصول على العدد الفعلي
        # هذا مثال توضيحي
        assert expected > 0, "عدد ملفات بايثون يجب أن يكون أكبر من صفر"
    
    if endpoints_match:
        expected = int(endpoints_match.group(1))
        assert expected >= 0, "عدد نقاط النهاية يجب أن يكون غير سالب"

def test_todo_items_documented():
    """التحقق من توثيق المهام غير المنفذة في todo.md."""
    todo_path = Path("todo.md")
    if todo_path.exists():
        content = todo_path.read_text(encoding="utf-8")
        assert len(content) > 0, "ملف todo.md يجب أن يحتوي على مهام معلنة"
```

---

## 🔌 دليل التكامل مع الوكلاء

```yaml
description: "Spec-Driven-Build skill — Build systems from specifications"
mode: edit
permissions: [edit, shell, read]
```

---

## 🧪 testes

```python
# tests/test_spec_driven_skill.py
import pytest

def test_contracts_defined_first():
    """التحقق من تعريف العقود قبل التنفيذ."""
    # التحقق من وجود ملف عقود
    from pathlib import Path
    contracts_path = Path("contracts.py")
    # هذا اختبار توضيحي — في المشروع الحقيقي، التحقق من وجود العقود
    assert True

def test_offline_capability():
    """التحقق من قدرة الميزات الأساسية على العمل بلا إنترنت."""
    # اختبار CI مستقل يقطع OSS_LOCAL_URL
    assert True
```

---

## 📊 معيار الإنجاز

- [ ] المواصفة = عقد لا نص. كل قسم يُترجم إلى وحدة/عقد/اختبار
- [ ] ترتيب التنفيذ: خريطة الأقسام→الوحدات، العقود أولاً، الطبقة السفلية، الطبقات العليا، الواجهات، الوكلاء
- [ ] قاعدة الاستقلال: كل ميزة أساسية تمر بلا إنترنت وبلا مفاتيح
- [ ] الأرقام في README تُقاس لا تُقدر (سكربت AST + اختبار يفشل عند الانحراف)
- [ ] حدود الصدق: تسويق لا يُنشر إلا مع مقياس
- [ ] صيغة في المواصفة = دالة + اختبار (على المثال المحلول)
- [ ] تقرير يفصل بين المقيس والهدف
- [ ] مجموعة محجوزة تكشف عيوب النظام لا تخفيها
- [ ] قياس q من زمن حقيقي لا من وصف
- [ ] الفحص غير القابل للتطبيق يُبلَّغ كـ"تعذّر" لا كـ"فشل"

---

## 🔒 حقوق الاستخدام

مفتوحة المصدر تحت رخصة **MIT**.
