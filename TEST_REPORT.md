# Dasturxon (Django + Python) — Testlash Hisoboti

Barcha testlar haqiqiy Django test muhitida (`manage.py test -v 2`) va mahalliy HTTP serverda (`scripts/perf_tests.py`) ishga tushirilib tekshirildi.

## 1. Oq quti (White-box) Unit Testlar (`core.tests.WhiteBoxUnitTests`)
Kodning ichki funksiyalari, shart tarmoqlari (`if/else`), va chegara qiymatlari tekshirildi (**5/5 OK**):
- `test_discount_branches_and_boundaries`: Faol chegirma, muddati o'tgan chegirma, >90% chegirma chegarasi.
- `test_stock_decrement_boundaries`: `0` va `>99` miqdor xatolari, zaxiradan oshib ketganda `ValueError`, zaxira `0` ga tushganda `sold_out` holatiga o'tish, cheksiz (`None`) zaxira.
- `test_wholesale_only_and_prepayment_invariant`: `wholesale_only` mahsulotni chakana olishni bloklash, 50% avans yuqoriga yaxlitlash (`prepayment + remaining == total`).
- `test_order_state_machine_transitions`: Mijoz faqat `pending -> cancelled` qila olishi, egasi `completed` buyurtmani bekor qila olmasligi.
- `test_phone_validator`: `+998 90 123 45 67` qabul qilinishi, `123` rad etilishi.

## 2. Qora quti (Black-box) HTTP Testlar (`core.tests.BlackBoxHttpTests`)
Foydalanuvchi nuqtai nazaridan HTTP so'rovlar, rollar xavfsizligi va maxfiylik tekshirildi (**3/3 OK**):
- `test_role_access_control`: Mehmon `/feed/` ga kira olmasligi (`302`), `customer` roli `/owner/` va `/admin-panel/` ga kira olmasligi (`302`), `/feed/` esa `200` qaytarishi.
- `test_cost_price_never_exposed_to_customer`: Mahsulotning maxfiy tannarxi (`cost_price=4321`) xaridor vitrinasi HTML sahifasiga chiqmasligi.
- `test_invalid_checkout_delivery_without_address`: Yetkazib berish tanlanib manzil bo'sh qoldirilganda buyurtma yaratilmasligi.

## 3. Integratsiya / Unit Integral Sxema Testi (`core.tests.IntegrationFlowTests`)
To'liq tizim oqimi boshidan oxirigacha tekshirildi (**1/1 OK**):
- `test_end_to_end_marketplace_lifecycle`:
  1. Biznes egasi ro'yxatdan o'tishi va ariza yuborishi (`pending`)
  2. Administrator biznesni tasdiqlashi (`approved`)
  3. Egasi mahsulot qo'shishi (`price=35000`, `cost_price=18000`, `stock=10`)
  4. Mijoz buyurtma berishi (`stock: 10 -> 8`) va `pending` holatda bekor qilishi (`stock: 8 -> 10`)
  5. Mijoz qayta 3 dona buyurtma berishi, egasi `accepted -> ready -> completed` va `paid` qilishi, xarajat (`11 000 so'm`) qo'shilishi va `calculate_analytics` natijasi (`total_revenue=105000`, `cogs=54000`, `gross_profit=51000`, `net_profit=40000`) bilan mos kelishi.

**Umumiy Django test natijasi**: `Ran 9 tests in 9.989s — OK`

---

## 4. Load, Stress va Soak (Endurance) Testlar (`scripts/perf_tests.py`)
`http://127.0.0.1:8011` manzilidagi haqiqiy Django HTTP serveriga parallel so'rovlar yuborildi:

| Test turi | Parametrlar | Jami so'rov | Muvaffaqiyatli | Xato | Vaqt | RPS | O'rtacha (avg) | p95 | Max |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Load Test** | 10 parallel oqim -> `/feed/` | 100 | 100 | 0 | 0.44 s | 225.16 | 42.83 ms | 60.28 ms | 67.62 ms |
| **Stress Test (1-bosqich)** | 25 parallel oqim -> `/login/` | 150 | 150 | 0 | 1.04 s | 144.26 | 72.17 ms | 515.05 ms | 1029.86 ms |
| **Stress Test (2-bosqich)** | 50 parallel oqim -> `/login/` | 250 | 250 | 0 | 1.54 s | 162.70 | 134.81 ms | 1022.20 ms | 1525.48 ms |
| **Soak Test (uzluksiz)** | 6 oqim, 10 soniya (`/feed/`, `/wholesale/`, `/orders/`, `/profile/`) | 1751 | 1751 | 0 | 10.02 s | 174.67 | 34.30 ms | 55.19 ms | 92.87 ms |

> **Eslatma**: Agar "soap test" deganda **Soak test** (uzoq muddatli barqarorlik testi) nazarda tutilgan bo'lsa — yuqorida 10 soniyalik uzluksiz testda **1751/1751 so'rov 0 xato** bilan o'tdi.
