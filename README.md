# conceitos-APIs
Uma API é um conjunto de regras que permite que dois sistemas (programas, aplicações, sites) "conversem" entre si.
1. Web APIs (ou REST APIs)

As mais usadas hoje em dia.

Permitem que sistemas se comuniquem pela internet.

Exemplo: um aplicativo de clima que pega dados da previsão do tempo de outro site via API.

2. REST vs SOAP

REST: mais simples, usa URLs e HTTP (muito comum em aplicações modernas).

SOAP: mais formal, usa XML e padrões mais rígidos (ainda usado em sistemas corporativos).
exemplo
GET https://api.github.com/users/octocat
{
  "login": "octocat",
  "id": 583231,
  "public_repos": 8,
  ...
}
| Conceito                | O que significa?                                            |
| ----------------------- | ----------------------------------------------------------- |
| **Endpoint**            | Um endereço específico da API (`/users`, `/posts`, etc.)    |
| **Requisição**          | O que você envia para a API (GET, POST, etc.)               |
| **Resposta (Response)** | O que a API te devolve (normalmente em JSON)                |
| **Status Code**         | Código que mostra se deu certo (200), erro (404, 500, etc.) |
| **Autenticação**        | Algumas APIs exigem login/token para acesso                 |
| **Documentação**        | Manual da API — ensina como usá-la (como um guia de uso)    |
