# Фото — правила и папки Drive

Вынесено из [README.md](../README.md) 18.12.2026 (лимит размера описания).

## 2. Фото — правила

- **Имя файла = номенклатура из 1С + `.jpg`**, точь-в-точь. Второе и следующие фото — «<имя> 2.jpg» … «<имя> 6.jpg».
- Два файла с одинаковым полным именем — побеждает **более новый** (`scanFolder_`). Файлы папки смотрятся раньше подпапок.
- Запасной поиск по цифрам артикула (`artDigits_`) может подставить чужое фото товару без фото — помнить.
- Порядок фото: карточка владельца первая → образец декора (вертикально) → интерьер. Нет карточки — образец главный.
- Замена: сначала новый файл, потом старый — в архив **вне** «Каталога», потом «Обновить сейчас». Не удалять.
- Файлы владельца приложение не может переименовать или переместить — только `copy_file` под нужным именем.
  Свои файлы — `create_file` с `sha256:<хэш>:<путь>`, переименование `update_file`.
- PNG 1+ МБ → JPG 1080 px, качество 85. Карточки — формат 3:4 (ячейка каталога обрезает по 3:4).
- Источники: сначала официальные сайты завода; магазины — только с разрешения владельца и со строгой сверкой
  (код + название + цвет; где можно — второй магазин). Защиту от ботов не обходить. Список сайтов — `SOURCES.md`
  в репозитории `product-card-generator`.

### Папки Drive

| Папка | ID |
|---|---|
| Каталог (корень) | `1rsAAa7mngASsJ-kDwgLT69rKPP-wMGyO` |
| Ламинат → Эггер Гагарин | `1CiBE9hCecrKk61jLaNToG5KxDgUp_vwS` |
| Ламинат → Свисс Кроно | `1l20s-XtnfznPF_dHxQvv2aIThk6i4cAX` |
| Ламинат → Кроношпан Егорьевск | `1EAvxTEKz0Ft9rfKq1G-bF0eIS-xv2KXz` |
| Ламинат → Кроношпан Сморгонь | `1S42KoeNE302MR4ErzKL-aKx0GhNRfOJc` |
| Ламинат → caravan | `1qyGf7LezDFBOvzTIIXO6fYeRqZgcpSP2` |
| Ламинат → AGT | `1Rm_4vKnPvrEV81UNmjKC2V05shq0_WBI` |
| Ламинат → Ultrafloor | `1Yam1gXmgy4pDE7PsAfaln7yIafv0q78n` |
| Ламинат → Бамонт | `1DtpSeqfcbSn2Z_GQmqWYmEitC175f5x7` |
| Ламинат → Кронопол | `1tYSJ8Tm7e4uD_w3_lC4Jlev4Xyl4CEBO` |
| Ламинат → Кронотекс | `1Rm-s2vOnOdlc1Qw2TQKJAIRxZrcpTd9o` |
| Ламинат → Melodia | `1MQtT89pT7G1ZLTWx5JkVo2xQsNl-EJwf` |
| Ламинат → Korta | `1xPsNV94i8IM_mzoZZPEtibsuYyhwZ_qS` (пустая, ждёт фото) |
| Egger Pro 23 — карточки владельца | `1zybutYODMpKy0T9VyXvchQZvnid7JHd_` |
| SPC | `1dMrW5uZ_44SNERC_Jf9V1NlfroRWwNo7` |
| Подложка → Солид | `1vYc3a025o2zO5e7rqPwde_4gxPLsIUW_` |
| Подложка → Stavia | `19uP-oDMHTI2XgzZtxWaIqq2yshNukbgZ` |
| Плинтуса → Солид | `1dI-Ym0ityQ0kGT6-DcWfxUYNpB4sZbS4` |
| Пороги | `1sokIe1gH50T5vWzWsNvrgWqxveliN-gJ` |
| Пороги → Эко Пробка | `1cp0I3rCog-z8wBkcaF2IGxPolG2bsHwI` |
| Стеновые панели → AGT | `1A9YDpQISrPUnsLBYQnDU5s3MST_XLITA` |
| Стеновые панели → Frente | `1ts5VJXtdPe8LHQA08i0NR4huhh12lmm6` |
| Двери | `1uK2CnGW6NKvAbjVhS-1pA1VMMwbKGneH` |
| Двери → Portika → Фото завода | `1zd2XSJwFSBTWV1PdgRr_ubgId5f-FwXD` |
| Двери → Zadoor → Фото завода | `1ptrGhnWbMDDPsLzzMoq9077BI8mWd7Fl` |

Архивы (вне «Каталога»): `1TYnt13xxrdQXEPz9GNsNuxJUM9X1Arc8` (17.11), `1TdIXdprgczTz2XCCx1x55pJhq7Hoe-jv` (Eversense),
`1X0nRbo-tFVy_8PXEHrweQRPkcdQA3ss1` (образцы декоров и прочее), `1zsJ0V0PHMO9IiqwJi2cZcocIqzsjBOLw` (вырезки дверей).
