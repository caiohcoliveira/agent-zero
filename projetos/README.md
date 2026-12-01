# Projetos

Cada projeto deste repositório fica numa pasta própria aqui dentro, independente do Agent Zero (raiz do repositório) e dos outros projetos.

| Projeto | O que é | Entrega |
|---|---|---|
| [`video-mastercard-pa/`](video-mastercard-pa/) | Vídeo Mastercard PA: vídeo executivo animado "A Linha" (Performance Analytics), em HTML offline | [`apresentacao/`](video-mastercard-pa/apresentacao/) |
| [`apresentacao-embeddings/`](apresentacao-embeddings/) | Apresentação semivídeo sobre embeddings: slides com animações em loop infinito | [`apresentacao/`](apresentacao-embeddings/apresentacao/) |

## Como criar um projeto novo

1. Crie a pasta `projetos/<nome-do-projeto>/` (minúsculas e hífens).
2. Use, quando fizer sentido, a mesma estrutura do vídeo:

```
<nome-do-projeto>/
  README.md        o que é, como rodar e como montar
  .gitignore       o que fica fora do Git (arquivos grandes, licenças, segredos)
  src/             código-fonte
  data/            dados de entrada
  tools/           scripts de apoio (build, análise, conversões)
  docs/            roteiro, decisões, checkpoint de retomada
  apresentacao/    a entrega final (o que se abre ou se envia)
```

3. Acrescente uma linha na tabela acima.
