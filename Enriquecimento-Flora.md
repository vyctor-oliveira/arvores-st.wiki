

# Enriquecimento Taxonômico (`{flora}`) e Qualidade dos Dados

Para atualizar a nomenclatura científica dos artigos de 2013 e agregar atributos ecológicos e de conservação, todas as espécies identificadas foram consultadas na base da **Flora e Funga do Brasil** por meio do pacote [`{flora}`](https://github.com/gustavobio/flora) (`flora::get.taxa(..., replace.synonyms = TRUE)` após `flora::remove.authors()`).

Das **49 espécies identificadas**, **47** foram resolvidas diretamente na base nacional (apenas as exóticas *Cola acuminata* e *Berberis aristata* não constam na Flora do Brasil).

## Sinonímias Atualizadas Automaticamente

| Nome popular | Nome nos artigos (2013) | Nome aceito (`{flora}`) | Família (APG IV) |
|----|----|----|----|
| Pau-Brasil | *Caesalpinia echinata* Lam. | *Paubrasilia echinata* (Lam.) Gagnon, H.C.Lima & G.P.Lewis | Fabaceae |
| Catingueira | *Caesalpinia pyramidalis* Tul. | *Cenostigma pyramidale* (Tul.) Gagnon & G.P.Lewis | Fabaceae |
| Oiti | *Licania tomentosa* (Benth.) Fritsch | *Moquilea tomentosa* Benth. | Chrysobalanaceae |
| Algodão-da-praia | *Hibiscus pernambucensis* Arruda | *Talipariti pernambucense* (Arruda) Bovini | Malvaceae |
| Chicha | *Sterculia chicha* A.St.-Hil. & Naudin | *Sterculia apetala* (Jacq.) H.Karst. | Malvaceae |

## Espécies Endêmicas do Brasil e Status de Ameaça

| Espécie | Nome científico | Família | Indivíduos | Endemismo | Domínios | CNCFlora | MMA 2022 |
|:---|:---|:---|---:|:---|:---|:--:|:--:|
| Pau-Brasil | *Paubrasilia echinata (Lam.) Gagnon, H.C.Lima & G.P.Lewis* | Fabaceae | 30 | Endêmica | Mata Atlântica | EN | EN |
| Oiti | *Moquilea tomentosa Benth.* | Chrysobalanaceae | 13 | Endêmica | Mata Atlântica | — | — |
| Sombreiro | *Clitoria fairchildiana R.A.Howard* | Fabaceae | 9 | Endêmica | Amazônia\|Caatinga\|Cerrado\|Mata Atlântica | — | — |
| Sabiá | *Mimosa caesalpiniifolia Benth.* | Fabaceae | 6 | Endêmica | Caatinga | LC | — |
| Umbuzeiro | *Spondias tuberosa Arruda* | Anacardiaceae | 3 | Endêmica | Caatinga\|Cerrado | — | — |
| Catingueira | *Cenostigma pyramidale (Tul.) Gagnon & G.P.Lewis* | Fabaceae | 1 | Endêmica | Caatinga | — | — |
| Genipapo | *Genipa americana L.* | Rubiaceae | 1 | Não endêmica | Amazônia\|Caatinga\|Cerrado\|Mata Atlântica\|Pantanal | LC | — |
| Mandacaru | *Cereus jamacaru DC.* | Cactaceae | 1 | Endêmica | Caatinga\|Cerrado | — | — |

## Distribuição por Estabelecimento na Flora do Brasil

| Estabelecimento (Flora do Brasil) | Espécies | Indivíduos |
|:----------------------------------|---------:|-----------:|
| Cultivada                         |       18 |      7.670 |
| Naturalizada                      |       10 |        208 |
| Não catalogada / sem status       |        4 |        203 |
| Nativa                            |       17 |        126 |

## Correções e Anonimização Aplicadas na Curadoria

- **Anonimização**: remoção das colunas `rua` e `no_da_casa` para preservar a privacidade residencial.
- **Erro de digitação em copa (`arv_id == 4352`)**: na planilha bruta consta `copa_diametro_m = 577` m para uma acácia de `4,08 m` de altura no bairro AABB (o que produziria `261.482 m²` em uma única árvore). O valor foi corrigido para `5,77 m`, reproduzindo exatamente o máximo da Classe A na Tabela 7 do Artigo 2 (`120,18 m²`).
- **Alturas zeradas (`altura_m == 0`)**: 2 registros com copa superior a 2 m foram convertidos para `NA` (o protocolo do censo media apenas árvores a partir de `0,30 m`).
- **Sinalização de poda drástica (`poda_drastica`)**: 319 árvores receberam o valor sentinela `copa_diametro_m == 0,07 m` (ou observação textual de poda drástica) e agora possuem indicador booleano explícito.
- **Correções taxonômicas e de origem**: correção de famílias da Tabela 1 do Artigo 1 (`Aspidosperma pyrifolium` → *Apocynaceae*, `Duranta erecta` → *Verbenaceae*, unificação de *Leguminoseae/Mimosoideae/Mimosaceae* → *Fabaceae*), recuperação de `"Clitoria"` → *Sombreiro* (totalizando os exatos 9 indivíduos reportados nos dois artigos), `"Chuva-de-ouro"` (*Cassia fistula*) e `"Jasmim-manga"` (*Plumeria rubra*), além da limpeza de sufixos `/PORTUGUES/NA` nos nomes vernaculares retornados pelo `{flora}`.
