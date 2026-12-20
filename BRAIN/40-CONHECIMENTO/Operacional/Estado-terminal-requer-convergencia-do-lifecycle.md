---
id: brain-74f9d101198913292ed0
type: knowledge
title: Estado terminal requer convergencia do lifecycle
created: '2026-09-21T19:26:27.377766Z'
created_semantics: Data de registro estruturado, não data de origem do conteúdo legado.
schema_version: '1.0'
legacy_content_preserved: true
relationships:
- type: derived_from
  target: BRAIN/01-DIARIO/Semanal/2026-W42.md
  reason: Consolida os limites de produto truncado, execução sem artefato e transporte separado de terminalidade.
  source: BRAIN/99-SISTEMA/brain-v2/reports/coverage-2026-10-18-weekly.json
- type: derived_from
  target: BRAIN/01-DIARIO/Semanal/2026-W43.md
  reason: Consolida a independência entre encerramento do executor, produto materializado e aceite aplicável.
  source: BRAIN/99-SISTEMA/brain-v2/reports/coverage-2026-10-25-weekly.json
- type: derived_from
  target: BRAIN/01-DIARIO/Semanal/2026-W46.md
  reason: Consolida lifecycle real do tenant, artefato persistido apesar de timeout, autoridade do snapshot e reconciliação antes de replay.
  source: BRAIN/99-SISTEMA/brain-v2/reports/coverage-2026-11-15-weekly.json
- type: derived_from
  target: BRAIN/01-DIARIO/Semanal/2026-W47.md
  reason: Consolida camadas independentes, identidade composta de ownership e releitura do estado corrente antes de adotar ou repetir resultado.
  source: BRAIN/99-SISTEMA/brain-v2/reports/coverage-2026-11-22-weekly.json
- type: derived_from
  target: BRAIN/01-DIARIO/Semanal/2026-W48.md
  reason: Separa release, execução, fechamento administrativo, completude do conteúdo e efeitos de negócio.
  source: BRAIN/99-SISTEMA/brain-v2/reports/coverage-2026-11-29-weekly.json
- type: derived_from
  target: BRAIN/01-DIARIO/Semanal/2026-W49.md
  reason: Consolida recuperação sem apagamento, gate temporário e preflight como estados distintos do produto terminal.
  source: BRAIN/99-SISTEMA/brain-v2/reports/coverage-2026-12-06-weekly.json
- type: derived_from
  target: BRAIN/01-DIARIO/Semanal/2026-W50.md
  reason: Separa coleta, ticketing, relatório, transporte e entrega quando unidades adjacentes encerram em estados diferentes.
  source: BRAIN/99-SISTEMA/brain-v2/reports/coverage-2026-12-13-weekly.json
- type: derived_from
  target: BRAIN/01-DIARIO/Semanal/2026-W51.md
  reason: Preserva terminalidade própria após a terceira falha semanal ARX observada e o sucesso adjacente do ticketing.
  source: BRAIN/99-SISTEMA/brain-v2/reports/coverage-2026-12-20-weekly.json
updated: '2026-12-20T06:00:00Z'
---

# Estado terminal requer convergencia do lifecycle

```yaml
categoria: operacional
tipo: aprendizado_permanente
fonte: consolidacao semanal 2026-W35, teste controlado de relatorios operacionais em 2026-09-02, publicacao Instagram Bikon em 2026-09-10, lifecycle ad-hoc ARX em 2026-09-16, consolidacao semanal 2026-W38, revisão documental de 2026-10-11 e consolidações semanais 2026-W42/W43/W46/W47/W48/W49/W50/W51
confiabilidade: alta
ultima_revisao: 2026-12-20
tags: [lifecycle, execucao, registry, cgroup, terminalidade, reconciliacao, supervisao, transcript, produto-duravel, aceite]
```

## Principio

Uma execucao so e terminal quando fila, admissao, registry, child, processo fisico e evidencias persistidas convergem para a mesma identidade e para um unico resultado. Estado terminal em apenas uma camada nao prova encerramento do workload.

## Aplicacao pratica

- Criar a identidade duravel antes do child ou do processo fisico.
- Registrar transicoes `accepted -> admitted/deferred -> spawned -> bootstrapped -> workload_started -> output_committed -> terminal`.
- Vincular fila, registry, PID, unit/tmux, cgroup e checkpoint ao mesmo execution ID.
- Considerar terminalidade invalida quando o cgroup canonico ainda possui processo vivo, os bytes continuam mudando ou falta reconciliacao do output.
- Preservar historico factual: lease expirada ou admissao stale nao deve ser reescrita como cancelamento que nao ocorreu.
- Depois de perda de sessao ou gateway, reconciliar a mesma execucao; nao criar retry concorrente por ausencia de observador.
- Tratar transcript e chat como superficies de observacao, nao como fonte terminal; reconstruir o estado pelo registry duravel, checkpoints, artefatos e fila de anuncio.
- Distinguir heartbeat de progresso significativo: apenas transicao de stage, tool concluida, artefato, checkpoint, handoff, gate aceito ou terminalidade avanca o relogio de progresso.
- Pressao transitoria (`EAGAIN`, `pthread_create`, capacidade do app-server) so admite retry limitado quando a operacao e segura, o efeito externo e conhecido e os checkpoints permanecem intactos.
- Quando o efeito externo já foi comprovado, falha posterior de readback, cleanup ou recibo não autoriza repetir o efeito; preservar o estado realizado e retomar somente as etapas idempotentes de fechamento.
- ACK e start sao transicoes duraveis da mesma identidade de execucao, nao mensagens conversacionais. Timeout deve persistir falha terminal e bloquear a request; nao autoriza criar sucessor, trocar rota ou iniciar efeito externo.
- Recovery exige uma mudanca causal documentada: nova fonte, contrato corrigido ou evidencia de runtime distinta. Preservar a mesma identidade, artefatos, hashes, revisoes e recibos; replay do mesmo input depois da barreira de efeitos deve ser bloqueado.

## Exemplo conectado

Em 2026-W35, RSE, ODP/B1 e o P1 de Relatorios Operacionais mostraram o mesmo defeito: child criado antes da admissao, caller bloqueado em espera e perda da sessao sem convergencia com registry e processo fisico. A retomada ficou bloqueada ate existir lifecycle canonico e prova terminal compartilhada.

No teste controlado de Relatorios Operacionais de 2026-09-02, um transcript incompleto aparentou stall depois que o Goal ja havia fechado `ACCEPTED`. A reconciliacao pelo supervisor e pelos artefatos duraveis evitou recoleta, regeneracao e reenvio, encerrando o alerta como falso stall.

Na publicação Instagram Bikon de 2026-09-10, o Graph confirmou o `media_id` e o permalink antes de o readback visual falhar por bloqueio do novo CDN. O estado correto permaneceu `PUBLISHED`, com fechamento local pendente; repetir `media_publish` seria duplicar um efeito externo já comprovado.

No request ARX/Cove ad-hoc de 2026-09-15/16, tentativas intermediarias nao autorizaram sucessores em loop. A reconciliacao reteve uma unica linhagem canonica, fechou `FAIL_CLOSED_EXTERNAL_OWNER_GATE` antes do provider e congelou a mesma request ate existirem binding numerico aprovado e gate de rede proprio.

Em 2026-W38, as revisoes do relatorio Capixaba permaneceram na mesma request e corrigiram contrato visual, prova do runtime e apresentacao sem recoleta. No caso 2111, o esgotamento das fontes autorizadas fechou a linhagem por evidencia insuficiente e bloqueou repeticao identica.

## Terminalidade do executor não substitui produto — semana 2026-W43

No pedido Bitdefender de 20/10, a primeira operação teve encerramento autenticado, mas bloqueou sem ordem ativa e produziu zero consulta, dataset ou XLSX. A segunda mostrou atividade de descoberta e expirou sem resposta terminal nem artefato. Os dois casos ocupam estados diferentes do lifecycle e chegam à mesma conclusão de negócio: a entrega permanece pendente.

Registrar separadamente **terminal do executor**, **produto integral materializado**, **identidade/hash conferidos** e **aceite aplicável**. Nenhuma dessas dimensões herda conclusão das demais. Timeout ou atividade observável não é entrega; resposta terminal sem produto também não é entrega. Repetição exige mudança causal e reconciliação da mesma linhagem, não simples ausência do artefato. Síntese em [[01-DIARIO/Semanal/2026-W43|W43]].

## Lifecycle real, conversa e artefato persistido — semana 2026-W46

A Ronda Bikon mostrou que o estado terminal precisa seguir o contrato efetivo do tenant: `Resolvido/5000` é a finalização operacional suportada e `Fechado/6000` é transição automática posterior. Tentativas `6000` recusadas com leitura sem efeito foram preservadas; a correção mudou o alvo sem apagar o histórico. O ciclo natural seguinte fechou corretamente em `5000`, mas com `0/6`, o que conclui o controle e não as verificações.

No mesmo período, a identificação de Fábio chegou em conversa depois do corte e não alterou o snapshot congelado; em outra execução, workers Darth terminaram `timeout/FAILED`, embora um artefato persistido tenha sido recuperado por hash e revisado. Conversa, terminal do executor, artefato e estado do workflow são autoridades distintas. Antes de retry, reconciliar identidade, snapshot, bytes, efeitos e referência externa. Bloqueios de idempotência impedem duplicidade, mas não resolvem a causa nem autorizam nova linhagem. Síntese em [[01-DIARIO/Semanal/2026-W46|W46]].

## Camadas e ownership reconciliados — semana 2026-W47

A coleta WhatsApp de 14/11 mostrou que `RUN`, `PRODUCT`, `PIPELINE` e `DELIVERY` podem encerrar em estados diferentes: houve anomalia intermediária no run, mas o mesmo processo fechou com produto e gates produtivos `PASS`; a entrega permaneceu `NOT_REQUESTED`. Nenhuma dessas camadas deve herdar automaticamente o rótulo da outra.

A mesma semana reforçou dois critérios antes de adotar fechamento ou repetir trabalho. Primeiro, ownership nativo deve coincidir por identidade composta — controller, origem, `run_id`, sessão filha e tarefa — e falhar fechado quando qualquer componente divergir. Segundo, a referência externa precisa ser relida: o histórico ARX ligado a `#2196` coexistiu com estado corrente em `#2241` e condição diferente. Callback solto, texto semelhante ou memória histórica não substituem convergência por identidade e estado atual. Síntese em [[01-DIARIO/Semanal/2026-W47|W47]].

## Fechamento administrativo sem completude herdada — semana 2026-W48

A Ronda de 25/11 confirmou promoção de release, ticket `#2259`, resumo privado, fechamento `Resolvido/5000`, painel e controlador `SUCCESS/IDLE`. O mesmo ciclo congelou **5/6** respostas, manteve Backups dos clientes sem resposta e registrou o checkpoint de 13:00 como expirado. O lifecycle administrativo convergiu para o contrato daquele controle; o conteúdo operacional não ficou completo por herança.

A evidência NinjaOne reforçou a separação: publicação byte a byte e consulta peer read-only permitiram reutilizar a mesma identidade sem recoleta, mas falhas intermediárias de rota continuaram fatos próprios. Um fechamento robusto deve registrar separadamente **release/configuração**, **execução**, **produto**, **completude**, **efeitos externos**, **entrega/aceite** e **saúde futura**. Terminalidade em um eixo não preenche os demais, e recuperação deve reutilizar identidade aceita sem replay. Síntese em [[01-DIARIO/Semanal/2026-W48|W48]].

## Recuperação não apaga falhas; preparação não é terminal — semana 2026-W49

As quatro prévias ARX de novembro terminaram `SUCCESS_NO_SEND / VALIDATED_NO_SEND` depois de timeout de metadata, falha de conferência de identidade e input inválido. O terminal posterior qualificou a finalidade recuperada, mas não apagou esses eventos nem comprovou revisão humana ou entrega. Em paralelo, a consolidação mensal publicou apenas `gate-before.json`, e o lote fiscal concluiu somente preflight: ambos permaneceram sem os produtos e recibos exigidos para terminalidade.

O fechamento deve preservar a sequência **tentativa → falha observada → mudança causal → recuperação → produto → validação → entrega/aceite**. Gate temporário, preflight, autenticação, arquivo publicado ou código zero não substituem artefato durável e recibo da etapa. Sucesso posterior não reescreve o histórico; permite avançar apenas no escopo que convergiu. Síntese em [[01-DIARIO/Semanal/2026-W49|W49]].

## Unidades adjacentes não compartilham terminalidade — semana 2026-W50

As coletas semanais WhatsApp e NinjaOne fecharam `PASS`, enquanto a coleta ARX de 05/12 expirou sem produto certificado. O `OK` posterior de ARX → tickets pertenceu a outra unidade e não completou coleta, relatório ou entrega. Proximidade temática ou temporal não cria uma única identidade de lifecycle.

Cada etapa deve declarar **identidade**, **autoridade**, **produto**, **validação** e **recibo** próprios. Uma unidade pode ser terminal enquanto a vizinha permanece falha ou desconhecida; retry só pode considerar a linhagem incompleta depois de reconciliar efeitos e chamadas já iniciadas. Síntese em [[01-DIARIO/Semanal/2026-W50|W50]].

## Recorrência de falha não converge por sucesso vizinho — semana 2026-W51

A coleta semanal ARX de 12/12 expirou sem produto certificado, terceira falha semanal consecutiva observada. O `OK` posterior do fluxo ARX → tickets pertenceu a outra identidade; as coletas WhatsApp e NinjaOne que passaram também não completam ARX. A repetição da pendência nos diários seguintes preservou o bloqueio, mas não criou terminal novo.

Recorrência deve ser contabilizada pelas ocorrências canônicas, e convergência deve ser verificada por unidade. **Quantidade de falhas**, **ticketing terminal**, **produto da coleta**, **relatório**, **transporte** e **entrega** permanecem eixos próprios. Antes de retry, reconciliar a mesma execução e seus possíveis efeitos; não usar sucesso adjacente ou repetição documental para fabricar fechamento. Síntese em [[01-DIARIO/Semanal/2026-W51|W51]].

## Relacoes

- [[40-CONHECIMENTO/Operacional/Ausencia-de-evidencia-nao-e-status-operacional|Ausencia de evidencia nao e status operacional]]
- [[40-CONHECIMENTO/Operacional/Contrato-de-runtime-reprodutivel|Contrato de runtime reprodutivel]]
- [[40-CONHECIMENTO/Operacional/Governanca-de-capacidade-nao-e-roteamento-semantico|Governanca de capacidade nao e roteamento semantico]]
- [[50-PROJETOS/Em-Andamento/OpenClaw-RSE|OpenClaw RSE]]
- [[70-AUTOMACOES/RELATORIOS-OPERACIONAIS-TELEGRAM|Relatorios Operacionais Telegram]]
- [[70-AUTOMACOES/INSTAGRAM-BIKON-ROBOTNIK|Instagram Bikon Robotnik]]
- [[70-AUTOMACOES/ARX-BACKUP-NINJAONE|ARX Backup diario e tickets NinjaOne]]
- [[01-DIARIO/Semanal/2026-W35|Semana 2026-W35]]
- [[01-DIARIO/2026/2026-09-03|Diario 2026-09-03]]
- [[01-DIARIO/2026/2026-09-10|Diario 2026-09-10]]

## Complementos reconciliados — lote 7 de 2026-09-21

No caso histórico R2, o child não possuía a rota aprovada para Kowalski. Limitou-se à preparação local e retorno de artefatos/hash; o controle principal fazia a revisão independente. Se o child perder contexto, reconciliar artefatos existentes antes de criar sucessor, evitando fila duplicada ou aprovação impossível no isolamento. Fonte: unidades 37061.

Proveniência: `BRAIN/99-SISTEMA/brain-v2/reports/coverage-parallel-batch7-20260921.json`. Casos históricos não comprovam estado atual nem autorizam reexecução.

## Complementos reconciliados — lote 9 de 2026-09-21

Na validação histórica ShadowR4 em POSIX/Linux, check+varredura+append usavam o mesmo flock com deadline, coordenando fonte primária e fallback por execution_id. Duplicata semanticamente idêntica conta uma vez; mesmoID com conteúdo conflitante falha, sem relatório de sucesso. JSON inválido/truncado torna relatório incompleto; ausência de fonte não é conjunto vazio bem-sucedido. Agreement usa comparáveis; coverage usa universo único, com UNKNOWN separado. Confirmar escrita perdida por ALREADY_PRESENT evita segunda linha. Garantia não abrange perda total do host; PASS dos testes não ativa runtime. Fonte: unidades 34275.

Histórico DRE registrou duplicação de liberação após replay/resume de sessão. Identificar execução de forma estável e serializar a transição no controlador/owner único; nova mensagem ou retomada do agente não deve criar uma segunda liberação da mesma janela. Reconciliar estado canônico antes de retentar. Fonte: unidades 33976.

Proveniência: `BRAIN/99-SISTEMA/brain-v2/reports/coverage-parallel-batch9-20260921.json`. Casos históricos não comprovam estado atual nem autorizam reexecução.

## Complementos reconciliados — lote 10 de 2026-09-21

A revisão Shadow anterior à R4 reproduziu duplicação porque busca usava tail fixo de131072bytes, relatórios ignoravam companion fallback e timeout aceitava bool/NaN/Infinity/1e308. Exigir tipo numérico finito positivo com máximo documentado, varredura completa sob deadline/lock e deduplicação por identidade. Companion inválido não pode ser seguido como arquivo seguro nem bloquear indefinidamente o primário; testar falha/contingência sem violar idempotência. Timeout isolado de FIFO não virou bloqueador quando reprodução mostrou rc2 rápido: preservar apenas achado reproduzido, não ampliar severidade por primeira observação. Estado final posterior daR4 deve prevalecer sobre rejeição intermediária. Fonte: unidades 41424.

Na revisão histórica Shadow, janela fixa dos últimos128KiB deixou duplicação passar; idempotência deve cobrir primário e fallback sob coordenação interprocesso/deadline. Timeout precisa rejeitar booleanos,NaN,infinito,não positivo e valores além do máximo contratado. Mesmo execution_id com conteúdo divergente deve bloquear métricas, não somar como duas execuções; fallback inválido não deve silenciosamente destruir a garantia de persistência. Achados pertencem ao candidato revisado, não afirmam falha atual. Fonte: unidades 41423.

Proveniência: `BRAIN/99-SISTEMA/brain-v2/reports/coverage-parallel-batch10-20260921.json`. Casos históricos não comprovam estado atual nem autorizam reexecução.

## Complementos reconciliados — lote 14 de 2026-09-21

Na revisão ShadowR4, primeiro probeFIFO expirou, mas repetição confirmou rc2 semhang; não manter bloqueador baseado só no primeiro timeout. FonteUTF8inválida podia produzir relatório parcial com registros válidos do companion, report_complete=false/rc2. Companion inválido havia impedido append no primário saudável, mas nova alteração de código exigia revalidar o diff porhash; mtime não prova correção nem permanência do defeito. Consolidar junto41423 semdiagnóstico atual. Fonte: unidades 41426.

Proveniência: `BRAIN/99-SISTEMA/brain-v2/reports/coverage-parallel-batch14-20260921.json`. Casos históricos não comprovam estado atual nem autorizam reexecução.

## Complementos reconciliados — lote 15 de 2026-09-21

Em 01/08, o NOOP Sentinel executou uma vez e o controlador retornou IDLE, levando a relato inicial de PASS. A revisão posterior do ledger encontrou technical_START_count=1, execution_release_count=2 e Sentinel_execution_count=1, sem execução duplicada ou tardia. O resultado final foi FAIL_CLOSED por replay concorrente de sessão coordenadora: uma execução de negócio não prova unicidade da liberação. Preservar a divergência no ledger append-only; a correção requeria single-owner e liberação idempotente em runtime sob nova autorização. Não retomar a antiga ordem DRE: rollback havia sido confirmado, e o próximo pedido de implementação não é prova de correção já aplicada. Fonte: unidades 30768.

Proveniência: `BRAIN/99-SISTEMA/brain-v2/reports/coverage-parallel-batch15-20260921.json`. Casos históricos não comprovam estado atual nem autorizam reexecução.

## Complementos reconciliados — lote 16 de 2026-09-21

No EP-02 documental, o resultado podia explicar prontidão apenas documental, mas o campo de checkpoint precisava continuar no enum contratado READY/BLOCKED/FAILED. Separar resultado explicativo e estado executável; não inventar READY_DOCUMENTATION_ONLY como estado técnico se o contrato não o reconhece. Autorização para redigir um artefato também não altera por si o conteúdo das fontes normativas daquele projeto. O PASS documental posterior não autoriza implementação nem transforma o bloqueio técnico anterior em execução realizada. Fonte: unidades 9722.

Proveniência: `BRAIN/99-SISTEMA/brain-v2/reports/coverage-parallel-batch16-20260921.json`. Casos históricos não comprovam estado atual nem autorizam reexecução.

## Complementos reconciliados — lote 21 de 2026-09-21

Na revalidação documental EP-02 de 28/07, trocar READY_DOCUMENTATION_ONLY por READY não bastava: a Execution Order congelada exigia commit e conferência pós-commit para READY, enquanto a unidade ainda proibia stage/commit. Conferir pré-condições do estado além do enum. O checkpoint intermediário seguia pendente; o commit documental autorizado posterior resolve essa etapa, sem autorizar implementação técnica nem estabelecer primazia universal de documento sobre instruções do usuário. Fonte: unidades 9724.

Na implantação histórica das travas de orquestração em 26/07, foram relatados ordem ativa única, supersedes, ACK por caminho/hash e pausa de oito crons não críticos; 9 testes e um ensaio passaram, com estado final IDLE e os oito crons restaurados. Essa prova cobre aquela aplicação/ensaio, sem comprovar política ou grade atuais nem reabrir a rota NinjaOne. Avaliar fechamento também pela restauração das suspensões temporárias, além do término do agente. Fonte: unidades 33677.

Proveniência: `BRAIN/99-SISTEMA/brain-v2/reports/coverage-parallel-batch21-20260921.json`. Casos históricos não comprovam estado atual nem autorizam reexecução.

## Complementos reconciliados — lote 23 de 2026-09-21

Na Fase A Sentinel de 26/07/2026, o approval foi validado, seis GETs ocorreram e o resultado fechou BLOCKED_BY_PAGINATION antes de chegar um STOP associado à falta de receipt. O STOP impede ações futuras, mas não pode reclassificar a execução comprovada como não iniciada ou não autorizada: preservar fatos e timestamps, entrega pendente e resultado terminal separadamente. A Fase A.1 posterior tinha nova identidade e falhou antes do consumo e de qualquer GET porque ensure_ascii=True divergia da serialização UTF-8/jq contratada. Não transportar o zero GET da segunda tentativa para apagar a primeira, nem o sucesso de propagação da primeira para aprovar a segunda. Fonte: unidades 37815.

Proveniência: `BRAIN/99-SISTEMA/brain-v2/reports/coverage-parallel-batch23-20260921.json`. Casos históricos não comprovam estado atual nem autorizam reexecução.

## Cancelamento do executor e encerramento do acompanhamento — 02/10/2026

No faturamento lote 5.1, interromper a execução não encerrou o objetivo residual: o controlador ainda mostrava `ACTIVE/waiting` e o supervisor repetia o mesmo bloqueio sem avanço. Hebert questionou as repetições e reiterou o cancelamento. A revisão final encontrou sete operações terminais (cinco `RETURNED`, duas `FAILED`), registrou cancelamento e encaminhou a confirmação pelo outbox. O primeiro retorno de `close` ainda era `ACTIVE/delivery`, com entrega `PENDING`; somente a inspeção posterior mostrou `COMPLETED` e `next_checkin_at_ms=null`.

O aprendizado é verificar separadamente executor, objetivo, callbacks/check-ins e entrega terminal. `COMPLETED` nesse episódio significa **encerramento administrativo por cancelamento**, não faturamento entregue ou NFS-e emitida. A narrativa de ausência de emissão não elimina a incerteza de efeitos locais P02 registrada após timeout. Cancelar não apaga histórico, não valida produto pendente e não autoriza replay. Status repetido sem mudança material é ruído de supervisão, não progresso.

Fonte: sessão main `a7273403-8c6d-4d1c-8cbc-4bcbba62c37c`, textos e resultados do controlador nas linhas 327–361 discriminados em `BRAIN/99-SISTEMA/brain-v2/reports/coverage-2026-10-03-daily.json`. Leitura histórica, sem nova inspeção operacional. Ver [[70-AUTOMACOES/BIKON-DURABLE-WORK-ORCHESTRATION|orquestração durável]] e [[01-DIARIO/2026/2026-10-03|diário do ciclo]].

## Três eixos no fechamento por cancelamento — semana 2026-W40

A sequência Cresol e o cancelamento do faturamento nos diários de 02/10–03/10 reforçam uma prática transversal: registrar separadamente **estado do acompanhamento**, **resultado de negócio** e **efeitos conhecidos ou incertos**. Um objetivo pode estar encerrado por decisão do proprietário, o teste/serviço não ter sido aceito e ainda restar incerteza sobre efeitos intermediários. Nenhum desses eixos deve ser preenchido a partir do rótulo do outro.

Na síntese [[01-DIARIO/Semanal/2026-W40|W40]], a espera do reteste passa a história diante do cancelamento explícito, enquanto relato P02 não vira confirmação independente nem desaparece por timeout. A curadoria preserva os três eixos; não reabre tarefa, não repete efeito e não assume a autoridade financeira/PGL. O detalhamento diário e as reconciliações aceitas foram reutilizados, não reexecutados.

## Falha do observador e decisão do proprietário — semana 2026-W41

A semana reuniu duas distinções complementares. Primeiro, falha de `resume/reconcile`, status repetido ou silêncio do executor descrevem a camada de observação/atendimento; não determinam se o produto passou, falhou ou sequer foi exercitado. Segundo, a decisão posterior do proprietário — documentos tratados ou tarefa já resolvida por outra via e não mais executável — encerra o acompanhamento específico sem fabricar prova do resultado nem apagar efeitos desconhecidos.

O fechamento deve registrar separadamente **estado do observador**, **decisão do proprietário**, **resultado do produto** e **efeitos conhecidos/incertos**. Uma sessão `killed` sem transcript permanece lacuna e não pode ser ligada a uma tarefa apenas por proximidade temporal. Síntese em [[01-DIARIO/Semanal/2026-W41|W41]]; não há autorização de replay, retomada ou inferência financeira.

## Produto parcial transportado com acompanhamento divergente — 11/10/2026

Na análise do contrato de tráfego da Insurance & Investments Pinheiro, uma mensagem com o parecer foi emitida às 11:27 UTC, mas terminou no meio de uma frase com marcador literal de truncamento. Depois disso, o acompanhamento passou a relatar a delegação como `UNCERTAIN / NATIVE_REGISTRATION_MISSING` e o objetivo como pendente, embora uma parte substancial do parecer já tivesse sido transportada. A continuação também terminou sem produto terminal recuperável.

Uma mensagem visível ou um resumo parcial não comprova produto completo. Para saídas longas, persistir o artefato final, relê-lo, conferir identidade/hash, revisar a qualidade, fechar o objetivo e somente então registrar o recibo de entrega. O status do controlador não pode apagar bytes já entregues nem transformar conteúdo truncado em conclusão. Neste caso read-only, nenhum efeito de negócio precisava ser repetido; faltou convergência documental e de lifecycle. Ver [[01-DIARIO/2026/2026-10-15|diário e limites do ciclo]].

## Artefato durável antes do fechamento — semana 2026-W42

A recorrência semanal torna a regra mais geral: intenção de concluir, mensagem extensa visível, status de acompanhamento e execução cron iniciada são evidências de camadas diferentes. Se a saída termina truncada ou o ciclo excede o contexto sem persistir produto, o estado correto é produto incompleto ou ausente — ainda que uma parte útil tenha sido transportada.

Para fechar saídas longas, persistir o artefato integral, relê-lo, conferir hash e referências, reconciliar o estado do objetivo e registrar recibo. Sync posterior prova somente o transporte do commit identificado; não completa o conteúdo nem concede aceite. A ausência de produto não autoriza replay de efeitos externos. Síntese em [[01-DIARIO/Semanal/2026-W42|W42]].
