# FortiAnalyzer — Monitoramento de eventos HA

## Integração no laboratório

O FortiAnalyzer é utilizado para centralizar e consultar logs dos FortiGate.

| Item | Valor conhecido |
|---|---|
| Produto | FortiAnalyzer |
| Versão | 7.2 — patch não informado |
| Endereço IP | `192.168.58.151` |

## Objetivo da análise

Localizar eventos relacionados à alta disponibilidade do equipamento/cluster FortiGate e correlacioná-los com o teste de failover.

Procure eventos e mensagens que indiquem, conforme os registros efetivamente disponíveis:
- mudança de papel entre primário e secundário;
- eleição ou troca do equipamento ativo;
- estado de sincronização do cluster;
- perda ou recuperação de membro;
- eventos de heartbeat.

A nomenclatura e a disponibilidade das categorias podem variar com a versão, configuração de logging e tipo de log recebido.

## Procedimento de consulta

1. Abra o FortiAnalyzer e selecione o ADOM/dispositivo correspondente ao FortiGate do laboratório.
2. Acesse a visualização de logs apropriada para os eventos recebidos.
3. Restrinja a consulta ao equipamento/cluster envolvido no teste.
4. Ajuste o intervalo de tempo para abranger o período imediatamente anterior e posterior ao desligamento do primário.
5. Pesquise mensagens ou filtros associados a HA, cluster, heartbeat, primary/secondary e failover.
6. Compare os horários dos eventos com o registro manual do teste.

> Não presuma que existe uma categoria de log chamada exatamente “HA”. Dependendo da versão e dos logs recebidos, os eventos podem aparecer em outra categoria ou ser identificáveis pelo campo/mensagem do evento.

## Evidências a anexar

- captura da consulta filtrada;
- evento que indique a mudança de estado, caso tenha sido recebido;
- identificação do dispositivo e intervalo de tempo;
- observação sobre eventuais lacunas de logging.

## Limitação registrada

A existência e a visibilidade dos eventos HA no FortiAnalyzer ainda precisam ser validadas no ambiente. Este documento descreve o procedimento de investigação; não afirma que todos os eventos já estejam disponíveis.

## Sanitização

Antes de publicar capturas, oculte endereços públicos, nomes de clientes, números de série e outras informações operacionais que não sejam necessárias para demonstrar o teste.
