# Projeto integrador — Planejador de rotas

## Ideia

Construir em C um planejador de rotas entre locais de um campus ou cidade. O sistema recebe locais e conexões com custos (distância ou tempo), permite consultar uma rota de menor custo e mantém informações dos locais por identificador.

É um projeto para desenvolver depois das unidades de grafos, heaps e hashing. Ele deve ser implementado por você; esta pasta registra o escopo inicial e não contém uma solução pronta.

## Estruturas e conceitos que podem ser aplicados

- Grafo ponderado com lista de adjacência para representar locais e vias.
- Fila de prioridade baseada em heap para processar os próximos locais candidatos.
- Hashing para localizar um local pelo nome ou identificador.
- Vetores para distâncias, predecessores e estados da busca.

## Entregas sugeridas

1. Definir o formato de entrada e documentar as estruturas escolhidas.
2. Carregar locais e conexões de um arquivo texto.
3. Implementar a consulta de rota de menor custo entre dois locais.
4. Exibir o custo total e a sequência de locais da rota.
5. Tratar entradas inválidas, locais inexistentes e ausência de rota.
6. Comparar, em uma entrada maior, a implementação com heap e uma versão simples sem fila de prioridade.

## Critérios para considerar concluído

- O programa compila com avisos habilitados e tem instruções de execução.
- Há exemplos pequenos de entrada e saída documentados.
- A rota retornada é válida e seu custo é a soma das conexões usadas.
- Casos sem rota, origem igual ao destino e nomes desconhecidos são tratados.
- O README explica a representação do grafo, a fila de prioridade, as complexidades e limitações.

## Organização futura

```text
projeto-integrador-planejador-de-rotas/
├── README.md
├── dados/
├── src/
└── docs/
```
