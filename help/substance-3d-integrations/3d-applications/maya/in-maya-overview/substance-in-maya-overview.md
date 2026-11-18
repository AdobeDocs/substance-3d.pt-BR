---
helpx_url: "https://helpx.adobe.com/br/substance-3d-integrations/3d-applications/maya/substance-in-maya-overview.html"
breadcrumb-title: ""
description: Saiba mais sobre o plug-in Substance para o Maya e como importar e usar materiais Substance no seu fluxo de trabalho.
helpx_creative_field: ""
helpx_description: Ecosystems and Plugins > 3D Applications > Maya > Substance in Maya Overview
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Visão geral do Substance no Maya
user-guide-description: ""
user-guide-title: ""
source-git-commit: 28a9d8cf7a4eed4163f99e8158c9cb8f9da88302
workflow-type: tm+mt
source-wordcount: '433'
ht-degree: 0%
---

# Visão geral do Substance no Maya

## Visão geral do plug-in

O plug-in Substance para Maya permite carregar qualquer material do Substance 3D existente (arquivo .SBSAR) diretamente no Maya. Os materiais do Substance 3D podem ser criados e exportados como arquivos SBSAR do Substance 3D Designer ou Substance 3D Sampler e baixados de bibliotecas existentes, como a biblioteca Substance 3D Assets. O plug-in Substance para o Maya cria materiais do Maya e alimenta as texturas de saída nas entradas corretas do canal de material

>[!NOTE]
>
> Verifique se o plug-in está carregado em Configurações/Preferências ->Gerenciador de plug-ins do Maya

## Abrindo um arquivo SBSAR no Editor de nó Hypershade

1. Abra o **Hypershade** e no **Editor de Nó**, clique com o botão direito do mouse e deslize para cima no menu de marcação para escolher **Criar nó**. Na **janela Criar Nó**, procure e selecione o **nó Substance**.

   ![](../../../assets/createnode.png)

   Clique no **nó de Substance** em Hypershade para selecioná-lo. Isso abrirá o **Editor de materiais**, onde você pode carregar o material do Substance 3D (arquivo SBSAR) clicando no ícone de pasta.

1. Como alternativa, você pode arrastar e soltar um arquivo SBSAR no **Editor de sombras** do Maya e clicar no nó do Substance criado automaticamente para exibir e editar diretamente as opções no **Editor de materiais**.

### Tocar com parâmetros SBSAR no Editor de propriedades

![](../../../assets/1.png)

1. O **Menu suspenso Gráfico Selecionado** será preenchido se o Substance contiver vários gráficos. Selecione o gráfico a ser usado para criar o material.

1. O **botão Informações do gráfico** exibe os atributos do gráfico definidos no Substance Designer.

1. Defina a Resolução definindo valores de **Largura** e **Height**. Desabilite **Bloquear Proporção** para escolher proporções não quadradas.

1. Habilite **Saídas do Cache para o Disco** para fazer bake as Saídas do Substance para o disco, para que elas possam ser usadas com renderizadores, como Arnold. O arquivo armazenado em cache será lido novamente pelo plug-in usando um nó de arquivo do Maya.

   ![](../../../assets/outputsettings.png)

1. Escolha um fluxo de trabalho para o renderizador que você está usando e clique no botão **Criar Rede de Sombreador**. Uma rede de sombreador é criada para o fluxo de trabalho do renderizador. Para as versões 3.1.1., a lista de fluxos de trabalho também oferece a opção de criar redes de sombreador de OpenPBR. Depois que a rede de sombreador for criada, você poderá aplicar o material na cena.

   ![](../../../assets/createnetwork.gif){width="1000px"}

## Solução de problemas

Para relatar um erro, ingresse no canal #maya-plugin no [servidor do Substance Discord](https://discord.com/invite/substance3d) ou visite as [comunidades de Adobe](https://community.adobe.com/t5/substance-3d-plugins/ct-p/ct-substance-3d-plugins?page=1&sort=latest_replies&lang=all&tabid=all&topics=label-autodesk3dsmax). Incluir informações relevantes do registro do console e quaisquer etapas de reprodução nos ajudará a diagnosticar o problema com mais eficiência.