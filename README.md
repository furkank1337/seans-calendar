# seans-calendar

Seans uygulamasının ekonomik takvimi. GitHub Actions her gün resmi kaynaklardan `calendar.json` üretir ve GitHub Pages'e yayınlar.

- Kaynaklar: BLS iCal (CPI, NFP, PPI, JOLTS, ECI), BEA iCal (GDP, PCE, dış ticaret), `pipeline/manual_events.json` (FOMC, ECB, BoE, BoJ), haftalık işsizlik başvuruları (kurala göre).
- Yerelde çalıştırmak için: `python3 pipeline/build_calendar.py --out dist/calendar.json`
- Testler: `python3 -m unittest pipeline/test_build_calendar.py`
- Yılda bir: `pipeline/manual_events.json` içindeki merkez bankası tarihlerini güncelle (Fed, ECB, BoE ve BoJ yeni yılın takvimini genelde yaz/sonbahar aylarında yayınlar).
