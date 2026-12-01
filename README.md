# guia-fullstack

Skill para o Claude que ensina programação full-stack **por desafios**: em vez de entregar código pronto, ela explica o conteúdo, propõe um cenário real e dá dicas para você mesmo escrever o código. Depois revisa o que você fez e só mostra a resposta se você pedir.

Cobre HTML, CSS, JavaScript, TypeScript, React, Node.js, Python, SQL e APIs, no front-end, no back-end e na integração entre os dois.

O objetivo é explicar, ensinar e fixar o conteúdo pedido, com textos e códigos curtos e sem informação que fuja do assunto.

## Como funciona

| Etapa | Quando acontece | O que a skill entrega |
|---|---|---|
| **1. Apresentação** | Você chama a skill | Contexto real de uso, aplicação em um app conhecido (ilustrativa), funcionalidades e boas práticas, um cenário-desafio e dicas. **Sem código.** |
| **2. Revisão** | Você envia o código que escreveu | O que está certo, o que está errado e como corrigir, **sem entregar a solução**. Você ajusta e reenvia quantas vezes quiser. |
| **3. Resolução** | Você diz que não conseguiu e pede a resposta | O código resposta funcionando, curto, com explicação linha a linha. |

Depois que a skill é chamada, o fluxo continua na mesma conversa: você não precisa repetir o comando ao enviar seu código ou pedir a resposta.

Exemplo de conversa:

```text
Você:  guia-fullstack: resumido, useEffect no front-end
Skill: explica o conceito, propõe um cenário real e dá dicas (sem código)
Você:  [envia o código que escreveu]
Skill: aponta o que está certo, o que está errado e como corrigir
Você:  não consegui, me manda a resposta
Skill: envia o código funcionando, com explicação linha a linha
```

## Ajustes do pedido

Cada pedido é lido em três eixos independentes:

| Eixo | Opções | Como escolher |
|---|---|---|
| **Escopo** | Somente front-end, somente back-end, ambos separadamente, full-stack integrado (padrão) | Pela camada que você citar. Na dúvida, mostra o fluxo completo |
| **Profundidade** | Enxuta ou detalhada (padrão) | Com palavras como "resumido", "rápido" ou "completo", "passo a passo" |
| **Nível** | Iniciante, intermediário (padrão) ou avançado | Com expressões como "do zero", "sou iniciante" ou "avançado". Quanto mais avançado, menos guiadas são as dicas |

O código resposta usa entidades reais (usuário, pedido, carrinho, token JWT) e segue boas práticas de segurança: senha com hash, consultas SQL parametrizadas, validação no servidor e segredos em variáveis de ambiente. Quando algo é simplificado por didática, o código avisa em um comentário.

Os casos de uso de apps conhecidos (iFood, Nubank, Mercado Livre etc.) são sempre cenários ilustrativos, não descrições da implementação interna dessas empresas.

## Como usar

A skill só é acionada quando você a chama pelo nome: `guia-fullstack` (também vale `/guia-fullstack`, `guia fullstack` ou `guia full-stack`). Perguntas de programação feitas sem o comando não a acionam.

Exemplos de pedidos:

```text
guia-fullstack: resumido, useEffect no front-end
guia-fullstack: do zero, explique login com JWT
guia-fullstack: validação de formulário no front-end e no back-end separadamente
guia-fullstack: avançado, consultas parametrizadas em Node.js com SQL
```

Se você já quiser o código de cara, peça de forma explícita (por exemplo, "com o código pronto") e a skill pula direto para a resposta.

## Instalação

### Claude Code, como plugin

```text
/plugin marketplace add SEU-USUARIO/guia-fullstack
/plugin install guia-fullstack@guia-fullstack-skills
```

Skills instaladas por plugin ganham o nome do plugin como prefixo, então o comando pode aparecer como `/guia-fullstack:guia-fullstack`.

### Claude Code, manualmente

```bash
git clone https://github.com/SEU-USUARIO/guia-fullstack.git
cp -r guia-fullstack/skills/guia-fullstack ~/.claude/skills/
```

Isso instala a skill para todos os seus projetos. Para usá-la em um projeto específico, copie a pasta para `.claude/skills/` dentro dele. Se a pasta `~/.claude/skills/` não existia antes de abrir o Claude Code, reinicie-o.

### Pela CLI da comunidade

```bash
npx skills add SEU-USUARIO/guia-fullstack
```

### Claude.ai

Baixe o arquivo `guia-fullstack.skill` na aba **Releases** deste repositório. O passo a passo de instalação no app está na central de ajuda: https://support.claude.com

## Estrutura do repositório

```text
guia-fullstack/
├── .claude-plugin/
│   └── marketplace.json
├── skills/
│   └── guia-fullstack/
│       └── SKILL.md
├── README.md
└── LICENSE
```

## Contribuindo

Sugestões e correções são bem-vindas: abra uma issue descrevendo o pedido que você fez, o que a skill respondeu e o que você esperava.

## Licença

Veja o arquivo `LICENSE`.
