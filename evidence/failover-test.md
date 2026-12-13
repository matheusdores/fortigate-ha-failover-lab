# Teste de failover — FortiGate HA

## Objetivo

Verificar se o membro secundário assume automaticamente a função ativa quando o FortiGate primário é desligado.

## Pré-requisitos

- Dois FortiGate associados ao mesmo cluster HA.
- Modo de operação Active-Passive.
- Cluster estável antes do início do teste.
- Acesso administrativo para acompanhar o estado do cluster.
- Janela controlada para execução do teste.

## Procedimento executado

1. Verificado o funcionamento do cluster HA.
2. Identificado o FortiGate que exercia a função primária/ativa.
3. O equipamento primário foi desligado.
4. Observado o segundo FortiGate assumir automaticamente a função ativa.

## Resultado observado

<badge>Sucesso observado</badge>

O segundo FortiGate assumiu automaticamente a função ativa após o desligamento do primário.

## Métricas não registradas

Não foram documentados valores para:
- tempo entre a falha e a retomada do encaminhamento;
- pacotes perdidos;
- sessões TCP preservadas ou interrompidas;
- impacto percebido por aplicações;
- recuperação e reintegração do primeiro membro.

Portanto, o resultado comprova a troca de papel observada, mas não comprova failover sem perda ou sem interrupção.

## Evidências

Adicionar nesta pasta:
- capturas do estado HA antes e depois;
- logs do FortiAnalyzer correlacionados ao horário do teste;
- vídeo demonstrando o desligamento do primário e a tomada de função pelo secundário.

**Vídeo:** ainda não publicado. Adicione o link após o upload e confirme que ele pode ser acessado publicamente.

## Registro do teste

| Campo | Registro |
|---|---|
| Data/hora | A preencher |
| FortiOS | 7.2 — patch não informado |
| Modo HA | Active-Passive |
| Ação | Desligamento do membro primário |
| Resultado | Membro secundário assumiu automaticamente |
| Evidência de vídeo | Pendente |
| Logs no FortiAnalyzer | Validar/anexar |

## Próximos testes recomendados

- Desligamento de cada membro individualmente.
- Verificação de conectividade durante a transição.
- Medição de perda de pacotes e tempo de convergência.
- Verificação da sincronização e do retorno do membro ao cluster.

Execute testes adicionais em ambiente controlado e registre os resultados reais, sem inferir métricas.
