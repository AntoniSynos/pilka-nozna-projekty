# Analiza danych sportowych w piłce nożnej (Premier League 2017/18)

Repozytorium zawiera zbiór analiz taktycznych i statystycznych napisanych w języku **R (RStudio)**, opartych na otwartym zbiorze danych zdarzeniowych (*event data*) firmy **Wyscout** z sezonu Premier League 2017/18. Projekt był inspirowany kursem *Soccermatics*, a każdy z modułów zawiera zarówno wizualizacje przestrzenne, jak i autorskie wnioski analityczne.

---

### Zawartość repozytorium

1. **[Analiza podań: Christian Eriksen vs David Silva]((https://antonisynos.github.io/pilka-nozna-projekty/Analiza_podań_Eriksen_Silva.html))**
   * Studium przypadku struktury podań Christiana Eriksena (mecz Tottenham – Leicester 5:4) oraz porównanie sezonowych profili kreacji Eriksena i Davida Silvy w grze otwartej (podania kluczowe, asysty, *smart passy*).

2. **[Profil strzelecki: Mohamed Salah]((https://antonisynos.github.io/pilka-nozna-projekty/salah_profil_strzelecki.html))**
   * Analiza przestrzenna rekordowego sezonu Mohameda Salaha (32 bramki). Wizualizacja wszystkich prób strzeleckich wraz z wyznaczeniem dystansu, kąta widzenia bramki oraz podziałem uderzeń na lewą nogę, prawą nogę i głowę/ciało.

3. **[Struktura i sieci podań: Manchester City vs Burnley]((https://antonisynos.github.io/pilka-nozna-projekty/xT.htmlStruktura_podań.html))**
   * Porównanie skrajnych stylów gry na podstawie grafów podań, średnich pozycji zawodników oraz wskaźnika centralizacji sieci według Freemana (gra pozycyjna Pepa Guardioli kontra dyscyplina strefowa Seana Dyche’a).

4. **[Strefy operowania i przepływ podań](https://antonisynos.github.io/pilka-nozna-projekty/(Strefy.html))**
   * Mapy przepływu podań (*Pass Flow*) ukazujące ulubione sektory i kierunki progresji wybranych graczy Premier League (m.in. Cesc Fàbregas, Paul Pogba, Eden Hazard) oraz porównanie roli „ósemek” w systemie Manchesteru City (Kevin De Bruyne vs David Silva).

5. **[Przewidywania wyników i symulacja sezonu]((https://antonisynos.github.io/pilka-nozna-projekty/Przewidywania.html))**
   * Model predykcyjny oparty na uogólnionym modelu liniowym (GLM) z rozkładem Poissona. Wycena prawdopodobieństw dokładnych wyników meczów oraz symulacja Monte Carlo (1000 powtórzeń) przebiegu całego sezonu ligowego.

6. **[Skauting oparty na danych]((https://antonisynos.github.io/pilka-nozna-projekty/Scouting.html))**
   * Wykresy radarowe (rangi percentylowe dla 7 zaawansowanych metryk) oraz algorytm wyszukiwania podobnych zawodników z wykorzystaniem odległości euklidesowej na przykładzie profilu Paula Pogby.

7. **[Expected Threat (xT) oraz Action-based xT]((https://antonisynos.github.io/pilka-nozna-projekty/xT.html))**
   * Empiryczna implementacja modelu *Expected Threat* na siatce boiska $16 \times 12$, rozbudowana o wariant *Action-based xT* (uwzględniający zarówno podania, jak i progresywne prowadzenia piłki – *carries*). Zawiera również wycenę wybranych akcji bramkowych oraz rankingi zawodników w przeliczeniu na 90 minut gry.
   * 📄 **Dokumentacja teoretyczna:** Do projektu dołączono również referat oraz prezentację ze studiów *(Matematyczne podstawy modelu Expected Threat)*, w których sformalizowano wykorzystany aparat matematyczny — w tym procesy stochastyczne z czasem dyskretnym, jednorodne łańcuchy Markowa, podstochastyczne macierze przejść oraz iteracyjne rozwiązywanie równania wartości stanu typu Bellmana.

---

### Wykorzystane technologie i biblioteki
* **Język:** R (R Markdown).
* **Dane:** Wyscout Open Dataset (Premier League 2017/18).
