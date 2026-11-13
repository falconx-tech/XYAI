# 🌿 Functional Programming — Week 4

**مرجع الفاينل من الصفر — محاضرة الدكتور كاملة + ورقة Week 4 وحلولها · صفحة GitHub واحدة**

> 🌿 **هذا الملف هو المرجع الذي تفتحه بدل السلايدات.** لا يفترض أنك تعرف Haskell. تستطيع مراجعة الفكرة في ثوانٍ من الجداول، ثم فتح تفاصيلها فقط عند الحاجة. لا يلزم قراءة الصفحة كلها في جلسة واحدة.
>
> **المصادر:** (أ) ورقة **Problem Sheet Week 4** وحلولها من `Solutions/ProblemSheet-Week4.md`؛ (ب) عرض الأستاذ Eric Finster: **Monads I — Maybe and State** بتاريخ 9 نوفمبر 2026 (`lecture4.pdf`). أفصل حل الدكتور عن الشرح الإضافي، وأميّز تطبيقات الامتحان عن أمثلة المحاضرة.
>
> **مهم:** ورقة التمارين ومحاضرة الـPDF **موضوعان مختلفان**؛ كلاهما موجود هنا داخل قسم مستقل. لا تحتاج الرجوع للسلايدات لمراجعة محاضرة `Maybe/State`. هذه تغطية للمواد التي أرسلتها، لا ادعاء بأنها منهج الفاينل كله.

## 🧭 دليل سريع: ماذا أفتح عندما أنسى؟

| إذا رأيت في السؤال… | ماذا يقصد؟ | أين أذهب؟ |
|---|---|---|
| `using a list comprehension` | كوّن قائمة من قيم وشروط | [1. تكوين القوائم](#1-تكوين-القوائم-list-comprehensions) |
| `using recursion` | دالة تستدعي نفسها على الباقي | [2. الاستدعاء الذاتي](#2-الاستدعاء-الذاتي-recursion) |
| `map / filter` | غيّر كل عنصر / اختر بعض العناصر | [3. دوال القوائم](#3-دوال-القوائم-map-filter-folds) |
| `foldr / foldl` | اجمع نتائج القائمة بقانون | [3. دوال القوائم](#3-دوال-القوائم-map-filter-folds) |
| `merge` | ادمج قائمتين مرتبتين | [2. الاستدعاء الذاتي](#2-الاستدعاء-الذاتي-recursion) |
| `dotProd / matrix_mul` | ضرب عناصر أو صفوف وأعمدة | [1. تكوين القوائم](#1-تكوين-القوائم-list-comprehensions) |
| `Church Numerals` | العدد = تكرار دالة | [4. تحدي Church](#4-تحدي-church-numerals) |
| `concat1..concat4 / efficiency` | نفس النتيجة بأربع طرق ثم مقارنة الأداء | [5. concat والأداء](#5-concat-والأداء) |
| `Maybe / Nothing / Just` | دالة قد تفشل بدون أن يتعطل البرنامج | [6. المحاضرة الأصلية](#6-محاضرة-الدكتور-الأصلية--monads-i) |
| `>>= / do / return` | تسلسل عمليات، وفهم معنى Monad | [6. المحاضرة الأصلية](#6-محاضرة-الدكتور-الأصلية--monads-i) |
| `State / get / put / fresh` | تمرير عدّاد أو حالة خلال الحساب | [6. المحاضرة الأصلية](#6-محاضرة-الدكتور-الأصلية--monads-i) |

### خريطة الأسبوع — الصورة الكاملة

```mermaid
flowchart TD
  Q["مشكلة فيها قائمة"] --> A{"المطلوب؟"}
  A -->|"إنشاء نتائج بشروط"| C["List Comprehension"]
  A -->|"التعامل مع أول عنصر والباقي"| R["Recursion"]
  A -->|"تغيير عناصر"| M["map"]
  A -->|"اختيار عناصر"| F["filter"]
  A -->|"ضم النتائج"| D["foldr / foldl"]
  C --> X["pyths / perfects / dotProd / matrix_mul"]
  R --> Y["and / concat / replicate / (!!) / elem / merge / altMap"]
  D --> Z["map / filter / concat بأكثر من طريقة"]
```

---

## 0. قبل الكود: معاني الرموز بكلمات عادية

| الشكل | المعنى بالعربي | مثال |
|---|---|---|
| `x` | قيمة واحدة | `x = 3` |
| `xs` | قائمة قيم | `xs = [3,4]` |
| `xss` | قائمة داخلها قوائم | `[[1,2],[3]]` |
| `[]` | قائمة فاضية | `sum [] = 0` |
| `(x:xs)` | أول عنصر `x` + بقية القائمة `xs` | `1:[2,3] = [1,2,3]` |
| `(xs:xss)` | أول **قائمة** + بقية القوائم | `[1,2]:[[3]] = [[1,2],[3]]` |
| `::` | نوع الدالة أو القيمة | `3 :: Int` |
| `->` | يأخذ مدخلًا ثم يرجع نتيجة | `Int -> Bool` |
| `=` | أعرّف قيمة أو دالة | `f x = x+1` |
| `==` | أقارن: هل متساويان؟ | `2 == 2` يعطينا `True` |
| `++` | ألصق قائمتين | `[1] ++ [2,3]` يعطينا `[1,2,3]` |
| `:` | أضع **عنصرًا واحدًا** أول القائمة | `4:[5,6]` |
| `xs !! 0` | أول عنصر؛ العد يبدأ من الصفر | `[7,8] !! 0` = `7` |
| `x <- xs` | أمرّ على عناصر القائمة عنصرًا عنصرًا | داخل comprehension |
| `\x -> x+1` | دالة صغيرة بلا اسم (Lambda) | تزيد مدخلها 1 |
| `p x` | اختبر هل `x` يحقق شرطًا | `even 4` = `True` |
| `f x` | طبّق الدالة `f` على `x` | `(+1) 4` = `5` |
| `Eq a =>` | النوع `a` يقبل `==` | `elem` يحتاجها |
| `Ord a =>` | النوع `a` يقبل الترتيب `<` و`<=` | `merge` تحتاجها |
| `where` | أعطِ اسمًا لحساب مساعد | `where ns = [1..n]` |

**كيف أقرأ نوعًا؟**

```haskell
replicate' :: Int -> a -> [a]
```

بالعربي: خذ عددًا `Int`، ثم قيمة `a` من أي نوع، وارجع **قائمة** من هذا النوع `[a]`.

**مهم جدًا:** عندما تفتح دالة طويلة، لا تقرأها كلها دفعة واحدة. ابحث أولًا عن **نوع الدالة**، ثم **حالة التوقف**، ثم **السطر الذي يكرر العمل**.

---

## 1. تكوين القوائم List Comprehensions

### 1A. القالب الوحيد الذي تحتاج أن تفهمه أولًا

```haskell
[result | x <- values, condition]
```

معناه: **خذ قيمة من `values` → افحص الشرط → إذا نجح أضف `result`.**

```haskell
[x*2 | x <- [1,2,3]]                 -- [2,4,6]
[x   | x <- [1..6], even x]          -- [2,4,6]
[(x,y) | x <- [1,2], y <- [4,5]]    -- [(1,4),(1,5),(2,4),(2,5)]
```

```mermaid
flowchart LR
  A["القيم"] --> B["خذ x"]
  B --> C{"الشرط صحيح؟"}
  C -->|"نعم"| D["ضع النتيجة"]
  C -->|"لا"| E["تجاوز x"]
```

### 1B. Pyths — ثلاثة أعداد تحقق معادلة

**معنى السؤال:** ابحث عن كل `(a,b,c)` من 1 إلى `n` بحيث `a²+b²=c²`.

**طريقة التفكير:** ثلاثة أعداد مجهولة ⟵ **ثلاثة مصادر**، ومعادلة ⟵ **شرط واحد**.

<details>
<summary>✅ افتح حل الدكتور — pyths</summary>

```haskell
pyths :: Int -> [(Int,Int,Int)]
pyths n = [(a,b,c) | a <- ns, b <- ns, c <- ns, a^2 + b^2 == c^2]
  where ns = [1..n]

-- pyths 5
-- [(3,4,5),(4,3,5)]
```

اقرأ السطر: جرّب `a` ثم `b` ثم `c`، ولا تحتفظ إلا بما يحقق المعادلة. `where ns = [1..n]` اختصار حتى لا نكرر كتابة المدى ثلاث مرات.
</details>

### 1C. Perfect / Abundant / Deficient / Highly abundant

**كلها مبنية على فكرة واحدة:** إيجاد القواسم ثم جمعها.

إذا كان العدد `6`، فقواسمه الأصغر منه `1,2,3`، ومجموعها `6`.

| الاسم | المقارنة مع مجموع القواسم **دون العدد نفسه** |
|---|---|
| Perfect | المجموع **يساوي** العدد |
| Abundant | المجموع **أكبر** من العدد |
| Deficient | المجموع **أصغر** من العدد |
| Highly abundant | مختلف قليلًا: مجموع **كل** القواسم (مع العدد نفسه) أكبر من مجموع قواسم **كل عدد أصغر** |

<details>
<summary>✅ افتح حلول الدكتور — Divisors وأشكال الأعداد الأربعة</summary>

```haskell
divisors :: Int -> [Int]
divisors n = [f | f <- [1..n-1], n `mod` f == 0]

perfects :: Int -> [Int]
perfects n = [p | p <- [1..n], sum (divisors p) == p]

abundants :: Int -> [Int]
abundants n = [a | a <- [1..n], sum (divisors a) > a]

deficients :: Int -> [Int]
deficients n = [a | a <- [1..n], sum (divisors a) < a]

highlyAbundant :: Int -> [Int]
highlyAbundant n =
  [ a | a <- [1..n]
      , and [ sum (a : divisors a) > sum (b : divisors b)
            | b <- [1..a-1] ] ]

-- perfects 500 == [6,28,496]
```

**كيف تقرأ أهم جزء؟** ``n `mod` f == 0`` = باقي القسمة صفر، يعني `f` يقسم `n`.

**لماذا `a : divisors a`؟** لأن `divisors a` تستبعد العدد نفسه، و`a :` تعيده إلى قائمة القواسم عند حساب highly abundant.

**تنبيه صياغة المصدر:** السؤال يقول لبعض التنويعات «below a given number» بينما حلول الدكتور تستخدم `[1..n]` (تشمل `n`). هنا احتفظنا **بالصيغة الرسمية للحل**.
</details>

### 1D. Dot product — ضرب قائمتين

**الفكرة:** اضرب الأول في الأول، والثاني في الثاني… ثم اجمع.

```text
[1,2,3]
[4,5,6]
 1×4 + 2×5 + 3×6 = 32
```

`zip` تجمع العناصر في أزواج:

```haskell
zip [1,2] [4,5]  -- [(1,4),(2,5)]
```

<details>
<summary>✅ افتح حل الدكتور — dotProd</summary>

```haskell
dotProd :: [Int] -> [Int] -> Int
dotProd x y = sum [i*j | (i,j) <- zip x y]

-- dotProd [1,2,3] [4,5,6] == 32
```

اقرأها: `zip` يصنع الأزواج، `i*j` يضرب الزوج، و`sum` يجمع نتائج الضرب. سؤال الدكتور يفترض تساوي طول القائمتين؛ `zip` نفسها تقف عند الأقصر.
</details>

### 1E. Matrix multiplication — تحدي أصعب

**ما هي المصفوفة؟** قائمة من صفوف، وكل صف قائمة أرقام:

```haskell
x = [[1,2],[3,4]]
y = [[5,6],[7,8]]
```

**أول عنصر بالناتج:** صف من `x` مع عمود من `y`:

`1×5 + 2×7 = 19`.

```mermaid
flowchart LR
  A["صف من المصفوفة X"] --> D["نضرب العناصر المتقابلة"]
  B["عمود من المصفوفة Y"] --> D
  D --> S["نجمع النواتج"]
  S --> E["عنصر واحد في المصفوفة الجديدة"]
```

<details>
<summary>✅ افتح الحل الرسمي — Matrix multiplication</summary>

```haskell
matrix_mul :: Int -> Int -> Int -> [[Int]] -> [[Int]] -> [[Int]]
matrix_mul n p m x y =
  [ [ sum [ ((x !! i) !! k) * ((y !! k) !! j)
          | k <- [0..p-1] ]
      | j <- [0..m-1] ]
    | i <- [0..n-1] ]

-- matrix_mul 2 2 2 [[1,2],[3,4]] [[5,6],[7,8]]
-- [[19,22],[43,50]]
```

**المتغيرات:** `n` عدد صفوف الأولى، `p` عدد العناصر المشتركة (أعمدة الأولى = صفوف الثانية)، `m` عدد أعمدة الثانية.

**اقرأ الأقواس من الداخل للخارج:** `k` يحسب حاصل ضرب صف وعمود، ثم `j` يكوّن صف الناتج، ثم `i` يكوّن جميع الصفوف. `!!` يختار عنصرًا برقم موقع يبدأ من صفر. هذا الحل يفترض أبعادًا صحيحة.
</details>

---

## 2. الاستدعاء الذاتي Recursion

**أبسط فكرة:** إذا انتهت البيانات، توقف؛ وإذا بقي شيء، خذ الأول وكرر على الباقي.

```haskell
example []     = ...             -- حالة التوقف
example (x:xs) = ... example xs  -- حالة الاستمرار
```

```mermaid
flowchart TD
  A["قائمة وصلت للدالة"] --> B{"هل هي []؟"}
  B -->|"نعم"| C["أرجع نتيجة التوقف"]
  B -->|"لا"| D["افصل x عن xs"]
  D --> E["عالِج x وكرر على xs"]
  E --> A
```

**تجربة بسيطة:**

```haskell
mySum []     = 0
mySum (x:xs) = x + mySum xs

-- mySum [2,3] = 2 + (3 + 0) = 5
```

### 2A. ست دوال طلب الدكتور كتابتها

| اسمها في الحل | تعمل ماذا؟ | ماذا يحدث عند الفراغ؟ |
|---|---|---|
| `and'` | هل **كل** القيم True؟ | `True` |
| `concat'` | لصق قائمة القوائم | `[]` |
| `replicate'` | تكرار قيمة عدة مرات | `[]` حين n = 0 |
| `(!!!)` | إيجاد العنصر رقم n | لا يوجد عنصر؛ الحل يستخدم `undefined` |
| `elem'` | هل القيمة موجودة؟ | `False` |
| `merge` | دمج قائمتين مرتبتين | ترجع القائمة الأخرى |

<details>
<summary>✅ افتح حلول الدكتور للدوال الست — حلًا واحدًا في كل مرة</summary>

```haskell
and' :: [Bool] -> Bool
and' [] = True
and' (x:xs) = x && and' xs

concat' :: [[a]] -> [a]
concat' [] = []
concat' (x:xs) = x ++ concat' xs

replicate' :: Int -> a -> [a]
replicate' 0 _ = []
replicate' n x = [x] ++ replicate' (n-1) x

(!!!) :: [a] -> Int -> a
(!!!) [] _ = undefined
(!!!) (x:xs) n
  | n == 0    = x
  | otherwise = (!!!) xs (n-1)

elem' :: Eq a => a -> [a] -> Bool
elem' y [] = False
elem' y (x:xs)
  | x == y    = True
  | otherwise = elem' y xs

merge :: Ord a => [a] -> [a] -> [a]
merge [] y = y
merge x [] = x
merge (x:xs) (y:ys)
  | x <= y    = x : merge xs (y:ys)
  | otherwise = y : merge (x:xs) ys
```

**لا تحفظها كلها مرة واحدة.** لاحظ أن `and'`, `concat'`, `elem'` لها نفس شكل `[]` ثم `(x:xs)`. وأما `merge` فتحتاج **قائمتين**، لذلك حالة فارغة لكل واحدة.

**ملاحظتان مهمتان على الحل الرسمي:**

- `replicate'` كما كتبه الدكتور لا يتوقف إذا أدخلت عددًا سالبًا. تعديل أكثر أمانًا: اجعل حالة التوقف `n <= 0` بدل `n == 0`، حتى تشمل الصفر والأعداد السالبة.
- `undefined` في `(!!!)` **ليس نتيجة صحيحة لقائمة فارغة**؛ هو مكان غير مُنفّذ يؤدي إلى خطأ عند تقييمه. إذا سئلت عن أمان البرنامج، انتبه لهذه الحالة.
</details>

### 2B. Merge — كيف أقرأها دون توتر؟

```text
[2,5,6]     [1,3,4]
قارن 2 و1  → خذ 1
قارن 2 و3  → خذ 2
قارن 5 و3  → خذ 3
قارن 5 و4  → خذ 4
الباقي [5,6] → [1,2,3,4,5,6]
```

> **إشارة الامتحان:** كلمة `sorted` تعني **مرتبة**؛ لا تبدأ بجمع القائمتين ثم ترتيب الناتج، لأن الدكتور يريد تدريبك على **المقارنة والاستدعاء الذاتي**.

---

## 3. دوال القوائم map filter folds

أربع أدوات، كل أداة لها وظيفة:

| الدالة | ماذا تفعل؟ | مثال |
|---|---|---|
| `map f xs` | **غيّر** كل عنصر | `map (+1) [1,2]` = `[2,3]` |
| `filter p xs` | **احتفظ** بعناصر تحقق الشرط | `filter even [1,2,3]` = `[2]` |
| `foldr` | اجمع بالقانون مع الباقي **من اليمين** | `foldr (-) 0 [1,2,3]` = `2` |
| `foldl` | اجمع بنتيجة متراكمة **من اليسار** | `foldl (-) 0 [1,2,3]` = `-6` |

```mermaid
flowchart TD
  A["xs"] --> B{"الهدف"}
  B -->|"تغيير الكل"| M["map"]
  B -->|"اختيار بعض العناصر"| F["filter"]
  B -->|"جمع عدة خطوات في نتيجة"| R["foldr / foldl"]
```

### 3A. تحويل comprehension إلى `map` و`filter`

الدكتور أعطى:

```haskell
[f x | x <- xs, p x]
```

اقرأها: **اختر `x` التي تحقق `p`، ثم طبق `f` على المختار.**

<details>
<summary>✅ افتح حل الدكتور — fun</summary>

```haskell
fun :: Num a => (a -> a) -> (a -> Bool) -> [a] -> [a]
fun f p xs = map f (filter p xs)

-- fun (^2) even [1..20]
-- [4,16,36,64,100,144,196,256,324,400]
```

**مفتاح الحفظ بالفهم:** `filter` أولًا لأنه يختار، و`map` ثانيًا لأنه يحوّل النتيجة.

**معلومة أنواع:** الدكتور كتب `Num a =>` لأن المثال عددي؛ لكن فكرة `map` و`filter` عامة ويمكن كتابة نوع أكثر عمومية. في الاختبار اتبع النوع المطلوب منك.
</details>

### 3B. ماذا يعني fold؟

```haskell
foldr (-) 0 [1,2,3]  -- 1 - (2 - (3 - 0)) = 2
foldl (-) 0 [1,2,3]  -- ((0 - 1) - 2) - 3 = -6
```

**الهدف هنا ليس سرعة الحفظ:** افهم لماذا تغيّر مكان الأقواس.

### 3C. الدكتور طلب `map` و`filter` باستخدام `foldr` و`foldl`

<details>
<summary>✅ افتح الحل الرسمي لـ foldr — الأسهل</summary>

```haskell
map' :: (a -> b) -> [a] -> [b]
map' f xs = foldr (\y ys -> (f y):ys) [] xs

filter' :: (a -> Bool) -> [a] -> [a]
filter' p xs = foldr (\y ys -> if p y then y:ys else ys) [] xs
```

لفهم `\y ys -> ...`:

- `y` = العنصر الحالي.
- `ys` = نتيجة بقية القائمة.
- في `map'`: أضف `f y` أمام النتيجة.
- في `filter'`: إن تحقق `p y` أضف `y`، وإلا اترك النتيجة كما هي.
</details>

<details>
<summary>✅ افتح الحل الرسمي لـ foldl — أصعب، مع تفسيره</summary>

```haskell
map'' :: (a -> b) -> [a] -> [b]
map'' f xs = foldl (\ys y -> ys ++ [(f y)]) [] xs

filter'' :: (a -> Bool) -> [a] -> [a]
filter'' p xs = foldl (\ys y -> if p y then ys . (y:) else ys) id xs []
```

**`map''`:** `ys` هي النتيجة حتى الآن، و`ys ++ [f y]` تضع العنصر الجديد في آخرها. تعمل لكنها غالبًا أبطأ مع قوائم طويلة، لأن `++` تعيد المرور على القائمة اليسرى.

**`filter''`:** هنا `ys` **دالة** تبني القائمة، وليست قائمة! لذلك `ys . (y:)` تعني «جهّز إضافة `y` في المكان الصحيح». نبدأ بالدالة `id`، ثم نضع `[]` في النهاية للحصول على القائمة الفعلية.

**إذا كانت هذه الكتابة ثقيلة:** يمكنك أولًا فهم طريقة أبسط باستخدام `foldl` ثم `reverse`، لكن تذكّر أن **حل الدكتور المعروض هنا مختلف في الصياغة**:

```haskell
filterLEasier p xs =
  reverse (foldl (\acc x -> if p x then x:acc else acc) [] xs)
```
</details>

### 3D. `altMap` — دالتان بالتناوب

```haskell
-- altMap (+10) (+100) [0,1,2,3,4]
-- [10,101,12,103,14]
```

اقرأها: أول عنصر مع `f`، ثاني عنصر مع `g`، ثالث مع `f`، وهكذا.

<details>
<summary>✅ افتح الحل الرسمي — altMap</summary>

```haskell
altMap :: (a -> b) -> (a -> b) -> [a] -> [b]
altMap f g [] = []
altMap f g (x:[]) = f x : []
altMap f g (x:y:xs) = (f x):(g y):(altMap f g xs)
```

الدكتور هنا يأخذ **عنصرين معًا** في كل خطوة: `x` و`y`، ثم يكمل على `xs`.

طريقة أقصر تؤدي الوظيفة نفسها (بديل للتوضيح، **وليست النص الرسمي**):

```haskell
altMap2 f g [] = []
altMap2 f g (x:xs) = f x : altMap2 g f xs
```
</details>

---

## 4. تحدي Church Numerals

هذا الجزء **Harder** في ورقة الدكتور. اقرأ الفكرة أولًا: **العدد هو عدد مرات تطبيق الدالة `f`**.

```haskell
zero  f x = x
one   f x = f x
two   f x = f (f x)
three f x = f (f (f x))

-- three (+1) 10 = 13
```

```mermaid
flowchart LR
  A["x"] --> B["f"]
  B --> C["f"]
  C --> D["f"]
  D --> E["three f x"]
```

<details>
<summary>✅ افتح حل الدكتور — Church addition & multiplication</summary>

```haskell
addChurch :: ((a -> a) -> (a -> a)) ->
             ((a -> a) -> (a -> a)) ->
             ((a -> a) -> (a -> a))
addChurch m n f x = m f (n f x)

mulChurch :: ((a -> a) -> (a -> a)) ->
             ((a -> a) -> (a -> a)) ->
             ((a -> a) -> (a -> a))
mulChurch m n f = m (n f)

-- addChurch two three (+1) 0 = 5
-- mulChurch two three (+1) 0 = 6
```

- الجمع: طبق `n` مرات، ثم `m` مرات.
- الضرب: كرّر «تطبيق `n` مرات» عدد `m` مرات.

**اقرأ الرموز خطوة خطوة:** `(a -> a)` دالة تحول قيمة من نوع `a` إلى النوع نفسه؛ لذا يمكن تشغيلها مرة ثم مرة أخرى.
</details>

---

## 5. concat والأداء

**المطلوب:** من قائمة قوائم إلى قائمة واحدة.

```text
[[1,2],[3],[4,5]]  →  [1,2,3,4,5]
```

الدكتور يريد **أربع طرق لنفس الناتج**:

```mermaid
flowchart TD
  A["concat : [[a]] -> [a]"] --> B["concat1: Comprehension"]
  A --> C["concat2: Recursion"]
  A --> D["concat3: foldr"]
  A --> E["concat4: foldl"]
  B --> F["نفس العناصر، نفس الترتيب"]
  C --> F
  D --> F
  E --> F
```

<details>
<summary>✅ افتح الحلول الأربعة الرسمية</summary>

```haskell
concat1 :: [[a]] -> [a]
concat1 xss = [x | xs <- xss, x <- xs]

concat2 :: [[a]] -> [a]
concat2 [] = []
concat2 (xs:xss) = xs ++ concat2 xss

concat3 :: [[a]] -> [a]
concat3 xss = foldr (++) [] xss

concat4 :: [[a]] -> [a]
concat4 xss = foldl (++) [] xss
```

**المعنى بالعربي:**

- `concat1`: خذ قائمة صغيرة من الكبيرة، ثم خذ كل عنصر منها.
- `concat2`: الصق أول قائمة مع نتيجة بقية القوائم.
- `concat3`: دمج باستخدام `foldr`.
- `concat4`: دمج باستخدام `foldl`.

كلها تعمل مع `[]`، وترجع `[]`.
</details>

### ماذا يقصد بسؤال الكفاءة؟

**الفكرة الأساسية:** `left ++ right` يحتاج المرور على **القائمة اليسرى**. لذلك إذا كانت اليسرى تكبر في كل خطوة، يزداد الوقت.

| الطريقة | عند قوائم طويلة | السبب المختصر |
|---|---|---|
| `concat1` | عادةً خطية | العناصر تُنتج مرة واحدة |
| `concat2` | عادةً خطية | لا يعيد المرور على ناتج طويل متراكم |
| `concat3` | عادةً خطية | `foldr (++) []` مناسب لضم القوائم |
| `concat4` | قد تكون **تربيعية** بالنسبة لعدد العناصر | `foldl (++) []` يعيد نسخ النتيجة المتزايدة |

> **الدقة:** المقارنة أعلاه على قوائم منتهية ومن نمط الاختبارات؛ وأرقام الأداء الفعلية تتأثر بأطوال القوائم والتنفيذ. لا تحفظ زمنًا بالثواني.

<details>
<summary>✅ افتح اختبارات الدكتور — GHCi</summary>

```haskell
list = [[2,3,4],[5,6,7],[8,9,10]]
concat1_test = concat1 list == concat list
concat2_test = concat2 list == concat list
concat3_test = concat3 list == concat list
concat4_test = concat4 list == concat list

-- حالة الفراغ (تجربة إضافية مهمة)
concat1 ([] :: [[Int]]) == ([] :: [Int])
concat2 ([] :: [[Int]]) == ([] :: [Int])
concat3 ([] :: [[Int]]) == ([] :: [Int])
concat4 ([] :: [[Int]]) == ([] :: [Int])

-- في سطر أوامر GHCi (وليس داخل ملف .hs):
:set +s

biglist = replicate 1000 [1..1000]
concat1_test2 = concat1 biglist == concat biglist
concat2_test2 = concat2 biglist == concat biglist
concat3_test2 = concat3 biglist == concat biglist
concat4_test2 = concat4 biglist == concat biglist

nlist n = replicate n [1..n]
concat1_test3 n = concat1 (nlist n) == concat (nlist n)
concat2_test3 n = concat2 (nlist n) == concat (nlist n)
concat3_test3 n = concat3 (nlist n) == concat (nlist n)
concat4_test3 n = concat4 (nlist n) == concat (nlist n)
```

**كيف تختبر؟** شغّل مثلًا `concat3_test3 20` ثم `concat3_test3 40`، وراقب الزمن والذاكرة مع `:set +s`؛ جرّب `concat4_test3` بالقيم نفسها. كبر الأعداد تدريجيًا فقط.
</details>

---

## 🪄 Mini Reference — افتحه قبل حل أي سؤال

| إذا قال الدكتور… | القالب الذي تبدأ منه |
|---|---|
| «list comprehension» | `[result | x <- xs, test x]` |
| «3 numbers» | ثلاثة مولدات `a <-`, `b <-`, `c <-` |
| «proper divisors» | ``[d | d <- [1..n-1], n `mod` d == 0]`` |
| «dot product» | `sum [a*b | (a,b) <- zip xs ys]` |
| «recursion» | حالة توقف `[]` ثم `(x:xs)` |
| «merge sorted lists» | افحص أول عنصر من **كل** قائمة، وخذ الأصغر |
| «map/filter» | `map f (filter p xs)` إذا أردت *اختيار ثم تحويل* |
| «foldr» | `foldr (\x acc -> ...) initial xs` |
| «foldl» | `foldl (\acc x -> ...) initial xs` |
| «alternately» | خذ عنصرين في كل خطوة أو بدّل الدالتين |
| «concat in 4 ways» | comprehension / recursion / foldr / foldl |
| «complexity» | اسأل: هل `++` تعيد المرور على قائمة يسارية تكبر؟ |

### مراجعة خفيفة قبل الاختبار — بدون ضغط

تأكد فقط أنك تستطيع **قراءة** السطور التالية:

```haskell
[x*x | x <- [1..4], odd x]     -- [1,9]
map (+1) [1,2,3]               -- [2,3,4]
filter even [1..5]              -- [2,4]
merge [1,4] [2,3]              -- [1,2,3,4]
concat [[1],[2,3]]             -- [1,2,3]
```

**ثم إذا أردت اختبار قدرتك على الكتابة:** أغلق الحل واكتب `and'`, `dotProd`, `concat1` بنفسك. إذا تعثرت، افتح حل **واحد** وراجع لماذا كُتب، بدل حفظه كاملًا.

---

**إلى هنا انتهت ورقة Week 4.** القسم التالي يشرح عرض الدكتور نفسه `Monads I — Maybe and State` من بدايته إلى نهايته؛ لم تعد بحاجة إلى فتح `lecture4.pdf` لمراجعة محتواه. 🌿


---

## 6. محاضرة الدكتور الأصلية — Monads I

<details open>
<summary><strong>🌱 الفكرة الكبرى في 20 ثانية — اقرأ هذا أولًا</strong></summary>

المحاضرة كلها تجيب عن سؤال واحد: **كيف نكتب برنامجًا قد يفشل، أو يحتاج عدّادًا يتغير، من دون أن نكرر نفس الكود المزعج؟**

| الكلمة الجديدة | معناها بالعربي | مثال سهل |
|---|---|---|
| `Pure` | نفس المدخلات تعطي نفس المخرجات، بلا تغيير خارجي | `double 3 = 6` دائمًا |
| `Effect` | شيء إضافي للحساب، كاحتمال الفشل أو تغيّر عدّاد | القسمة على صفر |
| `Maybe a` | يمكن أن نحصل على قيمة من نوع `a` أو لا شيء | `Just 5` / `Nothing` |
| `Monad` | طريقة منتظمة لربط حسابات فيها أثر مثل الفشل أو الحالة | `>>=` و`return` |
| `State s a` | حساب يعطي قيمة `a` ويحمل معه حالة من نوع `s` | عدّاد يبدأ من صفر |

```mermaid
flowchart TD
  A["دالة في Haskell"] --> B{"ما المشكلة؟"}
  B -->|"يمكن تفشل"| C["Maybe"]
  B -->|"تحتاج عداد يتغير"| D["State"]
  C --> E["Monad: return و >>= "]
  D --> E
  E --> F["do: ترتيب الخطوات بكتابة واضحة"]
```

**كيف تختار؟** `safeDiv` للقسمة الآمنة ⇒ `Maybe`. ترقيم عقد شجرة ⇒ `State`. ولا يشترط أن تفهم اسم «Monad» قبل أن تفهم المثالين.

</details>

<details>
<summary><strong>6A. البداية: لماذا نحتاج `Maybe`؟</strong></summary>


**المدخل والمخرج:**

```haskell
plus1 :: Int -> Int
plus1 x = x + 1
```

اقرأ `Int -> Int`: تأخذ عددًا صحيحًا، وتُرجع عددًا صحيحًا. لكن بعض الحسابات قد **تفشل**، مثل `10 div 0`. لذلك نغيّر *نوع النتيجة* حتى يظهر احتمال الفشل:

```haskell
safeDiv :: Int -> Int -> Maybe Int
safeDiv _ 0 = Nothing
safeDiv x y = Just (x `div` y)

-- safeDiv 10 2 == Just 5
-- safeDiv 10 0 == Nothing
```

- `Just 5`: نجح الحساب والنتيجة `5`.
- `Nothing`: لم توجد نتيجة لأن المقسوم عليه صفر.
- `_`: لا يهمنا المدخل الأول في حالة القسمة على صفر.
- `` `div` ``: قسمة صحيحة؛ `7 div 2` تعطي `3`.

**فهم مهم من المحاضرة:** الدالة العادية `a -> b` صارت `a -> M b`؛ الحرف `M` *ليس اسم نوع معيّن*، بل مكان لشيء مثل `Maybe` أو `State s`.

#### `Type` أم `Type constructor`؟

| الشكل | هل هو نوع مكتمل؟ | السبب |
|---|---|---|
| `Int` / `Bool` | نعم | يصف قيمًا مباشرة |
| `[Int]` | نعم | قائمة من أعداد |
| `Maybe Int` | نعم | عدد قد يوجد أو لا |
| `Maybe` وحدها | **لا** | لازم نقول: Maybe *ماذا*؟ |
| `State Int Bool` | نعم | حساب قيمته Bool وحالته Int |

```haskell
-- أوامر داخل GHCi لمعرفة شكل النوع:
:kind Int            -- Int :: Type
:kind Maybe          -- Maybe :: Type -> Type
:kind Maybe Int      -- Maybe Int :: Type
:kind Either String  -- Either String :: Type -> Type
```

*في سلايدات الدكتور ستشاهد `*` بدل `Type`؛ المقصود واحد في هذا السياق.*

</details>

<details>
<summary><strong>6B. الآلة الحاسبة: `data Expr` والاستدعاء الذاتي</strong></summary>


الدكتور بنى آلة حاسبة من «تعابير»؛ ليس مطلوبًا أن تفهم شجرة معقدة. **كل تعبير إما رقم أو عملية بين تعبيرين**:

```haskell
data Expr = Val Int
          | Add Expr Expr
          | Sub Expr Expr
          | Mul Expr Expr
          | Div Expr Expr
          deriving Show

ex1 = Mul (Add (Val 1) (Val 2)) (Val 3)  -- (1+2)*3
ex2 = Div (Val 10) (Sub (Val 5) (Val 5)) -- 10/(5-5)
```

كيف أقرأ `Add (Val 1) (Val 2)`؟ **اجمع 1 و2**. ودالة `eval` تحسب الناتج بالنزول داخل التعبيرات:

<details>
<summary>🧩 كود المحاضرة: الآلة الحاسبة البسيطة ولماذا تتعطل</summary>

```haskell
eval :: Expr -> Int
eval (Val n)     = n
eval (Add e1 e2) = eval e1 + eval e2
eval (Sub e1 e2) = eval e1 - eval e2
eval (Mul e1 e2) = eval e1 * eval e2
eval (Div e1 e2) = eval e1 `div` eval e2

-- eval ex1 ==> 9
-- eval ex2 ==> Exception: divide by zero
```

**السبب:** في `Div` نحاول قسمة 10 على `(5-5)=0`، والدالة ترجع `Int` فقط؛ لا يوجد مكان منطقي لتعبّر عن الفشل.
</details>

</details>

<details>
<summary><strong>6C. كيف ينتقل الفشل من خطوة إلى التي بعدها؟</strong></summary>


إذا كانت دالة صغيرة قد تفشل، فالدالة الكبيرة **قد تفشل أيضًا**:

```haskell
evalMaybe :: Expr -> Maybe Int
```

```mermaid
flowchart LR
  A["احسب الجزء الأول"] --> B{"Just أم Nothing؟"}
  B -->|Nothing| X["أرجع Nothing فورًا"]
  B -->|Just x| C["احسب الجزء الثاني"]
  C --> D{"Just أم Nothing؟"}
  D -->|Nothing| X
  D -->|Just y| E["اكمل باستخدام x و y"]
```

<details>
<summary>🧩 كود الدكتور: التعامل مع الفشل يدويًا باستخدام case</summary>

```haskell
evalMaybe :: Expr -> Maybe Int
evalMaybe (Val n) = Just n
evalMaybe (Add e1 e2) =
  case evalMaybe e1 of
    Nothing -> Nothing
    Just x  -> case evalMaybe e2 of
      Nothing -> Nothing
      Just y  -> Just (x + y)
```

**اقرأها في جملتين:** إذا فشل الطرف الأول أتوقف. إذا نجح، أختبر الطرف الثاني؛ إذا نجح أيضًا أجمع. لا تحتاج حفظ المسافات الآن؛ الأهم شكل الحالتين `Nothing` و`Just`.

*المحاضرة تكرّر النمط نفسه مع `Sub` و`Mul` و`Div`، ولذلك بحث الدكتور عن طريقة أقصر.*
</details>

</details>

<details>
<summary><strong>6D. الخطوة التي صنعت الـMonad: `andThen` ثم `>>=`</strong></summary>


لاحظ أن فحص `Nothing` و`Just` يتكرر. الدكتور جمعه في دالة واحدة:

```haskell
andThen :: Maybe a -> (a -> Maybe b) -> Maybe b
andThen Nothing  _ = Nothing
andThen (Just x) k = k x
```

**فكها كلمة كلمة:** `andThen` تأخذ نتيجة ربما فشلت؛ إن كانت `Nothing` توقف، وإن كانت `Just x` أعطِ القيمة `x` للخطوة التالية `k`.

```haskell
-- Just 3 `andThen` (\x -> Just (x+1)) = Just 4
-- Nothing `andThen` (\x -> Just (x+1)) = Nothing
-- Just 3 `andThen` (\x -> safeDiv 10 (x-3)) = Nothing
```

- `\x -> ...` تُقرأ: «خذ `x` واعمل به كذا»؛ هذه **Lambda**.
- الرمز `` `andThen` `` يسمح بكتابة الدالة بين المدخلات.

**الاسم القياسي للفكرة:** `>>=` ويُنطق *bind*. ومعه `return` توجد واجهة `Monad` التي شرحها الأستاذ:

```haskell
-- مخطط للتوضيح، وليس كودًا تعيد تعريفه في GHCi:
class Monad m where
  return :: a -> m a
  (>>=)  :: m a -> (a -> m b) -> m b
```

*هذا رسم تعليمي يطابق الفكرة في السلايدات. في GHC الحديث يوجد أيضًا اشتراط `Applicative`؛ لذلك لا تعِد كتابة هذا الـclass القياسي.*

بالنسبة إلى `Maybe` **التطبيق المضمّن في Haskell يقوم بالفكرة التالية**:

```haskell
-- سلوك موجود مسبقًا؛ لا تعِد تعريف instance Monad Maybe:
-- return x       = Just x
-- Nothing >>= _  = Nothing
-- Just x >>= k   = k x
```

</details>

<details>
<summary><strong>6E. `do` — نفس الخطوات، لكن مقروءة</strong></summary>


بدل كتابة `>>=` و`\x ->` مرات عديدة، نستخدم `do`:

```haskell
-- هذا الشكل:
safeSum a b = do
  x <- Just a
  y <- Just b
  return (x + y)
```

**مهم:** `x <- ...` داخل `do` **ليس تعيين متغير قابل للتغيير**؛ هو استخراج نتيجة حساب وربطها باسم.

<details>
<summary>✅ مثال الدكتور كاملًا: evalM باستخدام Maybe و do</summary>

انسخ `data Expr` و`ex1` و`ex2` من 6B أولًا، ثم:

```haskell
evalM :: Expr -> Maybe Int
evalM (Val n) = return n

evalM (Add e1 e2) = do
  x <- evalM e1
  y <- evalM e2
  return (x + y)

evalM (Sub e1 e2) = do
  x <- evalM e1
  y <- evalM e2
  return (x - y)

evalM (Mul e1 e2) = do
  x <- evalM e1
  y <- evalM e2
  return (x * y)

evalM (Div e1 e2) = do
  x <- evalM e1
  y <- evalM e2
  safeDiv x y

-- evalM ex1 ==> Just 9
-- evalM ex2 ==> Nothing
```

**لاحظ آخر سطر:** في `Div` لا نكتب `return (safeDiv x y)`؛ لأن `safeDiv` ترجع `Maybe Int` أصلًا. إذا أضفنا `return` قد يصبح لدينا `Maybe (Maybe Int)`، وهذا غير مطلوب هنا.

**ماذا يحدث إذا فشلت خطوة؟** باقي الأسطر في `do` لا تُنفّذ في Monad `Maybe`؛ لذلك ترجع `Nothing` تلقائيًا.
</details>

</details>

<details>
<summary><strong>6F. `State`: عندما تحتاج عدادًا أثناء حل المسألة</strong></summary>


الآن نغيّر المشكلة: لا يوجد فشل؛ بل نريد **ترقيم عقد شجرة**، ونمرّر الرقم التالي من عقدة إلى أخرى.

```haskell
data BT a = Empty | Fork a (BT a) (BT a)
  deriving Show

tree = Fork 'a'
         (Fork 'b' Empty Empty)
         (Fork 'c' (Fork 'd' Empty Empty) Empty)
```

هذه شجرة حروف. الدكتور يريد زيارة **العقدة، ثم اليسار، ثم اليمين**، وكتابة `0,1,2,3` عليها:

```text
قبل:      a                 بعد:        (0,a)
          / \                          /     \
         b   c                       (1,b)  (2,c)
            /                               /
           d                             (3,d)
```

**المشكلة:** عندما ننتهي من اليسار، يجب أن يعرف اليمين أين توقف العدّاد.

<details>
<summary>🧩 طريقة المحاضرة الأولى: تمرير الرقم يدويًا</summary>

```haskell
labelFrom :: BT a -> Int -> (BT (Int,a), Int)
labelFrom Empty n = (Empty, n)
labelFrom (Fork x l r) n = (Fork (n,x) l' r', n2)
  where
    (l', n1) = labelFrom l (n + 1)
    (r', n2) = labelFrom r n1

label :: BT a -> BT (Int,a)
label t = fst (labelFrom t 0)
```

اقرأها ببساطة: `n` رقمي الحالي. أحجز `n` للعقدة، أمرّر `n+1` إلى اليسار، ثم أمرّر `n1` (الرقم بعد انتهاء اليسار) إلى اليمين. `fst` تأخذ الشجرة فقط من الزوج `(tree, finalCounter)`.
</details>

</details>

<details>
<summary><strong>6G. المعنى الحقيقي لـ `State s a`</strong></summary>


`State` ليست متغيرًا سحريًا يتغير في الخلفية. في شرح الدكتور هي **دالة تأخذ الحالة الحالية وترجع زوجًا**: (النتيجة، الحالة الجديدة).

```haskell
-- الشكل الرياضي الذي عرضه الدكتور:
newtype State s a = State (s -> (a, s))
runState :: State s a -> s -> (a, s)
runState (State f) = f
```

- `s`: نوع الحالة، مثل `Int` للعداد أو `Bool` لعلامة نعم/لا.
- `a`: نوع النتيجة المطلوبة.
- `State Int Int`: حساب نتيجته عدد وحالته عدد.
- `State Int (BT (Int,a))`: حساب نتيجته شجرة مُرقّمة ويحمل عدّادًا.

```mermaid
flowchart LR
  S["الحالة الحالية s"] --> M["حساب State"]
  M --> A["النتيجة a"]
  M --> N["الحالة الجديدة s' "]
  N --> K["الحساب التالي"]
```

**تنبيه تقني:** تعريف `newtype State` هنا لشرح الفكرة، مثل السلايدات. لا يكفي وحده لتشغيل `do` في GHC الحديث؛ يوجد ملف كامل قابل للتجربة في القسم 6I دون الحاجة إلى أية مكتبة إضافية.

</details>

<details>
<summary><strong>6H. الأدوات الثلاث: `get` و`put` و`fresh`</strong></summary>


| الدالة | معناها | على حالة ابتدائية 5 |
|---|---|---|
| `get` | اقرأ الحالة دون تغييرها | `(5,5)` |
| `put 7` | غيّر الحالة إلى 7 وأرجع `()` | `((),7)` |
| `fresh` | أعطِ الرقم الحالي ثم زد العدّاد واحدًا | `(5,6)` |

كود المحاضرة:

```haskell
get :: State s s
get = State (\s -> (s, s))

put :: s -> State s ()
put s' = State (\_ -> ((), s'))

fresh :: State Int Int
fresh = do
  n <- get
  put (n + 1)
  return n
```

**`()`** هنا تعني «لا توجد قيمة مهمة نرجعها؛ يهمّنا تغيير الحالة»؛ ليست `Nothing`.

<details>
<summary>✅ حل المحاضرة الأخير: ترقيم الشجرة باستخدام State</summary>

```haskell
labelM :: BT a -> State Int (BT (Int,a))
labelM Empty = return Empty
labelM (Fork x l r) = do
  n  <- fresh
  l' <- labelM l
  r' <- labelM r
  return (Fork (n,x) l' r')

labelState :: BT a -> BT (Int,a)
labelState t = fst (runState (labelM t) 0)

-- runState (labelM tree) 0
-- (Fork (0,'a') (Fork (1,'b') Empty Empty)
--      (Fork (2,'c') (Fork (3,'d') Empty Empty) Empty),4)
```

**الأربع خطوات في `Fork`:** احجز رقمًا باستخدام `fresh`، رقّم اليسار، رقّم اليمين، ثم كوّن العقدة الجديدة. **النتيجة النهائية `4`** هي العداد بعد ترقيم أربع عقد.
</details>

</details>

<details>
<summary><strong>6I. تطبيق GHCi كامل بلا مكتبات خارجية (افتحه فقط عند التجربة)</strong></summary>


<details>
<summary>▶️ ملف Haskell واحد تشغّله بنفسك لتتأكد من State</summary>

هذا مثال **تنفيذي إضافي مني** كي تعمل أمثلة المحاضرة على GHC الحديث. فيه `Functor` و`Applicative` لأن `Monad` تعتمد عليهما في النسخ الحديثة؛ الأستاذ ركّز في المحاضرة على فكرتي `return` و`>>=`.

انسخه إلى ملف `Lecture4_State_Practice.hs` لو رغبت، أو اكتفِ بفهم 6F–6H للمراجعة:

```haskell
newtype State s a = State (s -> (a,s))

runState :: State s a -> s -> (a,s)
runState (State f) = f

instance Functor (State s) where
  fmap f (State m) = State (\s ->
    let (x,s1) = m s in (f x,s1))

instance Applicative (State s) where
  pure x = State (\s -> (x,s))
  State mf <*> State mx = State (\s ->
    let (f,s1) = mf s
        (x,s2) = mx s1
    in (f x,s2))

instance Monad (State s) where
  State m >>= k = State (\s ->
    let (x,s1) = m s
    in runState (k x) s1)

get :: State s s
get = State (\s -> (s,s))

put :: s -> State s ()
put new = State (\_ -> ((),new))

fresh :: State Int Int
fresh = do
  n <- get
  put (n+1)
  return n

data BT a = Empty | Fork a (BT a) (BT a)
  deriving Show

tree :: BT Char
tree = Fork 'a' (Fork 'b' Empty Empty)
                (Fork 'c' (Fork 'd' Empty Empty) Empty)

labelM :: BT a -> State Int (BT (Int,a))
labelM Empty = return Empty
labelM (Fork x l r) = do
  n <- fresh
  left <- labelM l
  right <- labelM r
  return (Fork (n,x) left right)

-- تجربة في ghci بعد :load Lecture4_State_Practice.hs
-- runState get (5::Int)    ==> (5,5)
-- runState (put 7) (5::Int) ==> ((),7)
-- runState fresh 5         ==> (5,6)
-- runState (labelM tree) 0 ==> (tree with numbered nodes,4)
```

**لماذا `newtype`؟** في المحاضرة: لأنه نوع جديد يستقبل الحالة ويرجع (قيمة، حالة)، ويمكن إعطاؤه instances. ووجود `State` في `do` لا يغيّر قواعد `do`؛ الذي يتغيّر هو معنى `>>=` عند التنفيذ.
</details>

</details>

<details>
<summary><strong>6J. آخر السلايدات: `Either` وقوانين Monad</strong></summary>


هذا الجزء ظهر تحت **If there’s time** في الملف المرفق؛ مهم للتمييز بين الأنواع، لكن ابدأ بـ`Maybe` و`State` أولًا.

| الاسم | نجاح | فشل |
|---|---|---|
| `Maybe Int` | `Just 5` | `Nothing` بلا سبب مفصّل |
| `Either String Int` | `Right 5` | `Left "error message"` مع سبب |

```haskell
safeDivE :: Int -> Int -> Either String Int
safeDivE x 0 = Left ("tried to divide " ++ show x ++ " by zero")
safeDivE x y = Right (x `div` y)

-- safeDivE 10 0 = Left "tried to divide 10 by zero"
```

**قوانين Monad الثلاثة** كما في السلايدات (خريطة علاقات، لا تحفظ الشرح قبل فهم `>>=`):

```haskell
return x >>= k   = k x
m >>= return     = m
(m >>= k) >>= h  = m >>= (\x -> k x >>= h)
```

يعني `return` لا يضيف عملًا، وتجميع سلسلة الخطوات بطريقة مختلفة لا يغيّر المعنى إذا كانت قوانين Monad متحققة. **هذه معادلات للقوانين، وليست تعريفات تضعها في ملف Haskell للتنفيذ.**

---

</details>

## 7. إذا جاء السؤال بهذا الشكل في الفاينل، كيف تبدأ؟

هذا القسم **تطبيقات تدريبية إضافية**؛ ليس نصًّا من عرض المحاضرة. أسئلة `State` على الأشجار ظهرت في ورقتي امتحان 2026 اللتين أرسلتَهما سابقًا.

| إذا كتب الدكتور… | أول ما تفكر فيه | أول خطوة في الحل |
|---|---|---|
| `may fail` / `divide by zero` | `Maybe` | حدّد `Nothing` و`Just` |
| `evaluate expression Expr` | `data` مع recursion | حالة `Val` ثم حالات العمليات |
| `using do notation` | ربط حسابات Monad | `x <- ...` ثم `return ...` |
| `State Int` + `count` | النتيجة + عدّاد | `get` ثم `put (n+1)` |
| `State Bool` + `occurred` | النتيجة + هل حدث شيء؟ | `put True` عند وقوع الحدث |
| `label a tree` | زيارة العقدة ثم الفروع | `fresh`، ثم اليسار، ثم اليمين |
| `prune a tree` | حذف عقد تحقق شرطًا معينًا | افحص العقدة قبل زيارة فروعها |

<details>
<summary>🧪 نموذج تدريبي صغير: شجرة مع عدّاد حذف (نمط امتحان، لا نصّ محاضرة)</summary>

إذا كان كود `State` في 6I متوفرًا، أضف هذا المثال تحتَه (نوع `Bin` مختلف عن `BT` عمدًا، مثل ورقة الامتحان):

```haskell
data Bin a = Lf | Nd a (Bin a) (Bin a)
  deriving Show

countPrunes :: Bin a -> (a -> Bool) -> State Int (Bin a)
countPrunes Lf _ = return Lf
countPrunes (Nd x l r) p
  | not (p x) = do
      n <- get
      put (n+1)
      return Lf
  | otherwise = do
      l' <- countPrunes l p
      r' <- countPrunes r p
      return (Nd x l' r')

smallTree :: Bin Int
smallTree = Nd 2 (Nd 9 Lf Lf) (Nd 3 Lf Lf)

-- نحتفظ بالأعداد الأصغر من 5:
-- runState (countPrunes smallTree (<5)) 0
-- (Nd 2 Lf (Nd 3 Lf Lf),1)
```

لماذا نبدأ بفحص `p x`؟ لأن حذف العقدة يعني أيضًا حذف كل الفروع تحتها؛ لا نعدّ هذه الفروع عقدًا محذوفة مستقلّة في هذا التفسير.
</details>

### 🪄 Mini Reference — خاص بمحاضرة `Maybe` و`State`

| أحتاج… | أستخدم… | النتيجة |
|---|---|---|
| تمثيل فشل | `Maybe a` | `Just x` أو `Nothing` |
| تفصيل سبب الفشل | `Either String a` | `Right x` أو `Left msg` |
| حساب على `Maybe` | `m >>= k` | يتوقف عند `Nothing` |
| خطوات واضحة | `do` | نفس تسلسل `>>=` |
| تحويل قيمة عادية لحساب | `return x` | يحافظ على معنى القيمة |
| قراءة الحالة | `get` | القيمة الحالية دون تغيير |
| تعديل الحالة | `put new` | الحالة الجديدة |
| تشغيل حساب State | `runState computation initial` | `(result, finalState)` |
| عداد يعطي الرقم ثم يزيد | `fresh` | النتيجة القديمة وحالة +1 |

### مراجعة أخيرة هادئة 🌿

إذا استطعت شرح هذه **الأسطر الأربعة بكلماتك**، أنت تفهم قلب المحاضرة:

```haskell
safeDiv 10 0         -- Nothing
safeDiv 10 2         -- Just 5
runState fresh 5     -- (5,6)
runState (labelM tree) 0 -- شجرة مُرقّمة مع عدّاد نهائي = 4
```

**قفلنا الآن محتوى ملف `lecture4.pdf` في هذه الصفحة، مع ورقة التمارين وحلولها.** إذا جاؤوك بأسئلة جديدة في الفاينل، استخدم القوالب للفهم والبدء، لا للحفظ الأعمى. وهذا المرجع يغطي *المصادر المقدّمة* من Week 4، وليس ضمانًا لما لم يصدر بعد من محاضرات. ❤️
