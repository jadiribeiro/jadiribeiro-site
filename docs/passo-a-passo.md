# Passo a passo manual — jadiribeiro.com.br

Checklist do que precisa ser feito **à mão** no GitHub, no Registro.br e no Supabase.
Marque `[x]` conforme for concluindo.

---

## PARTE 1 — GitHub (colocar o site no ar)

Repositório: https://github.com/jadiribeiro/jadiribeiro-site

### 1.1 Deixar o repositório público
> No plano gratuito, o GitHub Pages só funciona com repositório público. Alternativa: assinar o GitHub Pro e manter privado.

- [ ] Abrir o repositório → aba **Settings** (topo, à direita).
- [ ] Rolar até o fim → **Danger Zone** → **Change visibility** → **Change to public**.
- [ ] Confirmar os avisos e digitar `jadiribeiro/jadiribeiro-site` quando pedir.

### 1.2 Ativar o GitHub Pages
- [ ] **Settings** → menu da esquerda → **Pages**.
- [ ] **Build and deployment → Source:** `Deploy from a branch`.
- [ ] **Branch:** `main` · pasta `/ (root)` → **Save**.
- [ ] Aguardar 1–2 minutos até aparecer *"Your site is live at…"*.
- [ ] Testar o endereço provisório (`https://jadiribeiro.github.io/jadiribeiro-site/`). Se ele redirecionar para jadiribeiro.com.br e não abrir, é normal até o DNS da Parte 2 ficar pronto.

### 1.3 Domínio personalizado
- [ ] Na mesma página **Pages**, conferir o campo **Custom domain**: deve mostrar `jadiribeiro.com.br` (vem do arquivo `CNAME`). Se estiver vazio, digitar e clicar em **Save**.
- [ ] Um aviso de DNS vai aparecer até a Parte 2 ser concluída. Isso é esperado.

### 1.4 (Recomendado) Verificar o domínio na conta do GitHub
> Protege o domínio contra uso indevido por outra conta do GitHub.

- [ ] Clicar na sua foto (canto superior direito) → **Settings** → **Pages** (menu da esquerda) → **Add a domain**.
- [ ] Digitar `jadiribeiro.com.br`. O GitHub mostrará um registro **TXT** (nome e valor).
- [ ] Criar esse TXT no Registro.br (Parte 2) e voltar aqui para clicar em **Verify**.

### 1.5 HTTPS (depois que o DNS funcionar)
- [ ] Repositório → **Settings → Pages** → marcar **Enforce HTTPS**.
  (A opção só fica disponível quando o aviso de DNS some; pode levar de minutos a 24 h.)

---

## PARTE 2 — Registro.br (apontar o domínio para o GitHub)

- [ ] Entrar em https://registro.br → **Meus domínios** → `jadiribeiro.com.br`.
- [ ] Seção **DNS** → **Editar zona**. Se aparecer, ativar o **modo avançado**.
- [ ] Apagar registros antigos do tipo **A** ou **CNAME** que apontem o domínio para outro lugar. **Não apagar** registros de e-mail (MX/TXT) se você usar e-mail com este domínio.
- [ ] Criar os registros:

| Tipo  | Nome            | Valor                        |
|-------|-----------------|------------------------------|
| A     | *(em branco)*   | `185.199.108.153`            |
| A     | *(em branco)*   | `185.199.109.153`            |
| A     | *(em branco)*   | `185.199.110.153`            |
| A     | *(em branco)*   | `185.199.111.153`            |
| CNAME | `www`           | `jadiribeiro.github.io`  |
| TXT   | *(o que o GitHub indicar no passo 1.4)* | *(valor indicado pelo GitHub)* |

- [ ] **Salvar** e aguardar a propagação (minutos a 24 h).
- [ ] Testar `https://jadiribeiro.com.br` e `https://www.jadiribeiro.com.br`.
- [ ] Voltar à Parte 1.5 e marcar **Enforce HTTPS**.

> Se a tela do GitHub Pages indicar valores diferentes dos da tabela, use os do GitHub.

---

## PARTE 3 — Testes finais do site
- [ ] Abrir no celular e no computador.
- [ ] Clicar em todos os botões do WhatsApp e confirmar que abre a conversa com **(41) 99948-3798** com a mensagem pronta.
- [ ] Conferir textos, CRP e fotos.
- [ ] Ver se o cadeado (HTTPS) aparece na barra do navegador.

## PARTE 4 — Depois que o site estiver no ar (opcional, recomendado)
- [ ] **Google Search Console** (search.google.com/search-console): adicionar `jadiribeiro.com.br` como *Domínio*, verificar com o TXT que o Google indicar (criar no Registro.br) e enviar o sitemap `https://jadiribeiro.com.br/sitemap.xml`.
- [ ] **Perfil da Empresa no Google** (Google Meu Negócio): como prestadora de serviço online, sem endereço público.
- [ ] Colocar `jadiribeiro.com.br` na bio do Instagram.
- [ ] Confirmar que o cadastro no **e-Psi** (CFP) está aprovado, já que o atendimento é online.

---

## PARTE 5 — Supabase (preparação para o agendamento, etapa futura)

> Esta parte **não é necessária para publicar o site**. Serve para deixar pronto o banco de dados do agendamento, que será desenvolvido depois. O código e o SQL das tabelas virão nessa etapa.

### 5.1 Criar o projeto
- [ ] Entrar em https://supabase.com/dashboard → **New project**.
- [ ] **Organization:** a sua · **Name:** `jadiribeiro-agenda`.
- [ ] **Database password:** gerar uma senha forte e **guardar num gerenciador de senhas**. Não enviar em chat.
- [ ] **Region:** **South America (São Paulo)**, para manter os dados dos pacientes no Brasil (LGPD).
- [ ] **Create new project** e aguardar alguns minutos.

### 5.2 Fechar o cadastro público (só a Jadi terá login)
- [ ] **Authentication → Sign In / Providers** (ou **Providers → Email**).
- [ ] **Desativar** *Allow new users to sign up*.
- [ ] Manter **Email** habilitado como forma de login.

### 5.3 Criar o usuário da Jadi (para o futuro painel)
- [ ] **Authentication → Users → Add user → Create new user**.
- [ ] E-mail da Jadi + senha forte · marcar **Auto Confirm User**.

### 5.4 Domínio permitido para login
- [ ] **Authentication → URL Configuration**.
- [ ] **Site URL:** `https://jadiribeiro.com.br`.
- [ ] **Redirect URLs:** adicionar `https://jadiribeiro.com.br/**`.

### 5.5 Separar as chaves (para a etapa de desenvolvimento)
- [ ] **Project Settings → API** (ou **Data API / API Keys**).
- [ ] Anotar a **Project URL** (`https://xxxx.supabase.co`).
- [ ] Anotar a chave **anon / publishable**. Ela pode ir no código do site: a proteção dos dados é feita pelas regras de segurança (RLS) das tabelas.
- [ ] **Nunca** colocar no site, no GitHub ou em chat a chave **service_role / secret** nem a senha do banco.

### 5.6 Na etapa do agendamento (depois)
- [ ] Rodar o SQL das tabelas no **SQL Editor** (será fornecido).
- [ ] Cadastrar a Jadi como administradora (comando SQL fornecido).
- [ ] Colocar Project URL e chave publishable no arquivo de configuração do site.
- [ ] Revisar o Aviso de Privacidade (LGPD) antes de liberar o agendamento.

---

### Resumo das responsabilidades
| Onde | O quê | Necessário para publicar? |
|---|---|---|
| GitHub | Público + Pages + domínio + HTTPS | **Sim** |
| Registro.br | Registros A, CNAME e TXT | **Sim** |
| Google | Search Console + Perfil da Empresa | Não (recomendado) |
| Supabase | Projeto, login da Jadi e chaves | Não (agendamento futuro) |
