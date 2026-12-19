---
title: Instale o conector do Commerce Optimizer e verifique a sincronização
description: Use o Adobe CX Enterprise Coworker para instalar o conector do Commerce Optimizer no Commerce PaaS, habilitar a integração e verificar a sincronização inicial do catálogo.
feature:
  - Paas
  - Install
  - Integration
  - Catalog Management
topic: Commerce
role: Admin, User
level: Intermediate
doc-type: Technical Video
duration: 328
last-substantial-update: 2026-12-14
jira: KT-23401
product_v2:
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
  - id: d0a3eab4-7b10-4d96-a71e-6c0f8e7b7c87
    internal-label: CX Enterprise
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: ef0c45ae-6bee-4821-a65e-e1e118e8a01c
    internal-label: Commerce Optimizer
  - id: fdae8433-07cd-42e7-acce-738afe63f6bb
    internal-label: Coworker
feature_v2:
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
  - id: 5a951749-fac9-5bc7-9a98-ebe4ff066437
    internal-label: Cloud
  - id: 6388cf7b-8a81-5248-a1e4-7bb57bbe250f
    internal-label: Install
  - id: bcd8874c-7b93-5596-bdaa-22660e84df14
    internal-label: Deploy
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
  - id: cc04bd17-78d5-5120-8c3d-1b8a57e49280
    internal-label: Integration
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
TQID: https://experienceleague.adobe.com/nryhlpvV5S1RIrVY2wpG7i0vNmt0EMwCsN0IFEX6sC4
source-git-commit: 784cb93358e13c078cb3b29ebcf723c2cc0e10d6
workflow-type: tm+mt
source-wordcount: '229'
ht-degree: 0%
---
# Instale o conector do Commerce Optimizer e verifique a sincronização

Saiba como o Adobe CX Enterprise Coworker orienta você pela instalação do conector do Adobe Commerce Optimizer no Adobe Commerce na infraestrutura em nuvem (PaaS), habilitando a integração e verificando a sincronização inicial do catálogo. Essa sessão continua a série após coletar os detalhes da conexão e as credenciais da API.

## Para quem é este vídeo?

* Administradores do Adobe Commerce
* Usuários que configuram uma integração do Commerce Optimizer assistida por colegas de trabalho com um back-end do Commerce

## Conteúdo de vídeo

* Use o comando do Composer do Coworker e o Copilot no código VS para instalar o conector, validar as alterações locais e implantá-las no ambiente do Commerce Cloud.
* Habilite a integração com `bin/magento aco:config:init`, usando a ID da organização, a ID do locatário, a ID do cliente e o segredo do cliente coletados para a conexão. A ID do locatário é a ID da instância do Commerce Optimizer.
* Verifique a sincronização inicial em **Sistema > Transferência de Dados > Status de Sincronização do Feed de Dados** no Administrador do Commerce e **Sincronização de Dados** no Commerce Optimizer.

Mantenha as credenciais da API privadas, especialmente o segredo do cliente. Essa apresentação do conector se aplica aos back-end da Adobe Commerce Cloud ou do Commerce auto-hospedado; ignore-a se você usar um back-end de comércio diferente.

Com o conector instalado e a sincronização do catálogo verificada, volte ao Colaborador para a próxima etapa da implementação.

>[!VIDEO](https://video.tv.adobe.com/v/3510543?captions=por_br&learn=on)
