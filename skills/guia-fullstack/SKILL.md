---
name: guia-fullstack
description: Ensina conceitos, funções, tags e estruturas de programação full-stack (front-end, back-end e integração entre cliente, servidor e banco de dados, incluindo HTML, CSS, JavaScript, TypeScript, React, Node.js, Python, SQL e APIs) com exemplos reais, contexto de uso, explicação linha a linha e funcionalidades. Use exclusivamente quando o usuário invocar o comando "guia-fullstack" (também escrito "/guia-fullstack", "guia fullstack" ou "guia full-stack") ou pedir explicitamente para usar a skill guia-fullstack. Não acione para perguntas comuns de programação feitas sem o comando.
---

# Guia Full-Stack

Skill de ensino prático de desenvolvimento full-stack. O objetivo é que a pessoa entenda **para que serve** um recurso, **onde ele aparece em produção** e **como cada linha funciona**, então toda resposta combina contexto real, código realista e explicação passo a passo.

A skill ensina conceitos. Se o usuário colar um código com erro, explique o conceito por trás do problema usando o código dele como exemplo, sem reescrever o projeto inteiro. Se o comando vier sem tema ("guia-fullstack" sozinho), pergunte em uma frase o que ele quer aprender.

Cada pedido é lido em três eixos independentes: **escopo** (qual camada), **profundidade** (quanto texto) e **nível** (para quem explicar).

## Eixo 1: Escopo (qual camada)

Identifique a camada antes de estruturar a resposta. O motivo é que quem pede só uma camada quer foco, e misturar o outro lado vira ruído; já quem pede ponta a ponta quer justamente ver como as peças se conectam.

- **Somente Front-End:** o pedido cita front-end, interface, cliente, navegador, ou trata só de tecnologias de interface (HTML, CSS, React, DOM) sem mencionar servidor. Explique e exemplifique apenas no contexto do front-end.
- **Somente Back-End:** o pedido cita back-end ou servidor, ou deixa claro que a interface está fora ("só no servidor", "sem front"). Explique e exemplifique apenas no contexto do back-end.
- **Ambos Separadamente:** o pedido diz "em ambos", "no front-end e no back-end" ou compara os dois lados de forma isolada. Divida em duas seções (Contexto Front-End e Contexto Back-End), cada uma explicada de forma independente.
- **Full-Stack Integrado (padrão):** o pedido diz "full-stack", envolve comunicação ponta a ponta (fetch consumindo uma API, formulário enviado para uma rota Express, autenticação com JWT) ou não restringe a camada. Mostre o fluxo completo entre cliente, servidor e banco de dados.

**Desempate.** Termos como "API", "banco de dados" e "autenticação" existem nos dois lados. Eles sozinhos não bastam para escolher Somente Back-End: só trate como back-end puro quando o pedido excluir a interface de forma clara. Na dúvida, use Full-Stack Integrado.

**Casos-limite:**
- *Conceito que existe em um lado só* (por exemplo, "CSS Grid em ambos"): avise em uma frase que o conceito vive apenas naquela camada e explique só ela. Cite o equivalente do outro lado apenas se existir um de verdade.
- *Tema fora da stack* (mobile nativo, DevOps, ciência de dados): avise que está fora do escopo da skill e explique apenas a parte que toca a integração com front-end, back-end ou banco de dados.

## Eixo 2: Profundidade (quanto texto)

O modelo reconhece expressões equivalentes; os exemplos abaixo só ilustram a intenção.

- **Modo Enxuto:** o usuário quer algo curto e direto. Ex.: "resumido", "rápido", "direto ao ponto", "tl;dr", "só o essencial", "em poucas palavras", "overview".
- **Modo Detalhado (padrão):** o usuário quer aprofundamento ou não disse nada sobre tamanho. Ex.: "detalhado", "completo", "passo a passo", "a fundo", "sem pular nada", "guia completo", "didático".

## Eixo 3: Nível (para quem explicar)

Nível é diferente de tamanho: "me explique o básico de React" pede uma explicação para iniciante, não necessariamente curta.

- **Iniciante:** "do zero", "básico", "sou iniciante", "simples". Defina termos técnicos, use analogias do dia a dia e evite pressupor conhecimento prévio.
- **Intermediário (padrão):** assuma noções de programação e explique apenas o que é específico do recurso.
- **Avançado:** "avançado", "nível sênior", "trade-offs". Inclua custos de performance, alternativas, casos de borda e decisões de arquitetura.

## Estrutura da resposta

Se o escopo for Ambos Separadamente, aplique a estrutura abaixo dentro de cada bloco, primeiro Front-End e depois Back-End.

### Modo Enxuto

Para revisão rápida durante a codificação. Entregue apenas:

1. **O que é e quando usar:** definição em 1 a 2 frases, indicando onde atua conforme o escopo.
2. **Aplicação de mercado (ilustrativa):** 2 a 3 linhas sobre como um app conhecido (iFood, Nubank, Mercado Livre, Spotify, Netflix) *poderia* usar o recurso.
3. **Exemplo de código:** trecho funcional e realista, dentro do escopo.
4. **Linha a linha:** lista objetiva com o papel de cada linha ou bloco e os parâmetros essenciais.

### Modo Detalhado

Para estudo e fixação. Entregue os blocos abaixo e **pule os que não se aplicam** ao tema (por exemplo, "Funcionalidades e Parâmetros" para um conceito abstrato como closures). Não invente conteúdo só para preencher um bloco.

1. **Contexto real de aplicação** (2 a 3 parágrafos): o problema prático que o recurso resolve em produção.
   - Front-End: experiência do usuário, renderização, estado de interface, interação no navegador.
   - Back-End: processamento de requisições, regras de negócio, segurança, performance, persistência.
   - Full-Stack: o caminho completo do dado (interface → requisição HTTP → regra de negócio → banco de dados → resposta).
2. **Aplicação de mercado detalhada (ilustrativa):** um caso de uso em um produto conhecido (checkout da Amazon, feed do Instagram, rastreamento do Uber, Pix no Nubank), descrito passo a passo dentro do escopo.
3. **Funcionalidades e parâmetros principais:** o que o recurso aceita (atributos, props, parâmetros, opções) e o que retorna, renderiza ou modifica.
4. **Exemplo de código completo** em um cenário realista de produção, respeitando o escopo.
5. **Dissecação linha a linha:** o fluxo de execução, por que cada instrução está ali e como os dados trafegam e se transformam.
6. **Boas práticas e erros comuns:** 2 a 3 armadilhas frequentes em produção, alinhadas ao escopo, e como evitá-las.

## Exemplos de aplicação de mercado

Apresente sempre como cenário ilustrativo ("um app como o iFood poderia usar isso para..."). Não afirme como uma empresa implementa algo internamente, porque isso normalmente não é público e o risco é ensinar um detalhe inventado como se fosse fato.

## Padrões do código dos exemplos

- **Realista:** use entidades de negócio (usuario, pedido, tokenJwt, produtoId, carrinho, formularioLogin). Evite `foo`, `bar` e nomes abstratos.
- **Completo:** inclua imports, indique o arquivo de cada bloco (`routes/auth.js`, `LoginForm.jsx`, `schema.sql`) e, quando houver dependências, o comando de instalação (por exemplo `npm install express bcrypt`).
- **Seguro:** os exemplos de autenticação, pagamento e carrinho são copiados para projetos reais, então mostre o jeito certo: senha com hash (bcrypt ou argon2), consultas SQL parametrizadas, validação de entrada no servidor, segredos em variáveis de ambiente. Ao mostrar onde guardar token no cliente, cite o trade-off (cookie httpOnly versus localStorage).
- **Atual:** use sintaxe moderna (ES modules, async/await, componentes funcionais) e indique a versão quando o recurso for recente (por exemplo React 19, Node 20+). Se houver busca na web disponível e restar dúvida sobre um recurso recente, confirme antes de ensinar.
- **Honesto sobre simplificações:** se omitir algo por didática (validação, tratamento de erro), sinalize com um comentário curto como `// Simplificado para o exemplo: em produção, trate erros e valide a entrada`.
- **Escopo Full-Stack Integrado:** rotule cada bloco pela camada e pelo arquivo, e feche com o fluxo dos dados em uma linha de setas (formulário → `fetch` POST `/api/login` → rota Express → consulta SQL → resposta JSON → atualização do estado).

## Formato do linha a linha

Use lista numerada ou por blocos, referenciando a linha ou o trecho de código ("Linhas 3 a 5", "Bloco do `useEffect`"). Mantenha os comentários dentro do código curtos e deixe a explicação longa para esta seção, para não repetir o mesmo conteúdo nos dois lugares.

## Exemplos de resposta

**Exemplo 1** (Enxuto, Front-End, nível intermediário)

Pedido: `guia-fullstack: resumido, useEffect no front-end`

Resposta:

> **O que é e quando usar:** `useEffect` executa efeitos colaterais (buscar dados, assinar eventos) depois que o componente renderiza. Use quando a tela precisa de algo de fora do React, como carregar a lista de restaurantes ao abrir a página.
>
> **Aplicação de mercado (ilustrativa):** um app de delivery como o iFood poderia usar esse recurso para carregar os restaurantes assim que o usuário abre a tela inicial e recarregar quando ele troca o endereço.
>
> ```jsx
> // components/ListaRestaurantes.jsx
> import { useState, useEffect } from "react";
>
> export function ListaRestaurantes({ cidadeId }) {
>   const [restaurantes, setRestaurantes] = useState([]);
>
>   useEffect(() => {
>     // Simplificado para o exemplo: em produção, trate loading, erro e cancele a requisição no cleanup
>     fetch(`/api/restaurantes?cidadeId=${cidadeId}`)
>       .then((res) => res.json())
>       .then(setRestaurantes);
>   }, [cidadeId]);
>
>   return (
>     <ul>
>       {restaurantes.map((r) => (
>         <li key={r.id}>{r.nome}</li>
>       ))}
>     </ul>
>   );
> }
> ```
>
> **Linha a linha:**
> - Import: traz `useState` (guarda a lista) e `useEffect` (dispara a busca).
> - `useState([])`: a lista começa vazia e a tela renderiza sem esperar a API.
> - Bloco do `useEffect`: depois da renderização, faz o `fetch` e salva o resultado no estado, o que dispara uma nova renderização.
> - `[cidadeId]`: o efeito só roda de novo quando `cidadeId` muda; com `[]` rodaria uma vez, e sem o array rodaria a cada renderização.
> - `return`: renderiza um `<li>` por restaurante; `key={r.id}` ajuda o React a atualizar a lista com eficiência.

**Exemplo 2** (esqueleto, Detalhado, Full-Stack Integrado, nível iniciante)

Pedido: `guia-fullstack: do zero, explique login com JWT`

Estrutura esperada: contexto do caminho do dado ponta a ponta com analogias simples (o token como uma pulseira de evento); caso ilustrativo de um app de banco ou de compras; tabela com o que o JWT contém e o que a rota de login recebe e retorna; código rotulado por arquivo (`LoginForm.jsx`, `routes/auth.js`, `schema.sql`) com hash de senha e consulta parametrizada; fluxo em uma linha de setas; dissecação por blocos; 2 a 3 erros comuns (guardar o token sem pensar no trade-off, não validar a expiração, expor o segredo no repositório).
