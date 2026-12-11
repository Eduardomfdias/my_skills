# my_skills

Marketplace de plugins do Claude com as minhas skills.

As skills de terceiros não estão copiadas aqui: cada entrada em `.claude-plugin/marketplace.json` aponta para o repositório original, por isso as atualizações dos autores chegam sozinhas. Só as minhas skills vivem neste repositório, em `plugins/eduardo/`.

| Plugin | Origem | Skills |
| --- | --- | --- |
| eduardo | este repositório | kpi-proposed, kpi-maturity-review, verificar-escrita-ia |
| taste-skill | Leonxlnx/taste-skill | taste-skill |
| minimalist-ui | Leonxlnx/taste-skill-classics (skills/minimalist-skill) | minimalist-skill |
| industrial-brutalist-ui | Leonxlnx/taste-skill-classics (skills/brutalist-skill) | brutalist-skill |
| brandkit | Leonxlnx/imagegen-skills (skills/brandkit) | brandkit |
| stop-slop | hardikpandya/stop-slop | stop-slop |
| ui-ux-pro-max | nextlevelbuilder/ui-ux-pro-max-skill | ui-ux-pro-max |
| frontend-design | anthropics/claude-plugins-official | frontend-design |
| cmem-pro | thedotmack/claude-mem (cowork) | memória via cmem.ai |

## Instalar

claude.ai: Plugins, Adicionar, Adicionar marketplace, `Eduardomfdias/my_skills`. Ligar "Sync automatically".

Claude Code: `/plugin marketplace add Eduardomfdias/my_skills`

## Acrescentar uma skill

De terceiros: nova entrada no `marketplace.json` com `"source": { "source": "github", "repo": "dono/repo" }`. Para escolher só uma skill de um repositório com várias, usa `"source": { "source": "git-subdir", "url": "dono/repo", "path": "skills/nome" }` com `"strict": false` e `"skills": ["./"]` (o campo `skills` sozinho não filtra: a pasta `skills/` é sempre lida).

Minha: nova pasta em `plugins/eduardo/skills/<nome>/` com o `SKILL.md`.

Validar antes do push: `claude plugin validate .`

## Fora daqui

claude-mem (versão local): o nome é reservado, por isso adiciona-se direto o marketplace do autor, `thedotmack/claude-mem`. Só funciona no Claude Code. A versão para a app Claude é o cmem-pro, acima.
