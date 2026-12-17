

# Classes Sociais e Bairros (Artigo 2)

Esta página reproduz e expande as análises socioespaciais de **Lundgren & Silva (2013)**, preservando a distinção original dos bairros do censo (mantendo **CAGEPE** na Classe C e **Mutirão** na Classe D) e incorporando a cobertura arbórea líquida sem sobreposição de copas.

## Resumo Comparativo por Classe Social

| Classe | Terreno | Calçadas (km) | Árvores | AD (árv/km) | Riqueza | Shannon (H’) | Altura média (m) | Copa bruta (m²) | Copa líquida (m²) | Sobreposição |
|:--:|:---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| A | \>= 200 m² | 46,80 | 1.940 | 41,45 | 32 | 1,260 | 4,20 | 31.690,4 | 29.915,2 | 5,60% |
| B | 150 a 200 m² | 95,24 | 3.742 | 39,29 | 41 | 1,165 | 3,74 | 50.488,5 | 48.028,7 | 4,87% |
| C | 100 a 150 m² | 57,42 | 2.401 | 41,81 | 23 | 1,106 | 3,98 | 32.188,1 | 30.843,1 | 4,18% |
| D | \< 100 m² | 7,08 | 192 | 27,12 | 9 | 0,907 | 3,42 | 2.476,8 | 2.363,1 | 4,59% |

## Estatísticas Descritivas para Altura e Cobertura (Tabela 7 do Artigo 2)

Reprodução direta da view SQLite `vw_estatisticas_classe_social` no formato de três colunas (**Classe social**, **Índices** e **Estatísticas descritivas**).

<details open>
<summary><strong>Tabela — Estatísticas descritivas para altura e cobertura por classe social (<code>vw_estatisticas_classe_social</code>)</strong></summary>

| Classe social | Índices | Estatísticas descritivas |
|:--:|:---|:---|
| A | Altura (m) | Média: 4.20 · Moda: 5.19 · Mediana: 3.83 · Var: 2.84 · DP: 1.69 · Máx: 23.76 · Mín: 0.30 |
| A | Cobertura (m²) | Média: 16.34 · Moda: 0.00 · Mediana: 12.60 · Var: 230.73 · DP: 15.19 · Máx: 120.18 · Mín: 0.00 |
| B | Altura (m) | Média: 3.74 · Moda: 3.71 · Mediana: 3.70 · Var: 1.46 · DP: 1.21 · Máx: 23.00 · Mín: 0.20 |
| B | Cobertura (m²) | Média: 13.49 · Moda: 10.46 · Mediana: 10.46 · Var: 186.90 · DP: 13.67 · Máx: 201.06 · Mín: 0.00 |
| C | Altura (m) | Média: 3.98 · Moda: 5.19 · Mediana: 3.74 · Var: 2.02 · DP: 1.42 · Máx: 10.44 · Mín: 0.21 |
| C | Cobertura (m²) | Média: 13.41 · Moda: 0.00 · Mediana: 10.46 · Var: 215.76 · DP: 14.69 · Máx: 363.73 · Mín: 0.00 |
| D | Altura (m) | Média: 3.42 · Moda: 3.20 · Mediana: 3.28 · Var: 1.35 · DP: 1.16 · Máx: 6.57 · Mín: 0.30 |
| D | Cobertura (m²) | Média: 12.90 · Moda: 0.00 · Mediana: 10.21 · Var: 158.41 · DP: 12.59 · Máx: 96.94 · Mín: 0.00 |

</details>

## Indicadores por Bairro do Censo

Diferentemente da nomenclatura oficial moderna (na qual CAGEPE e Mutirão integram *José Tomé de Souza*), os indicadores abaixo preservam os 10 bairros do censo para manter a integridade das classes sociais do Artigo 2.

<details open>
<summary><strong>Tabela — Indicadores ecológicos e dendrométricos dos 10 bairros (<code>vw_bairros_completa</code>)</strong></summary>

|  | Bairro (censo) | Bairro oficial | Classe | Árvores | Riqueza | Shannon (H’) | Exóticas | Poda drástica | Copa bruta (m²) | Copa líquida (m²) | Sobreposição |
|:---|:---|:---|:--:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | AABB | AABB | A | 1.940 | 32 | 1,260 | 95,96% | 2,37% | 31.690,4 | 29.915,2 | 5,60% |
| 4 | São Cristóvão | São Cristóvão | B | 1.732 | 26 | 1,126 | 98,95% | 5,77% | 25.103,4 | 23.775,8 | 5,29% |
| 2 | Nossa Senhora da Conceição | Nossa Senhora da Conceição | B | 1.154 | 21 | 1,020 | 98,87% | 5,81% | 14.347,5 | 13.803,0 | 3,79% |
| 3 | Nossa Senhora da Penha | Nossa Senhora da Penha | B | 856 | 26 | 1,284 | 97,66% | 6,89% | 11.037,5 | 10.458,5 | 5,25% |
| 5 | Bom Jesus | Bom Jesus | C | 1.428 | 17 | 1,151 | 99,51% | 1,54% | 19.091,9 | 18.248,7 | 4,42% |
| 9 | Tancredo Neves | Tancredo Neves | C | 493 | 11 | 0,975 | 99,39% | 1,62% | 6.433,1 | 6.270,0 | 2,54% |
| 6 | CAGEPE | José Tomé de Souza | C | 279 | 6 | 0,509 | 100,00% | 3,23% | 3.792,7 | 3.534,9 | 6,80% |
| 7 | Caxixola | José Rufino Alves | C | 172 | 9 | 1,165 | 98,82% | 2,33% | 2.321,3 | 2.266,5 | 2,36% |
| 8 | São Sebastião | São Sebastião | C | 29 | 5 | 1,271 | 100,00% | 0,00% | 549,0 | 523,0 | 4,75% |
| 10 | Mutirão | José Tomé de Souza | D | 192 | 9 | 0,907 | 99,48% | 2,08% | 2.476,8 | 2.363,1 | 4,59% |

</details>

## Quantidade de Indivíduos por Espécie e Classe Social (Tabela 5 do Artigo 2)

Reprodução completa da view SQLite `vw_especies_por_classe`.

<details>
<summary><strong>Tabela — Quantidade de indivíduos das espécies arbóreas por classe social (51 linhas · <code>vw_especies_por_classe</code>)</strong></summary>

| Nome comum | Nome científico | Origem | Classe A | Classe B | Classe C | Classe D | Total |
|:---|:---|:---|---:|---:|---:|---:|---:|
| Abacateiro | *Persea americana Mill.* | Exótica | 0 | 2 | 0 | 0 | 2 |
| Acácia | *Acacia podalyriifolia A.Cunn. ex G.Don* | Exótica | 136 | 298 | 225 | 4 | 663 |
| Albizia | *Albizia julibrissin Durazz.* | Exótica | 6 | 10 | 10 | 0 | 26 |
| Algaroba | *Prosopis juliflora (Sw.) DC.* | Exótica | 7 | 46 | 8 | 2 | 63 |
| Algodão-da-praia | *Talipariti pernambucense (Arruda) Bovini* | Exótica | 9 | 9 | 3 | 0 | 21 |
| Aroeira | *Schinus terebinthifolia Raddi* | Nativa do Brasil | 0 | 1 | 0 | 0 | 1 |
| Azeitona | *Syzygium cumini (L.) Skeels* | Exótica | 0 | 2 | 0 | 1 | 3 |
| Açafrão | *Berberis aristata DC.* | Exótica | 0 | 1 | 0 | 0 | 1 |
| Brasileirinho | *Erythrina variegata L.* | Exótica | 30 | 44 | 84 | 6 | 164 |
| Cajarana | *Spondias dulcis Parkinson* | Exótica | 0 | 0 | 0 | 1 | 1 |
| Cajueiro | *Anacardium occidentale L.* | Nativa do Brasil | 0 | 1 | 0 | 0 | 1 |
| Castanhola | *Terminalia catappa L.* | Exótica | 6 | 68 | 21 | 1 | 96 |
| Casuarina | *Casuarina equisetifolia L.* | Exótica | 1 | 0 | 0 | 0 | 1 |
| Catingueira | *Cenostigma pyramidale (Tul.) Gagnon & G.P.Lewis* | Nativa da Caatinga | 1 | 0 | 0 | 0 | 1 |
| Chicha | *Sterculia apetala (Jacq.) H.Karst.* | Nativa do Brasil | 0 | 0 | 1 | 0 | 1 |
| Chuva-de-ouro | *Cassia fistula L.* | Exótica | 0 | 1 | 0 | 0 | 1 |
| Cola | *Cola acuminata (P.Beauv.) Schott & Endl.* | Exótica | 13 | 5 | 19 | 0 | 37 |
| Coqueiro | *Cocos nucifera L.* | Nativa do Brasil | 2 | 0 | 0 | 0 | 2 |
| Craibeira | *Tabebuia aurea (Silva Manso) Benth. & Hook.f. ex S.Moore* | Nativa da Caatinga | 8 | 3 | 1 | 0 | 12 |
| Esponja | *Calliandra brevipes Benth.* | Nativa da Caatinga | 0 | 1 | 0 | 0 | 1 |
| Eucalipto | *Corymbia citriodora (Hook.) K.D.Hill & L.A.S.Johnson* | Exótica | 2 | 1 | 0 | 0 | 3 |
| Ficus Benjamim | *Ficus benjamina L.* | Exótica | 1.268 | 2.581 | 1.643 | 137 | 5.629 |
| Flamboyant | *Delonix regia (Bojer ex Hook.) Raf.* | Exótica | 8 | 9 | 1 | 0 | 18 |
| Genipapo | *Genipa americana L.* | Nativa do Brasil | 0 | 1 | 0 | 0 | 1 |
| Goiabeira | *Psidium guajava L.* | Nativa do Brasil | 1 | 7 | 3 | 0 | 11 |
| Jasmim-manga | *Plumeria rubra L.* | Exótica | 0 | 1 | 0 | 0 | 1 |
| Laranjeira | *Citrus sinensis (L.) Osbeck* | Exótica | 0 | 3 | 0 | 0 | 3 |
| Leucena | *Leucaena leucocephala (Lam.) de Wit* | Exótica | 1 | 0 | 0 | 0 | 1 |
| Limoeiro | *Citrus limon (L.) Osbeck* | Exótica | 0 | 1 | 1 | 0 | 2 |
| Mamoeiro | *Carica papaya L.* | Exótica | 2 | 5 | 3 | 0 | 10 |
| Mandacaru | *Cereus jamacaru DC.* | Nativa da Caatinga | 0 | 1 | 0 | 0 | 1 |
| Mangueira | *Mangifera indica L.* | Exótica | 2 | 5 | 6 | 0 | 13 |
| Mororó | *Bauhinia forficata Link* | Nativa da Caatinga | 16 | 0 | 1 | 0 | 17 |
| Nim indiano | *Azadirachta indica A.Juss.* | Exótica | 325 | 536 | 337 | 38 | 1.236 |
| Oiti | *Moquilea tomentosa Benth.* | Nativa da Caatinga | 5 | 8 | 0 | 0 | 13 |
| Olho-de-pombo | *Adenanthera pavonina L.* | Exótica | 6 | 18 | 12 | 0 | 36 |
| Pachira | *Pachira aquatica Aubl.* | Nativa do Brasil | 5 | 2 | 0 | 0 | 7 |
| Palmeira imperial | *Roystonea oleracea (Jacq.) O.F.Cook* | Exótica | 2 | 9 | 2 | 0 | 13 |
| Pau-Brasil | *Paubrasilia echinata (Lam.) Gagnon, H.C.Lima & G.P.Lewis* | Nativa do Brasil | 12 | 14 | 4 | 0 | 30 |
| Pereiro | *Aspidosperma pyrifolium Mart. & Zucc.* | Nativa da Caatinga | 0 | 1 | 0 | 0 | 1 |
| Pingo de ouro | *Duranta erecta L.* | Nativa do Brasil | 17 | 1 | 0 | 0 | 18 |
| Pinha | *Annona squamosa L.* | Exótica | 0 | 1 | 0 | 0 | 1 |
| Pinus | *Pinus elliottii Engelm.* | Exótica | 1 | 1 | 0 | 0 | 2 |
| Sabiá | *Mimosa caesalpiniifolia Benth.* | Nativa da Caatinga | 4 | 2 | 0 | 0 | 6 |
| Sapoti | *Manilkara zapota (L.) P.Royen* | Exótica | 1 | 0 | 0 | 0 | 1 |
| Siriguela | *Spondias purpurea L.* | Nativa da Caatinga | 0 | 4 | 1 | 0 | 5 |
| Sombreiro | *Clitoria fairchildiana R.A.Howard* | Nativa do Brasil | 5 | 3 | 1 | 0 | 9 |
| Tamarindo | *Tamarindus indica L.* | Exótica | 5 | 12 | 1 | 0 | 18 |
| Umbuzeiro | *Spondias tuberosa Arruda* | Nativa da Caatinga | 1 | 1 | 0 | 1 | 3 |
| Não identificada | — | Não identificada | 32 | 18 | 13 | 1 | 64 |
| Não identificada (Fabaceae) | — | Não identificada | 0 | 4 | 0 | 0 | 4 |

</details>
