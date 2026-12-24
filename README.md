# Orientações para Impressão 3D e Montagem do Vaso Inteligente

Este diretório contém os modelos tridimensionais (`.stl`) das peças utilizadas na construção do **Vaso Inteligente**, apresentado neste e-book. Os arquivos podem ser utilizados em softwares de fatiamento (*slicers*), como Ultimaker Cura, PrusaSlicer ou Creality Print, para preparar a impressão 3D.

## Arquivos disponíveis

| Arquivo | Descrição |
|---|---|
| `base.stl` | Compartimento inferior destinado à instalação do Arduino Nano 33 BLE Sense e dos componentes eletrônicos. |
| `separadora.stl` | Tampa de separação entre a base eletrônica e o vaso de terra. |
| `vaso_terra.stl` | Parte superior destinada ao plantio, com fundo fechado e tubo interno para passagem dos fios do sensor. |

## Configurações recomendadas de impressão

Para obter peças resistentes e com bom acabamento, recomenda-se utilizar os seguintes parâmetros:

| Parâmetro | Configuração |
|---|---|
| Material | PLA |
| Altura de camada | 0,2 mm |
| Número de perímetros | 3 ou mais |
| Perímetros do `vaso_terra.stl` | 4 |
| Preenchimento (*infill*) | 20% |
| Orientação | Conforme exportado, apoiado no fundo |

**Observações:**
- Utilize PLA de boa qualidade para facilitar a impressão e garantir um acabamento adequado.
- Para o `vaso_terra.stl`, recomenda-se utilizar quatro perímetros, proporcionando maior resistência às paredes.
- Verifique a aderência da primeira camada à mesa de impressão.
- Caso necessário, ajuste a temperatura do bico e da mesa de acordo com as recomendações do fabricante do filamento.
- Os parâmetros podem ser adaptados conforme a impressora 3D utilizada.

## Orientações de montagem

Após a impressão das três peças, siga as orientações abaixo:

### Instalação do Arduino

1. Posicione o Arduino Nano 33 BLE Sense no compartimento da peça `base.stl`.
2. Caso a placa possua pinos de conexão soldados, mantenha-os voltados para cima.
3. Oriente o conector USB da placa em direção ao furo frontal da base.
4. Encaixe a placa nos quatro pinos de apoio internos.

**Atenção:** os pinos de apoio são finos. Realize o encaixe cuidadosamente, sem aplicar força excessiva, para evitar danos à estrutura impressa.

### Passagem do cabo USB

O cabo micro-USB deve ser conectado ao Arduino e conduzido pelo furo frontal da base, que possui aproximadamente **13 × 10 mm**.

Verifique se o cabo passa livremente, sem pressionar ou deformar a estrutura.

###  Instalação do sensor de umidade

1. Posicione o sensor de umidade no vaso de terra.
2. Conduza os fios do sensor pela parte superior do conjunto.
3. Insira os fios pela abertura superior do tubo interno da peça `vaso_terra.stl`.
4. Passe os fios pelo interior do tubo até alcançar o compartimento eletrônico na base.
5. Realize as conexões elétricas conforme o circuito apresentado no e-book.

**Importante:** ao adicionar terra ao vaso, mantenha o nível do substrato abaixo da abertura superior do tubo. Isso evita que a terra entre no canal destinado à passagem dos fios.

### Encaixe das peças

1. Posicione a peça `separadora.stl` sobre a base eletrônica.
2. Verifique se os fios estão corretamente acomodados e não estão presos entre as peças.
3. Encaixe o `vaso_terra.stl` sobre a estrutura, respeitando a separação entre o compartimento eletrônico e o espaço destinado à terra.

A peça separadora protege o compartimento eletrônico contra o contato direto com a terra e a umidade do substrato.



## 5. Considerações finais

Os modelos STL foram desenvolvidos para permitir a reprodução do protótipo apresentado no e-book. As peças podem ser impressas em impressoras 3D domésticas compatíveis com filamento PLA.

Ajustes dimensionais e de fatiamento podem ser necessários dependendo das características da impressora utilizada.
