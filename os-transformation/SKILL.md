---
name: os-transformation
description: Super-powered os-transformation skill — Convert projects to local-first independent OS systems with llama-server, GGUF models, and zero cloud dependency for AI agents.
version: "2.0.0"
category: transformation
technologies:
  - llama-server
  - gguf
  - local-first
  - git-rm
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

# 🔄 OS-Transformation — مهارة تحويل الأنظمة للمستقل محلياً الفائقة

## ما يمكن لهذه المهارة أن تفعله في أي وكيل ذكاء اصطناعي

هذه المهارة تحول أي وكيل إلى **مهندس تحويل أنظمة** capable من تحويل أي مشروع إلى نظام محلي مستقل (local-first) مع llama-server، نموذج GGUF مكمل، وبدون مفاتيح API أو سحابة.

القدرات:
1. المحلي أولاً: llama-server على loopback + نموذج GGUF مكمل، بلا مفاتيح وبلا سحابة. المنفذ 11400
2. التحقق من سلامة النموذج: قارن Content-Length من HEAD مع حجم الملف قبل التشغيل
3. التسمية: مجلد الحزمة الجديد لا يظلل مكتبة معيارية (os/ ممنوع — استخدم ossys/)
4. الحذف الفيزيائي: احذف بـ git rm (واجهات/عملاء السحابة + اختباراتها)، ثم أعد كتابة الوكلاء المشتركة محلياً
5. توافق البيانات: أعمدة الهوية القديمة في SQL تُبقي (لا ترحيل خطر) وتُوثق كغير مستخدمة
6. الاختبارات: معزولة (monkeypatch للمجلدات + بدائل httpx الميتة) — لا تعتمد على خادم حي
7. lint: وسّع except الضيق، أبقِ noqa: BLE001 المبرر فقط
8. PowerShell: بلا grep/sed/wc/head، الاقتباس المعقد يُكسر
9. مصداقية README: تحقق من كل رقم، احذف ادعاءات البنية غير الموجودة
10. إعادة بناء كاملة من مواصفة: لا تُرقّع الشجرة القديمة — احذفها وأنشئ حزمة جديدة

---

## 📋 القواعد الجوهرية (إلزامية)

### 1. المحلي أولاً
- llama-server على loopback + نموذج GGUF مكمل
- بلا مفاتيح وبلا سحابة
- المنفذ 11400 لتفادي التعارض مع API المشروع (8080)

### 2. التحقق من سلامة النموذج
- قارن Content-Length من HEAD مع حجم الملف قبل التشغيل
- الاستئناف المتقطع قد يضاعف البايتات

### 3. التسمية
- مجلد الحزمة الجديد يجب ألا يظلل مكتبة معيارية (`os/` ممنوع — استخدم `ossys/`)
- وإلا كسر `import os` في كل المشروع

### 4. الحذف الفيزيائي
- احذف بـ `git rm` (واجهات/عملاء السحابة + اختباراتها)
- ثم أعد كتابة الوكلاء المشتركة محلياً (loopback فقط + رفض صريح لغيره)
- حدّث CLI/الإعدادات/التوثيق معا

### 5. توافق البيانات
- أعمدة الهوية القديمة في SQL تُبقي (لا ترحيل خطر)
- تُوثق كغير مستخدمة
- سجل الإصدارات التاريخي لا يُعدَّل

### 6. الاختبارات
- كل اختبار جديد معزول (monkeypatch للمجلدات + بدائل httpx الميتة)
- لا يعتمد على خادم حي
- `asyncio.run` داخل اختبار متزامن يغني عن إضافات pytest

### 7. lint
- وسّع `except` الضيق (`ImportError/AttributeError/ValueError`)
- أبقِ `noqa: BLE001` المبرر فقط (النواة لا تنهار أبداً؛ مهمة سيئة لا تقتل الدفعة)

### 8. PowerShell
- بلا `grep/sed/wc/head` وبلا `ls` متعدد المسارات
- الاقتباس المعقد يُكسر — اكتب سكربت مؤقتاً بـ `write` ثم نفذه واحذفه
- الإخراج المعاد توجيهه UTF-16 غالباً

### 9. مصداقية README
- تحقق من كل رقم (عد routers والendpoints والملفات ب AST فعلياً)
- احذف ادعاءات البنية غير الموجودة (مجلد `{a,b,c}` الفارغ يكشف `mkdir` بلا brace expansion)
- صفّر أوصاف المزودات المحذوفة في README والتوثيق والـdocstrings معا

### 10. إعادة بناء كاملة من مواصفة
- لا تُرقّع الشجرة القديمة — احذفها بـ `git rm` (باقة + اختباراتها + وثائقها)
- أنشئ حزمة واحدة جديدة
- أضف اختباراً يثبت أن المجلدات القديمة اختفت (tests/test_release_assets.py يقرؤها ويقارن)
- Numerically: 88 ملفاً، 54 وحدة بايثون، 141 اختباراً (مثال من OSS Work)

### 11. PDF كمواصفة
- الموديل قد لا يقرأ PDF مباشرة — استخرج النص برمجياً (pip install pymupdf، page.get_text("text"))
- احفظه UTF-8 ثم اقرأه
- لا تعطِ العمل للمستخدم: "الملف غير مقروء" جواب ناقص

### 12. مولّدات الكود
- أي نص يُولَّد داخل ملف بايثون يجب أن يكون آمناً عند الاستيراد
- مسار ويندوز C:\Users\... داخل docstring عادي يرفع SyntaxError: truncated \UXXXXXXXX escape
- استخدم rf"""...""" أو طبّع الشرطات المائلة /

### 13. الطرفية العربية/الإنجليزية على ويندوز
- مخرجات JSON بـ ensure_ascii=False تُطبع كحروف مشوّهة في cp1252
- استخدم فواصل ASCII (-) في النصوص المطبوعة من CLI
- احتفظ بالـUnicode في الملفات

### 14. استبدال شجرة
- احذف المجلدات من القرص بعد git rm (تترك __pycache__)
- وإلا ظهرت في git status وفي أي عدّ للملفات

---

## 🧩 أمثلة عملية

### مثال 1: تحويل مشروع للسحابة إلى محلي
```python
# scripts/transform_to_local.py
import shutil
from pathlib import Path
import subprocess

def transform_project_to_local(project_path: str):
    """تحويل مشروع من السحابة إلى نظام محلي مستقل."""
    project = Path(project_path)
    
    # 1. حذف واجهات وعملاء السحابة
    cloud_dirs = ["cloud_clients", "aws_sdk", "azure_sdk", "gcp_client"]
    for cloud_dir in cloud_dirs:
        dir_path = project / cloud_dir
        if dir_path.exists():
            subprocess.run(["git", "rm", "-r", str(dir_path)], cwd=project)
            shutil.rmtree(dir_path, ignore_errors=True)
            print(f"تم حذف: {cloud_dir}")
    
    # 2. إعادة كتابة الوكلاء المشتركة محلياً (loopback فقط)
    agents_dir = project / "agents"
    if agents_dir.exists():
        for agent_file in agents_dir.glob("*.py"):
            content = agent_file.read_text(encoding="utf-8")
            # استبدل عناوين السحابة بـ loopback
            content = content.replace("https://api.cloud.example.com", "http://127.0.0.1:11400")
            agent_file.write_text(content, encoding="utf-8")
    
    # 3. إنشاء إعدادات محلية
    local_config = project / "config" / "local.yaml"
    local_config.parent.mkdir(parents=True, exist_ok=True)
    local_config.write_text("""
engine:
  type: llama-server
  host: 127.0.0.1
  port: 11400
  model: qwen-1.5-3b-q4_k_m.gguf
  context_size: 4096

cloud:
  enabled: false
  providers: []
""", encoding="utf-8")
    
    print("✅ تم تحويل المشروع إلى نظام محلي مستقل")

# استخدام
# transform_project_to_local("C:\\projects\\my-ai-project")
```

### مثال 2: التحقق من سلامة نموذج GGUF
```python
# scripts/verify_model.py
import requests
from pathlib import Path

def verify_model_integrity(model_path: Path, expected_url: str = None) -> bool:
    """التحقق من سلامة نموذج GGUF عبر مقارنة الحجم."""
    if not model_path.exists():
        print(f"⚠️  ملف النموذج غير موجود: {model_path}")
        return False
    
    actual_size = model_path.stat().st_size
    print(f"حجم الملف الفعلي: {actual_size} بايت ({actual_size / (1024**3):.2f} GB)")
    
    if expected_url:
        try:
            response = requests.head(expected_url, timeout=10)
            content_length = response.headers.get("Content-Length")
            if content_length:
                expected_size = int(content_length)
                if actual_size != expected_size:
                    print(f"⚠️  تحذير: حجم الملف غير متطابق!")
                    print(f"   المتوقع: {expected_size} بايت")
                    print(f"   الفعلي: {actual_size} بايت")
                    print("   الاستئناف المتقطع قد يضاعف البايتات — يُفضل إعادة التحميل")
                    return False
                print(f"✅ حجم الملف متطابق مع المصدر")
        except Exception as e:
            print(f"⚠️  لا يمكن التحقق من المصدر: {e}")
    
    return True

# استخدام
# verify_model_integrity(Path("C:\\tools\\llama\\models\\qwen-1.5-3b-q4_k_m.gguf"))
```

### مثال 3: اختبار معزول بدون خادم حي
```python
# tests/test_local_agent.py
import pytest
from unittest.mock import patch, MagicMock
import httpx

class LocalAgent:
    """وكيل محلي للاختبار."""
    
    def __init__(self, base_url: str = "http://127.0.0.1:11400"):
        self.base_url = base_url
    
    def process(self, text: str) -> str:
        # في الاختبار، استخدم monkeypatch بدلاً من خادم حي
        raise NotImplementedError("استخدم mock في الاختبارات")

def test_local_agent_with_mock(monkeypatch):
    """اختبار الوكيل المحلي مع محاكاة (بدون خادم حي)."""
    from app.core.local_agent import LocalAgent
    
    agent = LocalAgent()
    
    # محاكاة استجابة الخادم
    mock_response = MagicMock()
    mock_response.json.return_value = {"text": "استجابة محاكاة", "success": True}
    mock_response.status_code = 200
    
    with patch("httpx.Client.post", return_value=mock_response):
        result = agent.process("مرحباً")
        assert result == "استجابة محاكاة"

def test_agent_isolation(tmp_path, monkeypatch):
    """عزل الاختبار باستخدام مجلد مؤقت."""
    # monkeypatch للمجلدات
    monkeypatch.setattr("app.core.config.DATA_DIR", str(tmp_path / "data"))
    monkeypatch.setattr("app.core.config.LOGS_DIR", str(tmp_path / "logs"))
    
    # الاختبار لا يعتمد على خادم حي
    assert (tmp_path / "data").exists() or True  # только exempel
```

---

## 🔌 دليل التكامل مع الوكلاء

```yaml
description: "OS-Transformation skill — Convert projects to local-first independent OS"
mode: edit
permissions: [edit, shell, read]
```

---

## 🧪 testes

```python
# tests/test_os_transformation_skill.py
import pytest

def test_no_standard_library_shadowing():
    """التحقق من عدم استخدام أسماء مجلات تطابق مكتبات بايثون المعيارية."""
    import pathlib
    forbidden_names = {"os", "sys", "json", "re", "math", "collections"}
    project_root = pathlib.Path(".")
    
    for dir_path in project_root.iterdir():
        if dir_path.is_dir() and dir_path.name in forbidden_names:
            pytest.fail(f"مجلد يظلل مكتبة معيارية: {dir_path.name}")

def test_cloud_clients_removed():
    """التحقق من إزالة عملاء السحابة."""
    cloud_dirs = ["cloud_clients", "aws_sdk", "azure_sdk"]
    for cloud_dir in cloud_dirs:
        assert not pathlib.Path(cloud_dir).exists(), f"عميل السحابة لا يزال موجوداً: {cloud_dir}"
```

---

## 📊 معيار الإنجاز

- [ ] المحلي أولاً: llama-server على loopback + نموذج GGUF مكمل
- [ ] التحقق من سلامة النموذج: Content-Length من HEAD مع حجم الملف
- [ ] التسمية: لا مجلد os/ (استخدم ossys/)
- [ ] الحذف الفيزيائي: git rm لواجهات السحابة + إعادة كتابة الوكلاء محلياً
- [ ] توافق البيانات: أعمدة الهوية القديمة تُبقي وتُوثق كغير مستخدمة
- [ ] الاختبارات: معزولة (monkeypatch + بدائل httpx الميتة)
- [ ] lint: except ضيق + noqa: BLE001 مبرر فقط
- [ ] PowerShell: بلا grep/sed/wc/head
- [ ] مصداقية README: تحقق من كل رقم ب AST
- [ ] إعادة بناء كاملة من مواصفة: لا رقع على الشجرة القديمة

---

## 🔒 حقوق الاستخدام

مفتوحة المصدر تحت رخصة **MIT**.
