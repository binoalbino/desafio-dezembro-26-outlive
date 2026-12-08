# Desafio Dezembro em Dia · Outlive

Páginas estáticas (GitHub Pages). Cada pasta vira um endereço:

| Pasta | Endereço |
|---|---|
| `check-1/` | `seudominio.com.br/check-1` |
| `check-2/` | `seudominio.com.br/check-2` |
| `check-3/` | `seudominio.com.br/check-3` |
| `historia-final/` | `seudominio.com.br/historia-final` |

As imagens ficam em `assets/`.

Todas as páginas enviam os dados (multipart/form-data) para o webhook do n8n:
`https://n8n.lamarketing.com.br/webhook/dezembro-em-dia-outlive-2026`

Para testar a página da história antes de 28/12, abra `/historia-final/?teste` (o envio sai com `modo_teste = sim`).
