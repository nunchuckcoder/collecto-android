# Atualizações da lista de cartas do Collecto

Aqui fica a correção à lista de cartas (cartas em falta, nomes errados), para atualizar a lista sem instalar uma versão nova da app.

## Como atualizar

1. Abre o ficheiro `atualizacao.json` e descarrega-o com o botão de descarregar ("Download raw file").
2. Na app: Definições › Atualizar lista de cartas › Escolher ficheiro.
3. A app mostra o que muda (cartas novas, nomes corrigidos). Toca em Atualizar.

O `atualizacao.json` tem sempre **todas** as correções feitas até hoje, não só a última: basta descarregar este ficheiro, mesmo que nunca tenhas atualizado antes. As quantidades, o histórico e as fotografias não mudam. A app não precisa de Internet para isto: só o navegador é que descarrega o ficheiro.

## Histórico

| Versão | Data | Correção |
|---|---|---|
| 8 | 07/12/2026 | Carta 279 da Futebol 2013/14 (Sporting): o nome passa a Cédric, como está na carta. |
| 7 | 04/12/2026 | Junta a carta 240 (Irankunda, Sporting, Express) à Ídolos 2026/27. |

## Para quem mantém a lista

1. Faz a correção no catálogo da app, `app/src/main/assets/catalog.json`, e sobe o `version` em 1.
2. Gera o ficheiro de atualização, que junta tudo o que mudou desde o catálogo de base (`base/catalog-v6.json`, o mais antigo que alguém pode ter instalado):
   ```sh
   python3 tools/gerar_atualizacao.py "Última correção: ..."
   python3 tools/validate_catalog.py catalogo/atualizacao.json
   ```
3. Acrescenta uma linha ao histórico acima e publica no GitHub a pasta `catalogo/` e o `catalog.json`.

A chave de cada carta é coleção + clube + número + variante: para corrigir um nome, mantém estes quatro valores e muda só o `name`. Uma atualização só acrescenta ou corrige cartas; nunca tira nenhuma. Não mexas no `base/catalog-v6.json`.
