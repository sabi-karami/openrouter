# OpenRouter

## 🌟 درباره OpenRouter

OpenRouter یک پلتفرم جامع برای دسترسی به مدل‌های مختلف هوش مصنوعی (LLM) است که اجازه می‌دهد از طریق یک API واحد، به صدها مدل مختلف دسترسی داشته باشید.

### ✨ ویژگی‌های کلیدی
- دسترسی به مدل‌های مختلف: Anthropic، OpenAI، Google، Meta و nombreux دیگر
- رоуتر هوشمند: انتخاب خودکار بهترین مدل بر اساس سرعت، costo و کیفیت
- fallback خودکار: در صورت خطای ارائه‌دهنده، به خودکار مدل بعدی منتقل می‌شود
- ارائه‌دهنده رایگان: دسترسی به مدل‌های رایگان با پسوند `:free`
- tracking مصرف: آمار دقیق از میزان استفاده از هر مدل

### 🚀 شروع سریع
```python
import openai

client = openai.OpenAI(
    base_url="https://openrouter.ai/api/v1",
    api_key="sk-or-...",
)

response = client.chat.completions.create(
    model="anthropic/claude-3-haiku-20240307",
    messages=[{"role": "user", "content": "سلام!"}]
)
```

### 💰 اطلاعات قیمت
| دسته‌بندی | توضیحات |
|----------|---------|
| مدل‌های رایگان | ۵۰ درخواست در روز (بدون اعتبار minimum) |
| مدل‌هایPaid | قیمت‌های گ Pardاز ارائه‌دهنده |
| Fallover | بدون costoextra |

### 📦 مدل‌های رایگان پیشنهادی
```python
response = client.chat.completions.create(
    model="z-ai/glm-5.3:free",
    messages=[{"role": "user", "content": "سلام"}]
)
```

### 🔗 منابع مفید
- [وب‌سایت رسمی](https://openrouter.ai)
- [بخش الوث](https://openrouter.ai/docs)

*این dépôt توسط 3B ایجاد شده است*
*آخرین بروزرسانی: 2026-12-21*