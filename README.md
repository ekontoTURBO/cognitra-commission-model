# Cognitra — model prowizji

Jednoplikowa, statyczna appka pokazująca strukturę prowizji: interaktywny suwak ceny, wykres i wzór. Bez zależności do zbudowania — sam `index.html` (Chart.js ładowany z CDN).

## Podgląd lokalnie

Otwórz `index.html` w przeglądarce, albo:

```bash
python3 -m http.server 8000
# potem wejdź na http://localhost:8000
```

## Wrzucenie na GitHub Pages

```bash
git init
git add index.html README.md
git commit -m "model prowizji"
git branch -M main
git remote add origin https://github.com/<user>/<repo>.git
git push -u origin main
```

Potem w repo: **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main` / `root` → Save.**
Po chwili strona będzie pod `https://<user>.github.io/<repo>/`.

## Model

- Stawka trzyma 50% do 2 000 zł, potem schodzi wygięcie do 29% przy 10 000 zł.
- Krzywa jest cały czas rosnąca — wyższa sprzedaż zawsze = wyższa prowizja.
- `C` = cena netto dla klienta (kwota główna z sekcji 1 + 2 cennika).
- Powyżej 10 000 zł wzór się kończy — stawka ustalana indywidualnie.

```
P(C) = 0,50 · C                                   dla C ≤ 2000
P(C) = C · (0,29 + 0,21 · ((10000 − C)/8000)²)    dla 2000 < C ≤ 10000
```

Aby zmienić kształt, edytuj funkcję `rho(C)` w `<script>` na dole `index.html`.
