# Teste de failover — FortiGate HA

## Objetivo

Verificar se o membro secundário assume automaticamente a função ativa quando o FortiGate primário é desligado.

## Ambiente

- Dois FortiGate: FGT-01 e FGT-02.
- Modo de operação: Active-Passive.
- FortiOS: 7.2 (patch não informado).
- FortiAnalyzer: versão 7.2 (patch não informado).

## Procedimento executado

1. Cluster HA em funcionamento.
2. Identificado o FortiGate que exercia a função primária/ativa.
3. O FGT-01 foi desligado.
4. Observado o outro membro assumir a função ativa.

## Resultado observado

<badge color="success">Failover observado</badge>

A captura do laboratório mostra uma notificação `FGT-01: stopped` e o ícone do FGT-01 em estado visual inativo. O outro FortiGate permanece representado como ativo no diagrama após a ocorrência.

O resultado é consistente com o teste relatado: após o desligamento do FGT-01, o segundo equipamento assumiu automaticamente a função ativa.

## Evidência complementar no FortiAnalyzer

Na visualização **Log View → FortiGate → Event → HA**, a captura apresenta três eventos informativos com mensagens iniciadas por `The sync status with the primary`.

Esses registros indicam atividade de sincronização HA registrada no FortiAnalyzer. A mensagem completa e a correlação temporal ainda devem ser verificadas para determinar exatamente o que cada evento documenta.

## Métricas não registradas

Não foram documentados valores para:
- tempo entre a falha e a retomada do encaminhamento;
- pacotes perdidos;
- sessões TCP preservadas ou interrompidas;
- impacto percebido por aplicações;
- recuperação e reintegração do primeiro membro.

Portanto, o resultado comprova a troca de papel observada, mas não comprova failover sem perda ou sem interrupção.

## Registro do teste

| Campo | Registro |
|---|---|
| Data/hora | A preencher |
| Equipamento desligado | FGT-01 |
| Modo HA | Active-Passive |
| Ação | Desligamento do FGT-01 |
| Resultado | FGT-02 assumiu, conforme observado no laboratório |
| Eventos HA no FortiAnalyzer | Três registros informativos de sincronização visíveis |
| Vídeo | Aguardando publicação |

## Evidências originais

Adicione as capturas e o vídeo nesta pasta do repositório. O vídeo pode demonstrar a sequência completa do teste; não o considere publicado até que o link esteja disponível e acessível.

## Próximos testes recomendados

- Verificar conectividade durante a transição.
- Medir perda de pacotes e tempo de convergência.
- Verificar sincronização e retorno do membro ao cluster.
- Registrar os eventos completos do FortiAnalyzer e correlacioná-los com o teste.
