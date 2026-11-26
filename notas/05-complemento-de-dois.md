---
tags: [ciberfisicos, estudo]
---

# 05 · Complemento de dois

Forma padrão de representar inteiros **com sinal** em binário.

## Como obter −x
1. Escreva `x` em n bits.
2. Inverta todos os bits (complemento de um).
3. Some 1.

`+5 = 0101` → inverte `1010` → +1 → `1011 = −5` (4 bits).

## Faixa em n bits
`−2ⁿ⁻¹ … 2ⁿ⁻¹ − 1`. Em 8 bits: −128 a +127.

## Por que usar
- Só um zero (no complemento de um havia +0 e −0).
- Soma e subtração usam o **mesmo somador**: `a − b = a + (−b)`.

## Exemplo
`7 − 3` em 4 bits: `0111 + 1101 = 1 0100` → descarta o vai-um → `0100 = 4`.

## Overflow com sinal
Soma de dois positivos que dá negativo (ou o contrário) indica estouro.

<!-- nav:start -->

---

← [04 · Hexadecimal](04-hexadecimal.md) · [Mapa](../00%20-%20Mapa.md) · [06 · MSB, LSB, com sinal e sem sinal](06-msb-lsb-com-e-sem-sinal.md) →

**Veja também:** [03 · Aritmética binária](03-aritmetica-binaria.md)

<!-- nav:end -->
