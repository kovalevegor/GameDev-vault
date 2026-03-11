---
tags:
  - template
  - gamedesign
  - article
date_note:
cover: "[[]]"
---
```html
<p align="center">
  <img src="image_here.png" width="800">
</p>
```

```html
<img src="image_here.png" width="300" align="left" style="margin: 0 15px 15px 0;">
Тут текст, который будет обтекать картинку слева. Можно писать много текста, и он будет обходить изображение справа.
```

```html
<img src="image_here.png" width="300" align="right" style="margin: 0 0 15px 15px;">
Тут текст, который будет обтекать картинку справа. Всё будет красиво уходить влево.
```

```html
<div style="text-align: center;">
  <img src="image_here.png" width="300" style="float:none; display:inline-block; margin: 0 15px;">
</div>

Тут текст сверху, а ниже будет идти по обе стороны картинки.
```

```html
<div style="display: flex; gap: 10%; justify-content: center; align-items: center;">
    <img src="image1.jpg" alt="" style="max-width: 45%; height: auto;">
    <img src="image2.jpg" alt="" style="max-width: 45%; height: auto;">
</div>

Два изображения в ряд
```
# sources
