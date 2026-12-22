# Campeonatos de vôlei de areia

Projeto de estudo para ajudar um professor a conduzir um campeonato amador sem precisar montar tabelas no Excel ou calcular resultados no papel.

**Estado atual** — planejamento da V1. A aplicação ainda será implementada.

## Como o professor vai usar

1. Entrar com login e senha, criar o campeonato e escolher a categoria masculina, feminina ou mista.
2. Cadastrar os atletas pelo nome e escolher o formato.
3. Definir as regras, sortear ou montar os grupos e conferir os confrontos.
4. Lançar os placares e acompanhar a classificação até a definição dos campeões.

No **Rei/Rainha**, os parceiros mudam e cada atleta acumula seus próprios resultados. Em **Duplas**, os parceiros permanecem juntos da fase de grupos até as eliminatórias.

Atletas e visitantes poderão consultar resultados, classificação e estatísticas sem criar conta. Enquanto a aplicação rodar localmente, a consulta ficará disponível para quem tiver acesso ao servidor local.

## O que vamos estudar

Integrar uma interface React com uma API Laravel e um serviço de estatísticas em Python, usando PostgreSQL e Docker Compose. O GitHub guardará o histórico do projeto.

- [Regras e exemplos de classificação](REQUISITOS.md)
- [Arquitetura e fluxo dos dados](ARQUITETURA.md)

A primeira versão estará pronta quando o professor conseguir concluir um campeonato de cada formato sem recorrer a uma planilha para calcular a classificação.
