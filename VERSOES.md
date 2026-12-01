# Histórico documental — PsiConnect (AV3)

O trabalho foi desenvolvido entre **agosto e dezembro de 2026**. As versões anteriores foram produzidas em documentos de trabalho da equipe, fora do Git; o repositório foi criado na consolidação final, em 01/12/2026. Por isso, os commits do GitHub registram a publicação e as últimas correções, e este arquivo registra a evolução completa do projeto.

## Linha do tempo

| Data | Atividade |
|---|---|
| 18/08/2026 | Planejamento inicial do trabalho, dividido em oito etapas. |
| 03/09/2026 | Organização da documentação da PsiConnect em oito etapas. |
| 03/09/2026 | Estruturação do projeto acadêmico de Análise Orientada a Objetos. |
| 15/09/2026 | Finalização e aprovação do diagrama de contexto. |
| 15/09/2026 | Definição dos atores: Administrador, Psicólogo, Cliente/Paciente, Atendente e Serviço Externo de Notificação. |
| 25/09/2026 | Estudo dos requisitos e conceitos de modelagem orientada a objetos. |
| 25/09/2026 | Estudo da delimitação do sistema, generalização e documentação dos casos de uso. |
| 25/09/2026 | Revisão dos conceitos de diagramas de classes, casos de uso e sequência. |
| 19/10/2026 | Registro dos documentos das oito etapas já desenvolvidos. |
| 19/10/2026 | Conclusão do diagrama de contexto. |
| 19/10/2026 | Revisão dos diagramas e identificação de ajustes necessários. |
| 20/10/2026 | Conclusão do DER lógico e da modelagem de persistência. |
| 24/10/2026 | Aprovação do diagrama de atividades. |
| 29/10/2026 | Conclusão do diagrama de estados. |
| 31/10/2026 | Aprovação do diagrama de pacotes. |
| 31/10/2026 | Revisão do diagrama de componentes. |
| 28/11/2026 | Consolidação do dossiê de modelagem. |
| 30/11/2026 | Correção da herança, generalização, agregação e composição. |
| 30/11/2026 | Atualização da área de atuação dos psicólogos. |
| 30/11/2026 | Revisão do mapeamento objeto-relacional. |
| 30/11/2026 | Atualização da autoavaliação do processo. |
| 30/11/2026 | Consolidação do relatório de participação da equipe e do vídeo pitch. |
| 30/11/2026 | Atualização do README. |
| 01/12/2026 | Organização do pacote definitivo: dossiê de 71 páginas, 14 diagramas e 17 slides. |
| 01/12/2026 | Publicação no GitHub, novas gravações do pitch e preparação para a entrega acadêmica. |

## v1.0 — Modelagem inicial (18/08/2026 a 31/10/2026)
- Documento de visão, escopo, premissas, stakeholders e glossário.
- Requisitos funcionais e não funcionais, regras de negócio, histórias de usuário e critérios de aceite.
- Casos de uso com especificações dos casos críticos.
- Modelo de domínio, diagrama de objetos, DER, modelo relacional, dicionário de dados e mapeamento objeto-relacional.
- Diagramas de sequência, comunicação, atividades e estados; pacotes, componentes e implantação.
- Plano de qualidade, referências normativas e matriz de rastreabilidade.

## v2.0 — Revisão da equipe (28/11/2026 a 30/11/2026)
- Generalização (CadastroPessoa), agregação (Perfil–Permissao) e composição (Agendamento–Atendimento) explicitadas.
- Área de atuação profissional obrigatória no cadastro do psicólogo.
- Casos de uso UC-019, UC-020 e UC-021 incluídos.
- Unicidade condicional de agendamentos por disponibilidade (RN-015) e FK composta psicólogo × disponibilidade (RN-016).
- Quadro de autoavaliação do processo com sete campos.
- Relatório de participação e vídeo pitch concluídos.

## v3.0 — Revisão final de consistência (30/11/2026 a 01/12/2026)
**Diagramas regenerados**
- Classes: nome e status movidos para CadastroPessoa, que ganhou as operações alterarStatus() e estaAtivo(); Usuario passou a guardar apenas credenciais; Disponibilidade ganhou reservar().
- Casos de uso: «include» de UC-019 e UC-020 para UC-016; ator abstrato Usuário com generalização dos quatro atores humanos.
- Objetos: valores alinhados à tabela do dossiê e aos domínios de status.
- DER: coluna nome removida de USUARIO; FK composta e UNIQUE (id_disponibilidade, id_psicologo) explícitos.

**Dossiê**
- Especificações completas para os 21 casos de uso.
- Critérios de aceite CA-024 a CA-028, cobrindo todos os 21 RF.
- Seção 11.10: classes de projeto das interações, ligando as mensagens às operações de domínio, com explicação das mensagens de retorno.
- Justificativa do destinatário da notificação no modelo de classes.
- Dicionário de dados com domínios de valores e origem de cada coluna.
- Evolução das normas (ISO/IEC 9126 → 25010; ISO/IEC 15504 → família 330xx) e uso de cada norma no projeto.
- Plano de qualidade com critérios mensuráveis e a característica Flexibilidade.
- Matriz de rastreabilidade, revisão cruzada, autoavaliação e checklist atualizados.
- Link do repositório incluído nas seções 14.4 e 16.

**Pitch**
- Vídeo em 16:9, com os diagramas e slides na tela, sincronizados com a fala de cada apresentador.
- Novas gravações de Carlos (modelagem e arquitetura) e Stephanie (qualidade e conclusão), com explicação técnica do modelo.

**Repositório**
- README reescrito com a estrutura de pastas e os 14 diagramas.
- Relatório da equipe com quadro de atuação por etapa.
