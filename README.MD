# Projeto Congado - Planejamento de Retomada

## 1) Escopo
### 1.1 Objetivo do ciclo de retomada (90 dias)
Colocar em operacao um MVP funcional para o fluxo:
`bezerro -> recria -> lactacao -> leite`,
com rastreabilidade, rotina diaria de registro e painel operacional.

### 1.2 Escopo do MVP (entra)
1. Cadastro base:
- Animal
- Lote
- Responsavel
2. Jornada do bezerro:
- Nascimento
- Colostragem
- Aleitamento diario
- Pesagem
3. Transicao produtiva:
- Mudanca de status por fase produtiva
4. Producao de leite:
- Registro diario por animal e por lote
5. Painel operacional:
- Alertas do dia
- Resumo diario de producao

### 1.3 Fora do escopo do MVP (nao entra agora)
1. IA preditiva.
2. Integracoes complexas com dispositivos externos.
3. Offline-first com reconciliacao avancada de conflitos.
4. Automacoes sofisticadas de fluxo (alem de alertas simples).

### 1.4 Criterios de sucesso do ciclo
1. >= 90% dos animais ativos com cadastro completo.
2. >= 85% dos eventos criticos registrados no prazo.
3. Painel diario utilizado de forma recorrente pela operacao.

---

## 2) Fases
## Fase 0 - Diagnostico e baseline (Semana 1)
Objetivo: entender o estado atual e fechar recorte tecnico.

Entregaveis:
1. Inventario do sistema atual (rotas, telas, dados, gaps).
2. Dicionario minimo de dados por entidade e evento.
3. Backlog da fase 1 e fase 2 priorizado.

Gate de aceite:
1. Documento de baseline aprovado.
2. Backlog de 4 semanas com responsaveis e estimativa.

## Fase 1 - Fundacao de dados e cadastro (Semanas 2-3)
Objetivo: garantir base confiavel para os fluxos de campo.

Entregaveis:
1. Estruturas e validacoes para Animal, Lote e EventoManejo.
2. Fluxos de cadastro, edicao e listagem com regras minimas.
3. Historico basico por animal.

Gate de aceite:
1. Cadastro sem inconsistencias criticas.
2. Historico acessivel por animal.

## Fase 2 - Operacao do bezerreiro (Semanas 4-5)
Objetivo: cobrir a rotina diaria do inicio do ciclo.

Entregaveis:
1. Eventos de nascimento, colostragem, aleitamento e pesagem.
2. Alertas de pendencia e fora de padrao.
3. Indicadores iniciais no painel.

Gate de aceite:
1. Rotina diaria registrada no sistema.
2. Alertas operacionais ativos e visiveis.

## Fase 3 - Transicao para leite (Semanas 6-7)
Objetivo: fechar o fluxo ate producao.

Entregaveis:
1. Mudanca de status produtivo.
2. Registro diario de producao de leite.
3. Consulta por animal e por lote.

Gate de aceite:
1. Producao diaria registrada e consultavel.
2. Resumo diario de producao publicado no painel.

## Fase 4 - Estabilizacao e governanca (Semana 8)
Objetivo: consolidar uso e reduzir risco operacional.

Entregaveis:
1. Ajustes de UX/performance dos fluxos criticos.
2. Revisao de perfis de acesso.
3. Checklist de operacao e suporte.

Gate de aceite:
1. Fluxo ponta a ponta executavel pelo usuario de campo.
2. Ritual semanal de acompanhamento em funcionamento.

---

## 3) Backlog priorizado
### 3.1 Backlog inicial (top 15)
| ID | Item | Valor | Esforco | Dependencia | Fase |
|---|---|---|---|---|---|
| BL-01 | Inventariar endpoints/telas atuais | Alto | Baixo | - | F0 |
| BL-02 | Definir dicionario de dados do ciclo | Alto | Medio | BL-01 | F0 |
| BL-03 | Modelar Animal com status produtivo | Alto | Medio | BL-02 | F1 |
| BL-04 | Modelar Lote e vinculo com animal | Alto | Medio | BL-03 | F1 |
| BL-05 | Criar cadastro/listagem/edicao de Animal | Alto | Medio | BL-03 | F1 |
| BL-06 | Criar cadastro/listagem/edicao de Lote | Medio | Baixo | BL-04 | F1 |
| BL-07 | Implementar historico por animal | Alto | Medio | BL-05 | F1 |
| BL-08 | Registrar evento de nascimento | Alto | Baixo | BL-05 | F2 |
| BL-09 | Registrar colostragem e aleitamento | Alto | Medio | BL-08 | F2 |
| BL-10 | Registrar pesagem periodica | Medio | Baixo | BL-08 | F2 |
| BL-11 | Alertas de pendencia/falha de registro | Alto | Medio | BL-09 | F2 |
| BL-12 | Mudanca de status produtivo | Alto | Baixo | BL-07 | F3 |
| BL-13 | Registro diario de leite por animal/lote | Alto | Medio | BL-12 | F3 |
| BL-14 | Painel diario (alertas + resumo) | Alto | Medio | BL-11, BL-13 | F3 |
| BL-15 | Perfis de acesso por funcao | Medio | Medio | BL-05 | F4 |

### 3.2 Definicao de pronto (DoD) por item
1. Regra de negocio aplicada e validada.
2. Registro persistido com auditoria minima (data e responsavel).
3. Teste de fluxo critico executado.
4. Publicado em ambiente de homologacao.

---

## 4) Prioridades
### 4.1 Classificacao de prioridade
1. `P0 (critico)`: bloqueia operacao ou compromete dado essencial.
2. `P1 (alto)`: nao bloqueia tudo, mas reduz valor do MVP.
3. `P2 (medio)`: importante para eficiencia e estabilidade.

### 4.2 Priorizacao por onda
Onda 1 (P0): BL-01, BL-02, BL-03, BL-05, BL-08, BL-09, BL-13, BL-14.
Onda 2 (P1): BL-04, BL-07, BL-11, BL-12.
Onda 3 (P2): BL-06, BL-10, BL-15.

### 4.3 Sequencia recomendada de execucao
1. Fechar baseline e dados obrigatorios (BL-01/BL-02).
2. Liberar cadastro confiavel (BL-03/BL-04/BL-05/BL-06).
3. Entregar rotina diaria do bezerreiro (BL-08/BL-09/BL-10/BL-11).
4. Fechar ciclo ate leite e painel (BL-12/BL-13/BL-14).
5. Estabilizar acesso e operacao (BL-15).

---

## 5) Cadencia e acompanhamento
### 5.1 Rito semanal (30 min)
1. Revisar indicadores da semana.
2. Fechar bloqueios dos itens P0.
3. Confirmar plano da semana seguinte.

### 5.2 Quadro minimo
1. A Fazer
2. Em andamento
3. Bloqueado
4. Concluido

### 5.3 KPIs de execucao
1. Lead time medio por item de backlog.
2. Percentual de P0 entregues na semana.
3. Percentual de eventos criticos registrados no prazo.

---

## 6) Proximos passos imediatos
1. Nomear responsaveis de produto, tecnico e operacao.
2. Executar fase 0 em 5 dias corridos.
3. Publicar sprint de 2 semanas com foco em P0 da onda 1.
4. Validar em campo a rotina de bezerreiro antes de avancar para novos modulos.
