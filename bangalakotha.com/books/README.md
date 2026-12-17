# Books — wbbsebooks.com থেকে সংগ্রহ

Source: [wbbsebooks.com](https://wbbsebooks.com/) (সব page crawl করে তালিকা করা,
১৭ ডিসেম্বর ২০২৬)। Site-এ কোনো **MediaFire** link পাওয়া যায়নি — download
link গুলো Google Drive (293টা) আর NCERT-র নিজের server `ncert.nic.in`
(864টা chapter PDF) আর 2টা exam routine।

## Folder structure

```
books/
├── index.json            ← 1159টা item-এর পুরো তালিকা (সফল + ব্যর্থ সব)
├── README.md             ← এই file
├── wbbse/                ← পশ্চিমবঙ্গ বোর্ডের বই (e-text book)
│   ├── pre-primary-to-class-4/books/   2টা PDF
│   ├── class-1/books/                 3টা
│   ├── class-2/books/                 3টা
│   ├── class-3/books/                 5টা
│   ├── class-4/books/                 6টা
│   ├── class-5/books/                 5টা (+1টা বড়, নিচে দেখো)
│   ├── class-6/books/                 8টা
│   ├── class-7/books/                 7টা (+1টা বড়)
│   ├── class-8/books/                 6টা (+2টা বড়)
│   ├── class-9/books/                 4টা
│   ├── class-10/books/                3টা (+1টা বড়)
│   ├── class-11/books/                3টা
│   ├── class-11-12/books/             3টা
│   ├── class-11-12-hindi/books/       2টা
│   └── class-12/books/                1টা
└── ncert/                ← NCERT বইয়ের chapter PDF
    └── class-5/          59টা (maths, english, hindi, environmental-studies)
```

## হিসাব

| | সংখ্যা |
|---|---:|
| Site-এ মোট unique file link | 1159 |
| Download হয়ে local staging-এ আছে | **125টা PDF (~3.26 GB)** |
| GitHub-এ push হয়েছে | **125টা বই (173টা file)** |
| Local ready, push বাকি | **0টা** |
| — WBBSE বই | 61টা |
| — NCERT Class 5 chapter | 59টা |
| বড় বই part-এ ভাগ করে push হয়েছে | 34টা বই → 82টা part |
| Duplicate (SHA-256 মিলেছে) | 4টা |
| ব্যর্থ | 1030টা |

**ব্যর্থ কেন:** NCERT-র 864টা direct link এই machine থেকে খোলেনি
(server empty reply / homepage HTML দিয়েছে); Class 9–10 NCERT-র 145টা
Drive file আর Class 5-এর 19টা Drive file মুছে ফেলা/unshare করা (404);
2টা 2019 exam routine-এর host-ও সাড়া দেয়নি। সব ব্যর্থ item-এর আসল
link `index.json`-এ লেখা আছে, পরে আবার চেষ্টা করা যাবে।

**বড় file:** GitHub API-তে blob ~31 MiB আর contents ~40 MiB-এর বেশি
file ওঠে না, তাই 40 MiB-এর বেশি 34টা বই page range অনুযায়ী
`-part1`, `-part2`... আকারে ভাগ করে push করা হয়েছে (মোট 82টা part;
আসল page ও quality অপরিবর্তিত)। কোন বইয়ের কোন part-এ কোন page,
তা `index.json`-এর ওই বইয়ের `parts[]`-এ লেখা আছে। 99 MiB-এর বেশি
5টা বইও এভাবেই উঠেছে: class-8 অতীত ও ঐতিহ্য (146.6 MiB, 5 part),
class-10 গণিত প্রকাশ (112.9, 4 part), class-7 অতীত ও ঐতিহ্য (108.1,
4 part), class-8 পরিবেশ ও বিজ্ঞান (105.2, 4 part), class-5 আমাদের
পরিবেশ (101.9, 3 part)।

প্রতিটা download যাচাই করা: `%PDF` header, size, SHA-256, page count —
সব `index.json`-এ আছে (title, class, subject, type, path, source_page,
download_url, size, sha256, pages, status)।
