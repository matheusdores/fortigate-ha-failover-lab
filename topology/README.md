# Topologia do laboratório

O diagrama enviado representa dois FortiGate (FGT-01 e FGT-02) em cluster HA, conectados a um roteador ISP e a redes identificadas como GERENCIA.

## Ligações representadas

- A nuvem Net conecta-se à interface `eth3` do roteador ISP.
- O ISP conecta-se aos dois FortiGate pelas interfaces `eth1` e `eth2), chegando à `port4` de cada firewall.
- Os FortiGate possuem duas ligações diretas entre si: `port1 ↔ port1` e `port3 ↔ port3`. O diagrama não identifica explicitamente a função de cada ligação; confirme na configuração se são interfaces de heartbeat.
- A `port2` de cada FortiGate conecta-se a uma rede identificada como GERENCIA.
- Há uma área separada intitulada REDE DE GERENCIAMENTO E LOGS, com outro equipamento Fortinet conectado à nuvem GERENCIA.

## Observações

O desenho não mostra explicitamente o FortiAnalyzer como ícone ou nó separado. O FortiAnalyzer foi identificado nas capturas de tela pelo acesso à interface web em `192.168.58.151`.

As funções exatas das redes GERENCIA e do equipamento Fortinet separado devem ser confirmadas pelo inventário/configuração do laboratório. Não atribuímos endereços IP nem funções adicionais que não estejam visíveis no diagrama.

## Arquivo do diagrama

Adicione a imagem original nesta pasta com o nome `topology.png`. Depois, ela poderá ser incorporada aqui:

```markdown
![Topologia do laboratório](topology.png)
```

Antes de publicar, revise se o diagrama contém endereços ou informações que não deseja tornar públicos.
