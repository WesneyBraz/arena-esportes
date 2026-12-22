# Arquitetura local da V1

[Visão geral](README.md) · [Regras do campeonato](REQUISITOS.md)

O Docker Compose executará os componentes localmente. A hospedagem externa pode ser decidida depois. A proposta é usar um único repositório no GitHub e uma única entrada pelo Nginx.

## Responsabilidades

| Componente | Responsabilidade |
| --- | --- |
| React + Vite | Exibir as telas do organizador e do público, enviar placares e mostrar os resultados das APIs. |
| Nginx | Encaminhar as requisições do navegador para a interface ou para a API correspondente. |
| PHP + Laravel | Autenticar o organizador, verificar permissões, validar placares, gerar confrontos, classificar e definir campeões. Gerenciar as migrations e as gravações. |
| PostgreSQL | Persistir campeonatos, regras, participantes, partidas e placares em volume local. |
| Python + FastAPI | Consultar dados esportivos com acesso somente de leitura e calcular as estatísticas públicas. |

## Caminho de um placar

1. O professor lança o resultado no React. O Nginx encaminha a requisição ao Laravel.
2. O Laravel verifica se o professor pode editar aquele campeonato e valida o resultado conforme a fase.
3. O Laravel grava o placar no PostgreSQL e recalcula a classificação oficial. O React exibe a tabela atualizada.
4. Ao abrir as estatísticas, o React consulta o FastAPI pelo Nginx. O Python lê os placares atuais e calcula os indicadores.

O campeonato pode continuar mesmo se o serviço de estatísticas estiver indisponível. A decisão sobre quem avança ou vence pertence ao Laravel.

## Organização proposta para o repositório

| Caminho | Conteúdo |
| --- | --- |
| `frontend/` | React e Vite |
| `api/` | Laravel e migrations |
| `estatisticas/` | Python e FastAPI |
| `nginx/` | Configuração das rotas |
| `compose.yaml` | Serviços, rede e volume do PostgreSQL |

O navegador acessa apenas o Nginx. A proposta é usar `/` para React, `/api/` para Laravel e `/estatisticas/` para FastAPI. O PostgreSQL fica na rede interna do Compose. As credenciais locais ficam fora do Git.

## Decisão importante para os dois formatos

Registrar quem jogou de cada lado em cada partida. Assim, ao trocar os parceiros no Rei/Rainha, os placares anteriores continuam ligados aos atletas corretos. Em Duplas, a mesma composição permanece durante o campeonato.
