# Instruções para o Agente de IA

## Convenções de Commit

### Formato Padrão

Siga o padrão de Conventional Commits para todas as mensagens de commit:

```
<tipo>[escopo opcional]: <descrição>

[corpo opcional]

[rodapé(s) opcional(is)]
```

### Tipos de Commit

- **feat**: Uma nova funcionalidade
- **fix**: Correção de bug
- **docs**: Apenas mudanças na documentação
- **style**: Mudanças que não afetam o significado do código (espaços em branco, formatação, etc)
- **refactor**: Mudança de código que não corrige um bug nem adiciona uma funcionalidade
- **perf**: Mudança de código que melhora a performance
- **test**: Adição ou correção de testes
- **build**: Mudanças que afetam o sistema de build ou dependências externas
- **ci**: Mudanças nos arquivos e scripts de configuração de CI
- **chore**: Outras mudanças que não modificam arquivos src ou de teste
- **revert**: Reverte um commit anterior

### Regras de Escrita

1. **Descrição**:

   - Use o modo imperativo ("adiciona" não "adicionado" ou "adicionar")
   - Não capitalize a primeira letra
   - Não use ponto final
   - Máximo de 50 caracteres

2. **Corpo** (opcional):

   - Separe do título com uma linha em branco
   - Explique o "o quê" e "por quê" vs "como"
   - Máximo de 72 caracteres por linha

3. **Rodapé** (opcional):
   - Use para referenciar issues: `Refs: #123`
   - Use para breaking changes: `BREAKING CHANGE: descrição`

### Exemplos

```
feat(auth): adiciona autenticação com Google

Implementa OAuth 2.0 para login com contas Google.
Inclui botão de login e tratamento de callback.

Refs: #45
```

```
fix(api): corrige erro ao buscar dados do usuário

O endpoint estava retornando 500 quando o usuário não tinha avatar.
Agora retorna null para avatar ausente.
```

```
docs: atualiza README com instruções de instalação
```

```
refactor(components): reorganiza estrutura de pastas

Move componentes compartilhados para src/components/shared
para melhor organização e reutilização.
```

### Escopos Comuns do Projeto

- `auth`: Autenticação e autorização
- `api`: Chamadas e integrações com API
- `ui`: Componentes de interface
- `config`: Arquivos de configuração
- `db`: Database e modelos de dados
- `types`: Definições de tipos TypeScript

---

## Próximas Seções (A Implementar)

- [ ] Padrões de código
- [ ] Estrutura de arquivos
- [ ] Guia de nomenclatura
- [ ] Práticas de desenvolvimento
