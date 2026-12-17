# Source Files — সোর্স ফাইল সংগ্রহ

এই repository-তে বিভিন্ন site/app-এর **source file** (প্রশ্নপত্র, বই, টেস্ট পেপার ইত্যাদি)
site অনুযায়ী আলাদা folder-এ সাজিয়ে রাখা হয়। প্রতিটা top-level folder একটা site-এর,
আর ওই site-এর ভবিষ্যতের সব source ওই folder-এর ভিতরেই যাবে।

এখানকার file গুলো শুধু **কাজের source / reference** — এগুলো কোনো site-এর সঙ্গে
deploy হয় না (Cloudflare/Vercel-এ যায় না), আর ছাত্রদের সরাসরি download-ও দেওয়া হয় না।
ছাত্রদের জন্য PDF আলাদা করে তৈরি করা হয় (নিচে "Watermark নিয়ে সতর্কতা" দেখো)।

**শেষ হালনাগাদ:** ১৭ ডিসেম্বর ২০২৬
**মোট সংগ্রহ:** ৬০১টি PDF file (৪২৮টি প্রশ্নপত্র + বইয়ের ১৭৩টি file; ১২৫টি বইয়ের মধ্যে ৩৪টি বড় বই part-এ ভাগ করা), প্রায় ৪.১ GB

| Collection | কী আছে | PDF | আকার |
|---|---|---:|---:|
| `bangalakotha.com/class-10/pyq/` | মাধ্যমিক (Class 10) বিগত বছরের প্রশ্ন, 2015–2026 | 216 | ~365 MB |
| `bangalakotha.com/higher-secondary/mukta-vidyalaya/pyq/` | মুক্ত বিদ্যালয় উচ্চমাধ্যমিক প্রশ্ন (WBCROS) | 103 | ~208 MB |
| `bangalakotha.com/secondary/mukta-vidyalaya/pyq/` | মুক্ত বিদ্যালয় মাধ্যমিক প্রশ্ন (WBCROS) | 109 | ~263 MB |
| `bangalakotha.com/books/` | wbbsebooks.com থেকে বই (WBBSE 66টা + NCERT Class 5-এর 59টা chapter; 34টা বড় বই 82টা part-এ) | 173 | ~3.26 GB |
| **মোট (push হওয়া)** | | **601** | **~4.1 GB** |

---

## পুরো Folder Structure

```
sourcefiles/
├── README.md                                  ← এই file (পুরো archive-এর মানচিত্র)
└── bangalakotha.com/                          ← বাংলাকথা site-এর সব source
    │
    ├── class-10/                              ← মাধ্যমিক (WBBSE Class 10)
    │   └── pyq/                               ← বিগত বছরের প্রশ্ন (PYQ)
    │       ├── README.md                      ← এই collection-এর নিজের বিবরণ
    │       ├── index.json                     ← 216টা file-এর পুরো তালিকা + metadata
    │       ├── 2015/<subject>/                ← 7টা PDF (7 বিষয়)
    │       ├── 2016/<subject>/                ← 6টা PDF (geography নেই, নিচে দেখো)
    │       ├── 2017/<subject>/                ← 14টা PDF
    │       ├── 2018/<subject>/                ← 14টা PDF
    │       ├── 2019/<subject>/                ← 14টা PDF
    │       ├── 2020/<subject>/                ← 21টা PDF
    │       │   (2021 নেই — ওই বছর মাধ্যমিক হয়নি)
    │       ├── 2022/<subject>/                ← 21টা PDF
    │       ├── 2023/<subject>/                ← 21টা PDF
    │       ├── 2024/<subject>/                ← 22টা PDF
    │       ├── 2025/<subject>/                ← 34টা PDF
    │       ├── 2026/<subject>/                ← 34টা PDF
    │       └── 2017-2026/<subject>/           ← 8টা bundle PDF (বহু বছরের সংকলন)
    │
    ├── higher-secondary/                      ← উচ্চমাধ্যমিক
    │   └── mukta-vidyalaya/                   ← মুক্ত বিদ্যালয় (WBCROS)
    │       ├── README.md
    │       ├── index.json                     ← 103টা file-এর তালিকা + metadata
    │       └── pyq/
    │           ├── aug-2023-old/<subject>/    ← 19টা PDF (পুরনো syllabus)
    │           ├── aug-2023-new/<subject>/    ← 24টা PDF (নতুন syllabus)
    │           ├── aug-2024-new/<subject>/    ← 35টা PDF
    │           └── aug-2025-new/<subject>/    ← 25টা PDF
    │
    └── secondary/                             ← মাধ্যমিক স্তর (মুক্ত বিদ্যালয়)
        └── mukta-vidyalaya/                   ← মুক্ত বিদ্যালয় (WBCROS)
            ├── README.md
            ├── index.json                     ← 109টা file-এর তালিকা + metadata
            └── pyq/
                ├── dec-2023-no-exam/<subject>/  ← 3টা PDF
                ├── dec-2023-all/<subject>/      ← 11টা PDF
                ├── dec-2024-old/<subject>/      ← 11টা PDF
                ├── dec-2024-new/<subject>/      ← 11টা PDF
                ├── dec-2025-new/<subject>/      ← 28টা PDF
                ├── jun-2023-new/<subject>/      ← 13টা PDF
                ├── jun-2024-new/<subject>/      ← 18টা PDF
                └── jun-2026-new/<subject>/      ← 14টা PDF
```

প্রতিটা `<subject>` folder-এর ভিতরে ওই সাল/session-এর ওই বিষয়ের PDF গুলো থাকে।

---

## Collection ১: মাধ্যমিক PYQ — `bangalakotha.com/class-10/pyq/`

WBBSE মাধ্যমিকের বিগত বছরের প্রশ্নপত্র। **216টা PDF, ~365 MB।**
তিনটা website থেকে collect করা:

| Source website | কয়টা PDF | কোন সাল |
|---|---:|---|
| [kolom.in](https://www.kolom.in/2024/11/wb-madhyamik-previous-year-question.html) | 45 | 2020, 2022–2026 |
| [madhyamikquestionpapers.com](https://madhyamikquestionpapers.com) | 95 | 2017–2026 (official + version scan + bundle) |
| [sciencetips.in](https://www.sciencetips.in/question-paper/madhyamik-question-paper/) | 76 | 2015–2026 |

সাল অনুযায়ী হিসাব (প্রতি সালে 7 বিষয়: bengali, english, mathematics,
physical-science, life-science, history, geography; কোনো সালে একই বিষয়ের
একাধিক scan থাকায় সংখ্যা বেশি):

| সাল | PDF | মন্তব্য |
|---|---:|---|
| 2015 | 7 | sciencetips থেকে |
| 2016 | 6 | geography নেই — sciencetips-এর link ভাঙা (404) |
| 2017 | 14 | official 7 + sciencetips 7 |
| 2018 | 14 | official 7 + sciencetips 7 |
| 2019 | 14 | official 7 + sciencetips 7 |
| 2020 | 21 | kolom 7 + official 7 + sciencetips 7 |
| 2021 | 0 | ওই বছর মাধ্যমিক পরীক্ষা হয়নি |
| 2022 | 21 | kolom 7 + official 7 + sciencetips 7 |
| 2023 | 21 | kolom 7 + official 7 + sciencetips 7 |
| 2024 | 22 | 21 + all-subjects combined 1 |
| 2025 | 34 | kolom, official, sciencetips, Bengali/English version scan, combined |
| 2026 | 34 | kolom, official, sciencetips, Bengali/English version scan, combined |
| 2017-2026 | 8 | bundle — 7 বিষয়ের বহু-বছরের সংকলন + 1টা all-subjects |

বিষয় অনুযায়ী মোট: bengali 28, english 29, geography 30, history 31,
life-science 31, mathematics 31, physical-science 31, all-subjects 5।

**তালিকা:** `bangalakotha.com/class-10/pyq/index.json` — প্রতিটা file-এর
`year`, `subject`, `subject_bn`, `path`, `original_filename`, `size_bytes`,
`sha256`, `pages`, আর `occurrences` (কোন page থেকে, কোন download URL দিয়ে এসেছে)।

---

## Collection ২: মুক্ত বিদ্যালয় উচ্চমাধ্যমিক — `bangalakotha.com/higher-secondary/mukta-vidyalaya/pyq/`

West Bengal Council of Rabindra Open Schooling (WBCROS)-এর উচ্চমাধ্যমিক প্রশ্নপত্র।
**103টা PDF, ~208 MB।** Source: [wbcros.ac.in/question-papers](https://wbcros.ac.in/question-papers/)
(council-এর নিজের site)।

| Session folder | PDF |
|---|---:|
| `aug-2023-old` (Aug 2023, পুরনো syllabus) | 19 |
| `aug-2023-new` (Aug 2023, নতুন syllabus) | 24 |
| `aug-2024-new` (Aug 2024) | 35 |
| `aug-2025-new` (Aug 2025) | 25 |

বিষয় অনেকগুলো — bengali/beng, english, mathematics/math, physics, chemistry,
biology, history, geography, economics, education, pol-sc (রাষ্ট্রবিজ্ঞান),
accnt (হিসাবশাস্ত্র), comp-app, hindi, urdu, nepali, sanskrit, sant (সাঁওতালি)
ইত্যাদি। Subject folder-এর নাম site-এর file title থেকে বানানো, তাই কিছু
সংক্ষেপ আছে (accnt, pol-sc, cl-pa, cstx, sant)। একটা নামহীন scan
(`img-20260812-0001`) যেমন ছিল তেমনই রাখা আছে।

**তালিকা:** `bangalakotha.com/higher-secondary/mukta-vidyalaya/index.json` —
প্রতিটা file-এর `level`, `session`, `subject`, `title`, `path`, `source_page`,
`download_url`, `original_filename`, `size_bytes`, `sha256`, `page_count`,
`duplicate_urls`।

---

## Collection ৩: মুক্ত বিদ্যালয় মাধ্যমিক — `bangalakotha.com/secondary/mukta-vidyalaya/pyq/`

WBCROS-এর মাধ্যমিক স্তরের প্রশ্নপত্র। **109টা PDF, ~263 MB।**
Source একই: [wbcros.ac.in/question-papers](https://wbcros.ac.in/question-papers/)।

| Session folder | PDF |
|---|---:|
| `dec-2023-no-exam` | 3 |
| `dec-2023-all` | 11 |
| `dec-2024-old` | 11 |
| `dec-2024-new` | 11 |
| `dec-2025-new` | 28 |
| `jun-2023-new` | 13 |
| `jun-2024-new` | 18 |
| `jun-2026-new` | 14 |

(Jun 2025-এর paper গুলো Dec 2025 page-এর duplicate ছিল, তাই আলাদা
`jun-2025` folder নেই।)

**তালিকা:** `bangalakotha.com/secondary/mukta-vidyalaya/index.json` —
field গুলো উচ্চমাধ্যমিকের index-এর মতোই।

---

## Collection ৪: বই — `bangalakotha.com/books/`

[wbbsebooks.com](https://wbbsebooks.com/) থেকে সংগ্রহ করা বই। Site-এ MediaFire
link ছিল না — Google Drive আর NCERT-র server থেকে download করা।
**125টা বই, repo-তে 173টা PDF file** (91টা পুরো বই + 34টা বড় বই
82টা part-এ ভাগ করা, কারণ GitHub API-তে ~31 MiB-এর (blob) / ~40 MiB-এর
(contents) বেশি file ওঠে না; part গুলোতে আসল page/quality অপরিবর্তিত,
`index.json`-এ প্রতি বইয়ের `parts[]`-এ page range দেওয়া আছে)।

| অংশ | বই | বিবরণ |
|---|---:|---|
| `books/wbbse/` | 66 | WBBSE বই, pre-primary–Class 12, class অনুযায়ী folder |
| `books/ncert/class-5/` | 59 | NCERT Class 5 chapter PDF |

Site-এর 1159টা link-এর মধ্যে 1030টা ব্যর্থ (NCERT server সাড়া দেয়নি /
Drive file মুছে ফেলা) — সব ব্যর্থ item-এর link `books/index.json`-এ আছে।
বিস্তারিত: `bangalakotha.com/books/README.md`।

---

## File-এর নামের নিয়ম

**Class 10:** `madhyamik-<সাল>-<বিষয়>[-suffix].pdf`

| Suffix | মানে | কয়টা |
|---|---|---:|
| (কোনো suffix নেই) | kolom.in থেকে আসা scan (+ 1টা `-mqp` combined) | 46 |
| `-official` | official board paper (text বের করা যায়) | 63 |
| `-sciencetips` | sciencetips.in থেকে আসা | 76 |
| `-bundle` | বহু বছরের সংকলন (`2017-2026/` folder-এ) | 8 |
| `-bengali-version` / `-english-version` | 2025/2026-এর version scan | 10 + 10 |
| `-scan` / `-low-quality-scan` | অতিরিক্ত scan | 3 |
| `all-subjects` (বিষয়ের জায়গায়) | সব বিষয় মিলিয়ে combined PDF | 5 |

উদাহরণ:
- `bangalakotha.com/class-10/pyq/2020/bengali/madhyamik-2020-bengali.pdf`
- `bangalakotha.com/class-10/pyq/2017/mathematics/madhyamik-2017-mathematics-official.pdf`
- `bangalakotha.com/class-10/pyq/2015/history/madhyamik-2015-history-sciencetips.pdf`

**মুক্ত বিদ্যালয়:** session folder-এর নাম `<মাস>-<সাল>-<old/new/all>` ধরনের
(যেমন `aug-2024-new`, `dec-2025-new`)। File-এর নাম council-এর original
নামই রাখা হয়েছে, যেমন:
- `bangalakotha.com/higher-secondary/mukta-vidyalaya/pyq/aug-2023-old/education/26966-Rabindra-HS-Education-2023-O-B.pdf`

---

## ⚠️ Watermark নিয়ে সতর্কতা

১৭ ডিসেম্বর ২০২৬-এ পুরো archive audit করা হয়েছে:

- **Class 10-এর 216টা PDF-এর সবকটাতেই অন্য website-এর watermark আছে** —
  kolom-এর লাল footer, madhyamikquestionpapers-এর ছোট footer / বড় diagonal,
  sciencetips-এর পুরো পেজ জুড়ে হালকা diagonal। 63টা `-official` paper-এও
  ছোট footer watermark আছে (তবে ওগুলো থেকে text বের করা যায়, OCR লাগে না)।
- **মুক্ত বিদ্যালয়ের 212টা PDF-তে অন্য কারও watermark পাওয়া যায়নি**
  (council-এর নিজের site থেকে নেওয়া; sample page চোখে দেখে যাচাই করা)।

**নিয়ম:** এই file গুলো ছাত্রদের সরাসরি দেওয়া যাবে না — তাহলে অন্য site-এর
free promotion হবে। ছাত্রদের download-এর PDF বাংলাকথা নিজে তৈরি করবে,
নিজের watermark/header/footer দিয়ে। এই archive শুধু solve-এর source/reference।

---

## কোন file কোথায় আছে — তাড়াতাড়ি খুঁজতে

1. **Folder ধরে:** `bangalakotha.com/<level>/.../pyq/<সাল বা session>/<বিষয়>/`
   — যেমন 2024-এর গণিত: `bangalakotha.com/class-10/pyq/2024/mathematics/`
2. **Index ধরে:** প্রতিটা collection-এর `index.json`-এ সাল/session, বিষয়,
   পুরো `path`, size, page count, SHA-256 আর আসল download URL আছে।
   কোনো নির্দিষ্ট paper খুঁজতে index-এ সাল + বিষয় দিয়ে search করলেই হবে।

---

## Update Log

সব update **১৭ ডিসেম্বর ২০২৬**-এ:

| কী যোগ হলো | PDF | Commit |
|---|---:|---|
| kolom.in থেকে মাধ্যমিক PYQ (2020, 2022–2026) — archive শুরু | 45 | [`74db1f4`](https://github.com/differentstudy2/sourcefiles/commit/74db1f41b485c23782c18ab3be48557bb6f0c1b4) |
| madhyamikquestionpapers.com থেকে মাধ্যমিক PYQ (2017–2019 নতুন সাল, official, version scan, bundle) | +95 | [`3a23505`](https://github.com/differentstudy2/sourcefiles/commit/3a2350577194a5987f8077be98c3833bfe1f1dc8) |
| sciencetips.in থেকে মাধ্যমিক PYQ (2015–2016 নতুন সাল) + index-এর পুরনো path ঠিক করা | +76 | [`b83f638`](https://github.com/differentstudy2/sourcefiles/commit/b83f638bf78cd3599a47109f0c0fdfbb9aadecbf) |
| wbcros.ac.in থেকে মুক্ত বিদ্যালয় উচ্চমাধ্যমিক (103) + মাধ্যমিক (109) | +212 | [`4153de8`](https://github.com/differentstudy2/sourcefiles/commit/4153de84dd25b3fbd67c75d17fb5c9436bd3f062) |
| wbbsebooks.com থেকে বই (125টা বই; বড় 34টা part-এ ভাগ করে) | +173 file | |
| **মোট (push হওয়া)** | **601** | |

প্রতিটা download-এর সময় file যাচাই করা হয়েছে: আসল PDF কিনা (`%PDF` header),
size, SHA-256, page count। একই file দুই জায়গায় থাকলে SHA-256 মিলিয়ে
duplicate বাদ দেওয়া হয়েছে; একই সাল+বিষয়ের আলাদা scan হলে suffix দিয়ে
দুটোই রাখা হয়েছে।

---

## বাকি কাজ / Pending

- **Solve শুরু হয়নি** — পরে শুরু হবে। মাধ্যমিকের 63টা `-official` paper থেকে
  সরাসরি text নিয়ে কাজ করা যাবে (OCR লাগবে না); বাকি scan গুলো মিলিয়ে
  দেখার জন্য। উত্তর নিজের ভাষায় লেখা হবে, প্রশ্ন হুবহু তোলা হবে না।
- **2016-এর geography** পাওয়া যায়নি (sciencetips-এর link ভাঙা) — অন্য
  source থেকে পরে আনতে হবে।
- **Main repo cleanup আটকে আছে:** বাংলাকথার main repository-তে এখনো
  `sources/` folder-এ 177 MB PDF আছে। সরাতে হলে token-এর settings-এ
  ওই repo-টাও select করতে হবে (এখন token শুধু এই repo-র জন্য selected)।
- **এই repo public না private** — সিদ্ধান্ত বাকি। Public থাকলে
  watermark-ওয়ালা Class 10 file গুলো বাইরের যে কেউ download করতে পারে।

## নতুন Source যোগ করার নিয়ম

1. Site-এর folder-এর ভিতরে ঠিক level-এর folder-এ রাখো
   (যেমন `bangalakotha.com/class-10/...`, নতুন site হলে নতুন top-level folder)।
2. সাল/session → বিষয় অনুযায়ী subfolder বানাও।
3. Download-এর পর যাচাই করো: `%PDF` header, size, SHA-256, page count।
   SHA-256 মিললে duplicate — এক copy-ই রাখো, বাড়তি source index-এ লিখে রাখো।
4. ওই collection-এর `index.json` আর README update করো, এই README-র
   সংখ্যা আর Update Log-এও entry যোগ করো।
