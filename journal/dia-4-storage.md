# Dia 4 — Contas de armazenamento e redundância no Azure

[Voltar ao plano](../README.md) | [Guia de gravações](../RECORDINGS.md)

**Data:** a definir  
**Exame em preparação:** AZ-104  
**Status:** próxima sessão planejada; atividades ainda não realizadas  
**Tempo proposto:** 1 hora  
**Tempo estudado:** __________  
**Resultado da avaliação, se realizada:** __________

## Objetivo desta sessão

Dar continuidade ao [Dia 3 — Subscriptions, management groups e custos](2026-11-05.md), cujos tópicos o usuário informou ter concluído, sem informar data efetiva, duração ou resultados. Começar com recordação sem consulta, sem tratar essa conclusão como domínio comprovado.

Iniciar storage com um recorte: reconhecer uma storage account e os serviços que ela pode oferecer, e justificar uma escolha inicial de redundância conforme falhas de datacenter, zona ou região.

**Ajuste de sequência:** seguir de governança para fundamentos de storage, conforme a sequência temática do README, sem tentar acompanhar suas datas originais nem antecipar todo o conteúdo de Blob. A próxima sessão ainda não tem data definida; este arquivo não registra estudo realizado em 13/11 ou em outra data.

O [guia oficial de habilidades do AZ-104](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-104) inclui configuração de contas e redundância de Azure Storage. Esta sessão prepara a compreensão dessas escolhas; não cobre sozinha todo o objetivo prático do exame.

## Sequência proposta — 60 minutos

| Tempo | Atividade | Foco | Material |
|---|---|---|---|
| 10 minutos | Recordação de governança e custos | Responder às três perguntas abaixo sem consulta; depois conferir nas fontes do diário anterior. | [Perguntas de recordação](#recordação-do-dia-3) e [materiais do Dia 3](2026-11-05.md#materiais-da-sessão-proposta) |
| 10 minutos | Storage accounts e serviços | Ler a introdução e a tabela de tipos de conta. Identificar Blob, Files, Queue e Table na conta Standard general-purpose v2 e perceber que contas premium têm usos específicos. | [Overview of storage accounts — tipos de conta](https://learn.microsoft.com/en-us/azure/storage/common/storage-account-overview#types-of-storage-accounts) |
| 10 minutos | Redundância na região primária | Ler a introdução e comparar LRS com ZRS: localização das cópias, replicação síncrona e falhas cobertas. | [Azure Storage redundancy — região primária](https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy#redundancy-in-the-primary-region) |
| 10 minutos | Redundância entre regiões | Comparar GRS e GZRS, replicação assíncrona e o significado de RA-GRS/RA-GZRS para leitura no secundário. Ler apenas essas seções, sem executar failover. | [Região secundária](https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy#redundancy-in-a-secondary-region) e [acesso de leitura ao secundário](https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy#read-access-to-data-in-the-secondary-region) |
| 15 minutos | Cenários de raciocínio | Escolher e justificar opções sem consulta; conferir nas fontes, incluindo limitações e uma alternativa rejeitada. | [Cenários desta sessão](#cenários-para-responder-sem-gabarito) e [referência de redundância](https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy) |
| 5 minutos | Diário | Registrar o tempo real, o aprendizado, uma dúvida e a próxima revisão. | [Registro após a sessão](#registro-após-a-sessão) e [próxima revisão](#próxima-revisão) |

**Limite desta sessão:** leitura, recordação e raciocínio. Não executar labs, comandos, criação de recursos ou failover. As leituras são recortes, não exigem concluir módulos inteiros. Os cenários abaixo são o bloco de questões; não há quiz oficial presumido.

## Recordação do Dia 3

Tentar responder antes de consultar as notas:

1. Quando usar um management group em vez de um resource group para aplicar uma regra a várias subscriptions?
2. Separar subscriptions concede automaticamente acesso às equipes? O que precisa ser verificado?
3. Um budget interrompe os recursos quando o gasto excede o valor? Que papel têm seus alertas e o atraso dos dados?

Depois, conferir nas fontes do diário anterior e anotar uma lacuna concreta.

**Lacuna encontrada na recordação:** __________

## Pontos para observar na leitura

- **Conta e serviço:** distinguir a storage account dos dados e serviços que ela abriga. Usar Standard general-purpose v2 como referência inicial, sem decorar todos os tipos premium.
- **LRS e ZRS:** comparar proteção dentro de um datacenter com proteção entre zonas da mesma região, sem confundir zona com região.
- **GRS e GZRS:** identificar o que muda na região primária e a replicação assíncrona para uma região secundária, com possibilidade de perda das gravações mais recentes em um desastre.
- **Acesso ao secundário:** distinguir replicar dados, permitir leitura e permitir escrita após failover. Conferir as restrições do serviço; não presumir que opções RA se apliquem a Azure Files.
- **Limitações:** verificar suporte por tipo de conta, serviço e região. Redundância não é backup contra exclusão ou sobrescrita; não prometer proteção que a opção não oferece.

Chaves, SAS, acesso por identidade, rede, tiers, lifecycle, versioning e procedimentos de recuperação ficam para sessões posteriores. Não acrescentar esses tópicos a esta hora.

## Materiais da sessão proposta

| Uso | Material |
|---|---|
| Revisão breve | [Dia 3 — Subscriptions, management groups e custos](2026-11-05.md) |
| Fonte principal para contas e serviços | [Overview of storage accounts](https://learn.microsoft.com/en-us/azure/storage/common/storage-account-overview) |
| Fonte principal para escolhas de redundância | [Azure Storage redundancy](https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy) |
| Referência de escopo, sem leitura integral nesta hora | [Guia de estudo do AZ-104](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-104) |

## Cenários para responder sem gabarito

Para cada cenário, explicar a escolha em palavras próprias e rejeitar pelo menos uma alternativa plausível. Tentar antes de conferir as fontes.

1. Um projeto precisa armazenar objetos Blob e mensagens Queue, sem exigência especial de desempenho premium. Que tipo de storage account avaliaria primeiro e como confirmaria o suporte aos dois serviços?
2. Uma aplicação precisa continuar lendo e gravando se uma zona ficar indisponível, mas os dados devem permanecer na mesma região. Entre LRS, ZRS e GRS, qual opção avaliaria e por quê? Que suporte regional precisaria conferir?
3. Uma aplicação de Blob exige cópias entre zonas na região primária e leitura no secundário durante uma indisponibilidade regional, antes de failover. Que opção avaliaria? Quais limites de atualização dos dados e de escrita precisaria explicar?
4. Um colega afirma que habilitar geo-redundância permite recuperar qualquer blob excluído por engano. Como avaliaria essa afirmação e que necessidade de proteção ficaria para aprofundar depois?

| Cenário | Minha escolha e justificativa | Alternativa plausível rejeitada e motivo | Lacuna após conferir |
|---|---|---|---|
| 1 | __________ | __________ | __________ |
| 2 | __________ | __________ | __________ |
| 3 | __________ | __________ | __________ |
| 4 | __________ | __________ | __________ |

## Critério para considerar o tópico revisado

Explicar a diferença entre conta e serviço, justificar a escolha de redundância pelo tipo de falha e rejeitar uma alternativa plausível. Conseguir apontar uma limitação, sem confundir replicação, backup, leitura no secundário e failover.

Terminar a leitura ou acertar questões não comprova domínio nem preparação suficiente para a prova. Registrar o que ainda não consegue justificar.

## Registro após a sessão

Marcar somente o que realmente foi feito:

- [ ] Tentei responder às perguntas de recordação e conferi as lacunas.
- [ ] Li sobre contas de armazenamento e serviços suportados.
- [ ] Comparei LRS, ZRS, GRS e GZRS.
- [ ] Diferenciei leitura no secundário, failover e limites da replicação assíncrona.
- [ ] Respondi aos quatro cenários e revisei as justificativas.
- [ ] Expliquei as escolhas e rejeitei alternativas plausíveis; registrei o que ainda falta.
- [ ] Preenchi o diário com o que efetivamente aconteceu.

**Data efetiva do estudo:** __________  
**Tempo real estudado:** __________  
**Avaliação realizada e resultado, se houver:** __________  
**O que aprendi, em minhas palavras:** __________  
**Questão que ficou sem resposta:** __________  
**O que ainda não consigo justificar sem consulta:** __________

Se houver avaliação, o resultado registra apenas aquela tentativa, não evidência de domínio.

## Próxima revisão

**Tema ou cenário a retomar:** __________  
**Quando pretendo revisar:** __________  
**Como vou conferir minha explicação e a alternativa rejeitada:** __________
