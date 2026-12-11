# Inventário Europa

Sistema do suporte de TI do CESAR para controlar equipamentos (Macs, iPhones, iPads e monitores), colaboradores, máquinas secundárias, solicitações do Zeev, licenças de software e as tarefas da equipe.

## Estrutura

| Caminho | O que é |
|---|---|
| `public/index.html` | A aplicação inteira (HTML, CSS e JavaScript, sem etapa de build) |
| `firestore.rules` | Regras de segurança do banco: quem lê, quem edita e o que não pode ser apagado |
| `firebase.json` | Configuração do Firebase Hosting e das regras |
| `.firebaserc` | Projeto Firebase usado no deploy |
| `docs/` | Documentação do projeto (roadmap no padrão CESAR) |

## Tecnologias

Preact com htm (via CDN), Firebase Authentication (login Google restrito a @cesar.org.br), Cloud Firestore (região São Paulo) e Firebase Hosting.

## Como publicar

Pré-requisitos: Node.js LTS, `npm install -g firebase-tools` e `firebase login` com uma conta que tenha acesso ao projeto.

```
firebase deploy --only hosting          # publica a página
firebase deploy --only firestore:rules  # publica as regras do banco
```

Para testar localmente antes do deploy:

```
firebase serve --only hosting
```

e abra http://localhost:5000.

## Acessos

Quem pode entrar fica na coleção `acessos` do Firestore, um documento por e-mail (em minúsculas) com o campo `papel`:

- `leitor`: só consulta.
- `editor`: consulta e altera equipamentos, colaboradores, Zeevs e tarefas.
- `admin`: também libera acessos e faz backup, pela página Administração.

O primeiro administrador é cadastrado pelo console do Firebase. Os demais, pela própria página.

## Licenças e Zeevs

- Cada licença tem programa, edição, assentos, prazo e expiração. A situação (ativa, vence em breve, vencida, fora de uso) é calculada pela data.
- As chaves ficam na coleção `licencas_chaves`, que só administradores leem e gravam.
- Quando um Zeev do tipo Licença é aprovado, cada licença ligada a ele ganha mais um ano a partir da expiração atual (ou da data da aprovação, se já venceu). Se o Zeev for cancelado, rejeitado ou a licença for desmarcada, a extensão é desfeita. O mesmo Zeev nunca estende a mesma licença duas vezes.

## Tarefas (kanban)

A página **Tarefas** organiza o trabalho da equipe em quatro colunas: **A fazer → Em andamento → Aguardando → Concluído**. As tarefas ficam na coleção `tarefas` do Firestore. Elas não podem ser apagadas, só arquivadas.

- **Processos padronizados.** Cada tarefa nasce de um processo, que já traz os passos (checklist), o prazo e a prioridade padrão:
  - Padronização de máquina
  - Abertura de Zeev
  - Ativação de AppleCare
  - Acompanhamento de chamado com o cliente
  - Reparo de máquina
  - Envio ou coleta de máquina
  - Entrada de colaborador e saída de colaborador
  - Licença de software
  - Suporte ao usuário
  - Inventário e mapeamento
  - Outra atividade

  A lista fica em `PROCESSOS`, no `index.html`.
- **Prioridade.** A tarefa é marcada como *urgente* e/ou *importante* (matriz de Eisenhower). A combinação vira urgência, impacto e prioridade na escala do GLPI (1 Muito baixa … 5 Muito alta), pela matriz padrão do GLPI:

  | Quadrante | Urgência | Impacto | Prioridade GLPI |
  |---|---|---|---|
  | Fazer agora (urgente e importante) | Alta | Alto | Alta |
  | Fazer agora + colaborador parado | Muito alta | Alto | Muito alta |
  | Agendar (importante, sem urgência) | Baixa | Alto | Média |
  | Resolver rápido (urgente, pouco importante) | Alta | Baixo | Média |
  | Quando der (nem um nem outro) | Baixa | Baixo | Baixa |

- **Quadro e matriz.** O quadro aceita arrastar e soltar no computador; no celular, a tarefa muda de coluna pela própria gaveta. A vista **Matriz** mostra as tarefas abertas nos quatro quadrantes.
- **Aguardando.** Ao mover para Aguardando, informe o motivo: Zeev, compras, cliente, assistência ou Apple, entrega ou outro. O card mostra há quantos dias está parado.
- **Ligações.** A tarefa pode apontar para um tombamento e para um Zeev. A ficha do equipamento lista as tarefas dele. O botão **Criar tarefa** aparece na ficha do equipamento e nos Zeevs em aberto.
- **Reparos.** O título sugerido segue o padrão "Reparo de Máquina <tombamento>" e, sem tombamento, usa o nome do colaborador.

### Ponte para o GLPI

Cada tarefa já guarda o que um chamado do GLPI precisa. A gaveta da tarefa mostra o chamado pronto e o botão **Copiar chamado**. Depois de aberto, o número do GLPI é ligado à tarefa (campo `glpi.id`).

O botão **Exportar para o GLPI** baixa `glpi-pendentes-AAAA-MM-DD.json`. O arquivo traz as tarefas abertas sem chamado, já no formato do `POST /apirest.php/Ticket`:

```json
{ "tarefaId": "t-…", "input": { "name": "…", "content": "…", "type": 1, "urgency": 4, "impact": 4, "priority": 4,
  "itilcategories_id": null, "_categoria_sugerida": "Hardware > Reparo", "_requerente": "…", "_tecnico_email": "…" } }
```

Desenho do agente (próxima etapa, ainda não implementado):

1. Ler no Firestore as tarefas com `glpi.id` vazio. Usar uma conta de serviço guardada fora do repositório, nunca no `index.html`.
2. Abrir sessão no GLPI (`GET /apirest.php/initSession`, com `App-Token` e `user_token` de um usuário técnico).
3. Converter `_categoria_sugerida` no `itilcategories_id` real e `_requerente`/`_tecnico_email` nos IDs de usuário (`_users_id_requester`, `_users_id_assign`).
4. Criar o chamado (`POST /apirest.php/Ticket`) e gravar o número devolvido em `tarefas/{id}.glpi`.
5. Encerrar a sessão (`killSession`).

Os campos que começam com `_` são só para o agente e não vão para o GLPI. As categorias são sugestões em texto até cruzarmos com a árvore de categorias do GLPI do CESAR.

## Correção de dados

Na página Administração, o painel **Correção de dados** (só administradores) permite:

- **Zerar reparos:** todo equipamento no fluxo de reparo (orçamento, aprovação, em reparo, pronto para retirada) volta para "No suporte", com o mesmo status. O defeito continua na ficha; assistência, O.S. e orçamento ficam no campo `reparoAnterior` e no histórico.
- **Ocultar aparelhos que não são MacBook:** marca o campo `emMapeamento` nos tipos escolhidos. Eles saem do inventário, do painel, das pendências e da busca, mas continuam no banco e no backup. O mesmo painel mostra de novo quando o mapeamento terminar.

## Dados

Os dados ficam no Firestore e **não** fazem parte deste repositório. Backups, planilhas e arquivos de importação têm dados pessoais de colaboradores e não devem ser versionados (ver `.gitignore`).

O ID do projeto Firebase foi definido na criação e não pode ser alterado.
