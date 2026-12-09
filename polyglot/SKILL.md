---
name: polyglot
description: Super-powered polyglot skill — Python + C# + Dart + SQL + R with multi-language best practices, migrations, and reproducibility for AI agents.
version: "2.0.0"
category: polyglot
technologies:
  - python
  - csharp
  - dart
  - sql
  - r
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

# 🔀 Polyglot — مهارة اللغات المتعددة الفائقة

## ما يمكن لهذه المهارة أن تفعله في أي وكيل ذكاء اصطناعي

هذه المهارة تحول أي وكيل إلى **مطور متعدد اللغات** capable من العمل بـ Python، C#، Dart/Flutter، SQL، وR مع أفضل الممارسات، ترحيلات نسخية، وإعادة إنتاج النتائج.

القدرات:
1. Python: FastAPI/pandas مع قواعد backend-python
2. C#: ASP.NET Core + EF (ترحيلات مثل Alembic، بلا FK دائرية)
3. Dart/Flutter: null-safety صارم، pubspec مثبت الإصدارات، build APK/IPA قبل التسليم
4. SQL: ترحيلات نسخية + EXPLAIN للاستعلامات الثقيلة + ممنوع SELECT * في الإنتاج
5. R: سكربتات تحليل مع seed ثابت و sessionInfo() لإعادة الإنتاج

---

## 📋 القواعد الجوهرية (إلزامية)

### 1. Python
- FastAPI/pandas (راجع backend-python.md)

### 2. C#
- ASP.NET Core + EF Core
- ترحيلات مثل Alembic (Entity Framework Migrations)
- لا FK دائرية

### 3. Dart/Flutter
- null-safety صارم (لا متغيرات nullable بدون حاجة)
- pubspec.yaml مع إصدارات مثبتة (no caret ^ for production dependencies)
- build APK/IPA قبل التسليم
- اختبار على أجهزة حقيقية

### 4. SQL
- ترحيلات نسخية (versioned migrations)
- EXPLAIN للاستعلامات الثقيلة
- ممنوع SELECT * في الإنتاج

### 5. R
- سكربتات تحليل مع seed ثابت
- sessionInfo() لإظهار بيئة التنفيذ للإعادة الإنتاج
- توثيق الحزم والإصدارات المستخدمة

---

## 🧩 أمثلة عملية

### مثال 1: C# ASP.NET Core مع EF Core Migration
```csharp
// Models/User.cs
using System;
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;

namespace App.Models
{
    public class User
    {
        [Key]
        public int Id { get; set; }
        
        [Required]
        [StringLength(255)]
        public string Email { get; set; }
        
        [Required]
        public string HashedPassword { get; set; }
        
        public string Role { get; set; } = "user";
        
        public DateTime CreatedAt { get; set; } = DateTime.UtcNow;
    }
}

// Data/AppDbContext.cs
using Microsoft.EntityFrameworkCore;

namespace App.Data
{
    public class AppDbContext : DbContext
    {
        public DbSet<User> Users { get; set; }
        
        public AppDbContext(DbContextOptions<AppDbContext> options) : base(options) { }
        
        protected override void OnModelCreating(ModelBuilder modelBuilder)
        {
            modelBuilder.Entity<User>(entity =>
            {
                entity.HasIndex(u => u.Email).IsUnique();
                entity.Property(u => u.Role).HasDefaultValue("user");
            });
        }
    }
}

// 명령 لإنشاء الترحيل:
// dotnet ef migrations add CreateUsersTable
// dotnet ef database update
```

### مثال 2: Dart/Flutter مع null-safety
```dart
// lib/models/user.dart
class User {
  final int id;
  final String email;
  final String role;
  final DateTime? lastLoginAt; // nullable مع الحاجة الحقيقية

  const User({
    required this.id,
    required this.email,
    this.role = 'user',
    this.lastLoginAt,
  });

  factory User.fromJson(Map<String, dynamic> json) {
    return User(
      id: json['id'] as int,
      email: json['email'] as String,
      role: json['role'] as String? ?? 'user',
      lastLoginAt: json['last_login_at'] != null 
          ? DateTime.parse(json['last_login_at'] as String) 
          : null,
    );
  }
}

// pubspec.yaml مع إصدارات مثبتة
/*
name: my_app
version: 1.0.0+1

dependencies:
  flutter:
    sdk: flutter
  http: ^1.1.0
  flutter_secure_storage: ^9.0.0

dev_dependencies:
  flutter_test:
    sdk: flutter
*/
```

### مثال 3: SQL مع ترحيلات و EXPLAIN
```sql
-- منع SELECT * في الإنتاج
-- سيء: SELECT * FROM users;
-- جيد: SELECT id, email, role FROM users WHERE id = ?;

-- ترحيل نسخة
CREATE TABLE IF NOT EXISTS users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    email TEXT UNIQUE NOT NULL,
    role TEXT DEFAULT 'user',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_users_email (email),
    INDEX idx_users_role (role)
);

-- تحليل استعلام ثقيل بـ EXPLAIN
EXPLAIN QUERY PLAN SELECT id, email FROM users WHERE email = ?;
```

### مثال 4: R مع seed ثابت و sessionInfo
```r
# analysis.R
#seed ثابت لإعادة الإنتاج
set.seed(42)

# تحميل الحزم مع إصدارات موثقة
library(dplyr)
library(ggplot2)
library(readr)

# قراءة البيانات
data <- read_csv("data/survey.csv")

# تحليل إحصائي
summary <- data %>%
  group_by(region) %>%
  summarise(
    mean_score = mean(score, na.rm = TRUE),
    sd_score = sd(score, na.rm = TRUE),
    n = n()
  )

# طباعة بيئة التنفيذ للإعادة الإنتاج
cat("=== sessionInfo() ===\n")
print(sessionInfo())

cat("\n=== تحليل إحصائي ===\n")
print(summary)

# حفظ النتائج
write_csv(summary, "output/regional_summary.csv")
```

### مثال 5: Python FastAPI مع pandas
```python
# راجع backend-python.md للقواعد التفصيلية
from fastapi import FastAPI
import pandas as pd

app = FastAPI()

@app.get("/analyze")
async def analyze_data(file_path: str):
    df = pd.read_csv(file_path)
    return {
        "rows": len(df),
        "columns": list(df.columns),
        "summary": df.describe().to_dict(),
    }
```

---

## 🔌 دليل التكامل مع الوكلاء

```yaml
description: "Polyglot skill — Python + C# + Dart + SQL + R"
mode: edit
permissions: [edit, shell, read]
```

---

## 🧪 testes

```python
# tests/test_polyglot_skill.py
import pytest

def test_no_select_star_in_production():
    """التحقق من عدم استخدام SELECT * في ملفات SQL."""
    import pathlib
    sql_files = list(pathlib.Path(".").rglob("*.sql"))
    for sql_file in sql_files:
        content = sql_file.read_text(encoding="utf-8")
        # 단순 فحص (يمكن تحسينه)
        assert "SELECT *" not in content.upper(), f"SELECT * موجود في {sql_file}"

def test_decimal_precision():
    """التحقق من دقة Decimal في Python."""
    from decimal import Decimal
    assert Decimal("0.1") + Decimal("0.2") == Decimal("0.3")
```

---

## 📊 معيار الإنجاز

- [ ] Python: FastAPI/pandas مع قواعد backend-python
- [ ] C#: ASP.NET Core + EF مع ترحيلات مثل Alembic، لا FK دائرية
- [ ] Dart/Flutter: null-safety صارم + pubspec مثبت الإصدارات + build APK/IPA
- [ ] SQL: ترحيلات نسخية + EXPLAIN + لا SELECT * في الإنتاج
- [ ] R: seed ثابت + sessionInfo() لإعادة الإنتاج

---

## 🔒 حقوق الاستخدام

مفتوحة المصدر تحت رخصة **MIT**.
