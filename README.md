# Teste Técnico — Painel de Gestão de Condomínios

Este repositório contém o enunciado de um teste técnico voltado ao Processo Seletivo da Euro Condomínios. O objetivo é construir um painel de gestão de condomínios utilizando dados de uma API externa.

**Stack obrigatória:** React + Node.js com TypeScript.

**Prazo de entrega:** 28/05 às 23:59

---

## Contexto

Os dados utilizados neste teste vêm da API pública do [DataUSA](https://datausa.io/). Cada registro representa informações demográficas dos Estados Unidos, mas devem ser interpretados no contexto de **gestão de condomínios**:

| Campo da API externa | Conceito no sistema         |
| -------------------- | --------------------------- |
| `State ID`           | Identificador do condomínio |
| `State`              | Nome do condomínio          |
| `Population`         | Número de moradores         |

**URL da API:**

```
https://api.datausa.io/tesseract/data.jsonrecords?cube=acs_yg_total_population_5&drilldowns=State,Year&measures=Population&include=Year:2023&limit=100,0
```

**Exemplo de resposta:**

```json
{
  "annotations": {
    "subtopic": "Demographics",
    "dataset_link": "http://www.census.gov/programs-surveys/acs/",
    "table_id": "B01003",
    "dataset_name": "ACS 5-year Estimate",
    "topic": "Diversity",
    "source_name": "Census Bureau",
    "source_description": "The American Community Survey (ACS) is conducted by the US Census and sent to a portion of the population every year."
  },
  "page": {
    "limit": 0,
    "offset": 0,
    "total": 52
  },
  "columns": ["State ID", "State", "Year", "Population"],
  "data": [
    {
      "State ID": "04000US01",
      "State": "Alabama",
      "Year": 2023,
      "Population": 5054253
    },
    {
      "State ID": "04000US02",
      "State": "Alaska",
      "Year": 2023,
      "Population": 733971
    },
    {
      "State ID": "04000US04",
      "State": "Arizona",
      "Year": 2023,
      "Population": 7268175
    }
  ]
}
```

---

## Objetivo

Desenvolver um **Painel de Gestão de Condomínios** completo, com backend e frontend integrados.

### Backend

1. Consumir a API externa no servidor.
2. Transformar cada registro para o modelo de condomínio com os campos `id`, `name` e `residents`.
3. Expor o endpoint `GET /api/condominiums` retornando a lista completa de condomínios.
4. Tratar falhas da API externa com resposta HTTP adequada.

### Frontend

1. Exibir um painel com a listagem de todos os condomínios, mostrando nome e quantidade de moradores.
2. Mostrar um resumo no topo com o total de condomínios e o total de moradores.
3. Permitir busca por nome do condomínio com filtro em tempo real.
4. Permitir ordenar a lista por nome ou por número de moradores, em ordem crescente ou decrescente.
5. Exibir estados visuais de carregamento e erro.
6. Classificar cada condomínio por porte com base no número de moradores:
   - **Pequeno:** até 2.000.000
   - **Médio:** de 2.000.001 a 5.000.000
   - **Grande:** acima de 5.000.000

---

## Critérios de aceite

- [ ] Backend consome a API externa e expõe `/api/condominiums`
- [ ] Frontend lista condomínios com nome e moradores
- [ ] Resumo exibe totais corretos
- [ ] Busca filtra por nome
- [ ] Ordenação funciona nos dois critérios
- [ ] Loading e erro são exibidos ao usuário
- [ ] Classificação por porte (Pequeno/Médio/Grande) visível na listagem

---

## Stack e estrutura

O candidato deve desenvolver a solução utilizando:

- **Frontend:** React com TypeScript
- **Backend:** Node.js com TypeScript

A organização do projeto (pastas, ferramentas de build, gerenciador de pacotes, etc.) fica a critério do candidato. Inclua na entrega instruções claras de como instalar dependências e executar o backend e o frontend localmente.

---

## Entrega

Envie o código funcional junto com uma breve descrição do que foi implementado e instruções de execução do projeto. Siga as instruções de entrega fornecidas pelo time de recrutamento (repositório, branch, pull request ou outro meio indicado).

---

## O que será avaliado

- Funcionamento dos requisitos descritos
- Organização do código
- Tratamento de erros
- Clareza da interface
- Uso adequado de TypeScript

---

## Observações

- Não há projeto base fornecido. O candidato deve criar a aplicação do zero respeitando a stack indicada.
- Não é necessário polimento visual avançado, mas a interface deve ser legível e funcional.
- Não é necessário implementar banco de dados, autenticação, testes automatizados, paginação, página de detalhe individual ou deploy.
