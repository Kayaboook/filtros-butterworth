# Filtros Butterworth de 2.ª e 4.ª ordem

Dois filtros que deixam passar tudo até 1 kHz e cortam o que está acima. O primeiro usa um amplificador operacional. O segundo junta dois andares em cascata e corta com o dobro da inclinação, sem mexer na frequência de corte.

![Resposta em frequência dos dois filtros](imagens/comparacao.png)

## Resultados da simulação

| | 2.ª ordem | 4.ª ordem |
|---|---:|---:|
| Ganho a 1 kHz | −3,01 dB | −3,01 dB |
| Ganho a 2 kHz | −12,3 dB | −24,1 dB |
| Ganho a 10 kHz | −40 dB | −80 dB |
| Inclinação | −40 dB/década | −80 dB/década |
| Amplificadores operacionais | 1 | 2 |

O filtro de 4.ª ordem é mais seletivo, mas tem um custo: mais componentes, e um segundo andar (Q = 1,307) mais sensível às tolerâncias.

## Os circuitos

Ambos usam a topologia Sallen-Key de ganho unitário.

| Andar | Q | R1 = R2 | C de realimentação | C para a massa |
|---|---:|---:|---:|---:|
| 2.ª ordem | 0,707 | 11,25 kΩ | 20 nF | 10 nF |
| 4.ª ordem, andar A | 0,541 | 14,70 kΩ | 11,72 nF | 10 nF |
| 4.ª ordem, andar B | 1,307 | 6,09 kΩ | 68,28 nF | 10 nF |

![Esquema do filtro de 4.ª ordem](imagens/esquema-4-ordem.png)

## Simular

Com o [ngspice](https://ngspice.sourceforge.io/):

```bash
ngspice simulacao/butterworth-2-ordem.cir
ngspice simulacao/butterworth-4-ordem.cir
```

Os ficheiros `.TSC` na mesma pasta são os esquemas para o TINA. As simulações usam amplificadores operacionais ideais e os circuitos não foram montados.

## O que há aqui

| Pasta | Conteúdo |
|---|---|
| [`simulacao/`](simulacao) | Circuitos em SPICE e em TINA |
| [`relatorio/`](relatorio/relatorio.pdf) | Relatório completo, com o cálculo dos componentes |
| [`docs/enunciado.md`](docs/enunciado.md) | O que era pedido |

## Uso de inteligência artificial

O enunciado pedia que se consultasse uma IA e se documentasse a resposta. Foi usado o Claude para a explicação inicial e o filtro de 2.ª ordem. A pergunta e a resposta estão transcritas no relatório, e os valores foram confirmados por cálculo e por simulação.

## Contexto

Trabalho de Eletrónica II, da Licenciatura em Engenharia Eletrotécnica e das Telecomunicações da Escola Superior de Tecnologia de Castelo Branco, 2025/2026. Docente: Paula Pereira.

Autores: Daizi Edwinka Asse, Echarme Kaya e Panzo Lunfuankenda.
