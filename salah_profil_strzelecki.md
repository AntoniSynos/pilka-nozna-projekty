Profil strzelecki Mohameda Salaha w sezonie 2017/18 – analiza
przestrzenna
================
Antoni Synoś
2026-12-02

- [Wprowadzenie](#wprowadzenie)
- [Wnioski z analizy](#wnioski-z-analizy)

## Wprowadzenie

Celem analizy jest przestrzenna ocena profilu strzeleckiego Mohameda
Salaha w historycznym sezonie 2017/18 Premier League, w którym zdobył 32
bramki. Badanie przeprowadzono w języku R na otwartym zbiorze danych
zdarzeniowych (*event data*) firmy Wyscout.

W ramach skryptu współrzędne zdarzeń przeliczono na rzeczywiste wymiary
boiska ($105 \times 68\text{ m}$), wyznaczono dystans oraz kąt widzenia
bramki dla każdej próby, a następnie zwizualizowano rozkład uderzeń z
podziałem na ich rezultat oraz używaną część ciała.

``` r
library(tidyverse)
library(jsonlite)
```

``` r
players <- fromJSON("data/wyscout/players.json") %>% 
  as_tibble() %>% 
  rename(playerId = wyId)

train <- readRDS("data/wyscout/events_England.rds")
```

``` r
arc_theta <- seq(-0.94, 0.94, length.out = 150)

arc_pion <- data.frame(
  x = 34 + 9.15 * sin(arc_theta),
  y = 94 - 9.15 * cos(arc_theta)
)

strzaly_pion <- ggplot() +
  theme_void() +
  theme(
    panel.background = element_rect(fill = "white", color = NA),
    plot.background = element_rect(fill = "white", color = NA)
  ) +
  # Obrys boiska (X: 0 do 68, Y: 52.5 do 105)
  annotate("rect", xmin = 0, xmax = 68, ymin = 65, ymax = 105, 
           fill = "white", color = "#333333", linewidth = 0.6) +
  # Pole karne
  annotate("rect", xmin = 13.85, xmax = 54.15, ymin = 88.5, ymax = 105, 
           fill = "white", color = "#333333", linewidth = 0.6) +
  # Pole bramkowe
  annotate("rect", xmin = 24.85, xmax = 43.15, ymin = 99.5, ymax = 105, 
           fill = "white", color = "#333333", linewidth = 0.6) +
  # Punkt karny
  annotate("point", x = 34, y = 94, color = "#333333", size = 1.5) +
  # Łuk
  geom_path(data = arc_pion, aes(x = x, y = y), color = "#333333", linewidth = 0.6) +
  # Bramka
  annotate("segment", x = 30.34, xend = 30.34, y = 105, yend = 106, color = "#333333", linewidth = 0.8) +
  annotate("segment", x = 37.66, xend = 37.66, y = 105, yend = 106, color = "#333333", linewidth = 0.8) +
  annotate("segment", x = 30.34, xend = 37.66, y = 106, yend = 106, color = "#333333", linewidth = 0.8) +
  coord_fixed(ratio = 1, xlim = c(-1, 69), ylim = c(64, 107.5))
```

``` r
salah_id <- players %>% 
  filter(str_detect(shortName, "Salah") | str_detect(lastName, "Salah")) %>% 
  pull(playerId)
```

``` r
salah_shots <- train %>% 
  filter(playerId == salah_id, subEventName %in% c("Shot", "Penalty", "Free kick direct")) %>% 
  mutate(
    raw_x = map_dbl(positions, ~ .x$x[1]),
    raw_y = map_dbl(positions, ~ .x$y[1]),
    
    x_pitch = raw_y * (68 / 100),
    y_pitch = raw_x * (105 / 100),
    
    # Rezultaty strzału na podstawie tagów Wyscout
    # 101: Gol, 1801: Celny (obroniony), 1802: Niecelny, 2101: Zablokowany
    is_goal = map_lgl(tags, ~ 101 %in% .x$id),
    is_on_target = map_lgl(tags, ~ 1801 %in% .x$id | 101 %in% .x$id),
    is_blocked = map_lgl(tags, ~ 2101 %in% .x$id),
    
    shot_outcome = case_when(
      is_goal ~ "Gol",
      is_blocked ~ "Zablokowany",
      is_on_target ~ "Obroniony",
      TRUE ~ "Niecelny"
    ),
    
    distance_m = sqrt((x_pitch - 34)^2 + (105 - y_pitch)^2),
    angle_rad = abs(atan2(37.66 - x_pitch, 105 - y_pitch) - atan2(30.34 - x_pitch, 105 - y_pitch)),
    angle_deg = angle_rad * (180 / pi)
  )
```

``` r
salah_profile_summary <- salah_shots %>% 
  summarise(
    lacznie_strzalow = n(),
    gole = sum(is_goal),
    skutecznosc_strzalow = paste0(round((gole / lacznie_strzalow) * 100, 1), "%"),
    celnosc = paste0(round((sum(is_on_target) / lacznie_strzalow) * 100, 1), "%"),
    sr_dystans_m = round(mean(distance_m), 1),
    mediana_dystansu = round(median(distance_m), 1),
    procent_z_szesnastki = paste0(round((sum(distance_m <= 16.5) / lacznie_strzalow) * 100, 1), "%"),
    sr_kat_stopnie = round(mean(angle_deg), 1)
  )

knitr::kable(salah_profile_summary)
```

| lacznie_strzalow | gole | skutecznosc_strzalow | celnosc | sr_dystans_m | mediana_dystansu | procent_z_szesnastki | sr_kat_stopnie |
|---:|---:|:---|:---|---:|---:|:---|---:|
| 138 | 32 | 23.2% | 48.6% | 15.5 | 14.8 | 63.8% | 24.2 |

``` r
strzaly_pion +
  geom_point(
    data = salah_shots,
    aes(x = x_pitch, y = y_pitch, fill = shot_outcome, size = shot_outcome),
    shape = 21, color = "#111111", stroke = 0.5, alpha = 0.85
  ) +
  scale_fill_manual(
    values = c(
      "Gol" = "#e63946", 
      "Obroniony" = "#457b9d", 
      "Zablokowany" = "#a8dadc", 
      "Niecelny" = "#adb5bd"
    )
  ) +
  scale_size_manual(
    values = c("Gol" = 4.5, "Obroniony" = 2.5, "Zablokowany" = 2, "Niecelny" = 2)
  ) +
  theme(
    plot.title = element_text(face = "bold", size = 16, hjust = 0.5),
    plot.subtitle = element_text(color = "grey40", size = 11, hjust = 0.5, margin = margin(b = 15)),
    legend.position = "bottom",
    legend.title = element_text(face = "bold", size = 9)
  ) +
  labs(
    title = "Mohamed Salah | Mapa wszystkich strzałów z gry",
    subtitle = "Liverpool FC | Premier League 2017/18 (32 bramki)",
    fill = "Efekt strzału",
    size = "Efekt strzału"
  )
```

![](salah_profil_strzelecki_files/figure-gfm/unnamed-chunk-7-1.png)<!-- -->

``` r
salah_shots_body <- salah_shots %>% 
  mutate(
    body_part = case_when(
      map_lgl(tags, ~ 401 %in% .x$id) ~ "Lewa noga",
      map_lgl(tags, ~ 402 %in% .x$id) ~ "Prawa noga",
      map_lgl(tags, ~ 403 %in% .x$id) ~ "Głowa/Ciało",
      TRUE ~ "Inne"
    )
  )
```

``` r
salah_facets <- salah_shots_body %>% 
  filter(body_part != "Inne") %>% 
  mutate(
    body_part = factor(body_part, levels = c("Lewa noga", "Prawa noga", "Głowa/Ciało"))
  ) %>% 
  arrange(is_goal)

# 2. Wizualizacja w 3 panelach
strzaly_pion +
  geom_point(
    data = salah_facets,
    aes(x = x_pitch, y = y_pitch, fill = is_goal, size = is_goal),
    shape = 21, color = "#111111", stroke = 0.6, alpha = 0.85
  ) +
  scale_fill_manual(
    values = c("FALSE" = "#d3d3d3", "TRUE" = "#e63946"),
    labels = c("Bez gola", "Gol")
  ) +
  scale_size_manual(
    values = c("FALSE" = 2.4, "TRUE" = 4.2),
    guide = "none"
  ) +
  # 3 panele obok siebie
  facet_wrap(~ body_part, nrow = 1) +
  guides(
    fill = guide_legend(
      title = "Wynik:",
      override.aes = list(shape = 21, size = 4)
    )
  ) +
  theme(
    strip.text = element_text(face = "bold", size = 12, margin = margin(b = 8)),
    plot.title = element_text(face = "bold", size = 16, hjust = 0.5),
    plot.subtitle = element_text(color = "grey40", size = 10, hjust = 0.5, margin = margin(b = 15)),
    legend.position = "bottom",
    legend.title = element_text(face = "bold", size = 9),
    legend.text = element_text(size = 9)
  ) +
  labs(
    title = "Mohamed Salah | Profil strzelecki 2017/18",
    subtitle = "Premier League | Rozkład uderzeń w zależności od użytej części ciała"
  )
```

![](salah_profil_strzelecki_files/figure-gfm/unnamed-chunk-9-1.png)<!-- -->

## Wnioski z analizy

### Wyjątkowa konwersja i dyscyplina strzelecka

- **Skuteczność wykończenia:** W sezonie 2017/18 Salah zdobył 32 bramki
  przy 138 próbach, osiągając konwersję na poziomie ok. 23% (niemal co
  czwarty strzał kończył się golem) oraz celność bliską 50%.
- **Selekcja pozycji:** Średni dystans uderzenia na poziomie 15,5 metra
  (mediana 14,8 m) potwierdza wysoką dyscyplinę strzelecką — zawodnik
  unikał nieprzygotowanych prób z dystansu, operując głównie w
  centralnej strefie pola karnego.
- **Jakość szans:** Uderzenia oddawane były przy szerokim kącie widzenia
  bramki, co przekłada się na wysoką wartość oczekiwaną pojedynczego
  strzału (xG/shot).

### Profil taktyczny: skrzydłowy w roli fałszywej dziewiątki

- **Centralizacja pozycji:** Choć nominalnie Salah występował na prawym
  skrzydle, mapa uderzeń jest silnie skupiona w korytarzu między punktem
  karnym a polem bramkowym.
- **Wpływ systemu Jürgena Kloppa:** Rozkład prób odzwierciedla
  współpracę w ataku Liverpoolu — Roberto Firmino schodził głębiej po
  piłkę, wyciągając środkowych obrońców i tworząc przestrzeń w centrum
  dla wbiegającego po skosie Salaha. Jego profil strzelecki przypomina
  bardziej klasycznego środkowego napastnika niż tradycyjnego
  skrzydłowego.

### Asymetria wykonawcza (analiza części ciała)

- **Lewa noga:** Główne narzędzie wykańczania akcji — pełen wachlarz
  pozycji, od uderzeń technicznych z prawej półprzestrzeni
  (*half-space*), przez próby zza szesnastki, po strzały z ostrego kąta.
- **Prawa noga:** Strefa ograniczona niemal wyłącznie do wnętrza pola
  karnego (ok. 7–12 m od bramki). Salah korzystał ze słabszej nogi
  głównie wtedy, gdy obrońca zamykał mu zejście do środka, a kąt do
  bramki pozostawał otwarty.
- **Głowa / ciało:** Wszystkie próby miały miejsce w promieniu 3–7
  metrów od linii bramkowej, co pokazuje dobry *timing* w atakowaniu
  przestrzeni za plecami stoperów przy dośrodkowaniach.
