<h1 align="center">Endpoints</h1>

---
_O **:id** na URL representam o numero da venda ou o numero do produto_

---



## Products

<details>
 <summary>Endpoints</summary>

### - O endpoint para listar produtos é acessível através do caminho GET (`/products`) e (`/products/:id`);

  - Através do caminho `/products`, todos os produtos são retornados;
  - Através do caminho `/products/:id`, apenas o produto com o `id` presente na URL é retornado;

---

### - O endpoint para cadastrar produtos é acessível através do caminho POST (`/products`);

<details>
 <summary>O corpo da requisição deverá seguir o formato abaixo</summary>

```json
  {
    "name": "ProdutoX"
  }
```
</details>

---

### - O endpoint para atualizar um produto é acessível através do caminho PUT (`/products/:id`)

<details>
 <summary>O corpo da requisição deverá seguir o formato abaixo</summary>

```json
  {
    "name": "ProdutoX"
  }
```
</details>

---

### - O endpoint capaz de trazer os produtos baseados na query é acessível através da URL GET (`/products/search?q=TERMODEBUSCA`)

---

### - O endpoint para deletar um produto é acessível através do caminho DELETE (`/products/:id`)

---

</details>

## Sales

<details>
 <summary>Endpoints</summary>

### - O endpoint para listar vendas é acessível através do caminho GET (`/sales`) e (`/sales/:id`);

  - Através do caminho `/sales`, todos as vendas são retornadas;
  - Através do caminho `/sales/:id`, apenas a venda com o `id` presente na URL é retornada;

---

### - O endpoint para cadastrar vendas é acessível através do caminho POST (`/sales`);
<details>
 <summary>O corpo da requisição deverá seguir o formato abaixo</summary>

```json
  [
    {
      "productId": 1,
      "quantity":1
    },
  ]
```
</details>

---

### - O endpoint para atualizar uma venda é acessível através do caminho PUT (`/sales/:id`);

<details>
 <summary>O corpo da requisição deverá seguir o formato abaixo</summary>

```json
  [
    {
      "productId": 1,
      "quantity":1
    },
  ]
```
</details>

---

### - O endpoint para deletar uma venda é acessível através do caminho DELETE (`/sales/:id`);

---

</details>








