# Memorial de revisão do Documento Fundador

**ID proposto:** QEN-FUN-001-REV-001 | **Versão:** 1.0-candidata.3 | **Data:** 2026-12-25 | **Estado:** acompanhamento de candidatura, não aprovado.  
**Elaboração:** IA do Projeto, autora da revisão; não é auditoria independente.  
**Base:** [segunda candidata arquivada](../histórico/documento-fundador-1.0-candidata.2.md), [memorial anterior](../histórico/memorial-de-revisao-1.0-candidata.2.md), [proposta anterior de agenda](../histórico/agenda-de-pesquisa-1.1-candidata.md), commit a0506e26213ec0c12a05b6cd8bf2fe3c58f99d49, e reauditoria QEN-AUD-004 ([registro de proveniência](../proveniencia-auditorias.md)).  
**Resultado:** [terceira candidata](documento-fundador-1.0-candidata.3.md), [proposta de agenda 1.1](agenda-de-pesquisa-1.1-candidata.3.md) e [minuta integral da redação para vigência](minuta-texto-vigencia-1.0.md).

## Escopo, justificativa e impacto

Por solicitação do responsável, a revisão limita-se aos achados C2-01 a C2-07. Preservam-se a tese, as seções alheias a esses achados, as linhas H02, H03 e H06, os documentos de referência e as normas. Ajustes nas ilustrações existentes, remissões e metadados são consequências necessárias da nova regra e da proveniência. Nenhuma atribuição teórica ou bibliografia é reescrita para resolver os achados adiados.

| Achado | Tratamento nesta versão | Impacto |
|---|---|---|
| C2-01 | (e) examina qualquer um dos quatro fins da tese | A proteção de vidas e território, existência e prosperidade são vias autônomas de qualificação; não se exige perda de autonomia decisória em todos os casos |
| C2-02 | A precaução não altera as regras de classificação | Elimina a exceção contraditória; a decisão de agir não se confunde com o rótulo |
| C2-03 | Desafio estrutural exige exclusão pela regra 1 após exame suficiente | Provisórios e indeterminados não são rebaixados por falta de prova |
| C2-04 | Magnitude (c) obrigatória; recomposição (d) ou persistência (f) | Uma perda pequena não se torna estratégica só por irreversibilidade; dano grave e irreversível não é excluído por ocorrência breve |
| C2-05 | Redação própria de H01, H04, H05, H07 | Separação entre preditor e resultado, comparação pertinente, independência ex ante, custo em períodos sem choque e efeito total sem controle de mediador |
| C2-06 | Corpo do fundador livre de plano transitório; minuta integral e plano abaixo | Permite deliberação sobre texto determinado, destinação da agenda e precedência normativa |
| C2-07 | Registro descritivo com IDs, localizadores e hashes SHA-256 | Cadeia de identificação dos quatro arquivos, sem publicar anexos integrais em repositório público |

## Verificação lógica da regra (teste editorial, não auditoria independente)

Com A, B, C, E obrigatórias, a estrutura é A ∧ B ∧ C ∧ E ∧ (D ∨ F). D e F são, respectivamente, recomposição e persistência. Foram enumeradas por código as 4^6 = 4.096 combinações de graus (A = ausente, S = sem informação, P = plausível, D = demonstrada). A ordem das regras é determinante quando uma classificação demonstrada também satisfaz o limiar provisório.

| Resultado | Combinações |
|---|---:|
| Não é questão estratégica nacional | 2881 |
| Indeterminada | 1023 |
| Questão estratégica provisória | 185 |
| Questão estratégica nacional | 7 |
| Total | 4096 |

Foram testadas 18432 transições unitárias na ordem A → S → P → D, sem rebaixamento (0 violações). A ordem serve somente para verificar monotonicidade formal, não afirma equivalência epistemológica entre ausência e desconhecimento. Há 7 combinações demonstradas também satisfazendo o limiar provisório; a prioridade da regra 2 resolve a sobreposição. Cada combinação recebe um único resultado.

| Caso hipotético | Graus a b c d e f | Resultado |
|---|---|---|
| Perda recorrente de vidas em escala grave, com autonomia decisória preservada (e demonstrada por proteção) | D D D D D D | Questão estratégica |
| Perda pequena de difícil recomposição | D D A D D D | Não é |
| Interrupção grave e breve, com recuperação integral rápida e sem consequências persistentes | D D D A D A | Não é |
| Choque breve, dano irreversível relevante | D D D D D A | Questão estratégica |
| Catástrofe plausível sem efeito em nenhum fim no recorte | P P P P A P | Não é |
| Magnitude não examinada | D D S D D D | Indeterminada |
| Todas as condições plausíveis | P P P P P P | Provisória |
| Persistência ausente e recomposição não examinada | D D D S D A | Indeterminada |

A enumeração verifica consistência da decisão codificada, não validade empírica dos critérios, nem concordância entre avaliadores. Não foram ampliadas as ilustrações do corpo além das adaptações necessárias ao novo teste.

## Revisão das hipóteses

| ID | Justificativa da alteração | Limite remanescente |
|---|---|---|
| H01 | Preditores codificados antes da decisão, resultado posterior independente (custo efetivo de correção); contribuição incremental de cada atributo além da urgência | Definir horizonte, unidade de custo, estratégia preditiva e tratamento de decisões ainda não corrigidas ou censuradas; não interpretar desempenho preditivo como causalidade |
| H04 | Comparação entre programas apoiados com e sem condições; resultado de setor sem apoio não é refutação da diferença entre regimes | Seleção dos beneficiários e condições de identificação do efeito exigem desenho próprio |
| H05 | Independência definida antes do choque; falhas conjuntas continuam na amostra, e períodos sem choque contam no custo total | Fixar desconto, horizonte, exposição e valoração de perdas antes da comparação |
| H07 | Efeitos totais separados de desigualdade e degradação, com controles antecedentes e infraestrutura analisada como possível mediadora | Modelo causal explícito, censura do tempo de recuperação, qualidade de medição e confundimento residual |

As sete linhas da tabela são literalmente idênticas na candidata.3 e na proposta de agenda 1.1-candidata.3. H02, H03 e H06 permanecem idênticas à candidata.2. A unificação definitiva não ocorreu; até deliberação, a agenda 1.0 conserva sua redação e referência. Nenhuma hipótese foi testada.

## Plano de transição documental — proposta, sem efeito atual

1. **Objeto preciso da deliberação:** aprovar conjuntamente, mediante manifestação expressa, a terceira candidata, a minuta integral da versão 1.0, o novo referente da expressão “documento fundador” e a agenda 1.1 revisada. A [minuta integral](minuta-texto-vigencia-1.0.md) apresenta o texto futuro, com apenas dois campos de metadados factuais ainda indeterminados: data real e referência da decisão. Retirar os dois avisos editoriais iniciais e preencher somente esses campos na promoção. O corpo a partir da tese central é idêntico ao da candidata.3. Nenhuma outra alteração de mérito fica autorizada por este plano.
2. **Fundador:** publicar o texto deliberado em `00-documento-fundador/vigência/documento-fundador-1.0.md`. Arquivar a terceira candidata e seu memorial, a minuta e a proposta de agenda, sem alteração, em `00-documento-fundador/histórico/`, em caminhos que preservem a identidade de versão. Manter `00-documento-fundador/documento-fundador.md` integralmente como texto fundador original e fonte histórica. Registrar as cópias e seus hashes no CHANGELOG.
3. **Agenda:** antes de substituir `02-desenvolvimento-teorico/agenda-de-pesquisa.md`, preservar sua versão 1.0, byte a byte, em `02-desenvolvimento-teorico/histórico/agenda-de-pesquisa-1.0.md`. A agenda 1.1 aprovada ocupa o caminho canônico `02-desenvolvimento-teorico/agenda-de-pesquisa.md`, com cabeçalho versão 1.1, data real, estatuto de referência analítica não normativa e remissões ajustadas ao novo fundador vigente, à versão 1.0 arquivada, à matriz e às instruções. O conteúdo da tabela H01–H07 e o restante do corpo serão os da proposta aprovada. A proposta de agenda 1.1-candidata.3 fica no histórico do fundador; a proposta anterior permanece com sua versão original. Se a agenda não for aprovada conjuntamente, não se executa este plano de promoção conjunta; submeter alternativa expressa ao responsável, sem presumir autorização.
4. **Sentido da expressão:** somente com a promoção da versão 1.0, o termo “documento fundador”, no uso referencial do Projeto, passa a designá-la; “texto fundador original” designa a fonte preservada. As instruções e normas mantêm a sua autoridade e seu texto até revisão aprovada. O README deverá distinguir as duas referências e indicar a agenda 1.1. Matriz e glossário conservam sua proveniência original até harmonização autorizada.
5. **Coerência com normas:** a regra proposta, mais precisa do que a triagem prevista em QEN-NOR-003, seção 1, não altera norma por implicação. Recomenda-se apresentar, pelo rito próprio, candidata de revisão da seção 1 do protocolo para remeter ao teste aprovado, bem como verificar a seção 2 das instruções e o glossário. Antes de aplicar o novo teste como regra normativa, resolver divergências mediante aprovação específica; enquanto persistirem, instruções e normas prevalecem no âmbito de sua competência. A eventual aprovação intelectual do fundador não importa aprovação automática de alteração normativa.
6. **Registro e integridade:** conferir versão, decisão, links relativos, hashes, identidade de hipóteses e impactos; registrar todas as operações em um commit de promoção e no CHANGELOG. As candidaturas anteriores nunca adquirem vigência retroativa.

O caminho `vigência/` permanece sem documento vigente até deliberação. Nenhuma operação de promoção, alteração do referente ou harmonização normativa foi realizada nesta revisão.

## Proveniência e limites

A reauditoria QEN-AUD-004 registrou, na candidata.2, 21 achados de base corrigidos, 4 parciais e 9 abertos; quanto à primeira candidata, 7 corrigidos, 4 parciais e 3 abertos; 12 novos achados, nenhum crítico. Trata-se de resultado histórico da auditoria, não de nova contagem validada nesta versão.

C2-08 a C2-12, FND-01, FND-14, FND-19, FND-26, CAN-08, CAN-09, CAN-11, CAN-12 e REP-01 a REP-08 permanecem fora do escopo desta alteração, salvo remissões necessárias. A bibliografia não foi reaberta; nenhuma obra fundadora foi lida integralmente neste ciclo. A confirmação dos dados da CNI foi relatada pela auditoria, não reproduzida pelo Projeto. A identificação por hash não torna um relatório externo publicamente acessível; o arquivo de correções não tem URL informada.

A redação da regra e das quatro hipóteses foi produzida neste Projeto, a partir dos diagnósticos, não por cópia de texto corretivo do auditor. Persistem limites de revisão por IA e de autoria comum do memorial. Recomenda-se reauditoria restrita ao diff e leitura humana externa das seções 2.2 e 9 antes de qualquer aprovação.
