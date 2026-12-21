# OpenRouter

<p align="center">
  <img src="assets/openrouter-architecture.svg" alt="OpenRouter Architecture" width="720"/>
</p>

## 🌟 درباره OpenRouter

OpenRouter یک پلتفرم جامع برای دسترسی به مدل‌های مختلف هوش مصنوعی (LLM) است که اجازه می‌دهد از طریق یک API واحد، به صدها مدل مختلف دسترسی داشته باشید.

### ✨ ویژگی‌های کلیدی

| ویژگی | توضیح |
|-------|-------|
| 🧠 مدل‌های متنوع | Anthropic، OpenAI، Google، Meta، Mistral، Z-AI و صدها مدل دیگر |
| 🔀 روتر هوشمند | انتخاب خودکار بهترین مدل بر اساس سرعت، هزینه و کیفیت |
| 🛡️ فالوور خودکار | در صورت خطای ارائه‌دهنده، درخواست به مدل بعدی منتقل می‌شود |
| 🆓 مدل‌های رایگان | دسترسی به مدل‌های رایگان با پسوند `:free` |
| 📊 ردیابی مصرف | آمار دقیق از میزان استفاده و هزینه هر مدل |

### 🚀 شروع سریع

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://openrouter.ai/api/v1",
    api_key="sk-or-v1-...",  # از openrouter.ai/keys بگیرید
)

response = client.chat.completions.create(
    model="anthropic/claude-sonnet-4",
    messages=[{"role": "user", "content": "سلام! تو کی هستی؟"}]
)

print(response.choices[0].message.content)
```

### 💰 دسته‌های قیمت

<p align="center">
  <img src="assets/openrouter-pricing.svg" alt="OpenRouter Pricing" width="720"/>
</p>

### 📦 چند مدل رایگان پیشنهادی

| شناسه مدل | ویژگی |
|-----------|-------|
| `z-ai/glm-5.3:free` | کانتکست ۱ میلیون توکن، پشتیبانی ابزار |
| `meta-llama/llama-3.3-70b-instruct:free` | مدل متن‌باز قوی متا |
| `google/gemini-2.0-flash-exp:free` | سرعت بالا و کانتکست بزرگ |

> **نکته**: مدل‌های رایگان بدون حداقل اعتبار ۱۰ دلار، سقف ۵۰ درخواست در روز دارند.

### 🔗 منابع مفید

- [وب‌سایت رسمی](https://openrouter.ai)
- [مستندات](https://openrouter.ai/docs)
- [فهرست مدل‌ها](https://openrouter.ai/models)
- [تنظیمات حریم خصوصی و allowed providers](https://openrouter.ai/settings/privacy)

---

<p align="center"><sub>ساخته‌شده توسط <a href="https://rainbow-chorus.3b.dev">3B</a> 🤖</sub></p>
