> _We write the management artifacts in brazilian portuguese language. If you want a feedback about this artifact, feel free to ask! We'll take an effort to bring an abstract to you ;)_

# EqLibra - Sistema de Gerenciamento Financeiro

# Regras de Negócio

## RN01: Caractere especial de Exibição

O campo senha, ao ser digitado qualquer informação, não deve aparecer o que foi digitado, mas sim “*” no lugar dos caracteres informados.

## RN02: O usuário não pode alterar seu nome de usuário

O campo “Nome do Usuário” deve aparecer na tela de dados pessoais, mas não deve ser passível de alterações em hipótese alguma.

## RN03: Campos que podem ser alterados pelo usuário

| Campo | Formato | Exceção no Formato | Espaço  Reservado |
|-------|---------|------------|-------------------|
| Nome | Livre | Números e Caracteres Especiais | 50 Caracteres |
| Sobrenome | Livre | Números e Caracteres Especiais | 150 Caracteres |
| E-mail | xxxx@xxx.xxx(.br) | - | 150 Caracteres |
| Senha | Livre | - | 12 Caracteres |
| Confirmação de Senha | Livre | - | 11 Caracteres |
| CPF | xxx.xxx.xxx-xx | Letras e Caracteres Especiais | 11 Caracteres |
| Órgão Expedidor | XX | Números e Caracteres Especiais | 3 Caracteres (Com Opções) |
| RG | Livre | Letras e Caracteres Especiais | 15 Caracteres |
| Profissão | Livre | Caracteres Especiais | 50 Caracteres |
| Organização de Trabalho | Livre | Caracteres Especiais | 150 Caracteres |

## RN04: Campos a serem preenchidos pelo usuário durante o cadastro

| Campo | Formato | Exceção no Formato | Espaço  Reservado | Obrigatoriedade |
|-------|---------|------------|----------------|--------------|
| Nome | Livre | Números e Caracteres Especiais | 50 Caracteres | Sim |
| Sobrenome | Livre | Números e Caracteres Especiais | 150 Caracteres | Sim |
| Nome do Usuário | Livre | - | 20 Caracteres | Sim |
| E-mail | xxxx@xxx.xxx(.br) | - | 150 Caracteres | Sim |
| Senha | Livre | - | 12 Caracteres | Sim |
| Confirmação de Senha | Livre | - | 11 Caracteres | Sim |
| CPF | xxx.xxx.xxx-xx | Letras e Caracteres Especiais | 11 Caracteres | Não |
| Órgão Expedidor | XX | Números e Caracteres Especiais | 3 Caracteres (Com Opções) | Não |
| RG | Livre | Letras e Caracteres Especiais | 15 Caracteres | Não |
| Profissão | Livre | Caracteres Especiais | 50 Caracteres | Não |
| Organização de Trabalho | Livre | Caracteres Especiais | 150 Caracteres | Não |

## RN05: Campos a serem preenchidos pelo usuário durante o registro de Receitas

| Campo | Formato | Exceção no Formato | Espaço  Reservado | Obrigatoriedade |
|-------|---------|------------|-------------------|-----------------|
| Nome do Fornecedor | Livre | Números e Caracteres Especiais | 50 Caracteres | Sim |
| CPF / CNPJ | xxx.xxx.xxx-xx ou xx.xxx.xxx/xxx-xx | Letras e Caracteres Especiais | 11 Caracteres ou 14 Caracteres | Não |
| UF | XX | Números e Caracteres Especiais | 2 Caracteres (Com Opções) | Não |
| Forma de Pagamento | Opções | Números e Caracteres Especiais | 20 Caracteres | Sim |
| Descrição | Livre | - | 150 Caracteres | Não |
| Valor | R$ xxx,xx | Letras e Caracteres Especiais | 20 Caracteres | Sim
| Telefone | (xx) xxxx-xxxx | Letras e Caracteres Especiais | 10 Caracteres | Não
| Receita Paga | Checkbox | Check | 1 Caractere | Não

## RN06: Campos a serem preenchidos pelo usuário durante o registro de Despesas

| Campo | Formato | Exceção no Formato | Espaço  Reservado | Obrigatoriedade |
|-------|---------|------------|-------------------|-----------------|
| Nome do Fornecedor | Livre | Números e Caracteres Especiais | 50 Caracteres | Sim |
| CPF / CNPJ | xxx.xxx.xxx-xx ou xx.xxx.xxx/xxx-xx | Letras e Caracteres Especiais | 11 Caracteres ou 14 Caracteres | Não |
| UF | XX | Números e Caracteres Especiais | 2 Caracteres (Com Opções) | Não |
| Forma de Pagamento | Opções | Números e Caracteres Especiais | 20 Caracteres | Sim |
| Descrição | Livre | - | 150 Caracteres | Não |
| Valor | R$ xxx,xx | Letras e Caracteres Especiais | 20 Caracteres | Sim |
| Telefone | (xx) xxxx-xxxx | Letras e Caracteres Especiais | 10 Caracteres | Não |
| Despesa Paga | Checkbox | Check | 1 Caractere | Não |

## RN07: Campos a serem preenchidos pelo usuário durante a consulta de Receitas e Despesas

| Campo | Formato | Exceção no Formato | Espaço  Reservado | Obrigatoriedade |
|-------|---------|------------|-------------------|-----------------|
| Nome do Fornecedor | Livre | Números e Caracteres Especiais | 50 Caracteres | Não |
| CPF / CNPJ | xxx.xxx.xxx-xx ou xx.xxx.xxx/xxx-xx | Letras e Caracteres Especiais | 11 Caracteres ou 14 Caracteres | Não |
| UF | XX | Números e Caracteres Especiais | 2 Caracteres (Com Opções) | Não |
| Forma de Pagamento | Opções | Números e Caracteres Especiais | 20 Caracteres | Não |
| Valor | R$ xxx,xx | Letras e Caracteres Especiais | 20 Caracteres | Não |
| Receita Paga | Checkbox | Check | 1 Caractere | Não |

* Nenhum campo é obrigatório a ser preenchido, no entanto, pelo menos um deve estar preenchido para efetuar uma busca

## RN08: Campos a serem preenchidos pelo usuário durante a consulta de Contatos

| Campo | Formato | Exceção no Formato | Espaço  Reservado | Obrigatoriedade |
|-------|---------|------------|-------------------|-----------------|
| Nome | Livre | Números e Caracteres Especiais | 50 Caracteres | Não |
| Sobrenome | Livre | Números e Caracteres Especiais | 150 Caracteres | Não |
| Telefone | (xx)xxxx-xxxx | Letras e Caracteres Especiais | 10 Caracteres | Não |
| E-mail | xxxx@xxx.xxx(.br) | - | 150 Caracteres | Não |
| Grupo | Opção | - | 20 Caracteres | Não |

* Nenhum campo é obrigatório a ser preenchido, no entanto, pelo menos um deve estar preenchido para efetuar uma busca

## RN09: Campos a serem preenchidos pelo usuário durante a consulta de Contatos

| Campo | Formato | Exceção no Formato | Espaço  Reservado | Obrigatoriedade |
|-------|---------|------------|-------------------|-----------------|
| Débito | Livre | - | 20 Caracteres | Não |
| Contato Relacionado | Opção | - | 50 Caracteres | Não |

* Nenhum campo é obrigatório a ser preenchido, no entanto, pelo menos um deve estar preenchido para efetuar uma busca

## RN10: Campos a serem preenchidos pelo administrador durante o cadastro

| Campo | Formato | Exceção no Formato | Espaço  Reservado | Obrigatoriedade |
|-------|---------|------------|----------------|--------------|
| Nome | Livre | Números e Caracteres Especiais | 50 Caracteres | Sim |
| Sobrenome | Livre | Números e Caracteres Especiais | 150 Caracteres | Não |
| Nome do Usuário | Livre | - | 20 Caracteres | Sim |
| E-mail | xxxx@xxx.xxx(.br) | - | 150 Caracteres | Sim |
| Senha | Livre | - | 12 Caracteres | Sim |
| Confirmação de Senha | Livre | - | 11 Caracteres | Sim |
| CPF | xxx.xxx.xxx-xx | Letras e Caracteres Especiais | 11 Caracteres | Não |
| Órgão Expedidor | XX | Números e Caracteres Especiais | 3 Caracteres (Com Opções) | Não |
| RG | Livre | Letras e Caracteres Especiais | 15 Caracteres | Não |
| Profissão | Livre | Caracteres Especiais | 50 Caracteres | Não |
| Organização de Trabalho | Livre | Caracteres Especiais | 150 Caracteres | Não |

## RN11: Campos no qual o administrador tem visibilidade e pode alterar

| Campo | Formato | Exceção no Formato | Espaço  Reservado | Alterável |
|-------|---------|------------|----------------|--------------|
| Nome | Livre | Números e Caracteres Especiais | 50 Caracteres | Não |
| Sobrenome | Livre | Números e Caracteres Especiais | 150 Caracteres | Não |
| Nome do Usuário | Livre | - | 20 Caracteres | Sim |
| E-mail | xxxx@xxx.xxx(.br) | - | 150 Caracteres | Sim |
| Senha | Livre | - | 12 Caracteres | Sim |

## RN12: Necessários para exclusão de um usuário

| Campo | Formato | Exceção no Formato | Espaço  Reservado | Obrigatório |
|-------|---------|------------|----------------|--------------|
| Nome do Usuário | Livre | - | 20 Caracteres | Sim |