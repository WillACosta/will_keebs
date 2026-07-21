## KiCad PCB Design Playground

![PCB 3D Render](docs/assets/pcb_3d_render.png)

Antes de iniciar a construção de fato dos esquemas da PCB (Printed Circuit Board) é necessário pensar sobre o design que será transferido para a placa.

Se falando de Split Keyboards, a estratégia mais interessante é a utilização de um protótipo impresso.

> As próximas seções abordam por alto cada uma das principais etapas no processo de design de PCBs com foco em teclados. Veja também sobre KiCad.

## Schematics

Como o nome diz é o *Schema* eletrônico de um circuito que pode ser "Handwired" ou "PCB". Onde se atribui os pins do MCU para cada componente.

Geralmente precisamos de mais conexões do que os controllers oferecem, nesse caso utiliza-se os "diodes". Pequenos componentes que permitem que o fluxo de energia siga em apenas uma direção, dessa forma, podemos criar uma matriz, onde cada componente será identificado a partir de uma posição X e Y.

![PCB schematics](docs/assets/schematics.png)

> Cada componente será conectado ao pin específico, vale a pena conferir quando estiver criando os esquemas.

## Footprints

São os componentes que serão utilizados na build, desde a escolha dos diodos até switches. Geralmente existem bibliotecas prontas com o design de cada componente, então não é necessário reinventar a roda para isso.

![Design de uma PCB com footprints inseridos](docs/assets/footprint.png)

> [!info] Grid Spacing
> Importante sempre conferir os espaçamentos da visão de "grid", dessa forma fica mais fácil manipular e mover os componentes seguindo a medida correta, por exemplo: movendo footprints de switches em 19.05mm (Mx-Spacing).

**Medidas Mais usadas**:

> Todas as medidas são baseadas na principal, nesse caso os 19.05mm.

- 19.05mm (Mx-Spacing)
- 4.76mm (1/4 mx-spacing), usado para mover switches em relação aos anteriores
- 2.38mm (1/8 mx-spacing), usado para posicionar os diodos

```
- 18x17mm (Choc)
    - 1.00u - X: 18, Y:17
    - 0.50u - X: 9, Y: 8.5
    - 0.25u - X: 4.5, Y: 4.25

- 19.05x19.05 (MX/Alps)
    - 1.00u - X: 19.05, Y: 19.05
    - 0.50u - X: 9.525, Y: 9.525
    - 0.25u X: 4.7625, Y: 4.7625
```

## Routing Traces

Técnica para fazer o roteamento dos pins do MCU para cada componente, importante seguir a mesma conexão sugerido pelos pontos de NET.

Basicamente usa-se PCBs com dupla camada (Top Copper e Bottom Copper), dessa forma o sistema de roteamento pode ser simplificado ao fazer o tracing na parte de cima e embaixo evitando **colisões**.

![PCB Layers](docs/assets/pcb_layers.png)

**VIA**: Componentes que permitem transitar entre as camadas, muito usado para organizar e usar melhor o espaço entre componentes em ambas as camadas. No KiCad possuem os nomes de "**F.cu**" e "**B.cu**" (Front e Back Copper).

> [!TIP] Network Connections
> Nesse ponto é importante que todas as conexões que foram previamente definidas nos Schemas estejam corretas, dessa forma ao usar a ferramenta de "Routing" só será possível fazer a conexão no local correto, evitando as chances de erros.

![PCB finalizada e com todos os traces corretos](docs/assets/pcb_preview_kicad.png)

## Filling Zones

Parte importante do processo de finalização, após conectar todos os pontos de roteamento e ajustes, é necessário fazer o "preenchimento das zonas", basicamente é uma forma de adicionar outra camada "Copper" focada no roteamento "ground (GND)".

> Ao invés de fazer o roteamento individual dos pins de grounding, usamos toda a área não roteada para servir a esse propósito, o que facilita o roteamento dos outros pins.

Use `opt + Z` para selecionar a ferramenta de "Draw Filling Zones" e delimitar os locais para as camadas de "Copper".

## Finalização e Assembly

Após os ajustes necessários no **Schematic**, **Routing**, etc. É necessário fazer os preparativos finais para exportação dos arquivos de produção.

> Visualize o modelo 3D antes e valide como será o resultado final

Importante também executar o processo de "Preenchimento de Zonas (Fill Zones)". Isso vai tornar as marcações de roteamento mais aparentes nas camadas.

Se estiver usando o plugin da JLCPCB de "Fabrication Toolkit" o processo é bem simples, basta abrir o menu do plugin, escolher um local para salvar os arquivos `.gerber` e pronto.

### Opções recomendadas

Segue uma sugestão de como fazer o pedido em sites como JLCPCB.

- O tipo de finalização é importante para um melhor acabamento da PCB, finalização com uma camada de ouro (ENIG) custa mais (obviamente), mas é mais durável e também permite o efeito interessante de logotipo em ouro.
- Quantidade mínima são 5 unidades.

![JLCPCB Ordering](docs/assets/jlc_ordering.png)

## Soldering Process

Uma das últimas etapas da criação de uma PCB, o caminho mais óbvio e simples é o de se fazer a solda dos componentes, através de um dos métodos de solda ou fazer o pedido de compra e solda da PCB através de assembly services.

## References

- [Keyboard PCB Guide](https://github.com/ruiqimao/keyboard-pcb-guide)
- [Joe Scotto KiCad Library](https://github.com/joe-scotto/scottokeebs/tree/main/Extras/ScottoKicad)
- [Joe Scotto -  PCB Design Process](https://www.youtube.com/watch?v=8WXpGTIbxlQ&list=PLBD2IS_t_iWZDMdG_ZF57x9Ebm3kxKqxF&index=3)
- [Joe Scotto - Ultra Low Profile Keyboard PCB](https://www.youtube.com/watch?v=ACssNSoq1tU)
- [Key Switch Library for KiCad](https://github.com/kiswitch/kiswitch/tree/main)

## Ergogen Showcases

- [Goosekeb](https://github.com/Pipshag/goosekb)
- [Josukey](https://github.com/Narkoleptika/josukey/tree/main)
- [Amber](https://github.com/nezumee/amber#making-a-pcb-sandwich-keyboard-starting-with-an-ergogen-definition) (Abordagem para "esconder" o chip Pro-Micro)
