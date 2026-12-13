# FortiAnalyzer — Monitoramento de eventos HA

## Integração no laboratório

O FortiAnalyzer é utilizado para centralizar e consultar logs dos FortiGate.

| Item | Valor conhecido |
|---|---|
| Produto | FortiAnalyzer |
| Versão | 7.2 — patch não informado |
| Endereço IP | `192.168.58.151` |

## Evidência observada na interface

A captura enviada mostra a navegação em **Log View → FortiGate → Event → HA**.

Na tabela aparecem três registros de nível `information`, com mensagens iniciadas por:

`The sync status with the primary`

Os registros exibidos têm horários próximos entre si e o mesmo Device ID visível na captura. Isso demonstra que o FortiAnalyzer está apresentando eventos classificados na visualização HA relacionados ao estado de sincronização com o primário.

**Limite da evidência:** a captura não mostra a mensagem completa nem, isoladamente, comprova a troca de papel causada pelo failover. Para comprovar a transição, correlacione os eventos completos, o estado HA nos dois FortiGate e o horário do desligamento.

## Procedimento de consulta

1. Abra o FortiAnalyzer e selecione o ADOM/dispositivo correspondente ao FortiGate do laboratório.
2. Acesse **Log View → FortiGate → Event → HA**.
3. Restrinja a consulta ao equipamento/cluster envolvido no teste.
4. Ajuste o intervalo de tempo para abranger o período imediatamente anterior e posterior ao desligamento do primário.
5. Abra os registros para verificar a mensagem completa e os campos disponíveis.
6. Compare os horários dos eventos com o registro manual do teste.

## Evidências a anexar

- captura da tela Event → HA;
- detalhes completos dos eventos relevantes;
- estado HA de ambos os FortiGate antes e depois do teste;
- correlação com o horário do desligamento.

## Sanitização

Antes de publicar capturas, oculte números de série, endereços públicos, nomes de clientes e outras informações operacionais que não sejam necessárias. O endereço privado do FortiAnalyzer também pode ser omitido se não for relevante para o objetivo público do projeto.
