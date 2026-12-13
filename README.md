# FortiGate HA Failover Lab

Documentação de um laboratório de **alta disponibilidade (HA) Active-Passive** com dois firewalls FortiGate, incluindo validação do failover e acompanhamento de eventos pelo FortiAnalyzer.

## Objetivo

Demonstrar que, quando o FortiGate primário é desligado, o equipamento secundário assume automaticamente a função de primário.

## Ambiente

| Componente | Informação |
|---|---|
| Firewalls | 2 × FortiGate |
| Modo de HA | Active-Passive (A-P) |
| FortiOS | 7.2 (patch não registrado) |
| Gerenciamento e análise de logs | FortiAnalyzer 7.2 (patch não registrado) |
| Identificação do equipamento citado | `FGT-SPOKE-RJ` |
| IP do FortiAnalyzer | `192.168.58.151` |

> **Nota:** O endereço do FortiAnalyzer e o hostname acima são referências do laboratório. Preencha os demais endereços, interfaces, seriais e prioridades a partir da configuração real antes de publicar evidências detalhadas.

## Topologia

A topologia visual será adicionada em [`topology/`](topology/). Por enquanto, consulte a descrição lógica:

- Dois FortiGate formam um cluster HA Active-Passive.
- O equipamento ativo encaminha o tráfego.
- O equipamento passivo monitora o cluster e pode assumir o papel ativo em caso de falha.

## Teste de failover realizado

1. Cluster HA Active-Passive em funcionamento.
2. Desligamento do FortiGate que estava atuando como primário.
3. O segundo FortiGate assumiu automaticamente o papel ativo.

O teste confirma a ocorrência de failover no cenário observado. **Não há, neste registro, medição de tempo de convergência, perda de pacotes ou validação de todas as sessões**, portanto esses resultados não são afirmados.

Detalhes e evidências: [Teste de failover](evidence/failover-test.md).

## Documentação

- [Conceitos e configuração HA](configuration/ha-config.md)
- [FortiAnalyzer e monitoramento de eventos HA](fortianalyzer/log-monitoring.md)
- [Procedimento e resultado do teste](evidence/failover-test.md)

## Evidências

Capturas de tela, diagrama e vídeo serão adicionados às pastas correspondentes quando estiverem disponíveis. Nenhum arquivo de evidência foi incluído neste primeiro commit.

## Segurança

Antes de publicar configurações ou capturas, remova senhas, tokens, chaves, IPs públicos, endereços de clientes, números de série e quaisquer dados operacionais sensíveis.

## Escopo

Este repositório registra um teste de laboratório para fins educacionais. Não representa uma configuração de produção nem substitui a documentação oficial da Fortinet.
