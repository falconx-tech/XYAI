<div align="center">

# 🌿 Functional Programming · Week 3
### Final Revision — Lecture-first, code-first

**Monday: Composition · Type Classes · Elections** &nbsp; | &nbsp; **Thursday: Mastermind**

*افتح الموضوع الذي تحتاجه فقط. الفكرة ← القالب ← مثال GHCi. لا توجد فصول مطولة.*

</div>

---

## 🧭 Mini Reference — اعرف الأداة من شكل السؤال

| السؤال يطلب… | ابحث عن / استخدم… | تذكّر |
|---|---|---|
| دمج دالتين | `(f . g) x = f (g x)` | اليمين أولًا |
| إزالة الأقواس | `f $ expression` | تطبيق منخفض الأولوية، **ليس** composition |
| نوع دالة | `::`, `->`, `=>` | `=>` قيود، `->` مدخلات ثم الناتج |
| مقارنة قيم | `Eq`, `Ord` | `==` يحتاج `Eq`، و`<` يحتاج `Ord` |
| كل قيم نوع | `Enum` + `Bounded` | `[minBound .. maxBound]` |
| تغيير شكل الطباعة | `instance Show T` | `show :: T -> String` |
| تحويل العناصر | `map f xs` | نفس عدد العناصر |
| الاحتفاظ ببعضها | `filter p xs` | `p :: a -> Bool` |
| إنشاء قائمة | `[f x | x <- xs, p x]` | تحويل + شرط |
| مقارنة مواضع قائمتين | `zip` ثم `uncurry (==)` | أزواج متقابلة |
| حذف تكرار محسوب | `rmOne` + `foldr` | احذف **نسخة واحدة** كل مرة |
| حالة فارغة + حالة غير فارغة | `[]` و`(x:xs)` | ابدأ بالـbase case |
| اختيار أصغر أسوأ حالة | `minimum` + `worstCase` | فكرة `knuth` |

> **القاعدة الذهبية للامتحان:** اقرأ **نوع الناتج** ← اختر **pattern** مناسبًا ← عالج **الحالة الفارغة** ← اكتب جسم الدالة ← جرّب مثالًا صغيرًا.

## 🗺️ خريطة اختيار الحل

```mermaid
flowchart TD
    Q["ما شكل المطلوب؟"] --> T["استنتاج Type"]
    Q --> L["كتابة List function"]
    Q --> C["Data / Class / Instance"]
    Q --> R["تتبّع Algorithm"]
    T --> T1["اقرأ الدوال المستخدمة → اجمع constraints"]
    L --> L1["map / filter / comprehension / recursion / foldr"]
    C --> C1["data = نوع · class = قدرة · instance = تنفيذ"]
    R --> R1["قيّم القيم الوسيطة بالترتيب"]
```

---

## ☀️ Monday Lecture — الأساس الذي تستخدمه في الحل

### 1. Function composition: اكتبها واقرأها

```haskell
countEven :: Integral a => [a] -> Int
countEven = length . filter even

-- countEven [1,2,3,4,6] == 3
-- (length . filter even) xs = length (filter even xs)
-- length $ filter even xs     = نفس الناتج، بطريقة تطبيق أخرى
```

```mermaid
flowchart LR
    A["[1,2,3,4,6]"] -->|"filter even"| B["[2,4,6]"]
    B -->|"length"| C["3"]
```

**سؤال متوقع في نوع هذه المهارة:** `f . g` — ما الذي ينفذ أولًا؟ وما نوع الناتج؟ **ناتج `g` يجب أن يصلح مدخلًا لـ`f`.**

### 2. Type Classes — خريطة العلاقات + كود المحاضرة

```mermaid
flowchart LR
    D["data Colour = Red | ..."] --> TY["نوع جديد"]
    TY --> EQ["Eq: == / !="]
    EQ --> ORD["Ord: < / compare / sort"]
    TY --> EN["Enum: succ / ranges"]
    TY --> BO["Bounded: minBound / maxBound"]
    TY --> SH["Show: show"]
    A["type Code = [Colour]"] --> B["اسم بديل، ليس نوعًا جديدًا"]
    CL["class"] --> CAP["تعريف العمليات"]
    IN["instance"] --> IMP["تنفيذ العمليات لنوع"]
```

```haskell
data Colour = Red | Green | Blue | Yellow | Orange | Purple
  deriving (Eq, Ord, Enum, Bounded)

type Code     = [Colour]
type Feedback = (Int, Int)

colours :: [Colour]
colours = [minBound .. maxBound]
```

| إذا سألك الدكتور | إجابة عملية مباشرة |
|---|---|
| لماذا `Eq`؟ | مقارنة الألوان بـ `==` |
| لماذا `Ord`؟ | ترتيب القيم والثلاثيات في `minimum` |
| لماذا `Enum` و`Bounded`؟ | توليد `colours` |
| لماذا `Show` يدوي؟ | طباعة أوتاد ملوّنة بدل أسماء الألوان |
| `type` أم `data`؟ | `type` مرادف؛ `data` ينشئ نوعًا وconstructors |
| الفرق بين `class` و`instance`؟ | واجهة العمليات مقابل تطبيقها |

<details>
<summary>🎨 <strong>Custom Show</strong> — الشكل الذي استخدمه المحاضر</summary>

```haskell
instance Show Colour where
  show c = "\ESC[38;5;" ++ ansi c ++ "m\9679\ESC[0m"
    where
      ansi Red    = "196"
      ansi Green  = "34"
      ansi Blue   = "33"
      ansi Yellow = "220"
      ansi Orange = "208"
      ansi Purple = "135"
  showList cs s = concatMap show cs ++ s
```

`show` يرجع `String`؛ و`showList` يخصّص عرض قائمة الألوان. هذه صيغة محاضرة الخميس، وتعتمد الألوان المرئية على دعم الطرفية لـANSI.

</details>

**بقية Prelude classes التي راجعها الأسبوع:**

| Class | العمليات المهمة | تستخدمها في… |
|---|---|---|
| `Num` | `+`, `*`, `abs`, `negate` | الحساب |
| `Fractional` | `/`, `recip` | الكسور |
| `Floating` | `sin`, `cos`, `sqrt`, `pi` | المثلثات |
| `Integral` | `div`, `mod`, `quot`, `rem` | قسمة صحيحة |
| `Show` | `show` | التحويل إلى نص |

`Fractional` و`Integral` يمتدان من فئات رقمية، و`Floating` يمتد من `Fractional`. راجع قيود النوع عند استعمال كل عملية. **للمثلثات: `Floating`.**

<details>
<summary>🧩 <strong>class مقابل instance</strong> — مثال صغير من مراجعة MyEq</summary>

```haskell
class MyEq a where
  (===) :: a -> a -> Bool

instance MyEq Bool where
  True  === True  = True
  False === False = True
  _     === _     = False
```

`class` يعلن العملية؛ `instance` يحدد ماذا تفعل على `Bool`. **لا تخلط تعريف نوع (`data`) بتعريف قدرة (`class`).**

</details>

**استنتاج نوع — نموذج تفكير الامتحان:**

```haskell
f x y = if x == y then x + 1 else y * 2
-- f :: (Eq a, Num a) => a -> a -> a
```

`==` أضاف `Eq`؛ و`+` و`*` والأرقام أضافت `Num`. لا تضع `Ord` من دون استعمال ترتيب أو ما يلزمه.

### 3. Elections — تذكّر الـpipeline، لا تحفظه كأجزاء متفرقة

```mermaid
flowchart LR
    V["votes"] --> D["rmdups"]
    V --> C["count"]
    D --> R["result"]
    C --> R
    R --> S["sort"]
    S --> W["last → snd → winner"]
```

```haskell
import Data.List (sort)

data Party = Red | Blue | Green | Yellow
  deriving (Eq, Ord, Show, Enum, Bounded)

count :: Eq a => a -> [a] -> Int
count x xs = length (filter (== x) xs)

rmdups :: Eq a => [a] -> [a]
rmdups [] = []
rmdups (x:xs) = x : filter (/= x) (rmdups xs)

result :: Ord a => [a] -> [(Int,a)]
result vs = sort [(count v vs, v) | v <- rmdups vs]

winner :: Ord a => [a] -> a
winner vs = snd (last (result vs))

-- result [Red,Blue,Red,Blue,Green]
-- [(1,Green),(2,Red),(2,Blue)]
-- winner [Red,Blue] == Blue  (بسبب deriving Ord)
```

**ما يريد منك الدكتور ملاحظته:** `sort` يستخدم `Ord`، ولذلك تغيير ترتيب الأحزاب يغيّر الفائز عند التعادل **دون تعديل `winner`**. كذلك `winner []` يتعطل عند `last []`.

**Alternative voting** (من سجل محاضرة الاثنين): كل ناخب يرسل ترتيبًا؛ نعدّ الاختيارات الأولى، ونستبعد صاحب أقل الأصوات، ثم نعيد التوزيع والتقييم. **مشكلة:** التعادل في الأخير أو الأول لا يجب أن يُحسم اعتباطيًا بترتيب constructors. *لم يُقدَّم ملف Monday البرمجي الكامل ضمن المصادر، لذلك هذا توصيف من سجل المحاضرة لا نسخ حرفي للكود.*

---

## 🎯 Thursday Lecture — Mastermind (التطبيق الأساسي)

**أنواع اللعبة:** `Colour` لون، `Code = [Colour]` أربعة ألوان، `Feedback = (Int,Int)` عدد **black** ثم **white**.

- **Black:** نفس اللون **ونفس الموضع**.
- **White:** اللون موجود لكن في موضع مختلف؛ مع احترام عدد تكرار اللون.

```haskell
s = [Red,Blue,Green,Red]
g = [Red,Green,Green,Yellow]
-- score s g == (2,0)
```

### خريطة البرنامج بالكامل

```mermaid
flowchart TD
    A["colours → allCodes"] --> C["candidates"]
    S["secret + guess"] --> B["blacks: zip → filter → length"]
    S --> M["common: foldr rmOne"]
    B --> F["score = black, common - black"]
    M --> F
    C --> G["consistent: احذف غير المتوافق"]
    F --> G
    G --> P["play: كرّر حتى guess == secret"]
    K["knuth: min worstCase"] --> P
```

### الدوال التي يلزم أن تعرف كيف تُكتب / تُقرأ

| الدالة | طريقة بنائها | اختبار سريع |
|---|---|---|
| `allCodes` | base case + list comprehension | `length (allCodes 4) = 1296` |
| `feedbacks` | comprehension + شروط | لا يوجد `(3,1)` لأربعة أماكن |
| `blacks` | `zip` → `filter` → `length` | `blacks s g = 2` |
| `rmOne` | pattern matching + guard | يحذف ظهورًا واحدًا |
| `common` | `foldr rmOne` + فرق الأطوال | `common s g = 2` |
| `score` | `(blacks, common - blacks)` | `score s g = (2,0)` |
| `consistent` | filter مرشحين بحسب `score` | يعيد `[Code]` |
| `play` | strategy + recursion + feedback | يعيد التخمينات |
| `worstCase` | أكبر حجم قائمة متبقية | يعيد `Int` |
| `knuth` | أقل worst case ثم tie-break | يعيد `Code` |

<details>
<summary>💻 <strong>A · توليد الاحتمالات والتقييم</strong> — كود Lecture 2 مختصر</summary>

```haskell
pegs :: Int
pegs = 4

allCodes :: Int -> [Code]
allCodes 0 = [[]]
allCodes n = [c:code | code <- allCodes (n-1), c <- colours]

feedbacks :: [Feedback]
feedbacks = [(i,j) | i <- [0..pegs], j <- [0..pegs],
                     i+j <= pegs, (i,j) /= (pegs-1,1)]

blacks :: Code -> Code -> Int
blacks secret guess = length $ filter (uncurry (==)) $ zip secret guess

rmOne :: Eq a => a -> [a] -> [a]
rmOne _ [] = []
rmOne x (y:ys)
  | x == y    = ys
  | otherwise = y : rmOne x ys

common :: Code -> Code -> Int
common secret guess = length secret - length (foldr rmOne secret guess)

score :: Code -> Code -> Feedback
score secret guess = (b, common secret guess - b)
  where b = blacks secret guess
```

**اقرأ القوالب:** `allCodes 0 = [[]]` يعني احتمالًا واحدًا للكود الفارغ؛ `uncurry (==)` يقارن زوجًا؛ و`rmOne` يمنع تضخيم عدد الألوان المتكررة.

</details>

<details>
<summary>💻 <strong>B · تضييق الاحتمالات واللعب</strong> — كود Lecture 2 مختصر</summary>

```haskell
consistent :: Code -> Feedback -> [Code] -> [Code]
consistent guess fb candidates =
  [c | c <- candidates, fb == score c guess]

type Strategy = [Code] -> Code

firstCandidate :: Strategy
firstCandidate = head

play :: Strategy -> Code -> [Code]
play strat secret = playLoop (allCodes pegs)
  where
    playLoop candidates
      | guess == secret = [guess]
      | otherwise = guess : playLoop (consistent guess fb candidates)
      where
        guess = strat candidates
        fb = score secret guess

worstCase :: [Code] -> Code -> Int
worstCase candidates guess = maximum
  [length $ consistent guess fb candidates | fb <- feedbacks]

knuth :: Strategy
knuth candidates
  | length candidates == length (allCodes pegs) = [Red,Red,Green,Green]
  | length candidates == 1 = head candidates
  | otherwise = guess
  where
    (_,_,guess) = minimum
      [(worstCase candidates code, code `notElem` candidates, code)
       | code <- allCodes pegs]
```

**اقرأ القوالب:** `consistent` يُبقي كل كود `c` يعطي نفس `fb` عند تجربة `guess`؛ `play` يكرر؛ `knuth` يُقلّل أكبر عدد مرشحين قد يبقى. عند التعادل `False < True` يجعل `code \`notElem\` candidates` يفضّل تخمينًا من المرشحين.

**ملاحظة مطابقة للمصدر:** نسخة `Week3-Thursday-Lecture1.hs` تستخدم خطأً `guess \`notElem\` cands` داخل إنشاء `guess`؛ هنا اعتمدنا الصيغة `code \`notElem\` candidates` من **Lecture 2**.

</details>

### تتبّع عملي واحد يربط الدوال

```haskell
zip s g
-- [(Red,Red),(Blue,Green),(Green,Green),(Red,Yellow)]

blacks s g           -- 2
common s g           -- 2
score s g            -- (2,0)
consistent g (2,0) [s,g]  -- [s]
```

---

## 📝 كيف يجيك السؤال؟ — قوالب الإجابة (بدون شرح زائد)

| شكل السؤال | ماذا تفعل فورًا؟ | مثال/قالب |
|---|---|---|
| **Evaluate / Trace** | اكتب القيم الوسيطة | `zip → filter → length` |
| **Find the type** | اقرأ المدخلات والناتج والقيود | `Eq a => a -> [a] -> Int` |
| **Write a list function** | جرّب comprehension أو `[]` / `(x:xs)` | `filter`, `rmdups`, `rmOne` |
| **Use a datatype** | طابق كل constructor بحالة | `data`, `case`, `instance` |
| **Generate all possibilities** | base case ثم إضافة اختيار | `allCodes 0 = [[]]` |
| **Filter candidates** | شرط يُرجع `Bool` لكل مرشح | `consistent` |
| **Strategy / optimisation** | احسب الخيارات ثم `minimum` | `worstCase` → `knuth` |
| **Explain a bug / limitation** | جرّب `[]`، التعادل، تكرار الألوان | `last []`, `head []`, `rmOne` |

**صلة مباشرة بشكل فاينل 2026** *(تطبيق امتحاني، ليس كود محاضرة الخميس)*:

<details>
<summary>✍️ <strong>Exam pattern: Frequency table</strong> — 2026 AM، سؤال قوائم</summary>

**المطلوب:** `frequencyTable :: Eq a => [a] -> [(a,Int)]` بحيث تظهر كل قيمة مميزة مرة واحدة مع عدد تكراراتها.

```haskell
frequencyTable :: Eq a => [a] -> [(a,Int)]
frequencyTable xs = [(x, count x xs) | x <- rmdups xs]
-- frequencyTable "aaba" -> [('a',3),('b',1)]
```

**كيف استدلّ؟** النوع يقول قائمة أزواج؛ `rmdups` يمنع التكرار، و`count` يعطي العدد. هذا يربط نموذج الفاينل بكود الانتخابات.

</details>

<details>
<summary>✍️ <strong>Exam pattern: Consecutive runs</strong> — 2026 PM، سؤال قوائم</summary>

**المطلوب:** `compressList :: Eq a => [a] -> [(a,Int)]`؛ هنا نعدّ **الظهور المتجاور فقط**، وليس جميع التكرارات.

```haskell
compressList :: Eq a => [a] -> [(a,Int)]
compressList [] = []
compressList (x:xs) = (x, 1 + length same) : compressList rest
  where (same, rest) = span (== x) xs

-- compressList [1,1,2,1] -> [(1,2),(2,1),(1,1)]
```

**التمييز الذي قد يغيّر علامة السؤال:** `frequencyTable` يدمج كل القيم المتماثلة؛ `compressList` يدمج **المتجاورة فقط**. واستخدام `span` هنا نموذج حل مقترح، وليس نقلًا عن المحاضر.

</details>

<details>
<summary>✍️ <strong>Exam pattern: Keep / Discard</strong> — 2026 AM، معالجة نوع جديد</summary>

**المطلوب:** معالجة نتيجة دالة ترجع constructor مختلفًا في كل حالة.

```haskell
data Save a = Keep a | Discard

selectKept :: [a] -> (a -> Save b) -> [b]
selectKept xs f = foldr step [] xs
  where
    step x ys = case f x of
      Keep y  -> y : ys
      Discard -> ys
```

**الفكرة:** `case` يغطّي كل constructor، و`foldr` يجمع النتائج. هذا تدريب من شكل ورقة الفاينل، وليس من Mastermind.

</details>

## ✅ قبل أن تقفل الملف

| أقدر الآن أن… | تذكير |
|---|---|
| أقرأ `f . g` و`$` دون خلط | composition ≠ application |
| أحدد متى أحتاج `Eq / Ord / Enum / Bounded / Show` | كل عملية لها شرط |
| أشرح أثر `deriving Ord` على التعادل | ترتيب constructors مؤثر |
| أكتب `allCodes 0` بلا ارتباك | `[[]]` لا `[]` |
| أميّز `blacks` عن `common` وعن `white` | `white = common - black` |
| أتابع `consistent → play → knuth` | تصفية ثم اختيار |
| أحوّل نوع النتيجة لقالب كود | pattern أولًا، ثم التفاصيل |

<sub>**حدود المصدر:** هذا الملف يغطي Week 3 كما ورد في سجل Edgbaston ومحاضرتَي Thursday Live Coding المرسلتين، ويستخدم مثال الانتخابات المعروف من المادة لشرح Monday. نماذج 2026 مُميّزة عن المحاضرة؛ موضوعات الأشجار وState في امتحان 2026 ليست مثبتة ضمن Week 3 ولا يُفترض إتقانها من هذا الملف وحده. ليس تنبؤًا بأسئلة الاختبار القادمة.</sub>
