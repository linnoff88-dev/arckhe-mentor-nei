[![arckhe-mentor-nei — ARCKHÉ AI](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-mentor-nei/guia/)

# mentor-nei — piloto real do kit Mentor-Especialista

Mentor no Claude Code que ensina **no método do Nei Maldaner (ARCKHÉ AI)**: usar Claude Code e agentes de IA na prática, construindo junto. Foi gerado com o kit **[linnoff88-dev/mentor-especialista](https://github.com/linnoff88-dev/arckhe-mentor-especialista)** e serve de **exemplo real completo**: acervo, wiki, regras com citação, testes e o diário do piloto.

> Copia o método, não a pessoa. O acervo é conteúdo público do próprio Nei (lives do canal [@linnoff88-devx](https://www.youtube.com/@linnoff88-devx) e guias em https://linnoff88-dev.github.io/arckhe-mentor-nei/guia/), publicado aqui com autorização dele.

## Números

| | |
|---|---|
| Fontes | 22 (14 lives + 8 guias) |
| Palavras | ~189 mil (legendas públicas + 1 transcrição local) |
| Wiki | 76 páginas, ~1.300 links (fontes, temas, princípios, métodos) |
| Regras | 10, todas ativas, 40 citações conferidas por script |
| Piloto | **5/5** critérios (4/5 até o portão de previsão do kit 1.3), nota 8 em "reconheço a pessoa nas regras" |

As regras mais fortes, pelo número de fontes: **conferir o resultado real antes de dizer "pronto"**, **definir o critério de pronto antes de começar**, **medir com e sem antes de acreditar** e **usar o menor custo que resolve**. Veja [`regras.md`](regras.md) e [`wiki/hot.md`](wiki/hot.md).

## Usar

```bash
git clone https://github.com/linnoff88-dev/arckhe-mentor-nei.git
cd mentor-nei
python3 tools/stats.py && python3 tools/validar_links.py && python3 tools/validar_citacoes.py
claude      # abra o Claude Code nesta pasta
```

Dentro do Claude Code:

```
/nei-ensina me ensina a fazer um hook Stop que bloqueia enquanto o TODO.md tiver itens abertos
/nei-revisa caminho/do/script.py
/nei-ingere https://linnoff88-dev.github.io/arckhe-mentor-nei/guia/<outro-guia/>/guia/
```

## O que olhar

- [`PILOTO-DIARIO.md`](PILOTO-DIARIO.md): tudo o que aconteceu em cada fase, o placar e as correções que viraram o kit 1.2
- [`testes/aceitacao/RESULTADOS.md`](testes/aceitacao/RESULTADOS.md): os 3 testes de aceitação e as evidências
- [`testes/respostas/`](testes/respostas/): lições reais do mentor (com Previsão → Saída real → Versão quebrada → Relatório)
- [`exemplos/hook-todo-stop/`](exemplos/hook-todo-stop/): o código que o mentor construiu no teste 1, incluindo a versão ingênua que entra em loop infinito
- [`FALHAS.md`](FALHAS.md): falhas de operação e a menor correção de cada uma

## Atualizar para a versão nova do kit

```bash
python3 ../mentor-especialista/novo-mentor.py --atualizar .
```

Licença MIT (código). O conteúdo de `raw/` pertence ao autor; é usado aqui para estudo.
