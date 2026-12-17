# Заставка (видео под бренд)

Заставка Mini App («Бесплатная карта прямо в Telegram») — короткое видео (≈200 КБ, 3,2 с, 60 к/с, H.264), отрендеренное из `stage.html`. Анимация одна на все бренды: карта вылетает снизу, делает два оборота, блик. Меняется только оформление карты.

Нужны: `pip install playwright && playwright install chromium`, ffmpeg.

## Бренд с логотипом (как OctPay Card)
```
python3 render.py --name "OctPay Card" --accent 6D4AFF \
  --logo ../../img/brand/octpay.svg \          # плитка логотипа (с фоном)
  --wmark ../../img/brand/octpay-mark.svg \    # знак без фона, белый — водяной знак на карте
  --cardbg "radial-gradient(130% 120% at 12% 8%,#7B5CFF 0%,#3A2799 100%)" \
  --out ../../intro
```

## Бренд без логотипа (буква + цвет кнопки)
```
python3 render.py --name "Aboba Card" --mark A --accent 6D4AFF --out ../../intro-aboba
```

На выходе `<out>.mp4` и `<out>.jpg` (последний кадр — постер, если телефон не дал автозапуск).

- `intro.mp4` — заставка бренда по умолчанию (сейчас OctPay Card).
- Другие бренды в драфте: `?name=…&intro=intro-aboba.mp4`.
- White Label: рендерить при сохранении бренда в админке (логотип, знак, цвет карты берутся из настроек бренда) и отдавать ссылку на видео бренда.
