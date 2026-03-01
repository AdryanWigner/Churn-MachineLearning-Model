# Relatório de Análise de Churn

### Problema de Negócio:

> *“Quais clientes têm maior probabilidade de churn e por quê?”*

### Etapas do Projeto:

1. [X] Exploratory Data Analysis (EDA)
2. [X] Featuring Engineering
3. [X] Data Wrangling and Preprocessing
4. [X] Modeling
5. [ ] Storytelling

---

### Exploratory Data Analysis (EDA)

Notas sobre os gráficos:

    ¹ Churn, ou evasão, é a taxa de cancelamento de serviços por parte dos clientes.
    ² A proporção de evasão compreende a relação entre o número de clientes que cancelaram seus serviços em relação ao total de clientes na base de dados,
    expressa em porcentagem.
    ³ A probabilidade de evasão indica a chance de um cliente — dentro da variável analisada — cancelar seus serviços com base nos dados históricos
    analisados, , expressa em porcentagem.

> A probabilidade de evasão de clientes é de: 16.84%
> Esse indicador pode ser utilizado como parâmetro para criação e controle de KPI/Meta, como:
> ✔ Reduzir a Churn Rate em 59.39%, de 16.84% para 10.00%, em 6 meses.

![1770072324583](image/ReadMe/1770072324583.png)

---

    Olhando para a proporção de evasão de clientes ao longo do tempo (Tenure), podemos observar que a maior parte dos clientes que cancelam seus serviços
    o fazem nos primeiros meses de relacionamento com a empresa. Isso sugere que:

    1) Clientes estão mais propensos a cancelar seus serviços quando ainda estão se adaptando à oferta da empresa;
        2) Clientes estão mais propensos a cancelar quando não encontram valor suficiente para continuar o relacionamento;

    Portanto, é crucial que a empresa concentre seus esforços em melhorar a experiência do cliente durante os primeiros meses de relacionamento.
    Algumas estratégias podem ajudar a aumentar a satisfação do cliente e reduzir a taxa de evasão nesse período crítico, como:

    1) Onboarding eficaz;
        2) Qualidade de atendimento: pré-venda, venda, pós-venda;
        3) Ofertas personalizadas;
        4) Programas de fidelidade;
        5) Pesquisas de Satisfação Qualitativas e Avaliação de Mercado;

![1770072705623](image/ReadMe/1770072705623.png)

---

    Analisando a proporção de evasão de clientes por gênero, observamos que a taxa de churn é um significativamente maior entre os clientes do
    gênero masculino em comparação com o gênero feminino.

    Essa diferença pode ser atribuída a fatores, como preferências de consumo, comportamento de compra e expectativas em relação aos serviços oferecidos, ainda que o nível de satisfação médio entre os gêneros seja semelhante.

    Ao analisar números absolutos notamos que os cliente masculinos são a maioria na base de clientes, o que pode ser um fator que contribui
    para a maior taxa de evasão nesse grupo.

    Aqui é importante compreender os produtos mais consumidos por cada gênero e pesquisas de satisfação a fim de entender melhor as necessidades e
    expectativas de cada grupo e o que contribui para a fidelização do público feminino e o que impede uma maior fidelização para o público masculino.

![1770072854782](image/ReadMe/1770072854782.png)

![1770072862685](image/ReadMe/1770072862685.png)

---

    Os clientes solteiros representam a maior proporção de evasão e também lideram o indicador de probabilidade de evasão, ainda que eles sejam a segunda menor base de clientes, aproximadamente metade da base de clientes casados (maior base).

    Podemos dezuzir que:

    1) Clientes solteiros estão menos satisfeitos e podem ter menos compromissos financeiros ou responsabilidades, o que pode torná-los mais propensos a cancelar serviços que não consideram essenciais.
        2) Clientes casados apesar de serem os menos satisfeitos entre os grupos, podem valorizar mais a estabilidade e a continuidade dos serviços, especialmente se esses serviços beneficiam toda a família.
        3) Clientes divorciados possuem maior estabilidade financeira e estão mais satisfeitos com os produtos oferecidos, o que pode contribuir para uma menor taxa de evasão.

![1770072908270](image/ReadMe/1770072908270.png)

![1770072915392](image/ReadMe/1770072915392.png)

    É preciso entender melhor o comportamente a partir da idade, número de filhos, renda e tipos de produtos adquiridos para rejeitar ou validar essas hipóteses, e com isso obter mais maturiade e assertividade de decisão.

    Estratégias de retenção podem precisar ser adaptadas para diferentes grupos demográficos, levando em consideração suas necessidades e comportamentos específicos.

---
