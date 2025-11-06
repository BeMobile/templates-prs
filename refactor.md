# ♻️ Refactor

## 📋 Descrição

### O que está sendo refatorado?

Descreva qual parte do código (módulo, componente, serviço).

### Por que é necessário?

- [ ] Melhorar legibilidade/manutenibilidade
- [ ] Reduzir complexidade/débito técnico
- [ ] Melhorar performance
- [ ] Preparar para novas features
- [ ] Seguir padrões/boas práticas
- [ ] Remover duplicação
- [ ] Outro: \***\*\_\_\_\*\***

### Problema atual (antes)

- Código difícil de entender
- Duplicação
- Alto acoplamento
- Violação de princípios

## 🔄 Tipo de Refactor

- [ ] Renomeação
- [ ] Extração de métodos/funções
- [ ] Reorganização de estrutura
- [ ] Mudança de arquitetura/padrão
- [ ] Simplificação de lógica
- [ ] Remoção de código morto
- [ ] Melhoria de tipagem
- [ ] Outro: \***\*\_\_\_\*\***

## ⚠️ Garantia de Comportamento

**⚠️ CRÍTICO:** Este refactor NÃO deve mudar comportamento.

### Funcionalidades afetadas

- Funcionalidade A
- Funcionalidade B
- Integração C

### Como garantir que nada quebrou?

- [ ] Todos os testes existentes passando
- [ ] Testes de integração validados
- [ ] Testado manualmente
- [ ] Testes de regressão

## 🔗 Impacto

### Sistemas afetados

- [ ] Frontend
- [ ] Backend
- [ ] Banco de dados
- [ ] APIs

### Mudanças em contratos

- [ ] Nenhuma mudança em contratos públicos
- [ ] Mudanças internas apenas
- [ ] Mudanças em interfaces (⚠️ descreva)

### ⚠️ Evidências de Integração (OBRIGATÓRIO)

Comprove que as integrações continuam funcionando:

- **Backend:** Print de requests/responses funcionando
- **Frontend:** Print das funcionalidades intactas
- **Logs:** Mostrando comportamento correto
- **Testes:** Print dos testes passando

```
Cole prints, responses ou logs
```

## 📊 Melhorias

**Benefícios:**

- [ ] Redução de complexidade
- [ ] Melhor separação de responsabilidades
- [ ] Código mais testável
- [ ] Melhor tipagem
- [ ] Menos acoplamento

## 📈 Performance

- [ ] Mantida
- [ ] Melhorada
- [ ] Pode ter sido impactada (justifique)

## ✅ Breaking Changes

- [ ] Nenhuma
- [ ] Internas (não afeta APIs públicas)
- [ ] Externas (⚠️ requer atenção)

**Se houver:**

- O que quebra
- Como migrar

## ✅ Checklist

### Código

- [ ] Refactor testado localmente
- [ ] Código mais limpo e legível
- [ ] Complexidade reduzida
- [ ] Padrões aplicados
- [ ] Sem código morto

### Testes

- [ ] Todos os testes existentes passando
- [ ] Cobertura mantida ou melhorada
- [ ] Testes de integração validados
- [ ] Testes de regressão realizados

### Funcionalidade

- [ ] **Comportamento exatamente igual ao anterior**
- [ ] Nenhuma funcionalidade quebrada
- [ ] Integrações funcionando
- [ ] **Evidências de integração anexadas (prints/logs)**

### Performance e Docs

- [ ] Performance mantida ou melhorada
- [ ] README atualizado (se necessário)
- [ ] Documentação de arquitetura atualizada
