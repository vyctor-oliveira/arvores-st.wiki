

# Cobertura Arbórea e Composição de Espécies (Artigo 1)

Esta página reproduz as figuras e tabelas de **Lundgren, Silva & Almeida (2013)** a partir dos targets tangenciados de `README.qmd` (`tarchetypes::tar_tangle()`) e das views SQL do banco `output/arvores_st.sqlite`.

## Recorte do Bairro São Cristóvão (Figura 2 do Artigo 1)

O mapa abaixo exibe um recorte métrico de 360 m × 240 m no bairro São Cristóvão (`EPSG:31984`), no qual cada círculo verde representa a projeção circular real da copa da árvore em escala 1:1.

<details open>
<summary><strong>Figura 1 — Recorte do bairro São Cristóvão com área circular real das copas</strong></summary>

![Recorte do bairro São Cristóvão com copas em escala métrica real](figuras/mapa_sao_cristovao_copas.png)

</details>

## Histogramas das Áreas de Cobertura: Nativas vs. Exóticas (Figura 3 do Artigo 1)

Comparação da distribuição de frequência das áreas de projeção de copa (`A = pi * (D / 2)^2`) entre árvores nativas (Caatinga + Brasil) e exóticas.

<details open>
<summary><strong>Figura 2 — Histogramas das áreas de cobertura (m²) das árvores nativas e exóticas</strong></summary>

![Histogramas das áreas de cobertura das árvores nativas e exóticas](figuras/histogramas_cobertura_nativas_exoticas.png)

</details>

## Estatística Descritiva por Origem (Tabela 2 do Artigo 1)

Reprodução direta da view SQLite `vw_estatisticas_origem`, detalhando tanto o total de nativas quanto a abertura entre *Nativa da Caatinga* e *Nativa do Brasil*.

<details open>
<summary><strong>Tabela — Estatística descritiva da área de cobertura (m²) por origem (<code>vw_estatisticas_origem</code>)</strong></summary>

| Grupo | Nº árvores | Média (m²) | Mediana (m²) | Moda (m²) | Variância | Desvio padrão | Máximo | Mínimo | 1º Quartil | 3º Quartil |
|:---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Nativas (Total) | 141 | 16,24 | 11,95 | 10,46 | 294,66 | 17,17 | 87,09 | 0,00 | 5,31 | 20,27 |
| Nativa da Caatinga | 60 | 20,70 | 13,86 | 25,52 | 534,41 | 23,12 | 87,09 | 0,00 | 4,62 | 25,52 |
| Nativa do Brasil | 81 | 12,94 | 10,46 | 10,46 | 95,58 | 9,78 | 43,01 | 0,00 | 5,31 | 18,10 |
| Exóticas | 8.066 | 14,10 | 10,46 | 10,46 | 205,10 | 14,32 | 363,73 | 0,00 | 5,31 | 18,70 |

</details>

## Variedade de Espécies em Serra Talhada (Tabela 1 do Artigo 1)

Lista completa das espécies encontradas no censo, com nomenclatura científica atualizada via `{flora}` (Flora e Funga do Brasil) e família botânica segundo APG IV (`vw_variedade_especies`).

<details>
<summary><strong>Tabela — Variedade completa de espécies encontradas (51 linhas · <code>vw_variedade_especies</code>)</strong></summary>

| Nome científico | Nome comum | Família | Qt. | % | Origem |
|:---|:---|:---|---:|---:|:---|
| *Ficus benjamina L.* | Ficus Benjamim | Moraceae | 5.629 | 68,02% | Exótica |
| *Azadirachta indica A.Juss.* | Nim indiano | Meliaceae | 1.236 | 14,94% | Exótica |
| *Acacia podalyriifolia A.Cunn. ex G.Don* | Acácia | Fabaceae | 663 | 8,01% | Exótica |
| *Erythrina variegata L.* | Brasileirinho | Fabaceae | 164 | 1,98% | Exótica |
| *Terminalia catappa L.* | Castanhola | Combretaceae | 96 | 1,16% | Exótica |
| *Prosopis juliflora (Sw.) DC.* | Algaroba | Fabaceae | 63 | 0,76% | Exótica |
| *Cola acuminata (P.Beauv.) Schott & Endl.* | Cola | Malvaceae | 37 | 0,45% | Exótica |
| *Adenanthera pavonina L.* | Olho-de-pombo | Fabaceae | 36 | 0,44% | Exótica |
| *Albizia julibrissin Durazz.* | Albizia | Fabaceae | 26 | 0,31% | Exótica |
| *Talipariti pernambucense (Arruda) Bovini* | Algodão-da-praia | Malvaceae | 21 | 0,25% | Exótica |
| *Delonix regia (Bojer ex Hook.) Raf.* | Flamboyant | Fabaceae | 18 | 0,22% | Exótica |
| *Tamarindus indica L.* | Tamarindo | Fabaceae | 18 | 0,22% | Exótica |
| *Mangifera indica L.* | Mangueira | Anacardiaceae | 13 | 0,16% | Exótica |
| *Roystonea oleracea (Jacq.) O.F.Cook* | Palmeira imperial | Arecaceae | 13 | 0,16% | Exótica |
| *Carica papaya L.* | Mamoeiro | Caricaceae | 10 | 0,12% | Exótica |
| *Syzygium cumini (L.) Skeels* | Azeitona | Myrtaceae | 3 | 0,04% | Exótica |
| *Corymbia citriodora (Hook.) K.D.Hill & L.A.S.Johnson* | Eucalipto | Myrtaceae | 3 | 0,04% | Exótica |
| *Citrus sinensis (L.) Osbeck* | Laranjeira | Rutaceae | 3 | 0,04% | Exótica |
| *Persea americana Mill.* | Abacateiro | Lauraceae | 2 | 0,02% | Exótica |
| *Citrus limon (L.) Osbeck* | Limoeiro | Rutaceae | 2 | 0,02% | Exótica |
| *Pinus elliottii Engelm.* | Pinus | Pinaceae | 2 | 0,02% | Exótica |
| *Berberis aristata DC.* | Açafrão | Berberidaceae | 1 | 0,01% | Exótica |
| *Spondias dulcis Parkinson* | Cajarana | Anacardiaceae | 1 | 0,01% | Exótica |
| *Casuarina equisetifolia L.* | Casuarina | Casuarinaceae | 1 | 0,01% | Exótica |
| *Cassia fistula L.* | Chuva-de-ouro | Fabaceae | 1 | 0,01% | Exótica |
| *Plumeria rubra L.* | Jasmim-manga | Apocynaceae | 1 | 0,01% | Exótica |
| *Leucaena leucocephala (Lam.) de Wit* | Leucena | Fabaceae | 1 | 0,01% | Exótica |
| *Annona squamosa L.* | Pinha | Annonaceae | 1 | 0,01% | Exótica |
| *Manilkara zapota (L.) P.Royen* | Sapoti | Sapotaceae | 1 | 0,01% | Exótica |
| *Paubrasilia echinata (Lam.) Gagnon, H.C.Lima & G.P.Lewis* | Pau-Brasil | Fabaceae | 30 | 0,36% | Nativa do Brasil |
| *Duranta erecta L.* | Pingo de ouro | Verbenaceae | 18 | 0,22% | Nativa do Brasil |
| *Psidium guajava L.* | Goiabeira | Myrtaceae | 11 | 0,13% | Nativa do Brasil |
| *Clitoria fairchildiana R.A.Howard* | Sombreiro | Fabaceae | 9 | 0,11% | Nativa do Brasil |
| *Pachira aquatica Aubl.* | Pachira | Malvaceae | 7 | 0,08% | Nativa do Brasil |
| *Cocos nucifera L.* | Coqueiro | Arecaceae | 2 | 0,02% | Nativa do Brasil |
| *Schinus terebinthifolia Raddi* | Aroeira | Anacardiaceae | 1 | 0,01% | Nativa do Brasil |
| *Anacardium occidentale L.* | Cajueiro | Anacardiaceae | 1 | 0,01% | Nativa do Brasil |
| *Sterculia apetala (Jacq.) H.Karst.* | Chicha | Malvaceae | 1 | 0,01% | Nativa do Brasil |
| *Genipa americana L.* | Genipapo | Rubiaceae | 1 | 0,01% | Nativa do Brasil |
| *Bauhinia forficata Link* | Mororó | Fabaceae | 17 | 0,21% | Nativa da Caatinga |
| *Moquilea tomentosa Benth.* | Oiti | Chrysobalanaceae | 13 | 0,16% | Nativa da Caatinga |
| *Tabebuia aurea (Silva Manso) Benth. & Hook.f. ex S.Moore* | Craibeira | Bignoniaceae | 12 | 0,15% | Nativa da Caatinga |
| *Mimosa caesalpiniifolia Benth.* | Sabiá | Fabaceae | 6 | 0,07% | Nativa da Caatinga |
| *Spondias purpurea L.* | Siriguela | Anacardiaceae | 5 | 0,06% | Nativa da Caatinga |
| *Spondias tuberosa Arruda* | Umbuzeiro | Anacardiaceae | 3 | 0,04% | Nativa da Caatinga |
| *Cenostigma pyramidale (Tul.) Gagnon & G.P.Lewis* | Catingueira | Fabaceae | 1 | 0,01% | Nativa da Caatinga |
| *Calliandra brevipes Benth.* | Esponja | Fabaceae | 1 | 0,01% | Nativa da Caatinga |
| *Cereus jamacaru DC.* | Mandacaru | Cactaceae | 1 | 0,01% | Nativa da Caatinga |
| *Aspidosperma pyrifolium Mart. & Zucc.* | Pereiro | Apocynaceae | 1 | 0,01% | Nativa da Caatinga |
| — | Não identificada | — | 64 | 0,77% | Não identificada |
| — | Não identificada (Fabaceae) | Fabaceae | 4 | 0,05% | Não identificada |

</details>
