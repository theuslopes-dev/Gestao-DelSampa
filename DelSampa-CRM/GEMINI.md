# Diretrizes do Projeto — DelSampa • CRM & Mkt

## 1. Contexto do Negócio
- **Empresa:** DelSampa Engenharia (atuação em engenharia elétrica, manutenção predial/industrial, conformidade normativa e atendimento planejado aos finais de semana sem parar a rotina do cliente)[cite: 33].
- **Regiões de foco:** Guarulhos, Zona Leste de São Paulo e Alto Tietê.
- **Contato oficial:** WhatsApp (11) 97988-6196 (`https://wa.me/5511979886196`) e site `https://delsampaengenharia.com.br/`.
- **Uso do app:** Ferramenta pessoal mobile-first para o dia a dia no celular e no PC, com foco em rotina diária/semanal, qualificação **BANT** (Budget, Authority, Need, Timing), acompanhamento de follow-ups, métricas simples e scripts rápidos[cite: 17, 25].

## 2. Identidade Visual e UI
- **Cores principais:**
  - Azul marinho escuro: `#002244` e `#082442`
  - Azul engenharia: `#0B64C0` (hover `#09529e`)
  - Âmbar / destaque: `#F5A623`
  - Fundo claro: `#F3F5F8` e cartões `#FFFFFF`
- **Tipografia:** `Open Sans` (títulos, botões e destaques) e `Roboto` (corpo de texto e formulários).
- **Ergonomia mobile:** Botões de toque confortáveis, filtros horizontais sem quebrar a tela, modal acessível no celular e leitura limpa sem excesso de poluição visual.

## 3. Regras de Engenharia e Edição de Código
- **Mudanças cirúrgicas:** Faça apenas o que foi pedido. Não reescreva o arquivo inteiro nem altere seções não relacionadas sem necessidade.
- **Simplicidade antes de abstração:** Evite criar camadas complexas, dependências externas pesadas ou estruturas exageradas antes de haver necessidade real. Mantenha o código direto, legível e fácil de manter.
- **Preservação de dados:** Nunca quebre a estrutura salva no `localStorage` (`delsampa_crm_v1`) nem as funções de exportar/importar CSV e JSON sem migração segura.
- **Idioma e tom:** Escreva respostas, rótulos, comentários e mensagens do app em português do Brasil, de forma direta e objetiva.
- **Sem suposições inventadas:** Se um requisito ou regra de negócio não estiver claro, aponte o ponto de dúvida em vez de inventar comportamento.