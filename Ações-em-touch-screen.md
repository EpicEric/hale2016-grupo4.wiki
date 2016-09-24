## Map para teclado

Chamar `map_touch_init()` em `Create` e `map_touch_control(key_id)` em `Draw GUI`. Toques dentro da bounding box do objeto gerarão a tecla `key_id`.

## Swipe

Criar uma instância de `swipe_control` na cena e chamar `swipe_check()` quando quiser verificar por swipe (provavelmente em um evento `Global Left Released`). Se houver swipe, a função `swipe_direction` retorna uma direção ("up", "left", "down", "right").