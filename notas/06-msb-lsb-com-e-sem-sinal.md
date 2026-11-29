---
tags: [ciberfisicos, estudo]
---

# 06 · MSB, LSB, com sinal e sem sinal

- **MSB** (*most significant bit*): bit mais à esquerda, maior peso.
- **LSB** (*least significant bit*): bit mais à direita, peso 1.

`1 0 1 1 0 0 1 0` → MSB = 1, LSB = 0.

## Sem sinal (unsigned)
Todos os bits são magnitude. 8 bits: 0 a 255.

## Com sinal (signed, complemento de dois)
O MSB é o **bit de sinal** (0 = positivo, 1 = negativo). 8 bits: −128 a 127.

## A mesma sequência, dois valores
`1111 1111`
- unsigned = 255
- signed = −1

Por isso o tipo da variável importa (`uint8_t` × `int8_t`).

## Extensão de sinal
Ao ampliar um valor com sinal, replique o MSB: `1011` (−5) → `1111 1011` (−5 em 8 bits).

<!-- nav:start -->

---

← [05 · Complemento de dois](05-complemento-de-dois.md) · [Mapa](../00%20-%20Mapa.md) · [07 · Operadores bit a bit](07-operadores-bit-a-bit.md) →

<!-- nav:end -->
