# HQ · مقر الفريق

صفحة المقر الافتراضي لفريق الـ AI agents: https://sittin-sanya.github.io/hq/

- `index.html` — الصفحة كلها (مشهد متحرك + لوحة تاسكات). ملف واحد، مفيش بيلد.
- `tasks.json` و `tasks.sample.json` — بقوا أمثلة قديمة بس. الصفحة دلوقتي بتقرا من Supabase.

## البيانات
كل حاجة في كائن `DATA` أول السكريبت في `index.html`:

- `DATA.readUrl` — `https://kqshbvxplqbmreijahfs.supabase.co/rest/v1/tasks?select=*&order=created_at.desc`
- `DATA.readHeaders` — `{ apikey: <publishable key> }`
- `DATA.writeUrl` — نفس الجدول، بيتبعت عليه POST
- `DATA.writeHeaders` — `apikey` + `Content-Type: application/json` + `Prefer: return=representation`
- `DATA.pollMs` — كل قد إيه الصفحة بتقرا الجدول (٢٠ ثانية). بعد أي إضافة ناجحة بتقرا فوراً.
- `DATA.fields` — أسماء الأعمدة في الجدول.

## الجدول `tasks`
| عمود | معنى |
| --- | --- |
| `id` | رقم التاسك |
| `employee` | اسم الموظف (رامي، سلمى، يوسف، لينا، عمر، هدى) |
| `role` | شغله (اختياري) |
| `task` | نص التاسك |
| `status` | `waiting` (في الانتظار) أو `busy` (شغال) أو `done` (خلص) |
| `result` | النتيجة، بتظهر لما التاسك يخلص. فاضية = مفيش نتيجة، والصفحة مش بتخترع حاجة |
| `created_at` / `updated_at` | توقيتات |

## ملاحظات
- الصفحة مش بتضيف صفوف وهمية. لو الجدول فاضي بتقول إنه فاضي.
- `?src=<url>` بتخلي الصفحة تقرا من مصدر تاني لمرة واحدة (للاختبار بس، مش الافتراضي).
- لو الـ fetch فشل، اللوحة بتقول "مش قادر أوصل للمخزن" وبتحاول تاني كل ٢٠ ثانية.
