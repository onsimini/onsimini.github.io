---
title: "std_logic : pourquoi mon signal vaut 'X' ?"
date: 2026-12-01
categories:
  - blog
tags:
  - vhdl
  - fpga
excerpt: "Deux processus écrivent le même signal std_logic et la simulation affiche 'X'. Ce que fait la résolution des drivers, et ce qu'il en reste en synthèse FPGA."
---

Un signal `std_logic` vaut `'X'` en simulation et tu ne comprends pas pourquoi. Dans la plupart des cas, la cause est la même : le signal a plusieurs *drivers*, et tu ne l'avais pas remarqué.

## Un signal, plusieurs drivers

En VHDL, une affectation n'écrase pas la précédente comme en logiciel. Chaque affectation concurrente crée un **driver**, et tous les drivers d'un signal travaillent en parallèle. Un processus compte pour un seul driver, peu importe le nombre de `<=` qu'il contient.

Un exemple minimal :

```vhdl
signal s : std_logic;

process (clk) begin
  if rising_edge(clk) then s <= '1'; end if;
end process;

process (clk) begin
  if rising_edge(clk) then s <= '0'; end if;
end process;
```

Ce code compile et simule sans erreur, parce que `std_logic` est un type **résolu** : un calcul combine les drivers. Ici, un `'1'` fort et un `'0'` fort donnent `'X'`, qui modélise un court-circuit. Sous GHDL, `s` vaut `'X'` dès le premier front d'horloge.

## Les règles de résolution

`std_logic` a 9 valeurs, rangées en trois niveaux de force :

| Force | Valeurs | Sens physique |
|---|---|---|
| Forcing | `'0'` `'1'` `'X'` | sortie active |
| Weak | `'L'` `'H'` `'W'` | pull-down, pull-up |
| High-Z | `'Z'` | rien ne pilote le fil |

Trois règles suffisent presque toujours :

1. **Forcing > Weak > Z** : un driver fort bat un pull-up, qui bat un `'Z'`.
2. **Deux drivers de même force et de valeurs opposées donnent un conflit** : `'0' + '1' = 'X'`.
3. **`'U'` contamine tout** : c'est un signal jamais affecté.

| Combinaison | Résultat |
|---|---|
| `'0' + 'H'` | `'0'` |
| `'Z' + 'H'` | `'H'` |
| `'0' + '1'` | `'X'` |
| `'H' + 'L'` | `'W'` |
| `'U' + '1'` | `'U'` |

## Le cas légitime : un bus I²C en simulation

La résolution existe pour modéliser des bus partagés. Voici une ligne SDA avec un pull-up et deux maîtres open-drain :

```vhdl
sda <= 'H';                                -- pull-up externe
sda <= '0' when t_a = '0' else 'Z';        -- maître A tire à 0 ou lâche
sda <= '0' when t_b = '0' else 'Z';        -- maître B tire à 0 ou lâche
```

Trois drivers donnent ce que fait le vrai bus. Résultat sous GHDL :

| `t_a` | `t_b` | `sda` |
|---|---|---|
| `'1'` | `'1'` | `'H'` (bus au repos) |
| `'0'` | `'1'` | `'0'` |
| `'0'` | `'0'` | `'0'` (arbitrage : les deux voient le même niveau) |

C'est le seul endroit où plusieurs drivers sur un signal sont à la fois idiomatiques et corrects.

## Ce qui disparaît en synthèse FPGA

Les FPGA Xilinx récents (7-series, UltraScale, Versal) n'ont **aucun buffer tri-state dans la logique interne**. Le tri-state n'existe que dans les blocs d'entrée-sortie, au niveau du pad. Deux conséquences :

- **Un `'Z'` sur un signal interne** donne soit une erreur, soit une conversion en logique avec un avertissement. Selon l'outil et la version, lis le log de synthèse plutôt que de supposer.
- **Deux drivers sur un signal interne** sont refusés, même si tu sais qu'ils ne s'activent jamais en même temps.

Le motif synthétisable consiste à garder **un seul driver tri-state, sur le port `inout`** du niveau supérieur, et à combiner les autorisations de sortie en logique :

```vhdl
-- deux maîtres internes partagent le pad sda
sda_oe  <= sda_oe_a or sda_oe_b;                 -- au moins un des deux tire
sda_out <= '0';                                  -- open-drain : on ne pilote jamais '1'
sda     <= sda_out when sda_oe = '1' else 'Z';   -- un seul driver tri-state
sda_in  <= sda;                                  -- lecture via un signal interne
```

L'outil infère un `IOBUF` sur le pad. Le pull-up reste une résistance externe, invisible dans le RTL, et le `or` des autorisations joue le rôle de la fonction de résolution.

## std_ulogic comme filet de sécurité

`std_ulogic` porte les mêmes 9 valeurs que `std_logic`, mais n'est **pas résolu** : deux drivers sur un signal de ce type sont une erreur de compilation. Si tu l'utilises pour tes signaux internes, le piège du début est détecté avant même de lancer la simulation.

En pratique, presque toutes les IP et tous les exemples utilisent `std_logic`, donc ce choix est surtout utile pour du code critique. L'important est de savoir ce que fait la résolution, pourquoi elle existe, et qu'elle ne survit pas à la synthèse.

## À retenir

- Chaque affectation concurrente est un driver, et un processus en vaut un seul.
- Un `'X'` en simulation signale presque toujours un conflit entre drivers forts : cherche qui écrit le signal.
- Dans un FPGA moderne, un signal interne a un seul driver, et le tri-state vit sur le pad.
- `std_ulogic` transforme les multi-drivers accidentels en erreurs de compilation.
