# Fase 10 — Dashboard

> **Objetivo:** criar o dashboard financeiro: saldo, total de receitas, total de despesas, quantidade de lançamentos, gastos por categoria e últimos lançamentos, com filtro por período.

---

## Objetivo

O dashboard é a tela principal do sistema: o usuário abre a aplicação e vê, de uma vez, sua situação financeira. Nesta fase implementamos o **endpoint de resumo** no Back-end (com consultas de agregação) e a **tela** no Front-end (cards, barras de gastos por categoria e últimos lançamentos), com **filtro por período**.

## O que vamos aprender

- O que são consultas de **agregação** (`SUM`, `COUNT`, `GROUP BY`) no JPA/JPQL;
- Como criar um **endpoint de resumo** com DTOs próprios do dashboard;
- Como montar a tela com **cards**, **barras CSS** (sem biblioteca de gráficos) e **tabela**;
- Como fazer **filtro por período** (mês atual, mês anterior, todo o período) no Front-end;
- Como lidar com **estado de carregamento** e erro na página inicial.

## Pré-requisitos

- Fase 9 concluída (isolamento de dados por usuário);
- Dados de exemplo no banco (Fase 3) para testar.

## Conceitos

### Saldo, receitas e despesas

Como definido na Fase 1 (RN10/RN11):

```text
SALDO = Σ(RECEITAS) − Σ(DESPESAS)
```

Nada disso é armazenado — é **calculado** na hora da consulta (a fonte da verdade é a tabela `lancamento`).

### Consultas de agregação

O SQL possui funções que resumem dados:

- `SUM(valor)` → soma;
- `COUNT(*)` → conta linhas;
- `GROUP BY` → agrupa por um campo (ex.: soma por categoria).

No JPA escrevemos isso com **JPQL**, que é parecido com SQL mas usa **nomes das entidades/atributos** em vez de tabelas/colunas:

```java
@Query("SELECT COALESCE(SUM(l.valor), 0) FROM Lancamento l WHERE l.usuario.id = :usuarioId AND l.tipo = :tipo")
BigDecimal sumTotal(Long usuarioId, TipoLancamento tipo);
```

- `l.usuario.id` → caminha pelo relacionamento N:1 (equivale ao `JOIN usuario`);
- `COALESCE(SUM(...), 0)` → se não houver linhas, retorna `0` em vez de `null`.

### Consultas por período

Filtramos por data com `BETWEEN`:

```java
AND l.data BETWEEN :inicio AND :fim
```

O Front-end calcula o intervalo (mês atual, mês anterior...) e envia `inicio` e `fim` como query params.

### Gráficos com CSS (sem biblioteca)

Para o MVP usamos **barras com CSS**: cada categoria vira uma faixa cuja largura é proporcional ao maior gasto. Sem bibliotecas extras — menos dependência, mais aprendizado. (O `recharts` é uma excelente opção futura para gráficos de pizza/linha.)

---

## Estrutura

Arquivos **Back-end**:

```text
backend/src/main/java/com/financeiro/
├── dto/CategoriaTotalDTO.java             ← novo (record)
├── dto/DashboardDTO.java                  ← novo (record)
├── repository/LancamentoRepository.java   ← modificado (agregações)
├── service/DashboardService.java          ← novo
└── controller/DashboardController.java    ← novo
```

Arquivos **Front-end**:

```text
frontend/src/
├── types/dashboard.ts                     ← novo
├── services/dashboardService.ts           ← novo
├── utils/periodo.ts                       ← novo
├── hooks/useDashboard.ts                  ← novo
├── app/(app)/page.tsx                     ← reescrito (Dashboard completo)
└── styles/global.css                      ← modificado (barras)
```

## Passo a passo

### Passo 1 — Criar os DTOs do dashboard

**`dto/CategoriaTotalDTO.java`**:

```java
package com.financeiro.dto;

import java.math.BigDecimal;

public record CategoriaTotalDTO(String nome, BigDecimal total) {}
```

**`dto/DashboardDTO.java`**:

```java
package com.financeiro.dto;

import java.math.BigDecimal;
import java.util.List;

public record DashboardDTO(
        BigDecimal saldo,
        BigDecimal totalReceitas,
        BigDecimal totalDespesas,
        long quantidadeLancamentos,
        List<CategoriaTotalDTO> gastosPorCategoria,
        List<LancamentoDTO> ultimosLancamentos
) {}
```

### Passo 2 — Adicionar as consultas de agregação no repository

Atualize **`repository/LancamentoRepository.java`**:

```java
package com.financeiro.repository;

import com.financeiro.entity.Lancamento;
import com.financeiro.entity.TipoLancamento;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;

import java.math.BigDecimal;
import java.time.LocalDate;
import java.util.List;
import java.util.Optional;

public interface LancamentoRepository extends JpaRepository<Lancamento, Long> {

    List<Lancamento> findByUsuarioIdOrderByDataDesc(Long usuarioId);

    Optional<Lancamento> findByIdAndUsuarioId(Long id, Long usuarioId);

    long countByUsuarioId(Long usuarioId);

    List<Lancamento> findTop5ByUsuarioIdOrderByDataDesc(Long usuarioId);

    @Query("""
           SELECT COALESCE(SUM(l.valor), 0)
           FROM Lancamento l
           WHERE l.usuario.id = :usuarioId
             AND l.tipo = :tipo
             AND l.data BETWEEN :inicio AND :fim
           """)
    BigDecimal sumByUsuarioAndTipo(@Param("usuarioId") Long usuarioId,
                                   @Param("tipo") TipoLancamento tipo,
                                   @Param("inicio") LocalDate inicio,
                                   @Param("fim") LocalDate fim);

    @Query("""
           SELECT c.nome, COALESCE(SUM(l.valor), 0)
           FROM Lancamento l
           JOIN l.categoria c
           WHERE l.usuario.id = :usuarioId
             AND l.tipo = :tipo
             AND l.data BETWEEN :inicio AND :fim
           GROUP BY c.nome
           ORDER BY SUM(l.valor) DESC
           """)
    List<Object[]> sumPorCategoria(@Param("usuarioId") Long usuarioId,
                                   @Param("tipo") TipoLancamento tipo,
                                   @Param("inicio") LocalDate inicio,
                                   @Param("fim") LocalDate fim);
}
```

- `countByUsuarioId` → quantidade de lançamentos do usuário;
- `findTop5ByUsuarioIdOrderByDataDesc` → os 5 lançamentos mais recentes;
- `sumByUsuarioAndTipo` → soma por tipo (`RECEITA` ou `DESPESA`) no período;
- `sumPorCategoria` → agrupa a soma por categoria (retorna `List<Object[]>`, onde cada linha é `[nome, total]`).

> **JPQL vs SQL:** em JPQL, `l.usuario.id` atravessa o relacionamento (igual a um `JOIN usuario`), e `JOIN l.categoria c` é a forma de "entrar" na categoria.

### Passo 3 — Criar o DashboardService

**`service/DashboardService.java`**:

```java
package com.financeiro.service;

import com.financeiro.dto.CategoriaTotalDTO;
import com.financeiro.dto.DashboardDTO;
import com.financeiro.dto.LancamentoDTO;
import com.financeiro.entity.TipoLancamento;
import com.financeiro.exception.RegraDeNegocioException;
import com.financeiro.repository.LancamentoRepository;
import org.springframework.stereotype.Service;

import java.math.BigDecimal;
import java.time.LocalDate;
import java.util.List;

@Service
public class DashboardService {

    private final LancamentoRepository repository;

    public DashboardService(LancamentoRepository repository) {
        this.repository = repository;
    }

    public DashboardDTO resumo(Long usuarioId, LocalDate inicio, LocalDate fim) {
        if (inicio != null && fim != null && inicio.isAfter(fim)) {
            throw new RegraDeNegocioException("A data inicial não pode ser maior que a final");
        }

        LocalDate dataInicio = inicio != null ? inicio : LocalDate.of(1900, 1, 1);
        LocalDate dataFim = fim != null ? fim : LocalDate.of(2100, 12, 31);

        BigDecimal receitas = repository.sumByUsuarioAndTipo(usuarioId, TipoLancamento.RECEITA, dataInicio, dataFim);
        BigDecimal despesas = repository.sumByUsuarioAndTipo(usuarioId, TipoLancamento.DESPESA, dataInicio, dataFim);
        BigDecimal saldo = receitas.subtract(despesas);

        long quantidade = repository.countByUsuarioId(usuarioId);

        List<CategoriaTotalDTO> gastosPorCategoria = repository
                .sumPorCategoria(usuarioId, TipoLancamento.DESPESA, dataInicio, dataFim)
                .stream()
                .map(linha -> new CategoriaTotalDTO((String) linha[0], (BigDecimal) linha[1]))
                .toList();

        List<LancamentoDTO> ultimos = repository.findTop5ByUsuarioIdOrderByDataDesc(usuarioId)
                .stream()
                .map(LancamentoDTO::fromEntity)
                .toList();

        return new DashboardDTO(saldo, receitas, despesas, quantidade, gastosPorCategoria, ultimos);
    }
}
```

- Sem período informado, usamos um intervalo "grande" (1900–2100) para somar **tudo**;
- A regra de negócio (saldo = receitas − despesas) vive aqui, no Service;
- A quantidade é sempre **total** (não depende do período) — comportamento do MVP.

### Passo 4 — Criar o DashboardController

**`controller/DashboardController.java`**:

```java
package com.financeiro.controller;

import com.financeiro.dto.DashboardDTO;
import com.financeiro.entity.Usuario;
import com.financeiro.security.SecurityUtils;
import com.financeiro.service.DashboardService;
import org.springframework.format.annotation.DateTimeFormat;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.time.LocalDate;

@RestController
@RequestMapping("/api/dashboard")
public class DashboardController {

    private final DashboardService service;

    public DashboardController(DashboardService service) {
        this.service = service;
    }

    @GetMapping("/resumo")
    public ResponseEntity<DashboardDTO> resumo(
            @RequestParam(required = false)
            @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate inicio,

            @RequestParam(required = false)
            @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate fim) {

        Usuario usuario = SecurityUtils.getUsuarioAutenticado();
        return ResponseEntity.ok(service.resumo(usuario.getId(), inicio, fim));
    }
}
```

Exemplo de uso:

```text
GET /api/dashboard/resumo?inicio=2026-01-01&fim=2026-01-31
```

O `@DateTimeFormat` informa ao Spring que as datas vêm no padrão ISO (`yyyy-MM-dd`).

### Passo 5 — Front-end: tipos e service

**`frontend/src/types/dashboard.ts`**:

```ts
import type { Lancamento } from './lancamento';

export interface CategoriaTotal {
  nome: string;
  total: number;
}

export interface Dashboard {
  saldo: number;
  totalReceitas: number;
  totalDespesas: number;
  quantidadeLancamentos: number;
  gastosPorCategoria: CategoriaTotal[];
  ultimosLancamentos: Lancamento[];
}
```

**`frontend/src/services/dashboardService.ts`**:

```ts
import api from './api';
import type { Dashboard } from '../types/dashboard';

export const dashboardService = {
  async buscarResumo(inicio?: string, fim?: string): Promise<Dashboard> {
    const params = new URLSearchParams();
    if (inicio) params.set('inicio', inicio);
    if (fim) params.set('fim', fim);
    const { data } = await api.get<Dashboard>('/dashboard/resumo', { params });
    return data;
  }
};
```

### Passo 6 — Front-end: utilidade de período

**`frontend/src/utils/periodo.ts`**:

```ts
export type Periodo = 'mes-atual' | 'mes-anterior' | 'todo';

function toISO(date: Date): string {
  return date.toISOString().slice(0, 10);
}

export function calcularPeriodo(periodo: Periodo): { inicio?: string; fim?: string } {
  const hoje = new Date();

  if (periodo === 'mes-atual') {
    const inicio = new Date(hoje.getFullYear(), hoje.getMonth(), 1);
    return { inicio: toISO(inicio), fim: toISO(hoje) };
  }

  if (periodo === 'mes-anterior') {
    const inicio = new Date(hoje.getFullYear(), hoje.getMonth() - 1, 1);
    const fim = new Date(hoje.getFullYear(), hoje.getMonth(), 0);
    return { inicio: toISO(inicio), fim: toISO(fim) };
  }

  return {};
}
```

### Passo 7 — Front-end: hook do dashboard

**`frontend/src/hooks/useDashboard.ts`**:

```ts
import { useCallback, useEffect, useState } from 'react';
import { dashboardService } from '../services/dashboardService';
import { calcularPeriodo, type Periodo } from '../utils/periodo';
import type { Dashboard } from '../types/dashboard';

export function useDashboard(periodo: Periodo) {
  const [dados, setDados] = useState<Dashboard | null>(null);
  const [carregando, setCarregando] = useState(true);
  const [erro, setErro] = useState<string | null>(null);

  const buscar = useCallback(async () => {
    setCarregando(true);
    setErro(null);
    try {
      const { inicio, fim } = calcularPeriodo(periodo);
      const resumo = await dashboardService.buscarResumo(inicio, fim);
      setDados(resumo);
    } catch (err) {
      setErro((err as Error).message);
    } finally {
      setCarregando(false);
    }
  }, [periodo]);

  useEffect(() => {
    buscar();
  }, [buscar]);

  return { dados, carregando, erro, buscar };
}
```

Mudar o `periodo` refaz a chamada automaticamente (o `useCallback` recria `buscar` quando `periodo` muda, e o `useEffect` a executa).

### Passo 8 — Front-end: página Dashboard

Reescreva **`frontend/src/app/(app)/page.tsx`**:

```tsx
'use client';

import { useState } from 'react';
import { Card } from '../../components/Card';
import { Loading } from '../../components/Loading';
import { EmptyState } from '../../components/EmptyState';
import { LancamentoTable } from '../../components/LancamentoTable';
import { useDashboard } from '../../hooks/useDashboard';
import { formatCurrency } from '../../utils/format';
import type { Periodo } from '../../utils/periodo';

export default function Dashboard() {
  const [periodo, setPeriodo] = useState<Periodo>('mes-atual');
  const { dados, carregando, erro } = useDashboard(periodo);

  if (carregando) return <Loading />;
  if (erro) return <EmptyState message={erro} />;
  if (!dados) return null;

  const maiorGasto = Math.max(...dados.gastosPorCategoria.map((g) => g.total), 1);

  return (
    <div>
      <div className="page-header">
        <h1>Dashboard</h1>
        <select value={periodo} onChange={(e) => setPeriodo(e.target.value as Periodo)}>
          <option value="mes-atual">Mês atual</option>
          <option value="mes-anterior">Mês anterior</option>
          <option value="todo">Todo o período</option>
        </select>
      </div>

      <div className="cards">
        <Card
          title="Saldo"
          value={formatCurrency(dados.saldo)}
          variant={dados.saldo >= 0 ? 'saldo' : 'despesa'}
        />
        <Card title="Receitas" value={formatCurrency(dados.totalReceitas)} variant="receita" />
        <Card title="Despesas" value={formatCurrency(dados.totalDespesas)} variant="despesa" />
        <Card title="Lançamentos" value={String(dados.quantidadeLancamentos)} />
      </div>

      <section className="dashboard-section">
        <h2>Gastos por categoria</h2>
        {dados.gastosPorCategoria.length === 0 ? (
          <EmptyState message="Nenhuma despesa no período." />
        ) : (
          <ul className="categoria-bars">
            {dados.gastosPorCategoria.map((gasto) => (
              <li key={gasto.nome}>
                <div className="categoria-bar-label">
                  <span>{gasto.nome}</span>
                  <strong>{formatCurrency(gasto.total)}</strong>
                </div>
                <div className="categoria-bar-track">
                  <div
                    className="categoria-bar-fill"
                    style={{ width: `${(gasto.total / maiorGasto) * 100}%` }}
                  />
                </div>
              </li>
            ))}
          </ul>
        )}
      </section>

      <section className="dashboard-section">
        <h2>Últimos lançamentos</h2>
        {dados.ultimosLancamentos.length === 0 ? (
          <EmptyState message="Nenhum lançamento no período." />
        ) : (
          <LancamentoTable
            lancamentos={dados.ultimosLancamentos}
            onEdit={() => {}}
            onDelete={() => {}}
          />
        )}
      </section>
    </div>
  );
}
```

- **Cards:** saldo (verde se ≥ 0, vermelho se negativo), receitas, despesas e quantidade;
- **Barras:** a largura de cada barra é `total / maiorGasto * 100%` (a maior fica cheia);
- **Últimos lançamentos:** reutiliza o `LancamentoTable` da Fase 6. Aqui os botões editar/excluir são vazios — a gestão completa fica na página Lançamentos;
- **Filtro:** o `<select>` muda o período e o hook busca de novo.

### Passo 9 — CSS das barras

Adicione ao **`frontend/src/styles/global.css`**:

```css
.dashboard-section {
  margin-top: 2rem;
  background: var(--card-bg);
  border-radius: 8px;
  padding: 1.5rem;
}

.dashboard-section h2 {
  margin-bottom: 1rem;
  font-size: 1.1rem;
}

.categoria-bars {
  list-style: none;
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.categoria-bar-label {
  display: flex;
  justify-content: space-between;
  margin-bottom: 0.25rem;
}

.categoria-bar-track {
  background: #e2e8f0;
  border-radius: 6px;
  height: 12px;
  overflow: hidden;
}

.categoria-bar-fill {
  background: var(--danger);
  height: 100%;
  border-radius: 6px;
  transition: width 0.3s ease;
}
```

## Como testar

**Back-end:**

```bash
curl "http://localhost:8080/api/dashboard/resumo" \
  -H "Authorization: Bearer SEU_TOKEN"

curl "http://localhost:8080/api/dashboard/resumo?inicio=2026-01-01&fim=2026-01-31" \
  -H "Authorization: Bearer SEU_TOKEN"
```

Exemplo de resposta:

```json
{
  "saldo": 1800.00,
  "totalReceitas": 3500.00,
  "totalDespesas": 1700.00,
  "quantidadeLancamentos": 5,
  "gastosPorCategoria": [
    { "nome": "Moradia", "total": 1200.00 },
    { "nome": "Alimentação", "total": 350.00 },
    { "nome": "Transporte", "total": 150.00 }
  ],
  "ultimosLancamentos": []
}
```

Teste também a validação de período invertido:

```bash
curl "http://localhost:8080/api/dashboard/resumo?inicio=2026-02-01&fim=2026-01-01" \
  -H "Authorization: Bearer SEU_TOKEN"
# → 400 "A data inicial não pode ser maior que a final"
```

**Front-end:**

1. Abra `http://localhost:3000` (logado);
2. Confira os 4 cards com valores corretos;
3. Mude o período e veja os valores e as barras atualizarem;
4. Verifique se os últimos lançamentos aparecem na tabela.

## Erros comuns

| Erro                                                        | Causa e solução                                                       |
| ----------------------------------------------------------- | --------------------------------------------------------------------- |
| `nested exception is java.lang.ClassCastException`           | Conversão errada de `Object[]`; o retorno de `sumPorCategoria` é `[String, BigDecimal]` |
| `O campo 'saldo' é sempre 0`                                 | Não há lançamentos no período ou a consulta não filtra por usuário     |
| `Type mismatch` no `GROUP BY`                                | Em JPQL, agrupe pelos **atributos** (`c.nome`), não por alias SQL      |
| Datas com formato errado no parâmetro                        | Falta `@DateTimeFormat(iso = ISO.DATE)` ou a data não é `yyyy-MM-dd`   |
| Dashboard mostra lançamentos de outro usuário                | Confirme `usuarioId` vindo de `SecurityUtils` na consulta              |
| Barra com largura maior que 100%                             | `maiorGasto` = 0 quando não há gastos; o `Math.max(..., 1)` evita divisão por zero |

## Boas práticas

- **Calcule no banco**, não no Java: `SUM`/`GROUP BY` são mais rápidos que trazer tudo para a memória;
- Filtre **sempre** por `usuarioId` (herdado da regra de isolamento da Fase 9);
- Agregações são **apenas leitura** — o Service pode usar `@Transactional(readOnly = true)` se preferir;
- Converta `Object[]` em DTO **no Service**, mantendo o Controller enxuto;
- No Front-end, trate **carregando**, **erro** e **vazio** (sem dados no período);
- Barras CSS são suficientes no MVP; para gráficos de pizza/linha, avalie `recharts` (pós-MVP).

## Critérios de conclusão

Ao finalizar esta fase, eu devo conseguir:

- [ ] Explicar `SUM`, `COUNT` e `GROUP BY` no JPA/JPQL;
- [ ] Explicar por que o saldo é calculado e não armazenado;
- [ ] Criar um endpoint de resumo com filtro por período;
- [ ] Explicar o papel de cada DTO do dashboard;
- [ ] Montar cards, barras e tabela no Front-end;
- [ ] Implementar o filtro mês atual / mês anterior / todo;
- [ ] Tratar loading, erro e estado vazio no dashboard;
- [ ] Validar a regra `inicio <= fim`.

## Checklist

- [ ] `CategoriaTotalDTO` e `DashboardDTO` criados;
- [ ] Consultas de agregação no `LancamentoRepository`;
- [ ] `DashboardService` criado;
- [ ] `DashboardController` criado (`/api/dashboard/resumo`);
- [ ] `types/dashboard.ts`, `dashboardService.ts`, `periodo.ts` e `useDashboard.ts` criados;
- [ ] Página Dashboard completa com cards, barras e últimos lançamentos;
- [ ] Filtro por período funcionando;
- [ ] Loading, erro e empty state tratados;
- [ ] Testes da API e da tela realizados;
- [ ] Checklist marcado no `PROGRESSO.md`.

---

**Próxima fase:** [11-testes.md](11-testes.md) — vamos garantir a qualidade com testes no Back-end e no Front-end.
