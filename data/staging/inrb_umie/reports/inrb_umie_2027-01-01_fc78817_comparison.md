# Rapport de comparaison INRB-UMIE

## Snapshot compare

- Snapshot staging : `data/staging/inrb_umie/snapshots/inrb_umie_2027-01-01_fc78817_national_counts.csv`
- Reference locale : `public/data/reference/counts.csv`
- Entite comparee : `drc_total`
- Commit upstream INRB-UMIE : `fc78817`
- Build manifest : `ffddd2e7`, `2027-01-01T10:39:16+00:00`
- Statut : comparaison de travail, aucune validation editoriale automatique

## Resume

- Lignes staging : 512
- Dates staging : 2026-05-14 -> 2026-12-30 (200 dates distinctes)
- Dates `counts.csv` pour `drc_total` : 2026-05-14 -> 2026-08-30 (85 dates distinctes)
- Correspondances exactes champ par champ : 278
- Ecarts ou absences dans `counts.csv` : 231
- Valeurs manquantes / `ND` / lignes staging absentes : 291
- Baisses detectees dans les series staging : 43

## Couverture par metrique staging

| Champ cible | Lignes |
| --- | --- |
| `confirmed_cases` | 200 |
| `suspected_cases` | 70 |
| `confirmed_deaths` | 200 |
| `suspected_deaths` | 42 |

## Dates nouvelles dans le staging

- 2026-08-31
- 2026-09-01
- 2026-09-02
- 2026-09-03
- 2026-09-04
- 2026-09-05
- 2026-09-06
- 2026-09-07
- 2026-09-08
- 2026-09-09
- 2026-09-10
- 2026-09-11
- 2026-09-12
- 2026-09-13
- 2026-09-14
- 2026-09-15
- 2026-09-16
- 2026-09-17
- 2026-09-18
- 2026-09-19
- 2026-09-20
- 2026-09-21
- 2026-09-22
- 2026-09-23
- 2026-09-24
- 2026-09-25
- 2026-09-26
- 2026-09-27
- 2026-09-28
- 2026-09-29
- 2026-09-30
- 2026-10-01
- 2026-10-02
- 2026-10-03
- 2026-10-04
- 2026-10-05
- 2026-10-06
- 2026-10-09
- 2026-10-10
- 2026-10-11
- 2026-10-12
- 2026-10-13
- 2026-10-14
- 2026-10-16
- 2026-10-17
- 2026-10-18
- 2026-10-19
- 2026-10-21
- 2026-10-24
- 2026-10-25
- 2026-10-26
- 2026-10-27
- 2026-10-28
- 2026-10-29
- 2026-10-30
- 2026-10-31
- 2026-11-01
- 2026-11-03
- 2026-11-04
- 2026-11-05
- 2026-11-06
- 2026-11-07
- 2026-11-08
- 2026-11-09
- 2026-11-10
- 2026-11-11
- 2026-11-12
- 2026-11-13
- 2026-11-14
- 2026-11-15
- 2026-11-16
- 2026-11-17
- 2026-11-18
- 2026-11-19
- 2026-11-20
- 2026-11-21
- 2026-11-22
- 2026-11-23
- 2026-11-24
- 2026-11-25
- 2026-11-26
- 2026-11-27
- 2026-11-28
- 2026-11-29
- 2026-11-30
- 2026-12-01
- 2026-12-02
- 2026-12-03
- 2026-12-04
- 2026-12-05
- 2026-12-06
- 2026-12-07
- 2026-12-08
- 2026-12-09
- 2026-12-10
- 2026-12-11
- 2026-12-12
- 2026-12-13
- 2026-12-14
- 2026-12-15
- 2026-12-16
- 2026-12-17
- 2026-12-18
- 2026-12-19
- 2026-12-20
- 2026-12-21
- 2026-12-22
- 2026-12-23
- 2026-12-24
- 2026-12-25
- 2026-12-26
- 2026-12-27
- 2026-12-28
- 2026-12-29
- 2026-12-30

## Dates presentes dans counts.csv mais absentes du staging

_Aucune._

## Ecarts et valeurs absentes dans counts.csv

| Date | Champ | INRB-UMIE staging | counts.csv | Type |
| --- | --- | --- | --- | --- |
| 2026-05-30 | `confirmed_cases` | 282 | 238 | different value |
| 2026-08-31 | `confirmed_cases` | 6186 | missing | value absent from counts.csv |
| 2026-08-31 | `confirmed_deaths` | 3007 | missing | value absent from counts.csv |
| 2026-09-01 | `confirmed_cases` | 6250 | missing | value absent from counts.csv |
| 2026-09-01 | `confirmed_deaths` | 3039 | missing | value absent from counts.csv |
| 2026-09-02 | `confirmed_cases` | 6342 | missing | value absent from counts.csv |
| 2026-09-02 | `confirmed_deaths` | 3072 | missing | value absent from counts.csv |
| 2026-09-03 | `confirmed_cases` | 6436 | missing | value absent from counts.csv |
| 2026-09-03 | `confirmed_deaths` | 3095 | missing | value absent from counts.csv |
| 2026-09-04 | `confirmed_cases` | 6522 | missing | value absent from counts.csv |
| 2026-09-04 | `confirmed_deaths` | 3134 | missing | value absent from counts.csv |
| 2026-09-05 | `confirmed_cases` | 6604 | missing | value absent from counts.csv |
| 2026-09-05 | `confirmed_deaths` | 3175 | missing | value absent from counts.csv |
| 2026-09-06 | `confirmed_cases` | 6686 | missing | value absent from counts.csv |
| 2026-09-06 | `confirmed_deaths` | 3226 | missing | value absent from counts.csv |
| 2026-09-07 | `confirmed_cases` | 6757 | missing | value absent from counts.csv |
| 2026-09-07 | `confirmed_deaths` | 3267 | missing | value absent from counts.csv |
| 2026-09-08 | `confirmed_cases` | 6843 | missing | value absent from counts.csv |
| 2026-09-08 | `confirmed_deaths` | 3310 | missing | value absent from counts.csv |
| 2026-09-09 | `confirmed_cases` | 6942 | missing | value absent from counts.csv |
| 2026-09-09 | `confirmed_deaths` | 3349 | missing | value absent from counts.csv |
| 2026-09-10 | `confirmed_cases` | 7022 | missing | value absent from counts.csv |
| 2026-09-10 | `confirmed_deaths` | 3398 | missing | value absent from counts.csv |
| 2026-09-11 | `confirmed_cases` | 7113 | missing | value absent from counts.csv |
| 2026-09-11 | `confirmed_deaths` | 3437 | missing | value absent from counts.csv |
| 2026-09-12 | `confirmed_cases` | 7200 | missing | value absent from counts.csv |
| 2026-09-12 | `confirmed_deaths` | 3475 | missing | value absent from counts.csv |
| 2026-09-13 | `confirmed_cases` | 7258 | missing | value absent from counts.csv |
| 2026-09-13 | `confirmed_deaths` | 3510 | missing | value absent from counts.csv |
| 2026-09-14 | `confirmed_cases` | 7345 | missing | value absent from counts.csv |
| 2026-09-14 | `confirmed_deaths` | 3545 | missing | value absent from counts.csv |
| 2026-09-15 | `confirmed_cases` | 7404 | missing | value absent from counts.csv |
| 2026-09-15 | `confirmed_deaths` | 3577 | missing | value absent from counts.csv |
| 2026-09-16 | `confirmed_cases` | 7475 | missing | value absent from counts.csv |
| 2026-09-16 | `confirmed_deaths` | 3605 | missing | value absent from counts.csv |
| 2026-09-17 | `confirmed_cases` | 7541 | missing | value absent from counts.csv |
| 2026-09-17 | `confirmed_deaths` | 3639 | missing | value absent from counts.csv |
| 2026-09-18 | `confirmed_cases` | 7614 | missing | value absent from counts.csv |
| 2026-09-18 | `confirmed_deaths` | 3676 | missing | value absent from counts.csv |
| 2026-09-19 | `confirmed_cases` | 7672 | missing | value absent from counts.csv |
| 2026-09-19 | `confirmed_deaths` | 3699 | missing | value absent from counts.csv |
| 2026-09-20 | `confirmed_cases` | 7733 | missing | value absent from counts.csv |
| 2026-09-20 | `confirmed_deaths` | 3732 | missing | value absent from counts.csv |
| 2026-09-21 | `confirmed_cases` | 7773 | missing | value absent from counts.csv |
| 2026-09-21 | `confirmed_deaths` | 3759 | missing | value absent from counts.csv |
| 2026-09-22 | `confirmed_cases` | 7820 | missing | value absent from counts.csv |
| 2026-09-22 | `confirmed_deaths` | 3779 | missing | value absent from counts.csv |
| 2026-09-23 | `confirmed_cases` | 7890 | missing | value absent from counts.csv |
| 2026-09-23 | `confirmed_deaths` | 3799 | missing | value absent from counts.csv |
| 2026-09-24 | `confirmed_cases` | 7946 | missing | value absent from counts.csv |
| 2026-09-24 | `confirmed_deaths` | 3833 | missing | value absent from counts.csv |
| 2026-09-25 | `confirmed_cases` | 7989 | missing | value absent from counts.csv |
| 2026-09-25 | `confirmed_deaths` | 3852 | missing | value absent from counts.csv |
| 2026-09-26 | `confirmed_cases` | 8067 | missing | value absent from counts.csv |
| 2026-09-26 | `confirmed_deaths` | 3901 | missing | value absent from counts.csv |
| 2026-09-27 | `confirmed_cases` | 8116 | missing | value absent from counts.csv |
| 2026-09-27 | `confirmed_deaths` | 3924 | missing | value absent from counts.csv |
| 2026-09-28 | `confirmed_cases` | 8171 | missing | value absent from counts.csv |
| 2026-09-28 | `confirmed_deaths` | 3954 | missing | value absent from counts.csv |
| 2026-09-29 | `confirmed_cases` | 8224 | missing | value absent from counts.csv |
| 2026-09-29 | `confirmed_deaths` | 3982 | missing | value absent from counts.csv |
| 2026-09-30 | `confirmed_cases` | 8300 | missing | value absent from counts.csv |
| 2026-09-30 | `confirmed_deaths` | 4018 | missing | value absent from counts.csv |
| 2026-10-01 | `confirmed_cases` | 8376 | missing | value absent from counts.csv |
| 2026-10-01 | `confirmed_deaths` | 4042 | missing | value absent from counts.csv |
| 2026-10-02 | `confirmed_cases` | 8442 | missing | value absent from counts.csv |
| 2026-10-02 | `confirmed_deaths` | 4080 | missing | value absent from counts.csv |
| 2026-10-03 | `confirmed_cases` | 8544 | missing | value absent from counts.csv |
| 2026-10-03 | `confirmed_deaths` | 4114 | missing | value absent from counts.csv |
| 2026-10-04 | `confirmed_cases` | 8603 | missing | value absent from counts.csv |
| 2026-10-04 | `confirmed_deaths` | 4148 | missing | value absent from counts.csv |
| 2026-10-05 | `confirmed_cases` | 8665 | missing | value absent from counts.csv |
| 2026-10-05 | `confirmed_deaths` | 4178 | missing | value absent from counts.csv |
| 2026-10-06 | `confirmed_cases` | 8728 | missing | value absent from counts.csv |
| 2026-10-06 | `confirmed_deaths` | 4205 | missing | value absent from counts.csv |
| 2026-10-09 | `confirmed_cases` | 8914 | missing | value absent from counts.csv |
| 2026-10-09 | `confirmed_deaths` | 4315 | missing | value absent from counts.csv |
| 2026-10-10 | `confirmed_cases` | 8978 | missing | value absent from counts.csv |
| 2026-10-10 | `confirmed_deaths` | 4336 | missing | value absent from counts.csv |
| 2026-10-11 | `confirmed_cases` | 9066 | missing | value absent from counts.csv |
| 2026-10-11 | `confirmed_deaths` | 4381 | missing | value absent from counts.csv |
| 2026-10-12 | `confirmed_cases` | 9144 | missing | value absent from counts.csv |
| 2026-10-12 | `confirmed_deaths` | 4410 | missing | value absent from counts.csv |
| 2026-10-13 | `confirmed_cases` | 9212 | missing | value absent from counts.csv |
| 2026-10-13 | `confirmed_deaths` | 4441 | missing | value absent from counts.csv |
| 2026-10-14 | `confirmed_cases` | 9277 | missing | value absent from counts.csv |
| 2026-10-14 | `confirmed_deaths` | 4478 | missing | value absent from counts.csv |
| 2026-10-16 | `confirmed_cases` | 9415 | missing | value absent from counts.csv |
| 2026-10-16 | `confirmed_deaths` | 4536 | missing | value absent from counts.csv |
| 2026-10-17 | `confirmed_cases` | 9455 | missing | value absent from counts.csv |
| 2026-10-17 | `confirmed_deaths` | 4561 | missing | value absent from counts.csv |
| 2026-10-18 | `confirmed_cases` | 9552 | missing | value absent from counts.csv |
| 2026-10-18 | `confirmed_deaths` | 4602 | missing | value absent from counts.csv |
| 2026-10-19 | `confirmed_cases` | 9637 | missing | value absent from counts.csv |
| 2026-10-19 | `confirmed_deaths` | 4646 | missing | value absent from counts.csv |
| 2026-10-21 | `confirmed_cases` | 9765 | missing | value absent from counts.csv |
| 2026-10-21 | `confirmed_deaths` | 4727 | missing | value absent from counts.csv |
| 2026-10-24 | `confirmed_cases` | 9964 | missing | value absent from counts.csv |
| 2026-10-24 | `confirmed_deaths` | 4841 | missing | value absent from counts.csv |
| 2026-10-25 | `confirmed_cases` | 10060 | missing | value absent from counts.csv |
| 2026-10-25 | `confirmed_deaths` | 4887 | missing | value absent from counts.csv |
| 2026-10-26 | `confirmed_cases` | 10141 | missing | value absent from counts.csv |
| 2026-10-26 | `confirmed_deaths` | 4928 | missing | value absent from counts.csv |
| 2026-10-27 | `confirmed_cases` | 10193 | missing | value absent from counts.csv |
| 2026-10-27 | `confirmed_deaths` | 4960 | missing | value absent from counts.csv |
| 2026-10-28 | `confirmed_cases` | 10274 | missing | value absent from counts.csv |
| 2026-10-28 | `confirmed_deaths` | 4992 | missing | value absent from counts.csv |
| 2026-10-29 | `confirmed_cases` | 10351 | missing | value absent from counts.csv |
| 2026-10-29 | `confirmed_deaths` | 5026 | missing | value absent from counts.csv |
| 2026-10-30 | `confirmed_cases` | 10414 | missing | value absent from counts.csv |
| 2026-10-30 | `confirmed_deaths` | 5058 | missing | value absent from counts.csv |
| 2026-10-31 | `confirmed_cases` | 10467 | missing | value absent from counts.csv |
| 2026-10-31 | `confirmed_deaths` | 5103 | missing | value absent from counts.csv |
| 2026-11-01 | `confirmed_cases` | 10532 | missing | value absent from counts.csv |
| 2026-11-01 | `confirmed_deaths` | 5126 | missing | value absent from counts.csv |
| 2026-11-03 | `confirmed_cases` | 10668 | missing | value absent from counts.csv |
| 2026-11-03 | `confirmed_deaths` | 5198 | missing | value absent from counts.csv |
| 2026-11-04 | `confirmed_cases` | 10741 | missing | value absent from counts.csv |
| 2026-11-04 | `confirmed_deaths` | 5230 | missing | value absent from counts.csv |
| 2026-11-05 | `confirmed_cases` | 10803 | missing | value absent from counts.csv |
| 2026-11-05 | `confirmed_deaths` | 5267 | missing | value absent from counts.csv |
| 2026-11-06 | `confirmed_cases` | 10878 | missing | value absent from counts.csv |
| 2026-11-06 | `confirmed_deaths` | 5302 | missing | value absent from counts.csv |
| 2026-11-07 | `confirmed_cases` | 10920 | missing | value absent from counts.csv |
| 2026-11-07 | `confirmed_deaths` | 5323 | missing | value absent from counts.csv |
| 2026-11-08 | `confirmed_cases` | 10990 | missing | value absent from counts.csv |
| 2026-11-08 | `confirmed_deaths` | 5354 | missing | value absent from counts.csv |
| 2026-11-09 | `confirmed_cases` | 11042 | missing | value absent from counts.csv |
| 2026-11-09 | `confirmed_deaths` | 5387 | missing | value absent from counts.csv |
| 2026-11-10 | `confirmed_cases` | 11114 | missing | value absent from counts.csv |
| 2026-11-10 | `confirmed_deaths` | 5433 | missing | value absent from counts.csv |
| 2026-11-11 | `confirmed_cases` | 11197 | missing | value absent from counts.csv |
| 2026-11-11 | `confirmed_deaths` | 5471 | missing | value absent from counts.csv |
| 2026-11-12 | `confirmed_cases` | 11254 | missing | value absent from counts.csv |
| 2026-11-12 | `confirmed_deaths` | 5505 | missing | value absent from counts.csv |
| 2026-11-13 | `confirmed_cases` | 11316 | missing | value absent from counts.csv |
| 2026-11-13 | `confirmed_deaths` | 5532 | missing | value absent from counts.csv |
| 2026-11-14 | `confirmed_cases` | 11376 | missing | value absent from counts.csv |
| 2026-11-14 | `confirmed_deaths` | 5568 | missing | value absent from counts.csv |
| 2026-11-15 | `confirmed_cases` | 11432 | missing | value absent from counts.csv |
| 2026-11-15 | `confirmed_deaths` | 5593 | missing | value absent from counts.csv |
| 2026-11-16 | `confirmed_cases` | 11504 | missing | value absent from counts.csv |
| 2026-11-16 | `confirmed_deaths` | 5630 | missing | value absent from counts.csv |
| 2026-11-17 | `confirmed_cases` | 11613 | missing | value absent from counts.csv |
| 2026-11-17 | `confirmed_deaths` | 5678 | missing | value absent from counts.csv |
| 2026-11-18 | `confirmed_cases` | 11680 | missing | value absent from counts.csv |
| 2026-11-18 | `confirmed_deaths` | 5715 | missing | value absent from counts.csv |
| 2026-11-19 | `confirmed_cases` | 11723 | missing | value absent from counts.csv |
| 2026-11-19 | `confirmed_deaths` | 5752 | missing | value absent from counts.csv |
| 2026-11-20 | `confirmed_cases` | 11762 | missing | value absent from counts.csv |
| 2026-11-20 | `confirmed_deaths` | 5775 | missing | value absent from counts.csv |
| 2026-11-21 | `confirmed_cases` | 11821 | missing | value absent from counts.csv |
| 2026-11-21 | `confirmed_deaths` | 5810 | missing | value absent from counts.csv |
| 2026-11-22 | `confirmed_cases` | 11886 | missing | value absent from counts.csv |
| 2026-11-22 | `confirmed_deaths` | 5832 | missing | value absent from counts.csv |
| 2026-11-23 | `confirmed_cases` | 11955 | missing | value absent from counts.csv |
| 2026-11-23 | `confirmed_deaths` | 5867 | missing | value absent from counts.csv |
| 2026-11-24 | `confirmed_cases` | 12021 | missing | value absent from counts.csv |
| 2026-11-24 | `confirmed_deaths` | 5904 | missing | value absent from counts.csv |
| 2026-11-25 | `confirmed_cases` | 12089 | missing | value absent from counts.csv |
| 2026-11-25 | `confirmed_deaths` | 5943 | missing | value absent from counts.csv |
| 2026-11-26 | `confirmed_cases` | 12176 | missing | value absent from counts.csv |
| 2026-11-26 | `confirmed_deaths` | 5978 | missing | value absent from counts.csv |
| 2026-11-27 | `confirmed_cases` | 12254 | missing | value absent from counts.csv |
| 2026-11-27 | `confirmed_deaths` | 6025 | missing | value absent from counts.csv |
| 2026-11-28 | `confirmed_cases` | 12318 | missing | value absent from counts.csv |
| 2026-11-28 | `confirmed_deaths` | 6056 | missing | value absent from counts.csv |
| 2026-11-29 | `confirmed_cases` | 12366 | missing | value absent from counts.csv |
| 2026-11-29 | `confirmed_deaths` | 6082 | missing | value absent from counts.csv |
| 2026-11-30 | `confirmed_cases` | 12426 | missing | value absent from counts.csv |
| 2026-11-30 | `confirmed_deaths` | 6122 | missing | value absent from counts.csv |
| 2026-12-01 | `confirmed_cases` | 12484 | missing | value absent from counts.csv |
| 2026-12-01 | `confirmed_deaths` | 6162 | missing | value absent from counts.csv |
| 2026-12-02 | `confirmed_cases` | 12550 | missing | value absent from counts.csv |
| 2026-12-02 | `confirmed_deaths` | 6209 | missing | value absent from counts.csv |
| 2026-12-03 | `confirmed_cases` | 12617 | missing | value absent from counts.csv |
| 2026-12-03 | `confirmed_deaths` | 6258 | missing | value absent from counts.csv |
| 2026-12-04 | `confirmed_cases` | 12668 | missing | value absent from counts.csv |
| 2026-12-04 | `confirmed_deaths` | 6289 | missing | value absent from counts.csv |
| 2026-12-05 | `confirmed_cases` | 12758 | missing | value absent from counts.csv |
| 2026-12-05 | `confirmed_deaths` | 6332 | missing | value absent from counts.csv |
| 2026-12-06 | `confirmed_cases` | 12840 | missing | value absent from counts.csv |
| 2026-12-06 | `confirmed_deaths` | 6384 | missing | value absent from counts.csv |
| 2026-12-07 | `confirmed_cases` | 12888 | missing | value absent from counts.csv |
| 2026-12-07 | `confirmed_deaths` | 6416 | missing | value absent from counts.csv |
| 2026-12-08 | `confirmed_cases` | 12956 | missing | value absent from counts.csv |
| 2026-12-08 | `confirmed_deaths` | 6445 | missing | value absent from counts.csv |
| 2026-12-09 | `confirmed_cases` | 13037 | missing | value absent from counts.csv |
| 2026-12-09 | `confirmed_deaths` | 6495 | missing | value absent from counts.csv |
| 2026-12-10 | `confirmed_cases` | 13105 | missing | value absent from counts.csv |
| 2026-12-10 | `confirmed_deaths` | 6545 | missing | value absent from counts.csv |
| 2026-12-11 | `confirmed_cases` | 13158 | missing | value absent from counts.csv |
| 2026-12-11 | `confirmed_deaths` | 6575 | missing | value absent from counts.csv |
| 2026-12-12 | `confirmed_cases` | 13210 | missing | value absent from counts.csv |
| 2026-12-12 | `confirmed_deaths` | 6598 | missing | value absent from counts.csv |
| 2026-12-13 | `confirmed_cases` | 13278 | missing | value absent from counts.csv |
| 2026-12-13 | `confirmed_deaths` | 6635 | missing | value absent from counts.csv |
| 2026-12-14 | `confirmed_cases` | 13346 | missing | value absent from counts.csv |
| 2026-12-14 | `confirmed_deaths` | 6678 | missing | value absent from counts.csv |
| 2026-12-15 | `confirmed_cases` | 13392 | missing | value absent from counts.csv |
| 2026-12-15 | `confirmed_deaths` | 6710 | missing | value absent from counts.csv |
| 2026-12-16 | `confirmed_cases` | 13445 | missing | value absent from counts.csv |
| 2026-12-16 | `confirmed_deaths` | 6741 | missing | value absent from counts.csv |
| 2026-12-17 | `confirmed_cases` | 13493 | missing | value absent from counts.csv |
| 2026-12-17 | `confirmed_deaths` | 6767 | missing | value absent from counts.csv |
| 2026-12-18 | `confirmed_cases` | 13566 | missing | value absent from counts.csv |
| 2026-12-18 | `confirmed_deaths` | 6800 | missing | value absent from counts.csv |
| 2026-12-19 | `confirmed_cases` | 13637 | missing | value absent from counts.csv |
| 2026-12-19 | `confirmed_deaths` | 6843 | missing | value absent from counts.csv |
| 2026-12-20 | `confirmed_cases` | 13709 | missing | value absent from counts.csv |
| 2026-12-20 | `confirmed_deaths` | 6879 | missing | value absent from counts.csv |
| 2026-12-21 | `confirmed_cases` | 13759 | missing | value absent from counts.csv |
| 2026-12-21 | `confirmed_deaths` | 6917 | missing | value absent from counts.csv |
| 2026-12-22 | `confirmed_cases` | 13828 | missing | value absent from counts.csv |
| 2026-12-22 | `confirmed_deaths` | 6955 | missing | value absent from counts.csv |
| 2026-12-23 | `confirmed_cases` | 13875 | missing | value absent from counts.csv |
| 2026-12-23 | `confirmed_deaths` | 6974 | missing | value absent from counts.csv |
| 2026-12-24 | `confirmed_cases` | 13946 | missing | value absent from counts.csv |
| 2026-12-24 | `confirmed_deaths` | 7021 | missing | value absent from counts.csv |
| 2026-12-25 | `confirmed_cases` | 14001 | missing | value absent from counts.csv |
| 2026-12-25 | `confirmed_deaths` | 7066 | missing | value absent from counts.csv |
| 2026-12-26 | `confirmed_cases` | 14082 | missing | value absent from counts.csv |
| 2026-12-26 | `confirmed_deaths` | 7114 | missing | value absent from counts.csv |
| 2026-12-27 | `confirmed_cases` | 14141 | missing | value absent from counts.csv |
| 2026-12-27 | `confirmed_deaths` | 7139 | missing | value absent from counts.csv |
| 2026-12-28 | `confirmed_cases` | 14195 | missing | value absent from counts.csv |
| 2026-12-28 | `confirmed_deaths` | 7184 | missing | value absent from counts.csv |
| 2026-12-29 | `confirmed_cases` | 14256 | missing | value absent from counts.csv |
| 2026-12-29 | `confirmed_deaths` | 7239 | missing | value absent from counts.csv |
| 2026-12-30 | `confirmed_cases` | 14324 | missing | value absent from counts.csv |
| 2026-12-30 | `confirmed_deaths` | 7270 | missing | value absent from counts.csv |

## Valeurs manquantes ou ND cote staging

| Date | Champ | Staging | counts.csv |
| --- | --- | --- | --- |
| 2026-05-14 | `suspected_deaths` | staging missing/ND | missing |
| 2026-05-17 | `suspected_deaths` | staging missing/ND | missing |
| 2026-05-22 | `suspected_deaths` | staging missing/ND | missing |
| 2026-05-31 | `suspected_deaths` | staging missing/ND | missing |
| 2026-06-02 | `suspected_deaths` | staging missing/ND | missing |
| 2026-06-03 | `suspected_cases` | staging missing/ND | missing |
| 2026-06-03 | `suspected_deaths` | staging missing/ND | missing |
| 2026-06-04 | `suspected_deaths` | staging missing/ND | missing |
| 2026-06-05 | `suspected_deaths` | staging missing/ND | missing |
| 2026-06-06 | `suspected_deaths` | staging missing/ND | missing |
| 2026-06-07 | `suspected_deaths` | staging missing/ND | 242 |
| 2026-06-08 | `suspected_deaths` | staging missing/ND | missing |
| 2026-06-09 | `suspected_deaths` | staging missing/ND | missing |
| 2026-06-10 | `suspected_deaths` | staging missing/ND | missing |
| 2026-06-15 | `suspected_deaths` | staging missing/ND | missing |
| 2026-06-16 | `suspected_deaths` | staging missing/ND | missing |
| 2026-07-13 | `suspected_deaths` | staging missing/ND | missing |
| 2026-07-15 | `suspected_deaths` | staging missing/ND | missing |
| 2026-07-17 | `suspected_deaths` | staging missing/ND | missing |
| 2026-07-18 | `suspected_deaths` | staging missing/ND | missing |
| 2026-07-19 | `suspected_deaths` | staging missing/ND | missing |
| 2026-07-20 | `suspected_deaths` | staging missing/ND | missing |
| 2026-07-22 | `suspected_deaths` | staging missing/ND | missing |
| 2026-07-23 | `suspected_deaths` | staging missing/ND | missing |
| 2026-07-25 | `suspected_deaths` | staging missing/ND | missing |
| 2026-07-26 | `suspected_deaths` | staging missing/ND | missing |
| 2026-07-27 | `suspected_deaths` | staging missing/ND | missing |
| 2026-07-30 | `suspected_deaths` | staging missing/ND | missing |
| 2026-07-31 | `suspected_deaths` | staging missing/ND | missing |
| 2026-08-01 | `suspected_deaths` | staging missing/ND | missing |
| 2026-08-02 | `suspected_deaths` | staging missing/ND | missing |
| 2026-08-03 | `suspected_deaths` | staging missing/ND | missing |
| 2026-08-04 | `suspected_deaths` | staging missing/ND | missing |
| 2026-08-08 | `suspected_cases` | staging missing/ND | missing |
| 2026-08-08 | `suspected_deaths` | staging missing/ND | missing |
| 2026-08-09 | `suspected_cases` | staging missing/ND | missing |
| 2026-08-09 | `suspected_deaths` | staging missing/ND | missing |
| 2026-08-10 | `suspected_cases` | staging missing/ND | missing |
| 2026-08-10 | `suspected_deaths` | staging missing/ND | missing |
| 2026-08-11 | `suspected_cases` | staging missing/ND | missing |
| 2026-08-11 | `suspected_deaths` | staging missing/ND | missing |
| 2026-08-15 | `suspected_cases` | staging missing/ND | missing |
| 2026-08-15 | `suspected_deaths` | staging missing/ND | missing |
| 2026-08-17 | `suspected_cases` | staging missing/ND | missing |
| 2026-08-17 | `suspected_deaths` | staging missing/ND | missing |
| 2026-08-19 | `suspected_cases` | staging missing/ND | missing |
| 2026-08-19 | `suspected_deaths` | staging missing/ND | missing |
| 2026-08-20 | `suspected_cases` | staging missing/ND | missing |
| 2026-08-20 | `suspected_deaths` | staging missing/ND | missing |
| 2026-08-22 | `suspected_cases` | staging missing/ND | missing |
| 2026-08-22 | `suspected_deaths` | staging missing/ND | missing |
| 2026-08-24 | `suspected_cases` | staging missing/ND | missing |
| 2026-08-24 | `suspected_deaths` | staging missing/ND | missing |
| 2026-08-25 | `suspected_cases` | staging missing/ND | missing |
| 2026-08-25 | `suspected_deaths` | staging missing/ND | missing |
| 2026-08-26 | `suspected_cases` | staging missing/ND | missing |
| 2026-08-26 | `suspected_deaths` | staging missing/ND | missing |
| 2026-08-28 | `suspected_cases` | staging missing/ND | missing |
| 2026-08-28 | `suspected_deaths` | staging missing/ND | missing |
| 2026-08-30 | `suspected_cases` | staging missing/ND | missing |
| 2026-08-30 | `suspected_deaths` | staging missing/ND | missing |
| 2026-08-31 | `suspected_cases` | staging missing/ND | missing |
| 2026-08-31 | `suspected_deaths` | staging missing/ND | missing |
| 2026-09-01 | `suspected_cases` | staging missing/ND | missing |
| 2026-09-01 | `suspected_deaths` | staging missing/ND | missing |
| 2026-09-02 | `suspected_cases` | staging missing/ND | missing |
| 2026-09-02 | `suspected_deaths` | staging missing/ND | missing |
| 2026-09-03 | `suspected_cases` | staging missing/ND | missing |
| 2026-09-03 | `suspected_deaths` | staging missing/ND | missing |
| 2026-09-04 | `suspected_cases` | staging missing/ND | missing |
| 2026-09-04 | `suspected_deaths` | staging missing/ND | missing |
| 2026-09-05 | `suspected_cases` | staging missing/ND | missing |
| 2026-09-05 | `suspected_deaths` | staging missing/ND | missing |
| 2026-09-06 | `suspected_cases` | staging missing/ND | missing |
| 2026-09-06 | `suspected_deaths` | staging missing/ND | missing |
| 2026-09-07 | `suspected_cases` | staging missing/ND | missing |
| 2026-09-07 | `suspected_deaths` | staging missing/ND | missing |
| 2026-09-08 | `suspected_cases` | staging missing/ND | missing |
| 2026-09-08 | `suspected_deaths` | staging missing/ND | missing |
| 2026-09-09 | `suspected_cases` | staging missing/ND | missing |
| 2026-09-09 | `suspected_deaths` | staging missing/ND | missing |
| 2026-09-10 | `suspected_cases` | staging missing/ND | missing |
| 2026-09-10 | `suspected_deaths` | staging missing/ND | missing |
| 2026-09-11 | `suspected_cases` | staging missing/ND | missing |
| 2026-09-11 | `suspected_deaths` | staging missing/ND | missing |
| 2026-09-12 | `suspected_cases` | staging missing/ND | missing |
| 2026-09-12 | `suspected_deaths` | staging missing/ND | missing |
| 2026-09-13 | `suspected_cases` | staging missing/ND | missing |
| 2026-09-13 | `suspected_deaths` | staging missing/ND | missing |
| 2026-09-14 | `suspected_cases` | staging missing/ND | missing |
| 2026-09-14 | `suspected_deaths` | staging missing/ND | missing |
| 2026-09-15 | `suspected_cases` | staging missing/ND | missing |
| 2026-09-15 | `suspected_deaths` | staging missing/ND | missing |
| 2026-09-16 | `suspected_cases` | staging missing/ND | missing |
| 2026-09-16 | `suspected_deaths` | staging missing/ND | missing |
| 2026-09-17 | `suspected_cases` | staging missing/ND | missing |
| 2026-09-17 | `suspected_deaths` | staging missing/ND | missing |
| 2026-09-18 | `suspected_cases` | staging missing/ND | missing |
| 2026-09-18 | `suspected_deaths` | staging missing/ND | missing |
| 2026-09-19 | `suspected_cases` | staging missing/ND | missing |
| 2026-09-19 | `suspected_deaths` | staging missing/ND | missing |
| 2026-09-20 | `suspected_cases` | staging missing/ND | missing |
| 2026-09-20 | `suspected_deaths` | staging missing/ND | missing |
| 2026-09-21 | `suspected_cases` | staging missing/ND | missing |
| 2026-09-21 | `suspected_deaths` | staging missing/ND | missing |
| 2026-09-22 | `suspected_cases` | staging missing/ND | missing |
| 2026-09-22 | `suspected_deaths` | staging missing/ND | missing |
| 2026-09-23 | `suspected_cases` | staging missing/ND | missing |
| 2026-09-23 | `suspected_deaths` | staging missing/ND | missing |
| 2026-09-24 | `suspected_cases` | staging missing/ND | missing |
| 2026-09-24 | `suspected_deaths` | staging missing/ND | missing |
| 2026-09-25 | `suspected_cases` | staging missing/ND | missing |
| 2026-09-25 | `suspected_deaths` | staging missing/ND | missing |
| 2026-09-26 | `suspected_cases` | staging missing/ND | missing |
| 2026-09-26 | `suspected_deaths` | staging missing/ND | missing |
| 2026-09-27 | `suspected_cases` | staging missing/ND | missing |
| 2026-09-27 | `suspected_deaths` | staging missing/ND | missing |
| 2026-09-28 | `suspected_cases` | staging missing/ND | missing |
| 2026-09-28 | `suspected_deaths` | staging missing/ND | missing |
| 2026-09-29 | `suspected_cases` | staging missing/ND | missing |
| 2026-09-29 | `suspected_deaths` | staging missing/ND | missing |
| 2026-09-30 | `suspected_cases` | staging missing/ND | missing |
| 2026-09-30 | `suspected_deaths` | staging missing/ND | missing |
| 2026-10-01 | `suspected_cases` | staging missing/ND | missing |
| 2026-10-01 | `suspected_deaths` | staging missing/ND | missing |
| 2026-10-02 | `suspected_cases` | staging missing/ND | missing |
| 2026-10-02 | `suspected_deaths` | staging missing/ND | missing |
| 2026-10-03 | `suspected_cases` | staging missing/ND | missing |
| 2026-10-03 | `suspected_deaths` | staging missing/ND | missing |
| 2026-10-04 | `suspected_cases` | staging missing/ND | missing |
| 2026-10-04 | `suspected_deaths` | staging missing/ND | missing |
| 2026-10-05 | `suspected_cases` | staging missing/ND | missing |
| 2026-10-05 | `suspected_deaths` | staging missing/ND | missing |
| 2026-10-06 | `suspected_cases` | staging missing/ND | missing |
| 2026-10-06 | `suspected_deaths` | staging missing/ND | missing |
| 2026-10-09 | `suspected_cases` | staging missing/ND | missing |
| 2026-10-09 | `suspected_deaths` | staging missing/ND | missing |
| 2026-10-10 | `suspected_cases` | staging missing/ND | missing |
| 2026-10-10 | `suspected_deaths` | staging missing/ND | missing |
| 2026-10-11 | `suspected_cases` | staging missing/ND | missing |
| 2026-10-11 | `suspected_deaths` | staging missing/ND | missing |
| 2026-10-12 | `suspected_cases` | staging missing/ND | missing |
| 2026-10-12 | `suspected_deaths` | staging missing/ND | missing |
| 2026-10-13 | `suspected_cases` | staging missing/ND | missing |
| 2026-10-13 | `suspected_deaths` | staging missing/ND | missing |
| 2026-10-14 | `suspected_cases` | staging missing/ND | missing |
| 2026-10-14 | `suspected_deaths` | staging missing/ND | missing |
| 2026-10-16 | `suspected_cases` | staging missing/ND | missing |
| 2026-10-16 | `suspected_deaths` | staging missing/ND | missing |
| 2026-10-17 | `suspected_cases` | staging missing/ND | missing |
| 2026-10-17 | `suspected_deaths` | staging missing/ND | missing |
| 2026-10-18 | `suspected_cases` | staging missing/ND | missing |
| 2026-10-18 | `suspected_deaths` | staging missing/ND | missing |
| 2026-10-19 | `suspected_cases` | staging missing/ND | missing |
| 2026-10-19 | `suspected_deaths` | staging missing/ND | missing |
| 2026-10-21 | `suspected_cases` | staging missing/ND | missing |
| 2026-10-21 | `suspected_deaths` | staging missing/ND | missing |
| 2026-10-24 | `suspected_cases` | staging missing/ND | missing |
| 2026-10-24 | `suspected_deaths` | staging missing/ND | missing |
| 2026-10-25 | `suspected_cases` | staging missing/ND | missing |
| 2026-10-25 | `suspected_deaths` | staging missing/ND | missing |
| 2026-10-26 | `suspected_cases` | staging missing/ND | missing |
| 2026-10-26 | `suspected_deaths` | staging missing/ND | missing |
| 2026-10-27 | `suspected_cases` | staging missing/ND | missing |
| 2026-10-27 | `suspected_deaths` | staging missing/ND | missing |
| 2026-10-28 | `suspected_cases` | staging missing/ND | missing |
| 2026-10-28 | `suspected_deaths` | staging missing/ND | missing |
| 2026-10-29 | `suspected_cases` | staging missing/ND | missing |
| 2026-10-29 | `suspected_deaths` | staging missing/ND | missing |
| 2026-10-30 | `suspected_cases` | staging missing/ND | missing |
| 2026-10-30 | `suspected_deaths` | staging missing/ND | missing |
| 2026-10-31 | `suspected_cases` | staging missing/ND | missing |
| 2026-10-31 | `suspected_deaths` | staging missing/ND | missing |
| 2026-11-01 | `suspected_cases` | staging missing/ND | missing |
| 2026-11-01 | `suspected_deaths` | staging missing/ND | missing |
| 2026-11-03 | `suspected_cases` | staging missing/ND | missing |
| 2026-11-03 | `suspected_deaths` | staging missing/ND | missing |
| 2026-11-04 | `suspected_cases` | staging missing/ND | missing |
| 2026-11-04 | `suspected_deaths` | staging missing/ND | missing |
| 2026-11-05 | `suspected_cases` | staging missing/ND | missing |
| 2026-11-05 | `suspected_deaths` | staging missing/ND | missing |
| 2026-11-06 | `suspected_cases` | staging missing/ND | missing |
| 2026-11-06 | `suspected_deaths` | staging missing/ND | missing |
| 2026-11-07 | `suspected_cases` | staging missing/ND | missing |
| 2026-11-07 | `suspected_deaths` | staging missing/ND | missing |
| 2026-11-08 | `suspected_cases` | staging missing/ND | missing |
| 2026-11-08 | `suspected_deaths` | staging missing/ND | missing |
| 2026-11-09 | `suspected_cases` | staging missing/ND | missing |
| 2026-11-09 | `suspected_deaths` | staging missing/ND | missing |
| 2026-11-10 | `suspected_cases` | staging missing/ND | missing |
| 2026-11-10 | `suspected_deaths` | staging missing/ND | missing |
| 2026-11-11 | `suspected_cases` | staging missing/ND | missing |
| 2026-11-11 | `suspected_deaths` | staging missing/ND | missing |
| 2026-11-12 | `suspected_cases` | staging missing/ND | missing |
| 2026-11-12 | `suspected_deaths` | staging missing/ND | missing |
| 2026-11-13 | `suspected_cases` | staging missing/ND | missing |
| 2026-11-13 | `suspected_deaths` | staging missing/ND | missing |
| 2026-11-14 | `suspected_cases` | staging missing/ND | missing |
| 2026-11-14 | `suspected_deaths` | staging missing/ND | missing |
| 2026-11-15 | `suspected_cases` | staging missing/ND | missing |
| 2026-11-15 | `suspected_deaths` | staging missing/ND | missing |
| 2026-11-16 | `suspected_cases` | staging missing/ND | missing |
| 2026-11-16 | `suspected_deaths` | staging missing/ND | missing |
| 2026-11-17 | `suspected_cases` | staging missing/ND | missing |
| 2026-11-17 | `suspected_deaths` | staging missing/ND | missing |
| 2026-11-18 | `suspected_cases` | staging missing/ND | missing |
| 2026-11-18 | `suspected_deaths` | staging missing/ND | missing |
| 2026-11-19 | `suspected_cases` | staging missing/ND | missing |
| 2026-11-19 | `suspected_deaths` | staging missing/ND | missing |
| 2026-11-20 | `suspected_cases` | staging missing/ND | missing |
| 2026-11-20 | `suspected_deaths` | staging missing/ND | missing |
| 2026-11-21 | `suspected_cases` | staging missing/ND | missing |
| 2026-11-21 | `suspected_deaths` | staging missing/ND | missing |
| 2026-11-22 | `suspected_cases` | staging missing/ND | missing |
| 2026-11-22 | `suspected_deaths` | staging missing/ND | missing |
| 2026-11-23 | `suspected_cases` | staging missing/ND | missing |
| 2026-11-23 | `suspected_deaths` | staging missing/ND | missing |
| 2026-11-24 | `suspected_cases` | staging missing/ND | missing |
| 2026-11-24 | `suspected_deaths` | staging missing/ND | missing |
| 2026-11-25 | `suspected_cases` | staging missing/ND | missing |
| 2026-11-25 | `suspected_deaths` | staging missing/ND | missing |
| 2026-11-26 | `suspected_cases` | staging missing/ND | missing |
| 2026-11-26 | `suspected_deaths` | staging missing/ND | missing |
| 2026-11-27 | `suspected_cases` | staging missing/ND | missing |
| 2026-11-27 | `suspected_deaths` | staging missing/ND | missing |
| 2026-11-28 | `suspected_cases` | staging missing/ND | missing |
| 2026-11-28 | `suspected_deaths` | staging missing/ND | missing |
| 2026-11-29 | `suspected_cases` | staging missing/ND | missing |
| 2026-11-29 | `suspected_deaths` | staging missing/ND | missing |
| 2026-11-30 | `suspected_cases` | staging missing/ND | missing |
| 2026-11-30 | `suspected_deaths` | staging missing/ND | missing |
| 2026-12-01 | `suspected_cases` | staging missing/ND | missing |
| 2026-12-01 | `suspected_deaths` | staging missing/ND | missing |
| 2026-12-02 | `suspected_cases` | staging missing/ND | missing |
| 2026-12-02 | `suspected_deaths` | staging missing/ND | missing |
| 2026-12-03 | `suspected_cases` | staging missing/ND | missing |
| 2026-12-03 | `suspected_deaths` | staging missing/ND | missing |
| 2026-12-04 | `suspected_cases` | staging missing/ND | missing |
| 2026-12-04 | `suspected_deaths` | staging missing/ND | missing |
| 2026-12-05 | `suspected_cases` | staging missing/ND | missing |
| 2026-12-05 | `suspected_deaths` | staging missing/ND | missing |
| 2026-12-06 | `suspected_cases` | staging missing/ND | missing |
| 2026-12-06 | `suspected_deaths` | staging missing/ND | missing |
| 2026-12-07 | `suspected_cases` | staging missing/ND | missing |
| 2026-12-07 | `suspected_deaths` | staging missing/ND | missing |
| 2026-12-08 | `suspected_cases` | staging missing/ND | missing |
| 2026-12-08 | `suspected_deaths` | staging missing/ND | missing |
| 2026-12-09 | `suspected_cases` | staging missing/ND | missing |
| 2026-12-09 | `suspected_deaths` | staging missing/ND | missing |
| 2026-12-10 | `suspected_cases` | staging missing/ND | missing |
| 2026-12-10 | `suspected_deaths` | staging missing/ND | missing |
| 2026-12-11 | `suspected_cases` | staging missing/ND | missing |
| 2026-12-11 | `suspected_deaths` | staging missing/ND | missing |
| 2026-12-12 | `suspected_cases` | staging missing/ND | missing |
| 2026-12-12 | `suspected_deaths` | staging missing/ND | missing |
| 2026-12-13 | `suspected_cases` | staging missing/ND | missing |
| 2026-12-13 | `suspected_deaths` | staging missing/ND | missing |
| 2026-12-14 | `suspected_cases` | staging missing/ND | missing |
| 2026-12-14 | `suspected_deaths` | staging missing/ND | missing |
| 2026-12-15 | `suspected_cases` | staging missing/ND | missing |
| 2026-12-15 | `suspected_deaths` | staging missing/ND | missing |
| 2026-12-16 | `suspected_cases` | staging missing/ND | missing |
| 2026-12-16 | `suspected_deaths` | staging missing/ND | missing |
| 2026-12-17 | `suspected_cases` | staging missing/ND | missing |
| 2026-12-17 | `suspected_deaths` | staging missing/ND | missing |
| 2026-12-18 | `suspected_cases` | staging missing/ND | missing |
| 2026-12-18 | `suspected_deaths` | staging missing/ND | missing |
| 2026-12-19 | `suspected_cases` | staging missing/ND | missing |
| 2026-12-19 | `suspected_deaths` | staging missing/ND | missing |
| 2026-12-20 | `suspected_cases` | staging missing/ND | missing |
| 2026-12-20 | `suspected_deaths` | staging missing/ND | missing |
| 2026-12-21 | `suspected_cases` | staging missing/ND | missing |
| 2026-12-21 | `suspected_deaths` | staging missing/ND | missing |
| 2026-12-22 | `suspected_cases` | staging missing/ND | missing |
| 2026-12-22 | `suspected_deaths` | staging missing/ND | missing |
| 2026-12-23 | `suspected_cases` | staging missing/ND | missing |
| 2026-12-23 | `suspected_deaths` | staging missing/ND | missing |
| 2026-12-24 | `suspected_cases` | staging missing/ND | missing |
| 2026-12-24 | `suspected_deaths` | staging missing/ND | missing |
| 2026-12-25 | `suspected_cases` | staging missing/ND | missing |
| 2026-12-25 | `suspected_deaths` | staging missing/ND | missing |
| 2026-12-26 | `suspected_cases` | staging missing/ND | missing |
| 2026-12-26 | `suspected_deaths` | staging missing/ND | missing |
| 2026-12-27 | `suspected_cases` | staging missing/ND | missing |
| 2026-12-27 | `suspected_deaths` | staging missing/ND | missing |
| 2026-12-28 | `suspected_cases` | staging missing/ND | missing |
| 2026-12-28 | `suspected_deaths` | staging missing/ND | missing |
| 2026-12-29 | `suspected_cases` | staging missing/ND | missing |
| 2026-12-29 | `suspected_deaths` | staging missing/ND | missing |
| 2026-12-30 | `suspected_cases` | staging missing/ND | missing |
| 2026-12-30 | `suspected_deaths` | staging missing/ND | missing |

## Baisses de cumul detectees dans le staging

| Champ | Date precedente | Valeur precedente | Date suivante | Valeur suivante | Baisse |
| --- | --- | --- | --- | --- | --- |
| `suspected_cases` | 2026-05-26 | 1077 | 2026-05-27 | 906 | 171 |
| `suspected_cases` | 2026-05-27 | 906 | 2026-05-28 | 349 | 557 |
| `suspected_cases` | 2026-05-29 | 349 | 2026-05-30 | 321 | 28 |
| `suspected_cases` | 2026-05-30 | 321 | 2026-05-31 | 220 | 101 |
| `suspected_cases` | 2026-06-01 | 289 | 2026-06-02 | 206 | 83 |
| `suspected_cases` | 2026-06-02 | 206 | 2026-06-04 | 153 | 53 |
| `suspected_cases` | 2026-06-04 | 153 | 2026-06-05 | 119 | 34 |
| `suspected_cases` | 2026-06-05 | 119 | 2026-06-06 | 117 | 2 |
| `suspected_cases` | 2026-06-06 | 117 | 2026-06-07 | 94 | 23 |
| `suspected_cases` | 2026-06-08 | 138 | 2026-06-09 | 119 | 19 |
| `suspected_cases` | 2026-06-11 | 168 | 2026-06-13 | 136 | 32 |
| `suspected_cases` | 2026-06-15 | 235 | 2026-06-16 | 192 | 43 |
| `suspected_cases` | 2026-06-16 | 192 | 2026-06-17 | 151 | 41 |
| `suspected_cases` | 2026-06-18 | 238 | 2026-06-19 | 162 | 76 |
| `suspected_cases` | 2026-06-21 | 202 | 2026-06-22 | 131 | 71 |
| `suspected_cases` | 2026-06-25 | 265 | 2026-06-27 | 239 | 26 |
| `suspected_cases` | 2026-06-29 | 309 | 2026-06-30 | 301 | 8 |
| `suspected_cases` | 2026-06-30 | 301 | 2026-07-01 | 150 | 151 |
| `suspected_cases` | 2026-07-02 | 213 | 2026-07-03 | 185 | 28 |
| `suspected_cases` | 2026-07-04 | 354 | 2026-07-05 | 135 | 219 |
| `suspected_cases` | 2026-07-07 | 304 | 2026-07-08 | 227 | 77 |
| `suspected_cases` | 2026-07-11 | 299 | 2026-07-13 | 268 | 31 |
| `suspected_cases` | 2026-07-15 | 389 | 2026-07-17 | 236 | 153 |
| `suspected_cases` | 2026-07-17 | 236 | 2026-07-18 | 192 | 44 |
| `suspected_cases` | 2026-07-20 | 322 | 2026-07-22 | 318 | 4 |
| `suspected_cases` | 2026-07-22 | 318 | 2026-07-23 | 315 | 3 |
| `suspected_cases` | 2026-07-25 | 340 | 2026-07-26 | 326 | 14 |
| `suspected_cases` | 2026-07-26 | 326 | 2026-07-27 | 321 | 5 |
| `suspected_cases` | 2026-07-30 | 374 | 2026-07-31 | 321 | 53 |
| `suspected_cases` | 2026-07-31 | 321 | 2026-08-01 | 227 | 94 |
| `suspected_cases` | 2026-08-03 | 301 | 2026-08-04 | 270 | 31 |
| `suspected_deaths` | 2026-05-26 | 246 | 2026-05-27 | 223 | 23 |
| `suspected_deaths` | 2026-06-01 | 242 | 2026-06-11 | 64 | 178 |
| `suspected_deaths` | 2026-06-11 | 64 | 2026-06-13 | 49 | 15 |
| `suspected_deaths` | 2026-06-14 | 54 | 2026-06-17 | 35 | 19 |
| `suspected_deaths` | 2026-06-18 | 54 | 2026-06-19 | 47 | 7 |
| `suspected_deaths` | 2026-06-19 | 47 | 2026-06-20 | 30 | 17 |
| `suspected_deaths` | 2026-06-21 | 60 | 2026-06-22 | 44 | 16 |
| `suspected_deaths` | 2026-06-23 | 45 | 2026-06-24 | 40 | 5 |
| `suspected_deaths` | 2026-06-25 | 77 | 2026-06-27 | 70 | 7 |
| `suspected_deaths` | 2026-06-30 | 90 | 2026-07-01 | 41 | 49 |
| `suspected_deaths` | 2026-07-04 | 110 | 2026-07-05 | 23 | 87 |
| `suspected_deaths` | 2026-07-07 | 92 | 2026-07-08 | 60 | 32 |

## Points de vigilance editoriale

- Les deces confirmes et les deces suspects restent deux series separees. Aucune ligne de ce rapport ne doit etre transformee en champ generique `deaths`.
- Les valeurs `ND` signifient non rapporte, pas zero.
- Les baisses des series suspectes peuvent correspondre a des reclassements, revisions ou changements de definition ; elles demandent une note avant integration.
- Les baisses des series confirmees doivent etre arbitrees avant toute reprise, sauf correction retroactive explicite.
- Les ecarts avec les donnees actuellement validees ne doivent pas etre resolus automatiquement. Ils doivent passer par validation humaine.

## Decision pour la suite

Ce rapport ne valide aucune ligne pour `counts.csv`. Si les ecarts sont acceptes, l'integration editoriale doit etre faite dans une etape separee.
