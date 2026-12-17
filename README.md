# jadiribeiro.com.br

Site de Jadi Ribeiro — Psicóloga Clínica (CRP 08/49973).
Página estática (HTML, CSS e imagens), publicada pelo GitHub Pages.

## Estrutura

```
index.html          Página do site (textos, estilo e script)
assets/img/         Fotos e ícone do site
  hero.jpg          Foto do topo
  sobre.jpg         Foto da seção "Sobre mim"
  contato.jpg       Foto da chamada final
  favicon.svg       Ícone da aba do navegador
CNAME               Domínio personalizado (jadiribeiro.com.br)
robots.txt          Orientações para buscadores
sitemap.xml         Mapa do site para o Google
.nojekyll           Publica os arquivos como estão, sem processamento
```

## Como atualizar

1. Edite `index.html` ou troque as imagens em `assets/img/` (mantendo os nomes).
2. Faça commit e push na branch `main`.
3. O GitHub Pages publica a nova versão sozinho em 1 a 2 minutos.

O número do WhatsApp e a mensagem automática ficam no fim do `index.html`, na linha marcada **EDITE AQUI**.

## Publicação (GitHub Pages)

- Settings → Pages → Source: *Deploy from a branch* → Branch `main`, pasta `/ (root)`.
- DNS no Registro.br: registros A para `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153` e CNAME `www` → `jadiribeiro.github.io`.
- Depois que o domínio funcionar: marcar **Enforce HTTPS**.

## Próximos passos

- Agendamento online (previsto: Supabase como banco de dados, com painel da Jadi).

Checklist completo do que fazer à mão (GitHub, Registro.br, Google e Supabase): [docs/passo-a-passo.md](docs/passo-a-passo.md).
