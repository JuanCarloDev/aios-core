# Instalar Synkra AIOS em Qualquer Projeto

Cole este prompt em qualquer IA (Cursor, Claude Code, Kimi, ChatGPT, Windsurf, Cline, etc.) para instalar o AIOS no seu projeto.

---

## Prompt para copiar e colar

```
Instale o framework Synkra AIOS neste projeto. Execute os seguintes passos:

1. Verifique se Node.js >= 18 está instalado:
   node --version

2. Instale o AIOS no diretório atual:
   npx aios-core install

3. Se pedir confirmações, aceite os defaults.

4. Após instalação, verifique que foi criado:
   - .aios-core/ (framework com agentes, tasks, workflows)
   - .env (configuração de ambiente)

5. Rode o diagnóstico:
   npx aios-core doctor

O AIOS adiciona uma equipe de agentes IA ao projeto:
- @dev = desenvolvedor (implementa código)
- @qa = quality assurance (revisa e testa)
- @architect = arquiteto (desenha sistema)
- @pm = product manager (cria PRD)
- @sm = scrum master (cria stories)
- @po = product owner (gerencia backlog)
- @analyst = analista (pesquisa e briefing)
- @data-engineer = engenheiro de dados (banco de dados)
- @devops = devops (infraestrutura)

Comandos usam prefixo *:
- *help = lista comandos do agente ativo
- *develop {story} = implementa uma story
- *build {story} = build autônomo completo
- *review {story} = QA review
```

---

## Comando direto (sem prompt)

Se preferir rodar direto no terminal:

```bash
# Projeto novo
npx aios-core init meu-projeto

# Projeto existente
cd /caminho/do/projeto
npx aios-core install
```

---

## Links

- **GitHub**: https://github.com/SynkraAI/aios-core
- **NPM**: https://www.npmjs.com/package/aios-core
- **Site**: https://synkra.ai
- **Discord**: https://discord.gg/gk8jAdXWmj
