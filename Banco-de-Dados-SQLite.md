

# Banco de Dados Relacional SQLite

Em vez de espalhar múltiplos arquivos `.csv` pelo projeto, todos os dados tabulares, dimensões, mapeamentos de auditoria, resumos agregados e labels foram consolidados em um único banco relacional: **`output/arvores_st.sqlite`**, construído com `PRAGMA foreign_keys = ON`, índices e verificação estrita via `PRAGMA foreign_key_check`.

## Diagrama Entidade-Relacionamento

``` mermaid
erDiagram
    classes_sociais ||--o{ bairros : "classe_social"
    classes_sociais ||--|| classes_sociais_resumo : "classe_social"
    bairros ||--o{ arvores : "bairro_id"
    bairros ||--|| bairros_resumo : "bairro_id"
    bairros ||--o{ sinonimos_bairros : "bairro_id"
    especies ||--o{ arvores : "especie_id"
    especies ||--o{ sinonimos_especies : "especie_id"

    classes_sociais {
        TEXT classe_social PK
        TEXT label
        TEXT area_terreno_classe
        REAL calcadas_km
        TEXT cor_hex
    }
    bairros {
        INTEGER bairro_id PK
        TEXT bairro_censo
        TEXT bairro_oficial
        TEXT label
        TEXT classe_social FK
    }
    especies {
        INTEGER especie_id PK
        TEXT especie
        TEXT label
        TEXT nome_cientifico
        INTEGER flora_id
        TEXT familia
        TEXT origem
        TEXT endemismo_brasil
        TEXT status_ameaca_mma
    }
    arvores {
        INTEGER arv_id PK
        INTEGER bairro_id FK
        INTEGER especie_id FK
        REAL longitude
        REAL latitude
        REAL copa_diametro_m
        REAL area_copa_m2
        REAL altura_m
        INTEGER poda_drastica
    }
```

## Tabelas e Views Disponíveis

| Tipo   | Objeto SQL                      | Registros |
|:-------|:--------------------------------|----------:|
| Tabela | `arvores`                       |     8.275 |
| Tabela | `bairros`                       |        10 |
| Tabela | `bairros_resumo`                |        10 |
| Tabela | `classes_sociais`               |         4 |
| Tabela | `classes_sociais_resumo`        |         4 |
| Tabela | `dicionario_dados`              |        84 |
| Tabela | `especies`                      |        51 |
| Tabela | `sinonimos_bairros`             |        16 |
| Tabela | `sinonimos_especies`            |        97 |
| View   | `vw_arvores_completa`           |     8.275 |
| View   | `vw_bairros_completa`           |        10 |
| View   | `vw_especies_por_classe`        |        51 |
| View   | `vw_estatisticas_classe_social` |         8 |
| View   | `vw_estatisticas_origem`        |         4 |
| View   | `vw_variedade_especies`         |        51 |

## Exemplos de Consultas SQL

``` sql
-- 1. Espécies endêmicas do Brasil por classe social (usando a view pronta)
SELECT
  classe_social_label,
  especie_label,
  COUNT(*) AS n_arvores,
  ROUND(AVG(area_copa_m2), 2) AS copa_media_m2
FROM vw_arvores_completa
WHERE endemismo_brasil = 'Endêmica'
GROUP BY classe_social_label, especie_label
ORDER BY n_arvores DESC;

-- 2. Reprodução direta da Tabela 7 do Artigo 2
SELECT classe_social, indice, estatisticas_descritivas
FROM vw_estatisticas_classe_social;

-- 3. Consultar labels e unidades de uma tabela
SELECT coluna, label, tipo, unidade, descricao
FROM dicionario_dados
WHERE tabela = 'arvores';
```

## Dicionário de Dados Completo (`dicionario_dados`)

<details>
<summary><strong>Tabela — Dicionário completo com labels, tipos, unidades e descrições (84 colunas)</strong></summary>

| Tabela | Coluna | Label | Tipo | Unidade | Descrição |
|:---|:---|:---|:---|:---|:---|
| `arvores` | `arv_id` | ID da árvore | INTEGER | — | Número identificador individual da árvore no censo (chave primária) |
| `arvores` | `bairro_id` | ID do bairro | INTEGER | — | Chave estrangeira para bairros(bairro_id) |
| `arvores` | `especie_id` | ID da espécie | INTEGER | — | Chave estrangeira para especies(especie_id) |
| `arvores` | `utm_x` | Coordenada UTM X (Easting) | REAL | m | Coordenada Leste em SIRGAS 2000 / UTM zona 24S (EPSG:31984) |
| `arvores` | `utm_y` | Coordenada UTM Y (Northing) | REAL | m | Coordenada Norte em SIRGAS 2000 / UTM zona 24S (EPSG:31984) |
| `arvores` | `longitude` | Longitude (WGS84) | REAL | graus | Longitude geográfica em EPSG:4326 |
| `arvores` | `latitude` | Latitude (WGS84) | REAL | graus | Latitude geográfica em EPSG:4326 |
| `arvores` | `copa_diametro_m` | Diâmetro da copa | REAL | m | Diâmetro horizontal da copa medido com trena (valor 577 m da arv 4352 corrigido para 5,77 m) |
| `arvores` | `area_copa_m2` | Área de projeção da copa | REAL | m² | Área circular estimada da copa: pi \* (copa_diametro_m / 2)^2 |
| `arvores` | `altura_m` | Altura estimada | REAL | m | Altura estimada da árvore pelo método de sobreposição visual (valores 0 convertidos para NULL) |
| `arvores` | `porte` | Porte da árvore | TEXT | — | Classificação de porte por altura: Pequeno (\< 3 m), Médio (3 a 6 m), Grande (\> 6 m) |
| `arvores` | `poda_drastica` | Poda drástica | INTEGER | bool (0/1) | Indica árvore com poda drástica/tronco sem copa (copa_diametro_m \<= 0,07 m ou anotação de campo) |
| `arvores` | `distancia_entre_arvores_m` | Espaçamento na calçada | REAL | m | Distância medida em campo até a árvore adjacente na mesma calçada |
| `arvores` | `dist_vizinho_m` | Distância ao vizinho mais próximo | REAL | m | Distância euclidiana calculada em UTM (EPSG:31984) até a árvore georreferenciada mais próxima |
| `arvores` | `icone_tipo` | Tipo de ícone (indivíduo) | TEXT | — | Tipo de ícone no mapa (sobrescrito para ‘podada’ quando poda_drastica = 1) |
| `arvores` | `escala_icone` | Escala do ícone | REAL | fator | Fator multiplicador (0,55 a 1,80) proporcional ao porte da árvore para escalar ícones no mapa |
| `bairros` | `bairro_id` | ID do bairro | INTEGER | — | Identificador único do bairro (chave primária) |
| `bairros` | `bairro_censo` | Bairro (censo/artigo) | TEXT | — | Nome do bairro utilizado no censo arborístico e na Figura 3 do Artigo 2 (mantém CAGEPE e Mutirão separados) |
| `bairros` | `bairro_oficial` | Bairro oficial | TEXT | — | Denominação oficial municipal do bairro em Serra Talhada - PE |
| `bairros` | `label` | Rótulo do bairro | TEXT | — | Rótulo legível combinando nome do censo e nome oficial quando diferem |
| `bairros` | `classe_social` | Classe social | TEXT | — | Chave estrangeira para classes_sociais(classe_social) |
| `bairros_resumo` | `bairro_id` | ID do bairro | INTEGER | — | Chave primária e estrangeira para bairros(bairro_id) |
| `bairros_resumo` | `n_arvores` | Total de árvores | INTEGER | indivíduos | Número de indivíduos arbóreos censitados no bairro |
| `bairros_resumo` | `riqueza_especies` | Riqueza de espécies | INTEGER | espécies | Número de espécies identificadas distintas no bairro |
| `bairros_resumo` | `indice_shannon` | Índice de Shannon (H’) | REAL | nats | Índice de diversidade de Shannon-Wiener em log natural (excluindo não identificadas) |
| `bairros_resumo` | `pct_exoticas` | Percentual de exóticas | REAL | % | Percentual de árvores de espécies exóticas entre as identificadas |
| `bairros_resumo` | `pct_nativas_caatinga` | Percentual nativas da Caatinga | REAL | % | Percentual de árvores nativas da Caatinga entre as identificadas |
| `bairros_resumo` | `pct_nativas_brasil` | Percentual nativas do Brasil | REAL | % | Percentual de árvores nativas do Brasil (fora Caatinga) entre as identificadas |
| `bairros_resumo` | `pct_poda_drastica` | Percentual com poda drástica | REAL | % | Percentual de árvores submetidas a poda drástica |
| `bairros_resumo` | `altura_media_m` | Altura média | REAL | m | Média aritmética da altura das árvores |
| `bairros_resumo` | `altura_mediana_m` | Altura mediana | REAL | m | Mediana da altura das árvores |
| `bairros_resumo` | `copa_diametro_medio_m` | Diâmetro médio da copa | REAL | m | Média aritmética do diâmetro da copa |
| `bairros_resumo` | `area_copa_media_m2` | Área média da copa | REAL | m² | Média aritmética da área individual de copa |
| `bairros_resumo` | `area_copa_bruta_m2` | Cobertura arbórea bruta | REAL | m² | Soma das áreas individuais de copa sem descontar sobreposição |
| `bairros_resumo` | `area_copa_liquida_m2` | Cobertura arbórea líquida | REAL | m² | Área da união espacial das copas em UTM (descontando sobreposição) |
| `bairros_resumo` | `sobreposicao_copa_pct` | Sobreposição de copas | REAL | % | Percentual de redução entre cobertura bruta e líquida devido a copas sobrepostas |
| `bairros_resumo` | `dist_vizinho_mediana_m` | Mediana da distância ao vizinho | REAL | m | Mediana da distância euclidiana até a árvore mais próxima |
| `classes_sociais` | `classe_social` | Classe social | TEXT | — | Classificação socioespacial do bairro conforme área média de terreno (A, B, C, D; Lundgren & Silva, 2013) |
| `classes_sociais` | `label` | Rótulo da classe social | TEXT | — | Rótulo legível da classe social com a faixa de área média de terreno |
| `classes_sociais` | `area_terreno_classe` | Faixa de área de terreno | TEXT | m² | Critério de área média de terreno residencial usado na classificação (Tabela 1 do Artigo 2) |
| `classes_sociais` | `calcadas_km` | Extensão de calçadas | REAL | km | Comprimento total de calçadas na classe social (Tabela 2 do Artigo 2) |
| `classes_sociais` | `cor_hex` | Cor da classe social | TEXT | hex | Código hexadecimal de cor para mapas temáticos por classe social |
| `classes_sociais_resumo` | `classe_social` | Classe social | TEXT | — | Chave primária e estrangeira para classes_sociais(classe_social) |
| `classes_sociais_resumo` | `n_arvores` | Total de árvores | INTEGER | indivíduos | Número de árvores censitadas na classe social |
| `classes_sociais_resumo` | `adensamento_arv_km` | Índice de adensamento (AD) | REAL | árvores/km | Número de árvores por quilômetro de calçada (Tabela 2 do Artigo 2) |
| `classes_sociais_resumo` | `riqueza_especies` | Riqueza de espécies | INTEGER | espécies | Número de espécies identificadas distintas na classe social |
| `classes_sociais_resumo` | `indice_shannon` | Índice de Shannon (H’) | REAL | nats | Índice de diversidade de Shannon-Wiener (Tabela 6 do Artigo 2) |
| `classes_sociais_resumo` | `pct_exoticas` | Percentual de exóticas | REAL | % | Percentual de árvores exóticas entre as identificadas |
| `classes_sociais_resumo` | `pct_nativas_caatinga` | Percentual nativas da Caatinga | REAL | % | Percentual de árvores nativas da Caatinga |
| `classes_sociais_resumo` | `pct_nativas_brasil` | Percentual nativas do Brasil | REAL | % | Percentual de árvores nativas do Brasil |
| `classes_sociais_resumo` | `pct_poda_drastica` | Percentual com poda drástica | REAL | % | Percentual de árvores submetidas a poda drástica |
| `classes_sociais_resumo` | `altura_media_m` | Altura média | REAL | m | Média aritmética da altura das árvores |
| `classes_sociais_resumo` | `altura_mediana_m` | Altura mediana | REAL | m | Mediana da altura das árvores |
| `classes_sociais_resumo` | `area_copa_media_m2` | Área média da copa | REAL | m² | Média aritmética da área individual de copa |
| `classes_sociais_resumo` | `area_copa_mediana_m2` | Área mediana da copa | REAL | m² | Mediana da área individual de copa |
| `classes_sociais_resumo` | `area_copa_bruta_m2` | Cobertura arbórea bruta | REAL | m² | Soma das áreas individuais de copa |
| `classes_sociais_resumo` | `area_copa_liquida_m2` | Cobertura arbórea líquida | REAL | m² | Área da união espacial das copas descontando sobreposição |
| `classes_sociais_resumo` | `sobreposicao_copa_pct` | Sobreposição de copas | REAL | % | Percentual de sobreposição entre copas na classe social |
| `especies` | `especie_id` | ID da espécie | INTEGER | — | Identificador único da espécie (chave primária) |
| `especies` | `especie` | Nome popular | TEXT | — | Nome comum padronizado da espécie arbórea |
| `especies` | `label` | Rótulo da espécie | TEXT | — | Rótulo legível combinando nome popular e nome científico aceito |
| `especies` | `nome_cientifico` | Nome científico aceito | TEXT | — | Nome científico aceito segundo a Flora e Funga do Brasil ({flora}) ou artigos originais |
| `especies` | `nome_cientifico_artigo` | Nome científico nos artigos | TEXT | — | Nome científico consolidado das tabelas dos artigos originais antes da atualização taxonômica |
| `especies` | `flora_id` | ID Flora do Brasil | INTEGER | — | Identificador taxonômico oficial na base Flora e Funga do Brasil ({flora}) |
| `especies` | `familia` | Família botânica | TEXT | — | Família botânica padronizada (APG IV / Flora do Brasil) |
| `especies` | `genero` | Gênero botânico | TEXT | — | Gênero botânico obtido via {flora} ou extraído do binômio |
| `especies` | `origem` | Origem (artigos) | TEXT | — | Classificação biogeográfica dos artigos originais (Exótica, Nativa da Caatinga, Nativa do Brasil) |
| `especies` | `estabelecimento_flora` | Estabelecimento (Flora do Brasil) | TEXT | — | Status de estabelecimento na Flora do Brasil (Nativa, Naturalizada, Cultivada) |
| `especies` | `endemismo_brasil` | Endemismo no Brasil | TEXT | — | Indica se a espécie é endêmica do Brasil segundo a Flora do Brasil |
| `especies` | `dominios_fitogeograficos` | Domínios fitogeográficos | TEXT | — | Biomas/domínios de ocorrência segundo a Flora do Brasil separados por ‘\|’ |
| `especies` | `ocorrencia_estados` | Ocorrência por UF | TEXT | — | Estados brasileiros com ocorrência registrada na Flora do Brasil |
| `especies` | `ocorre_pe` | Ocorre em Pernambuco | INTEGER | bool (0/1) | Indica ocorrência registrada em Pernambuco (BR-PE) na Flora do Brasil |
| `especies` | `forma_vida` | Forma de vida | TEXT | — | Forma de vida botânica segundo a Flora do Brasil (Árvore, Arbusto, Palmeira, Suculenta) |
| `especies` | `habitat` | Habitat | TEXT | — | Substrato/habitat segundo a Flora do Brasil (Terrícola, Rupícola) |
| `especies` | `tipo_vegetacao` | Tipos de vegetação | TEXT | — | Fitofisionomias registradas na Flora do Brasil |
| `especies` | `status_ameaca_cnc` | Ameaça CNCFlora | TEXT | — | Categoria de ameaça de extinção segundo o CNCFlora (ex.: EN, LC) |
| `especies` | `status_ameaca_mma` | Ameaça MMA 2022 | TEXT | — | Categoria de ameaça segundo a Lista Oficial do MMA 2022 (ex.: EN) |
| `especies` | `nomes_populares_flora` | Nomes vernaculares (Flora) | TEXT | — | Nomes populares adicionais catalogados na Flora do Brasil |
| `especies` | `icone_tipo` | Tipo de ícone padrão | TEXT | — | Categoria morfológica para seleção de ícone no mapa (arvore, palmeira, cacto, conifera, arbusto, indefinida) |
| `especies` | `cor_origem` | Cor por origem | TEXT | hex | Código hexadecimal de cor associado à origem biogeográfica da espécie |
| `sinonimos_bairros` | `termo_original` | Bairro bruto (planilha) | TEXT | — | Grafia normalizada (minúscula) encontrada na planilha original do censo |
| `sinonimos_bairros` | `bairro_id` | ID do bairro | INTEGER | — | Chave estrangeira para bairros(bairro_id) |
| `sinonimos_especies` | `termo_original` | Termo bruto (planilha) | TEXT | — | Grafia normalizada (minúscula) encontrada na planilha original do censo |
| `sinonimos_especies` | `especie_id` | ID da espécie | INTEGER | — | Chave estrangeira para especies(especie_id) |

</details>
