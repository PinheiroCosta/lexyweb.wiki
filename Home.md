# Documentação para o Repositório lexyweb
## 📚 Para a cliente: Como editar o conteúdo do site  

A Wiki do projeto inclui:  
- Explicação de onde estão os arquivos de texto (Markdown);
- Como usar os shortcodes personalizados (foto, video, botao);
- Dicas de Markdown simples (títulos, listas, links);
- Como adicionar imagens e vídeos para a galeria;
- Link de contato direto com o desenvolvedor.

A cliente pode editar os arquivos diretamente na interface do GitHub, pela branch conteudo, com deploy automático após salvar.

## ⚙️ Para desenvolvedores: Fluxo técnico de CI/CD
Branches
- **conteudo**: exclusiva para a cliente editar textos e mídias.
- **main**: branch protegida usada para build e deploy.
- **gh-pages**: branch gerada automaticamente para o deploy do site.

### Workflows principais:
**.github/workflows/sync.yml**:  
> Disparado com push na branch conteudo.
#### Etapas:
- validate: valida YAML e Markdown (links).  
- sync-content: sincroniza arquivos permitidos para main.  
- auto-tag: cria tag semântica vX.Y.Z na main.  
- Dispara deploy.yml via API usando PAT_TOKEN.  
- sync-back-content: reflete atualizações da main de volta para conteudo.  

**.github/workflows/deploy.yml**:
> Disparado por push de tag v* ou via workflow_dispatch.
#### Etapas:
- Instala Zola
- Faz o build do site (saída: public/)
- Adiciona CNAME
- Publica no branch gh-pages via peaceiris/actions-gh-pages

### Secrets
- PAT_TOKEN: token pessoal com scopes repo e workflow usado para disparar o deploy.

### Regras de proteção
- A branch main é protegida e somente atualizada via CI.
- A branch conteudo aceita pushes diretos da cliente.

### Convenção de mensagens automáticas
- chore(content): sincroniza conteúdo da branch conteudo
- chore(content): mantém branch conteudo atualizada com a main

### Boas práticas
- Alterar somente arquivos permitidos pela cliente (content, static/uploads, etc)
- Toda alteração feita manualmente na main deve ser testada e versionada com tag apropriada
- Manter compatibilidade dos templates com conteúdo legível para leigos

### Futuras manutenções
#### Em caso de transferência do repositório para a cliente:
- Atualizar o PAT_TOKEN com token da conta dela
- Garantir permissões de Actions e Secrets na nova conta
- Verificar se deploy.yml continua funcional após a transferência
