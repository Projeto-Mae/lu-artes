# Lú Artes

Landing page da Lú Artes: tags, caixinhas, sacolas e lembrancinhas personalizadas feitas à mão.

Site estático (HTML + imagens), sem build. Pedidos vão para o WhatsApp da Lú.

## Estrutura

- `index.html`: a página inteira (estilos e scripts dentro dela)
- `img/`: fotos dos produtos e a logo usada no site
- `marca/`: logo em PNG (fundo transparente) e SVG
- `vercel.json`: configuração da Vercel

## Trocar o WhatsApp

No fim do `index.html`, altere a linha:

```js
const WHATSAPP = "5524993080984";
```

Formato: 55 + DDD + número, só números.

## Publicar na Vercel

1. Em vercel.com, clique em **Add New → Project** e importe o repositório `Projeto-Mae/lu-artes`.
2. Framework Preset: **Other**. Build Command e Output Directory: deixe em branco.
3. Clique em **Deploy**. Use o nome de projeto **luartes**: o site fica em `https://luartes.vercel.app`.
4. Domínio próprio: registre **luartes.com.br** em registro.br e adicione em **Settings → Domains** da Vercel.
