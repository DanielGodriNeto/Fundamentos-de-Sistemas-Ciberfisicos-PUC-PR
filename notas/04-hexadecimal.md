---
tags: [ciberfisicos, estudo]
---

# 04 · Hexadecimal

Base 16: dígitos `0–9` e `A–F` (A=10, B=11, C=12, D=13, E=14, F=15).

## Por que é útil
1 dígito hexa = 4 bits (um **nibble**); 2 dígitos = 1 byte. É uma forma compacta de escrever binário.

| Hex | Bin | Dec |
|---|---|---|
| 0 | 0000 | 0 |
| 5 | 0101 | 5 |
| 9 | 1001 | 9 |
| A | 1010 | 10 |
| F | 1111 | 15 |

## Notação
`0xFF`, `FFh` ou `FF₁₆` = 255.

## Exemplos
- `0x1A = 1·16 + 10 = 26`
- `0xFF = 15·16 + 15 = 255`
- `0xC0A8` (parte de um IP `192.168`) = `1100 0000 1010 1000₂`

## Soma em hexa
Some como em decimal, mas "vai-um" ao passar de 15: `0x9 + 0x8 = 0x11`.

<!-- nav:start -->

---

← [03 · Aritmética binária](03-aritmetica-binaria.md) · [Mapa](../00%20-%20Mapa.md) · [05 · Complemento de dois](05-complemento-de-dois.md) →

**Veja também:** [02 · Conversão de bases](02-conversao-de-bases.md) · [08 · Deslocamentos e máscaras](08-deslocamentos-e-mascaras.md)

<!-- nav:end -->
