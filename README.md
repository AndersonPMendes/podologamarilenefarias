# Podóloga Marilene do Carmo Farias — site + bio

Site estático (HTML + CSS + JS puro, sem build) da Podóloga Marilene do Carmo Farias, Sumaré - SP.

| Página | Endereço | Arquivo |
|---|---|---|
| Site completo | https://podologamarilenefarias.vercel.app/ | `index.html` |
| Link da bio (Instagram) | https://podologamarilenefarias.vercel.app/bio | `bio/index.html` |

As fotos ficam em `img/` e são usadas pelas duas páginas.

## Publicar na Vercel

1. Envie esta pasta para um repositório no GitHub (os arquivos ficam na raiz do repositório).
2. Na Vercel: **Add New → Project → Import** o repositório.
3. Framework Preset: **Other**. Deixe Build Command e Output Directory em branco.
4. **Deploy**. Depois, em **Settings → Domains**, adicione o domínio próprio.

O `vercel.json` ativa URLs limpas (`/bio` sem barra no final) e cache longo para as fotos.

## SEO

Os arquivos usam o endereço `https://podologamarilenefarias.vercel.app`. Se no futuro o site ganhar um domínio próprio, troque em todos os arquivos de uma vez (rode no PowerShell, dentro desta pasta, com o novo domínio):

```powershell
Get-ChildItem -Recurse -Include *.html,*.xml,*.txt | ForEach-Object { $c = [IO.File]::ReadAllText($_.FullName); [IO.File]::WriteAllText($_.FullName, $c.Replace('https://podologamarilenefarias.vercel.app', 'https://www.SEU-DOMINIO-REAL.com.br'), (New-Object Text.UTF8Encoding $false)) }
```

Depois de publicar:

1. **Google Search Console** (search.google.com/search-console): adicione a propriedade "Prefixo do URL" com o endereço do site, confirme pela tag HTML e envie `https://podologamarilenefarias.vercel.app/sitemap.xml` em **Sitemaps**.
2. **Perfil da empresa no Google**: em "Adicionar website", coloque o endereço do site. Isso liga o site ao mapa e às avaliações.
3. **Instagram**: use `https://podologamarilenefarias.vercel.app/bio` como link da bio.
4. Teste os dados estruturados em search.google.com/test/rich-results.

O que já está no código: `robots.txt`, `sitemap.xml` (com imagens), página `404.html`, `site.webmanifest`, título e descrição otimizados para "podóloga em Sumaré", URL canônica, Open Graph (prévia no WhatsApp/Facebook), dados estruturados de negócio local (endereço, telefone, horários e serviços), de perguntas frequentes e da página bio, e tamanho das imagens declarado.

## Editar

- WhatsApp e emergência: procure por `5519992416378` nos dois `index.html`.
- Fotos: substitua os arquivos em `img/` mantendo o mesmo nome.

Feito por [@synogconnect](https://www.instagram.com/synogconnect/).
