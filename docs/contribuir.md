# Como contribuir com a documentação

## Preparar o ambiente

Na raiz do repositório, com Python 3.11 ou superior:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

No Windows, ative o ambiente com `.venv\Scripts\activate`.

## Visualizar e validar

```bash
python -m mkdocs serve
```

Abra o endereço informado no terminal. O servidor atualiza o site quando os arquivos são alterados. Para gerar a versão estática e verificar a navegação, os links e as âncoras:

```bash
python -m mkdocs build --strict
```

O resultado fica em `site/`, ignorado pelo Git. Corrija os avisos antes de abrir o PR: o build em modo estrito falha quando encontra avisos.

## Organizar os arquivos

- Escreva as páginas em Markdown dentro de `docs/` e adicione cada página à seção `nav` de `mkdocs.yml`.
- Use links relativos para arquivos Markdown e anexos. O MkDocs converte os links das páginas para o endereço publicado.
- Guarde imagens e PDFs em `docs/assets/`. Contratos e evidências em YAML ou JSON também são copiados para o site.
- Mantenha o README da raiz como apresentação do repositório e a página `docs/index.md` como entrada do site.
- Siga a [Definition of Done](definition-of-done.md) e o [template de PR](https://github.com/AI-Lab-G5/documentacao/blob/main/.github/pull_request_template.md).

## Integração contínua e publicação

O workflow [Documentação](https://github.com/AI-Lab-G5/documentacao/blob/main/.github/workflows/docs.yml) instala as dependências e executa `mkdocs build --strict` nos pull requests e nos pushes para `main`. Nos pushes para `main`, publica o resultado no GitHub Pages. Também pode ser executado manualmente em `main` pelo GitHub Actions.

O GitHub Pages deste repositório está configurado para publicar por **GitHub Actions**. Em uma cópia do repositório, um administrador deve selecionar essa opção em **Settings → Pages → Build and deployment → Source**. A URL configurada é <https://ai-lab-g5.github.io/documentacao/>; ela estará disponível após um deploy bem-sucedido. Se o domínio ou nome do repositório mudar, atualize `site_url` em `mkdocs.yml`.

O workflow de documentação valida o site. As verificações da aplicação e da OpenAPI continuam no [CI existente](https://github.com/AI-Lab-G5/documentacao/blob/main/.github/workflows/ci.yml), que ainda contém etapas TODO.

Referências: [configuração do MkDocs](https://www.mkdocs.org/user-guide/configuration/) e [workflows do GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages).
