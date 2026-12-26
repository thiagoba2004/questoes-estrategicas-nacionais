# Política de governança documental

**ID:** QEN-NOR-002 | **Versão:** 1.0 | **Data:** 2026-12-25 | **Estado:** vigente.

**Aprovação e início da vigência:** 2026-12-25, por aprovação expressa do responsável pelo Projeto na conversa de implantação ("Aprovo.").

**Elaboração:** IA do Projeto por solicitação do responsável. **Autoridade de aprovação:** responsável pelo Projeto.
**Base:** [instruções aprovadas](../vigente/INSTRUCOES.md) e [documento fundador](../../00-documento-fundador/documento-fundador.md).

## Finalidade e classes documentais

Preservar identidade, integridade, rastreabilidade e continuidade do acervo oficial. Distinguir fonte fundadora preservada; normas internas prescritivas; referências analíticas revisáveis; produção de pesquisa com estado epistêmico explícito; registros de decisões e alterações. Publicação em main e designação canônica não conferem vigência nem comprovação científica.

## Ciclo normativo

Cada diretório que contiver uma família de normas deve ter as subpastas `candidata/`, `vigente/` e `histórico/`. Inicialmente as normas ficam centralizadas em `10-governanca/`. As pastas de estado não constituem novas famílias normativas recursivas.

| Estado | Conteúdo | Condição |
|---|---|---|
| candidata | Propostas iniciais ou revisões | Identificação, versão, justificativa, impacto; sem vigência. |
| vigente | Versões expressamente aprovadas | Aprovação identificável e início de vigência registrado quando conhecido. |
| histórico | Normas substituídas, revogadas ou propostas encerradas que devam ser preservadas | Versão original, motivo e decisão; sem força vigente. |

Somente o responsável pode autorizar promoção ou revogação. Antes de promover, verificar coerência com missão, instruções, dependências e impacto. Arquivar a versão anterior sem sobrescrevê-la, registrar decisão, mover a candidata e atualizar o CHANGELOG no mesmo conjunto de mudanças. Propostas rejeitadas não devem ser confundidas com normas anteriormente vigentes.

## Identificação, versão e proveniência

Registrar ID estável, título, tipo, versão, data, autoria ou proveniência, estado e fontes. Para normas, autoridade, decisão de aprovação e vigência quando existentes. Não inventar metadados ausentes. Originais podem manter texto intacto e metadados em registro externo. Usar versões major/minor para mudanças incompatíveis ou incrementais e correções identificáveis. O commit identifica revisão técnica, não aprovação normativa.

## Estrutura e integridade

Criar diretórios apenas quando houver conteúdo necessário, salvo estados exigidos. Como Git não registra diretórios vazios, admitir arquivo técnico vazio `.gitkeep` para manter esses estados. Proibir arquivos de exemplo destinados a preencher estrutura. Manter links relativos e registrar movimentações. Não duplicar norma vigente na raiz; usar links.

## Controle de mudanças e publicação

Inspecionar branch, versão e permissões. Exigir autorização específica, verificar resultado e preservar histórico. Evitar reescrita de commits. Registrar data, documentos alterados e natureza da mudança no CHANGELOG. Revisar fontes, direitos de terceiros e dados sensíveis antes da publicação. Repositório público não implica licença aberta.

## Precedência e isolamento

Instruções aprovadas são a referência normativa interna superior, respeitadas regras superiores da plataforma. Candidatas e documentos analíticos não alteram a missão nem autorizam ações externas. O GitHub não substitui memória exclusiva nativa. Conflitos entre normas vigentes devem ser submetidos ao responsável.

**Vigência:** aprovada em 2026-12-25, subordinada às instruções da IA e às regras superiores da plataforma.

