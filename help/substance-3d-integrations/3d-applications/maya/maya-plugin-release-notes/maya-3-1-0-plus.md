---
description: Revise as notas de versão do plug-in Maya versão 3.0.0 e posterior para saber mais sobre novos recursos, melhorias e correções de erros.
title: Maya 3.0.0
source-git-commit: 28a9d8cf7a4eed4163f99e8158c9cb8f9da88302
workflow-type: tm+mt
source-wordcount: '223'
ht-degree: 0%
---

# Maya 3.1.0+

## Maya 3.1.1

**Data de lançamento:** 18 de novembro de 2026

**Compatível com:** Maya 2025 e posterior

### Adicionado/Atualizado

* Atualização do Substance Engine (9.6.1.) incluindo correções de segurança
* Suporte a OpenPBR para o Maya 2025, 2026 e 2027 (Arnold e V-Ray)

### Limitações conhecidas

* Peso de emissão: o parâmetro emission_weight não faz parte da especificação OpenPBR 1.1 e não é conectado automaticamente. Depois de aplicar o workflow, defina manualmente o valor de Peso da Emissão no nó OpenPBR se o material usar emissão.
* OpenPBR - Raio V - Escala do raio da subsuperfície: ao usar o fluxo de trabalho OpenPBR - Raio V, subsurface_radius_scale poderá retornar um valor 0. Se isso ocorrer, remova a conexão e defina o valor manualmente no nó V-Ray.
* Diferenças visuais entre renderizadores: alguma variação entre a visualização do material no Substance 3D Designer e o resultado renderizado em Arnold ou V-Ray é devida a diferenças na implementação da especificação de OpenPBR de cada renderizador e melhorará à medida que as implementações convergem.
* Arquivos SBSAR exportados do Substance 3D Painter 12.2.0. ou anterior pode não se conectar corretamente ao usar um fluxo de trabalho de OpenPBR Maya 3.1.0 Adicionado/atualizado: atualização de Substance Engine (9.6.1.) incluindo correções de segurança.

## Maya 3.1.0

**Data de lançamento:** 18 de novembro de 2026

**Compatível com:** Maya 2024

### Adicionado/Atualizado

* Atualização do Substance Engine (9.6.1.) incluindo correções de segurança
