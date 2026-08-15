# 📦 Sistema de Automação de Estoque — Construinter

Sistema end-to-end para digitalizar e automatizar a contagem de estoque de uma empresa de materiais de construção, eliminando o processo manual de conferência com planilhas soltas.

## 🎯 Problema

A empresa mantinha o controle de estoque em relatórios em PDF de layout fixo, sem integração com um sistema de contagem física. Conferir e atualizar mais de 4.600 produtos manualmente era lento e sujeito a erro.

## ⚙️ Como funciona

1. **Extração de dados** — Parser em Python lê o relatório de estoque em PDF (layout de largura fixa) usando `pdftotext -layout` e expressões regulares para separar código, descrição, unidade e quantidade de cada produto.
2. **Normalização de unidades** — Tratamento especial para reconhecer corretamente unidades de medida (ex: `PACOTE`, `M3`, `M2` antes de `M`, `PC`), evitando erros de parsing por sobreposição de padrões.
3. **Geração da base** — Os dados extraídos (4.634 produtos) são organizados em uma planilha Excel com abas separadas para "Produtos" e "Contagem".
4. **Scanner de código de barras (mobile)** — Página web construída com `html5-qrcode`, publicada via widget HTML no site da empresa, permitindo que qualquer celular com câmera funcione como leitor de estoque.
5. **Automação com n8n** — Fluxo que recebe a leitura via webhook, consulta o produto na planilha do Google Sheets, calcula a diferença entre estoque registrado e contagem física, e grava o resultado automaticamente.

## 🛠️ Tecnologias utilizadas

- **Python** — extração e parsing de dados (regex, `pdftotext`)
- **n8n** — orquestração do fluxo de automação (webhook → consulta → cálculo → gravação)
- **Google Sheets** — base de dados de produtos e registro de contagem
- **html5-qrcode** — leitura de código de barras via navegador mobile
- **WordPress / Elementor** — hospedagem da página do scanner

## 📊 Resultados

- 4.634 produtos digitalizados a partir de um relatório antes só disponível em PDF
- Contagem física passou a ser feita por celular, sem planilha manual paralela
- Diferenças de estoque calculadas automaticamente a cada leitura

## 💡 Aprendizados técnicos

- A ordem dos padrões de regex importa: tokens mais longos (`PACOTE`, `M3`) precisam ser testados antes dos mais curtos (`M`, `PC`) para evitar matches errados.
- No n8n, a opção **"Always Output Data"** (aba Settings) é necessária para que o fluxo continue mesmo quando a consulta não encontra resultado — evita que o workflow quebre silenciosamente.

## 📁 Estrutura do repositório

```
├── scanner_estoque.html          # Interface mobile de leitura de código de barras
├── workflow-n8n-estoque.json     # Fluxo de automação (importável no n8n)
├── exemplo-planilha-estoque.xlsx # Modelo da planilha (dados fictícios)
└── README.md
```

> ⚠️ O workflow e a planilha aqui publicados usam **dados e IDs de exemplo**. O catálogo real de produtos e as credenciais de acesso do cliente foram removidos por confidencialidade.

---
*Projeto real desenvolvido para cliente do setor de materiais de construção. Dados, nomes e credenciais específicos do cliente foram omitidos por confidencialidade.*
