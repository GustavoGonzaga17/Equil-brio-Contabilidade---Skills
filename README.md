# Equilíbrio Contabilidade: Skills e Plugins

Marketplace de plugins do escritório para o Claude.

## Instalação (Claude Code)

```
/plugin marketplace add GustavoGonzaga17/Equil-brio-Contabilidade---Skills
/plugin install slides-equilibrio@equilibrio-contabilidade
```

## Plugins

| Plugin | Skills | Para que serve |
|---|---|---|
| slides-equilibrio | slides-equilibrio | Slides no padrão visual do escritório |

## Como adicionar um plugin

1. Crie `plugins/<nome>/.claude-plugin/plugin.json`.
2. Crie `plugins/<nome>/skills/<skill>/SKILL.md`, com `name` e `description` no cabeçalho.
3. Registre o plugin em `.claude-plugin/marketplace.json`.
4. Se o `plugin.json` tiver `version`, aumente-a a cada alteração.

Não coloque no repositório dados de clientes, senhas ou chaves de API.
