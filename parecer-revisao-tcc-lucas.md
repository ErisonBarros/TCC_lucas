# Parecer de revisão — TCC do Lucas Valença

**Data da revisão:** 16/12/2026
**Arquivo analisado:** `Lucas_tcc.pdf`
**Repositório:** https://github.com/ErisonBarros/TCC_lucas
**Orientador:** Prof. Erison Rosa de Oliveira Barros (LABAT/DECART/CTG/UFPE)

## 1. Identificação e status do arquivo

- **Tema:** pipeline de ETL geoespacial para apoiar as atividades finalísticas do CREA-PE, especialmente a Gerência de Fiscalização (GFI), transformando registros do SITAC em base georreferenciada para análises espaciais, mapas estáticos e dinâmicos e relatórios técnicos.
- **Classificação do arquivo:** PARCIAL (Nível 1). Introdução, referencial teórico e metodologia estão escritos; Resultados e Discussão e Conclusão estão apenas com o título, sem conteúdo.
- **Não foi possível verificar:** título oficial do trabalho, capa, resumo/abstract, objetivos geral e específicos formalizados, período e volume dos dados do SITAC, resultados numéricos, mapas produzidos e conclusões — porque essas partes não constam do documento recebido. Isso é limitação do arquivo, não necessariamente deficiência do autor.
- **Nota:** não calculável nesta versão. Resultados (15%), Discussão (10%) e Conclusões (10%) são critérios essenciais e estão ausentes; atribuir nota agora puniria a incompletude do arquivo, não a qualidade do trabalho.

## 2. Síntese

O trabalho propõe extrair registros de documentos de fiscalização e denúncias do SITAC em CSV, tratá-los com Python/Pandas, validar coordenadas originais, geocodificar hierarquicamente os endereços sem coordenada confiável (Geopy), converter para camada geoespacial com GeoPandas, validar espacialmente (ponto em Pernambuco e no município declarado) e gerar produtos: mapas estáticos no QGIS e mapas dinâmicos no Folium. A avaliação prevista usa indicadores de qualidade: percentual com coordenadas válidas, percentual geocodificado, percentual não localizado, duplicidades tratadas, tempo de execução e registros exigindo revisão manual.

## 3. Pontos fortes

1. **Problema real e bem delimitado.** Dados administrativos de fiscalização dispersos e sem padronização espacial são um problema concreto da GFI; a proposta responde a uma demanda institucional identificável.
2. **Cadeia metodológica coerente.** Problema → ETL → geocodificação hierárquica → validação espacial → produtos cartográficos → indicadores de qualidade. A ordem das etapas é tecnicamente correta.
3. **Preocupação com qualidade e rastreabilidade.** Campos `fonte_localizacao` e `status_localizacao`, preservação da base original, critério documentado para duplicidades e sinalização de casos ambíguos para revisão humana são decisões maduras e incomuns em TCC.
4. **Alerta contra falsa precisão.** O texto reconhece que centróide municipal é localização aproximada e deve ser identificado como tal — ponto que bancas costumam cobrar.
5. **Escolha justificada de software livre**, com argumento de auditabilidade, interoperabilidade (CSV, GeoJSON, GeoPackage, padrões OGC) e apoio na Lei nº 14.129/2021, não apenas custo.
6. **Redação clara e científica**, com boa progressão na introdução e referencial teórico organizado do geral (SIG) ao específico (cartografia temática).

## 4. Problemas identificados

### CRÍTICA

**C1. Resultados, discussão e conclusão ausentes.**
Localização: seções 4 e 5. Sem executar a pipeline sobre dados reais (ou ao menos uma amostra), o TCC demonstra apenas a proposta, não a solução. Impacto: não é possível verificar se os objetivos foram atingidos. Recomendação: rodar a pipeline sobre a base do SITAC disponível, reportar os indicadores já definidos na seção 3.6 e produzir pelo menos um mapa estático e um dinâmico reais.

**C2. Sistema de referência tratado de forma genérica.**
Localização: seção 3.4. O texto recomenda EPSG:4326 e "projeção métrica apropriada", mas não declara o referencial oficial: SIRGAS2000, com fusos UTM 24S e 25S para Pernambuco (Recife/Zona da Mata no 25S; parte do Sertão no 24S). Impacto: reprodutibilidade e conformidade cartográfica. Recomendação: declarar SIRGAS2000 explicitamente, indicar o fuso por área de análise e registrar o CRS em todos os produtos.

**C3. Precisão posicional da geocodificação não quantificada.**
Localização: seções 2.4, 3.4 e 3.6. O trabalho classifica o status da localização, mas não estima o erro posicional dos pontos geocodificados nem define critério de aceitação. Geocodificação por endereço em área rural de PE pode errar centenas de metros ou mais. Impacto: mapas podem sugerir precisão que a base não tem. Recomendação: validar uma amostra de pontos geocodificados contra coordenadas conhecidas (ou verificação manual no QGIS), reportar erro médio/mediano e definir limiares de confiança por nível hierárquico de geocodificação.

### IMPORTANTE

**I1. Objetivos não formalizados.**
A introdução termina com a proposta, mas não há objetivo geral nem objetivos específicos enumerados e verificáveis. Sem eles, a conclusão não terá contra o que se medir. Recomendação: incluir objetivo geral e 3–5 específicos, cada um rastreável a um resultado (ex.: "quantificar a taxa de registros espacializáveis da base do SITAC").

**I2. Dados não caracterizados.**
Não constam período de extração, número de registros, campos efetivamente presentes no CSV do SITAC, nem restrições de uso/LGPD dos dados de fiscalização e denúncias. A seção 3.2 descreve a estrutura "sugerida", não a real. Recomendação: inventariar a base real recebida e tratar explicitamente a anonimização de denunciantes e fiscalizados nos produtos.

**I3. Serviço de geocodificação não especificado.**
"Geopy" é biblioteca, não serviço: falta dizer qual geocodificador foi/será usado (Nominatim/OSM, Google, outro), seus limites de uso, taxa de requisições e termos. Nominatim tem política de uso restritiva para volume; Google exige chave e tem custo. Recomendação: nomear o serviço, justificar e descrever como os limites foram respeitados (cache, pausa entre requisições etc.).

**I4. Referencial teórico sem literatura aplicada ao caso.**
As referências são clássicas e corretas (Câmara et al. 2001; Longley et al. 2015; Burrough et al. 2015; Kimball & Caserta 2004), mas não há nenhum estudo aplicado de geocodificação de dados administrativos, fiscalização ou gestão pública brasileira para dialogar na discussão. Recomendação: incluir 3–5 trabalhos aplicados recentes (periódicos de geoinformação/gestão pública) e usá-los na discussão dos resultados.

**I5. Referência sem citação e citações a conferir.**
Inmon (2005) consta das referências, mas não foi localizado no texto analisado. Conferir também se todas as citações do texto estão na lista final e padronizar no formato ABNT NBR 6023, com "Acesso em:" completo (dia, mês abreviado e ano) nas fontes online — as datas atuais estão truncadas ("Acesso em: 20 out. 2026" quebrado entre linhas e sem conferir se 2026 é mesmo o ano do acesso).

### MODERADA

**M1. Análises espaciais apenas listadas.**
Contagem por município, série temporal e "concentrações" são citadas sem método: concentração por qual técnica (densidade kernel? Moran? simples contagem)? Definir método, parâmetros e justificativa, ou reduzir a promessa ao que será entregue.

**M2. Validação espacial incompleta.**
Verificar "ponto em Pernambuco e no município declarado" é necessário, mas não suficiente: coordenadas trocadas (lat/long invertidas), sinal negativo ausente (PE fica em lat ≈ −7 a −9, long ≈ −35 a −42) e pontos no oceano devem entrar nas regras de validação explicitamente.

**M3. Reprodutibilidade do código.**
O TCC não menciona repositório de código, versões das bibliotecas nem ambiente. Para um trabalho cuja contribuição é uma pipeline, o código versionado (GitHub) com README de execução é parte da entrega científica.

**M4. Estrutura formal incompleta.**
Faltam capa, folha de rosto, resumo/abstract, palavras-chave, listas e sumário, conforme o modelo do curso. O Quadro 1 está bem construído, mas a fonte ("elaboração própria, 2026") e a numeração devem seguir o padrão ABNT adotado.

### MENOR

- Padronizar "Crea-PE" vs "CREA-PE" (o texto usa as duas formas).
- "Uma pipeline" / "a pipeline": manter um único gênero ao longo do texto.
- Revisar concordância pontual ("o crescimento do volume de dados ... têm ampliado" → "tem ampliado").
- Títulos de seção com numeração consistente (2.3, 2.4 etc. aparecem colados ao parágrafo anterior em alguns pontos da extração — conferir a diagramação original).

## 5. Matriz de avaliação (parcial)

| Critério | Peso | Estado | Observação |
|---|---:|---|---|
| Tema e delimitação | 10% | Avaliável | Relevante, atual e bem delimitado |
| Problema e objetivos | 10% | Parcialmente avaliável | Problema claro; objetivos não formalizados |
| Fundamentação teórica | 15% | Avaliável | Sólida, mas sem literatura aplicada |
| Metodologia | 20% | Avaliável | Coerente; faltam CRS oficial, serviço de geocodificação e critério de precisão |
| Resultados | 15% | Não verificável | Seção vazia no arquivo recebido |
| Discussão | 10% | Não verificável | Seção vazia no arquivo recebido |
| Conclusões | 10% | Não verificável | Seção vazia no arquivo recebido |
| Redação e normalização | 5% | Parcialmente avaliável | Boa redação; normalização incompleta |
| Contribuição | 5% | Parcialmente avaliável | Potencial real para a GFI; depende da execução |

## 6. Correções obrigatórias antes da banca

1. Executar a pipeline sobre dados reais do SITAC e escrever Resultados e Discussão com os indicadores da seção 3.6.
2. Escrever a Conclusão respondendo ao problema e aos objetivos (que precisam ser formalizados).
3. Declarar SIRGAS2000 e os fusos UTM aplicáveis; registrar CRS em todos os mapas.
4. Nomear o serviço de geocodificação e quantificar o erro posicional em amostra de validação.
5. Caracterizar a base real (período, volume, campos, restrições/LGPD).
6. Completar a estrutura formal (capa, resumo, sumário) e padronizar referências ABNT.

## 7. Perguntas prováveis da banca

1. Qual foi a taxa de registros espacializáveis da base do SITAC e o que explica os não localizados?
2. Como você garante que um ponto geocodificado está no lugar certo? Qual o erro posicional estimado?
3. Por que SIRGAS2000/UTM e não apenas coordenadas geográficas para os produtos finais?
4. O que acontece com a pipeline quando o SITAC mudar o layout do CSV? Como ela detecta a mudança?
5. Como os dados de denúncias foram tratados quanto à LGPD nos mapas dinâmicos?
6. Qual a diferença prática, para a GFI, entre o mapa estático e o dinâmico que você produziu?
7. Se a GFI adotar a pipeline, quem mantém o código e com que frequência ela deve rodar?

## 8. Parecer final

O TCC tem tema relevante, problema bem posto e metodologia tecnicamente coerente, com maturidade incomum no tratamento de qualidade e rastreabilidade dos dados. Na versão recebida, porém, ele é uma **proposta bem fundamentada, ainda não uma solução demonstrada**: faltam a execução sobre dados reais, os resultados, a discussão e a conclusão. Cumpridas as correções obrigatórias — sobretudo rodar a pipeline, quantificar a qualidade posicional e declarar o referencial geodésico oficial — o trabalho tem condições de ser defendido com segurança e de gerar contribuição prática real para a fiscalização do CREA-PE.

---
*Revisão formativa gerada a partir do arquivo `Lucas_tcc.pdf` recebido em 16/12/2026. Ausências apontadas referem-se ao documento analisado; se existirem versões mais completas das seções 4 e 5, o parecer deve ser atualizado.*
