# OpenRouter

<p align="center">
  <img src="assets/openrouter-logo.svg" alt="OpenRouter Logo" width="200"/>
</p>

<p align="center">
  <a href="https://openrouter.ai">وب‌سایت رسمی</a> •
  <a href="https://openrouter.ai/models">فهرست مدل‌ها</a> •
  <a href="https://openrouter.ai/docs">مستندات</a>
</p>

---

## 🌟 معرفی OpenRouter

OpenRouter یک پلتفرم جامع برای دسترسی به مدل‌های مختلف هوش مصنوعی (LLM) است. با یک API واحد، می‌توانید به صدها مدل از ارائه‌دهندگان مختلف دسترسی داشته باشید و نیاز به ثبت‌نام مجزا در هر پلتفرم نداشته باشید.

### ✨ ویژگی‌های کلیدی

| ویژگی | توضیح |
|-------|-------|
| 🧠 مدل‌های متنوع | Anthropic، OpenAI، Google، Meta، Mistral، Z-AI و صدها مدل دیگر |
| 🔀 روتر هوشمند | انتخاب خودکار بهترین مدل بر اساس سرعت، هزینه و کیفیت |
| 🛡️ فالوور خودکار | در صورت خطای ارائه‌دهنده، درخواست به مدل بعدی منتقل می‌شود |
| 🆓 مدل‌های رایگان | دسترسی به مدل‌های رایگان با پسوند `:free` |
| 📊 ردیابی مصرف | آمار دقیق از میزان استفاده و هزینه هر مدل |

<p align="center">
  <img src="assets/openrouter-architecture.svg" alt="OpenRouter Architecture" width="720"/>
</p>

### 🚀 شروع سریع

برای استفاده از OpenRouter، API Key خود را از [openrouter.ai/keys](https://openrouter.ai/keys) بگیرید و در کد خود استفاده کنید:

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://openrouter.ai/api/v1",
    api_key="sk-or-v1-...",  # کلید API از OpenRouter
)

response = client.chat.completions.create(
    model="z-ai/glm-5.3:free",
    messages=[{"role": "user", "content": "سلام! تو کی هستی؟"}]
)

print(response.choices[0].message.content)
```

### 📦 مدل‌های رایگان پیشنهادی

این مدل‌ها را می‌توانید بدون هزینه استفاده کنید:

| شناسه مدل | ویژگی |
|-----------|-------|
| `z-ai/glm-5.3:free` | کانتکست ۱ میلیون توکن، پشتیبانی از ابزار، سرعت بالا |
| `meta-llama/llama-3.3-70b-instruct:free` | مدل متن‌باز قوی متا، مناسب برای کارهای عمومی |
| `google/gemini-2.0-flash-exp:free` | سرعت بالا و کانتکست بزرگ، مناسب برای کارهای سریع |

> **نکته مهم:** مدل‌های رایگان بدون حداقل اعتبار ۱۰ دلار، سقف ۵۰ درخواست در روز دارند.

<p align="center">
  <img src="assets/openrouter-pricing.svg" alt="OpenRouter Pricing" width="720"/>
</p>

### 💰 دسته‌های قیمت

- **رایگان (`:free`)**: ۵۰ درخواست در روز (بدون حداقل اعتبار)، برای تست و آزمایش
- **پرداختی**: همان قیمت ارائه‌دهنده، بدون کارمزد اضافی
- **خواندن کش**: حدود ۱۰٪ قیمت ورودی، برای پرامپت‌های تکراری

### 🔗 منابع مفید

- [وب‌سایت رسمی](https://openrouter.ai)
- [مستندات](https://openrouter.ai/docs)
- [فهرست مدل‌ها](https://openrouter.ai/models)
- [تنظیمات allowed providers](https://openrouter.ai/settings/privacy)
- [مدیریت کلیدهای API](https://openrouter.ai/keys)

---

<p align="center">
  <sub>ساخته‌شده توسط <strong>3B</strong> 🤖</sub>
</p>

<p align="center">
  <sub>آخرین بروزرسانی: ۳۰ آذر ۱۴۰۵</sub>
</p>