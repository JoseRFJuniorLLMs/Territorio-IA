# Território-IA — Gestão de Comunidades e Localidades

Sistema da **Prefeitura Digital de Eirunepé** (catálogo de sistemas municipais).

**Status:** sistema feito — um dos 12 sistemas novos da plataforma (`plataforma/sistemas` do SIAFIC-IA), rota `/territorio` no painel único. Este repositório guarda só a documentação pública; o código fica no repositório da plataforma. Sem alegação de contratação ou validação formal com a Prefeitura.

## Estado atual (01/01/2027)

- **Onde vive:** é um dos 12 sistemas novos da plataforma, em `plataforma/sistemas` do SIAFIC-IA — comunidades e localidades. Abre pelo painel único, na rota `/territorio`, com um login para todos os 12.
- **Pilha de verdade:** FastAPI, PostgreSQL (banco `prefeitura`, um esquema por sistema, com usuário próprio que só grava no seu) e React com o visual do EscolaIA, BRASMASTER no rodapé.
- **O que já funciona:** cadastros, situações, regras, indicadores e relatórios da área; perfis consulta, operador e gestor (quem registra não aprova); auditoria; nada é apagado, só arquivado com motivo.
- **O que ainda é plano:** conferir as regras com a secretaria responsável, ligar as integrações oficiais e o aplicativo de campo sem internet. A lista de módulos desta documentação é o escopo de referência — nem tudo está necessariamente implantado.
- **Demonstração:** pelo painel único da plataforma, com dados fictícios (acesso interno; nenhum endereço público é publicado neste repositório).

> **O sistema já existe:** um dos 12 sistemas novos da plataforma (`plataforma/sistemas` do SIAFIC-IA), rota `/territorio` no painel único. Este repositório é a documentação pública dele; o código não é copiado para cá.

## Objetivo

manter informações territoriais e de infraestrutura sobre comunidades urbanas, rurais e ribeirinhas para planejamento municipal.

## Problema que resolve

dados territoriais dispersos e dificuldade de planejar cobertura de serviços públicos.

## Público-alvo

Planejamento, secretarias finalísticas e equipes de campo.

## Módulos e funcionalidades

- cadastro de localidades e comunidades;
- equipamentos e serviços disponíveis;
- acessibilidade e meios de deslocamento;
- levantamentos de infraestrutura;
- histórico de visitas técnicas;
- mapas e indicadores territoriais;
- relatórios de lacunas de atendimento;

## IA aplicável

consolidação de levantamentos e identificação de lacunas, com validação comunitária e institucional.

## Integrações previstas

Geoprocessamento-IA, Fluvial-IA, SaúdeIA, EscolaIA e Social-IA.

## Indicadores

a definir na validação de escopo (candidatos: tempo de atendimento, pendências por tipo, volume processado e satisfação do usuário).

## Princípios comuns

- **Segurança:** autenticação forte, autorização por perfil e princípio do menor privilégio.
- **LGPD:** finalidade, minimização, controle de acesso, retenção e rastreabilidade de dados pessoais.
- **Auditoria:** registro de ações administrativas relevantes, autoria, data/hora e histórico de alterações.
- **Interoperabilidade:** APIs documentadas e integração por padrões abertos sempre que possível.
- **Operação municipal:** suporte a conectividade limitada, contingência e sincronização quando aplicável.
- **IA responsável:** IA como apoio à classificação, busca, extração e elaboração de minutas; decisões administrativas permanecem sob responsabilidade de agentes públicos.
- **Acessibilidade:** interfaces responsivas, linguagem clara e compatibilidade com tecnologias assistivas.

## Dependências e decisões antes de implantar oficialmente

- Levantar sistemas já utilizados pela Prefeitura e contratos vigentes.
- Confirmar competências, fluxos, legislação municipal e responsáveis por cada processo.
- Definir quais módulos existentes serão ampliados, evitando duplicar funcionalidades do PIGP/SIAFIC-IA, Compras-IA, EscolaIA e SaúdeIA.
- Identificar integrações oficiais disponíveis e condições de acesso.
- Elaborar matriz de dados pessoais, bases legais, perfis de acesso e retenção.
- Definir requisitos de hospedagem, conectividade, suporte, continuidade e recuperação.
- Validar escopo, orçamento, contratação e critérios de aceite com a Administração.

## Documentação

- [Visão geral](docs/visao-geral.md)
- [Requisitos funcionais](docs/requisitos-funcionais.md)
- [Requisitos não funcionais](docs/requisitos-nao-funcionais.md)
- [Arquitetura proposta](docs/arquitetura-proposta.md)
- [Modelo de dados conceitual](docs/modelo-de-dados-conceitual.md)
- [Segurança, LGPD e auditoria](docs/seguranca-lgpd-auditoria.md)
- [Integrações](docs/integracoes.md)
- [Roadmap](docs/roadmap.md)

## Limites

A documentação descreve um sistema/área existente na plataforma BRASMASTER. Não afirma contratação, implantação oficial na Prefeitura nem atendimento a requisitos legais específicos de Eirunepé. Regras de negócio, legislação, integrações, custos e cronogramas dependem de levantamento e validação formal. Não substitui estudo técnico preliminar, termo de referência, análise jurídica, avaliação de impacto à proteção de dados ou processo de contratação pública.

---

**BRASMASTER**
<!-- Rodapé institucional exigido em todos os sistemas. CNPJ e contato: a inserir após confirmação — não inventar. -->
