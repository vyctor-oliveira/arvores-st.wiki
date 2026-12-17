

# Árvores Urbanas de Serra Talhada – PE

Bem-vindo à documentação completa do projeto **arvores-st**: um pipeline reproduzível em R (`{targets}` + `{tarchetypes}` + `uvr`) dedicado à curadoria, anonimização, enriquecimento botânico (`{flora}`), estruturação em banco **SQLite**, geração de mapas interativos (**GeoLibre** e **GeoJSON**) e reprodução dos resultados científicos do **Censo Arborístico de Serra Talhada – PE (2011–2012)**.

## Resumo Executivo

| Indicador | Valor |
|----|---:|
| Total de árvores georreferenciadas | 8.275 |
| Bairros do censo (bairros oficiais) | 10 (9) |
| Espécies identificadas (resolvidas no `{flora}`) | 49 (47) |
| Espécies endêmicas do Brasil (`{flora}`) | 7 (63 indivíduos) |
| Espécies ameaçadas MMA 2022 (`EN`) | 1 (*Paubrasilia echinata* — 30 indivíduos) |
| Árvores com poda drástica (`copa <= 0,07 m` ou anotação) | 319 (3,85%) |
| Altura média / diâmetro médio de copa | 3,91 m / 3,78 m |
| Cobertura arbórea bruta (soma das copas) | 116.843,8 m² |
| Cobertura arbórea líquida (sem sobreposição) | 111.158,8 m² (sobreposição: 4,87%) |

## Navegação da Wiki

| Página | Conteúdo |
|----|----|
| [Censo Arborístico](Censo-Arboristico) | História, protocolo de campo (2011–2012), georreferenciamento e conclusões dos artigos originais |
| [Cobertura e Espécies](Cobertura-e-Especies) | Reprodução do Artigo 1: mapa de São Cristóvão, histogramas e tabelas de espécies/origem |
| [Classes Sociais e Bairros](Classes-Sociais-e-Bairros) | Reprodução do Artigo 2: indicadores por classe social (A–D), resumo dos 10 bairros e diversidade |
| [Enriquecimento com `{flora}`](Enriquecimento-Flora) | Atualização taxonômica (Flora e Funga do Brasil), endemismo, ameaças e correções de dados |
| [Banco de Dados SQLite](Banco-de-Dados-SQLite) | Modelo relacional (ER), chaves estrangeiras, views SQL, exemplos e dicionário de dados (84 colunas) |
| [Mapa Interativo e GeoJSON](Mapa-Interativo-e-GeoJSON) | Projeto GeoLibre (`arvores_st.geolibre.json`) e GeoJSONs RFC 7946 preparados para ícones |
| [Pipeline e Reprodução](Pipeline-e-Reproducao) | Arquitetura `{targets}` + `tar_tangle()` + `uvr`, fluxo de execução e atualização desta Wiki |
