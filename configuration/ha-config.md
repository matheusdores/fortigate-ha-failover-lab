# FortiGate HA — Active-Passive

## Arquitetura

O laboratório utiliza dois FortiGate em um cluster de alta disponibilidade no modo **Active-Passive (A-P)**.

Nesse modelo, um equipamento exerce a função ativa e o outro permanece como standby. Quando ocorre uma falha que atende aos critérios de eleição do cluster, o equipamento elegível pode assumir a função ativa.

## Inventário conhecido

| Item | Valor |
|---|---|
| Quantidade de FortiGate | 2 |
| Modo | Active-Passive |
| FortiOS | 7.2 — patch não informado |
| Hostname citado no laboratório | `FGT-SPOKE-RJ` |

## Informações a registrar

Complete esta tabela usando a configuração efetiva do ambiente:

| Parâmetro | FortiGate 1 | FortiGate 2 |
|---|---|---|
| Hostname | A preencher | A preencher |
| Número de série | Não publicar sem necessidade | Não publicar sem necessidade |
| Prioridade HA | A preencher | A preencher |
| Interfaces de heartbeat | A preencher | A preencher |
| Monitoramento de interfaces | A preencher | A preencher |
| Papel observado antes do teste | Primário/ativo (confirmar) | Secundário/standby (confirmar) |

Também registre o método de monitoramento, o grupo HA, o modo de override/preemption, os links de heartbeat e os critérios de falha, conforme a configuração real.

## Verificações operacionais

No CLI do FortiGate, comandos úteis para consultar o estado do cluster incluem:

```shell
get system ha status
diagnose sys ha status
show system ha
```

A saída pode variar conforme a versão e o contexto. Revise e sanitize as saídas antes de anexá-las ao repositório.

## Resultado observado

Durante o teste documentado, o FortiGate primário foi desligado e o segundo equipamento assumiu automaticamente a função ativa.

Não foram registrados neste documento:
- tempo exato de convergência;
- perda de pacotes;
- impacto sobre sessões existentes;
- comportamento de cada serviço ou aplicação.

Esses itens devem ser medidos em testes específicos, caso sejam necessários.

## Cuidados

- Não copie configurações de outro ambiente sem validar interfaces, endereços e identificadores.
- Não publique senhas, PSKs, certificados privados, tokens, seriais ou dados de clientes.
- Faça alterações de HA em janela de manutenção e com acesso de contingência.
