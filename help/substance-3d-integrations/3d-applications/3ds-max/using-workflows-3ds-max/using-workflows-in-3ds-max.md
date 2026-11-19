---
helpx_url: "https://helpx.adobe.com/br/substance-3d-integrations/3d-applications/3ds-max/using-workflows-in-3ds-max.html"
breadcrumb-title: ""
description: Use fluxos de trabalho de renderização no 3ds Max para criar automaticamente redes de sombreador para diferentes renderizadores a partir de materiais de Substance.
helpx_creative_field: ""
helpx_description: Ecosystems and Plugins > 3D Applications > 3ds Max > Using Workflows in 3ds Max
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Utilização de fluxos de trabalho no 3ds Max
user-guide-description: ""
user-guide-title: ""
source-git-commit: 335f3107fb325bb769325bff8c150b3e8b7ff054
workflow-type: tm+mt
source-wordcount: '396'
ht-degree: 0%
---

# Utilização de fluxos de trabalho no 3ds Max

O plug-in Substance no 3ds Max contém fluxos de trabalho para a criação automática de uma rede de sombreador para oferecer suporte a renderizadores. Os fluxos de trabalho de renderização podem ser encontrados no menu Substance.

![](../../../assets/maya-max-v3-1/3dsmax-all-presets.png)

Para usar um fluxo de trabalho, selecione o nó Substance no editor de material e escolha o fluxo de trabalho no menu Substance.

![](../../../assets/max-workflow.gif)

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
