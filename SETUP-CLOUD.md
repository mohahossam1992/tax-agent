# تشغيل الحسابات السحابية (اختياري)

المنصة شغالة دلوقتي بحسابات على الجهاز: كل واحد يعمل اسم مستخدم وباسورد وتقدمه يتحفظ لوحده، بس على نفس الجهاز والمتصفح.
لو عاوز كل واحد يدخل بحسابه من أي جهاز (موبايل ولابتوب) ويلاقي نفس تقدمه، اعمل الخطوات دي مرة واحدة. مجانية وبتاخد حوالي 15 دقيقة.

مهم: كل الخطوات دي بتعملها أنت بنفسك. ما تبعتش أي مفتاح أو باسورد لحد، ولا لي.

## 1. اعمل مشروع مجاني على Supabase
1. ادخل supabase.com واعمل حساب (ممكن بحساب GitHub).
2. اضغط New project، اختار اسم زي tax-agent، واختار منطقة قريبة.
3. استنى دقيقتين لحد ما المشروع يجهز.

## 2. اعمل جدول التقدم
1. من القائمة الجانبية افتح SQL Editor.
2. الصق الكود ده كله واضغط Run:

```sql
create table if not exists public.progress (
  user_id uuid primary key references auth.users(id) on delete cascade,
  data jsonb not null,
  updated_at timestamptz not null default now()
);
alter table public.progress enable row level security;
create policy "read own" on public.progress for select using (auth.uid() = user_id);
create policy "insert own" on public.progress for insert with check (auth.uid() = user_id);
create policy "update own" on public.progress for update using (auth.uid() = user_id) with check (auth.uid() = user_id);
```

القواعد دي معناها إن كل مستخدم يقدر يقرا ويكتب تقدمه هو بس، ومحدش يشوف تقدم حد تاني.

## 3. فعّل الدخول بالإيميل
1. افتح Authentication ثم Sign In / Providers واتأكد إن Email مفعّل.
2. افتح Authentication ثم URL Configuration، وفي Site URL اكتب:
   https://mohahossam1992.github.io/tax-agent/
3. لو تأكيد الإيميل (Confirm email) مفعّل، كل مستخدم جديد هيوصله إيميل لازم يضغط عليه قبل أول دخول. لو عاوز الدخول يبقى فوري، تقدر تقفله من نفس الصفحة.

## 4. حط بيانات المشروع في config.js
1. في Supabase افتح Project Settings ثم API Keys (أو Data API).
2. انسخ Project URL، وانسخ المفتاح العام: اسمه Publishable key أو anon public.
3. على GitHub افتح المستودع tax-agent، ثم الملف config.js، واضغط علامة القلم للتعديل.
4. حط الرابط بين العلامتين بعد url، والمفتاح بين العلامتين بعد anonKey، كده:
   url: 'https://xxxx.supabase.co',
   anonKey: 'المفتاح العام'
5. اضغط Commit changes.

ما تحطش أبدا المفتاح السري (secret أو service_role) في الملف ده، لأن الملف بيبقى ظاهر لأي حد يفتح الموقع.
المفتاح العام معمول علشان يبقى ظاهر، والحماية جاية من القواعد اللي عملتها في الخطوة 2.

## 5. جرّب
1. افتح المنصة من الموبايل، واعمل تحديث للصفحة مرة أو اتنين لحد ما تظهر النسخة الجديدة.
2. في شاشة الدخول هيظهر اختيار "حساب سحابي". اعمل حساب بإيميلك وباسورد.
3. ادخل بنفس الإيميل من جهاز تاني، هتلاقي نفس التقدم.

## ملاحظات
- أول دخول بالحساب السحابي محتاج إنترنت. بعدها المنصة بتشتغل بدون نت وبتزامن لما النت يرجع، ومن "المزيد" فيه زرار "زامن دلوقتي".
- لو نسيت باسورد الحساب السحابي، تقدر تغيّره للمستخدم من Authentication ثم Users في Supabase.
- المشروعات المجانية على Supabase بتقف لو ما حدش استخدمها أسبوع. بترجع لما تفتح المشروع من لوحة Supabase وتضغط Restore. التقدم بيفضل محفوظ على الجهاز في الوقت ده.
- الحسابات اللي على الجهاز بس بتفضل شغالة زي ما هي جنب الحسابات السحابية.
