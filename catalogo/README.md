# Atualizações da lista de cartas do Collecto

Aqui ficam as correções à lista de cartas (cartas em falta, nomes errados). Servem para atualizar a lista sem instalar uma versão nova da app.

## Como atualizar

1. Descarrega o ficheiro mais recente desta pasta (o da data mais recente): abre-o e usa o botão de descarregar ("Download raw file").
2. Na app: Definições › Atualizar lista de cartas › Escolher ficheiro.
3. A app mostra o que muda (cartas novas, nomes corrigidos). Toca em Atualizar.

As quantidades, o histórico e as fotografias não mudam. A app não precisa de Internet para isto: só o navegador é que descarrega o ficheiro.

## Ficheiros

| Ficheiro | Versão | O que muda |
|---|---|---|
| `correcao-2026-12-04.json` | 7 | Junta a carta 240 (Irankunda, Sporting) à Ídolos 2026/27. Já vem incluída na app a partir da 1.0.0. |

## Para quem mantém a lista

- Cada ficheiro novo leva só as coleções e as cartas que mudam, e `version` maior do que a anterior (a app avisa se o ficheiro for mais antigo do que a lista instalada).
- O campo `notes` é o texto curto que a app mostra antes de aplicar.
- A chave de cada carta é coleção + clube + número + variante: para corrigir um nome, mantém estes quatro valores e muda só o `name`.
- Valida sempre antes de publicar: `python3 tools/validate_catalog.py catalogo/<ficheiro>.json`.
- A mesma correção entra no `app/src/main/assets/catalog.json` da versão seguinte da app.
