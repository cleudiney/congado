# Projeto Congado — Planejamento de Retomada (do bezerro ao leite)

## 1) Objetivo
Retomar o projeto com um plano **executável**, partindo do estado atual do repositório até uma operação mínima em campo para o ciclo:
**bezerro → recria → lactação → leite**.

### Metas de negócio (90 dias)
- Ter rastreabilidade de ponta a ponta para os animais ativos.
- Reduzir falhas de manejo por falta de registro/alerta.
- Disponibilizar painel diário para tomada de decisão operacional.

---

## 2) Princípios de execução
1. **Entregar em fatias semanais** (vertical slice), sem big-bang.
2. **Dados obrigatórios mínimos** por evento para evitar “lixo de cadastro”.
3. **Prioridade para operação de campo** (fluxo curto, telas simples).
4. **Mensurar adoção** desde a primeira semana (não só funcionalidades).

---

## 3) Escopo do MVP
### 3.1 Incluído no MVP
1. **Cadastro base**
   - Animal
   - Lote
   - Responsável
2. **Bezerreiro**
   - Nascimento
   - Colostragem
   - Aleitamento diário
   - Pesagens
   - Alertas de pendência
3. **Transição produtiva**
   - Mudança de status do animal (bezerro/novilha/lactação)
4. **Leite**
   - Registro diário de produção por animal/lote
5. **Painel operacional**
   - Alertas do dia
   - Resumo de produção

### 3.2 Fora do MVP
- Predição por IA.
- Integrações avançadas com múltiplos dispositivos externos.
- Sincronização offline complexa com resolução avançada de conflito.

---

## 4) Plano por fases (com critério de aceite)

### Fase 0 — Diagnóstico e alinhamento (Semana 1)
**Objetivo:** fechar diagnóstico real do código e definir baseline.

**Entregáveis:**
- Inventário técnico do que já existe (rotas, telas, dados, limitações).
- Mapa de gaps para o fluxo “bezerro ao leite”.
- Definição de dados mínimos obrigatórios por entidade.

**Critério de aceite:**
- Documento de baseline aprovado.
- Backlog priorizado para 4 semanas seguintes.

### Fase 1 — Cadastro e dados estruturantes (Semanas 2–3)
**Objetivo:** garantir fundação de dados.

**Entregáveis:**
- Estrutura de dados para `Animal`, `Lote` e `EventoManejo`.
- Fluxo de cadastro/edição/listagem com validações mínimas.
- Histórico básico por animal.

**Critério de aceite:**
- Cadastro completo funcionando sem inconsistência crítica.
- Consulta de histórico por animal disponível.

### Fase 2 — Jornada do bezerro (Semanas 4–5)
**Objetivo:** operacionalizar manejo inicial.

**Entregáveis:**
- Registro de nascimento, colostro, aleitamento e pesagem.
- Alertas para eventos pendentes e fora do padrão.
- Indicadores de bezerreiro no painel.

**Critério de aceite:**
- Rotina diária do bezerreiro registrada no sistema.
- Alertas operacionais aparecendo no painel.

### Fase 3 — Jornada até leite (Semanas 6–7)
**Objetivo:** fechar transição para produção.

**Entregáveis:**
- Mudança de status produtivo do animal.
- Registro diário de produção de leite.
- Visualização por animal e lote.

**Critério de aceite:**
- Produção diária registrada e consultável.
- Painel com resumo diário de produção ativo.

### Fase 4 — Estabilização (Semana 8)
**Objetivo:** consolidar operação.

**Entregáveis:**
- Ajustes de UX/performance.
- Revisão de perfis de acesso.
- Checklist de operação e suporte.

**Critério de aceite:**
- Fluxo crítico executável ponta a ponta por usuário de campo.

---

## 5) Backlog priorizado (10 primeiros itens)
1. Inventariar endpoints e funcionalidades atuais.
2. Definir dicionário de dados do ciclo produtivo.
3. Implementar cadastro de animais com status produtivo.
4. Implementar cadastro de lotes e vínculo com animais.
5. Implementar eventos de nascimento e colostragem.
6. Implementar rotina de aleitamento/pesagem.
7. Implementar histórico consolidado por animal.
8. Implementar registro diário de produção de leite.
9. Implementar painel com alertas + resumo diário.
10. Implementar perfis de acesso por função.

---

## 6) Cronograma de 30/60/90 dias
### 0–30 dias
- Diagnóstico fechado.
- Fundação de dados pronta.
- Cadastro base em produção.

### 31–60 dias
- Jornada do bezerro operando.
- Alertas e indicadores iniciais ativos.

### 61–90 dias
- Transição para leite completa.
- Painel diário em uso recorrente.
- Processo estabilizado com checklist operacional.

---

## 7) Indicadores (KPIs)
### Produto/Operação
- % animais com cadastro completo.
- % eventos críticos registrados no prazo.
- Nº alertas pendentes por dia.

### Adoção
- Nº usuários ativos por semana.
- Nº registros operacionais por dia/equipe.

### Resultado
- Evolução da produção média diária por lote.
- Redução de falhas de manejo por ausência de registro.

---

## 8) Riscos e mitigação
- **Dados incompletos na origem** → validações obrigatórias + auditoria simples.
- **Baixa adesão da equipe** → fluxo curto, treinamento objetivo, feedback semanal.
- **Acoplamento do legado** → refatoração incremental por domínio sem reescrever tudo.

---

## 9) Governança semanal
- **Ritual:** reunião semanal de 30 min.
- **Entrada:** status dos 10 itens prioritários + bloqueios.
- **Saída:** plano fechado da semana seguinte com responsáveis e prazo.

### Quadro mínimo de acompanhamento
- A Fazer
- Em andamento
- Bloqueado
- Concluído

---

## 10) Próximos passos imediatos
1. Confirmar responsáveis (produto, técnico e operação).
2. Executar inventário técnico (fase 0).
3. Publicar backlog da Fase 1 em tarefas de 1–2 dias.
4. Iniciar implementação pelo fluxo de cadastro + eventos do bezerreiro.
