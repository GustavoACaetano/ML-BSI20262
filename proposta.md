Proposta: Análise do RAFT para estimação de fluxo óptico em diferentes condições visuais

O fluxo óptico (optical flow) estima o deslocamento dos pixels entre dois quadros consecutivos de um vídeo, com aplicações em rastreamento de objetos, análise de movimento e direção autônoma. Estimar movimento com precisão é difícil em situações com grandes deslocamentos, oclusões, desfoque de movimento e variações de iluminação. Este projeto investigará o desempenho do RAFT (Recurrent All-Pairs Field Transforms), buscando entender como essas condições influenciam a precisão da estimativa e onde estão suas limitações.

Bibliografia básica:

1. Teed, Z.; Deng, J. RAFT: Recurrent All-Pairs Field Transforms for Optical Flow. ECCV, 2020.
2. Butler, D. J. et al. A Naturalistic Open Source Movie for Optical Flow Evaluation. ECCV, 2012.
3. Farnebäck, G. Two-Frame Motion Estimation Based on Polynomial Expansion. SCIA, 2003.

Base de dados: será utilizada a MPI Sintel, que contém sequências sintéticas com fluxo óptico de referência (ground truth) e máscaras de oclusão. Serão usadas sequências do conjunto de treinamento nas versões Clean e Final. A versão Final adiciona desfoque de movimento, desfoque de foco e efeitos atmosféricos, o que permite isolar o impacto desses efeitos visuais.

Método: será utilizado o RAFT da biblioteca Torchvision com os pesos pré-treinados apenas em dados sintéticos (FlyingChairs e FlyingThings3D, C_T_V2), garantindo que o modelo não tenha visto a Sintel durante o treinamento. Não haverá treinamento nem ajuste fino. O RAFT será executado sobre pares de quadros consecutivos das sequências selecionadas. Como referência, também será avaliado o método clássico de Farnebäck (OpenCV), que não usa aprendizado.

Avaliação: na análise qualitativa, serão produzidas visualizações coloridas do fluxo estimado, do fluxo de referência e mapas de erro por pixel, destacando os casos de falha. Na análise quantitativa, será usado o EPE (End-Point Error), a distância euclidiana entre o vetor estimado e o de referência em cada pixel, além das acurácias de 1, 3 e 5 pixels. Os resultados serão separados por:

1. versão (Clean × Final);
2. região (oclusão × não oclusão);
3. magnitude do deslocamento (0–10, 10–40 e acima de 40 pixels, como no benchmark oficial).

Para verificar se as diferenças entre Clean e Final, e entre RAFT e Farnebäck, são estatisticamente significativas, será aplicado o teste de Wilcoxon pareado sobre o EPE médio de cada par de quadros. Os resultados serão apresentados em tabelas, gráficos de barras e boxplots. 

Links:

1. https://sintel.is.tue.mpg.de 
2. https://arxiv.org/abs/2003.12039