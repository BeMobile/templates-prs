# 🚨 Hotfix

## ⚠️ Severidade e Urgência

**Nível:**

- [ ] Crítico - Sistema fora do ar
- [ ] Alto - Funcionalidade principal quebrada
- [ ] Médio - Funcionalidade secundária afetada

## 🔥 Problema

### O que está quebrado?

- Descrição clara do bug
- Quando foi identificado
- Como foi descoberto

### Impacto

- **Usuários afetados:** (quantidade/%)
- **Funcionalidades impactadas:**
- **Desde quando:**

### Causa Raiz

Explique tecnicamente o que causou o problema.

### Evidências do Problema

```
Cole logs de erro, screenshots, métricas afetadas
```

## ✅ Solução

### O que foi feito?

Descreva a correção e por que resolve o problema.

### Arquivos alterados principais

- `arquivo.ts:linha` - mudança

### ⚠️ Evidências da Correção (OBRIGATÓRIO)

Comprove que a correção funciona:

- **Backend:** Print de request/response funcionando
- **Frontend:** Print da funcionalidade corrigida
- **Logs:** Mostrando comportamento correto
- **Banco de dados:** Estado dos dados corrigido

```
Cole prints, responses ou logs da correção
```

## 🔗 Impacto da Correção

### Sistemas afetados

- [ ] Frontend
- [ ] Backend
- [ ] Banco de dados
- [ ] Cache/Redis
- [ ] APIs externas

### Efeitos colaterais

- [ ] Pode afetar outras funcionalidades
- [ ] Requer restart de serviços
- [ ] Requer limpeza de cache
- [ ] Requer migration/script

**Se sim, detalhe:**

## ✅ Checklist

### Validação

- [ ] Causa raiz identificada e documentada
- [ ] Correção testada localmente
- [ ] Testes de regressão realizados
- [ ] **Evidências de correção anexadas (prints/logs)**
- [ ] Testado em ambiente similar a produção

## 📝 Prevenção

**Por que não foi detectado?**

- [ ] Falta de teste
- [ ] Falta de monitoramento
- [ ] Caso extremo não considerado

**Ações preventivas:**

- [ ] Adicionar testes
- [ ] Adicionar monitoramento/alertas
- [ ] Melhorar validações

**⚠️ Requer aprovação urgente para deploy**
