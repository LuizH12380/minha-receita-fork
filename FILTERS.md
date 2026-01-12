# Filtros Disponíveis na API

Esta API expandida oferece filtros robustos para busca de empresas brasileiras.

## Filtros Principais (Query Parameters)

### Localização
- **`uf`** - Sigla do estado (ex: `SP`, `RJ`, `MG`)
  - Múltiplos: `?uf=SP&uf=RJ` ou `?uf=SP,RJ`
- **`municipio`** - Código IBGE ou SIAFI do município
  - Exemplo: `?municipio=3550308` (São Paulo)

### Atividade Econômica
- **`cnae`** - Código CNAE (busca tanto fiscal quanto secundários)
  - Exemplo: `?cnae=6201501`
- **`cnae_fiscal`** - Código CNAE fiscal principal apenas
  - Exemplo: `?cnae_fiscal=6201501`

### Características da Empresa
- **`natureza_juridica`** - Código da natureza jurídica
  - Exemplo: `?natureza_juridica=2062` (Sociedade Empresária Limitada)
- **`situacao_cadastral`** - Situação cadastral
  - `1` = Nula
  - `2` = Ativa
  - `3` = Suspensa
  - `4` = Inapta
  - `8` = Baixada
  - Exemplo: `?situacao_cadastral=2` (apenas ativas)
- **`porte`** - Porte da empresa
  - `1` = Micro Empresa
  - `3` = Empresa de Pequeno Porte
  - `5` = Demais
  - Exemplo: `?porte=1,3` (micro e pequeno porte)
- **`matriz_filial`** - Tipo de estabelecimento
  - `1` = Matriz
  - `2` = Filial
  - Exemplo: `?matriz_filial=1` (apenas matrizes)

### Regime Tributário
- **`simples`** - Optante pelo Simples Nacional
  - `true` ou `1` = Sim
  - `false` ou `0` = Não
  - Exemplo: `?simples=true`
- **`mei`** - Optante pelo MEI
  - `true` ou `1` = Sim
  - `false` ou `0` = Não
  - Exemplo: `?mei=true`

### Quadro Societário
- **`cnpf`** - CPF ou CNPJ de sócio
  - CPF: usar formato `***456789**` (mascarado)
  - CNPJ: usar apenas números
  - Exemplo: `?cnpf=***456789**&uf=SP` (recomendado combinar com UF)

### Paginação
- **`limit`** - Número de resultados por página (máximo: 1024, padrão: 256)
  - Exemplo: `?limit=100`
- **`cursor`** - Cursor para próxima página (retornado na resposta)
  - Exemplo: `?cursor=12345`

## Exemplos de Uso

### Empresas ativas de TI em São Paulo
```
GET /?cnae=6201501&uf=SP&situacao_cadastral=2
```

### Micro e pequenas empresas optantes pelo Simples em Minas Gerais
```
GET /?porte=1,3&simples=true&uf=MG
```

### Matrizes ativas de consultoria no Rio de Janeiro
```
GET /?cnae=7020400&matriz_filial=1&situacao_cadastral=2&uf=RJ&limit=500
```

### MEIs ativos em Brasília
```
GET /?mei=true&situacao_cadastral=2&municipio=5300108
```

## Resposta

```json
{
  "data": [
    {
      "cnpj": "12345678000199",
      "razao_social": "EMPRESA EXEMPLO LTDA",
      "situacao_cadastral": 2,
      "porte": 3,
      ...
    }
  ],
  "cursor": "54321"
}
```

## Dicas de Performance

1. **Sempre combine filtros** - Buscas muito amplas podem causar timeout
2. **Use UF quando possível** - Reduz drasticamente o escopo da busca
3. **Limite razoável** - Valores menores (100-500) tendem a responder mais rápido
4. **CNPF + UF** - Busca por sócio isolada pode falhar; sempre adicione UF

## Códigos de Referência

### Situação Cadastral
- `2` - **ATIVA** (mais comum para buscas)
- `1` - NULA
- `3` - SUSPENSA
- `4` - INAPTA
- `8` - BAIXADA

### Porte
- `1` - **MICRO EMPRESA**
- `3` - **EMPRESA DE PEQUENO PORTE**
- `5` - DEMAIS

### Matriz/Filial
- `1` - **MATRIZ**
- `2` - **FILIAL**
