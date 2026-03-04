# Deploy online

Este repositorio esta pronto para deploy direto do app Flask da raiz.

- Entrada principal: `/pedido-online`
- Health check: `/health`

## Render (Blueprint)
1. Acesse https://render.com.
2. Clique em `New +` -> `Blueprint`.
3. Conecte este repositorio.
4. Confirme o servico `site-pedidos` detectado pelo arquivo `render.yaml`.
5. Clique em `Apply`.
6. Apos o deploy, valide:
   - Home: `https://SEU_DOMINIO/pedido-online`
   - Health: `https://SEU_DOMINIO/health`

## Railway
1. Acesse https://railway.app.
2. Clique em `New Project`.
3. Selecione `Deploy from GitHub repo`.
4. Escolha este repositorio.
5. O Railway vai usar `railway.json` com start command:
   `gunicorn app:app --bind 0.0.0.0:$PORT`
6. Em `Settings` -> `Networking`, gere o dominio publico.
7. Valide:
   - Home: `https://SEU_DOMINIO/pedido-online`
   - Health: `https://SEU_DOMINIO/health`
