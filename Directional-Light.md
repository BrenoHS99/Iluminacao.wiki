# Testes do Directional Light

## Pôr do Sol

<img width="600" height="350" alt="image" src="https://github.com/BrenoHS99/Iluminacao/blob/main/Imagens/PorDoSol.jpg"/>

### Atributos da luz
- Intensidade: 30
- Cor: Laranja
- Shadow Type: Soft Shadows
- Shadow Strength: 1

### Descrição
Essa luz simula um pôr do sol através da cor alaranjada, além da direção da luz estar apontando bastante para a horizontal, assim como o sol. O tipo de sombra foi alterado para Soft Shadows pois passava uma impressão mais natural com as sombras mais suaves. A luz com uma intensidade forte aparenta fazer os objetos brilharem bastante, porém este valor não faz os objetos brilharem demais, mas mantém o seu brilho equilibrado.

## Luz azul vindo de baixo

<img width="600" height="350" alt="image" src="https://github.com/BrenoHS99/Iluminacao/blob/main/Imagens/LuzAzulDeBaixo.jpg"/>

### Atributos da luz
- Intensidade: 80
- Cor: Azul
- Shadow Type: Hard Shadows
- Shadow Strength: 1

### Descrição
Essa luz não possui o objetivo de simular nenhum objeto do mundo real, porém, esse uso da luz possui um efeito interessante além de iluminar os objetos. A cor azul foi escolhida apenas para diferenciá-la das demais, já essa intensidade foi escolhida por ser a decisão ideal para não brilhar tanto os objetos. Como é possível observar na imagem, além dos objetos estarem sendo iluminados pela luz azul, a skybox no fundo também sofre alterações, pois a Directional Light é como o sol da cena, que apontando para cima, escurece o céu completamente, como se o sol estivesse embaixo da Terra.