# Visão geral — Território-IA

**Status:** sistema feito — um dos 12 sistemas novos da plataforma (`plataforma/sistemas` do SIAFIC-IA), rota `/territorio` no painel único. Este repositório guarda só a documentação pública; o código fica no repositório da plataforma. Sem alegação de contratação ou validação formal com a Prefeitura.

## Estado atual (01/01/2027)

- **Onde vive:** é um dos 12 sistemas novos da plataforma, em `plataforma/sistemas` do SIAFIC-IA — comunidades e localidades. Abre pelo painel único, na rota `/territorio`, com um login para todos os 12.
- **Pilha de verdade:** FastAPI, PostgreSQL (banco `prefeitura`, um esquema por sistema, com usuário próprio que só grava no seu) e React com o visual do EscolaIA, BRASMASTER no rodapé.
- **O que já funciona:** cadastros, situações, regras, indicadores e relatórios da área; perfis consulta, operador e gestor (quem registra não aprova); auditoria; nada é apagado, só arquivado com motivo.
- **O que ainda é plano:** conferir as regras com a secretaria responsável, ligar as integrações oficiais e o aplicativo de campo sem internet. A lista de módulos desta documentação é o escopo de referência — nem tudo está necessariamente implantado.
- **Demonstração:** pelo painel único da plataforma, com dados fictícios (acesso interno; nenhum endereço público é publicado neste repositório).

## Objetivo

manter informações territoriais e de infraestrutura sobre comunidades urbanas, rurais e ribeirinhas para planejamento municipal.

## Problema que resolve

dados territoriais dispersos e dificuldade de planejar cobertura de serviços públicos.

## Público-alvo

Planejamento, secretarias finalísticas e equipes de campo.

## Contexto

Parte do catálogo da Prefeitura Digital de Eirunepé: arquitetura modular, cada sistema com seu domínio funcional, integrável a serviços comuns de identidade, protocolo, notificações, relatórios, interoperabilidade e auditoria.

## Princípios comuns

- **Segurança:** autenticação forte, autorização por perfil e princípio do menor privilégio.
- **LGPD:** finalidade, minimização, controle de acesso, retenção e rastreabilidade de dados pessoais.
- **Auditoria:** registro de ações administrativas relevantes, autoria, data/hora e histórico de alterações.
- **Interoperabilidade:** APIs documentadas e integração por padrões abertos sempre que possível.
- **Operação municipal:** suporte a conectividade limitada, contingência e sincronização quando aplicável.
- **IA responsável:** IA como apoio à classificação, busca, extração e elaboração de minutas; decisões administrativas permanecem sob responsabilidade de agentes públicos.
- **Acessibilidade:** interfaces responsivas, linguagem clara e compatibilidade com tecnologias assistivas.

---

**BRASMASTER**
<!-- Rodapé institucional exigido em todos os sistemas. CNPJ e contato: a inserir após confirmação — não inventar. -->
