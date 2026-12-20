---
id: brain-6c2a6fe514b26e141d58
type: knowledge
title: Ausência de evidência não é status operacional
created: '2026-09-21T17:53:52Z'
created_semantics: Data de criação deste registro estruturado; não é a data de origem do conteúdo legado.
schema_version: '1.0'
legacy_content_preserved: true
updated: '2026-12-20T06:00:00Z'
relationships:
- type: derived_from
  target: BRAIN/01-DIARIO/Semanal/2026-W39.md
  reason: Reconcilia visibilidade, ingresso e processamento como limites distintos da evidência observada.
  source: BRAIN/99-SISTEMA/brain-v2/reports/coverage-2026-09-27-weekly.json#daily-22-25
- type: references
  target: BRAIN/70-AUTOMACOES/ARX-BACKUP-NINJAONE.md
  reason: Relação já declarada pelo autor na seção Relações; conversão de caminho literal para link navegável.
  source: BRAIN/40-CONHECIMENTO/Operacional/Ausencia-de-evidencia-nao-e-status-operacional.md#relações
- type: references
  target: BRAIN/60-AGENTES/KOWALSKI.md
  reason: Relação já declarada pelo autor na seção Relações; conversão de caminho literal para link navegável.
  source: BRAIN/40-CONHECIMENTO/Operacional/Ausencia-de-evidencia-nao-e-status-operacional.md#relações
- type: references
  target: BRAIN/20-EMPRESAS/BIKON/README.md
  reason: Relação já declarada pelo autor na seção Relações; conversão de caminho literal para link navegável.
  source: BRAIN/40-CONHECIMENTO/Operacional/Ausencia-de-evidencia-nao-e-status-operacional.md#relações
- type: references
  target: BRAIN/40-CONHECIMENTO/Operacional/Validacao-do-runtime-pos-migracao.md
  reason: Relação já declarada pelo autor na seção Relações; conversão de caminho literal para link navegável.
  source: BRAIN/40-CONHECIMENTO/Operacional/Ausencia-de-evidencia-nao-e-status-operacional.md#relações
- type: references
  target: BRAIN/40-CONHECIMENTO/Operacional/Menor-privilegio-em-monitoramento.md
  reason: Relação já declarada pelo autor na seção Relações; conversão de caminho literal para link navegável.
  source: BRAIN/40-CONHECIMENTO/Operacional/Ausencia-de-evidencia-nao-e-status-operacional.md#relações
- type: references
  target: BRAIN/70-AUTOMACOES/NOTAAS-NFSE.md
  reason: Aplica a distinção entre evidência ausente e falha confirmada ao timeout histórico de emissão fiscal.
  source: BRAIN/99-SISTEMA/brain-v2/reports/coverage-20260921.json#text-3515-3518
- type: derived_from
  target: BRAIN/01-DIARIO/Semanal/2026-W42.md
  reason: Reconcila diário ausente, inventário de metadados e transporte Git como limites de evidência distintos.
  source: BRAIN/99-SISTEMA/brain-v2/reports/coverage-2026-10-18-weekly.json
- type: derived_from
  target: BRAIN/01-DIARIO/Semanal/2026-W43.md
  reason: Reconcila evidência positiva estreita, canário sintético e transporte como provas não transitivas.
  source: BRAIN/99-SISTEMA/brain-v2/reports/coverage-2026-10-25-weekly.json
- type: derived_from
  target: BRAIN/01-DIARIO/Semanal/2026-W46.md
  reason: Separa fechamento administrativo incompleto de evidência sobre os itens operacionais.
  source: BRAIN/99-SISTEMA/brain-v2/reports/coverage-2026-11-15-weekly.json
- type: derived_from
  target: BRAIN/01-DIARIO/Semanal/2026-W47.md
  reason: Limita falha intermediária, ausência de fonte e estado negativo à camada efetivamente observada.
  source: BRAIN/99-SISTEMA/brain-v2/reports/coverage-2026-11-22-weekly.json
- type: derived_from
  target: BRAIN/01-DIARIO/2026/2026-11-24.md
  reason: Distingue prova concreta de transporte Telegram de status semântico não reconhecido pelo provider.
  source: BRAIN/99-SISTEMA/brain-v2/reports/coverage-2026-11-24-daily.json
- type: derived_from
  target: BRAIN/01-DIARIO/Semanal/2026-W48.md
  reason: Separa resposta técnica, transporte, snapshot temporal e item sem resposta como evidências de camadas distintas.
  source: BRAIN/99-SISTEMA/brain-v2/reports/coverage-2026-11-29-weekly.json
- type: derived_from
  target: BRAIN/01-DIARIO/Semanal/2026-W49.md
  reason: Limita deduplicação, publicação Git e ausência de delta às populações e camadas efetivamente observadas.
  source: BRAIN/99-SISTEMA/brain-v2/reports/coverage-2026-12-06-weekly.json
- type: derived_from
  target: BRAIN/01-DIARIO/Semanal/2026-W50.md
  reason: Limita snapshots de scheduler e ausência de diários ao instante e à superfície efetivamente observados.
  source: BRAIN/99-SISTEMA/brain-v2/reports/coverage-2026-12-13-weekly.json
- type: derived_from
  target: BRAIN/01-DIARIO/Semanal/2026-W51.md
  reason: Distingue continuidade documental repetida de nova observação operacional independente.
  source: BRAIN/99-SISTEMA/brain-v2/reports/coverage-2026-12-20-weekly.json
---

# Ausência de evidência não é status operacional

```yaml
categoria: operacional
tipo: aprendizado_permanente
fonte: consolidação semanal 2026-W28; Portal 213 Stage 1B R2.4 em 2026-08-20; qualificacao mensal ARX em 2026-09-08/09; fechamento semanal Relatorios Operacionais em 2026-09-14; consolidacao semanal 2026-W38; consolidações semanais 2026-W42/W43/W46/W47/W48/W49/W50/W51; piloto read-only de status Telegram em 2026-11-24
confiabilidade: alta
ultima_revisao: 2026-12-20
tags: [monitoramento, evidencia, recencia, revalidacao, ninjaone, backup, hyper-v, operacao, checkpoint, cobertura-temporal, paginacao, canario, prova-estreita]
```

## Princípio

Quando uma ferramenta operacional não expõe dado explícito, a conclusão correta é "sem evidência consultável", não sucesso presumido nem falha confirmada.

Evidência antiga também não comprova estado atual. Toda conclusão operacional precisa declarar fonte, horário da coleta e janela de validade adequada ao risco.

## Aplicação prática

- Em monitoramento, diferenciar ausência de job, alerta, atividade ou custom field de falha real.
- Não afirmar que backup, replicação, atualização ou remediação está OK sem campo, log, job ou evento oficial.
- Registrar a lacuna de instrumentação como pendência quando a informação for necessária para decisão.
- Criar integração, monitor, script ou custom field específico quando o dado precisa ser acompanhado de forma recorrente.
- Tratar evidência sem timestamp ou fora da janela de recência como contexto histórico, não como estado atual.
- Exigir nova coleta antes de encerrar ticket automático, incidente ou alerta cuja resolução dependa da fonte operacional.
- Não usar inventário restaurado, `nextWake`, último sucesso ou arquivo existente isoladamente como prova de funcionamento contínuo.

## Recência e revalidação

- A janela de recência deve ser definida por tipo de sinal, impacto e frequência esperada da fonte.
- Abertura automática de ticket exige evidência atual e regra aprovada. No fluxo Bitdefender -> NinjaOne, `endpoint_sem_protecao` só é acionável quando o endpoint foi visto há menos de 30 dias.
- Auto-fechamento exige uma coleta posterior à abertura que confirme resolução. Ausência do alerta anterior não basta quando a fonte não comprova o estado atual.
- Quando a fonte estiver indisponível, manter `sem evidência consultável` e registrar a necessidade de revalidação.
- Child session, processo orfao, log parcial ou marcador historico nao e autoridade operacional. Para continuar uma execucao interrompida, exigir evidence path estavel, manifest hash e validacao do estado subjacente.

## Cobertura temporal e populacao

- Primeiro e ultimo timestamp nao provam que todos os eventos intermediarios foram recuperados.
- Fechamento mensal exige identidade do alvo, limites de periodo e timezone, paginacao exaurida, IDs unicos, dias cobertos, lacunas e registros nao classificados explicitados.
- Snapshot corrente, barra rolante de 28 dias, metrica agregada ou nome de arquivo com competencia nao substitui a populacao do mes-calendario.
- Mes ainda aberto deve permanecer parcial: datas futuras sao fora da janela, nao falha de coleta; intervalo decorrido sem registros exige classificacao propria.
- Ausencia de sessoes em um dia nao autoriza inferir zero incidentes, sucesso do backup ou destruicao de historico.
- Artefato valido, submissao ao transporte, ACK do provider, entrega na caixa e leitura humana sao estados separados; ausencia do recibo de um deles nao pode ser preenchida pelo outro.
- Coleta upstream, composicao do relatorio, materializacao no cache e consumo pelo cron sao estados separados. Cache semanal ausente ou invalido prova indisponibilidade no ponto de consumo, mas nao autoriza afirmar que a coleta nao ocorreu nem que o provider estava indisponivel.
- Dados autenticados disponiveis podem sustentar uma saida parcial quando o pedido autoriza esse recorte, mas datas, populacao observada e limitacoes precisam acompanhar cada metrica. Essa excecao por request nao converte ausencia em zero nem relaxa o gate de cobertura mensal.

## Reconciliação entre contextos — semana 2026-W39

A falta de acesso às fontes do Brain em 22/09, a recusa de inspeção protegida registrada no diário de 23/09 e a ausência de resposta do Faturamento reconciliada em 25/09 não são o mesmo tipo de falha. O padrão comum é limitar o diagnóstico à etapa observada: visibilidade do revisor, admissão da inspeção e processamento da mensagem, respectivamente. Visibilidade posteriormente restaurada não encerra cobertura editorial; inspeção recusada não diagnostica o provider; ingresso comprovado seguido de falha de compactação supera a hipótese de ausência de entrada, mas não atesta toda a saúde do canal.

Preservar hipótese anterior como histórica e ligar a correção à evidência posterior evita ampliar permissões ou repetir operações com base no sintoma errado. Fontes desta síntese: [[01-DIARIO/2026/2026-09-22|22/09]], [[01-DIARIO/2026/2026-09-23|23/09]] e [[01-DIARIO/2026/2026-09-25|25/09]], lidas na [[01-DIARIO/Semanal/2026-W39|revisão semanal]]. O caso de inspeção mantém a ressalva dos recibos ausentes; não foi reautenticado nem reexecutado nesta revisão.

## Saúde do gateway não comprova execução nem API — caso de 01/10/2026

No reteste Cresol, o pai registrou `health.ok` e plugin carregado; uma execução curta conseguiu responder sobre o catálogo, mas a tentativa posterior com ferramentas voltou a terminar em `gateway_draining` antes da chamada ao banco. São provas de camadas diferentes: saúde RPC, capacidade efetiva da ferramenta, conclusão do executor e comunicação/autenticação remota. Uma não substitui a outra.

`cresol_secret_preflight` era uma verificação local de metadados, não teste de API. O relato permite localizar o bloqueio antes da rede; não permite declarar a Cresol saudável ou indisponível, reutilizar o HTTP 502 histórico como resultado novo ou tratar a descoberta curta como recuperação estável. Reconciliar o que ocorreu e exigir mudança causal antes de repetir evita testes cegos e efeitos duplicados. Reparo/restart não herda autorização de um teste bancário.

Fonte: checkpoints selecionados do grupo Faturamento e resposta do Darth dedicada, com hashes/posições no recibo `BRAIN/99-SISTEMA/brain-v2/reports/coverage-2026-10-02-daily.json`; cronologia preservada em [[40-CONHECIMENTO/Financeiro/Homologacao-bancaria-nao-autoriza-producao|homologação bancária]]. Não houve validação live nesta revisão.

## Exemplo conectado

Em 2026-07-07, o NinjaOne expôs inventário, conectividade, volumes, alertas e atividades de `HOST1 | Magnitos Granitos`, mas não expôs conclusão de backup nem status de Hyper-V replication. O status correto foi registrar ausência de evidência e apontar instrumentação necessária.

Em 2026-08-20, no Portal 213 Stage 1B R2.4, execucoes anteriores foram classificadas como orfas e nao autoritativas. Sem retorno autenticado de classificacao, evidence path e `MANIFEST.sha256`, o estado correto e nao iniciar o proximo checkpoint por inferencia.

Em 2026-09-08/09, a qualificacao ARX demonstrou que estatistica corrente e barra rolante nao sustentavam relatorio mensal. A cadeia so fechou agosto depois de recuperar sessoes nativas com paginacao terminal, identidade/periodo e lacunas verificadas. Setembro permaneceu parcial e o dia 07/09 de Vila Velha ficou sem classificacao, em vez de ser convertido em sucesso ou falha.

Em 2026-09-14, o cron semanal Bitdefender encontrou o cache esperado ausente ou invalido e respondeu fail-closed. O registro correto foi indisponibilidade do relatorio no ponto de consumo; a mensagem padrao nao foi promovida a diagnostico da coleta Sentinel nem do provider.

Em 2026-W38, relatorios ARX por dados autenticados disponiveis foram aceitos apenas para os recortes explicitamente observados. O caso 2111 de agosto permaneceu insuficiente para performance mensal, enquanto requests novas puderam declarar datas, contagens e lacunas sem reescrever o predecessor.

## Evidência positiva estreita também não é transitiva — semana 2026-W43

Cinco probes mínimos responderam `OK` e um canário Sentinel/Codex devolveu o nonce solicitado com `synthetic_readonly=true`, sem ferramenta ou efeito real. Isso demonstra apenas que aqueles payloads percorreram a rota observada nos instantes testados. Não demonstra saúde geral, configuração persistente, não regressão, integração com providers ou autorização de produção.

A mesma separação vale para transporte: commit publicado e checkpoints sem delta comprovam os bytes transportados, não cobertura cognitiva ou correção operacional. Para cada conclusão, nomear a dimensão efetivamente observada e manter as demais como pendências; evidência positiva em uma camada não preenche ausência de evidência em outra. Síntese em [[01-DIARIO/Semanal/2026-W43|W43]].

## Controle encerrado com itens não verificados — semana 2026-W46

A Ronda Bikon encerrou o controle diário em `Resolvido/5000` com resumo privado `INCOMPLETO` e `0/6` respostas. Esse resultado comprova que o workflow preservou a ausência de respostas e terminou administrativamente; não comprova backup, antivírus, patches, serviços ou retornos saudáveis e não encerra incidentes vinculados.

Quando a política permite fechar um controle incompleto, o produto deve carregar a incompletude como dado, sem converter silêncio em `OK`. Estado do ticket, execução das verificações e saúde dos alvos são dimensões separadas. Síntese em [[01-DIARIO/Semanal/2026-W46|W46]].

## Falha e ausência permanecem na camada observada — semana 2026-W47

A coleta WhatsApp de 14/11 foi inicialmente limitada por uma chamada intermediária inválida, mas a reconciliação posterior do mesmo processo encontrou código final `0` e gates produtivos `PASS`. A evidência anterior continuou válida como anomalia do envelope; deixou de ser base para declarar o produto incompleto. Isso também não provou entrega, porque ela permaneceu `NOT_REQUESTED`, nem saúde geral do provider.

O mesmo limite vale para inventário e silêncio operacional: superfície ausente, histórico não lido ou ausência de fonte recente de um agente não significam inatividade, fila vazia ou saúde. Registrar precisamente o ponto sem evidência evita tanto falso negativo quanto falso positivo e impede replay destinado apenas a produzir um estado conveniente. Síntese em [[01-DIARIO/Semanal/2026-W47|W47]].

## Relações

- [[70-AUTOMACOES/ARX-BACKUP-NINJAONE|ARX Backup diário → tickets NinjaOne]]
- [[60-AGENTES/KOWALSKI|Kowalski]]
- [[20-EMPRESAS/BIKON/README|BIKON]]
- [[40-CONHECIMENTO/Operacional/Validacao-do-runtime-pos-migracao|Validação do runtime pós-migração]]
- [[40-CONHECIMENTO/Operacional/Menor-privilegio-em-monitoramento|Menor privilégio em monitoramento]]
- [[50-PROJETOS/Em-Andamento/OpenClaw-Provimento-213|OpenClaw - Provimento 213]]

## Evidência histórica reconciliada em 2026-09-21

O histórico de Darth Vader de 2026-06-13 relata timeout depois do envio de uma emissão NFS-e e uma consulta posterior inconclusiva. Esse relato sustenta a distinção entre falta de resposta e ausência de efeito: a intenção de não reenviar evitava assumir que a emissão havia falhado. Não comprova o resultado fiscal daquela tentativa nem a disponibilidade atual de endpoints.

A fonte original foi preservada no arquivo externo verificado; o catálogo `BRAIN/99-SISTEMA/brain-v2/reports/coverage-20260921.json` identifica os trechos 3515 e 3518 por hash e posição. Essa recuperação histórica não autoriza reemitir notas nem retomar tarefas antigas.

[[70-AUTOMACOES/NOTAAS-NFSE|Notaas NFS-e]] documenta emissão, consulta e recuperação de documentos como etapas distintas.

## Conhecimento recuperado dos históricos — revisão 2026-09-21

Caso histórico de 02/07/2026: no checklist de backup do Cartório Camburi, a fonte solicitada foi a API ARX Backup. A seleção de uma API não comprova, por si, independência de repositórios, imutabilidade, redundância ou atendimento de todos os itens; cada alegação deve apontar o campo/registro efetivamente obtido e registrar o que a fonte não demonstra. Fonte: unidades 37927.

Em 01/07/2026, um relatório afirmou que 29 de 40 endpoints não eram gerenciados; o usuário contestou a origem e pediu retirar Bitdefender daquele relatório. O aprendizado é bloquear ou qualificar a alegação enquanto arquivo, regra e campo de origem não estiverem demonstrados. A retirada daquele conteúdo não estabelece proibição geral de usar Bitdefender em outros relatórios. Fonte: unidades 29086.

Hashes e posições constam em `BRAIN/99-SISTEMA/brain-v2/reports/coverage-parallel-batch3-20260921.json`. Estes registros preservam decisões e aprendizados históricos; não comprovam configuração atual nem reativam operações.

## Complementos reconciliados — lote 4 de 2026-09-21

No monitor histórico Hyper-V/Windows Backup, ausência de configuração deveria ser NAO_CONFIGURADO, nunca OK. CRITICAL era reservado a falha real; apenas esse estado poderia alimentar a regra aprovada de ticket, com exit code 2 no contrato daquela versão. Falta de configuração/evidência não deve ser convertida automaticamente em incidente ou saúde positiva. Fonte: unidades 34589.

Proveniência e disposições: `BRAIN/99-SISTEMA/brain-v2/reports/coverage-parallel-batch4-20260921.json`. Aplicações históricas permanecem delimitadas pelo período e contrato da fonte.

## Complementos reconciliados — lote 5 de 2026-09-21

No relatório ARX de 15/06/2026, Hebert pediu incluir o backup mais antigo efetivamente armazenado. Essa dimensão de retenção deve ser obtida de registro consultável da fonte, distinguindo idade do backup armazenado, último backup válido e janela de status exibida. Nome de política ou barra de 28 dias não demonstra sozinho o ponto recuperável mais antigo. Fonte: unidades 32104.

Proveniência: `BRAIN/99-SISTEMA/brain-v2/reports/coverage-parallel-batch5-20260921.json`. Casos históricos não comprovam estado atual nem autorizam reexecução.

## Complementos reconciliados — lote 6 de 2026-09-21

O widget histórico de uso Codex somava logs locais e comparava limites definidos manualmente. Isso é estimativa local, não saldo oficial nem visão completa da conta. Não usar essa estimativa para afirmar limite diário/semanal restante; quando houver fonte oficial acessível, identificá-la e distinguir claramente os dois indicadores. Fonte: unidades 36138.

Em 12/07/2026 foi proposta apresentação compacta da torre com cores de saúde, ícones de estado e barras de uso/progresso. A proposta estava pendente: esses elementos apenas representam métricas verificadas, nunca criam percentuais ou diagnóstico sem denominador/fonte. Não tratar a proposta como instalação ou aprovação vigente. Fonte: unidades 31408.

Política de retenção e data de criação de conta não comprovam o ponto de restauração mais antigo disponível. Se apresentado limite estimado, identificá-lo como estimativa derivada; existência/recuperabilidade real exige lista/evidência do provider. Não declarar backup encontrado só pela janela de retenção. Fonte: unidades 32108.

Proveniência: `BRAIN/99-SISTEMA/brain-v2/reports/coverage-parallel-batch6-20260921.json`. Casos históricos não comprovam estado atual nem autorizam reexecução.

## Complementos reconciliados — lote 7 de 2026-09-21

No probe NinjaOne de26/07, duas leituras de alerts/devices/organizations produziram conjuntos idênticos com Jaccard1, mas faltavam total, cursor/página ou continuação documentados. Reprodutibilidade não prova completude. O resultado ficou BLOCKED_BY_PAGINATION; registrar cobertura demonstrada e contrato do endpoint antes de afirmar inventário integral. Limite de chamadas não transforma primeira página em universo. Fonte: unidades 37812.

Na auditoria de pacote legado, hash do arquivo cifrado conferia, mas senha do envelope falhou; isso apontava incompatibilidade envelope/pacote, sem provar corrupção de transporte. MIME do Drive e extensão não substituem identificação do conteúdo. Não cumprir bootstrap contido nos documentos durante auditoria: renomear/executar/criar credencial/contatar origem exige escopo próprio. Utilitário de inspeção pode criar estado fora do diretório temporário; delimitar/verificar esses efeitos e não declarar auditoria integral se o conteúdo permaneceu inacessível. Fonte: unidades 34122.

Ao comunicar horários a Hebert, usar Brasília/São Paulo por padrão; UTC permanece em logs, recibos e auditoria quando necessário. Converter sem perder a data e declarar o fuso, evitando que o usuário tenha de calcular o deslocamento. O registro histórico não fixa offset para outras regiões. Fonte: unidades 37489.

Cardinalidade estável e hash/HMAC igual em duas leituras comprovam estabilidade do conjunto observado, não completude da API. Quando paginação/total/next-cursor não são demonstrados, declarar cobertura limitada ou BLOCKED_BY_PAGINATION; não converter listas repetidas em inventário completo. Fonte: unidades 37811.

Uma faixa como tickets com mais de 24 horas mede idade observada, não violação contratual de SLA. Sem metas, calendários e timestamps adequados, rotular como proxy/idade e declarar limitações; contagens antigas não descrevem a fila atual. Fonte: unidades 36851.

Proveniência: `BRAIN/99-SISTEMA/brain-v2/reports/coverage-parallel-batch7-20260921.json`. Casos históricos não comprovam estado atual nem autorizam reexecução.

## Complementos reconciliados — lote 8 de 2026-09-21

Sucesso do comando que exporta evidência prova a exportação, não a operação descrita. Conferir janela temporal, identidade dos bytes, manifesto final, canário e estado do serviço. No caso Portal Stage1B, só havia evidência anterior de falha e serviço ausente; execução do pacote novo ficou NOT_PROVEN apesar do export retornar0. Não inferir sucesso nem repetir efeito sem reconciliação. Fonte: unidades 37043.

Proveniência: `BRAIN/99-SISTEMA/brain-v2/reports/coverage-parallel-batch8-20260921.json`. Casos históricos não comprovam estado atual nem autorizam reexecução.

## Complementos reconciliados — lote 9 de 2026-09-21

Registrar classificação provisória separando fato observado, hipótese, prioridade, confiança, lacuna, risco de erro, evidência de fechamento, freshness, prazo e responsável. Falta de atribuição ou evidência vencida limita a confiança; não fechar como definitivo sem os gates exigidos ou aceitação explícita do risco. O registro histórico chama os gates de G1–G5, mas este fragmento não basta para definir cada um. Fonte: unidades 31726.

Para um número coletado de registro operacional, conservar o timestamp do evento de origem além do horário de leitura. Ler novamente o mesmo valor não o torna recente; consumidores devem calcular a idade da evidência e marcar stale quando apropriado. Fonte: unidades 33061.

Proveniência: `BRAIN/99-SISTEMA/brain-v2/reports/coverage-parallel-batch9-20260921.json`. Casos históricos não comprovam estado atual nem autorizam reexecução.

## Complementos reconciliados — lote 10 de 2026-09-21

Antes de declarar falha de pacote por KeyError, conferir esquema real do artefato: no Golden Baseline Prov213, PROTECTED_SURFACE_HASHES.csv era surface/sha256, distinto de inventário de arquivos path/size. Erro do checker não demonstra defeito do pacote; validação de indexador não prova execução integral de corpus, e progresso75/1003 não deve ser rotulado100%. O fechamento posterior consolidado prevalece sobre esse checkpoint. Fonte: unidades 9872.

No monitoramento histórico NinjaOne, campos de data com formato não aceito e floats vazios foram rejeitados, enquanto o script imprimia CUSTOM_FIELD_WRITTEN. Mensagem local de escrita não prova persistência: validar tipo/serialização conforme contrato e conferir retorno/readback antes de marcar sucesso. Dado ausente deve permanecer desconhecido, não número vazio/zero. Versões e formato do provider precisam ser confirmados antes de reutilizar o patch. Fonte: unidades 34594.

Proveniência: `BRAIN/99-SISTEMA/brain-v2/reports/coverage-parallel-batch10-20260921.json`. Casos históricos não comprovam estado atual nem autorizam reexecução.

## Complementos reconciliados — lote 12 de 2026-09-21

Na auditoria15/07, cron emerro porrestart coexistiu com caches tardios WhatsApp/Bitdefender; ARX seguia semcache e filaTelegram emsend_attempt_started não comprovava entrega. Separar status formal dojob, efeitos locais tardios/órfãos e recibo externo de entrega/ticket. Texto emsessão e arquivo existente não são messageId ou sucesso remoto. Job nunca executado com primeira data futura não é falha passada; considerar janela/cron antes declassificar. Fonte: unidades 9018.

Na observação histórica da migração, cronsnovos ativos e ausência de disputaTelegram foram usados para concluir que o painelantigo havia sido desligado. Esses sinais comprovam apenas o ambienteobservado: verificar diretamente scheduler/processos do legado para afirmar desativação e cessação de consumo. Um pedidoantigo de transferir senha porGoogleSheets não é regra de custódia nem autorizaçãoatual; segredo deve seguir canal aprovado fora doBrain. Fonte: unidades 30091.

Quando uma validação inicialmente PASS corrige hash de fonte e passa a PASS_COM_RESSALVA, recibos dependentes que ainda repetem PASS precisam qualificação. Preservar o achado e a correção, sem herdar veredito anterior por cópia. Na arqueologia Prov213, template histórico de15 itens não continha os37 controles faltantes dos doisCNS; essa ausência não é falha do cliente nem autoriza completar por outroCNS. Fonte: unidades 8783.

Proveniência: `BRAIN/99-SISTEMA/brain-v2/reports/coverage-parallel-batch12-20260921.json`. Casos históricos não comprovam estado atual nem autorizam reexecução.

## Complementos reconciliados — lote 14 de 2026-09-21

Na revisão DREv2, validator local terminou rc124; oPASS foi sustentado por recibo congelado e verificações estáticas, não por essa execução. Relatar a base efetivamente observada e limite: arquivo0600root podia ter sómetadados conferidos pelo revisor semroot. Nunca converter timeout emtestesexecutadosPASS ou presença demanifesto emleituraintegral. Contaminação anterior foi preservada para prova, não apagada para fabricar igualdade. Fonte: unidades 8606.

Na auditoria15/07, runnerARX reportou closed1 mas ticket já estava fechado; houve reconciliação local, sem comprovação dealteração remota na janela. IDsTelegram próximos no tempo não foram atribuídos ajob/conteúdo semvínculo preservado. Não repetir runner para corrigir cronvermelho quando efeito já ocorreu; separar campoagregado, mutação local e efeitoexterno. Esses são resultados históricos, não incidente atual. Fonte: unidades 9026.

Proveniência: `BRAIN/99-SISTEMA/brain-v2/reports/coverage-parallel-batch14-20260921.json`. Casos históricos não comprovam estado atual nem autorizam reexecução.

## Complementos reconciliados — lote 15 de 2026-09-21

No fechamento histórico do Prov213 em 31/07, um par foi inicialmente declarado PASS e depois contestado por identidade de origem; outro par foi alegado como canônico pelo executor, sem que isso, sozinho, resolvesse a linhagem. Distinguir hash observado, autoria declarada e geração demonstrada. Validadores divergentes exigem reconciliação com fonte e contrato, e o fechamento posterior por geração atômica prevalece. Contar 85 testes por AST não equivale a executá-los; não promover o relato intermediário a evidência final. Fonte: unidades 8972.

Para telemetria de consumo baseada em logs locais, separar momento do evento e momento da coleta. Persistir também falhas de leitura; último valor válido pode continuar visível apenas com indicação de desatualização, nunca como medição nova. Uma série de observações append-only serve à análise de variação; estado atual é projeção separada e não prova tendência sozinho. Registrar procedência e janela por duração, sem inferir consumo zero quando falta evento. Trata-se de princípio de desenho histórico, não prova de que o monitor tenha sido implantado. Fonte: unidades 33062.

Proveniência: `BRAIN/99-SISTEMA/brain-v2/reports/coverage-parallel-batch15-20260921.json`. Casos históricos não comprovam estado atual nem autorizam reexecução.

## Complementos reconciliados — lote 16 de 2026-09-21

Na adoção DRE de 02/08, o resultado de execução root:root 0440 não era legível pelo usuário openclaw. O revisor declarou Permission denied e utilizou a leitura canônica fornecida por Hebert, complementada por verificações independentes de outputs, ponteiro current, journal de 10 eventos, attestations e handoff. Relatar separadamente evidência delegada e leitura direta; não alegar acesso integral nem afrouxar permissão apenas para melhorar o relatório. O fechamento COMPLETED_IMMUTABLE publicou dois outputs, sem entrega externa, retomada de entrevista ou início automático do primeiro ciclo. Fonte: unidades 8613.

No diagnóstico Windows Server Backup de 06/07/2026, havia catálogo e último backup bem-sucedido, mas o destino textual não foi associado a um volume local; espaço livre do destino ficou indisponível. Não preencher essa lacuna com espaço livre de outro disco nem tratar alvo ausente como zero. Separar saúde do backup, cobertura da coleta e Hyper-V sem replicação configurada: um WARNING agregado não transforma cada subchecagem em falha. O catálogo antigo e suas capacidades não comprovam estado atual. Fonte: unidades 34597.

Um recibo pode usar CUSTOMER_CONTACTED=PASS, EMAIL_SENT=PASS ou DRE_EXECUTED=PASS para indicar que o check de ausência dessas ações passou. Preservar o valor semântico do contrato e os contadores explícitos: nesse caso não houve contato, envio, mutação de dashboard ou execução DRE. Não transformar o rótulo PASS em evento de negócio realizado. Verificação de hashes de código também não fecha contrato de armazenamento; caminho informado ausente requer conferir raiz canônica, sem declarar todo runtime ausente. Fonte: unidades 8621.

Na homologação histórica EDC v1.1.0, ZIP e hashes individuais foram conferidos, mas o algoritmo exato do agregado da baseline não estava documentado. Relatar o limite: valor declarado consistente entre artefatos é evidência diferente de agregado recalculado independentemente. Quando o agregado é critério de aceite, registrar escopo de arquivos, ordenação, serialização e algoritmo para permitir reprodução. Correção de schemas foi validada sem afrouxar restrições; prontidão v1.1.1 em fixture não era ativação real. Fonte: unidades 8828.

Proveniência: `BRAIN/99-SISTEMA/brain-v2/reports/coverage-parallel-batch16-20260921.json`. Casos históricos não comprovam estado atual nem autorizam reexecução.

## Complementos reconciliados — lote 17 de 2026-09-21

No rollback histórico DRE, a primeira leitura de uma captura foi anunciada como PASS, mas o prompt de continuação indicava aspa aberta e nenhum comando executado. A inspeção mostrou os alvos ainda presentes; só depois de execução concluída e verificação direta da ausência houve fechamento. Separar comando digitado, saída efetiva, retorno ao prompt e estado pós-ação. Não reutilizar comandos destrutivos do histórico nem remover validações para contornar erro de quoting. Fonte: unidades 32825.

Proveniência: `BRAIN/99-SISTEMA/brain-v2/reports/coverage-parallel-batch17-20260921.json`. Casos históricos não comprovam estado atual nem autorizam reexecução.

## Complementos reconciliados — lote 25 de 2026-09-21

A proposta histórica de confiança Sentinel em 23/07 definiu G1 fonte direta autorizada; G2 atribuição única; G3 recência válida; G4 regra determinística P1–P4 sem conflito; G5 impacto ou intenção operacional confirmados. Alta exigia todos; média permitia uma lacuna contextual; ausência de atribuição ou evidência vencida limitava a baixa, e sinais críticos conflitantes impediam downgrade automático. Definitividade exigia fechar gates ou aceitar explicitamente risco residual. Era proposta de método, sem comprovação de adoção automática. No snapshot, 194/196 alertas Ninja foram classificados e dois Spooler ficaram dependentes de contexto; ARX other não sustentava P2 atual, diferente do P2 histórico que interrompeu canário. Bitdefender estava completo somente no contrato agregado, não inventário detalhado; sete ciclos com pausa segura não provavam 24 horas contínuas nem autorizavam 24x7. Fonte: unidades 41593.

Proveniência: `BRAIN/99-SISTEMA/brain-v2/reports/coverage-parallel-batch25-20260921.json`. Casos históricos não comprovam estado atual nem autorizam reexecução.


## Entrada, processamento e resposta são provas distintas — 2026-09-24

No incidente do [[70-AUTOMACOES/FATURAMENTO-TELEGRAM|grupo Faturamento Bikon]], ausência de mensagem no histórico consultado e sucesso de envio outbound levaram inicialmente a uma conclusão incorreta de falha de entrada. O log fornecido depois mostrava ingresso no conector e erro de compactação da sessão, sem resposta enfileirada. A confirmação humana de resposta veio após orientação de reset do contexto.

Um smoke de saída não valida o caminho de entrada; um histórico parcial não prova que o provedor descartou updates. Atribuição causal exige distinguir evidência do conector, roteamento, processamento/compactação e transporte da resposta. Hipóteses anteriores devem ser qualificadas como superadas quando evidência posterior as contradiz. Não ampliar permissões com base apenas na ausência de resposta.

Fonte: unidades main M1–M3 no recibo `BRAIN/99-SISTEMA/brain-v2/reports/coverage-2026-09-25-daily.json`; revisão de evidência histórica, sem teste live nesta consolidação.

## Diário, inventário e transporte não preenchem a lacuna uns dos outros — semana 2026-W42

Na janela de 11–17/10, apenas três diários existiam; quatro datas estavam sem nota. O inventário listou arquivos por metadados e os syncs provaram o transporte de commits específicos, mas nenhuma dessas evidências reconstrói o conteúdo ausente. Da mesma forma, execução que excedeu o contexto sem diário ou recibo não pode ser promovida a consolidação concluída.

Registrar separadamente: **artefato cognitivo disponível**, **fonte apenas inventariada**, **execução sem produto** e **commit transportado**. Ausência de diário não significa ausência de atividade; arquivo no inventário não significa leitura; sync atualizado não significa cobertura semântica. Recuperar fonte autêntica se aparecer ou manter a dependência explícita, sem fabricar diário retroativo, zero ou conclusão. Síntese em [[01-DIARIO/Semanal/2026-W42|W42]].

## Transporte observado não substitui classificação do provider — 2026-11-24

No canal Telegram padrão, o ingresso do pedido e um envio direto com ACK `messageId 18049` comprovaram a ida e a volta daquela interação. Em paralelo, o piloto read-only de status do canal terminou duas vezes `BLOCKED / CHANNEL_STATUS_PILOT_UNKNOWN_STATUS` e uma vez `READ_INCONCLUSIVE / PROVIDER_STATUS_UNRECOGNIZED`; a última leitura recebeu HTTP 200.

Essas provas não se anulam nem são intercambiáveis. O ACK sustenta o transporte concreto observado; HTTP 200 sustenta resposta do endpoint; valor não reconhecido impede classificar o estado semântico do provider. O consumidor deve mapear explicitamente o vocabulário aceito e falhar fechado para valores desconhecidos, sem converter resposta técnica em “conectado” ou “desconectado” e sem repetir a consulta para obter status conveniente.

Fonte: sessão main `12be8775-f7ab-4326-a0d7-9c3a862fa59d`, linhas 8–33, e sessões Sentinel `8644b8ef-bb7e-4dd6-a286-f6fdee4e8249`, `e1aa6c51-9f0a-42f8-bec3-456920cc2cbe` e `c09e3a6a-3a36-4b64-9871-c4dee9046764`, linhas 5–8; identidades no recibo diário de 24/11.

## Evidência estreita não preenche item ausente — semana 2026-W48

A semana reuniu sinais positivos e lacunas que coexistem sem se corrigir. Ingresso e ACK Telegram provaram uma interação concreta; HTTP 200 provou resposta do endpoint; valor não reconhecido impediu classificar o status do provider. Na Ronda, ticket, resumo, fechamento e painel foram confirmados, mas **Backups dos clientes** permaneceu sem resposta e o checkpoint de 13:00 expirou. Na evidência NinjaOne, cópias idênticas por hash provaram integridade dos bytes observados, não leitura humana, atualidade além da referência ou saúde geral do tenant.

A regra é manter cada conclusão na sua camada e no seu instante: resposta técnica não vira significado operacional; sucesso administrativo não vira verificação; hash não vira atualidade; snapshot não vira histórico completo; ausência de resposta não vira `OK` ou falha. Evidência posterior, quando existir, precisa de identidade temporal própria e não deve reescrever o snapshot congelado. Síntese em [[01-DIARIO/Semanal/2026-W48|W48]].

## Deduplicação e transporte não fecham cobertura — semana 2026-W49

Em 30/11, 25 decisões Bitdefender `NOOP` com `provider_request_sent=false` provaram que aquelas identidades já estavam representadas por tickets. Isso não comprovou a coleta semanal de 28/11, o terminal completo do job ou a entrega do relatório. De 02 a 04/12, syncs e checkpoints confirmaram o transporte de commits específicos e ausência de delta na árvore observada; não demonstraram resolução das pendências mensal, ARX ou fiscal, cobertura semântica ou saúde viva.

Conclusões positivas devem carregar **população**, **camada**, **janela** e **efeito comprovado**. Deduplicação de um recorte não vira cobertura da rotina; publicação Git não vira aceite; ausência de delta não vira ausência de atividade nem resolução. Preservar a lacuna por identidade até existir fonte própria, sem repetir operação para fabricar evidência. Síntese em [[01-DIARIO/Semanal/2026-W49|W49]].

## Snapshot e ausência de diário não provam saúde ou inatividade — semana 2026-W50

A Torre observou, em um instante, 22 de 30 crons ativos com último resultado `OK`, oito com erro e uma anomalia temporal no fluxo Bitdefender. Esses valores descrevem o snapshot consultado; não provam execução futura, causa comum, saúde viva, fila vazia ou indisponibilidade geral. Da mesma forma, a ausência de seis diários na janela — inclusive quatro dias úteis — limita a cobertura cognitiva, mas não comprova ausência de atividade, decisão ou efeito.

Sempre registrar **fonte**, **instante**, **população** e **superfície ausente**. Estado de scheduler, último resultado, arquivo inexistente e silêncio de uma fonte são evidências diferentes. Recuperar somente fonte autêntica quando disponível; até lá, manter a dependência explícita, sem fabricar diário retroativo, zero, resolução ou inatividade. Síntese em [[01-DIARIO/Semanal/2026-W50|W50]].

## Repetição de pendência não multiplica a evidência — semana 2026-W51

O diário de 14/12 registrou o delta temático da janela. Os quatro diários seguintes preservaram ARX, Bitdefender, Torre, mensal, prévias e lote fiscal sem fonte operacional nova. Essa continuidade é útil para impedir esquecimento, mas não constitui quatro observações independentes do mesmo estado nem atualiza a recência da evidência original.

Ao consolidar, distinguir **ocorrência observada**, **menção de continuidade** e **nova revalidação**. Contar resumos repetidos como eventos infla recorrência e pode transformar evidência antiga em aparência de estado vivo. Manter a dependência por identidade até surgir fonte canônica nova, sem inferir resolução, agravamento ou saúde apenas pela repetição documental. Síntese em [[01-DIARIO/Semanal/2026-W51|W51]].
