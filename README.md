# Site de pedidos (Flask)

Aplicacao Flask para montagem de pedido e envio via WhatsApp.

## Rotas principais

- `/pedido-online`: tela de pedido
- `/health`: status da aplicacao

## Rodar localmente

```bash
pip install -r requirements.txt
python app.py
```

## Deploy

Use [DEPLOY.md](./DEPLOY.md) para publicar no Render ou Railway.

## Observacao

A pasta `loja/` contem um projeto separado de e-commerce (React + Node + PostgreSQL).
