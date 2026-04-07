# Site Programa Mata Atlântica — LAPAB/CETENE

Site institucional do Programa Mata Atlântica, executado pelo Laboratório de Pesquisas Aplicadas a Biomas (LAPAB) do Centro de Tecnologias Estratégicas do Nordeste (CETENE). Desenvolvido em parceria com o LICSE/CETENE.

---

## Sobre o projeto

O site apresenta o programa de produção de mudas de espécies nativas da Mata Atlântica para reflorestamento, com informações sobre o laboratório, as etapas do processo, a equipe de pesquisadores e um catálogo de mudas disponíveis atualizado em tempo real via Google Sheets.

---

## Estrutura de pastas

```
SITE/
│   index.html
│
└───imagens/
    ├───equipe/        # Fotos dos membros da equipe
    ├───especies/      # Fotos das espécies (fallback local)
    ├───etapas/
    │   ├───etapa-1/
    │   ├───etapa-2/
    │   ├───etapa-3/
    │   ├───etapa-4/
    │   └───etapa-5/
    ├───gerais/        # Imagens gerais do programa
    └───logos/         # Logos LAPAB, CETENE, MCTI
```

---

## Tecnologias

- **HTML/CSS/JavaScript** puro — sem frameworks ou dependências de build
- **Tailwind CSS** via CDN
- **Google Fonts** — Lora (títulos) e Inter (corpo)
- **Google Sheets** — catálogo de mudas sincronizado via CSV publicado

---

## Catálogo de mudas

O catálogo é carregado automaticamente a partir de uma planilha do Google Sheets publicada na web. As pesquisadoras atualizam a planilha diretamente e o site reflete as mudanças sem necessidade de alterar o código.

**Colunas esperadas na planilha (Plan1):**

| Coluna | Conteúdo |
|--------|----------|
| A | Família |
| B | Espécie (nome científico) |
| C | Nome popular |
| D | Bioma |
| E | Quantidade disponível |
| F | URL da foto (link do Google Drive) |

> As fotos devem ser compartilhadas no Google Drive com permissão **"Qualquer pessoa com o link"** para aparecerem no site.

Para atualizar a URL da planilha no código, localize a variável `csvUrl` dentro da função `loadCatalog` no `index.html`.

---

## Como rodar localmente

O site é estático, mas por usar `fetch` para carregar a planilha precisa ser servido por um servidor HTTP não funciona abrindo o `index.html` diretamente pelo navegador.

**Com VS Code:**
1. Instale a extensão **Live Server** (Ritwick Dey)
2. Clique com o botão direito em `index.html`
3. Selecione **Open with Live Server**

**Com Node.js:**
```bash
npx serve .
```
---

## Identidade visual

| Cor | Hex |
|-----|-----|
| Azul institucional | `#205ea5` |
| Verde | `#30b08a` |
| Laranja | `#f28b2c` |

---

## Contato

**matatlantica@cetene.gov.br**

© 2026 LAPAB/CETENE e LICSE. Todos os direitos reservados.