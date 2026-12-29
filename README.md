# Automação de Feedback com n8n e IA

Automação que acompanha avaliações de consultoria de marketing e transforma notas baixas em feedback construtivo, sem alguém precisar abrir a planilha todo dia.

**Status:** projeto de estudo/portfólio, executado com sucesso. Não é um sistema em produção para cliente.

> Este repositório documenta o projeto. Ele **não contém** o JSON do fluxo, chaves, credenciais, e-mails nem dados de avaliados — o fluxo e as credenciais ficam em ambiente privado.

## O problema

As avaliações dos consultores ficam registradas em uma planilha do Google Sheets ("Avaliação Consultoria Marketing"). Para agir a tempo, alguém teria de abrir a planilha diariamente, separar as avaliações do dia por consultor, calcular médias e escrever um retorno para quem ficou abaixo do esperado — uma rotina manual, repetitiva e fácil de atrasar.

## A solução

Um fluxo no **n8n** roda todos os dias às **21h (America/Sao_Paulo)**, analisa as avaliações do dia consultor por consultor e, somente quando a média de satisfação fica **abaixo de 7**, pede a um agente de IA (**Google Gemini**) um feedback construtivo e o envia por **e-mail em HTML**.

## Como funciona, passo a passo

1. **Agendamento (Schedule):** o fluxo dispara diariamente às 21h no fuso America/Sao_Paulo, depois do horário comercial.
2. **Busca de consultores:** lê no Google Sheets a lista de consultores avaliados.
3. **Loop um a um:** processa cada consultor separadamente (loop de 1 em 1), para as médias não se misturarem.
4. **Avaliações do dia:** busca na planilha somente as avaliações daquele consultor registradas no dia.
5. **Cálculo das médias:** calcula a média de cinco critérios:
   - satisfação;
   - conhecimento;
   - capacidade;
   - proatividade;
   - recomendação.
6. **Regra de decisão (IF):** se a média de **satisfação for menor que 7**, o fluxo segue para gerar feedback; caso contrário, nada é enviado.
7. **Feedback com IA:** um AI Agent com Google Gemini recebe as médias e gera um texto de feedback construtivo, apontando os critérios mais fracos e sugestões de melhoria.
8. **Entrega:** o feedback é enviado por e-mail em HTML, formatado para leitura rápida.

```mermaid
flowchart TD
    A[Schedule: 21h America/Sao_Paulo] --> B[Google Sheets: buscar consultores]
    B --> C[Loop: um consultor por vez]
    C --> D[Google Sheets: avaliações do dia]
    D --> E[Calcular médias dos 5 critérios]
    E --> F{Média de satisfação menor que 7?}
    F -->|Sim| G[AI Agent Gemini: feedback construtivo]
    G --> H[E-mail em HTML]
    F -->|Não| I[Não envia nada]
    H --> C
    I --> C
```

## Decisões técnicas

- **Rodar às 21h:** garante que todas as avaliações do dia já foram registradas antes do cálculo.
- **Loop de um consultor por vez:** evita misturar avaliações e permite gerar um feedback individual por pessoa.
- **Regra objetiva antes da IA (IF < 7):** a IA só é acionada quando há um problema real, o que reduz custo, ruído e e-mails desnecessários.
- **IA para o texto, não para a conta:** as médias são calculadas pelo fluxo; o Gemini entra apenas para transformar números em um feedback humano e construtivo.
- **E-mail em HTML:** entrega o resultado formatado, sem exigir que a pessoa abra a planilha ou o n8n.
- **Planilha como fonte:** aproveita o processo que já existia no Google Sheets, sem exigir troca de ferramenta.

## Tecnologias

- **Automação:** n8n (Schedule, Loop, IF, AI Agent) · APIs e webhooks
- **IA:** Google Gemini
- **Dados:** Google Sheets
- **Entrega:** e-mail em HTML
- **Base do autor:** Python · JavaScript · HTML/CSS · PostgreSQL · Docker/VPS · Evolution API/WhatsApp

## Segurança e privacidade

Nenhum dado real de consultores ou avaliadores está neste repositório. O JSON do fluxo não foi publicado porque exportações do n8n podem carregar referências a credenciais e endereços; credenciais ficam apenas no ambiente privado do n8n.

## Possíveis evoluções

- Resumo semanal para a gestão com evolução das médias;
- registro histórico das médias em banco de dados (PostgreSQL);
- alerta também por WhatsApp em casos críticos;
- painel com ranking e tendência por critério.

## Autor

João Paulo Mendes — automação com IA e desenvolvimento web.

- GitHub: https://github.com/jpdeveloper30-design
- LinkedIn: https://www.linkedin.com/in/jpdeveloper30/
