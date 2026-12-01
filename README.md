# Seu professor particular de conceitos e aplicações reais

Skill para o Claude que ensina programação full-stack de forma prática: cada resposta combina contexto real de uso, código realista e explicação linha a linha.

Cobre HTML, CSS, JavaScript, TypeScript, React, Node.js, Python, SQL e APIs, tanto no front-end quanto no back-end e na integração entre os dois.

## O que ela faz

Cada pedido é lido em três eixos independentes:

| Eixo | Opções | Como escolher |
|---|---|---|
| **Escopo** | Somente front-end, somente back-end, ambos separadamente, full-stack integrado (padrão) | Pela camada que você citar. Na dúvida, mostra o fluxo completo |
| **Profundidade** | Enxuto ou detalhado (padrão) | Com palavras como "resumido", "rápido" ou "completo", "passo a passo" |
| **Nível** | Iniciante, intermediário (padrão) ou avançado | Com expressões como "do zero", "sou iniciante" ou "avançado" |

Os exemplos de código usam entidades reais (usuário, pedido, carrinho, token JWT) e seguem boas práticas de segurança: senha com hash, consultas SQL parametrizadas, validação no servidor e segredos em variáveis de ambiente. Quando algo é simplificado por didática, o código avisa em um comentário.

Os casos de uso de apps conhecidos (iFood, Nubank, Mercado Livre etc.) são sempre cenários ilustrativos, não descrições da implementação interna dessas empresas.

## Como usar

A skill só é acionada quando você a chama pelo nome: `guia-fullstack` (também vale `/guia-fullstack`, `guia fullstack` ou `guia full-stack`). Perguntas de programação feitas sem o comando não a acionam.

Exemplos:

```text
guia-fullstack: resumido, useEffect no front-end
guia-fullstack: do zero, explique login com JWT
guia-fullstack: validação de formulário no front-end e no back-end separadamente
guia-fullstack: avançado, consultas parametrizadas em Node.js com SQL
```

## Instalação

### Claude Code, como plugin

```text
/plugin marketplace add williamvalgas-cmd/guia-fullstack
/plugin install guia-fullstack@guia-fullstack-skills
```

Skills instaladas por plugin ganham o nome do plugin como prefixo, então o comando pode aparecer como `/guia-fullstack:guia-fullstack`.

### Claude Code, manualmente

```bash
git clone https://github.com/williamvalgas-cmd/guia-fullstack.git
cp -r guia-fullstack/skills/guia-fullstack ~/.claude/skills/
```

Isso instala a skill para todos os seus projetos. Para usá-la em um projeto específico, copie a pasta para `.claude/skills/` dentro dele. Se a pasta `~/.claude/skills/` não existia antes de abrir o Claude Code, reinicie-o.

### Pela CLI da comunidade

```bash
npx skills add williamvalgas-cmd/guia-fullstack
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
