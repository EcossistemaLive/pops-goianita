# 📋 POPs — Casa Goianita

**Repositório:** `EcossistemaLive/pops-goianita`
**URL Pública:** `https://ecossistemalive.github.io/pops-goianita/`
**Versão do Sistema de Design:** V6.0 Territorial Goianita

---

## O que são os POPs?

**Procedimentos Operacionais Padrão (POPs)** são documentos normativos que descrevem, passo a passo, como cada processo deve ser executado na Casa Goianita. Eles garantem:

- Consistência operacional entre todas as unidades
- Treinamento padronizado de novos colaboradores
- Rastreabilidade e auditoria dos processos
- Base para melhoria contínua

Todos os POPs seguem os processos **TO-BE** definidos no **Master Book v2026.02** e nas análises da Live Consultoria.

---

## 🗂️ Estrutura do Repositório

```
pops-goianita/
├── README.md              ← Este arquivo (instruções)
├── index.html             ← Registro visual de todos os POPs
├── assets/
│   └── style.css          ← Design System V6.0 (compartilhado)
│
├── pop-ven-001/           ← POP Vendas 001
│   └── index.html
├── pop-ven-002/
│   └── index.html
│   ...
├── pop-exp-001/           ← POP Expedição 001
│   └── index.html
│   ...
├── pop-fin-001/           ← POP Financeiro 001
│   └── index.html
│   ...
└── pop-loj-001/           ← POP Loja 001
    └── index.html
```

---

## 🏷️ Sistema de Códigos

| Código | Área | Cor | Ícone |
|--------|------|-----|-------|
| `POP-VEN-XXX` | Vendas e SAC | Terra Vermelha `#8B3E2F` | `fa-store` |
| `POP-EXP-XXX` | Expedição e Estoque | Verde Musgo `#4B5320` | `fa-boxes-stacked` |
| `POP-FIN-XXX` | Financeiro | Azul Steel `#2563a8` | `fa-landmark` |
| `POP-LOJ-XXX` | Operação de Loja | Dourado `#C59331` | `fa-building` |
| `POP-RH-XXX`  | Gestão e RH | Roxo `#6B3FA0` | `fa-users` |

---

## ✅ POPs Vigentes

| Código | Título | Versão | Status |
|--------|--------|--------|--------|
| [POP-VEN-001](./pop-ven-001/) | CRM Obrigatório e Consultoria de Vendas | 1.0 | Vigente |
| [POP-VEN-002](./pop-ven-002/) | Click & Collect e Política de Hold | 1.0 | Vigente |
| [POP-VEN-003](./pop-ven-003/) | Trocas, Devoluções e Crédito Digital | 1.0 | Vigente |
| [POP-VEN-004](./pop-ven-004/) | Lista de Casamento Lifestyle | 1.0 | Vigente |
| [POP-EXP-001](./pop-exp-001/) | Recebimento e Conferência Cega (WMS) | 1.0 | Vigente |
| [POP-EXP-002](./pop-exp-002/) | Reposição 5S e Auditoria Diária | 1.0 | Vigente |
| [POP-EXP-003](./pop-exp-003/) | Compras e Cotação Digital | 1.0 | Vigente |
| [POP-FIN-001](./pop-fin-001/) | Conciliação Inteligente de Cartões | 1.0 | Vigente |
| [POP-FIN-002](./pop-fin-002/) | Remessa Bancária em Lote (CNAB) | 1.0 | Vigente |
| [POP-LOJ-001](./pop-loj-001/) | Modernização Analítica (BI) | 1.0 | Vigente |

---

## ➕ Como Criar um Novo POP

### Passo 1 — Definir o código

Escolha a área e o próximo número sequencial:
```
POP-VEN-005   → próximo POP de Vendas
POP-EXP-004   → próximo POP de Expedição
POP-FIN-003   → próximo POP de Financeiro
POP-LOJ-002   → próximo POP de Loja
POP-RH-001    → primeiro POP de RH
```

### Passo 2 — Criar a pasta

```bash
mkdir pops-goianita/pop-xxx-000
```

### Passo 3 — Copiar o modelo

```bash
cp pop-modelo/index.html pops-goianita/pop-xxx-000/index.html
```

> **Modelo visual:** [`../pop-modelo/`](../pop-modelo/)
> **URL do modelo:** `https://ecossistemalive.github.io/pop-modelo-goianita/`

### Passo 4 — Ajustar o CSS compartilhado

No `<head>` do novo arquivo, use:

```html
<link rel="stylesheet" href="../assets/style.css">
```

> ⚠️ **Não copie o bloco `<style>` do modelo** — use sempre o CSS compartilhado para manter o padrão visual.

### Passo 5 — Preencher o conteúdo

Substitua todos os campos `[ENTRE COLCHETES]` pelos dados reais do procedimento:

| Campo | Instrução |
|-------|-----------|
| `POP-[ÁRE]-[000]` | Código do POP (ex: `POP-VEN-005`) |
| `[Título]` | Nome claro do procedimento |
| `[ÁREA DO POP]` | Nome da área (ex: `VENDAS E SAC`) |
| `area-loj` (classe CSS) | Trocar pela classe correta: `area-ven`, `area-exp`, `area-fin`, `area-rh`, `area-loj` |
| `[DD/MM/AAAA]` | Datas de emissão e revisão |
| `[Sistema]` | Sistema envolvido (Olist, ERP, etc.) |
| Etapas | Passo a passo numerado com caminhos exatos do sistema |

### Passo 6 — Atualizar o índice

Adicione o novo POP em:
1. **`index.html`** — Adicione um card na grade de POPs
2. **`README.md`** — Adicione uma linha na tabela "POPs Vigentes"

### Passo 7 — Publicar

```bash
# Adicionar ao git
git add pops-goianita/

# Commit
git commit -m "feat: POP-XXX-000 - [Título do procedimento]"

# Push (o GitHub Pages atualiza automaticamente)
git push origin main
```

> O GitHub Pages do repositório `pops-goianita` está configurado para o branch `main`. Qualquer push atualiza automaticamente todas as páginas em `https://ecossistemalive.github.io/pops-goianita/`.

---

## 🔄 Como Atualizar um POP Existente

1. Edite o arquivo `pop-xxx-000/index.html`
2. Incremente a versão (ex: `1.0` → `1.1`)
3. Adicione uma linha na tabela **Histórico de Revisões** dentro do HTML
4. Atualize a data de "Próxima Revisão" na Ficha de Identificação
5. Faça commit e push

---

## 🏗️ Ciclo de Vida do POP

```
Rascunho → Em Revisão → Vigente → Em Revisão → Vigente → Obsoleto
```

Altere a classe do `.status-badge` no topo do HTML:
- `status-vigente` — POP aprovado e em uso
- `status-revisao` — POP em processo de atualização
- `status-obsoleto` — POP revogado (não excluir, apenas marcar)

---

## 📐 Estrutura HTML Obrigatória de cada POP

```
1. Barra de Status (código, versão, status)
2. Header (logos, área, código, título)
3. Ficha de Identificação (grid de metadados)
4. Objetivo
5. Escopo
6. Responsabilidades (tabela)
7. Materiais e Sistemas
8. Fluxograma (opcional)
9. Procedimento — Passo a Passo
10. Pontos de Controle (checklist)
11. Tratamento de Desvios
12. Registros e Evidências
13. Documentos Relacionados
14. Assinaturas
15. Histórico de Revisões
```

---

## 📚 Documentos de Referência

| Documento | Localização |
|-----------|-------------|
| Master Book v2026.02 | `master_book_goianita_v2.md` |
| Modelo de POP (visual) | `../pop-modelo/` |
| Design System V6.0 | `assets/style.css` |
| Análise TO-BE (dashboard) | `https://ecossistemalive.github.io/Dashboard_goianita/` |
| Tutorial de Expedição | `../tutorial-expedicao/` |

---

## 👥 Responsabilidades na Gestão dos POPs

| Papel | Responsabilidade |
|-------|-----------------|
| **Área Responsável** | Elaborar e propor atualização |
| **Gerente de Loja / Área** | Revisar e validar conteúdo |
| **Diretoria / Conselho** | Aprovar POPs de impacto estratégico |
| **Live Consultoria** | Homologar alinhamento com Master Book |

---

*POPs Casa Goianita — Sistema de Design V6.0 — Live Consultoria © 2026*
*Documentação confidencial para uso interno do Grupo Goianita.*
