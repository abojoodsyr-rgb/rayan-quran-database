
name: Build Rayan Quran Database

on:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Quran DB source
        uses: actions/checkout@v5
        with:
          repository: Abdelrhman1326/Quran-DB
          path: quran-source

      - name: Setup Python
        uses: actions/setup-python@v6
        with:
          python-version: "3.11"

      - name: Build SQLite database
        working-directory: quran-source
        run: |
          python build_quran_db.py --out ../quran-data

      - name: Verify database
        run: |
          python - <<'PY'
          import sqlite3

          db = sqlite3.connect("quran-data/quran.db")

          checks = {
              "Surahs": "SELECT COUNT(*) FROM surahs",
              "Ayahs": "SELECT COUNT(*) FROM ayahs",
              "Pages": "SELECT COUNT(DISTINCT page) FROM ayahs",
              "Juz": "SELECT COUNT(DISTINCT juz) FROM ayahs",
              "Hizb quarters": "SELECT COUNT(DISTINCT hizb_quarter) FROM ayahs",
              "Sajdas": "SELECT COUNT(*) FROM ayahs WHERE sajda_type IS NOT NULL"
          }

          expected = {
              "Surahs": 114,
              "Ayahs": 6236,
              "Pages": 604,
              "Juz": 30,
              "Hizb quarters": 240,
              "Sajdas": 15
          }

          for name, query in checks.items():
              value = db.execute(query).fetchone()[0]
              print(f"{name}: {value}")
              assert value == expected[name], f"Invalid {name}: {value}"

          print("DATABASE VERIFIED SUCCESSFULLY")
          db.close()
          PY

      - name: Upload final database
        uses: actions/upload-artifact@v5
        with:
          name: Rayan-Quran-Full-Database
          path: quran-data/quran.db
          if-no-files-found: error
          retention-days: 30
