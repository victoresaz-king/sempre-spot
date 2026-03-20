# 🎙️ Sempre Spot — Deploy no Vercel

Guia completo para colocar o gerador de spots online em ~12 minutos.

---

## Estrutura do projeto

```
sempre-spot/
├── index.html          ← frontend da ferramenta
├── api/
│   └── generate.js     ← função serverless (protege a API key)
├── vercel.json         ← configuração do Vercel
└── README.md           ← este arquivo
```

---

## Passo 1 — GitHub

1. Acesse https://github.com e crie uma conta (se ainda não tiver)
2. Clique em **New repository** (botão verde)
3. Nome: `sempre-spot` — marque como **Public** — clique em **Create repository**
4. Na próxima tela, clique em **uploading an existing file**
5. Arraste TODOS os arquivos desta pasta (index.html, vercel.json e a pasta `api/` com o generate.js)
6. Clique em **Commit changes**

---

## Passo 2 — Vercel

1. Acesse https://vercel.com e clique em **Sign Up with GitHub**
2. Autorize a conexão com o GitHub
3. Na dashboard, clique em **Add New → Project**
4. Selecione o repositório `sempre-spot` e clique em **Import**
5. Não mude nada nas configurações — clique direto em **Deploy**
6. Aguarde ~30 segundos. O Vercel vai gerar uma URL tipo:
   `https://sempre-spot-abc123.vercel.app`

---

## Passo 3 — API Key (OBRIGATÓRIO)

Sem isso a ferramenta não funciona.

1. No painel do seu projeto no Vercel, clique em **Settings**
2. No menu lateral, clique em **Environment Variables**
3. Adicione:
   - **Name:** `ANTHROPIC_API_KEY`
   - **Value:** sua chave da API do Claude (começa com `sk-ant-...`)
4. Clique em **Save**
5. Vá em **Deployments** → clique nos 3 pontinhos do último deploy → **Redeploy**

✅ Pronto. Acesse a URL e teste.

---

## Atualizações futuras

Para atualizar a ferramenta depois:
1. Edite os arquivos localmente
2. Faça upload no GitHub (substituindo os arquivos)
3. O Vercel faz redeploy automático em ~30 segundos

---

## Custo estimado

| Item | Custo |
|------|-------|
| Hospedagem Vercel | **Grátis** |
| Domínio .vercel.app | **Grátis** |
| API Claude (por uso) | ~R$ 0,01 a R$ 0,05 por spot gerado |

A API do Claude cobra por token — gerar 10 spots por dia custa menos de R$ 2,00/mês.

---

## Problemas comuns

**"API key não configurada"** → Você pulou o Passo 3 ou esqueceu de fazer Redeploy após salvar a variável.

**Página em branco** → Verifique se fez upload de todos os arquivos, incluindo a pasta `api/`.

**Erro 405** → O arquivo `vercel.json` não foi enviado junto.
