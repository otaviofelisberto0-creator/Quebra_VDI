# Análise de Quebra Qualificada RPS

Dashboard institucional com carregamento automático do JSON publicado na **última GitHub Release**.

## Repositório esperado

- Proprietário: `otaviofelisberto0-creator`
- Repositório: `analise-quebra-qualificada-rps`

Se usar outro nome, altere no final do `index.html`:

```js
const GITHUB_OWNER='otaviofelisberto0-creator';
const GITHUB_REPO='analise-quebra-qualificada-rps';
```

## Publicação inicial

1. No GitHub, crie um repositório público chamado `analise-quebra-qualificada-rps`.
2. Envie todo o conteúdo deste pacote para a branch `main`.
3. Em **Settings > Pages**, selecione **GitHub Actions** como fonte.
4. Aguarde o workflow **Deploy GitHub Pages**.
5. A URL será: `https://otaviofelisberto0-creator.github.io/analise-quebra-qualificada-rps/`.

## Atualização da base

1. Abra a página **Analista** do dashboard.
2. Clique em **Carregar arquivo Excel / CSV** e selecione `.xlsx`, `.xlsm` ou `.csv`.
3. Clique em **Converter CSV para JSON**.
4. O navegador baixa `AQV-AA-MM.json`.
5. Envie o JSON para a pasta `data/` do repositório e faça commit.
6. Abra **Actions > Publicar base em Release > Run workflow**.
7. Informe uma tag, por exemplo `dados-2026-09`.
8. O workflow cria a Release, anexa o JSON e marca a Release como mais recente.
9. Reabra o dashboard. A última Release será carregada automaticamente.

## Regras técnicas

- Asset esperado: `AQV-AA-MM.json`
- Esquema: `AQV-1`
- O dashboard procura a última Release pela API pública do GitHub.
- Se não existir Release válida, a base demonstrativa embutida é usada.
- O repositório deve permanecer público para leitura sem token no navegador.

## Arquivos principais

- `index.html`: dashboard e conversor CSV para JSON.
- `data/`: local temporário para o JSON antes da publicação.
- `.github/workflows/deploy-pages.yml`: publicação no GitHub Pages.
- `.github/workflows/publish-release.yml`: criação da Release com o JSON.

## Formatos aceitos na página Analista

- `.xlsx`: Pasta de Trabalho do Excel
- `.xlsm`: Pasta de Trabalho Habilitada para Macro, lendo os dados das planilhas
- `.csv`: arquivo de valores separados por delimitador

O formato legado `.xls` não é processado diretamente pelo navegador. Abra no Microsoft Excel e salve como `.xlsx` antes de carregar.
