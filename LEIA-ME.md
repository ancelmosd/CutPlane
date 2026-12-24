# Plano de Corte (app separado)

Extraído do módulo de plano de corte do **Orçamento Marmoraria**. O app original não foi alterado.

## O que faz
- Cria **planos** (um por projeto): nome, peças (material, espessura, comprimento, largura, quantidade) e chapa.
- **Otimiza** o aproveitamento das chapas com corte guilhotinado (serra de ponte): orientação, giro de peças, disco, aparo e chapa por material.
- Resultado com desenho de cada chapa, sobras aproveitáveis e **sequência de cortes**.
- **Imprime**: só as chapas, chapas com lista, lista de peças, **etiquetas** (térmica ou folha A4, com QR code ou código de barras) e **CSV**.
- Toque numa peça do desenho para gerar a etiqueta e marcar como **cortada**.
- Unidades mm / cm / m / pol e tema claro/escuro.

## Dados
Ficam no navegador do aparelho (localStorage). Use **Ajustes › Dados** para exportar/importar backup (.json).

## Publicar
Suba a pasta inteira num site estático (Vercel, GitHub Pages etc.), separado do app de orçamentos.
Arquivos: `index.html`, `sw.js`, `manifest.webmanifest`, ícones e `vercel.json`.
A cada nova publicação troque `VERSAO` em `sw.js` para atualizar o cache.

## O que não veio do app de orçamentos
Importação de peças a partir de orçamentos, estoque/retalhos e ligação com Produção. Aqui as peças são digitadas.
