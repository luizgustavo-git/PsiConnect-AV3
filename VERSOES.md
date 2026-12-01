# Histórico documental — PsiConnect (AV3)

Registro das etapas e revisões dos artefatos. Complementa o histórico de commits do Git, que registra cada alteração de arquivo.

## v1.0 — Modelagem inicial
- Documento de visão, escopo, premissas, stakeholders e glossário.
- Requisitos funcionais e não funcionais, regras de negócio, histórias de usuário e critérios de aceite.
- Casos de uso com especificações dos casos críticos.
- Modelo de domínio, diagrama de objetos, DER, modelo relacional, dicionário de dados e mapeamento objeto-relacional.
- Diagramas de sequência, comunicação, atividades e estados; pacotes, componentes e implantação.
- Plano de qualidade, referências normativas e matriz de rastreabilidade.

## v2.0 — Revisão da equipe
- Generalização (CadastroPessoa), agregação (Perfil–Permissao) e composição (Agendamento–Atendimento) explicitadas.
- Área de atuação profissional obrigatória no cadastro do psicólogo.
- Casos de uso UC-019, UC-020 e UC-021 incluídos.
- Unicidade condicional de agendamentos por disponibilidade (RN-015) e FK composta psicólogo × disponibilidade (RN-016).
- Quadro de autoavaliação do processo com sete campos.
- Relatório de participação e vídeo pitch concluídos.

## v3.0 — Revisão final de consistência (30/11/2026)
**Diagramas regenerados**
- Classes: nome e status movidos para CadastroPessoa, que ganhou as operações alterarStatus() e estaAtivo(); Usuario passou a guardar apenas credenciais; Disponibilidade ganhou reservar().
- Casos de uso: «include» de UC-019 e UC-020 para UC-016; ator abstrato Usuário com generalização dos quatro atores humanos.
- Objetos: valores alinhados à tabela do dossiê e aos domínios de status.
- DER: coluna nome removida de USUARIO; FK composta e UNIQUE (id_disponibilidade, id_psicologo) explícitos.

**Dossiê**
- Especificações completas para os 21 casos de uso.
- Critérios de aceite CA-024 a CA-028, cobrindo todos os 21 RF.
- Seção 11.10: classes de projeto das interações, ligando as mensagens às operações de domínio.
- Dicionário de dados com domínios de valores e origem de cada coluna.
- Evolução das normas (ISO/IEC 9126 → 25010; ISO/IEC 15504 → família 330xx) e uso de cada norma no projeto.
- Plano de qualidade com critérios mensuráveis e a característica Flexibilidade.
- Matriz de rastreabilidade, revisão cruzada, autoavaliação e checklist atualizados.

**Repositório**
- README reescrito com a estrutura de pastas e os 14 diagramas.
- Relatório da equipe com quadro de atuação por etapa.
