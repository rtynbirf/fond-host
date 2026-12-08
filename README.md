<!--ФОРЖ:МУЗА:НАЧАЛО-->
<div align="center">
  <img src="https://cdn.jsdelivr.net/gh/rtynbirf/fond-host@main/repo-muse.svg" width="100%" alt="Муза fond-host: мастерская КУЗНЯ ПОЛИМАТ, кузня ПОЛИМАТ, раунд 12 · REVE=РЕВО" />
  <br/>
  <img src="https://cdn.jsdelivr.net/gh/rtynbirf/fond-host@main/forge-divider.svg" width="62%" alt="делитель мастерской КУЗНЯ ПОЛИМАТ" />
</div>
<!--ФОРЖ:МУЗА:КОНЕЦ-->

<!--ФОРЖ:ПАСПОРТ:НАЧАЛО-->
<div align="center">
  <img src="revo-page.svg" width="100%" alt="РЕВО-паспорт страницы fond-host в каноне ORNAMENTAL MYTHO-REALISM: орнаментальная решётка, медальон-миф, строение файлов, лексикон — по фактическому контенту" />
</div>

| ФАЙЛОВ | ПАПОК | КОММИТОВ | ОБНОВЛЕНО | РЕЛИЗОВ |
|---:|---:|---:|---|---:|
| 44 | 8 | 188 | 2026-12-08 | 1 |
<!--ФОРЖ:ПАСПОРТ:КОНЕЦ-->

# fond-host

<div align="center">

<a href="https://github.com/rtynbirf/fond-host"><img src="banner.png" width="100%" alt="fond-host — штандарт мастерской в каноне ORNAMENTAL MYTHO-REALISM"></a>

</div>





# fond-host

<div align="center">

<a href="https://github.com/rtynbirf/fond-host"><img src="banner.png" width="100%" alt="fond-host — штандарт мастерской в каноне ORNAMENTAL MYTHO-REALISM"></a>

</div>





# fond-host

<p align="center"><img src="https://cdn.jsdelivr.net/gh/rtynbirf/fond-host@main/.github/social-preview.png" alt="fond-host" width="100%"></p>

<div align="center">

<a href="https://github.com/rtynbirf/fond-host"><img src="banner.png" width="100%" alt="fond-host — штандарт мастерской в каноне ORNAMENTAL MYTHO-REALISM"></a>

</div>

<div align="center">
  <img src="https://cdn.jsdelivr.net/gh/rtynbirf/fond-host@main/banner.png" width="100%" alt="РЕВО-паспорт fond-host" />
</div>





# fond-host — CORS-хост минус-фонда дома

Единая роль тела: отдавать `minus/**` (чистый-минус 63 mp3, сборник 7 mp3 + ПАСПОРТ,
prosto-lubi) с заголовком `access-control-allow-origin: *`, чтобы лестница фонда
плееров дома (СИНГУЛЯР_01 и родня) жила кросс-доменно (Н-10 · ADR-0007).

- **Источник**: `rtynbirf/singulyar` ветка `minus-fond` (593 МБ, 72 файла).
- **Механика**: диспатч-воркфлоу материализует ветку в выкладку Pages (серверная
  загрузка — CORS в ней не участвует) и печатает `SHA256SUMS.txt` прямо в выкладке.
- **Приёмка**: проба `206 + ACAO` на живом файле (шаг «Приёмка прод» в воркфлоу).
- **Почему не релизные ассеты**: те не отдают ACAO (TH-AUDIO-44b, WebAudio-тишина,
  проба ×30).
- **Почему отдельное тело**: у выкладки singulyar свой бюджет Pages ≤ 1 ГБ при
  голосе 459 МБ (срез №3); здесь свой бюджет — фонд 593 МБ. LFS-квота не тратится.
- **Запуск**: только `workflow_dispatch` (запуск — СОБЫТИЕ, никогда — расписание).

База: `rtynbirf/repo-doctrine` + аккаунт-уровневые правила `rtynbirf/khozyain`.

<!--ФОРЖ:ПОДВАЛ-->
