
# Workflow de Pesquisa

## 1. Descrição geral

O fluxo de trabalho da pesquisa está organizado em etapas interligadas, que abrangem desde a delimitação do objeto de estudo até a produção textual e o registro das modificações realizadas. O Obsidian constitui o ambiente central de organização das notas, fichamentos, referências e articulações conceituais. Os documentos bibliográficos e demais arquivos utilizados são armazenados em pastas locais, enquanto o GitHub é empregado para o versionamento dos registros e acompanhamento das alterações realizadas no projeto.

## 2. Etapas do fluxo de trabalho

```
flowchart TD
    A["1. Delimitação da pesquisa<br/>Problema, objetivos e objeto"]
    B["2. Levantamento bibliográfico e documental<br/>Localização e seleção de materiais"]
    C["3. Armazenamento e organização<br/>Arquivos locais e referências no Obsidian"]
    D["4. Leitura e fichamento<br/>Notas, citações e identificação de páginas"]
    E["5. Articulação e análise<br/>Conceitos, fontes e hipóteses"]
    F["6. Produção textual<br/>Organização dos argumentos e redação"]
    G["7. Documentação e versionamento<br/>GitHub e histórico de alterações"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G

    D -->|"Conferência de informações"| C
    E -->|"Novas questões e lacunas"| B
    E -->|"Revisão de hipóteses"| A
    F -->|"Necessidade de aprofundamento"| D
```

## 3. Descrição das etapas e ferramentas utilizadas

**1. Delimitação da pesquisa:** definição do objeto, do problema de investigação, dos objetivos e das questões orientadoras. Essa etapa estabelece os limites iniciais da investigação e é registrada nas notas do Obsidian.

**2. Levantamento bibliográfico e documental:** identificação e seleção de bibliografia, documentos e demais materiais pertinentes ao objeto de estudo. São registrados os dados de identificação das obras e sua relação com os problemas da pesquisa.

**3. Armazenamento e organização:** os arquivos digitais são mantidos em pastas locais, organizados conforme sua natureza e procedência. O Obsidian funciona como índice de consulta, permitindo relacionar os materiais às notas de pesquisa e aos respectivos temas.

**4. Leitura e fichamento:** realização de leituras orientadas pelos objetivos da investigação, com elaboração de notas contendo sínteses, citações, páginas consultadas e observações críticas. As notas são produzidas no Obsidian e vinculadas aos temas e conceitos correspondentes.

**5. Articulação e análise:** aproximação entre bibliografia, documentação e questões de pesquisa. Nessa etapa são desenvolvidas relações conceituais, confrontadas interpretações e avaliadas as hipóteses inicialmente formuladas.

**6. Produção textual:** organização dos argumentos e elaboração dos textos da pesquisa, utilizando os fichamentos e as notas analíticas como base para a redação.

**7. Documentação e versionamento:** registro das alterações realizadas nos arquivos do projeto por meio do GitHub. O histórico de versões permite acompanhar modificações, recuperar estados anteriores e documentar o desenvolvimento da investigação.

## 4. Pontos de atenção e preservação das informações

O fluxo de trabalho apresenta alguns riscos relacionados à perda de arquivos, à fragmentação das informações e à dificuldade de identificar a procedência de citações e interpretações. Para reduzir esses problemas, serão adotados os seguintes procedimentos:

- Manter os documentos organizados em pastas locais, preservando seus nomes e informações de identificação.
    
- Registrar, nos fichamentos, os dados bibliográficos e as páginas correspondentes às citações.
    
- Utilizar links internos no Obsidian para relacionar referências, fichamentos e notas analíticas.
    
- Registrar alterações relevantes no GitHub, mantendo um histórico das versões dos arquivos.
    
- Evitar que interpretações e citações sejam registradas sem identificação da obra ou do documento de origem.
    

## 5. Justificativa da organização adotada

A escolha do Obsidian, das pastas locais e do GitHub considera as ferramentas já utilizadas no desenvolvimento da pesquisa. Essa organização permite concentrar a produção intelectual em um ambiente de notas interligadas, preservar os documentos originais e acompanhar a evolução do projeto por meio do versionamento. O fluxo não é estritamente linear: novas leituras, lacunas documentais e questões identificadas durante a análise podem levar à retomada de etapas anteriores, contribuindo para o aperfeiçoamento contínuo da investigação.