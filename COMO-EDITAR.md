# Como editar o site (professor)

Site da disciplina: https://alissonSCA.github.io/discreta-para-ia/

O site é um livro feito com o [Quarto](https://quarto.org/). Os textos ficam na pasta `livro/`, e o site gerado fica na raiz do repositório, que é a pasta publicada pelo GitHub Pages.

## Onde fica cada coisa

- `livro/aula-NN.qmd`: um capítulo por aula. No topo ficam os botões de materiais (apostila em PDF, slides, videoaula e apêndices) e, quando houver videoaula, o vídeo embutido. Depois vem o texto da apostila.
- `livro/index.qmd`: a página de apresentação.
- `livro/referencias.qmd`: a bibliografia.
- `livro/_quarto.yml`: a ordem dos capítulos e as cinco unidades.
- `livro/estilo.scss`: cores e aparência.
- `materiais/`: PDFs das apostilas, slides e gráficos interativos. Os capítulos apontam para esses arquivos.

## Como adicionar materiais

- **Arquivo novo:** envie para `materiais/slides/`, `materiais/listas/` ou `materiais/interativos/` e acrescente um botão no bloco `::: {.materiais}` do capítulo da aula, seguindo o modelo dos botões que já estão lá.
- **Videoaula:** acrescente, como primeiro botão do capítulo, o link do Drive (troque `ID` pelo código do arquivo) e, abaixo do bloco `.materiais`, o vídeo embutido:

  ```markdown
  [<i class="bi bi-play-circle"></i> Videoaula](https://drive.google.com/file/d/ID/view){.mat .mat-video target="_blank"}

  ::: {.video-wrap}
  <iframe src="https://drive.google.com/file/d/ID/preview" allow="autoplay; fullscreen" allowfullscreen loading="lazy" title="Videoaula das aulas 14 e 15"></iframe>
  :::
  ```

- **Vídeos sugeridos nos slides:** todo vídeo que um slide indica (os slides "Apêndice N") também entra no capítulo da aula como `Apêndice 1`, `Apêndice 2`, na mesma ordem dos slides. Só o número, sem o título do vídeo.
- **Slide ou vídeo de mais de uma aula:** o link do slide, o vídeo e os apêndices ficam só na última dessas aulas. As aulas anteriores do grupo não ganham slide próprio: ficam só com a apostila. Exemplo: o slide das Aulas 14 e 15 (`materiais/slides/aula-14-15.html`) está só no capítulo da Aula 15.
- **Texto da aula:** edite o `.qmd` direto. Fórmulas entre `$...$`; destaques com `::: {.callout-tip title="Exemplo resolvido"}`, `.callout-warning` (Atenção) e `.callout-note` (Pratique).

## Como o site é atualizado

Ao fazer commit de qualquer mudança em `livro/` na `main`, a ação "Gerar o livro" (em `.github/workflows/livro.yml`) roda o Quarto e faz o commit do site gerado na raiz. O site atualiza 1 ou 2 minutos depois. Dá para fazer tudo pela própria interface do GitHub.

Para gerar no seu computador, instale o Quarto e rode, na raiz do repositório:

```bash
bash livro/publicar.sh
```

Para só ver o livro enquanto edita: `cd livro && quarto preview`.

## Avaliações

O repositório é público. **Não envie para cá os enunciados das provas nem os gabaritos.** Os capítulos 13 e 20 são guias de estudo; os enunciados vão para o Moodle no pacote do administrador, e os gabaritos ficam só com o professor.
