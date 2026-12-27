# AI Command Center

**Gestão de projetos, indicadores e continuidade do trabalho com IA**  
[Marcio Silva](https://github.com/MarcioSilva34) · [LinkedIn](https://www.linkedin.com/in/marcio-silva-a21938124/)

Quando volto a um projeto depois de trabalhar com diferentes ferramentas de IA, quero saber o que ficou pendente, qual prazo venceu e o que fazer em seguida. Comecei o AI Command Center para reunir esse contexto em um só lugar.

A primeira entrega concentra a gestão dos projetos e o acompanhamento de prazos. Este repositório apresenta as decisões de produto, a arquitetura e uma demonstração independente com cinco projetos fictícios. A aplicação de uso pessoal e seus registros permanecem privados.

## Experimente o painel em um minuto

**[Baixe a demonstração interativa](https://github.com/MarcioSilva34/ai-command-center-showcase/raw/refs/heads/main/demonstracao.html)** e abra o arquivo HTML no navegador. Funciona sem conta, instalação ou conexão com o banco. O [código da simulação](demonstracao.html) está disponível para leitura.

1. Restaure o projeto **Vistoria**. Ele retorna com o prazo anterior e sem próxima ação definida.
2. Mude o status de Vistoria para **Concluído**. Observe quais indicadores mudam.
3. Clique em **Reiniciar exemplo** para voltar à situação inicial.

| Momento | Na carteira | Arquivados | Vencidos | Sem próxima ação |
| --- | ---: | ---: | ---: | ---: |
| Início | 4 | 1 | 1 | 1 |
| Após restaurar Vistoria | 5 | 0 | 2 | 2 |
| Após concluir Vistoria | 5 | 0 | 1 | 1 |

Uma equipe pode encerrar uma entrega e ainda precisar consultá-la no painel. Por isso separei duas decisões. **Concluir** encerra as pendências. **Arquivar** retira o item da carteira sem perder seu histórico.

## Da gestão à implementação

| Pergunta de negócio | Decisão técnica | Como avaliar |
| --- | --- | --- |
| O painel mostra todos os projetos ou apenas a página aberta? | O PostgreSQL calcula os totais da conta em uma consulta própria | Mudar de página e comparar os totais |
| Uma nova importação pode apagar uma edição? | Código único por proprietário e preservação dos registros existentes | Editar um item e repetir a importação |
| Como tratar projetos com nomes e prazos iguais? | Usar o identificador como último critério de ordenação | Percorrer páginas sem alterar os registros e verificar duplicidades |
| O que acontece quando a conta muda? | Separar o cache por usuário e aplicar políticas de acesso por linha no banco | Conferir lista e detalhes com duas contas de teste |

## Arquitetura da aplicação privada

```mermaid
flowchart TD
    A["Interface · React e TypeScript"] --> B["Consultas e cache · TanStack Query"]
    B --> C["Funções de servidor · TanStack Start"]
    C --> D["Validação de sessão · Supabase Auth"]
    D -->|Sessão válida| E["PostgreSQL · acesso por usuário"]
    E --> F["Lista paginada"]
    E --> G["Indicadores da carteira"]
```

A simulação pública reproduz três regras do painel em um arquivo local. A arquitetura acima descreve o produto em desenvolvimento. A sincronização automática de conversas com ferramentas de IA está fora da versão atual.

## Como acompanho a qualidade

Defini o problema, os indicadores e os critérios de aceite. Usei o Lovable e o ChatGPT como apoio na implementação, na revisão e na preparação dos testes. Organizei as mudanças em Pull Requests para avaliar cada entrega antes de incorporá-la.

- **Aplicação** · A suíte de referência reúne 46 testes automatizados de sessão, cache, conexão, rotas e regras de projetos.
- **Integração contínua** · O GitHub Actions executa análise estática, verificação de tipos, testes e compilação. Outra tarefa constrói a imagem Docker e testa as páginas públicas do contêiner.
- **Limites da validação** · Os testes do contêiner não exercitam login com conta real. O aceite integrado dos projetos e a implantação em VPS ainda estão pendentes.

O próximo passo é conferir o ciclo completo de um projeto com duas contas de teste, desde o cadastro até a restauração, antes da implantação em homologação.
