# Duas refatorações de agentes de atendimento em n8n

Português · [English](README.en.md)

08/12/2026 · Iggor Numata

Em outubro de 2026, seis workflows de atendimento por WhatsApp de uma plataforma de saúde entraram em produção com uma nova arquitetura. O estado do atendimento saiu da memória do modelo e passou a viver no banco. Conduzi a mudança com agentes de IA de código, em um processo por fases com validação independente. Na linha odontológica, refatorei também o fluxo de entrada, por outro processo, descrito em seção própria.

## Contexto e problema

A plataforma atende beneficiários de operadoras de saúde e de odontologia pelo WhatsApp, com agentes de IA construídos em n8n. Desde novembro de 2025, processou mais de 126 mil atendimentos e atende 21 operadoras. Sou um dos responsáveis técnicos.

A primeira refatoração foi na linha de saúde, que tem entre os clientes a Rede Mais Saúde. Antes dela, a porta de entrada era um único agente. Ele decidia o caminho a cada mensagem, com 16 ferramentas e um prompt de 21.380 caracteres. O estado do atendimento vivia na memória da conversa: o modelo precisava lembrar em que etapa o cliente estava.

Menu, bloqueios e blocos com dados do cadastro também estavam escritos no prompt. O objetivo da refatoração foi simplificar o roteamento: a porta de entrada passaria a apenas direcionar o cliente ao subfluxo certo.

## Arquitetura antes e depois

```mermaid
flowchart TB
  subgraph antes["Antes"]
    direction LR
    m1["Mensagem do cliente"] --> a1["Agente de entrada<br/>16 ferramentas<br/>menu, bloqueios e dados do cadastro no prompt<br/>estado na memória da conversa"]
    a1 --> f1["Ferramentas e subfluxos"]
  end
  subgraph depois["Depois"]
    direction LR
    m2["Mensagem do cliente"] --> e2["Entrada consulta o status do protocolo no banco"]
    e2 --> a2["Agente de entrada<br/>12 ferramentas"]
    a2 --> s2["Subfluxo"]
    s2 --> r2["Grava o próprio status<br/>e devolve o envelope de retorno"]
  end
  antes ~~~ depois
```

Na versão nova, a entrada consulta o status do protocolo antes de acionar o modelo. Os subfluxos gravam o próprio status e devolvem um envelope de retorno único.

## Decisões de engenharia

Cinco regras guiaram o desenho. Todas foram decisões minhas.

- **O modelo escreve só o que pode variar.** Dado factual não é variável: menu, bloqueios e blocos com dados do cadastro saíram do prompt e viraram nodes do fluxo.
- **Não decidir casando o texto do cliente.** Interpretar o que o cliente escreveu é o papel do LLM; o fluxo não depende de padrão de escrita.
- **Nenhuma chamada nova de LLM.** Quando uma correção pedia um classificador extra, escolhi uma alternativa sem chamada adicional ao modelo.
- **Salvar o cadastro sem LLM.** O extrator que usava um modelo para gravar os dados do beneficiário foi substituído por lógica determinística.
- **O agente continua escolhendo o caminho inicial.** Um roteador determinístico separado foi avaliado e não entrou; o agente segue como roteador, com menos ferramentas.

## Como os agentes de IA foram usados

Agentes de IA de código (Claude Code) escreveram os roteiros, os scripts, a documentação e os 274 commits do repositório. Eu escolhi entre as opções que os agentes apresentavam, apliquei cada mudança no n8n e conduzi os testes. O projeto não tinha acesso à API do n8n: toda alteração passou por colagem e export manuais.

O trabalho seguiu um contrato versionado (na versão 17, 28 regras) e um ciclo repetido para cada workflow:

1. **Diagnóstico.** Uma sessão por workflow levanta o estado atual e para. Nada é escrito antes da minha aprovação.
2. **Revisão.** A proposta passa por checklist; aprovo ou devolvo.
3. **Roteiro.** Só depois da aprovação, o agente escreve a mudança node a node.
4. **Teste.** O agente gera o script de teste; o primeiro teste bloqueia o avanço se falhar.
5. **Validação independente.** Outra sessão de IA revisa o roteiro e confere o hash md5 de cada arquivo antes de opinar.

Três mecanismos sustentaram a verificação:

- **Hash de cada base.** Os scripts de colagem param se o md5 do arquivo não bate com o esperado.
- **Conferidores com erro plantado.** São 43 scripts de verificação, vários com um modo que planta um erro e confirma que ele é detectado. Um comando único roda os conferidores da rodada padrão e falha se algum deixar de enxergar o erro.
- **Revisores adversários.** Subagentes "validador" e "cético" revisaram as entregas.

## O que mudou

A nova versão foi integrada em 22/09/2026 no ambiente de teste e entrou em produção em 08/10/2026 nos seis workflows: entrada, agendamento de consultas, agendamento de exames, FAQ, área do beneficiário e validação de rede credenciada.

| Medida | Antes | Depois |
|---|---|---|
| Onde fica o estado do atendimento | Memória da conversa do modelo | Status do protocolo no banco |
| Ferramentas ligadas aos agentes (6 workflows) | 44 | 39 |
| Ferramentas do agente de entrada | 16 | 12 |
| Extratores com LLM (6 workflows) | 2 | 1 |
| Prompt do agente de entrada (caracteres) | 21.380 | 18.015 |
| Soma dos prompts dos agentes (6 workflows) (caracteres) | 76.650 | 104.560 |
| Nodes funcionais (6 workflows) | 238 | 264 |

São medidas de estrutura, comparando o export anterior à versão da refatoração, no fim do ramo da refatoração no repositório dos fluxos (02/10/2026), que foi para produção em 08/10. O número de nodes cresceu; menu, bloqueios e blocos de dados saíram do prompt e viraram fluxo. A soma dos prompts também cresceu; só o da entrada diminuiu.

## Limites e lições

Em novembro de 2026, medi o comportamento da linha de saúde em produção, em três janelas de 15 a 16 dias: antes do merge, entre o merge e a entrada em produção, e depois da entrada em produção. Não houve efeito medido. A transferência para atendente foi de 3,53% para 2,90% e depois 3,72%; a resposta à pesquisa de satisfação, de 2,81% para 2,16% e 2,71%; as mensagens por protocolo, de 7,11 para 6,34 e 7,06. A refatoração foi estrutural, e este texto não a apresenta como ganho.

Latência e custo por atendimento não tinham linha de base, e erros não puderam ser medidos, porque os dados não têm marcador de erro.

O que eu faria diferente:

- **Medir antes de mudar.** Definir as métricas de produção e coletar a linha de base antes da primeira alteração. Sem isso, erros, latência e custo por atendimento ficaram sem comparação antes e depois.
- **Decidir cedo como a mudança entra em produção.** A troca do plano de cutover por um merge direto foi decidida no dia da virada e descartou parte do trabalho preparado para o cutover.
- **Planejar o limite da API nos testes.** Em uma rodada automatizada, a maior parte das falhas veio do limite de requisições do provedor do modelo, não do fluxo.
- **Dar critério de parada ao revisor adversário.** O subagente cético reprovou nove rodadas seguidas; sem critério de aceite, o ciclo só terminou por decisão minha.

O que funcionou:

- Conferir o hash do arquivo, e não o texto colado na conversa, tornou detectável a validação feita sobre a versão errada.
- Separar quem decide de quem executa deixou registradas as minhas escolhas entre as opções que os agentes apresentavam.

## Segunda refatoração: a entrada da linha odontológica

Na linha odontológica, refatorei o fluxo de entrada com o mesmo objetivo e outro processo: tirar o roteamento do prompt e levá-lo para o fluxo. A mudança vale para as duas entradas da linha, a do beneficiário e a do credenciado, o dentista.

No desenho novo, um switch lê o status do protocolo no banco e manda a mensagem direto ao subfluxo em curso. Um nó de código valida o envelope que o subfluxo devolve (status, remetente e vazamento de código de erro), e um segundo switch direciona pelo resultado. O fluxo chama o subfluxo; o agente só entra no fallback. O FAQ passou a ser um ramo do switch.

O caminho é determinístico e pode ser testado sem chamar o modelo. Um verificador único roda 120 controles, cada um com um erro plantado que ele tem de reprovar, e uma bancada determinística de 58 casos roda sem chamar o modelo.

A nova entrada começou a atender em 30/11/2026, nas duas entradas. A virada para o fluxo novo foi feita por alteração de dados no PostgreSQL. A refatoração foi concluída nessa data, com pendências técnicas registradas.

Não há linha de base operacional desta mudança: o repositório de trabalho mede estrutura e comportamento determinístico, não o atendimento. Por isso esta seção não traz resultado.

## Stack da linha de saúde

- **Fluxos e agentes:** n8n, OpenAI gpt-4.1 e gpt-4.1-mini, JavaScript nos nodes de código.
- **Dados:** PostgreSQL (estado do protocolo, cadastro), Redis.
- **Canal:** WhatsApp, por três provedores de integração.
- **Desenvolvimento:** Claude Code, Git, scripts de verificação em Python e JavaScript gerados pelos agentes.
