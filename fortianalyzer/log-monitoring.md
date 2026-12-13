# FortiAnalyzer — Monitoramento de eventos HA

## Integração no laboratório

O FortiAnalyzer é utilizado para centralizar e consultar logs dos FortiGate.

| Item | Valor conhecido |
|---|---|
| Produto | FortiAnalyzer |
| Versão | 7.2 — patch não informado |
| Endereço IP | `192.168.58.151` |

## Evidência de eventos HA

A captura mais recente mostra a navegação em **Log View → FortiGate → Event → HA**, com intervalo selecionado de **Last 1 Hour**.

A tabela apresenta eventos associados ao mesmo Device ID visível na tela, com os seguintes horários, níveis e trechos de mensagem:

| Horário exibido | Nível | Trecho de mensagem visível |
|---|---|---|
| 04:38:42 | notice | `Virtual cluster's memb...` |
| 04:38:39 | critical | `Virtual cluster detecte...` |
| 04:38:39 | critical | `Heartbeat packet lost` |
| 04:38:39 | critical | `Heartbeat packet lost` |
| 04:35:42 | information | `The sync status with t...` (cinco registros visíveis) |

A captura mostra, portanto, eventos de HA classificados como `notice`, `critical` e `information`. Em particular, há registros críticos de perda de pacotes de heartbeat e mensagens de detecção de cluster virtual, além de mensagens informativas de sincronização.

**Importante:** as mensagens aparecem truncadas na tabela. A captura não permite determinar o texto completo dos eventos `Virtual cluster...`, nem identificar com certeza a transição de papel apenas por esses trechos. Abra cada registro no FortiAnalyzer para consultar os detalhes completos antes de atribuir uma interpretação mais específica.

## Interpretação limitada ao que a captura demonstra

- `Heartbeat packet lost` indica que o FortiAnalyzer recebeu eventos cujo texto reporta perda de pacotes de heartbeat.
- `Virtual cluster detecte...` é um trecho de mensagem de nível crítico; o restante precisa ser aberto para leitura.
- `Virtual cluster's memb...` é um trecho de mensagem de nível notice; o restante precisa ser aberto para leitura.
- As mensagens `The sync status with t...` são informativas e estão relacionadas à sincronização com o primário.

Correlacione esses eventos com o horário em que o FGT-01 foi desligado e com o estado observado no FGT-02. Não conclua, apenas com a listagem truncada, que cada evento representa uma etapa específica do failover.

## Procedimento para obter os detalhes

1. Abra **Log View → FortiGate → Event → HA**.
2. Mantenha o intervalo que abrange o teste.
3. Abra cada evento crítico e notice para visualizar a mensagem completa e os campos disponíveis.
4. Registre o horário, o dispositivo, o nível, a mensagem completa e eventuais campos de membro/cluster.
5. Compare os registros com o horário do desligamento do FGT-01 e com a saída de estado HA dos dois FortiGate.

## Evidências a anexar

- captura geral da lista de eventos HA;
- detalhes completos dos eventos `Heartbeat packet lost`;
- detalhes completos dos eventos de virtual cluster;
- estado HA dos dois FortiGate antes e depois do teste;
- correlação temporal com o desligamento do FGT-01.

## Sanitização

Antes de publicar capturas, oculte números de série, endereços públicos, nomes de clientes e outras informações operacionais que não sejam necessárias. O endereço privado do FortiAnalyzer também pode ser omitido se não for relevante para o objetivo público do projeto.
