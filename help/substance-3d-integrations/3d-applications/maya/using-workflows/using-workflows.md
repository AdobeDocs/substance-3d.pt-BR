---
helpx_url: "https://helpx.adobe.com/br/substance-3d-integrations/3d-applications/maya/using-workflows.html"
breadcrumb-title: ""
description: Crie e use predefinições de renderização para saídas de Substance no Maya para gerar automaticamente redes de sombreador para renderizadores diferentes.
helpx_creative_field: ""
helpx_description: Ecosystems and Plugins > 3D Applications > Maya > Using Workflows
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Uso de fluxos de trabalho
user-guide-description: ""
user-guide-title: ""
source-git-commit: 28a9d8cf7a4eed4163f99e8158c9cb8f9da88302
workflow-type: tm+mt
source-wordcount: '568'
ht-degree: 0%
---

# Uso de fluxos de trabalho

Em Fluxos de trabalho, você pode escolher ou criar predefinições de renderização para saídas de Substance. Essas predefinições são redes de sombreador para um renderizador como Arnold ou Vray.

>[!NOTE]
>
> **Locais Predefinidos de Fluxo de Trabalho**
>
> **Windows**:
> C:\Users\\Documents\maya\2022\substance\workflows\generated
> **MacOS**:
> /Users//Library/Preferences/Autodesk/maya//substance/workflows/generated
> **Linux**:
> /home//maya//substance/workflows/generated

![](../../../assets/maya-max-v3-1/maya-all-presets.png)

Para usar um fluxo de trabalho, basta escolher a predefinição na lista e clicar no botão Criar rede.

![](../../../assets/workflow.gif)

## Criando um Fluxo de Trabalho

Você pode criar seu próprio fluxo de trabalho e adicioná-lo à lista Fluxo de trabalho do renderizador. Ao adicionar um novo fluxo de trabalho, todos os nós criados após o nó Substance serão salvos no fluxo de trabalho. Isso permite que você crie qualquer número de nós de sombreamento para criar uma rede de sombreador personalizada completa que pode ser salva como um fluxo de trabalho predefinido.

![](../../../assets/saved-workflow.png)

## Gerenciando fluxos de trabalho

### Salvar fluxos de trabalho personalizados

1. Crie manualmente saídas de Substance e conecte-as a um material como aiStandardSurface.
   1. Você pode usar qualquer Maya ou nós específicos de renderização para criar a rede de sombreador.
1. Clique no botão **Criar Fluxo de Trabalho** e insira um nome para a predefinição de fluxo de trabalho.

### Duplicação de fluxos de trabalho

Você pode duplicar um fluxo de trabalho clicando no botão **Duplicar Fluxo de Trabalho**.

### Renomear e substituir fluxos de trabalho

Você pode renomear fluxos de trabalho existentes e substituir fluxos de trabalho por dados atualizados usando os botões selecionados **Renomear** e **Substituir**.

### Removendo fluxos de trabalho

É possível remover fluxos de trabalho existentes usando o botão Remover fluxo de trabalho.

## Fluxos de Trabalho de OpenPBR

Dois fluxos de trabalho de OpenPBR estão disponíveis na lista Fluxos de trabalho: **OpenPBR** e **OpenPBR - Raio V**. Esses fluxos de trabalho são projetados para uso com arquivos SBSAR criados usando o modelo de material de OpenPBR no Substance 3D Designer ou no Sampler (o OpenPBR é o modelo padrão desde o Designer V16.0+ e o Sampler V6.0+).

### O que é OpenPBR

OpenPBR é um modelo de sombreamento de material aberto e baseado em física desenvolvido pela Adobe e Autodesk e contribuído para a Academy Software Foundation (ASWF). Fornece uma definição de material unificada compatível com renderizadores. Para obter mais informações, visite a [documentação de OpenPBR](https://experienceleague.adobe.com/pt-br/docs/substance-3d/general-knowledge/openpbr/openpbr-overview).

### Quando usar um fluxo de trabalho de OpenPBR

Use um fluxo de trabalho de OpenPBR quando seu arquivo SBSAR foi criado usando o modelo de material de OpenPBR no Substance 3D Designer ou no Substance 3D Sampler. Se seu SBSAR foi criado usando o Adobe standard modelo de material (ASM), use o fluxo de trabalho legado compatível com seu renderizador (Arnold, V-Ray ou V-Ray 6).

>[!NOTE]
>
> Se você aplicar um workflow de OpenPBR a um material do ASM ou um workflow padrão a um SBSAR de OpenPBR, o plug-in só conectará saídas comuns a ambos os modelos de material. O resultado pode estar incompleto.

### Fluxos de trabalho de OpenPBR disponíveis

**OpenPBR**

Usa o nó nativo Maya openPBRSurface. Compatível com Arnold e V-Ray. Este é o fluxo de trabalho recomendado para a maioria dos usuários que trabalham com materiais de OpenPBR no Maya.

**OpenPBR - Raio V**

Usa o material de raio V (VRayMtl) no modo OpenPBR. Recomendada para usuários cujo pipeline é especificamente construído em torno de configurações de material V-Ray.

### Como aplicar um fluxo de trabalho de OpenPBR

1. Carregue o arquivo SBSAR no plug-in usando o botão Carregar Substance.
1. Na lista Fluxos de Trabalho, selecione **OpenPBR** ou **OpenPBR - V-Ray**.
1. Clique em **Criar Rede** para criar a rede de sombreadores no **Editor de Materiais de Hipersombra**.
1. O plug-in conecta automaticamente as saídas SBSAR às entradas correspondentes do nó de OpenPBR.
1. Atribua o material à malha, como de costume.

![](../../../assets/maya-max-v3-1/maya-openpbr-overview.png)
