---
helpx_url: "https://helpx.adobe.com/br/substance-3d-integrations/3d-applications/3ds-max/substance-in-3ds-max-overview.html"
breadcrumb-title: ""
description: Saiba mais sobre o plug-in Substance para 3ds Max e como importar e usar materiais Substance em seus projetos.
helpx_creative_field: ""
helpx_description: Ecosystems and Plugins > 3D Applications > 3ds Max > Substance in 3ds Max Overview
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Visão geral do Substance no 3ds Max
user-guide-description: ""
user-guide-title: ""
source-git-commit: 28a9d8cf7a4eed4163f99e8158c9cb8f9da88302
workflow-type: tm+mt
source-wordcount: '653'
ht-degree: 0%
---

# Visão geral do Substance no 3ds Max

## Visão geral do plug-in

## Abrindo um Substance

1. Abra o Editor Slate, procure por Substance e arraste o nó Substance2 para a visualização.
1. Clique duas vezes no nó Substance para ativar as propriedades e, em Substance Package Browser, carregue um Substance.

   >[!NOTE]
   >
   > Você também pode arrastar e soltar o arquivo .sbsar no Editor de ardósia para criar automaticamente o nó e importar a barra.

1. Se um Substance contiver vários gráficos, você poderá escolher o gráfico que deseja gerar como material no menu suspenso Gráfico selecionado.

   ![](../../../assets/max1.png)

1. Com o nó Substance selecionado, vá para o menu Substance e escolha um renderizador suportado. O material será criado e estará pronto para ser aplicado ao objeto. As texturas de Substance são conectadas ao material de renderização.

>[!NOTE]
>
> Depois que o nó **”Substance2”** for selecionado, clique primeiro em **Carregar Substance...** para selecionar um arquivo sbsar e, em seguida, selecione um renderizador compatível no menu superior (por exemplo, “Substance para Arnold”).
>
>Os renderizadores compatíveis são: Arnold, V-Ray, Corona e Octane. [Saiba mais sobre fluxos de trabalho no 3DS Max para descobrir como usar materiais de OpenPBR.](../using-workflows-3ds-max/using-workflows-in-3ds-max.md)

![](../../../assets/max3.png)

## Alterando a resolução

1. Defina a resolução desejada para as texturas de Substance computadas nas Configurações de saída de Substance.
1. Para uma resolução de até 8K, verifique se você está usando o mecanismo de GPU, que está definido nas [Configurações de Substance](../../../3d-applications/3ds-max/settings-1/substance-settings.md).

   ![](../../../assets/max6.png)

## Alterando Parâmetros

1. Clique duas vezes no nó Substance para carregar os parâmetros Substance na janela de parâmetros.
1. Altere os parâmetros para atualizar o Substance textura automaticamente.

   ![](https://helpx-prod.scene7.com/is/image/HelpxProd/max4?$png$&jpegSize=200&wid=1276){width="500px"}

## Configuração da visualização da saída

É possível definir um canal específico para a miniatura do nó do Substance.

1. No menu suspenso Visualização da saída, escolha o canal que deseja usar para a miniatura do nó.

   ![](../../../assets/max7.png)

## Substance em blocos gráficos

Você pode usar as propriedades Coordenadas para colocar texturas lado a lado e definir Canais de Mapa.

![](../../../assets/max10.png)

## Fluxos de Trabalho de OpenPBR

Dois fluxos de trabalho de OpenPBR estão disponíveis na **lista de fluxos de trabalho** no **menu de Substance**: **Substance para OpenPBR** e **OpenPBR para Substance de raio V**. Esses fluxos de trabalho são projetados para uso com arquivos SBSAR criados usando o modelo de material de OpenPBR no Substance 3D Designer ou no Sampler (o OpenPBR é o modelo padrão desde o Designer V16.0+ e o Sampler V6.0+).

![](../../../assets/maya-max-v3-1/3ds-max-openpbr-node-preview.png)

### O que é OpenPBR?

OpenPBR é um modelo de sombreamento de material aberto e baseado em física desenvolvido pela Adobe e Autodesk e contribuído para a Academy Software Foundation (ASWF). Fornece uma definição de material unificada compatível com renderizadores. Para obter mais informações, visite a [documentação de OpenPBR](https://experienceleague.adobe.com/pt-br/docs/substance-3d/general-knowledge/openpbr/openpbr-overview).

### Quando usar um fluxo de trabalho de OpenPBR

Use um fluxo de trabalho de OpenPBR quando seu arquivo SBSAR foi criado usando o modelo de material de OpenPBR no Substance 3D Designer ou no Substance 3D Sampler. Se seu SBSAR foi criado usando o Adobe standard modelo de material (ASM), use o fluxo de trabalho legado compatível com seu renderizador (Arnold, V-Ray ou V-Ray 6).

>[!NOTE]
>
> Se você aplicar um workflow de OpenPBR a um material do ASM ou um workflow padrão a um SBSAR de OpenPBR, o plug-in só conectará saídas comuns a ambos os modelos de material. O resultado pode estar incompleto.

### Fluxos de trabalho de OpenPBR disponíveis

**OpenPBR**

Usa o nó openPBRSurface nativo do 3ds Max. Compatível com Arnold e V-Ray. Este é o fluxo de trabalho recomendado para a maioria dos usuários que trabalham com materiais de OpenPBR no 3ds Max.

**OpenPBR - Raio V**

Usa o material de raio V (VRayMtl) no modo OpenPBR. Recomendada para usuários cujo pipeline é especificamente construído em torno de configurações de material V-Ray.

### Como aplicar um fluxo de trabalho de OpenPBR

![](../../../assets/maya-max-v3-1/3dsmax-substance-to-openpbr.png)

1. Selecione o arquivo SBSAR (OpenPBR) usando o botão Carregar Substance.
1. No menu superior, selecione OpenPBR ou OpenPBR - Raio V.
1. Clique em Criar Rede para criar a rede de sombreador no Editor de Material de Ardósia.
1. O plug-in conecta automaticamente as saídas SBSAR às entradas correspondentes do nó de OpenPBR.
1. Atribua o material à malha, como de costume.

![](../../../assets/maya-max-v3-1/3ds-max-openpbr-overview.png)
