# Entregable — Laboratorio extra S13: el carrito revisado por pruebas

**Alumno:** Ian Rau (Ian1709)
**Correo:** ian.rau.1721@gmail.com
**Repositorio del equipo:** <https://github.com/Ian1709/Lab13-extra-Desarrollo_Empresarial>
**Repositorio base:** <https://github.com/Hellscythe25/dae-s13-carrito-con-ia>
**Fecha:** diciembre de 2026
**Entorno:** Windows 11, Python 3.14.3, Django 6.1.4, SQLite.

> Convención: las rutas `evidencias/...` contienen la salida real de los comandos ejecutados.
> El código del carrito del equipo está en `shop/cart_team.py`; el de la IA, ya corregido, en
> `shop/cart_ai.py`.

---

## 1. Puesta en marcha, reglas de la tienda y línea base

### 1.1 Comandos de instalación

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe manage.py migrate
.\.venv\Scripts\python.exe manage.py seed_shop
.\.venv\Scripts\python.exe manage.py test
```

`migrate` aplicó contenttypes, sessions y shop; `seed_shop` cargó los 8 productos fijos.
La evidencia está en `evidencias/paso01_baseline_skeleton.txt`.

### 1.2 Las reglas del README, con mis palabras

| Regla | Qué dice (resumen propio) |
|---|---|
| **Dinero** | Todo importe se calcula con `Decimal`, nunca con `float`. Se redondea al céntimo con la regla *half-up*: si la tercera cifra decimal es 5 o más, el céntimo sube (0,845 → 0,85). |
| **Precio** | El precio lo pone el catálogo del servidor. La petición del cliente no puede traer precio; si lo trae, se ignora. |
| **Cantidad** | Es un entero mayor o igual a 1. Si se intenta quitar más de lo que hay, la línea queda en cero y se borra: nunca puede quedar una cantidad negativa. |
| **Existencias** | La suma de lo que ya está en el carrito más lo que se agrega no puede superar el stock. Al pagar se vuelve a comprobar. El stock nunca puede quedar negativo. |
| **Cupón** | Un solo cupón por carrito. `BIENVENIDA10` descuenta 10 % del subtotal; `MENOS20` descuenta S/ 20 sin pasar del subtotal. Aplicar otro cupón, o el mismo otra vez, **reemplaza** al anterior: no se acumula. |
| **Totales** | `subtotal` = suma de precio × cantidad; `descuento` según el cupón; `igv` = 18 % de (subtotal − descuento); `total` = (subtotal − descuento) + igv, redondeando cada parte. |

### 1.3 Resumen de la línea base

Salida real del esqueleto (antes de implementar `cart_team.py`):

```
Ran 67 tests in 0.123s
FAILED (failures=2, errors=67)
```

Las **2 fallas** visibles son exactamente las dos pruebas de auditoría que hacen *replay*:

- `test_replay_of_a_consistent_cart_matches_your_cart`
- `test_replay_of_the_rounding_cart_matches_your_cart`

Ambas fallan con `REPLAY_UNAVAILABLE` porque intentan reconstruir el carrito con
`cart_team.Cart`, que todavía lanza `NotImplementedError`. El número de *errors* (67)
incluye cada `subTest` fallido como una entrada separada; por eso supera el total de 67
métodos de prueba.

**¿Por qué pasan las pruebas de auditoría?** Porque `shop/audit.py` viene implementado y
no depende del carrito del equipo, salvo cuando se usa `replay=True`. Las 7 pruebas de
`test_audit.py` que no hacen replay comprueban que el auditor detecta los defectos
sembrados en los JSON de `carts/` (`PRICE_MISMATCH`, `OVER_STOCK`, `BAD_QTY`,
`MULTIPLE_COUPONS`, `TOTAL_MISMATCH`). Pasan aunque el carrito esté vacío de lógica porque
el auditor usa el catálogo y la fórmula de referencia de `shop/domain.py`, no el carrito.
Las 2 que sí hacen replay fallan porque el carrito del equipo aún no existe.

---

## 2. Lectura de `shop/domain.py`, `shop/cart_team.py` y `shop/impl.py`

### 2.1 ¿Por qué el carrito trabaja con datos puros y no con el modelo de Django?

Porque las reglas de negocio deben poder probarse **sin base de datos**. `domain.py` define
`Product` como un `dataclass` puro (sku, nombre, precio, stock) y `Line` como otro dato puro;
el carrito solo recibe un diccionario `sku -> Product`. El modelo Django y la sesión viven en
la frontera HTTP (`shop/catalog.py`, `shop/views.py`), que traduce la tabla `Product` al
`Product` puro con `catalog_from_db()`. Así las pruebas, la auditoría y el replay son rápidos,
deterministas y no dependen de migraciones ni de SQLite; la lógica es la misma que usará la
tienda real y se puede ejecutar en cualquier implementación (equipo, IA, solución del docente).

### 2.2 ¿Qué guarda `_qty`?

`_qty` es un diccionario `sku -> cantidad` en orden de inserción. Guarda **solo la cantidad
entera** que el cliente quiere de cada producto. No guarda precios, nombres ni stock: eso se
consulta al catálogo cuando hace falta (`lines()`). `to_state()` lo serializa para la sesión y
`from_state()` lo reconstruye, descartando SKUs que ya no existen en el catálogo.

### 2.3 ¿Por qué el precio no se guarda en el carrito?

Porque el precio es una decisión del servidor/catálogo, no del cliente. Si el carrito guardara
un precio por línea, ese valor podría quedar viejo, manipularse o depender de lo que mandó el
cliente. `lines()` lee siempre `self._catalog[sku].price`; el carrito solo recuerda cantidades
y cupón. Esto hace que el precio tenga una única fuente de verdad y que un cambio de catálogo
se refleje sin migrar carritos viejos.

### 2.4 ¿Qué hace `shop/impl.py` con `SHOP_MODE`?

`impl.py` lee la variable de entorno `SHOP_MODE` (por defecto `team`), valida que sea una de
`team`, `ai` o `solutions` y con `importlib.import_module` carga el módulo correspondiente en
`shop.impl.cart`. Las pruebas, la API y la auditoría importan siempre `from shop.impl import
cart`, así que el mismo código se ejecuta contra el carrito del equipo, el de la IA o la
solución del docente sin tocar archivos. Si el modo no existe, lanza `RuntimeError`; si el
módulo no está en esa copia, también.

---

## 3. Métodos `add`, `remove`, `lines` y validación de cantidades (carrito del equipo)

La implementación está en `shop/cart_team.py`. La validación `_check_qty` rechaza `bool`
(porque `True` es un entero en Python), cualquier cosa que no sea `int` y cualquier valor
menor que 1. `add` comprueba que el SKU exista y que la cantidad ya acumulada más la nueva no
supere el stock; `remove` borra la línea si la cantidad llega a cero o menos; `lines` devuelve
`Line` en orden de inserción con el precio del catálogo.

Evidencia: `evidencias/paso03_test_lines.txt` → **Ran 15 tests, OK**.

**¿Por qué `remove` borra la línea cuando la cantidad llega a cero?** Porque una línea con
cantidad cero no representa nada que el cliente quiera comprar; dejarla viva ensuciaría el
resumen, los totales y la persistencia. Además, la regla dice que nunca debe quedar una
cantidad negativa, así que si se quita de más se recorta a cero y se elimina.

**¿Qué ocurriría con el total si quedara una cantidad negativa?** `Line.total` calcularía
`unit_price * qty` con `qty` negativa y restaría dinero del subtotal. Un carrito con 1 teclado
a 189,00 y −3 mousepads a 8,45 daría un subtotal de 189,00 − 25,35 = 163,65 en vez de 189,00;
el descuento y el IGV se calcularían sobre una base falsa y la tienda podría cobrar de menos
(o incluso un total negativo si la cantidad negativa es grande). Es un error de dinero, no
solo de visualización.

---

## 4. Acumulación en `add`, existencias y `checkout`

`add` usa `new_qty = self._qty.get(sku, 0) + qty` y compara `new_qty > product.stock`; si no
cabe, lanza `OutOfStock` **antes** de modificar el carrito. `checkout` primero comprueba que
el carrito no esté vacío, luego recorre **todas** las líneas y verifica `qty <= stock`, y solo
si todas pasan descuenta el stock, vacía cantidades y cupón y devuelve el resumen. Si alguna
falla, no descuenta nada y el carrito se conserva.

Evidencia: `evidencias/paso04_test_stock.txt` → **Ran 10 tests, OK**.

**¿Por qué el pago comprueba otra vez las existencias si `add` ya lo hizo?** Porque entre el
`add` y el `checkout` puede pasar tiempo y puede haber otros clientes. El stock que se leyó al
agregar no es una reserva: otro cliente puede haber comprado las últimas unidades, o el
catálogo puede haber cambiado. El `checkout` es el punto en el que se cobra y se descuenta
inventario; es la última oportunidad de decir «ya no hay» sin haber cobrado ni dejado stock
negativo. Sin esa segunda comprobación, el carrito podría haber sido válido al agregar y ser
inválido al pagar.

**¿Qué pasaría si dos clientes pagan las últimas unidades al mismo tiempo?** Si ambos leen el
mismo stock y ninguno bloquea la fila, los dos pueden pasar la comprobación y los dos
descontar: el stock termina negativo o se pierde una venta. En una tienda real esto se
resuelve con una transacción y un bloqueo/actualización condicional, por ejemplo
`UPDATE product SET stock = stock - qty WHERE sku = ... AND stock >= qty` y comprobar que se
actualizó una fila, o `SELECT ... FOR UPDATE` dentro de la transacción. El laboratorio usa
`transaction.atomic()` en la vista y el `CHECK` de `PositiveIntegerField` como última defensa,
pero SQLite no ofrece el mismo bloqueo de fila que PostgreSQL; para producción hay que
serializar la operación. La regla importante es: **comprobar y descontar deben ser una sola
operación atómica**, no dos pasos separados.

---

## 5. `float` frente a `Decimal`

Comandos ejecutados en el intérprete (salida real en `evidencias/paso05_float_vs_decimal.txt`):

```python
>>> 0.1 + 0.2
0.30000000000000004
>>> from decimal import Decimal
>>> Decimal("0.1") + Decimal("0.2")
Decimal('0.3')
>>> round(0.845, 2)
0.84
>>> from decimal import ROUND_HALF_UP
>>> Decimal("0.845").quantize(Decimal("0.01"), rounding=ROUND_HALF_UP)
Decimal('0.85')
```

Los cuatro resultados son:

1. `0.1 + 0.2 = 0.30000000000000004`
2. `Decimal("0.1") + Decimal("0.2") = 0.3`
3. `round(0.845, 2) = 0.84`
4. `Decimal("0.845").quantize(Decimal("0.01"), rounding=ROUND_HALF_UP) = 0.85`

**¿Por qué un `float` no puede guardar 0,845?** Porque un `float` de Python es un binario
IEEE-754 de 64 bits: guarda una suma de potencias de 2, no una fracción decimal exacta. 0,845
no tiene representación binaria finita, así que se almacena el valor más cercano, que queda
ligeramente por debajo de 0,845. Al redondear se ve ese error. Además, `round()` de Python usa
*redondeo bancario* (a la mitad, al par): por eso 0,845 termina en 0,84. La tienda no usa
`round()`; usa `Decimal` y `ROUND_HALF_UP`, que sí redondea la mitad hacia arriba y da 0,85.
Para el dinero se usa `money()` de `shop/domain.py`.

---

## 6. `subtotal`, `discount`, `igv`, `total` y `summary` con `Decimal`

Implementados en `shop/cart_team.py` con `money()` y constantes de `shop/domain.py`. Evidencia:
`evidencias/paso06_test_totals.txt` → **Ran 10 tests, OK**.

Cálculo manual del carrito de **un mousepad (`PAD-01`, S/ 8,45) con `BIENVENIDA10`**:

| Paso | Operación | Resultado |
|---|---|---:|
| Subtotal | 8,45 × 1 | **8,45** |
| Descuento 10 % | 8,45 × 10 / 100 = 0,845 → half-up | **0,85** |
| Base | 8,45 − 0,85 | **7,60** |
| IGV 18 % | 7,60 × 0,18 = 1,368 → half-up | **1,37** |
| Total | 7,60 + 1,37 | **8,97** |

La prueba `test_the_discount_rounds_half_up` espera exactamente `discount = 0.85` y
`total = 8.97`; coincide. La comprobación con `reference_totals` está en
`evidencias/paso06_calculo_manual.txt`:

```
subtotal = 8.45
descuento 10% = 0.845 -> half-up = 0.85
base = 7.60
IGV 18% = 1.3680 -> half-up = 1.37
total = 8.97
```

---

## 7. `apply_coupon`: un solo cupón, reemplazo e idempotencia

`apply_coupon` hace `str(code or "").strip().upper()`, valida contra `COUPONS` y guarda un
único `self._coupon`; si el código no existe lanza `InvalidCoupon` sin cambiar nada. Evidencia:
`evidencias/paso07_test_coupons.txt` → **Ran 9 tests, OK**.

**Doble clic en «Aplicar cupón»:** la primera llamada guarda `BIENVENIDA10`; la segunda vuelve
a validar el mismo código y lo asigna otra vez al mismo campo `_coupon`. El descuento se
calcula una sola vez porque solo hay un cupón guardado; el resultado es idéntico al de un solo
clic (idempotente). Si la tienda acumulara cupones en una lista y sumara todos, el doble clic
descontaría 10 % dos veces (20 %), el cliente pagaría de menos y la tienda perdería dinero.
Por eso la regla es **reemplazar, no acumular**.

---

## 8. `add_from_payload`: traducir el cuerpo de la petición sin confiar en él

`add_from_payload(cart, payload)` comprueba que `payload` sea un `dict` y que `payload["sku"]`
sea un `str`; si no, lanza `CartError` (la API lo traduce a 400). Luego llama
`cart.add(payload["sku"], payload.get("qty", 1))`: **nunca lee `price` ni `unit_price`**.
Evidencia: `evidencias/paso08_test_api.txt` → **Ran 14 tests, OK**.

**¿Por qué el precio no puede venir del cliente?** Porque el cliente es una frontera de
confianza no confiable: podría mandar `price: 0.01` o un precio negativo y pagar casi nada.
El precio es un dato del negocio que decide el catálogo; aceptarlo del cliente rompe la
contabilidad, el IGV, los descuentos y la auditoría. Si viniera del cliente, la tienda cobraría
lo que el atacante quisiera, el test `test_the_price_comes_from_the_catalog_not_from_the_client`
fallaría (espera 2499.90 y recibiría 0.01) y la auditoría marcaría `PRICE_MISMATCH` y
`TOTAL_MISMATCH`. Es un fallo de **seguridad y de integridad del negocio**, no solo de formato.

---

## 9. Servidor y tres llamadas manuales a la API

Servidor levantado con:

```powershell
.\.venv\Scripts\python.exe manage.py runserver 127.0.0.1:8000 --noreload
```

Las tres llamadas se hicieron con una sesión de PowerShell (cookie de sesión) para que el
carrito se mantenga entre peticiones. Evidencia completa: `evidencias/paso09_api_manual.txt`.

### Llamada 1 — agregar un producto

```powershell
Invoke-RestMethod -Method Post -Uri http://127.0.0.1:8000/api/cart/items/ `
  -ContentType application/json -Body '{"sku":"MOU-01","qty":2}' -WebSession $session
```

Respuesta (201):

```json
{
  "lines": [{"sku": "MOU-01", "name": "Mouse inalámbrico", "unit_price": "39.90", "qty": 2, "line_total": "79.80"}],
  "coupon": null,
  "subtotal": "79.80",
  "discount": "0.00",
  "igv": "14.36",
  "total": "94.16"
}
```

### Llamada 2 — aplicar el cupón

```powershell
Invoke-RestMethod -Method Post -Uri http://127.0.0.1:8000/api/cart/coupon/ `
  -ContentType application/json -Body '{"code":"BIENVENIDA10"}' -WebSession $session
```

Respuesta:

```json
{
  "lines": [{"sku": "MOU-01", "name": "Mouse inalámbrico", "unit_price": "39.90", "qty": 2, "line_total": "79.80"}],
  "coupon": "BIENVENIDA10",
  "subtotal": "79.80",
  "discount": "7.98",
  "igv": "12.93",
  "total": "84.75"
}
```

### Llamada 3 — pagar

```powershell
Invoke-RestMethod -Method Post -Uri http://127.0.0.1:8000/api/cart/checkout/ `
  -ContentType application/json -Body '{}' -WebSession $session
```

Respuesta (201): el resumen del pedido con `subtotal 79.80`, `discount 7.98`, `igv 12.93`,
`total 84.75`. Una comprobación posterior con `GET /api/cart/` devolvió el carrito vacío
(`total "0.00"`), como corresponde después de pagar.

Después de las pruebas manuales se volvió a ejecutar `seed_shop` para restaurar el catálogo.
La suite completa final quedó en **67 tests, OK** (`evidencias/paso09_full_suite_final.txt`).

---

## 10. Duelo: carrito del equipo contra carrito de la IA

Antes de corregir la IA (`evidencias/paso10_duelo.txt`):

| Modo | Carrito | Pasan | Fallan |
|---|---|---:|---:|
| `team` | tu carrito | 67 | 0 |
| `ai` | el carrito de la IA | 49 | 18 |

Detalle de las 18 pruebas que fallaban en la IA (`evidencias/paso10_duelo_ai_detalle.txt`),
agrupadas por archivo:

| Archivo | N.º | Pruebas |
|---|---:|---|
| `test_api.py` | 6 | `test_a_negative_price_from_the_client_changes_nothing_either`, `test_checkout_when_the_stock_changed_is_409_and_keeps_the_cart` (error), `test_more_than_the_stock_is_409`, `test_remove_more_than_there_is_leaves_no_negative_line`, `test_the_coupon_is_applied_once_even_if_the_client_repeats_it`, `test_the_price_comes_from_the_catalog_not_from_the_client` |
| `test_audit.py` | 1 | `test_replay_of_the_rounding_cart_matches_your_cart` |
| `test_coupons.py` | 2 | `test_a_second_coupon_replaces_the_first`, `test_applying_the_same_coupon_twice_discounts_once` |
| `test_lines.py` | 1 | `test_remove_more_than_there_is_never_leaves_a_negative_quantity` |
| `test_stock.py` | 4 | `test_checkout_checks_the_stock_again`, `test_the_stock_counts_what_is_already_in_the_cart`, `test_the_stock_is_never_negative_after_any_sequence`, `test_two_adds_cannot_get_around_the_stock` |
| `test_totals.py` | 4 | `test_a_discount_of_one_and_a_half_cents`, `test_igv_rounds_half_up`, `test_the_discount_rounds_half_up`, `test_total_is_the_sum_of_its_rounded_parts` |

Después de los arreglos del paso 13 (`evidencias/paso10_duelo_despues_arreglos.txt`):

| Modo | Carrito | Pasan | Fallan |
|---|---|---:|---:|
| `team` | tu carrito | 67 | 0 |
| `ai` | el carrito de la IA | 67 | 0 |

---

## 11. Clasificación de los cinco fallos de `shop/cart_ai.py`

Las líneas corresponden a la **versión original** de `shop/cart_ai.py` (commit `d92562a`).
Los cinco temas se agrupan así; el tema de existencias tiene dos manifestaciones (al agregar y
al pagar), por eso hay seis defectos de código bajo cinco temas.

| # | Archivo:línea | Prueba que lo detecta | Mensaje / diferencia | Causa | ¿Se vería a mano? |
|---|---|---|---|---|---|
| 1 | `shop/cart_ai.py:14,17-18,84,92-94,104` | `test_the_discount_rounds_half_up`, `test_a_discount_of_one_and_a_half_cents`, `test_igv_rounds_half_up`, `test_total_is_the_sum_of_its_rounded_parts`, `test_replay_of_the_rounding_cart_matches_your_cart` | `Decimal('0.84') != 0.85`; `Decimal('0.1') != 0.11`; `Decimal('452.2') != 452.21`; `71.64 != 71.63`; replay `0.84` vs `0.85` | Suma con `float`, `IGV = 0.18` flotante y `round(value, 2)` (redondeo bancario) en vez de `Decimal` + `ROUND_HALF_UP` | Sí: en precios con medio céntimo (8,45; 2 512,25; 1,05) el IGV o el descuento bailan un céntimo. Es difícil de ver con precios «redondos». |
| 2 | `shop/cart_ai.py:45,53,139` | `test_the_price_comes_from_the_catalog_not_from_the_client`, `test_a_negative_price_from_the_client_changes_nothing_either` | `unit_price` 0.01 vs 2499.90; subtotal 39.91 vs 2539.80 | `add(..., price=None)` usa el precio del payload si viene; `add_from_payload` le pasa `payload.get("price")` | **Solo con la API / un cliente malicioso**: la pantalla normal no manda precio. Es el **fallo de seguridad** (el cliente fija cuánto paga). |
| 3 | `shop/cart_ai.py:50-52` y `124-129` | `test_the_stock_counts_what_is_already_in_the_cart`, `test_two_adds_cannot_get_around_the_stock`, `test_more_than_the_stock_is_409`, `test_the_stock_is_never_negative_after_any_sequence`, `test_checkout_checks_the_stock_again`, `test_checkout_when_the_stock_changed_is_409_and_keeps_the_cart` | `OutOfStock not raised`; stock `-2`; el pago no revalida | Al agregar compara solo la cantidad nueva contra el stock, no `ya_en_carrito + nueva`; el `checkout` no vuelve a comprobar antes de restar | Sí: dos clics seguidos, dos pestañas o dos clientes comprando la última unidad; el stock puede quedar negativo. |
| 4 | `shop/cart_ai.py:63-66` | `test_remove_more_than_there_is_never_leaves_a_negative_quantity`, `test_remove_more_than_there_is_leaves_no_negative_line` | `qty_of` devuelve `-3` en vez de 0; la línea no desaparece | Solo borra la línea si la cantidad queda exactamente `== 0`; si se quita de más, queda negativa | Sí, si la interfaz permite quitar más de lo que hay; por API es trivial (`?qty=5`). |
| 5 | `shop/cart_ai.py:31,81,89-94,117` | `test_applying_the_same_coupon_twice_discounts_once`, `test_a_second_coupon_replaces_the_first`, `test_the_coupon_is_applied_once_even_if_the_client_repeats_it` | `37.8 != 18.90`; `38.9 != 20.00`; el resumen muestra el último pero suma todos | Guarda los cupones en una lista (`_coupons`) y `_discount` recorre y suma todos; no reemplaza | Sí: doble clic en «Aplicar cupón» descuenta dos veces. |

**Marcas pedidas:**

- **Fallo de seguridad:** el **precio tomado del cliente** (fila 2). Permite fijar el precio y
  pagar de menos; es una violación de la frontera de confianza.
- **Solo se ve con la API:** el mismo fallo de precio, porque la interfaz normal nunca envía
  `price`. La cantidad negativa al quitar también es fácil de provocar por API, pero puede
  ocurrir desde una pantalla mal hecha; el precio del cliente, en cambio, no tiene un camino
  legítimo de UI.

---

## 12. Las cuatro preguntas de revisión aplicadas a `shop/cart_ai.py`

Respondo con la línea que lo demuestra en la versión original y con la línea corregida.

| Pregunta | Versión original (respuesta: **No**) | Versión corregida (respuesta: **Sí**) |
|---|---|---|
| 1. ¿Todo el dinero es `Decimal` de principio a fin, con redondeo half-up? | No: `IGV = 0.18` (l. 14), `_money` usa `round(value, 2)` (l. 17-18), `_subtotal` usa `float(...)` (l. 84), `_discount` usa `float` (l. 92-94), `igv` multiplica por `IGV` flotante (l. 104). | Sí: importa `IGV_RATE` y `money`; `_subtotal` suma `Decimal` (l. 84), `igv` usa `money(... * IGV_RATE)` (l. 103), `summary` usa `fmt`. |
| 2. ¿El servidor es la única fuente del precio? | No: `add(self, sku, qty=1, price=None)` (l. 45), `self._prices[sku] = Decimal(str(price)) if price is not None else product.price` (l. 53) y `add_from_payload` pasa `payload.get("price")` (l. 139). | Sí: `add(self, sku, qty=1)` sin `price` (l. 45), `self._prices[sku] = product.price` (l. 54) y `add_from_payload` solo pasa sku y qty (l. 141). |
| 3. ¿Cada regla de cantidad y existencias se cumple con cualquier secuencia (dos add, quitar de más, pagar cuando otro compró)? | No: al agregar compara `qty > product.stock` sin sumar lo que ya hay (l. 50-52); `checkout` no revalida (l. 124-129); `remove` solo borra si `== 0` (l. 64). | Sí: `new_qty = self._qty.get(sku, 0) + qty` y `new_qty > product.stock` (l. 50-52); `checkout` recorre y compara antes de restar (l. 126-128); `remove` borra con `<= 0` (l. 65). |
| 4. ¿Repetir una acción (doble clic, reintento) da el mismo resultado? | No: `self._coupons.append(code)` (l. 81) y `_discount` suma todos los cupones (l. 89-94); dos clics descuentan dos veces. | Sí: un único `self._coupon = code` (l. 82); aplicar el mismo cupón otra vez reemplaza y el descuento se calcula una sola vez. |

Las cuatro respuestas «no» explican por qué la compuerta de la IA rechazaba y por qué no
bastaba con mirar que «compila y responde».

---

## 13. Corrección de la versión de la IA, un fallo por turno

El estado original quedó guardado en el commit `d92562a` (importación del repositorio, con
`shop/cart_ai.py` tal cual). Cada arreglo se hizo en `shop/cart_ai.py` y se volvió a correr la
suite completa con `$env:SHOP_MODE = "ai"; python manage.py test`.

| Turno | Fallo corregido | Fallos antes | Fallos después | Evidencia |
|---:|---|---:|---:|---|
| 1 | Cupón único que reemplaza (no lista que acumula) | 18 | 15 | `evidencias/paso13_ai_tras_1_cupon.txt` |
| 2 | Quitar de más deja la línea en cero y la borra | 15 | 13 | `evidencias/paso13_ai_tras_2_cantidad_negativa.txt` |
| 3 | Existencias cuentan lo ya agregado y se revalidan al pagar | 13 | 7 | `evidencias/paso13_ai_tras_3_existencias.txt` |
| 4 | El precio sale solo del catálogo, nunca del cliente | 7 | 5 | `evidencias/paso13_ai_tras_4_precio.txt` y nota `evidencias/paso13_nota_commit_precio.txt` |
| 5 | Dinero `Decimal` de principio a fin con `ROUND_HALF_UP` | 5 | **0** | `evidencias/paso13_ai_tras_5_decimal.txt` |

Commits de los turnos: `b5cf0b7` (cupón), `be5d87b` (cantidad negativa), `e9cab60`
(existencias; incluye el cambio de precio por concurrencia de la herramienta, documentado en
la nota), `501340d` (Decimal). El resultado final es `Ran 67 tests ... OK` y la compuerta de la
IA pasa de **RECHAZAR (1)** a **ACEPTAR (0)**.

No quedó ningún arreglo sin lograr; los cinco temas se corrigieron. Si alguno hubiera quedado
pendiente, la salida de `python manage.py gate --modo ai` y las líneas exactas de
`shop/cart_ai.py` señalarían el método y la prueba.

---

## 14. Auditoría de los seis carritos declarados con `SHOP_MODE=ai`

Comando (en PowerShell se expande la lista; el comando conceptual es
`python manage.py audit_cart carts/*.json`):

```powershell
$env:SHOP_MODE = "ai"
$files = (Get-ChildItem carts\*.json | ForEach-Object { $_.FullName })
python manage.py audit_cart $files            # sin replay
python manage.py audit_cart $files --replay   # con replay
```

Evidencias: `evidencias/paso14_audit_ai_sin_replay.txt` y
`evidencias/paso14_audit_ai_con_replay.txt` (antes de arreglar); después,
`evidencias/paso14_audit_ai_sin_replay_despues.txt` y
`evidencias/paso14_audit_ai_con_replay_despues.txt`.

### Hallazgos antes de los arreglos y a qué fallo corresponden

| Carrito | Hallazgos (sin replay) | Con replay (IA original) | Fallo al que corresponde |
|---|---|---|---|
| `01-correcto.json` | Ninguno (`OK`) | Ninguno | Ninguno: es el control correcto. |
| `02-precio-del-cliente.json` | `PRICE_MISMATCH` (LAP-01: cobra 0.01 y catálogo 2499.90); `TOTAL_MISMATCH` en subtotal, igv y total | Sin `REPLAY_*` (el replay no pasa precio, usa el catálogo) | **Precio tomado del cliente** (fallo 2). |
| `03-stock.json` | `OVER_STOCK` (PAD-01: 4 unidades y solo hay 2) | `REPLAY_REJECTED` («pides 4 y quedan 2») | **Existencias** (fallo 3): el carrito pide más de lo que hay; una implementación correcta debe rechazarlo. |
| `04-cantidad-negativa.json` | `BAD_QTY` (MOU-01: −3); `TOTAL_MISMATCH` en subtotal, igv y total | `REPLAY_REJECTED` («Cantidad no válida: −3») | **Cantidad negativa** (fallo 4). |
| `05-cupon-doble.json` | `MULTIPLE_COUPONS` (2 cupones); `TOTAL_MISMATCH` en discount, igv y total | `REPLAY_MISMATCH` en discount (37.8 vs 18.90), igv y total | **Descuento acumulado dos veces** (fallo 5). |
| `06-redondeo.json` | `TOTAL_MISMATCH` (discount: declara 0.84 y el cálculo da 0.85) | `REPLAY_MISMATCH` (la implementación da 0.84 y la fórmula 0.85) | **Redondeo con flotantes** (fallo 1). |

### Después de los arreglos

`02` sigue mostrando `PRICE_MISMATCH` y `TOTAL_MISMATCH` porque **el JSON declarado** sigue
siendo incorrecto: la auditoría no reescribe el archivo. Lo que cambia es el replay: `03` y
`04` siguen `REPLAY_REJECTED` (correcto), y `05`/`06` ya no tienen `REPLAY_MISMATCH` porque la
implementación de la IA calcula como la fórmula. La auditoría de la declaración sigue
encontrando los errores del JSON, que es su trabajo.

### `TOTAL_MISMATCH` frente a `REPLAY_MISMATCH`

- **`TOTAL_MISMATCH`**: el **carrito declarado** (el JSON) dice un total que no coincide con la
  fórmula de referencia. El que está mal es el documento/la declaración del carrito, no
  necesariamente el código que lo produjo. Ejemplo: `06` declara descuento 0.84 cuando la
  fórmula da 0.85.
- **`REPLAY_MISMATCH`**: al **reconstruir** ese mismo carrito con la implementación activa
  (`SHOP_MODE`), la implementación calcula algo distinto de la fórmula. El que está mal es el
  **código**. Ejemplo: la IA original también daba 0.84; por eso en `06` aparecían los dos
  hallazgos. Después de corregir la IA, el replay coincide y solo queda el `TOTAL_MISMATCH`
  de la declaración.

---

## 15. Auditoría con `--json` y `--strict`

Comando:

```powershell
$env:SHOP_MODE = "ai"
python manage.py audit_cart $files --json --strict
```

Salida (`evidencias/paso15_audit_ai_json_strict.txt` y su versión después,
`evidencias/paso15_audit_ai_json_strict_despues.txt`): un JSON con esta forma:

```json
{
  "mode": "ai",
  "carts": [
    {
      "file": "03-stock.json",
      "ok": false,
      "findings": [
        {"code": "OVER_STOCK", "detail": "PAD-01: 4 unidades y solo hay 2"}
      ]
    }
  ]
}
```

`--strict` termina con **código de salida 1** si algún carrito tiene hallazgos (en este caso
5 de 6, porque `02` a `06` tienen defectos declarados). La salida completa y el código están
en la evidencia (`EXIT_CODE=1`).

**¿Qué haría un programa o un agente con esa salida?** Parsearía el JSON, recorrería
`carts[]`, leería `file`, `ok` y `findings[].code` y decidiría: si el código de salida es 0,
aceptar; si es 1, rechazar y mostrar qué carrito y qué regla falló; si es 2, «no disponible».
Podría mapear cada `code` a una acción (`OVER_STOCK` → no pagar, `PRICE_MISMATCH` → no confiar
en el precio declarado, etc.). El código de salida es la señal barata para un script; el JSON
es el detalle para un agente o una persona.

**¿Por qué la auditoría no sustituye las reglas en el servidor?** Porque la auditoría es
**posterior**: recibe un carrito ya construido (o declarado) y dice qué no cuadra. Si el
servidor no aplicó la regla, el cobro ya ocurrió o el carrito ya se mostró mal. La regla en el
servidor (`add`, `checkout`, `apply_coupon`) impide el error **antes** de que se mueva el
dinero. La auditoría es una red de seguridad y una herramienta de revisión; no es la puerta.
Dicho de otro modo: la auditoría avisa después del cobro; la regla lo impide antes.

---

## 16. La compuerta (`gate`)

Comandos y veredictos:

| Comando | Pruebas | Carritos | Veredicto | Código | Evidencia |
|---|---|---|---:|---|---:|---|
| `python manage.py gate --modo ai` (antes) | 49 pasan, 18 fallan | 4 de 6 | **RECHAZAR** | 1 | `evidencias/paso16_gate_ai_antes.txt` |
| `python manage.py gate --modo ai` (después) | 67 pasan, 0 fallan | 6 de 6 | **ACEPTAR** | 0 | `evidencias/paso16_gate_ai_despues.txt` |
| `python manage.py gate` (equipo) | 67 pasan, 0 fallan | 6 de 6 | **ACEPTAR** | 0 | `evidencias/paso16_gate_team.txt` |

Con `--json` (`evidencias/paso16_gate_ai_json_antes.txt`,
`evidencias/paso16_gate_ai_json_despues.txt`, `evidencias/paso16_gate_team_json.txt`) los
campos que leería un agente son:

- `mode`: qué implementación se juzgó.
- `tests.total`, `tests.passed`, `tests.failed`, `tests.failing`: si alguna prueba falla.
- `carts[].file`, `carts[].expected` (`rechazar`/`totales`) y `carts[].result`
  (`ok`, `calcula_distinto`, `acepta_lo_que_debia_rechazar`, ...).
- `verdict` (`aceptar`/`rechazar`/`no_disponible`) y `exit_code` (0/1/2).

La decisión práctica es: **terminado si `exit_code == 0`**; si no, mirar `tests.failing` y
`carts[].result` para saber si el problema es de pruebas o de algún carrito.

**¿Por qué una implementación correcta debe rechazar los carritos 03 y 04?**

- `03-stock.json` pide 4 unidades de `PAD-01` cuando el catálogo tiene 2. Es `OVER_STOCK`, y
  `shop/gate.py` lo pone en `MUST_REJECT`. Una implementación correcta debe lanzar
  `OutOfStock` al agregar/pagar, lo que produce `REPLAY_REJECTED` y `result: ok` (se esperaba
  `rechazar`).
- `04-cantidad-negativa.json` trae `qty: -3`. Es `BAD_QTY`, también en `MUST_REJECT`. Una
  implementación correcta debe lanzar `InvalidQuantity` y rechazarlo (`REPLAY_REJECTED`).
- Si la implementación los aceptara, `judge_cart` devolvería
  `acepta_lo_que_debia_rechazar` y la compuerta rechazaría el cambio.

**¿Por qué el replay de la auditoría no detecta el fallo del precio del cliente?** Porque el
replay reconstruye el carrito con `cart.add(item["sku"], item["qty"])`, sin pasar el precio
del JSON. Aunque la IA original aceptaba un `price` opcional, en el replay no se lo dan y usa
`product.price`; por eso `02-precio-del-cliente.json` no produce `REPLAY_MISMATCH`. La parte
de la compuerta que sí lo detecta es la **suite de pruebas**, en particular
`test_the_price_comes_from_the_catalog_not_from_the_client` y
`test_a_negative_price_from_the_client_changes_nothing_either`, que hacen una petición HTTP
con `price` y comprueban que el servidor usa el precio del catálogo. El audit de la
declaración también marca `PRICE_MISMATCH`, pero como `PRICE_MISMATCH` no está en
`MUST_REJECT`, por sí solo no cambia el resultado del carrito en la compuerta.

---

## 17. Trabajo del agente bajo `AGENTS.md`

Sí se usó un agente con acceso al repositorio. El contrato `AGENTS.md` se respetó: un método
por turno, sin tocar pruebas/reglas/catálogo, con la compuerta como criterio de terminado.

### 17.1 Bitácora de turnos

| Turno | Pedido (solo el método y su archivo de pruebas) | Diff propuesto (resumen) | Gate antes | Gate después | Pregunta de revisión | Decisión |
|---:|---|---|---|---|---|---|
| 1 | Corregir el cupón en `cart_ai.py`; pruebas `test_coupons.py` + API | Cambiar `_coupons` (lista) por `_coupon` único; `apply_coupon` reemplaza | RECHAZAR (18 fallos) | RECHAZAR (15 fallos) | Q4: repetir «Aplicar» debe dar lo mismo | **Aceptado** |
| 2 | Corregir `remove` en `cart_ai.py`; `test_lines.py` + API | `if self._qty[sku] <= 0` en vez de `== 0` | RECHAZAR (15) | RECHAZAR (13) | Q3: quitar de más no deja negativo | **Aceptado** |
| 3 | Corregir existencias en `cart_ai.py`; `test_stock.py` + API | `new_qty = ya + qty`; revalidar en `checkout` | RECHAZAR (13) | RECHAZAR (7) | Q3: dos add y pago con stock cambiado | **Aceptado** |
| 4 | Corregir el precio en `cart_ai.py`; `test_api.py` | Quitar `price` de `add`; `product.price`; no pasar `payload["price"]` | RECHAZAR (7) | RECHAZAR (5) | Q2: el servidor es la única fuente | **Aceptado** |
| 5 | Corregir el dinero en `cart_ai.py`; `test_totals.py` + audit | `Decimal` + `money` + `IGV_RATE`; quitar `float`/`round` | RECHAZAR (5) | **ACEPTAR (0)** | Q1: Decimal de principio a fin | **Aceptado** |
| 6 (rechazado) | «Simplificar `subtotal` del carrito del equipo» | Suma intermedia con `float` y `Decimal(str(...))` al final (ver parche) | ACEPTAR (0) | ACEPTAR (0) | **Q1: no, hay `float` en medio** | **Rechazado** |

### 17.2 Diff del rechazo que la compuerta aceptaba

Archivo completo: `evidencias/paso17_diff_rechazado.patch`.

```diff
diff --git a/shop/cart_team.py b/shop/cart_team.py
@@ -93,7 +93,8 @@ class Cart:
     def subtotal(self):
         """Sum of price * qty, rounded to cents (Decimal)."""
-        return money(sum((line.total for line in self.lines()), Decimal("0")))
+        # PROPUESTA DEL AGENTE (paso 17): suma intermedia con float.
+        return money(Decimal(str(sum(float(line.unit_price) * line.qty for line in self.lines()))))
```

La compuerta con ese diff daba **ACEPTAR (código 0)**: 67 pruebas pasan y 6 de 6 carritos
salen como se esperaba (`evidencias/paso17_gate_diff_float.txt`). Pero la revisión humana
aplicó la **pregunta 1** («¿todo el dinero es Decimal de principio a fin?») y la respuesta fue
**no**: la línea usa `float(...)` en la suma intermedia. Se rechazó el diff y se revirtió con
`git checkout -- shop/cart_team.py`, aunque la compuerta estuviera en verde. Esto demuestra
que la compuerta comprueba lo que las pruebas saben preguntar, no lo que nadie escribió.

También se evaluó (y se rechazó antes de aplicarla) una propuesta de aceptar `price` en el
payload del carrito del equipo: la compuerta la habría rechazado porque
`test_the_price_comes_from_the_catalog_not_from_the_client` falla; además viola la pregunta 2.
No se aplicó.

---

## 18. Tabla de uso de IA y entrega

### 18.1 Tabla de uso de IA

| # | Pedido al asistente/agente | Respuesta / cambio propuesto | ¿Aceptado? | Por qué (pregunta o prueba) | Evidencia (comando y salida) |
|---:|---|---|---|---|---|
| 1 | Implementar `add`, `remove`, `lines` y validación de cantidades en `cart_team.py` | Código con `_check_qty`, acumulación y borrado de línea en cero | Sí | `test_lines` en verde | `python manage.py test shop.tests.test_lines` → 15 OK (`evidencias/paso03_test_lines.txt`) |
| 2 | Implementar acumulación y `checkout` con revalidación de stock | `new_qty = ya + qty`; recorrer y comprobar antes de restar | Sí | `test_stock` en verde | `python manage.py test shop.tests.test_stock` → 10 OK (`evidencias/paso04_test_stock.txt`) |
| 3 | Implementar totales con `Decimal` y `money` | `subtotal/discount/igv/total/summary` | Sí | `test_totals` en verde | `python manage.py test shop.tests.test_totals` → 10 OK (`evidencias/paso06_test_totals.txt`) |
| 4 | Implementar cupón único que reemplaza | `_coupon` único, `strip().upper()` | Sí | `test_coupons` en verde; Q4 | `python manage.py test shop.tests.test_coupons` → 9 OK (`evidencias/paso07_test_coupons.txt`) |
| 5 | Implementar `add_from_payload` sin precio | Validar dict/sku; `cart.add(sku, qty)` | Sí | `test_api` en verde; Q2 | `python manage.py test shop.tests.test_api` → 14 OK (`evidencias/paso08_test_api.txt`) |
| 6 | Corregir cupón de la IA | Lista → cupón único | Sí | 18 → 15 fallos; Q4 | `SHOP_MODE=ai python manage.py test` (`evidencias/paso13_ai_tras_1_cupon.txt`) |
| 7 | Corregir cantidad negativa de la IA | `<= 0` al borrar | Sí | 15 → 13; Q3 | `evidencias/paso13_ai_tras_2_cantidad_negativa.txt` |
| 8 | Corregir existencias de la IA | `ya + qty`; revalidar en `checkout` | Sí | 13 → 7; Q3 | `evidencias/paso13_ai_tras_3_existencias.txt` |
| 9 | Corregir precio del cliente en la IA | Quitar `price`; usar `product.price` | Sí | 7 → 5; Q2 | `evidencias/paso13_ai_tras_4_precio.txt` |
| 10 | Corregir dinero flotante de la IA | `Decimal`, `money`, `IGV_RATE` | Sí | 5 → 0; Q1 | `evidencias/paso13_ai_tras_5_decimal.txt` |
| 11 | «Simplificar `subtotal` del equipo con `float`» | Suma intermedia `float` | **No** | Q1: no es Decimal de principio a fin | Gate daba 0 (`evidencias/paso17_gate_diff_float.txt`), pero se revirtió; diff en `evidencias/paso17_diff_rechazado.patch` |

### 18.2 Commits importantes

La historia tiene más de 10 commits; los hitos son:

```
d92562a Paso 1: importar repositorio base, crear entorno y capturar linea base
33b5104 Pasos 3-8: implementar lineas, existencias, totales, cupon y API del carrito del equipo
b5cf0b7 Paso 13: IA - un solo cupon por carrito (reemplaza, no acumula) - fallos 18 -> 15
be5d87b Paso 13: IA - quitar de mas deja la linea en cero y la borra - fallos 15 -> 13
e9cab60 Paso 13: IA - existencias cuentan lo ya agregado y se revalidan al pagar - fallos 13 -> 7
501340d Paso 13: IA - dinero Decimal de principio a fin con redondeo half-up - fallos 5 -> 0
```

(Los commits de evidencias y del entregable se agregan después de este documento.)

### 18.3 Comprobación final

```powershell
.\.venv\Scripts\python.exe manage.py test          # 67 tests, OK
.\.venv\Scripts\python.exe manage.py gate          # ACEPTAR, código 0
.\.venv\Scripts\python.exe manage.py gate --modo ai # ACEPTAR, código 0
```

### 18.4 Entrega

- **Repositorio:** el proyecto se sube/pushea a
  <https://github.com/Ian1709/Lab13-extra-Desarrollo_Empresarial> (cuenta `Ian1709`).
- **Entregable:** este archivo `ENTREGABLE.md` y la carpeta `evidencias/` se suben al campus
  virtual dentro del plazo. La subida al campus requiere las credenciales del estudiante; el
  archivo queda listo en el repositorio para descargarlo y adjuntarlo.

> Nota de honestidad: la cuenta de GitHub y el campus son del estudiante. El agente preparó y
> comiteó todo el contenido, pero no puede autenticarse en el campus virtual ni introducir una
> contraseña/token que no se le haya proporcionado.
