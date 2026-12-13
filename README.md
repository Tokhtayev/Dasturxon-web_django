Dasturxon — Django Web
Dasturxon non va qandolat mahsulotlari uchun web marketplace. Xaridor mahsulotlarni ko‘radi va buyurtma beradi, biznes egasi mahsulotlar, buyurtmalar va moliyaviy ko‘rsatkichlarni boshqaradi, administrator biznes arizalarini tasdiqlaydi.
Texnologiyalar
·	Python 3.12, Django 5.1–5.x, SQLite
·	HTML, CSS, JavaScript, Django Templates, Pillow
·	Django TestCase, Test Client, Coverage, Locust, SOAP 1.1 (XML)
O‘rnatish (Windows PowerShell)
manage.py joylashgan django_web papkasini VS Code orqali oching. Terminalda:
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements-test.txt --timeout 300 --retries 10
.\.venv\Scripts\python.exe manage.py migrate
.\.venv\Scripts\python.exe manage.py runserver

Sayt: http://127.0.0.1:8000/ . Serverni to‘xtatish: Ctrl+C.

Quyidagi buyruqlar virtual muhit faollashtirilgan terminal uchun (.\.venv\Scripts\Activate.ps1). Muqobil ravishda python o‘rniga .\.venv\Scripts\python.exe ishlating.
Loyiha strukturasi
django_web/
├── manage.py
├── core/                 # Modellar, servislar, views, SOAP
├── dasturxon/            # Django sozlamalari va URL
├── templates/
├── static/
├── tests/                # Avtomatlashtirilgan testlar
├── performance/          # Locust load va stress
├── scripts/              # HTTP performance sinovlari
├── docs/                 # Test rejalari, sxemalar, natijalar
├── ISO_25010/            # Sifat baholash hujjatlari
├── htmlcov/              # Coverage hisoboti
├── requirements.txt
└── requirements-test.txt

Testlash
Test turi	Tekshiriladigan jihat	Avvalgi natija
Unit	Alohida model va biznes logika	8/8
Black Box	HTTP javoblari, rollar, noto‘g‘ri kiritish	9/9
White Box	Shartlar, chegara qiymatlari, bajarilish tarmoqlari	7/7
Integration	Biznes, mahsulot, buyurtma va analitika oqimi	5/5
SOAP	XML so‘rovlari, javob va Fault	6/6
Mavjud core testlari	Unit, HTTP va integratsiya	9/9
Jami	Avtomatik funksional testlar	44/44

python manage.py check
python manage.py test -v 2
python manage.py test tests.test_unit -v 2
python manage.py test tests.test_black_box -v 2
python manage.py test tests.test_white_box -v 2
python manage.py test tests.test_integration -v 2
python manage.py test tests.test_soap -v 2

Unit va integratsion sxemalar
flowchart LR
 A[Test ma’lumoti] --> B[Alohida funksiya]
 B --> C[Haqiqiy natija]
 C --> D[Assert: kutilgan natija bilan solishtirish]

flowchart LR
 A[Django Test Client] --> B[URL va View]
 B --> C[Servis va Model]
 C --> D[Test bazasi]
 D --> E[Natijani tekshirish]

Oq quti: kod qamrovi
python -m coverage run --branch manage.py test
python -m coverage report -m
python -m coverage html

Avvalgi hisobot: umumiy qamrov 97%, 44 test 51.390 soniyada muvaffaqiyatli bajarilgan. HTML hisobot: htmlcov/index.html.
Load va Stress
Serverni bir terminalda ishga tushiring, boshqa terminalda:
python -m locust -f performance/locust_load.py --host http://127.0.0.1:8000

Stress uchun (load sinovini to‘xtatgach):
python -m locust -f performance/locust_stress.py --host http://127.0.0.1:8000

Locust paneli: http://localhost:8089/ . Faqat mahalliy test muhitida ishlating.
Load (10 soniya)	So‘rovlar	Xatolar	p95
10 foydalanuvchi	87	0	380 ms
50 foydalanuvchi	384	0	550 ms
100 foydalanuvchi	740	0	1000 ms

Stress (100 → 200 → 500 foydalanuvchi, 45 soniya): 27 880 so‘rov, 102 xato (0,37%), p95 540 ms. Lokal Django serverida ulanish rad etilishi kuzatilgan. Bu production quvvatini tasdiqlamaydi.
Soak smoke test: 6 oqim, 10 soniya, 1751 so‘rov, 0 xato. Uzoq muddatli barqarorlik uchun qo‘shimcha sinov zarur.
SOAP
/soap/ manzilida ta’limiy, faqat o‘qish uchun SOAP 1.1 XML servisi mavjud. SOAP va Soak turli sinovlardir. SOAP testlari XML javoblar va xatoliklarni tekshiradi.
ISO/IEC 25010
ISO_25010/ papkasida topshiriqdagi sakkiz atributli sifat modeli bo‘yicha baholash: funksional moslik, samaradorlik, moslik, foydalanish qulayligi, ishonchlilik, xavfsizlik, texnik xizmat ko‘rsatish va portativlik. Audit checklist, sifat metrikalari, test rejasi va xavf baholash hujjatlari mavjud. Bu o‘quv baholashi, rasmiy ISO sertifikati emas.
Hisobotlar va cheklovlar
·	docs/TEST_RESULTS.md — funksional va Locust natijalari.
·	TEST_REPORT.md — dastlabki testlar va Soak natijalari.
·	docs/TEST_CASES.md, docs/TESTING_DIAGRAMS.md — test holatlari va sxemalar.
·	Natijalar mavjud loyiha hisobotlaridan olingan; README tayyorlanganda qayta sinov bajarilmadi. CPU/RAM, uzoq muddatli barqarorlik va platformalararo moslik bo‘yicha qo‘shimcha o‘lchovlar zarur.
·	Alohida savat moduli mavjud emas; buyurtma Checkout orqali yaratiladi.
·	GitHub’ga maxfiy sozlamalar, .env, .venv yoki shaxsiy ma’lumotli SQLite bazasini yuklamang.
Muallif
Asadbek To‘xtayev — Dasturxon loyihasi, dasturiy ta’minotni testlash bo‘yicha amaliy ish.
