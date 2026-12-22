# Requisitos da V1 • Vôlei de areia

[Visão geral](README.md) · [Arquitetura](ARQUITETURA.md)

## Quem pode fazer o quê

| Acesso | Permissões |
| --- | --- |
| Organizador com login e senha | Criar e configurar seus campeonatos, cadastrar atletas, montar o chaveamento, registrar e corrigir placares. |
| Público, inclusive atletas, sem login | Consultar confrontos, placares, classificação e estatísticas. |

O organizador informa o nome e o gênero de cada atleta. O cadastro de um atleta independe de uma conta de acesso.

## Regras comuns

- **Categorias** — masculina, feminina e mista. Na mista, cada dupla reúne um homem e uma mulher.
- **Chaveamento** — o organizador pode sortear, distribuir os participantes manualmente ou ajustar o sorteio antes do início. O sistema gera os confrontos a partir dessa distribuição.
- **Partidas** — o organizador configura a pontuação por campeonato e pode ajustá-la por fase. Por exemplo, grupos em set único de 18 e final em melhor de três, com sets de 21 e terceiro de 15 se houver empate em sets. A diferença mínima para vencer e o teto de pontos são configuráveis.
- **Correção** — o placar corrigido substitui o anterior. O sistema recalcula a classificação e atualiza confrontos futuros ainda não iniciados. Se uma partida já disputada for afetada, avisa o organizador antes de alterar o chaveamento.

## Rei/Rainha

O organizador distribui atletas individuais. Os parceiros se alternam a cada rodada, respeitando a categoria. Cada atleta recebe os pontos marcados e sofridos pela dupla que integrou naquela partida.

O organizador escolhe o critério principal e a ordem dos desempates. O maior valor fica à frente em cada comparação.

| Critério | Como calcular por atleta |
| --- | --- |
| Vitórias | Contar as partidas vencidas. |
| Saldo | Subtrair os pontos sofridos dos pontos marcados. |
| Pontos | Somar todos os pontos marcados, inclusive nas derrotas. |

Nas categorias masculina e feminina, vence um atleta. Na mista, a classificação é separada por gênero e há um rei e uma rainha.

### Exemplo com quatro atletas da mesma categoria

| Rodada | Dupla 1 | Placar | Dupla 2 |
| --- | --- | --- | --- |
| 1 | A e B | 18 × 15 | C e D |
| 2 | A e C | 16 × 18 | B e D |
| 3 | A e D | 18 × 12 | B e C |

Com **pontos** como primeiro critério, a classificação fica assim.

| Atleta | Vitórias | Pontos | Sofridos | Saldo |
| --- | ---: | ---: | ---: | ---: |
| A | 2 | 52 | 45 | +7 |
| D | 2 | 51 | 46 | +5 |
| B | 2 | 48 | 49 | -1 |
| C | 0 | 43 | 54 | -11 |

A vence com 18 + 16 + 18 = 52 pontos. Se o primeiro critério fosse vitórias, A, D e B empatariam. Com saldo como desempate, A também venceria.

## Duplas fixas

1. O organizador cadastra as duplas e define o número de grupos e de classificados por grupo. Os grupos podem ter tamanhos diferentes.
2. As duplas jogam dentro do grupo. O sistema aplica os critérios de classificação e desempate na ordem escolhida pelo organizador.
3. O sistema monta as eliminatórias com as classificadas. A vencedora de cada confronto avança e a vencedora da final é campeã.

## Estatísticas públicas

Mostrar partidas disputadas, vitórias, derrotas, pontos marcados, pontos sofridos e saldo. A unidade de comparação é o atleta no Rei/Rainha e a dupla no formato fixo.

## Limites da primeira versão

O autocadastro do atleta fica para uma etapa futura. Gestão de arenas, quadras, árbitros, agendas, pagamentos e notificações ficam fora da V1.

Ainda falta definir como resolver um empate após todos os critérios e como equilibrar as rodadas do Rei/Rainha quando houver folgas. O exemplo de quatro atletas serve para testar a conta, sem limitar o tamanho dos grupos.
