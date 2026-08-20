# Assistente de Respostas — Casa Goiânia

Assistente para gerar respostas rápidas a prospects (WhatsApp) sobre o imóvel
do Setor Estrela Dalva, Goiânia — e montar a linha pra registrar o contato
no Google Sheets.

**Site:** https://rserggiosantos-git.github.io/assistente-respostas-casa/

## Como funciona

A página (`index.html`) é estática, hospedada no GitHub Pages. A geração de
resposta chama um proxy separado, hospedado na Vercel
(`assistente-respostas-casa-api`), que guarda a chave da API da Anthropic em
segredo no servidor — o site nunca vê nem carrega essa chave. Isso evita
expor a chave publicamente, já que este repositório é público.

## Configuração pendente (uma vez só)

1. **Desativar "Vercel Authentication"** no projeto `assistente-respostas-casa-api`
   (Project Settings → Deployment Protection) — vem ativada por padrão e
   bloqueia acesso público ao proxy.
2. **Adicionar a variável de ambiente `ANTHROPIC_API_KEY`** no mesmo projeto
   Vercel (Project Settings → Environment Variables → Production), com sua
   chave da API da Anthropic.
3. Fazer um redeploy do projeto Vercel pra essas mudanças valerem.

Depois disso, o botão "Gerar resposta" passa a funcionar. A aba "Registrar
no Sheets" já funciona sem nenhuma configuração — não depende da API.
