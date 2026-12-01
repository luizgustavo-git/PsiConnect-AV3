# PsiConnect — AV3

Plataforma Integrada de Gestão para Psicólogos. Projeto acadêmico de modelagem orientada a objetos; o escopo é conceitual e não inclui aplicação implementada.

**Unijorge | Ciência da Computação | Análise Orientada a Objetos | Professor Celso Barreto**

## Objetivo
Modelar uma plataforma que organiza os processos administrativos de psicólogos de diferentes áreas: controle de acesso, cadastros, agenda, atendimentos administrativos, auditoria e notificações automáticas (inovação). O projeto não contém dados reais de pacientes; todos os exemplos são fictícios.

## Conteúdo do repositório
| Pasta / arquivo | Conteúdo |
|---|---|
| [01_Dossie](01_Dossie/) | [Dossiê em PDF](01_Dossie/PsiConnect%20Dossie.pdf) e [versão editável em Word](01_Dossie/PsiConnect%20Dossie.docx). |
| [02_Diagramas](02_Diagramas/) | Os 14 diagramas em PNG e PDF, com fonte editável. |
| [03_Equipe](03_Equipe/) | [Relatório da equipe](03_Equipe/PsiConnect_Relatorio_Equipe_Final.docx) com a função e a atuação de cada integrante por etapa. |
| [04_Pitch](04_Pitch/) | [Vídeo pitch](04_Pitch/PsiConnect%20Video%20Pitch.mp4) em 16:9, com os diagramas na tela, os [17 slides](04_Pitch/slides/) e o [roteiro com os tempos](04_Pitch/roteiro.md). |
| [VERSOES.md](VERSOES.md) | Histórico documental das etapas e revisões, complementar ao histórico de commits. |

## Diagramas
| Nº | Diagrama | Arquivos | Fonte editável |
|---|---|---|---|
| 01 | Contexto | [PNG](02_Diagramas/01_contexto.png) · [PDF](02_Diagramas/01_contexto.pdf) | [PlantUML](02_Diagramas/01_contexto.puml) |
| 02 | Casos de uso | [PNG](02_Diagramas/02_casos_uso.png) · [PDF](02_Diagramas/02_casos_uso.pdf) | [SVG](02_Diagramas/02_casos_uso.svg) |
| 03 | Classes de domínio | [PNG](02_Diagramas/03_classes.png) · [PDF](02_Diagramas/03_classes.pdf) | [SVG](02_Diagramas/03_classes.svg) |
| 04 | Objetos | [PNG](02_Diagramas/04_objetos.png) · [PDF](02_Diagramas/04_objetos.pdf) | [SVG](02_Diagramas/04_objetos.svg) |
| 05 | DER lógico | [PNG](02_Diagramas/05_der.png) · [PDF](02_Diagramas/05_der.pdf) | [SVG](02_Diagramas/05_der.svg) |
| 06 | Sequência — Criar agendamento (UC-010) | [PNG](02_Diagramas/06_sequencia_criar_agendamento.png) · [PDF](02_Diagramas/06_sequencia_criar_agendamento.pdf) | [PlantUML](02_Diagramas/06_sequencia_criar_agendamento.puml) |
| 07 | Sequência — Confirmar agendamento (UC-012) | [PNG](02_Diagramas/07_sequencia_confirmar_agendamento.png) · [PDF](02_Diagramas/07_sequencia_confirmar_agendamento.pdf) | [PlantUML](02_Diagramas/07_sequencia_confirmar_agendamento.puml) |
| 08 | Sequência — Registrar atendimento (UC-014) | [PNG](02_Diagramas/08_sequencia_registrar_atendimento.png) · [PDF](02_Diagramas/08_sequencia_registrar_atendimento.pdf) | [PlantUML](02_Diagramas/08_sequencia_registrar_atendimento.puml) |
| 09 | Comunicação — Criar agendamento | [PNG](02_Diagramas/09_comunicacao_criar_agendamento.png) · [PDF](02_Diagramas/09_comunicacao_criar_agendamento.pdf) | [PlantUML](02_Diagramas/09_comunicacao_criar_agendamento.puml) |
| 10 | Atividades — Criar agendamento | [PNG](02_Diagramas/10_atividades_criar_agendamento.png) · [PDF](02_Diagramas/10_atividades_criar_agendamento.pdf) | [PlantUML](02_Diagramas/10_atividades_criar_agendamento.puml) |
| 11 | Estados do agendamento | [PNG](02_Diagramas/11_estados_agendamento.png) · [PDF](02_Diagramas/11_estados_agendamento.pdf) | [PlantUML](02_Diagramas/11_estados_agendamento.puml) |
| 12 | Pacotes | [PNG](02_Diagramas/12_pacotes.png) · [PDF](02_Diagramas/12_pacotes.pdf) | [PlantUML](02_Diagramas/12_pacotes.puml) |
| 13 | Componentes | [PNG](02_Diagramas/13_componentes.png) · [PDF](02_Diagramas/13_componentes.pdf) | [PlantUML](02_Diagramas/13_componentes.puml) |
| 14 | Implantação | [PNG](02_Diagramas/14_implantacao.png) · [PDF](02_Diagramas/14_implantacao.pdf) | [PlantUML](02_Diagramas/14_implantacao.puml) |

Os arquivos `.puml` abrem no PlantUML. Os arquivos `.svg` podem ser editados em qualquer editor vetorial (Inkscape, draw.io/diagrams.net) ou em um editor de texto. Para ampliar um diagrama, abra o PDF ou o SVG.

## Equipe
- Luiz Gustavo Alcântara Couto
- Matheus Xavier Dantas
- Ryan Torres
- Carlos Henrique Conceição Santos da Cruz
- Tiago Guimarães Ferreira
- Stephanie Frias France

O vídeo pitch tem participação de Tiago (introdução, problema e solução), Carlos (modelagem e arquitetura) e Stephanie (qualidade e conclusão).

## Histórico do desenvolvimento
O trabalho foi desenvolvido entre agosto e dezembro de 2026. As versões anteriores foram produzidas em documentos de trabalho da equipe, e o repositório foi criado na consolidação final. A linha do tempo completa, com as datas de cada etapa, está em [VERSOES.md](VERSOES.md).

## Resumo da entrega
- Dossiê com 71 páginas: visão, requisitos (21 RF, 12 RNF, 18 RN, 17 US, 28 CA), 21 casos de uso especificados, modelo de domínio com 12 classes (uma abstrata), persistência com 13 tabelas, 14 diagramas, plano de qualidade ISO/IEC 25010:2023, matriz de rastreabilidade e autoavaliação do processo (ISO/IEC/IEEE 12207 e família ISO/IEC 330xx).
- Inovação: notificações automáticas de criação, confirmação e cancelamento de agendamentos, integradas de forma conceitual a um serviço externo.
- Vídeo pitch em MP4 (aproximadamente 5min52s).

Não há código executável nem instruções de instalação, pois o escopo da AV3 é a modelagem.
