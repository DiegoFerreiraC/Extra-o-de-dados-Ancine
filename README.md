### **Agentes Econômicos Regulares Registrados na Ancine**

- **Fonte de dados**
    
    [Portal de Dados Abertos](https://dados.gov.br/dados/conjuntos-dados/agentes-economicos-regulares-registrados-na-ancine)
    
- **Dados à serem analisados**
    - **Tempo de Maturidade para Registro**
        - A média de dias (ou anos) que as empresas operam no mercado antes de se credenciarem na ANCINE.
        - Conversão das strings `DATA_CONSTITUICAO` e `DATA_REGISTRO` para o tipo *Date* e cálculo matemático da diferença entre elas.
        - Usar a Média (*Average*) em vez de Soma (*Sum*) no cubo para agregar essa métrica ao longo de diferentes estados ou perfis jurídicos.
    - **Índice de Produtoras Independentes**
        - A proporção de empresas classificadas como "Brasileiro independente" em relação ao total.
        - Limpar a coluna `BRASILEIRO_INDEPENDENTE` (que contém 'SIM'/'NÃO') para um formato lógico `True/False` ou `1/0`.
        - Fatiar os dados usando essa métrica para comparar se produtoras independentes se concentram em naturezas jurídicas específicas.
    - **Ranking de Polos Audiovisuais (Municípios)**
        - O Top 10 municípios brasileiros com a maior concentração de agentes do audiovisual.
        - Utilizar a coluna `CODIGO_MUNICIPIO_IBGE` como a chave real de consolidação geográfica, evitando falhas por erros de digitação na coluna `MUNICIPIO`.
        - Aplicar funções de ordenamento e ranqueamento automático para visualizar apenas os principais polos no dashboard.
- **Integrantes**
    
    Jean Marinho, Leonardo, Julio Cesar e Diego.

  
