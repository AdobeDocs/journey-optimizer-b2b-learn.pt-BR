---
title: Estágios do grupo de compra
description: Saiba como os estágios de grupo de compras funcionam no Adobe [!DNL Journey Optimizer B2B Edition], desde a revisão e configuração de um modelo de estágio até o uso de estágios em jornadas de conta.
feature: Buying Groups
role: User
level: Beginner
doc-type: Feature Video
duration: 569
last-substantial-update: 2026-12-07
jira: KT-17438
exl-id: 413980c6-9705-4bc6-a0f1-61605719db37
source-git-commit: 7fea80b4bc5df7814e36b0770a38974f73c784b7
workflow-type: tm+mt
source-wordcount: '494'
ht-degree: 1%
---
# Estágios do grupo de compra

Saiba como os estágios de grupo de compras acompanham o progresso de uma compra no [!DNL Adobe Journey Optimizer B2B Edition]. Um estágio descreve onde um grupo está em seu processo de tomada de decisão, não quantas funções são preenchidas. Um grupo de compra completo ainda pode ser antecipado em sua decisão.

Este tutorial é para profissionais de marketing que desejam alinhar um ciclo de vida compartilhado com as vendas e usar a progressão do grupo de compras para orientar as jornadas da conta.

>[!VIDEO](https://video.tv.adobe.com/v/3509253/?learn=on&enablevpops)

>[!NOTE]
>
>O vídeo analisa um modelo em tempo real existente e usa capturas de tela da documentação para explicar a configuração e as configurações de jornada específicas do estágio. Ele não publica um modelo ou demonstra uma alteração real no estágio.

Incluído neste vídeo:

* Abra a guia **Estágios** no espaço de trabalho Grupos de Compra e revise um modelo em tempo real.
* Planeje o ciclo de vida com marketing e vendas e crie um modelo de rascunho com nomes e descrições de estágios. Somente um modelo de estágio é compatível.
* Designe um ou mais estágios de ponto de entrada, um estágio de sucesso e estágios de falha opcionais. Pontos de entrada permitem que um grupo entre de um estado em branco.
* Defina as **Regras de trânsito permitido para** para cada estágio que não seja de destino. As transições podem se ramificar e um estágio de falha pode, opcionalmente, ter um caminho de reativação. Os controles de ordem da lista de estágios são exibidos, não a progressão.
* Revise a tabela de transição, resolva os erros de validação e confirme a publicação para ativar o modelo.
* Associe o modelo em tempo real a um interesse de solução. Se a opção **Atualizar grupos de compra existentes** estiver habilitada, os grupos existentes serão atualizados por meio do ciclo de sincronização de 24 horas, não imediatamente.
* Rotear contas com **Grupo de Compras** ou pessoas com **Membro do Grupo de Compras**, usando o interesse de solução associado e uma restrição de **Estágio de grupo de Compras**.
* Use a ação de conta **Atualizar Estágio do Grupo de Compra** para solicitar uma transição permitida. O modelo vinculado não aplica uma movimentação que não é permitida.
* Use o evento de conta **Alteração no Estágio de Grupo de Compras** para responder à progressão, com restrições de **Novo Estágio**, **Estágio Anterior** ou **Data de Atividade**, conforme necessário.
* Verifique a condição, ação ou definição de evento resultante nas propriedades do nó antes de usar a jornada.

>[!IMPORTANT]
>
>Os estágios salvos não podem ser removidos e os modelos publicados são somente leitura. Revise o ciclo de vida e as transições permitidas antes da publicação. Não dependa da exclusão de um modelo como estratégia de recuperação; confirme as restrições atuais antes de fazer alterações irreversíveis.

Nos exemplos da jornada, uma condição de divisão para **Luma Secure** em **Purchase** roteia contas qualificadas ou membros de grupos de compra; ela não altera seu estágio. Selecionar apenas o interesse da solução não cria um baseado em estágio dividido.

O exemplo de evento especifica _Luma Seguro_ e _Estágio Anterior: Percepção_, mas não mostra uma restrição de _Novo Estágio_. Ela não se limita a uma transição de percepção para intenção. Adicione somente as restrições exigidas pelo cenário e não copie uma data de demonstração expirada.

Para obter mais informações, consulte [_Estágios de grupo de compra_](https://experienceleague.adobe.com/pt-br/docs/journey-optimizer-b2b/user/accounts/buying-groups/buying-group-stages) no guia do usuário.
